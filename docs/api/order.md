# order-service

[⬅ Retour au sommaire](../API_DOCUMENTATION.md)

| | |
|---|---|
| **Port local** | `8070` |
| **Nom Eureka** | `ORDER-SERVICE` |
| **Base path (via gateway)** | `/api/v1/orders` et `/api/v1/order-lines` (deux routes gateway distinctes vers le même service) |
| **Base de données** | PostgreSQL (`order`), `ddl-auto: create` (schéma recréé à chaque démarrage — **toutes les données sont perdues** à chaque redémarrage du service) |
| **Authentification** | Aucune |
| **Package** | `com.franck.ecommerce.order`, `com.franck.ecommerce.orderline` |

Service central du flux d'achat : orchestre `customer-service` (Feign, synchrone), `product-service` (RestTemplate, synchrone), `payment-service` (Feign, synchrone) puis publie un événement Kafka `order-topic` consommé par `notification-service`.

## Clients inter-services utilisés par `POST /api/v1/orders`

| Client | Technologie | Cible | Configuration |
|---|---|---|---|
| `CustomerClient` | Feign (`@FeignClient`) | `GET {customer-url}/{customer-id}` | `application.config.customer-url = http://localhost:8222/api/v1/customers` (⚠️ pointe vers la **gateway**, pas directement vers `customer-service`) |
| `ProductClient` | `RestTemplate` manuel | `POST {product-url}/purchase` | `application.config.product-url = http://localhost:8222/api/v1/products` (idem, via gateway) |
| `PaymentClient` | Feign (`@FeignClient`) | `POST {payment-url}` | `application.config.payment-url = http://localhost:8222/api/v1/payments` (via gateway). ⚠️ **Bug repéré** : l'annotation est `@FeignClient(name = "product-service", url = ...)` — le `name` copié-collé est erroné (devrait être `payment-service`) ; **sans impact fonctionnel actuel** car une `url` explicite est fournie (Feign ne passe par la résolution Eureka via `name` que si `url` est absent), mais à corriger pour éviter toute confusion (logs, circuit breaker nommé par erreur, etc.) |

## Modèle de données

### `OrderRequest` (body — POST `/orders`)
| Champ | Type | Contrainte |
|---|---|---|
| `id` | `Integer` | ignoré (généré) |
| `reference` | `String` | aucune contrainte serveur (peut être vide/null) |
| `amount` | `BigDecimal` | `@Positive` |
| `paymentMethod` | `PaymentMethod` (enum : `PAYPAL`, `CREDIT_CARD`, `VISA`, `MASTER_CARD`, `BITCOIN`) | `@NotNull` |
| `customerId` | `String` | `@NotNull @NotEmpty @NotBlank` |
| `products` | `PurchaseRequest[]` | `@NotEmpty` — au moins un article |

`PurchaseRequest` : `{ productId: Integer (@NotNull), quantity: double (@Positive) }`

### `OrderResponse`
`{ id, reference, amount, paymentMethod, customerId }` — **ne contient pas la liste des lignes de commande** (voir `/api/v1/order-lines/order/{order-id}` pour ça)

