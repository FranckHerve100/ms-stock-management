# notification-service

[⬅ Retour au sommaire](../API_DOCUMENTATION.md)

| | |
|---|---|
| **Port local** | `8040` |
| **Nom Eureka** | `NOTIFICATION-SERVICE` |
| **Base path (via gateway)** | Aucune — **ce service n'expose aucun endpoint REST** (pas de `@RestController` dans le code) |
| **Base de données** | MongoDB (`notification`) |
| **Authentification** | N/A |
| **Package** | `com.franck.ecommerce.notification`, `com.franck.ecommerce.kafka`, `com.franck.ecommerce.email` |

Ce service est un **pur consommateur asynchrone** : il écoute deux topics Kafka, persiste une trace de chaque notification en MongoDB, et envoie un email via MailDev (SMTP local). Il n'y a donc **rien à router depuis la gateway** vers ce service, et aucun endpoint à tester en HTTP direct — ce qui est cohérent avec l'absence de route `notification-service` dans `gateway-service.yml`.

## Ce qu'il consomme

| Topic Kafka | Producteur | Payload | Déclenché par |
|---|---|---|---|
| `order-topic` | `order-service` (`OrderProducer`) | `OrderConfirmation` | `POST /api/v1/orders` (fin de flux, après succès du paiement) |
| `payment-topic` | `payment-service` (`NotificationProducer`) | `PaymentConfirmation` | `POST /api/v1/payments` (juste après la sauvegarde du paiement) |

Le groupe de consommateur est configuré `group-id: paymentGroup,orderGroup` (un seul `@Service` `NotificationsConsumer` avec deux méthodes `@KafkaListener` distinctes, chacune sur son topic).

### `OrderConfirmation` (reçu sur `order-topic`)
`{ orderReference, totalAmount, paymentMethod, customer: {id, firstname, lastname, email}, products: [{productId, name, description, price, quantity}] }`

### `PaymentConfirmation` (reçu sur `payment-topic`)
`{ orderReference, amount, paymentMethod, customerFirstname, customerLastname, customerEmail }`

⚠️ Les deux DTOs sont **structurellement différents** bien qu'ils représentent tous deux un "événement de confirmation" (l'un porte un objet `customer` imbriqué, l'autre des champs plats `customerFirstname`/`customerLastname`/`customerEmail`) — cohérent avec le fait qu'ils proviennent de deux producteurs différents (`order-service` et `payment-service`) sans contrat d'événement partagé.

## Ce qu'il produit comme effet de bord

1. **Persistance MongoDB** : chaque message consommé crée un document `Notification` (`{id, type: ORDER_CONFIRMATION|PAYMENT_CONFIRMATION, notificationDate, orderConfirmation?, paymentConfirmation?}`). Il n'existe **aucun endpoint pour consulter cette collection** — les notifications ne sont visibles qu'en interrogeant Mongo directement (ex. via `mongo-express` sur `http://localhost:8081`).
2. **Envoi d'email** (asynchrone, `@Async`, via MailDev sur `localhost:1025`, UI de consultation sur `http://localhost:1080`) :
   - `payment-topic` → template `payment-confirmation.html` (sujet : voir `EmailTemplates`), expéditeur `contact@franckcoding.com`
   - `order-topic` → template `order-confirmation.html`, même expéditeur
   - Le code catch une `jakarta.mail.MessagingException` (checked) et logue en `WARN` — ce chemin fonctionne pour certaines erreurs SMTP. **Mais en pratique (testé en Phase 3), un échec SMTP typique (adresse email invalide) lève une `org.springframework.mail.MailSendException`, une exception *unchecked* que le `catch` ne capture pas** → voir bug critique ci-dessous.

## 🔴 Bug critique confirmé en Phase 3 : tempête de retries Kafka + doublons MongoDB sur échec d'email

**Cause racine** : `EmailService.sendPaymentSuccessEmail`/`sendOrderConfirmationEmail` sont annotées `@Async`, mais **`@EnableAsync` n'est déclaré nulle part dans `notification-service`** (vérifié : absent de `NotificationApplication` et de tout autre fichier de config). En l'absence de cette annotation, Spring **ignore silencieusement `@Async`** : la méthode s'exécute **de façon synchrone, sur le thread même du listener Kafka**, au lieu d'être déportée sur un pool dédié.

**Chaîne d'événements observée** (payload `payment-topic` avec un email client invalide, ex. `"pas-un-email"`) :
1. Le listener `consumePaymentSuccessNotifications` sauvegarde la `Notification` en MongoDB, puis appelle `sendPaymentSuccessEmail` **de façon synchrone** (à cause du bug ci-dessus).
2. `mailSender.send(...)` échoue avec `MailSendException` (adresse invalide, SMTP 501) — **exception non catchée** (le `catch (MessagingException e)` ne matche pas ce type).
3. L'exception remonte jusqu'au conteneur Kafka (`KafkaMessageListenerContainer`), qui considère le message comme non traité.
4. Le `DefaultErrorHandler` de Spring Kafka **relit et rejoue le message depuis le début** (`Seek to current after exception`), donc **ré-exécute toute la méthode, y compris la sauvegarde MongoDB**.
5. Ce cycle se répète **10 fois** (`FixedBackOff{interval=0, currentAttempts=10, maxAttempts=9}`, backoff par défaut de Spring Kafka), créant **10 documents `Notification` dupliqués en base pour un seul événement métier**.
6. Après épuisement des tentatives (« Backoff ... exhausted »), le message est abandonné **sans dead-letter queue configurée** — le client concerné **ne reçoit jamais son email**, silencieusement, sans aucune alerte exploitable.

**Impact** :
- Duplication de données en MongoDB (10 documents `Notification` pour 1 événement) dès qu'un email échoue.
- Perte silencieuse et définitive de la notification pour le client concerné (pas de retry différé, pas de DLQ, pas de log `ERROR` distinct d'un cas nominal en dehors du message Kafka générique).
- Ralentissement du traitement du topic pendant la tempête de retries (0 ms de backoff = boucle quasi immédiate mais bloquante pour ce message).

**Correctifs recommandés** (hors périmètre de cette mission de documentation, à valider avec toi avant implémentation) :
- Ajouter `@EnableAsync` sur `NotificationApplication` pour que `@Async` ait enfin effet.
- Élargir le `catch` à `MailException` (classe parente Spring de `MailSendException`) en plus de `MessagingException`, pour ne jamais laisser une erreur d'envoi remonter jusqu'au conteneur Kafka.
- Configurer un `DeadLetterPublishingRecoverer` pour éviter la perte silencieuse après épuisement des tentatives.

## Points d'attention

- Voir le bug critique ci-dessus (🔴 tempête de retries + doublons Mongo + perte silencieuse d'email, **confirmé en test réel Phase 3**) — **le point le plus important de toute la Phase 3**.
- Pas d'endpoint HTTP → impossible de vérifier via un appel API qu'une notification a bien été traitée ; seule option d'observation : lire MongoDB directement ou l'UI MailDev (`http://localhost:1080`).
- Constat de lecture de code (non re-testé isolément en Phase 3) : le `group-id` `paymentGroup,orderGroup` (avec une virgule) est probablement une **seule** valeur de group id littérale contenant une virgule (Spring ne découpe pas automatiquement une propriété `String` sur la virgule) — sans impact fonctionnel avéré ici (un seul `@Service` consommateur), mais à vérifier si un jour le traitement de `order-topic` et `payment-topic` doit être scalé indépendamment.
