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

    alt client introuvable (confirmé Phase 3)
        Note over ORD: FeignException$NotFound non gérée<br/>(le code BusinessException est mort)
        ORD-->>Client: 500 opaque (pas 400)
    end

    ORD->>GW: POST /api/v1/products/purchase (RestTemplate)
    GW->>PRD: route lb://PRODUCT-SERVICE
    PRD-->>GW: 200 ProductPurchaseResponse[] / 400 (stock/produit)
    GW-->>ORD: 200 / 400

    alt erreur produit - stock insuffisant / introuvable (confirmé Phase 3)
        Note over ORD: HttpClientErrorException non gérée
        ORD-->>Client: 500 opaque (pas 400)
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
- Les deux flux Kafka sont **fire-and-forget** : aucun accusé de réception n'est renvoyé au flux synchrone, et un échec d'envoi d'email n'a **en principe** aucun impact sur la réponse HTTP de `POST /api/v1/orders` ou `POST /api/v1/payments` (ce qui reste vrai : la réponse HTTP n'est jamais affectée). **Mais côté `notification-service`, un échec d'envoi d'email déclenche en réalité une tempête de retries Kafka + des doublons MongoDB + une perte silencieuse de la notification — bug critique confirmé en Phase 3, voir [notification.md](api/notification.md#-bug-critique-confirmé-en-phase-3--tempête-de-retries-kafka--doublons-mongodb-sur-échec-demail).**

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

## Points transverses — résultats Phase 3

> Cette section a été mise à jour après exécution réelle des tests (voir [TEST_REPORT.md](TEST_REPORT.md) pour le détail). Les points listés en Phase 2 comme « à vérifier » ont tous été confirmés.

1. **Aucune authentification** — confirmé : aucun 401/403 n'existe nulle part dans le backend.
2. **"Paiement refusé" n'existe pas** — confirmé : `payment-service` accepte tout systématiquement (montant négatif, email invalide inclus), voir [payment.md](api/payment.md).
3. **Incohérence des codes d'erreur "ressource introuvable"** — confirmé : `404` sur `customer`/`order`, `400` sur `product` (`GET /{product-id}`).
4. **`POST /api/v1/orders` renvoie `500` opaque pour les 3 cas métier gérés en aval** (client/produit/stock) — confirmé en test réel, **le point le plus impactant pour un frontend** (aucun message exploitable, code identique pour 3 causes différentes).
5. **🔴 Bug critique découvert en Phase 3** : un échec d'envoi d'email dans `notification-service` déclenche une tempête de retries Kafka (10 tentatives), duplique la notification en MongoDB à chaque tentative, puis abandonne silencieusement sans DLQ — voir [notification.md](api/notification.md).
6. **🔴 Bug découvert en Phase 3** : le montant (`amount`) d'une commande n'est jamais persisté (`OrderMapper.toOrder()` incomplet) — toute commande créée a un `amount` absent en lecture, alors qu'il est correctement transmis au paiement.
7. **CORS non configuré côté gateway** — non testé directement (nécessite un navigateur), signalé comme risque pour un frontend web sur une autre origine.
