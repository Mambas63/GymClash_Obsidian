---
tags:
  - gymclash
  - datenbank
  - supabase
  - postgresql
  - dokumentation
stand: 2026-12-11
autor: Yunus
---
# 🗄️ GymClash – Datenbank-Dokumentation

> [!info] Architektur-Überblick *(Stand nach Belagerung, ON-115, ON-56 & ON-100)*
> Die Datenbank von **GymClash** läuft auf **PostgreSQL (Supabase)** im Schema `public` und umfasst **19 physische Tabellen**, **4 Views**, **2 Custom Enums** (4 Werte), **4 Trigger**, **10 Funktionen** (4 Trigger-Funktionen, 1 Cronjob-Funktion + 5 RPC-Funktionen), **1 `pg_cron`-Job**, rund **66 Constraints**, **36 Indizes** sowie **9 aktive RLS-Policies** (RLS ist auf allen 19 Tabellen aktiviert). Zentrale Spiellogik wie Quest-Fortschritte, Belohnungs-Claims, Bootcamp-Trainings, Truppen-Stationierung, Belagerungs-Auswertung, Kampfhistorie, Live-Kräftebalken und sichere Shop-Käufe wird über Trigger, Views, Cronjobs und Stored Procedures (RPCs) direkt in PostgreSQL abgewickelt.
>
> *(Die Summen zu Constraints, Indizes, Triggern und Funktionen sind ausgehend vom letzten Export + den durchgeführten Ticket-Änderungen fortgeschrieben; die 3 mit `[prüfen]` markierten Punkte lassen sich per Supabase-Kurzcheck final abgleichen.)*

---

## 🗺️ Entity-Relationship-Diagramm (ER-Diagramm)

```mermaid
erDiagram
    factions ||--o{ User : "hat_Mitglieder"
    factions ||--o{ map_nodes : "kontrolliert"
    auth_users ||--o| admins : "hat_Admin_Rechte"
    map_nodes ||--o{ admins : "zugewiesen_an"
    User ||--o{ Avatar : "besitzt"
    User ||--o{ user_settings : "konfiguriert"
    User ||..o{ GymProgress : "user_id_kein_FK"
    User ||..o{ user_quests : "user_id_kein_FK"
    quests ||--o{ user_quests : "definiert"
    User ||--o{ golden_hours : "erstellt"
    User ||--o{ stationed_troops : "stationiert"
    map_nodes ||--o{ stationed_troops : "haelt_Truppen"
    User ||--o| troop_reserves : "hat_Reserve"
    User ||--o{ troop_deployments : "entsendet"
    map_nodes ||--o{ troop_deployments : "Ziel_Node"
    User ||--o{ bootcamp_trainings : "trainiert_im_Bootcamp"
    map_nodes ||--o{ battle_logs : "Kampfort"
    User ||--o{ battle_logs : "Haupt_Angreifer"
    User ||--o{ battle_logs : "Haupt_Verteidiger"
    factions ||--o{ battle_logs : "Angreifer_Fraktion"
    factions ||--o{ battle_logs : "Verteidiger_Fraktion"
    factions ||--o{ battle_logs : "Sieger_Fraktion"
    User ||--o| user_wallets : "besitzt_Wallet"
    User ||--o{ user_inventory : "besitzt_Items"
    shop_items ||--o{ user_inventory : "liegt_in"
    User ||--o{ shop_purchases : "kauft"
    shop_items ||--o{ shop_purchases : "wurde_gekauft"

    auth_users {
        uuid id PK
    }

    User {
        uuid id PK
        varchar Username UK
        varchar Email UK
        varchar PasswordHash
        timestamptz created_at
        boolean TrainingReminders
        boolean UsageDataSharing
        boolean FirstLogin
        int faction_id FK
    }

    factions {
        int id PK
        text name
        text color_hex
        timestamptz created_at
    }

    Avatar {
        bigint AvatarID PK
        varchar AvatarName UK
        bigint Level
        bigint XP
        bigint Strength
        bigint Stamina
        uuid UserID FK
    }

    user_settings {
        uuid user_id FK
        boolean training_reminders
        boolean usage_data_sharing
    }

    admins {
        uuid user_id PK,FK
        uuid assigned_node_id FK
        timestamptz created_at
    }

    GymProgress {
        bigint TrainingID PK
        bigint XP
        uuid user_id
        timestamptz completed_at
        int duration_seconds
        text_array exercises
    }

    quests {
        uuid id PK
        text title
        text description
        text type
        int target_amount
        int reward_xp
        timestamptz created_at
    }

    user_quests {
        uuid user_id PK
        uuid quest_id PK,FK
        int current_progress
        boolean is_completed
        boolean is_claimed
        timestamptz claimed_at
        int earned_xp
    }

    golden_hours {
        uuid id PK
        text session_name
        date session_date
        time start_time
        time end_time
        numeric xp_multiplier
        uuid created_by FK
        timestamptz created_at
    }

    map_nodes {
        uuid id PK
        text name
        float8 latitude
        float8 longitude
        node_type node_type
        node_status status
        timestamptz created_at
        text brand
        text postal_code
        text address
        boolean has_xp_boost
        timestamptz boost_end_time
        int controlling_faction_id FK
        timestamptz siege_started_at
        timestamptz siege_ends_at
    }

    stationed_troops {
        uuid user_id PK,FK
        uuid map_node_id PK,FK
        int troop_count
        timestamptz updated_at
    }

    troop_reserves {
        uuid user_id PK,FK
        int available_troops
        timestamptz updated_at
        int troop_level
        text troop_status
    }

    troop_deployments {
        uuid id PK
        uuid user_id FK
        uuid map_node_id FK
        int troop_count
        timestamptz placed_at
        timestamptz ready_at
    }

    bootcamp_trainings {
        uuid id PK
        uuid user_id FK
        int troop_count
        timestamptz started_at
        timestamptz ends_at
        text status
    }

    battle_logs {
        uuid id PK
        uuid gym_id FK
        text gym_name_snapshot
        uuid attacker_user_id FK
        int attacker_faction_id FK
        uuid defender_user_id FK
        int defender_faction_id FK
        int winner_faction_id FK
        text outcome
        int attacker_troops_lost
        int defender_troops_lost
        timestamptz ended_at
    }

    user_wallets {
        uuid user_id PK,FK
        int gym_coins
        timestamptz updated_at
    }

    shop_items {
        text id PK
        text name
        text effect_summary
        text description
        text icon
        int price
        text item_type
        int effect_value
        boolean is_purchasable
        boolean is_active
        int sort_order
    }

    user_inventory {
        uuid user_id PK,FK
        text item_id PK,FK
        int quantity
        timestamptz updated_at
    }

    shop_purchases {
        uuid id PK
        uuid user_id FK
        text item_id FK
        int price_paid
        timestamptz purchased_at
    }
```

