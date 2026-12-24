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

> [!info] Architektur-Überblick
> Die Datenbank von **GymClash** läuft auf **PostgreSQL (Supabase)** im Schema `public` und umfasst **18 physische Tabellen**, **3 Views**, **2 Custom Enums** (4 Werte), **1 Trigger**, **6 Funktionen** (1 Trigger-Funktion + 5 RPC-Funktionen), **56 Constraints**, **32 Indizes** sowie **9 aktive RLS-Policies** (RLS ist auf allen 18 Tabellen aktiviert). Zentrale Spiellogik wie Quest-Fortschritte, Belohnungs-Claims, Bootcamp-Trainings, Truppen-Stationierung und sichere Shop-Käufe wird über Trigger und Stored Procedures (RPCs) direkt in PostgreSQL abgewickelt.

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

## 📋 Physische Tabellen (18)

### Modul 1: Core, Profil & Authentifizierung

#### 1. `User`
Zentrale Benutzertabelle für Registrierung, Authentifizierung und Fraktionszugehörigkeit.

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

### Modul 3: Karte, Truppen & Bootcamp (inkl. ON-53, ON-31, ON-105)

#### 10. `map_nodes`
Fitnessstudios und Territorien auf der Wien-Karte.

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

#### 11. `stationed_troops`
Speichert pro Spieler und Map-Node die aktuell stationierten Verteidigungstruppen.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `user_id` | `uuid` | `NO` | `PK`, `FK -> "User"(id) ON DELETE CASCADE` | Spieler |
| `map_node_id` | `uuid` | `NO` | `PK`, `FK -> map_nodes(id) ON DELETE CASCADE` | Ziel-Standort |
| `troop_count` | `integer` | `NO` | `0`, `CHECK (troop_count >= 0)` | Anzahl stationierter Truppen |
| `updated_at` | `timestamp with time zone` | `NO` | `now()` | Letzte Änderung |

#### 12. `troop_reserves` *(neu)*
Speichert verfügbare Reserve-Truppen, deren dauerhaftes Level und Trainingsstatus pro Spieler (ON-105 & ON-31).

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `user_id` | `uuid` | `NO` | `PK`, `FK -> "User"(id) ON DELETE CASCADE` | Spieler |
| `available_troops` | `integer` | `NO` | `0`, `CHECK (available_troops >= 0)` | Freie, nicht stationierte / nicht trainierende Truppen |
| `updated_at` | `timestamp with time zone` | `NO` | `now()` | Letzte Änderung |
| `troop_level` | `integer` | `NO` | `1`, `CHECK (troop_level >= 1)` | Dauerhaftes Truppen-Level |
| `troop_status` | `text` | `NO` | `'available'`, `CHECK (troop_status IN ('available', 'training'))` | Aktueller Status der Reserve-Truppen |

#### 13. `troop_deployments` *(neu)*
Protokolliert zeitversetzte Entsendungen von Truppen an Map-Nodes mit Einsatzzeitpunkt (`ready_at`).

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `uuid` | `NO` | `PK`, `gen_random_uuid()` | Eindeutige Deployment-ID |
| `user_id` | `uuid` | `NO` | `FK -> "User"(id) ON DELETE CASCADE` | Entsendender Spieler |
| `map_node_id` | `uuid` | `NO` | `FK -> map_nodes(id) ON DELETE CASCADE` | Ziel-Node auf der Karte |
| `troop_count` | `integer` | `NO` | `CHECK (troop_count > 0)` | Anzahl entsendeter Truppen |
| `placed_at` | `timestamp with time zone` | `NO` | `now()` | Zeitpunkt der Entsendung |
| `ready_at` | `timestamp with time zone` | `NO` | `CHECK (ready_at >= placed_at)` | Zeitpunkt, ab dem die Truppen einsatzbereit sind |

#### 14. `bootcamp_trainings` *(neu – ON-105)*
Persistente Bootcamp-Trainingsläufe mit Start-/Endzeitpunkt und Schutz gegen parallele aktive Trainings.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `uuid` | `NO` | `PK`, `gen_random_uuid()` | Eindeutige Trainings-ID |
| `user_id` | `uuid` | `NO` | `FK -> "User"(id) ON DELETE CASCADE` | Trainierender Spieler |
| `troop_count` | `integer` | `NO` | `CHECK (troop_count > 0)` | Anzahl trainierter Truppen |
| `started_at` | `timestamp with time zone` | `NO` | `now()` | Startzeitpunkt |
| `ends_at` | `timestamp with time zone` | `NO` | `CHECK (ends_at > started_at)` | Endzeitpunkt für Level-Up |
| `status` | `text` | `NO` | `'training'`, `CHECK (status IN ('training', 'completed'))` | Trainingsstatus |

