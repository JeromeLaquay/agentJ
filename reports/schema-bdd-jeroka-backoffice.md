# Schéma de données — Jeroka Backoffice

> **Source analysée :** `JeromeLaquay/Jeroka-backoffice`, branche `main`, commit
> `0a684ee9e4baadd50e97800f3a0a6d34a639e9fe`.
> **Destination du livrable :** projet hôte AgentJ,
> `reports/schema-bdd-jeroka-backoffice.md`.
> Le checkout Jeroka a été consulté en lecture seule. Ce rapport décrit les
> artefacts versionnés à cette révision, pas une base de données en production
> ou un état runtime.

## Vue d’ensemble

Le modèle est réparti entre neuf bases PostgreSQL associées à des services
configurés avec datasource et migrations Flyway : Auth, Organization, CRM,
Catalog, Billing, Scheduling, Content, Email et Audit. Les migrations
inspectées déclarent 19 tables. Une dixième base, `jeroka_docs`, apparaît dans
le script de création des bases, mais aucune migration de schéma ni datasource
associée n’a été trouvée dans le périmètre inspecté. Ce dernier point est une
limite de preuve, pas une conclusion sur l’absence de stockage.

Les frontières entre bases sont importantes : les UUID comme `company_id`,
`person_id` et `user_id` servent souvent de références logiques, sans
contrainte SQL `FOREIGN KEY`. Les seuls liens physiques déclarés par les
migrations sont le jeton de rafraîchissement vers l’utilisateur Auth et trois
liens Organization vers `companies`.

## Diagramme ER — relations SQL déclarées

```mermaid
erDiagram
  AUTH_USERS ||--o{ AUTH_REFRESH_TOKENS : "user_id FK"
  ORG_COMPANIES ||--o{ ORG_COMPANY_SOCIAL_CREDENTIALS : "company_id FK"
  ORG_COMPANIES ||--o{ ORG_USERS : "company_id FK"
  ORG_COMPANIES ||--o{ ORG_OAUTH_GOOGLE_STATE : "company_id FK"

  AUTH_SIGNING_KEYS {
    VARCHAR kid PK
  }
  AUTH_USERS {
    UUID id PK
    UUID company_id
    VARCHAR email
  }
  AUTH_REFRESH_TOKENS {
    UUID id PK
    UUID user_id FK
    VARCHAR token_hash
  }
  ORG_COMPANIES {
    UUID id PK
    VARCHAR name
    JSONB settings
  }
  ORG_COMPANY_SOCIAL_CREDENTIALS {
    UUID id PK
    UUID company_id FK
    VARCHAR platform
  }
  ORG_USERS {
    UUID id PK
    UUID company_id FK
    VARCHAR email
  }
  ORG_OAUTH_GOOGLE_STATE {
    VARCHAR state PK
    UUID company_id FK
  }
  CRM_PERSONS {
    UUID id PK
    UUID company_id
    VARCHAR email
  }
  CRM_MESSAGES {
    UUID id PK
    UUID company_id
    UUID person_id
  }
  CATALOG_PRODUCTS {
    UUID id PK
    UUID company_id
    VARCHAR sku
  }
  BILLING_QUOTES {
    UUID id PK
    UUID company_id
    UUID person_id
  }
  BILLING_INVOICES {
    UUID id PK
    UUID company_id
    UUID quote_id
  }
  SCHEDULING_APPOINTMENTS {
    UUID id PK
    UUID user_id
    UUID person_id
  }
  CONTENT_PUBLICATIONS {
    UUID id PK
    UUID company_id
    VARCHAR slug
  }
  CONTENT_ORDERS {
    UUID id PK
    UUID company_id
    UUID client_id
  }
  EMAIL_LABEL_PREFERENCES {
    UUID id PK
    UUID user_id
    VARCHAR label_id
  }
  EMAIL_SENDERS {
    UUID id PK
    UUID user_id
    VARCHAR email
  }
  EMAIL_SYNC_JOBS {
    UUID id PK
    UUID user_id
    VARCHAR status
  }
  AUDIT_HISTORY_LOGS {
    UUID id PK
    VARCHAR topic
    UUID event_id
  }
```