*(Gestrichelte Linien = logische Verknüpfung ohne Foreign-Key-Constraint in PostgreSQL.)*

---

## 🏷️ Custom Enums (2)

| Enum-Typ | Erlaubte Werte (Reihenfolge) | Verwendet in |
| :--- | :--- | :--- |
| `node_status` | `peaceful`, `under_attack` | `map_nodes.status` |
| `node_type` | `main_gym`, `outpost` | `map_nodes.node_type` |

---

## 📋 Physische Tabellen (19)

### Modul 1: Core, Profil & Authentifizierung

#### 1. `User`
Zentrale Benutzertabelle für Registrierung, Authentifizierung und Fraktionszugehörigkeit. *(Ergänzt um Trigger `trg_user_create_wallet` für automatische Wallet-Erstellung – [[ON-100 – GymCoins-Kontostand]].)*

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `uuid` | `NO` | `PK`, `gen_random_uuid()` | Eindeutige Benutzer-ID |
| `Username` | `character varying` | `NO` | `UNIQUE` (`User_Username_key`) | Anzeigename des Spielers |
| `Email` | `character varying` | `NO` | `UNIQUE` (`User_Email_key`) | E-Mail-Adresse für Login und API-Zuordnung |
| `PasswordHash` | `character varying` | `NO` | `NOT NULL` | Gehashtes Passwort |
| `created_at` | `timestamp with time zone` | `NO` | `now()` | Erstellungszeitpunkt |
| `TrainingReminders` | `boolean` | `YES` | `false` | Trainings-Erinnerungen (parallel zu `user_settings`) |
| `UsageDataSharing` | `boolean` | `YES` | `false` | Einwilligung Nutzungsdaten (parallel zu `user_settings`) |
| `FirstLogin` | `boolean` | `YES` | `true` | Markiert, ob das Onboarding noch offen ist |
| `faction_id` | `integer` | `YES` | `FK -> factions(id) ON DELETE SET NULL` | Gewählte Fraktion (`NULL`, solange offen) |

#### 2. `factions`
Stammdaten der spielbaren Fraktionen.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `integer` | `NO` | `PK`, `nextval('factions_id_seq'::regclass)` | Fraktions-ID |
| `name` | `text` | `NO` | `NOT NULL` | Name der Fraktion |
| `color_hex` | `text` | `NO` | `NOT NULL` | Hex-Farbcode für Badges, Karte und Rangliste |
| `created_at` | `timestamp with time zone` | `YES` | `now()` | Erstellungszeitpunkt |

#### 3. `Avatar`
Speichert den spielbaren Charakter (RPG-Werte & Level) eines Benutzers.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `AvatarID` | `bigint` | `NO` | `PK` | Eindeutige Avatar-ID |
| `AvatarName` | `character varying` | `NO` | `UNIQUE` (`Avatar_AvatarName_key`) | Eindeutiger Name des Avatars |
| `Level` | `bigint` | `NO` | `NOT NULL` | Aktuelles Avatar-Level |
| `XP` | `bigint` | `NO` | `NOT NULL` | Erfahrungspunkte des Avatars |
| `Strength` | `bigint` | `NO` | `NOT NULL` | Stärke-Attribut |
| `Stamina` | `bigint` | `NO` | `NOT NULL` | Ausdauer-Attribut |
| `UserID` | `uuid` | `YES` | `FK -> "User"(id) ON DELETE CASCADE` | Zugehöriger Benutzer |

