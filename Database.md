# `users`

Column | Type | Constraints
-- | -- | --
id | UUID | PK
email | TEXT | NOT NULL, UNIQUE
name | TEXT | NULLABLE
created_at | TIMESTAMP | DEFAULT NOW()

# `events`

Column | Type | Constraints
-- | -- | --
id | UUID | PK
name | TEXT | NOT NULL
start_time | TIMESTAMP | NOT NULL
end_time | TIMESTAMP | NOT NULL
submission_start_time | TIMESTAMP | NOT NULL
submission_end_time | TIMESTAMP | NOT NULL
address | TEXT | NULLABLE
contact_phone | TEXT | NULLABLE
contact_email | TEXT | NULLABLE
legal_name | TEXT | NULLABLE
siret | TEXT | NULLABLE
siren | TEXT | NULLABLE
tva | TEXT | NULLABLE
d_and_b | TEXT | NULLABLE
nace | TEXT | NULLABLE
naf | TEXT | NULLABLE
duns | TEXT | NULLABLE
iban | TEXT | NULLABLE
bic | TEXT | NULLABLE
rib_url | TEXT | NULLABLE
created_at | TIMESTAMP | DEFAULT NOW()

# `event_permissions`

Column | Type | Constraints
-- | -- | --
event_id | UUID | PK, FK → events(id)
user_id | UUID | PK, FK → users(id)
can_edit | BOOL | DEFAULT TRUE

# `sponsoring_options`

Column | Type | Constraints
-- | -- | --
id | UUID | PK
event_id | UUID | FK → events(id)
name | TEXT | NOT NULL
description | TEXT | NULLABLE
price | INT | NULLABLE

# `sponsoring_packs`

Column | Type | Constraints
-- | -- | --
id | UUID | PK
event_id | UUID | FK → events(id)
name | TEXT | NOT NULL
max_quantity | INT | NULLABLE

# pack_options

Column | Type | Constraints
-- | -- | --
pack_id | UUID | PK, FK → sponsoring_packs(id)
option_id | UUID | PK, FK → sponsoring_options(id)

# `companies`

Column | Type | Constraints
-- | -- | --
id | UUID | PK
name | TEXT | NOT NULL
description | TEXT | NULLABLE
site_url | TEXT | NULLABLE
logo_url_base | TEXT | NULLABLE
created_at | TIMESTAMP | DEFAULT NOW()

# `company_subscriptions`

Colonne | Type | Contraintes
-- | -- | --
id | UUID (PK) | not null
event_id | UUID | FK → events(id)
company_id | UUID | FK → companies(id)
phone | TEXT | nullable
language | TEXT | not null
first_pack_id | UUID | FK → sponsoring_packs(id)
second_pack_id | UUID | FK → sponsoring_packs(id), nullable
created_at | TIMESTAMP | default NOW()

# `company_emails`

Column | Type | Constraints
-- | -- | --
id | UUID | PK
company_subscription_id | UUID | FK → company_subscriptions(id)
email | TEXT | NOT NULL

# `company_socials`

Column | Type | Constraints
-- | -- | --
id | UUID | PK
company_id | UUID | FK → companies(id)
type | TEXT | ENUM (linkedin, x, etc.)
url | TEXT | NOT NULL

# `event_partners`

Column | Type | Constraints
-- | -- | --
id | UUID | PK
event_id | UUID | FK → events(id)
company_id | UUID | FK → companies(id)
selected_pack_id | UUID | FK → sponsoring_packs(id), NULLABLE
suggestion_pack_id | UUID | FK → sponsoring_packs(id), NULLABLE
status | TEXT | ENUM: pending, suggested, etc.
token | TEXT | UNIQUE, NOT NULL
suggestion_sent_at | TIMESTAMP | NULLABLE
approved_at | TIMESTAMP | NULLABLE
declined_at | TIMESTAMP | NULLABLE
validated_at | TIMESTAMP | NULLABLE
created_at | TIMESTAMP | DEFAULT NOW()

# `partner_options`

Column | Type | Constraints
-- | -- | --
partner_id | UUID | PK, FK → event_partners(id)
option_id | UUID | PK, FK → sponsoring_options(id)

# `invoices`

Column | Type | Constraints
-- | -- | --
id | UUID | PK
partner_id | UUID | FK → event_partners(id)
name | TEXT | NOT NULL
address | TEXT | NOT NULL
siret | TEXT | NULLABLE
po | TEXT | NULLABLE
contact_display_name | TEXT | NOT NULL
contact_role | TEXT | NOT NULL
invoice_pdf_url | TEXT | NULLABLE
convention_pdf_url | TEXT | NULLABLE
status | TEXT | ENUM: pending, sent, paid
created_at | TIMESTAMP | DEFAULT NOW()

# `ticket_tarifs`

Column | Type | Constraints
-- | -- | --
id | UUID | PK
event_id | UUID | FK → events(id)
name | TEXT | NOT NULL
description | TEXT | NULLABLE
price | INT | NOT NULL

# `tickets`

Column | Type | Constraints
-- | -- | --
id | UUID | PK
partner_id | UUID | FK → event_partners(id)
first_name | TEXT | NOT NULL
last_name | TEXT | NOT NULL
email | TEXT | NOT NULL
tarif_id | UUID | FK → ticket_tariffs(id)
created_at | TIMESTAMP | DEFAULT NOW()

# `partner_speakers`

Column | Type | Constraints
-- | -- | --
id | UUID | PK
partner_id | UUID | FK → event_partners(id)
display_name | TEXT | NOT NULL
photo_url | TEXT | NULLABLE
role | TEXT | NULLABLE
speaker_url | TEXT | NULLABLE

# `partner_flyers`

Column | Type | Constraints
-- | -- | --
id | UUID | PK
partner_id | UUID | FK → event_partners(id)
type | TEXT | ENUM: company, speaker
speaker_id | UUID | FK → partner_speakers(id), NULLABLE
file_url | TEXT | NOT NULL

# `booths`

Column | Type | Constraints
-- | -- | --
id | UUID | PK
event_id | UUID | FK → events(id)
label | TEXT | NOT NULL
zone | TEXT | NULLABLE
size | TEXT | NULLABLE

# `booth_assignment`

Column | Type | Constraints
-- | -- | --
booth_id | UUID | PK, FK → booths(id)
partner_id | UUID | PK, FK → event_partners(id)