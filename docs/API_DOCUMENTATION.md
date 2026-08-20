# Documentation API — ms-stock-management

Documentation produite par lecture directe du code source (contrôleurs, DTOs, handlers d'exception), **pas** par extraction d'une spécification OpenAPI/Swagger : aucune dépendance `springdoc-openapi` n'existe dans le repo (vérifié sur les 8 modules). Voir [gateway.md](api/gateway.md#agrégation-swagger) pour le détail.

Toutes les données ci-dessous ont été vérifiées contre le code du package `com.franck.*` (post-renommage Phase 1), sur la branche `refactor/rename-to-franck`.

## Sommaire

| Service | Rôle | Endpoints REST | Base path (via gateway) |
|---|---|---|---|
| [gateway](api/gateway.md) | Point d'entrée unique, routage | — (routeur) | `http://localhost:8222` |
| [customer](api/customer.md) | Référentiel clients (CRUD) | 6 | `/api/v1/customers` |
| [product](api/product.md) | Catalogue produits + décrément de stock | 4 | `/api/v1/products` |
| [order](api/order.md) | Orchestration des commandes | 4 (2 contrôleurs) | `/api/v1/orders`, `/api/v1/order-lines` |
| [payment](api/payment.md) | Enregistrement des paiements (simulé) | 1 | `/api/v1/payments` |
| [notification](api/notification.md) | Consommateur Kafka + email (pas de REST) | 0 | — |

Services d'infrastructure non documentés ici (pas d'API métier) : `discovery` (Eureka, `:8761`), `config-server` (Spring Cloud Config natif, `:8888`).

**Authentification** : aucune, sur l'ensemble des services et de la gateway (pas de Spring Security/Keycloak/OAuth2 dans le repo — hypothèse initiale invalidée en Phase 0, décision actée : documenté tel quel).

---

## Flux d'appels inter-services

### Synchrone — création d'une commande (`POST /api/v1/orders`)

Tous les appels sortants d'`order-service` passent par la **gateway** (`localhost:8222`), pas directement vers les services cibles (URLs configurées ainsi dans `config-server`).

```mermaid
sequenceDiagram
    actor Client as Frontend
    participant GW as Gateway (:8222)
    participant ORD as order-service (:8070)
    participant CUS as customer-service (:8090)
    participant PRD as product-service (:8050)
    participant PAY as payment-service (:8060)

    Client->>GW: POST /api/v1/orders
    GW->>ORD: route lb://ORDER-SERVICE

    ORD->>GW: GET /api/v1/customers/{id} (Feign)
    GW->>CUS: route lb://CUSTOMER-SERVICE
    CUS-->>GW: 200 CustomerResponse / 404
    GW-->>ORD: 200 / 404

    alt client introuvable
        ORD-->>Client: 400 BusinessException
    end

    ORD->>GW: POST /api/v1/products/purchase (RestTemplate)
    GW->>PRD: route lb://PRODUCT-SERVICE
    PRD-->>GW: 200 ProductPurchaseResponse[] / 400 (stock/produit)
    GW-->>ORD: 200 / 400

    alt erreur produit (stock insuffisant / introuvable)
        Note over ORD: HttpClientErrorException non gérée
        ORD-->>Client: 500 (opaque, écart à vérifier Phase 3)
    end

    ORD->>ORD: sauvegarde Order + OrderLine (PostgreSQL)

    ORD->>GW: POST /api/v1/payments (Feign)
    GW->>PAY: route lb://PAYMENT-SERVICE
    PAY->>PAY: sauvegarde Payment (toujours accepté)
    PAY-->>GW: 200 paymentId
    GW-->>ORD: 200

    ORD-->>Client: 200 orderId
```

### Asynchrone — confirmations via Kafka

```mermaid
flowchart LR
    ORD[order-service] -- "publie OrderConfirmation<br/>topic: order-topic" --> K[(Kafka)]
    PAY[payment-service] -- "publie PaymentNotificationRequest<br/>topic: payment-topic" --> K
    K -- "order-topic" --> NOT[notification-service]
    K -- "payment-topic" --> NOT
    NOT -- "persiste Notification" --> MDB[(MongoDB notification)]
    NOT -- "envoie email (SMTP)" --> MAIL[MailDev :1025 / UI :1080]
```

- `order-service` publie sur `order-topic` **après** que `payment-service` a répondu avec succès (dernière étape du flux synchrone).
- `payment-service` publie sur `payment-topic` **juste après** avoir persisté le paiement — indépendamment du flux `order-service` (peut aussi être déclenché par un appel direct à `POST /api/v1/payments`, hors flux commande).
- Les deux flux Kafka sont **fire-and-forget** : aucun accusé de réception n'est renvoyé au flux synchrone, et un échec d'envoi d'email n'a aucun impact sur la réponse HTTP de `POST /api/v1/orders` ou `POST /api/v1/payments`.

### Vue d'ensemble statique

```mermaid
flowchart TB
    subgraph Infra
        DISC[discovery :8761<br/>Eureka]
        CFG[config-server :8888<br/>Spring Cloud Config natif]
    end

    GW[gateway :8222] -.->|Eureka client| DISC
    CUS[customer :8090] -.->|Eureka client| DISC
    PRD[product :8050] -.->|Eureka client| DISC
    ORD[order :8070] -.->|Eureka client| DISC
    PAY[payment :8060] -.->|Eureka client| DISC
    NOT[notification :8040] -.->|Eureka client| DISC

    GW -.->|optional:configserver| CFG
    CUS -.->|optional:configserver| CFG
    PRD -.->|optional:configserver| CFG
    ORD -.->|optional:configserver| CFG
    PAY -.->|optional:configserver| CFG
    NOT -.->|optional:configserver| CFG

    CUS --> MONGO[(MongoDB)]
    NOT --> MONGO
    PRD --> PG[(PostgreSQL)]
    ORD --> PG
    PAY --> PG

    ORD --> K[(Kafka)]
    PAY --> K
    K --> NOT
    NOT --> MAIL[MailDev]
```

---

## Points transverses à retenir pour la Phase 3 (tests)

1. **Aucune authentification** — tous les scénarios de test "utilisateur non authentifié" évoqués dans le brief n'ont pas d'équivalent réel côté backend actuel (pas de 401/403 possible nulle part).
2. **"Paiement refusé" n'existe pas** — `payment-service` accepte tout systématiquement (voir [payment.md](api/payment.md)).
3. **Incohérence des codes d'erreur "ressource introuvable"** : `404` sur `customer`/`order`, mais `400` sur `product` (`GET /{product-id}`) — à tester explicitement.
4. **Écart potentiel Swagger-like vs réel** : une erreur produit (stock/introuvable) pendant la création d'une commande devrait logiquement remonter en `400`, mais le code suggère un `500` opaque (RestTemplate sans gestion d'erreur) — **à vérifier en priorité en Phase 3**.
5. **CORS non configuré côté gateway** — à tester si un frontend web (autre origine) est prévu.