#### 4. `user_settings`
Speichert persönliche App- und Datenschutzeinstellungen eines Spielers.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `user_id` | `uuid` | `YES` | `FK -> "User"(id) ON DELETE CASCADE` | Zugehöriger Benutzer *(aktuell kein `PRIMARY KEY`)* |
| `training_reminders` | `boolean` | `YES` | `false` | Trainings-Erinnerungen aktiviert/deaktiviert |
| `usage_data_sharing` | `boolean` | `YES` | `false` | Einwilligung zum Teilen anonymer Nutzungsdaten |

#### 5. `admins`
Verwaltet Administratoren (verknüpft mit Supabase Auth) und ordnet sie optional einem Studio zu.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `user_id` | `uuid` | `NO` | `PK`, `FK -> auth.users(id) ON DELETE CASCADE` | Auth-Benutzer mit Admin-Rechten |
| `assigned_node_id` | `uuid` | `YES` | `FK -> map_nodes(id) ON DELETE SET NULL` | Optional zugewiesenes Studio / Territorium |
| `created_at` | `timestamp with time zone` | `NO` | `now()` | Zeitpunkt der Rechtevergabe |

---

### Modul 2: Workouts, Quests & Admin-Events

#### 6. `GymProgress`
Protokolliert abgeschlossene Workouts. Der Trigger `trg_gymprogress_update_quests` ruft beim Einfügen `update_quest_progress_on_workout()` auf.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `TrainingID` | `bigint` | `NO` | `PK` | Eindeutige Workout-ID |
| `XP` | `bigint` | `NO` | `NOT NULL` | Verdiente Trainings-XP |
| `user_id` | `uuid` | `YES` | *(kein FK-Constraint)* | Spieler, der trainiert hat *(per `idx_gym_progress_user_id` indiziert)* |
| `completed_at` | `timestamp with time zone` | `YES` | `now()` | Zeitpunkt des Workout-Abschlusses |
| `duration_seconds` | `integer` | `YES` | `0` | Trainingsdauer in Sekunden |
| `exercises` | `text[]` | `YES` | – | Array der absolvierten Übungen |

#### 7. `quests`
Definiert verfügbare tägliche (`daily`) und wöchentliche (`weekly`) Aufgaben.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `uuid` | `NO` | `PK`, `gen_random_uuid()` | Eindeutige Quest-ID |
| `title` | `text` | `NO` | `NOT NULL` | Kurztitel der Quest |
| `description` | `text` | `NO` | `NOT NULL` | Aufgabenbeschreibung |
| `type` | `text` | `NO` | `CHECK (type IN ('daily', 'weekly'))` | Quest-Typ |
| `target_amount` | `integer` | `NO` | `NOT NULL` | Zielwert zum Abschließen |
| `reward_xp` | `integer` | `NO` | `NOT NULL` | XP-Belohnung beim Einlösen |
| `created_at` | `timestamp with time zone` | `YES` | `now()` | Erstellungszeitpunkt |

#### 8. `user_quests`
Verknüpfungstabelle für Quest-Fortschritt und Belohnungs-Status pro Spieler.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `user_id` | `uuid` | `NO` | `PK` (komposit; *kein FK-Constraint*) | Zugehöriger Spieler |
| `quest_id` | `uuid` | `NO` | `PK`, `FK -> quests(id) ON DELETE CASCADE` | Zugehörige Quest |
| `current_progress` | `integer` | `NO` | `0` | Aktueller Fortschrittszähler |
| `is_completed` | `boolean` | `NO` | `false` | `true`, sobald das Ziel erreicht wurde |
| `is_claimed` | `boolean` | `NO` | `false` | `true`, sobald die Belohnung abgeholt wurde |
| `claimed_at` | `timestamp with time zone` | `YES` | – | Zeitpunkt der Belohnungsabholung |
| `earned_xp` | `integer` | `NO` | `0` | Gutgeschriebene Quest-XP |

#### 9. `golden_hours`
Verwaltet zeitlich begrenzte Bonus-Sessions mit XP-Multiplikator (Admin-Dashboard).

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `uuid` | `NO` | `PK`, `gen_random_uuid()` | Eindeutige Session-ID |
| `session_name` | `text` | `NO` | `CHECK (char_length(TRIM(session_name)) > 0)` | Bezeichnung der Golden Hour |
| `session_date` | `date` | `NO` | `NOT NULL` | Datum der Session |
| `start_time` | `time without time zone` | `NO` | `NOT NULL` | Startzeit |
| `end_time` | `time without time zone` | `NO` | `CHECK (end_time > start_time OR end_time = '00:00:00')` | Endzeit |
| `xp_multiplier` | `numeric(3,2)` | `NO` | `1.50`, `CHECK (xp_multiplier >= 1.00 AND xp_multiplier <= 10.00)` | XP-Multiplikator |
| `created_by` | `uuid` | `YES` | `FK -> "User"(id) ON DELETE SET NULL` | Admin, der die Session erstellt hat |
| `created_at` | `timestamp with time zone` | `NO` | `now()` | Erstellungszeitpunkt |