**Légende :** `PK` est une clé primaire et `FK` une contrainte SQL
`REFERENCES` explicite. Les tables préfixées par leur domaine sont dans des
bases distinctes ; le diagramme ne relie pas les identifiants qui ne sont que
des UUID sans contrainte déclarée.

## Inventaire des tables et colonnes

Les types et clés ci-dessous viennent des migrations Flyway. Les colonnes sont
listées avec leur type PostgreSQL ; `PK`, `FK`, `NN` (NOT NULL) et contraintes
uniques ou CHECK utiles sont précisés. Les valeurs par défaut sont présentes
dans les migrations, mais ne sont pas exhaustivement reproduites ici.

### `jeroka_auth`

- **`auth_signing_keys`** — `kid VARCHAR(128) PK`, `public_pem TEXT NN`,
  `private_pem TEXT NN`, `status VARCHAR(32) NN`, `created_at TIMESTAMPTZ NN`.
  `microservices/auth-service/src/main/resources/db/migration/V1__auth_signing_keys.sql#L1-L7`.
- **`users`** — `id UUID PK`, `company_id UUID NN`, `email VARCHAR(255) NN`,
  `password_hash VARCHAR(255) NN`, `first_name VARCHAR(100) NN`,
  `last_name VARCHAR(100) NN`, `role VARCHAR(50) NN`,
  `is_active BOOLEAN NN`, `created_at TIMESTAMPTZ NN`,
  `updated_at TIMESTAMPTZ NN`. Contrainte unique `(company_id, email)`.
  `company_id` n’a pas de FK dans cette base.
  `microservices/auth-service/src/main/resources/db/migration/V2__users_and_refresh_tokens.sql#L1-L14`.
- **`refresh_tokens`** — `id UUID PK`, `user_id UUID NN FK → users.id`,
  `token_hash VARCHAR(255) NN`, `expires_at TIMESTAMPTZ NN`,
  `is_revoked BOOLEAN NN`, `created_at TIMESTAMPTZ NN`. La FK supprime les
  jetons en cascade lorsque l’utilisateur est supprimé.
  `microservices/auth-service/src/main/resources/db/migration/V2__users_and_refresh_tokens.sql#L16-L23`.

### `jeroka_organization`

- **`companies`** — `id UUID PK`, `name VARCHAR(255) NN`,
  `legal_name VARCHAR(255)`, `siret VARCHAR(14)`, `vat_number VARCHAR(50)`,
  `address_line1 VARCHAR(255)`, `address_line2 VARCHAR(255)`,
  `city VARCHAR(100)`, `postal_code VARCHAR(20)`, `country VARCHAR(100)`,
  `phone VARCHAR(20)`, `email VARCHAR(255)`, `website VARCHAR(255)`,
  `logo_url TEXT`, `description TEXT`, `industry VARCHAR(100)`,
  `size VARCHAR(50)`, `status VARCHAR(20)`, `subscription_plan VARCHAR(50)`,
  `subscription_expires_at TIMESTAMPTZ`, `max_users INTEGER`,
  `max_persons INTEGER`, `max_storage_mb INTEGER`, `settings JSONB`,
  `billing_info JSONB`, `google_calendar_id VARCHAR(255)`,
  `google_mail_id VARCHAR(255)`, `google_drive_folder_id VARCHAR(255)`,
  `created_at TIMESTAMPTZ NN`, `updated_at TIMESTAMPTZ NN`.
  `microservices/organization-service/src/main/resources/db/migration/V1__organization_companies.sql#L4-L35`.