⚠️ **Bug confirmé en Phase 3** : `amount` n'apparaît **jamais** dans la réponse réelle, y compris juste après une création réussie. `OrderMapper.toOrder()` ne mappe pas `request.amount()` vers l'entité `Order` (le champ `totalAmount` n'est jamais renseigné à la sauvegarde) — le montant saisi par le client est donc silencieusement perdu en base, alors même qu'il est validé `@Positive` côté requête et correctement transmis à `payment-service` (le paiement, lui, a bien le bon montant — la perte est isolée à la persistance de l'entité `Order`).

### `OrderLineResponse`
`{ id, quantity }` — ne contient ni `productId` ni `orderId` (DTO minimal)

---

## `POST /api/v1/orders` — Créer une commande (flux principal)

- **Auth** : aucune
- **Body** : `OrderRequest` (`@Valid`)
- **Séquence exécutée** (dans une seule `@Transactional` côté JPA, **mais qui ne couvre pas les appels HTTP/Kafka externes** — pas de compensation/saga si une étape échoue après une autre a réussi) :
  1. `CustomerClient.findCustomerById(customerId)` → **⚠️ vérifié en Phase 3, comportement différent de ce que suggère la lecture statique du code** : `customer-service` renvoie déjà un `404` HTTP pour un client absent (voir [customer.md](customer.md)), donc Feign lève une `feign.FeignException$NotFound` **avant même d'atteindre le `.orElseThrow(BusinessException)`** — ce code est en réalité **mort** (il ne s'exécuterait que si `customer-service` répondait `200` avec un corps vide, ce qui n'arrive jamais). La `FeignException$NotFound` n'est pas interceptée par le `GlobalExceptionHandler` d'`order-service` → **500 Internal Server Error** générique (`{"status":500,"error":"Internal Server Error","path":"/api/v1/orders"}`), confirmé en test réel (Phase 3).
  2. `ProductClient.purchaseProducts(products)` → appelle `POST /api/v1/products/purchase`. En cas de `4xx` renvoyé par `product-service` (stock insuffisant, produit inexistant), le `RestTemplate` par défaut lève une `HttpClientErrorException` **non interceptée par le `GlobalExceptionHandler` d'`order-service`** → se traduit par un **500 Internal Server Error** générique côté client, sans corps exploitable (**confirmé en Phase 3** — voir [../TEST_REPORT.md](../TEST_REPORT.md))
  3. Sauvegarde de la commande (PostgreSQL)
  4. Sauvegarde d'une `OrderLine` par produit acheté
  5. `PaymentClient.requestOrderPayment(...)` → `POST /api/v1/payments` (voir [payment.md](payment.md)) — le paiement est **toujours accepté** (pas de logique de refus, voir doc payment)
  6. Publication asynchrone d'un message `OrderConfirmation` sur le topic Kafka `order-topic` (consommé par `notification-service`)
- **Réponse `200 OK`** : `Integer` — l'`id` de la commande créée
- **Réponse `400 Bad Request`** : `ErrorResponse` (validation Bean Validation sur le body uniquement, ex. `paymentMethod` manquant)
- **Réponse `500 Internal Server Error`** (**confirmé en Phase 3, pas seulement théorique**) : dans **tous** les cas suivants, sans distinction possible pour l'appelant (même corps générique, aucun message métier exploitable) :
  - client inexistant (`customerId` invalide)
  - produit inexistant (`productId` invalide)
  - stock insuffisant
  
  C'est le point le plus important à corriger avant de brancher un frontend : aucun de ces 3 cas métier pourtant bien gérés par `customer-service`/`product-service` n'est actuellement exploitable par le client de l'API (pas de code ni de message distinctif).

**Exemple — cas nominal**
```http
POST /api/v1/orders HTTP/1.1
Content-Type: application/json

{
  "reference": "CMD-2026-0001",
  "amount": 199.98,
  "paymentMethod": "CREDIT_CARD",
  "customerId": "66f1a2b3c4d5e6f7a8b9c0d1",
  "products": [ { "productId": 1, "quantity": 2 } ]
}
```
```json
14
```

**Exemple — client inexistant** (testé en Phase 3)
```json
// customerId: "id-client-bidon"
```
→ **`500 Internal Server Error`** : `{"timestamp":"...","status":500,"error":"Internal Server Error","path":"/api/v1/orders"}` (le message `"Cannot create order:: No customer exists with the provided ID"` de `BusinessException` n'est **jamais retourné à l'appelant** — code mort, voir ci-dessus)

**Exemple — stock insuffisant** (testé en Phase 3)
→ **`500 Internal Server Error`**, même corps générique que ci-dessus (confirmé, écart avéré avec le comportement 400 documenté côté `product-service`)

---

## `GET /api/v1/orders` — Lister toutes les commandes

- **Réponse `200 OK`** : `OrderResponse[]`

---

## `GET /api/v1/orders/{order-id}` — Récupérer une commande

- **Path param** : `order-id` (`Integer`)
- **Réponse `200 OK`** : `OrderResponse`
- **Réponse `404 Not Found`** : texte brut `"No order found with the provided ID: <id>"`

---

## `GET /api/v1/order-lines/order/{order-id}` — Lister les lignes d'une commande

- **Path param** : `order-id` (`Integer`)
- **Réponse `200 OK`** : `OrderLineResponse[]` — **retourne `[]` silencieusement** si la commande n'existe pas (aucune vérification d'existence de la commande, pas de 404 possible)

---

## Points d'attention (constats confirmés en Phase 3)

- **`amount` n'est jamais persisté** sur la commande (`OrderMapper.toOrder()` incomplet) — bug confirmé en conditions réelles, impact direct sur tout affichage d'historique de commandes côté frontend.
- **Tout échec en aval (client/produit/stock) remonte en `500` générique**, sans distinction possible pour l'appelant — confirmé en conditions réelles pour les 3 cas testés.
- **Pas de transaction distribuée / saga** : si le paiement (étape 5) échoue après que le stock a été décrémenté (étape 2) et la commande sauvegardée (étape 3), rien ne compense la décrémentation de stock côté `product-service`.
- `@FeignClient(name = "product-service")` sur `PaymentClient` — nom trompeur, sans impact fonctionnel actuel (url explicite).
- `ddl-auto: create` sur le schéma PostgreSQL : toute donnée est perdue à chaque redémarrage du service — à changer en `validate`/`update` + migration Flyway avant tout usage non-jetable.
- Les clients Feign/RestTemplate pointent vers `localhost:8222` (la gateway) : en environnement conteneurisé (pas de Dockerfile fourni actuellement), ces URLs devront être adaptées ou basculées vers la résolution Eureka par nom logique.
