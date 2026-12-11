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
> Die Datenbank von **GymClash** läuft auf **PostgreSQL (Supabase)** und besteht aus **11 physischen Tabellen** sowie **3 berechneten Views**. Zentrale Spiellogik wie Quest-Fortschritte und das sichere Einlösen von Belohnungen wird über Datenbank-Trigger und Stored Procedures direkt in PostgreSQL abgewickelt.

---

## 🗺️ Entity-Relationship-Diagramm (ER-Diagramm)

```mermaid
erDiagram
    factions ||--o{ User : "hat_Mitglieder"
    factions ||--o{ map_nodes : "kontrolliert"
    User ||--o| Avatar : "besitzt"
    User ||--o| user_settings : "konfiguriert"
    User ||--o| admins : "hat_Admin_Rechte"
    map_nodes ||--o{ admins : "zugewiesen_an"
    User ||--o{ GymProgress : "absolviert"
    User ||--o{ user_quests : "verfolgt"
    quests ||--o{ user_quests : "definiert"
    User ||--o{ golden_hours : "erstellt"
    User ||--o{ stationed_troops : "stationiert"
    map_nodes ||--o{ stationed_troops : "haelt_Truppen"

    User {
        uuid id PK
        text Username
        text Email
        int faction_id FK
    }

    factions {
        int id PK
        text name
        text color_hex
    }

    Avatar {
        bigint AvatarID PK
        varchar AvatarName
        bigint Level
        bigint XP
        bigint Strength
        bigint Stamina
        uuid UserID FK
    }

    user_settings {
        uuid user_id PK,FK
        boolean training_reminders
        boolean usage_data_sharing
    }

    admins {
        uuid user_id PK,FK
        uuid assigned_node_id FK
        timestamptz created_at
    }

    GymProgress {
        uuid id PK
        uuid user_id FK
        int XP
        int duration_seconds
        text_array exercises
        timestamptz completed_at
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
        uuid user_id PK,FK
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
        text brand
        text postal_code
        text address
        boolean has_xp_boost
        timestamptz boost_end_time
        int controlling_faction_id FK
        timestamptz created_at
    }

    stationed_troops {
        uuid user_id PK,FK
        uuid map_node_id PK,FK
        int troop_count
        timestamptz updated_at
    }
```

---

## 📋 Physische Tabellen

### 1. `User`
Zentrale Benutzertabelle für Registrierung, Authentifizierung und Fraktionszugehörigkeit.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `uuid` | `NO` | `PRIMARY KEY` | Eindeutige Benutzer-ID |
| `Username` | `text` | `NO` | `NOT NULL` | Anzeigename des Spielers in App und Rangliste |
| `Email` | `text` | `NO` | `UNIQUE` | E-Mail-Adresse für Login und API-Zuordnung |
| `faction_id` | `integer` | `YES` | `FK -> factions(id)` | Gewählte Fraktion (`NULL`, solange das Onboarding noch offen ist) |

---

### 2. `factions`
Stammdaten der 5 spielbaren Fraktionen in Wien.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `integer` | `NO` | `PRIMARY KEY` | Fraktions-ID (`1` bis `5`) |
| `name` | `text` | `NO` | `NOT NULL` | Name der Fraktion |
| `color_hex` | `text` | `NO` | `NOT NULL` | Hex-Farbcode für Badges, Karte und Rangliste |

---

### 3. `Avatar`
Speichert den spielbaren Charakter (RPG-Werte & Level) jedes Benutzers.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `AvatarID` | `bigint` | `NO` | `PRIMARY KEY` | Eindeutige Avatar-ID |
| `AvatarName` | `character varying` | `NO` | `NOT NULL` | Name des Avatars |
| `Level` | `bigint` | `NO` | `NOT NULL` | Aktuelles Avatar-Level |
| `XP` | `bigint` | `NO` | `NOT NULL` | Erfahrungspunkte des Avatars |
| `Strength` | `bigint` | `NO` | `NOT NULL` | Stärke-Attribut |
| `Stamina` | `bigint` | `NO` | `NOT NULL` | Ausdauer-Attribut |
| `UserID` | `uuid` | `YES` | `FK -> User(id)` | Zugehöriger Benutzer |

---

