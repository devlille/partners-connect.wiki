# `users`

Colonne | Type | Contraintes
-- | -- | --
id | UUID (PK) | not null
email | TEXT | unique, not null
name | TEXT | nullable
created_at | TIMESTAMP | default NOW()

# `events`

Colonne | Type | Contraintes
-- | -- | --
id | UUID (PK) | not null
name | TEXT | not null
start_date | DATE | not null
end_date | DATE | not null
subscription_start | DATE | not null
subscription_end | DATE | not null
location | TEXT | not null
created_at | TIMESTAMP | default NOW()

# `event_permissions`

Colonne | Type | Contraintes
-- | -- | --
user_id | UUID | FK → users(id), PK (composite)
event_id | UUID | FK → events(id), PK (composite)
can_edit | BOOLEAN | default true

# `sponsoring_packs`

Colonne | Type | Contraintes
-- | -- | --
id | UUID (PK) | not null
event_id | UUID | FK → events(id)
name | TEXT | not null
max_quantity | INT | nullable
created_at | TIMESTAMP | default NOW()

# `sponsoring_options`

Colonne | Type | Contraintes
-- | -- | --
id | UUID (PK) | not null
pack_id | UUID | FK → sponsoring_packs(id)
name | TEXT | not null
price | INT | nullable (ou 0 si gratuit)
description | TEXT | nullable

# `company_subscriptions`

Colonne | Type | Contraintes
-- | -- | --
id | UUID (PK) | not null
event_id | UUID | FK → events(id)
company_name | TEXT | not null
phone | TEXT | nullable
first_pack_id | UUID | FK → sponsoring_packs(id)
second_pack_id | UUID | FK → sponsoring_packs(id), nullable
created_at | TIMESTAMP | default NOW()

# `company_contacts`

Colonne | Type | Contraintes
-- | -- | --
id | UUID (PK) | not null
subscription_id | UUID | FK → company_subscriptions(id)
email | TEXT | not null
name | TEXT | nullable