---

### Modul 3: Karte, Truppen, Bootcamp & Belagerung (inkl. ON-53, ON-31, ON-105, ON-115, ON-56)

#### 10. `map_nodes` *(erweitert um Belagerungs-Timer)*
Fitnessstudios und Territorien auf der Wien-Karte. Bei einem feindlichen Angriff werden `status = 'under_attack'` sowie die beiden Timer-Spalten für die 30-minütige Belagerung gesetzt.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `uuid` | `NO` | `PK`, `gen_random_uuid()` | Eindeutige Node-ID |
| `name` | `text` | `NO` | `NOT NULL` | Name des Standorts |
| `latitude` | `double precision` | `NO` | `NOT NULL` | Breitengrad (GPS) |
| `longitude` | `double precision` | `NO` | `NOT NULL` | Längengrad (GPS) |
| `node_type` | `node_type` | `NO` | `'outpost'::node_type` | Standorttyp (`main_gym`, `outpost`) |
| `status` | `node_status` | `NO` | `'peaceful'::node_status` | Gebietsstatus (`peaceful`, `under_attack`) |
| `created_at` | `timestamp with time zone` | `NO` | `now()` | Erstellungszeitpunkt |
| `brand` | `text` | `YES` | – | Studiokette |
| `postal_code` | `text` | `YES` | – | Postleitzahl |
| `address` | `text` | `YES` | – | Straßenadresse |
| `has_xp_boost` | `boolean` | `NO` | `false` | Lokaler XP-Boost aktiv |
| `boost_end_time` | `timestamp with time zone` | `YES` | – | Ablaufzeitpunkt des Boosts |
| `controlling_faction_id` | `integer` | `YES` | `FK -> factions(id) ON DELETE SET NULL` | Kontrollierende Fraktion |
| `siege_started_at` *(neu)* | `timestamp with time zone` | `YES` | `NULL` | Startzeitpunkt der laufenden Belagerung (`NULL`, wenn friedlich) |
| `siege_ends_at` *(neu)* | `timestamp with time zone` | `YES` | `NULL` | Ablaufzeitpunkt der 30-Minuten-Belagerung (`NULL`, wenn friedlich) |

#### 11. `stationed_troops` *(Realtime & verschärfte RLS – ON-56)*
Speichert pro Spieler und Map-Node die aktuell stationierten Verteidigungstruppen. Eingeloggte Spieler dürfen per RLS nur noch ihre eigenen Zeilen lesen; Live-Updates für den Kräftebalken laufen über einen neutralen Broadcast-Trigger (`trg_stationed_troops_notify_siege`).

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `user_id` | `uuid` | `NO` | `PK`, `FK -> "User"(id) ON DELETE CASCADE` | Spieler |
| `map_node_id` | `uuid` | `NO` | `PK`, `FK -> map_nodes(id) ON DELETE CASCADE` | Ziel-Standort |
| `troop_count` | `integer` | `NO` | `0`, `CHECK (troop_count >= 0)` | Anzahl stationierter Truppen |
| `updated_at` | `timestamp with time zone` | `NO` | `now()` | Letzte Änderung |

#### 12. `troop_reserves`
Speichert verfügbare Reserve-Truppen, deren dauerhaftes Level und Trainingsstatus pro Spieler (ON-105 & ON-31).

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `user_id` | `uuid` | `NO` | `PK`, `FK -> "User"(id) ON DELETE CASCADE` | Spieler |
| `available_troops` | `integer` | `NO` | `0`, `CHECK (available_troops >= 0)` | Freie, nicht stationierte / nicht trainierende Truppen |
| `updated_at` | `timestamp with time zone` | `NO` | `now()` | Letzte Änderung |
| `troop_level` | `integer` | `NO` | `1`, `CHECK (troop_level >= 1)` | Dauerhaftes Truppen-Level |
| `troop_status` | `text` | `NO` | `'available'`, `CHECK (troop_status IN ('available', 'training'))` | Aktueller Status der Reserve-Truppen |

