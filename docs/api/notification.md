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
   - Si l'envoi échoue (`MessagingException`), l'erreur est **uniquement loguée en `WARN`** — aucune conséquence visible côté appelant (normal, le flux est asynchrone et découplé par Kafka), mais aussi **aucun mécanisme de retry ou de dead-letter queue** : un email non envoyé est définitivement perdu (le message Kafka a déjà été acquitté).

## Points d'attention (constats code, à vérifier en Phase 3)

- Pas d'endpoint HTTP → impossible de vérifier via un appel API qu'une notification a bien été traitée ; seule option d'observation : lire MongoDB directement ou l'UI MailDev (`http://localhost:1080`).
- Pas de retry/DLQ sur échec d'envoi d'email : silencieux, à surveiller en Phase 3 lors des tests de flow complet commande → email.
- Le `group-id` `paymentGroup,orderGroup` (avec une virgule) est une syntaxe Spring Kafka valide pour déclarer plusieurs group ids sur le même consommateur multi-listener — comportement correct mais peu conventionnel, à documenter si un futur listener est ajouté.
