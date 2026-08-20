# payment-service

[⬅ Retour au sommaire](../API_DOCUMENTATION.md)

| | |
|---|---|
| **Port local** | `8060` |
| **Nom Eureka** | `PAYMENT-SERVICE` |
| **Base path (via gateway)** | `/api/v1/payments` |
| **Base de données** | PostgreSQL (`payment`), `ddl-auto: create` (schéma recréé à chaque démarrage) |
| **Authentification** | Aucune |
| **Package** | `com.franck.ecommerce.payment` |

Enregistre un paiement et publie un événement Kafka (`payment-topic`) consommé par `notification-service` pour l'email de confirmation. Appelé de façon synchrone par `order-service` (Feign) à la fin du flux de création de commande.

⚠️ **Il n'existe aucune intégration avec un prestataire de paiement réel** (pas de Stripe/PayPal SDK, pas d'appel externe). `createPayment` **enregistre systématiquement le paiement en base et retourne un succès** — il n'y a **aucun cas de "paiement refusé"** dans le code actuel. Un flow de test "paiement refusé" (évoqué dans le brief comme cas d'erreur à couvrir) ne peut donc pas être exercé sans modifier le code : à signaler explicitement en Phase 3.

## Modèle de données

### `PaymentRequest` (body — POST)
| Champ | Type | Contrainte |
|---|---|---|
| `id` | `Integer` | ignoré (généré) |
| `amount` | `BigDecimal` | aucune (`@Valid` sur le contrôleur, mais **aucune annotation Bean Validation sur le champ** — un montant négatif ou nul passe) |
| `paymentMethod` | `PaymentMethod` (enum : `PAYPAL`, `CREDIT_CARD`, `VISA`, `MASTER_CARD`, `BITCOIN`) | aucune (peut être `null`, provoquera une erreur d'insertion si la colonne est `NOT NULL`, sinon acceptée) |
| `orderId` | `Integer` | aucune contrainte, aucune vérification que la commande existe réellement |
| `orderReference` | `String` | aucune |
| `customer` | `Customer` (`{id, firstname, lastname, email}`) | ⚠️ le record `Customer` porte des contraintes `@NotNull`/`@Email`, mais le champ `customer` de `PaymentRequest` **n'a pas l'annotation `@Valid`** → ces contraintes ne sont **jamais évaluées** (cascade de validation non déclenchée). Un email invalide ou un nom manquant dans `customer` est accepté silencieusement. |

---

## `POST /api/v1/payments` — Enregistrer un paiement

- **Auth** : aucune
- **Body** : `PaymentRequest` (`@Valid` — mais voir limites de validation ci-dessus)
- **Comportement** :
  1. Sauvegarde l'entité `Payment` en PostgreSQL
  2. Publie un message `PaymentNotificationRequest` sur le topic Kafka `payment-topic` (fire-and-forget, aucun impact sur la réponse HTTP même si Kafka est indisponible au moment de l'appel — `KafkaTemplate.send` est asynchrone)
- **Réponse `200 OK`** : `Integer` — l'`id` du paiement créé
- **Réponse `400 Bad Request`** : `ErrorResponse` — uniquement si le body JSON est structurellement invalide (champ de type incorrect) ; **pas** de 400 pour un montant négatif, un email invalide dans `customer`, ou un `orderId` inexistant

**Exemple**
```http
POST /api/v1/payments HTTP/1.1
Content-Type: application/json

{
  "amount": 199.98,
  "paymentMethod": "CREDIT_CARD",
  "orderId": 14,
  "orderReference": "CMD-2026-0001",
  "customer": { "id": "66f1a2b3c4d5e6f7a8b9c0d1", "firstname": "Franck", "lastname": "Tchana", "email": "franck.tchana@example.com" }
}
```
```json
7
```

---

## Points d'attention (constats code, à vérifier en Phase 3)

- **Aucun cas "paiement refusé" implémentable** : le flow métier attendu par un frontend (paiement refusé/carte invalide) n'existe pas côté backend actuellement — c'est un endpoint qui accepte tout et retourne toujours 200.
- Validation quasi absente sur `PaymentRequest` (montant, méthode de paiement, cohérence `orderId`, email client) — le contrôle est en réalité fait en amont côté `order-service` (Bean Validation sur `OrderRequest`) mais rien n'empêche un appel direct à `payment-service` avec des données incohérentes.
- Pas d'endpoint `GET` pour consulter un paiement ou l'historique des paiements d'une commande.