#### 13. `troop_deployments`
Protokolliert zeitversetzte Entsendungen von Truppen an Map-Nodes mit Einsatzzeitpunkt (`ready_at`).

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `uuid` | `NO` | `PK`, `gen_random_uuid()` | Eindeutige Deployment-ID |
| `user_id` | `uuid` | `NO` | `FK -> "User"(id) ON DELETE CASCADE` | Entsendender Spieler |
| `map_node_id` | `uuid` | `NO` | `FK -> map_nodes(id) ON DELETE CASCADE` | Ziel-Node auf der Karte |
| `troop_count` | `integer` | `NO` | `CHECK (troop_count > 0)` | Anzahl entsendeter Truppen |
| `placed_at` | `timestamp with time zone` | `NO` | `now()` | Zeitpunkt der Entsendung |
| `ready_at` | `timestamp with time zone` | `NO` | `CHECK (ready_at >= placed_at)` | Zeitpunkt, ab dem die Truppen einsatzbereit sind |

#### 14. `bootcamp_trainings`
Persistente Bootcamp-Trainingsläufe mit Start-/Endzeitpunkt und Schutz gegen parallele aktive Trainings (ON-105).

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `uuid` | `NO` | `PK`, `gen_random_uuid()` | Eindeutige Trainings-ID |
| `user_id` | `uuid` | `NO` | `FK -> "User"(id) ON DELETE CASCADE` | Trainierender Spieler |
| `troop_count` | `integer` | `NO` | `CHECK (troop_count > 0)` | Anzahl trainierter Truppen |
| `started_at` | `timestamp with time zone` | `NO` | `now()` | Startzeitpunkt |
| `ends_at` | `timestamp with time zone` | `NO` | `CHECK (ends_at > started_at)` | Endzeitpunkt für Level-Up |
| `status` | `text` | `NO` | `'training'`, `CHECK (status IN ('training', 'completed'))` | Trainingsstatus |

- **Einzigartigkeitsgarantie:** Partieller Unique-Index `idx_bootcamp_one_active_per_user` auf `(user_id) WHERE (status = 'training')` verhindert zwei gleichzeitig laufende Bootcamp-Trainings pro Spieler direkt auf Datenbankebene.

#### 15. `battle_logs` *(neu – [[ON-115 – Battle Log]])*
Speichert jeden abgeschlossenen Belagerungskampf genau einmal (wird automatisch durch `public.finish_expired_sieges()` befüllt).

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `uuid` | `NO` | `PK`, `gen_random_uuid()` | Eindeutige Kampf-ID |
| `gym_id` | `uuid` | `NO` | `FK -> map_nodes(id) ON DELETE CASCADE` | Betroffenes Gym / Outpost |
| `gym_name_snapshot` | `text` | `NO` | `NOT NULL` | Studio-Name zum Kampfzeitpunkt (bleibt bei Umbenennung lesbar) |
| `attacker_user_id` | `uuid` | `YES` | `FK -> "User"(id) ON DELETE SET NULL` | Haupt-Angreifer (meiste Truppen der Angreifer-Fraktion) |
| `attacker_faction_id` | `integer` | `NO` | `FK -> factions(id)` | Angreifende Fraktion |
| `defender_user_id` | `uuid` | `YES` | `FK -> "User"(id) ON DELETE SET NULL` | Haupt-Verteidiger (`NULL` bei neutralem Gym / gelöschtem Account) |
| `defender_faction_id` | `integer` | `YES` | `FK -> factions(id) ON DELETE SET NULL` | Bisherige Besitzer-Fraktion |
| `winner_faction_id` | `integer` | `YES` | `FK -> factions(id) ON DELETE SET NULL` | Sieger-Fraktion (`NULL` bei Unentschieden) |
| `outcome` | `text` | `NO` | `CHECK (outcome IN ('ATTACKER_WON', 'DEFENDER_WON', 'DRAW'))` | Kampfausgang |
| `attacker_troops_lost` | `integer` | `NO` | `0`, `CHECK (attacker_troops_lost >= 0)` | Verlorene Truppen auf Angreifer-Seite |
| `defender_troops_lost` | `integer` | `NO` | `0`, `CHECK (defender_troops_lost >= 0)` | Verlorene Truppen auf Verteidiger-Seite |
| `ended_at` | `timestamp with time zone` | `NO` | `now()` | Zeitstempel des Kampfendes |

---

### Modul 4: Shop, Wallet & Inventar (ON-86 / ON-87 / ON-100)

#### 16. `user_wallets` *(geprüft & für [[ON-100 – GymCoins-Kontostand]] weiterverwendet)*
Digitale Geldbörse pro Spieler für die In-Game-Währung (`gym_coins`).

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `user_id` | `uuid` | `NO` | `PK`, `FK -> "User"(id) ON DELETE CASCADE` | Spieler |
| `gym_coins` | `integer` | `NO` | `0`, `CHECK (gym_coins >= 0)` (`chk_user_wallets_gym_coins_non_negative`) | Aktueller Kontostand (nie negativ) |
| `updated_at` | `timestamp with time zone` | `NO` | `now()` | Zeitpunkt der letzten Buchung |