- **`company_social_credentials`** — `id UUID PK`, `user_id UUID`,
  `company_id UUID NN FK → companies.id`, `platform VARCHAR(20) NN`,
  `encrypted_credentials JSONB NN`, `is_active BOOLEAN NN`,
  `expires_at TIMESTAMPTZ`, `last_used_at TIMESTAMPTZ`,
  `created_at TIMESTAMPTZ NN`, `updated_at TIMESTAMPTZ NN`. CHECK sur
  `platform` : `meta`, `linkedin`, `twitter`, `site web`, `google`.
  `microservices/organization-service/src/main/resources/db/migration/V2__organization_company_social_credentials.sql#L2-L14`.
- **`users`** — `id UUID PK`, `company_id UUID NN FK → companies.id`,
  `email VARCHAR(255) NN`, `password_hash VARCHAR(255) NN`,
  `first_name VARCHAR(100) NN`, `last_name VARCHAR(100) NN`,
  `phone VARCHAR(20)`, `avatar_url TEXT`,
  `google_calendar_id VARCHAR(255)`, `google_mail_id VARCHAR(255)`,
  `google_drive_folder_id VARCHAR(255)`, `role VARCHAR(50)`,
  `is_active BOOLEAN`, `is_company_admin BOOLEAN`,
  `last_login TIMESTAMPTZ`, `email_verified BOOLEAN`,
  `email_verification_token VARCHAR(255)`,
  `password_reset_token VARCHAR(255)`,
  `password_reset_expires TIMESTAMPTZ`, `permissions JSONB`,
  `created_at TIMESTAMPTZ NN`, `updated_at TIMESTAMPTZ NN`.
  CHECK sur `role` (`admin`, `manager`, `user`, `viewer`) et contrainte
  unique `(company_id, email)`.
  `microservices/organization-service/src/main/resources/db/migration/V3__organization_users.sql#L2-L26`.
- **`oauth_google_state`** — `state VARCHAR(64) PK`, `user_id UUID NN`,
  `company_id UUID NN FK → companies.id`, `created_at TIMESTAMPTZ NN`.
  `microservices/organization-service/src/main/resources/db/migration/V4__oauth_google_state.sql#L2-L7`.

### `jeroka_crm`

- **`persons`** — `id UUID PK`, `company_id UUID NN`, `type VARCHAR(20)`,
  `type_client VARCHAR(20)`, `first_name VARCHAR(100)`,
  `last_name VARCHAR(100)`, `company_name VARCHAR(200)`,
  `email VARCHAR(255) NN`, `phone VARCHAR(20)`, `mobile VARCHAR(20)`,
  `address_line1 VARCHAR(255)`, `address_line2 VARCHAR(255)`,
  `city VARCHAR(100)`, `postal_code VARCHAR(20)`, `country VARCHAR(100)`,
  `siret VARCHAR(14)`, `vat_number VARCHAR(50)`, `website VARCHAR(255)`,
  `notes TEXT`, `avatar_url TEXT`, `status VARCHAR(20)`, `source VARCHAR(50)`,
  `tags TEXT[]`, `custom_fields JSONB`, `created_at TIMESTAMPTZ NN`,
  `updated_at TIMESTAMPTZ NN`. Contrainte unique `(company_id, email)`.
  `microservices/crm-service/src/main/resources/db/migration/V1__crm_persons.sql#L4-L32`.
- **`messages`** — `id UUID PK`, `company_id UUID NN`,
  `first_name VARCHAR(100) NN`, `last_name VARCHAR(100) NN`,
  `email VARCHAR(255) NN`, `phone VARCHAR(20)`, `company VARCHAR(255)`,
  `subject VARCHAR(500) NN`, `message TEXT NN`, `prompt TEXT`, `response TEXT`,
  `status VARCHAR(20)`, `priority VARCHAR(10)`, `source VARCHAR(20)`,
  `tags JSONB`, `ip_address INET`, `user_agent TEXT`, `referrer TEXT`,
  `person_id UUID`, `created_at TIMESTAMPTZ NN`,
  `updated_at TIMESTAMPTZ NN`, `read_at TIMESTAMPTZ`,
  `replied_at TIMESTAMPTZ`. Le commentaire de migration décrit `person_id` comme
  référence vers `persons`, mais aucune FK SQL ne la contraint.
  `microservices/crm-service/src/main/resources/db/migration/V2__crm_messages.sql#L1-L26`.