### 4. `user_settings`
Speichert persönliche App- und Datenschutzeinstellungen eines Spielers.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `user_id` | `uuid` | `YES` | `FK -> User(id)` | Zugehöriger Benutzer |
| `training_reminders` | `boolean` | `YES` | `false` | Trainings-Erinnerungen aktiviert/deaktiviert |
| `usage_data_sharing` | `boolean` | `YES` | `false` | Einwilligung zum Teilen anonymer Nutzungsdaten |

---

### 5. `admins`
Verwaltet Administratoren und ordnet sie optional einem bestimmten Gym/Map-Node zu.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `user_id` | `uuid` | `NO` | `PK`, `FK -> User(id)` | Benutzer mit Admin-Rechten |
| `assigned_node_id` | `uuid` | `YES` | `FK -> map_nodes(id)` | Optional zugewiesenes Studio / Territorium |
| `created_at` | `timestamp with time zone` | `NO` | `now()` | Zeitpunkt der Rechtevergabe |

---

### 6. `GymProgress`
Protokolliert jedes abgeschlossene Workout. Ein `AFTER INSERT`-Trigger erhöht automatisch den Quest-Fortschritt, sobald `duration_seconds > 0` ist.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `uuid` | `NO` | `PRIMARY KEY` | Eindeutige Workout-ID |
| `user_id` | `uuid` | `NO` | `FK -> User(id)` | Spieler, der trainiert hat |
| `XP` | `integer` | `NO` | `NOT NULL` | Verdiente Trainings-XP (Basis: `20 XP`) |
| `duration_seconds` | `integer` | `NO` | `NOT NULL` | Trainingsdauer in Sekunden (`> 0` für Quest-Wertung) |
| `exercises` | `text[]` | `YES` | `null` | Array der absolvierten Übungen |
| `completed_at` | `timestamp with time zone` | `NO` | `now()` | Zeitpunkt des Workout-Abschlusses |

---

### 7. `quests`
Definiert alle verfügbaren täglichen (`daily`) und wöchentlichen (`weekly`) Aufgaben.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `uuid` | `NO` | `PRIMARY KEY` | Eindeutige Quest-ID |
| `title` | `text` | `NO` | `NOT NULL` | Kurztitel der Quest |
| `description` | `text` | `NO` | `NOT NULL` | Aufgabenbeschreibung |
| `type` | `text` | `NO` | `NOT NULL` | Quest-Typ (`daily` oder `weekly`) |
| `target_amount` | `integer` | `NO` | `NOT NULL` | Benötigte Anzahl zum Abschließen |
| `reward_xp` | `integer` | `NO` | `NOT NULL` | XP-Belohnung beim Einlösen |
| `created_at` | `timestamp with time zone` | `NO` | `now()` | Erstellungszeitpunkt |

---

### 8. `user_quests`
Verknüpfungstabelle zwischen `User` und `quests` für Fortschritt und Belohnungs-Status.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `user_id` | `uuid` | `NO` | `PK`, `FK -> User(id)` | Zugehöriger Spieler |
| `quest_id` | `uuid` | `NO` | `PK`, `FK -> quests(id)` | Zugehörige Quest |
| `current_progress` | `integer` | `NO` | `0` | Aktueller Fortschrittszähler |
| `is_completed` | `boolean` | `NO` | `false` | `true`, sobald `current_progress >= target_amount` |
| `is_claimed` | `boolean` | `NO` | `false` | `true`, sobald die Belohnung abgeholt wurde |
| `claimed_at` | `timestamp with time zone` | `YES` | `null` | Zeitpunkt der Belohnungsabholung |
| `earned_xp` | `integer` | `NO` | `0` | Gutgeschriebene Quest-XP (fließt in `user_total_xp` ein) |

---

### 9. `golden_hours`
Verwaltet zeitlich begrenzte Bonus-Sessions mit XP-Multiplikator für das Admin-Dashboard (Ticket AD-04).

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `uuid` | `NO` | `gen_random_uuid()` | Eindeutige Session-ID (`PRIMARY KEY`) |
| `session_name` | `text` | `NO` | `NOT NULL` | Bezeichnung der Golden Hour |
| `session_date` | `date` | `NO` | `NOT NULL` | Datum der Session |
| `start_time` | `time` | `NO` | `NOT NULL` | Startzeit |
| `end_time` | `time` | `NO` | `NOT NULL` | Endzeit (`end_time > start_time` oder `00:00:00`) |
| `xp_multiplier` | `numeric(3,2)` | `NO` | `1.50` | XP-Multiplikator (`1.00` bis `10.00`) |
| `created_by` | `uuid` | `YES` | `FK -> User(id)` | Admin, der die Session erstellt hat |
| `created_at` | `timestamp with time zone` | `NO` | `now()` | Erstellungszeitpunkt |