#### 17. `shop_items`
Zentraler Item-Katalog mit fixen Preisen, Steuerung für Verkauf/Sichtbarkeit und Sortierreihenfolge.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `text` | `NO` | `PK` | Stabiler Text-Schlüssel (z. B. `xp_booster_2h`) |
| `name` | `text` | `NO` | `NOT NULL` | Anzeigename |
| `effect_summary` | `text` | `NO` | `NOT NULL` | Kurzer Effekttext für die Shop-Kachel |
| `description` | `text` | `NO` | `NOT NULL` | Ausführliche Beschreibung für das Kauf-Modal |
| `icon` | `text` | `NO` | `NOT NULL` | Emoji oder Icon-Schlüssel |
| `price` | `integer` | `NO` | `0`, `CHECK (price >= 0 AND (NOT is_purchasable OR price > 0))` | Fixpreis (kaufbare Items müssen `> 0` sein) |
| `item_type` | `text` | `NO` | `NOT NULL` | Technischer Effekttyp |
| `effect_value` | `integer` | `YES` | – | Optionaler Effektwert |
| `is_purchasable` | `boolean` | `NO` | `true` | `false` sperrt den Kauf (z. B. Quest-Items) |
| `is_active` | `boolean` | `NO` | `true` | `false` blendet das Item aus |
| `sort_order` | `integer` | `NO` | `0` | Reihenfolge im Shop |

#### 18. `user_inventory`
Speichert die Stückzahl besessener Items pro Spieler.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `user_id` | `uuid` | `NO` | `PK`, `FK -> "User"(id) ON DELETE CASCADE` | Spieler |
| `item_id` | `text` | `NO` | `PK`, `FK -> shop_items(id) ON DELETE CASCADE` | Item aus dem Katalog |
| `quantity` | `integer` | `NO` | `0`, `CHECK (quantity >= 0)` | Anzahl im Inventar |
| `updated_at` | `timestamp with time zone` | `NO` | `now()` | Letzte Änderung |

#### 19. `shop_purchases`
Kaufhistorie zur Nachvollziehbarkeit tatsächlich gezahlter Preise.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `uuid` | `NO` | `PK`, `gen_random_uuid()` | Kauf-ID |
| `user_id` | `uuid` | `NO` | `FK -> "User"(id)` *(kein `ON DELETE CASCADE`)* | Käufer |
| `item_id` | `text` | `NO` | `FK -> shop_items(id)` *(kein `ON DELETE CASCADE`)* | Gekauftes Item |
| `price_paid` | `integer` | `NO` | `CHECK (price_paid >= 0)` | Tatsächlich bezahlter Preis zum Kaufzeitpunkt |
| `purchased_at` | `timestamp with time zone` | `NO` | `now()` | Kaufzeitpunkt |

---

## 👁️ Datenbank-Views (4 – keine Materialized Views)

> [!tip] Zweck der Views
> Die Views berechnen Punkte, Platzierungen und laufende Belagerungs-Kräfte live aus den zugrunde liegenden Tabellen statt redundante Summen zu speichern.

| View-Name | Genutzt von | Aufgabe & Spalten |
| :--- | :--- | :--- |
| `user_total_xp` | `leaderboard_factions`, `leaderboard_players` | Berechnet pro Spieler `workout_xp`, `quest_xp` (`is_claimed = true`) und `total_xp`. |
| `leaderboard_factions` | `GET /api/leaderboard/factions` (ON-28) | Liefert `rank`, `faction_id`, `faction_name`, `color_hex`, `member_count`, `total_points` für alle Fraktionen. |
| `leaderboard_players` | `GET /api/leaderboard/players` (ON-28) | Liefert `rank`, `user_id`, `username`, `faction_id`, `faction_name`, `faction_color_hex`, `total_points` (sowie `email` für die Filterung auf `CurrentUser`). |
| `active_siege_power` *(neu – [[ON-56 – Echtzeit-Kräftebalken]])* | Frontend / Backend (Echtzeit-Kräftebalken) | Aggregiert für alle `map_nodes` mit `status = 'under_attack'` je Fraktion: `map_node_id`, `faction_id`, `faction_name`, `color_hex`, `total_troops`, `total_power` (`SUM(troop_count * COALESCE(troop_level, 1))`). `SELECT` nur für `authenticated` & `service_role`; bewusst ohne `security_invoker`, damit geschützte Tabellen nicht geöffnet werden müssen. |

---

## ⚙️ Trigger (4), Funktionen (10) & `pg_cron`-Jobs (1)

### Trigger (4)

| Trigger-Name | Tabelle | Zugehörige Funktion | Zweck |
| :--- | :--- | :--- | :--- |
| `trg_gymprogress_update_quests` | `GymProgress` | `update_quest_progress_on_workout()` | Aktualisiert nach dem Eintragen eines Workouts automatisch den Quest-Fortschritt in `user_quests`. |
| `[Trigger-Name in Supabase prüfen]` *(neu – Belagerung)* | `stationed_troops` | `start_siege_if_enemy()` | Startet eine 30-minütige Belagerung (`siege_started_at`, `siege_ends_at`, `status = 'under_attack'`), wenn feindliche Truppen eintreffen. |
| `trg_stationed_troops_notify_siege` *(neu – ON-56)* | `stationed_troops` | `notify_siege_power_changed()` | Sendet bei `INSERT`, `UPDATE OF troop_count` oder `DELETE` ein neutrales Broadcast-Signal (`power_updated`) an `siege:<map_node_id>`. |
| `trg_user_create_wallet` *(neu – ON-100, `[Ausführung prüfen]`)* | `"User"` | `create_wallet_for_new_user()` | Legt für jeden neu registrierten Spieler automatisch eine `user_wallets`-Zeile mit `gym_coins = 0` an. |