### `jeroka_catalog`

- **`products`** — `id UUID PK`, `company_id UUID NN`, `name VARCHAR(255) NN`,
  `description TEXT`, `short_description VARCHAR(500)`, `sku VARCHAR(100) NN`,
  `category VARCHAR(100)`, `price_ht DECIMAL(10,2) NN`,
  `vat_number DECIMAL(5,2)`, `cost_price DECIMAL(10,2)`,
  `stock_quantity INTEGER`, `min_stock_level INTEGER`, `unit VARCHAR(20)`,
  `is_active BOOLEAN NN`, `created_at TIMESTAMPTZ NN`,
  `updated_at TIMESTAMPTZ NN`. Contrainte unique `(company_id, sku)`.
  `company_id` est logique, sans FK SQL.
  `microservices/catalog-service/src/main/resources/db/migration/V1__catalog_products.sql#L4-L22`.

### `jeroka_billing`

- **`quotes`** — `id UUID PK`, `company_id UUID NN`,
  `quote_number VARCHAR(50) NN`, `person_id UUID NN`, `status VARCHAR(20)`,
  `title VARCHAR(255)`, `description TEXT`, `subtotal_ht DECIMAL(10,2)`,
  `discount_percent DECIMAL(5,2)`, `discount_amount DECIMAL(10,2)`,
  `total_ht DECIMAL(10,2)`, `total_vat DECIMAL(10,2)`,
  `total_ttc DECIMAL(10,2)`, `valid_until DATE`, `notes TEXT`,
  `payment_terms VARCHAR(255)`, `created_at TIMESTAMPTZ NN`,
  `updated_at TIMESTAMPTZ NN`. Unique `(company_id, quote_number)`.
- **`invoices`** — `id UUID PK`, `company_id UUID NN`,
  `invoice_number VARCHAR(50) NN`, `quote_id UUID`, `person_id UUID NN`,
  `status VARCHAR(20)`, `title VARCHAR(255)`, `description TEXT`,
  `subtotal_ht DECIMAL(10,2)`, `discount_percent DECIMAL(5,2)`,
  `discount_amount DECIMAL(10,2)`, `total_ht DECIMAL(10,2)`,
  `total_vat DECIMAL(10,2)`, `total_ttc DECIMAL(10,2)`,
  `amount_paid DECIMAL(10,2)`, `amount_due DECIMAL(10,2)`,
  `issue_date DATE NN`, `due_date DATE`, `payment_terms VARCHAR(255)`,
  `payment_method VARCHAR(50)`, `notes TEXT`, `paid_at TIMESTAMPTZ`,
  `created_at TIMESTAMPTZ NN`, `updated_at TIMESTAMPTZ NN`.
  Unique `(company_id, invoice_number)`. `quote_id` et `person_id` n’ont pas
  de FK dans le DDL.

  `microservices/billing-service/src/main/resources/db/migration/V1__billing_quotes_invoices.sql#L4-L56`.

### `jeroka_scheduling`

- **`appointments`** — `id UUID PK`, `user_id UUID NN`, `person_id UUID`,
  `google_event_id VARCHAR(255)`, `status VARCHAR(20)`,
  `start_time TIMESTAMPTZ NN`, `end_time TIMESTAMPTZ NN`, `notes TEXT`,
  `created_at TIMESTAMPTZ NN`, `updated_at TIMESTAMPTZ NN`.
  `user_id` et `person_id` sont des UUID sans FK SQL.
  `microservices/scheduling-service/src/main/resources/db/migration/V1__scheduling_appointments.sql#L1-L15`.

### `jeroka_content`