- **Einzigartigkeitsgarantie:** Partieller Unique-Index `idx_bootcamp_one_active_per_user` auf `(user_id) WHERE (status = 'training')` verhindert zwei gleichzeitig laufende Bootcamp-Trainings pro Spieler direkt auf Datenbankebene.

---

### Modul 4: Shop, Wallet & Inventar *(neu – ON-86 / ON-87)*

#### 15. `user_wallets` *(neu)*
Digitale Geldbörse pro Spieler für die In-Game-Währung (`gym_coins`).

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `user_id` | `uuid` | `NO` | `PK`, `FK -> "User"(id) ON DELETE CASCADE` | Spieler |
| `gym_coins` | `integer` | `NO` | `0`, `CHECK (gym_coins >= 0)` | Aktueller Kontostand (nie negativ) |
| `updated_at` | `timestamp with time zone` | `NO` | `now()` | Zeitpunkt der letzten Buchung |

#### 16. `shop_items` *(neu)*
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

#### 17. `user_inventory` *(neu)*
Speichert die Stückzahl besessener Items pro Spieler.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `user_id` | `uuid` | `NO` | `PK`, `FK -> "User"(id) ON DELETE CASCADE` | Spieler |
| `item_id` | `text` | `NO` | `PK`, `FK -> shop_items(id) ON DELETE CASCADE` | Item aus dem Katalog |
| `quantity` | `integer` | `NO` | `0`, `CHECK (quantity >= 0)` | Anzahl im Inventar |
| `updated_at` | `timestamp with time zone` | `NO` | `now()` | Letzte Änderung |

#### 18. `shop_purchases` *(neu)*
Kaufhistorie zur Nachvollziehbarkeit tatsächlich gezahlter Preise.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `uuid` | `NO` | `PK`, `gen_random_uuid()` | Kauf-ID |
| `user_id` | `uuid` | `NO` | `FK -> "User"(id)` *(kein `ON DELETE CASCADE`)* | Käufer |
| `item_id` | `text` | `NO` | `FK -> shop_items(id)` *(kein `ON DELETE CASCADE`)* | Gekauftes Item |
| `price_paid` | `integer` | `NO` | `CHECK (price_paid >= 0)` | Tatsächlich bezahlter Preis zum Kaufzeitpunkt |
| `purchased_at` | `timestamp with time zone` | `NO` | `now()` | Kaufzeitpunkt |

---

## 👁️ Datenbank-Views (3 – keine Materialized Views)

> [!tip] Zweck der Views
> Die Views berechnen Punkte und Platzierungen live aus den zugrunde liegenden Tabellen statt redundante Summen zu speichern.

| View-Name | Genutzt von | Aufgabe & erwartete Spalten *(laut Vorgänger-Doku & `LeaderboardController`)* |
| :--- | :--- | :--- |
| `user_total_xp` | `leaderboard_factions`, `leaderboard_players` | Berechnet pro Spieler `workout_xp`, `quest_xp` (`is_claimed = true`) und `total_xp`. |
| `leaderboard_factions` | `GET /api/leaderboard/factions` (ON-28) | Liefert `rank`, `faction_id`, `faction_name`, `color_hex`, `member_count`, `total_points` für alle Fraktionen. |
| `leaderboard_players` | `GET /api/leaderboard/players` (ON-28) | Liefert `rank`, `user_id`, `username`, `faction_id`, `faction_name`, `faction_color_hex`, `total_points` (sowie `email` für die Filterung auf `CurrentUser`). |

---

## ⚙️ Trigger (1) & Stored Procedures / Funktionen (6)

### Trigger

| Trigger-Name | Tabelle | Zugehörige Funktion | Zweck *(laut Vorgänger-Doku)* |
| :--- | :--- | :--- | :--- |
| `trg_gymprogress_update_quests` | `GymProgress` | `update_quest_progress_on_workout()` | Aktualisiert nach dem Eintragen eines Workouts automatisch den Quest-Fortschritt in `user_quests`. |

### Funktionen & RPCs