### Funktionen, Trigger-Funktionen & RPCs (10)

| Funktion & Signatur | Typ / Aufrufer | Zweck |
| :--- | :--- | :--- |
| `public.update_quest_progress_on_workout()` | Trigger-Funktion | Erhöht für abgeschlossene Workouts den Quest-Fortschritt in `user_quests` (gedeckelt auf `target_amount`). |
| `public.start_siege_if_enemy()` *(neu – Belagerung)* | Trigger-Funktion | Setzt beim Eintreffen feindlicher Truppen auf `map_nodes` den 30-Minuten-Timer (`siege_started_at`, `siege_ends_at`) und `status = 'under_attack'`. |
| `public.finish_expired_sieges()` *(neu – Belagerung, erweitert ON-115)* | Cronjob-Funktion (`SECURITY DEFINER`) | Sperrt abgelaufene Belagerungen per `FOR UPDATE SKIP LOCKED`, berechnet den Sieger (`SUM(troop_count * COALESCE(troop_level, 1))`, Gleichstand = Verteidiger), schreibt die Kampfhistorie in `battle_logs`, löscht Verlierer-Truppen und setzt das Gym auf `peaceful` + Timer auf `NULL`. |
| `public.notify_siege_power_changed()` *(neu – ON-56)* | Trigger-Funktion (`SECURITY DEFINER`) | Sendet über `realtime.send(...)` nur `{ "map_node_id": "<uuid>" }` (keine Spielerdaten) an den Channel `siege:<map_node_id>` (Event: `power_updated`). |
| `public.create_wallet_for_new_user()` *(neu – ON-100, `[Ausführung prüfen]`)* | Trigger-Funktion (`SECURITY DEFINER`) | `INSERT INTO public.user_wallets (user_id, gym_coins) VALUES (NEW.id, 0) ON CONFLICT (user_id) DO NOTHING`. |
| `public.claim_quest_reward(p_user_id uuid, p_quest_id uuid)` | RPC *(ON-26 / `QuestsController`)* | Löst eine Quest-Belohnung transaktional aus (`FOR UPDATE`, setzt `is_claimed`, `claimed_at`, `earned_xp`). |
| `public.add_stationed_troops(p_user_id uuid, p_map_node_id uuid, p_added_troops integer)` | RPC *(Truppen / ON-53)* | Erhöht die stationierten Truppen eines Spielers auf einem `map_node`. |
| `public.get_bootcamp_status(p_user_id uuid)` | RPC *(ON-105 / `BootcampController`)* | Liefert Bestand, Level, Status und aktive Trainings-Timestamps aus `troop_reserves` / `bootcamp_trainings`; schließt abgelaufene Trainings mit Level-Up ab (`leveled_up`). |
| `public.start_bootcamp_training(p_user_id uuid, p_troop_count integer, p_duration_minutes integer)` | RPC *(ON-105 / `BootcampController`)* | Validiert freie Truppen und aktives Training, legt den Datensatz in `bootcamp_trainings` an und aktualisiert den Status. |
| `public.buy_item(p_user_id uuid, p_item_id text)` | RPC *(ON-87 / `ShopController`)* | Atomare Kauf-Transaktion: prüft Item und `gym_coins`, bucht ab, aktualisiert `user_inventory` und protokolliert in `shop_purchases`. |

*(Rechte-Absicherung der neuen Trigger-Funktionen: `REVOKE ALL` für `PUBLIC`, `anon` und `authenticated`.)*

### `pg_cron`-Jobs (1) & Supabase Realtime

| Job / Mechanismus | Zeitplan / Channel | Funktion / Inhalt |
| :--- | :--- | :--- |
| **`finish_sieges_job`** *(pg_cron)* | `* * * * *` *(jede Minute)* | Ruft `public.finish_expired_sieges()` auf – beendet abgelaufene 30-Minuten-Kämpfe automatisch (bis zu ~59 Sek. Abweichung). |
| **`supabase_realtime` Publication** *(ON-56, `[einzeln prüfen]`)* | Tabelle `public.stationed_troops` | Per `ALTER PUBLICATION supabase_realtime ADD TABLE public.stationed_troops;` aktiviert. |
| **Realtime Broadcast** *(ON-56, `[Live-Test ausstehend]`)* | Channel `siege:<map_node_id>` / Event `power_updated` | Öffentlich (`false`), Payload nur `{ "map_node_id": "<uuid>" }` – stößt das Neuladen von `public.active_siege_power` an. |