- **`publications`** — `id UUID PK`, `company_id UUID NN`,
  `title VARCHAR(255) NN`, `content TEXT NN`, `excerpt VARCHAR(500)`,
  `featured_image TEXT`, `type VARCHAR(50)`, `status VARCHAR(20)`,
  `category VARCHAR(100)`, `slug VARCHAR(255) NN`, `view_count INTEGER`,
  `like_count INTEGER`, `share_count INTEGER`, `scheduled_at TIMESTAMPTZ`,
  `published_at TIMESTAMPTZ`, `seo_title VARCHAR(255)`,
  `seo_description TEXT`, `created_at TIMESTAMPTZ NN`,
  `updated_at TIMESTAMPTZ NN`. Unique `(company_id, slug)`.
- **`orders`** — `id UUID PK`, `company_id UUID NN`,
  `order_number VARCHAR(50) NN`, `client_id UUID NN`, `status VARCHAR(30) NN`,
  `client_json TEXT NN`, `items_json TEXT NN`, `shipping_address_json TEXT`,
  `billing_address_json TEXT`, `payment_method VARCHAR(50)`, `notes TEXT`,
  `tracking_number VARCHAR(120)`, `subtotal_ht NUMERIC(12,2) NN`,
  `tax_amount NUMERIC(12,2) NN`, `shipping_amount NUMERIC(12,2) NN`,
  `discount_amount NUMERIC(12,2) NN`, `total_amount NUMERIC(12,2) NN`,
  `created_at TIMESTAMPTZ NN`, `updated_at TIMESTAMPTZ NN`.
  Index unique `(company_id, order_number)`. `client_id` and the JSON text
  fields do not declare SQL foreign keys or JSON types.

  `microservices/content-service/src/main/resources/db/migration/V1__content_publications.sql#L4-L25`
  et `microservices/content-service/src/main/resources/db/migration/V2__content_orders.sql#L1-L24`.

### `jeroka_email`

- **`email_label_preferences`** — `id UUID PK`, `user_id UUID NN`,
  `label_id VARCHAR(255) NN`, `download_attachments BOOLEAN NN`,
  `created_at TIMESTAMPTZ`, `updated_at TIMESTAMPTZ`. Unique
  `(user_id, label_id)`.
- **`email_senders`** — `id UUID PK`, `user_id UUID NN`,
  `email VARCHAR(255) NN`, `name VARCHAR(255)`, `label_id VARCHAR(255)`,
  `created_at TIMESTAMPTZ`, `updated_at TIMESTAMPTZ`. Unique
  `(user_id, email)`.
- **`email_sync_jobs`** — `id UUID PK`, `user_id UUID NN`,
  `status VARCHAR(32) NN`, `requested_at TIMESTAMPTZ NN`,
  `started_at TIMESTAMPTZ`, `completed_at TIMESTAMPTZ`, `error_message TEXT`,
  `mode VARCHAR(32)`, `count_limit INTEGER`, `date_from VARCHAR(32)`,
  `date_to VARCHAR(32)`, `include_attachments BOOLEAN`,
  `auto_analyze BOOLEAN`, `new_emails INTEGER`,
  `downloaded_attachments INTEGER`, `unique_senders INTEGER`.
  Les UUID `user_id` n’ont pas de FK déclarée.

  `microservices/email-service/src/main/resources/db/migration/V1__email_service_schema.sql#L3-L48`.

### `jeroka_audit`

- **`history_logs`** — `id UUID PK`, `topic VARCHAR(255) NN`,
  `event_id UUID`, `correlation_id VARCHAR(255)`, `payload TEXT`,
  `created_at TIMESTAMPTZ NN`. `event_id` n’a pas de FK déclarée.
  `microservices/audit-service/src/main/resources/db/migration/V1__audit_history_logs.sql#L1-L8`.

## Relations et conventions à retenir

- **Relations physiques :** `auth.refresh_tokens.user_id → auth.users.id`;
  `organization.company_social_credentials.company_id`,
  `organization.users.company_id` et
  `organization.oauth_google_state.company_id` pointent vers
  `organization.companies.id`. Les quatre clés sont explicites dans les
  migrations ; les suppressions en cascade sont déclarées pour ces quatre
  références.