| Funktion & exakte Signatur | Typ / Aufrufer | Zweck *(laut Vorgänger-Doku & Backend-Controllern)* |
| :--- | :--- | :--- |
| `public.update_quest_progress_on_workout()` | Trigger-Funktion | Erhöht für abgeschlossene Workouts den Quest-Fortschritt in `user_quests` (gedeckelt auf `target_amount`). |
| `public.claim_quest_reward(p_user_id uuid, p_quest_id uuid)` | RPC *(ON-26 / `QuestsController`)* | Löst eine Quest-Belohnung transaktional aus (`FOR UPDATE`, setzt `is_claimed`, `claimed_at`, `earned_xp`). |
| `public.add_stationed_troops(p_user_id uuid, p_map_node_id uuid, p_added_troops integer)` | RPC *(Truppen / ON-53)* | Erhöht die stationierten Truppen eines Spielers auf einem `map_node` *(exakte Implementierung im SQL-Body noch prüfen)*. |
| `public.get_bootcamp_status(p_user_id uuid)` | RPC *(ON-105 / `BootcampController`)* | Liefert Bestand, Level, Status und aktive Trainings-Timestamps aus `troop_reserves` / `bootcamp_trainings`; schließt laut Controller ein abgelaufenes Training mit Level-Up ab (`leveled_up`). |
| `public.start_bootcamp_training(p_user_id uuid, p_troop_count integer, p_duration_minutes integer)` | RPC *(ON-105 / `BootcampController`)* | Validiert freie Truppen und aktives Training, legt den Datensatz in `bootcamp_trainings` an und aktualisiert den Status. |
| `public.buy_item(p_user_id uuid, p_item_id text)` | RPC *(ON-87 / `ShopController`)* | Atomare Kauf-Transaktion: prüft Item und `gym_coins` aus `shop_items` / `user_wallets`, bucht ab, aktualisiert `user_inventory` und protokolliert in `shop_purchases` (`purchase_id`, `price_paid`, `remaining_coins`, `new_quantity`). |

*(Hinweis: Die Funktionskörper / PL/pgSQL-Details und View-`SELECT`-Statements wurden im kompakten Schema-Export nicht mit ausgegeben; die Kurzbeschreibungen stützen sich auf deine bisherige Doku und die Backend-Controller.)*

---

## 🔒 Row Level Security (RLS) & Policies

Auf **allen 18 Tabellen** ist RLS aktiviert (`rowsecurity = true`).

### Tabellen ohne öffentliche Policies (13 – nur Backend / `service_role`)
`Avatar`, `GymProgress`, `User`, `bootcamp_trainings`, `factions`, `golden_hours`, `shop_items`, `shop_purchases`, `troop_deployments`, `troop_reserves`, `user_inventory`, `user_settings`, `user_wallets`.

*(Alle 4 Shop-/Wallet-Tabellen aus **ON-86** sind damit per RLS ohne öffentliche Policies gegen direkten Client-Zugriff abgesichert.)*

### Tabellen mit aktiven Policies (5 Tabellen, 9 Policies)

| Tabelle | Policy-Name | Befehl | Rollen | Bedingung (`USING` / `WITH CHECK`) |
| :--- | :--- | :--- | :--- | :--- |
| `admins` | `Users can check their own admin status` | `SELECT` | `authenticated` | `auth.uid() = user_id` |
| `map_nodes` | `Enable read access for all authenticated users` | `SELECT` | `authenticated` | `true` |
| `quests` | `Allow read quests for authenticated users` | `SELECT` | `authenticated` | `true` |
| `stationed_troops` | `Enable read access for all authenticated users` | `SELECT` | `authenticated` | `true` |
| `user_quests` | `Users can manage own quests` | `ALL` | `public` | `USING: auth.uid() = user_id` / `CHECK: auth.uid() = user_id` |
| `user_quests` | `Users can only read own quests` | `SELECT` | `authenticated` | `auth.uid() = user_id` |
| `user_quests` | `Users can only select their own quests` | `SELECT` | `public` | `auth.uid() = user_id` |
| `user_quests` | `Users can only update own quests` | `UPDATE` | `authenticated` | `auth.uid() = user_id` |
| `user_quests` | `Users can only update their own quests` | `UPDATE` | `public` | `auth.uid() = user_id` |

---

## ⚡ Indizes (32 gesamt)

### Performance- & Regel-Indizes (12)

| Tabelle | Index-Name | Definition | Zweck |
| :--- | :--- | :--- | :--- |
| `GymProgress` | `idx_gym_progress_user_id` | `(user_id)` | Schnelle Aggregation der Workout-XP je Spieler |
| `User` | `idx_user_faction_id` | `(faction_id)` | Schnelle Fraktions-Zählung und Joins |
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

*(Zusätzlich 17 Primary-Key-Indizes – `user_settings` hat keinen PK – sowie 3 Unique-Constraint-Indizes: `Avatar_AvatarName_key`, `User_Email_key`, `User_Username_key`.)*