---

## 🔒 Row Level Security (RLS) & Policies

Auf **allen 19 Tabellen** ist RLS aktiviert (`rowsecurity = true`).

### Tabellen ohne öffentliche Policies (14 – nur Backend / `service_role`)
`Avatar`, `GymProgress`, `User`, **`battle_logs` *(neu – ON-115)***, `bootcamp_trainings`, `factions`, `golden_hours`, `shop_items`, `shop_purchases`, `troop_deployments`, `troop_reserves`, `user_inventory`, `user_settings`, `user_wallets`.

### Tabellen mit aktiven Policies (5 Tabellen, 9 Policies)

| Tabelle | Policy-Name | Befehl | Rollen | Bedingung (`USING` / `WITH CHECK`) |
| :--- | :--- | :--- | :--- | :--- |
| `admins` | `Users can check their own admin status` | `SELECT` | `authenticated` | `auth.uid() = user_id` |
| `map_nodes` | `Enable read access for all authenticated users` | `SELECT` | `authenticated` | `true` |
| `quests` | `Allow read quests for authenticated users` | `SELECT` | `authenticated` | `true` |
| `stationed_troops` | **`Users can read own stationed troops`** *(ersetzt alte offene Policy – ON-56)* | `SELECT` | `authenticated` | `auth.uid() = user_id` |
| `user_quests` | `Users can manage own quests` | `ALL` | `public` | `USING: auth.uid() = user_id` / `CHECK: auth.uid() = user_id` |
| `user_quests` | `Users can only read own quests` | `SELECT` | `authenticated` | `auth.uid() = user_id` |
| `user_quests` | `Users can only select their own quests` | `SELECT` | `public` | `auth.uid() = user_id` |
| `user_quests` | `Users can only update own quests` | `UPDATE` | `authenticated` | `auth.uid() = user_id` |
| `user_quests` | `Users can only update their own quests` | `UPDATE` | `public` | `auth.uid() = user_id` |

---

## ⚡ Indizes (36 gesamt)

### Performance- & Regel-Indizes (15)

| Tabelle | Index-Name | Definition | Zweck |
| :--- | :--- | :--- | :--- |
| `GymProgress` | `idx_gym_progress_user_id` | `(user_id)` | Schnelle Aggregation der Workout-XP je Spieler |
| `User` | `idx_user_faction_id` | `(faction_id)` | Schnelle Fraktions-Zählung und Joins |
| `battle_logs` *(neu)* | `idx_battle_logs_attacker_ended` | `(attacker_user_id, ended_at DESC)` | Eigene Angriffe (neueste zuerst – ON-115) |
| `battle_logs` *(neu)* | `idx_battle_logs_defender_ended` | `(defender_user_id, ended_at DESC)` | Eigene Verteidigungen (neueste zuerst – ON-115) |
| `battle_logs` *(neu)* | `idx_battle_logs_gym_ended` | `(gym_id, ended_at DESC)` | Kampfhistorie je Studio (ON-115) |
| `bootcamp_trainings` | `idx_bootcamp_one_active_per_user` | `UNIQUE (user_id) WHERE (status = 'training')` | Erzwingt max. 1 aktives Training pro Spieler |
| `bootcamp_trainings` | `idx_bootcamp_trainings_user_ends_at` | `(user_id, ends_at)` | Schneller Status- & Ablauf-Check |
| `golden_hours` | `idx_golden_hours_date_time` | `(session_date, start_time, end_time)` | Schnelle Prüfung aktiver Bonus-Zeitfenster |
| `shop_items` | `idx_shop_items_active_sort` | `(is_active, sort_order)` | Schnelles Laden & Sortieren aktiver Shop-Items |
| `shop_purchases` | `idx_shop_purchases_user_purchased_at` | `(user_id, purchased_at DESC)` | Kaufhistorie je Spieler (neueste zuerst) |
| `stationed_troops` | `idx_stationed_troops_node_id` | `(map_node_id)` | Schnelle Abfrage stationierter Truppen pro Studio |
| `troop_deployments` | `idx_troop_deployments_map_node_id` | `(map_node_id)` | Schnelle Abfrage laufender Entsendungen pro Studio |
| `troop_deployments` | `idx_troop_deployments_ready_at` | `(ready_at)` | Schneller Check fälliger Entsendungen |
| `user_inventory` | `idx_user_inventory_item_id` | `(item_id)` | Rückwärtssuche / FK-Abfragen nach Item |
| `user_quests` | `idx_user_quests_user_claimed` | `(user_id, is_claimed)` | Schnelle Filterung eingelöster Quests |

*(Zusätzlich **18 Primary-Key-Indizes** – `user_settings` hat keinen PK, `battle_logs` kam neu dazu – sowie **3 Unique-Constraint-Indizes**: `Avatar_AvatarName_key`, `User_Email_key`, `User_Username_key`.)*