- **Identifiants logiques :** `company_id`, `user_id` et `person_id` réapparaissent
  dans plusieurs bases, sans FK inter-base dans les migrations. Les UUID
  ressemblants ne prouvent pas à eux seuls une relation applicative complète.
- **Noms identiques, modèles séparés :** `auth.users` et
  `organization.users` vivent dans deux bases distinctes. Ne pas les fusionner
  dans un diagramme ou un modèle d’ORM.
- **JSON et texte :** `custom_fields`, `permissions`, `settings`,
  `billing_info`, `encrypted_credentials` et plusieurs tags sont `JSONB`;
  `client_json`, `items_json` et les adresses de commande sont des colonnes
  `TEXT` dans la migration Content, pas des colonnes JSON PostgreSQL.
- **Contraintes notables :** unicités métier par entreprise sur les emails CRM
  et Organization, SKU Catalog, numéros de devis/factures Billing, slug Content
  et numéro de commande. Les migrations Organization ajoutent des CHECK sur
  `platform` et `role`.

## Sources, couverture et limites

Sources versionnées examinées dans le checkout Jeroka à la révision indiquée :
Les chemins et numéros de ligne ci-dessous sont relatifs à la racine de ce
checkout, non à AgentJ.

- Migrations Flyway sous `microservices/*-service/src/main/resources/db/migration/`
  pour les neuf services persistants, plus leurs fichiers `application.yml` :
  `auth-service/src/main/resources/application.yml#L4-L18`,
  `organization-service/src/main/resources/application.yml#L4-L14`,
  `crm-service/src/main/resources/application.yml#L4-L14`,
  `catalog-service/src/main/resources/application.yml#L4-L14`,
  `billing-service/src/main/resources/application.yml#L4-L14`,
  `scheduling-service/src/main/resources/application.yml#L4-L14`,
  `content-service/src/main/resources/application.yml#L4-L14`,
  `email-service/src/main/resources/application.yml#L4-L18` et
  `audit-service/src/main/resources/application.yml#L8-L14`. Ces configurations
  déclarent PostgreSQL, Flyway activé et `ddl-auto: validate`. Seules les
  configurations utiles au nom de base et au mode de migration ont été
  utilisées ; aucune valeur de secret ou de mot de passe n’est reproduite.
- Entités JPA et repositories Java sous `microservices/`. La recherche a trouvé
  18 entités annotées pour 19 tables SQL ; aucune entité JPA `refresh_tokens`
  n’a été identifiée dans cette recherche ciblée. Le chemin de persistance de
  cette table n’est donc pas établi ici. Les relations du diagramme viennent
  des `REFERENCES` du DDL, pas d’une supposition à partir des annotations ORM.
- `microservices/sql/init/00-create-databases.sql#L7-L16` liste dix bases,
  dont `jeroka_docs`.
- `microservices/sql/init/10-create-tables-all.sql#L39-L123` est le bloc
  Organization du script d’initialisation consolidé. Il contient les tables
  principales, mais ne déclare pas `oauth_google_state`, alors que la migration
  Flyway `V4__oauth_google_state.sql` la crée. Ces sources ne sont donc pas
  strictement synchronisées au moment de la révision ; le schéma runtime n’a
  pas été vérifié.
- La configuration `docs-service/src/main/resources/application.yml` ne
  présente pas de datasource ni de bloc Flyway dans le fichier inspecté et
  aucune migration `docs` n’a été trouvée dans la recherche des migrations.
  La création de `jeroka_docs` seule ne permet pas de déduire son usage ni son
  contenu.

Aucune connexion à une base, commande SQL, migration, conteneur, seed ou donnée
métier n’a été exécuté ou consulté. Les index ne sont pas exhaustivement
inventoriés. Les champs réels et leur état de remplissage en production, les
relations applicatives non matérialisées en FK, et la synchronisation effective
des scripts d’initialisation ne sont pas vérifiés.