---

### 10. `map_nodes`
Repräsentiert Fitnessstudios und Territorien auf der interaktiven Wien-Karte.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `uuid` | `NO` | `gen_random_uuid()` | Eindeutige Node-ID (`PRIMARY KEY`) |
| `name` | `text` | `NO` | `NOT NULL` | Name des Studios / Standorts |
| `latitude` | `double precision` | `NO` | `NOT NULL` | Breitengrad (GPS) |
| `longitude` | `double precision` | `NO` | `NOT NULL` | Längengrad (GPS) |
| `node_type` | `node_type` (Enum) | `NO` | `'outpost'::node_type` | Typ des Standorts (z. B. `outpost`) |
| `status` | `node_status` (Enum) | `NO` | `'peaceful'::node_status` | Aktueller Kampf-/Gebietsstatus (z. B. `peaceful`) |
| `brand` | `text` | `YES` | `null` | Studiokette (z. B. Fitinn, McFIT, John Harris) |
| `postal_code` | `text` | `YES` | `null` | Postleitzahl in Wien |
| `address` | `text` | `YES` | `null` | Straßenadresse |
| `has_xp_boost` | `boolean` | `NO` | `false` | Gibt an, ob aktuell ein lokaler XP-Boost aktiv ist |
| `boost_end_time` | `timestamp with time zone` | `YES` | `null` | Ablaufzeitpunkt eines aktiven Standort-Boosts |
| `controlling_faction_id` | `integer` | `YES` | `FK -> factions(id)` | Fraktion, die diesen Node aktuell kontrolliert |
| `created_at` | `timestamp with time zone` | `NO` | `now()` | Erstellungszeitpunkt |

---

### 11. `stationed_troops`
Speichert die von Spielern auf einzelnen Map-Nodes stationierten Truppen zur Gebietsverteidigung.

| Spalte | Datentyp | Nullable | Default / Constraint | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `user_id` | `uuid` | `NO` | `PK`, `FK -> User(id)` | Spieler, dem die Truppen gehören |
| `map_node_id` | `uuid` | `NO` | `PK`, `FK -> map_nodes(id)` | Standort auf der Karte |
| `troop_count` | `integer` | `NO` | `0` | Anzahl stationierter Truppen |
| `updated_at` | `timestamp with time zone` | `NO` | `now()` | Zeitpunkt der letzten Truppenänderung |

---

## 👁️ Datenbank-Views (Virtuelle Tabellen)

> [!tip] Zweck der Views
> Views speichern keine doppelten Punkte- oder Rangdaten, sondern berechnen sie bei jeder Abfrage live aus `User`, `GymProgress`, `user_quests` und `factions`.

| View-Name | Datenquellen | Spalten & Aufgabe |
| :--- | :--- | :--- |
| `user_total_xp` | `User`, `GymProgress`, `user_quests` | Berechnet pro Spieler `workout_xp`, `quest_xp` (`is_claimed = true`) und `total_xp` (`workout_xp + quest_xp`). |
| `leaderboard_factions` | `factions`, `user_total_xp` | Summiert `member_count` und `total_points` je Fraktion und vergibt `rank` (`1` bis `5`) absteigend nach Punkten. |
| `leaderboard_players` | `user_total_xp`, `factions` | Sortiert alle Spieler absteigend nach `total_points`, ergänzt `faction_name` + `faction_color_hex` und berechnet `rank` für Top 100 & Sticky-Footer. |

---

## ⚙️ Trigger & Stored Procedures

- **Trigger auf `GymProgress` (`AFTER INSERT`):** Prüft bei jedem neuen Workout (`duration_seconds > 0`), legt fehlende Einträge in `user_quests` an und erhöht `current_progress` um `+1` (gedeckelt auf `target_amount`).
- **Stored Procedure `public.claim_quest_reward(p_user_id uuid, p_quest_id uuid)`:** Sperrt die Zeile mit `FOR UPDATE` gegen Doppelklicks, setzt `is_claimed = true`, speichert `claimed_at` sowie `earned_xp` und gibt die gutgeschriebenen XP zurück.
