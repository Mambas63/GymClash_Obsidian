---
tags: [gymclash, maui, sprint-review, bugfix, mvvm]
date: 2026-10-19
---
P## Sprint1
## User Story: ON-6 - RPG Profil & Level-System

## 🎯 Ziel
Entwicklung der plattformübergreifenden Charakter-Profilseite für GymClash mit funktionierendem RPG-Level-System für Windows, Android und iOS.

## 🛠️ Umsetzung (MVVM)
* **View (`CharacterPage.xaml`):** 
  * UI-Aufbau in drei Sektionen: Header (Name, Level, Rang, Workout-Button), Mitte (XP-ProgressBar), Unten (Attribute: STR, STA, AGI).
* **ViewModel (`CharacterViewModel.cs`):**
  * Implementierung von `INotifyPropertyChanged` (inkl. Lambda-Operatoren `=>` für kompakten Code) für sofortige UI-Updates.
  * **Progression:** Dynamische XP-Skalierung (`Math.Max(0.02, 0.35 - (Level * 0.01))`).
  * **Level-Up Logik:** Bei 100 % XP steigt das Level, XP resetten auf 0, und die Attribute (STR +2, STA +1, AGI +1) steigen an.
  * **Rang-System:** Automatische Einstufung von "IronBro" bis "DiamondBro" alle 10 Level.
  * **Pop-ups:** Asynchrone In-App-Benachrichtigung (`await Shell.Current.DisplayAlertAsync`) bei einem Rangaufstieg.

## 🐛 Bugfixes & Learnings
* **Visual Studio Deployment (Fehler XA0129):**
  * *Problem:* Hot Reload hat Änderungen verschluckt und alte App-Versionen geladen, der Emulator-Cache war fehlerhaft.
  * *Lösung:* Hard Reset durchgeführt (manuelles Löschen der `bin`- und `obj`-Ordner im Datei-Explorer, Projektmappe bereinigt) und das Test-Environment dauerhaft auf einen stabilen Android 14/15 Emulator (API 34/35) gewechselt.




## Sprint 2
# Workout-Seite (TrainingPage)

## Ziel (User Story)
Als Nutzer möchte ich eine übersichtliche Trainings-Ansicht aufrufen können, auf der ich mein Workout starten und beenden kann, damit das System meine Trainingszeit und das Anti-Cheat-System aktivieren kann.

## Betroffene Dateien
| Datei | Zweck |
|---|---|
| `Views/TrainingPage.xaml` | Oberfläche (UI) der Workout-Seite |
| `Views/TrainingPage.xaml.cs` | Logik (Code-Behind) |
| `AppShell.xaml` | Tab „Workout“ in der Hauptnavigation (war bereits vorhanden) |

## Umgesetzte Akzeptanzkriterien

| Kriterium | Umsetzung |
|---|---|
| Tab in der Hauptnavigation | Tab „Workout“ in der `TabBar` der `AppShell` verweist auf `TrainingPage` |
| Auffälliger Start-Button | Großer grüner Button „▶ Workout starten“ (Höhe 64). Beim Start wird er zum roten Button „■ Workout beenden“ |
| Timer / Stoppuhr | Großes Label im Format `hh:mm:ss`. Ein `IDispatcherTimer` aktualisiert es jede Sekunde |
| Übungen eingeben/auswählen | `Picker` mit 12 Standardübungen und ein `Entry` für eigene Übungen. Jede Übung lässt sich wieder entfernen |
| Workout-Templates | Aktuelle Übungsliste kann mit Namen als Vorlage gespeichert, geladen und gelöscht werden |
| Videos zu Übungen | Button 🎥 neben jeder Übung öffnet über den `Launcher` eine YouTube-Suche zur Übung |
| Anti-Cheat-Platzhalter | Drei Statusanzeigen: 📶 WLAN, 📍 GPS, ✅ Legitimation. Sie zeigen „Inaktiv“ und wechseln während des Workouts auf „Prüfung läuft“ |

## Technische Umsetzung

### Oberfläche (XAML)
- Aufbau aus `Border`-Karten in einem `ScrollView`, im gleichen Stil wie die anderen Seiten (Farben über `AppThemeBinding`, unterstützt Light/Dark-Mode).
- Benannte Elemente (`x:Name`) wie `TimerLabel`, `StartStopButton`, `ExerciseList`, `TemplateList`. Der Code-Behind greift darüber auf sie zu.

### Logik (C#)
- **Workout starten/beenden:** `OnStartStopClicked` schaltet einen Zustand (`_running`) um. Beim Start werden Startzeit gespeichert, Timer gestartet und Anti-Cheat-Anzeige aktiviert. Beim Beenden werden Timer gestoppt, Dauer berechnet und in einem Dialog angezeigt.
- **Timer:** `Dispatcher.CreateTimer()` mit 1 Sekunde Intervall. Angezeigt wird `DateTime.Now - _startedAt`, daher bleibt die Zeit auch bei Verzögerungen korrekt.
- **Übungen:** Interne `List<string>`. `RefreshExercises()` baut die Anzeige nach jeder Änderung neu auf.
- **Templates:** Interne Liste aus Name und Übungen. Beim Speichern wird eine Kopie der Übungsliste abgelegt, damit spätere Änderungen die Vorlage nicht verändern.
- **Videos:** Der Suchbegriff wird mit `Uri.EscapeDataString` kodiert und im Browser geöffnet.
- **Anti-Cheat:** `SetAntiCheat(bool)` ändert Text und Farbe der drei Status-Labels.

## Aktuelle Einschränkungen
- Übungen und Vorlagen liegen nur im Arbeitsspeicher und gehen beim App-Neustart verloren.
- Die Anti-Cheat-Anzeige ist nur ein visueller Platzhalter. Die echten Prüfungen (WLAN, GPS, Legitimation) sind nicht implementiert.
- Videos sind eine YouTube-Suche, keine eigenen eingebetteten Videos.

## Mögliche nächste Schritte
- Übungen, Vorlagen und abgeschlossene Workouts in der Datenbank speichern (`DatabaseConfig`).
- Echte Anti-Cheat-Prüfungen anbinden (WLAN-Name, GPS-Standort, Legitimation).
- Workout-Ende mit XP im RPG-System verbinden (`CharacterViewModel.Instance`).





# App Branding (Icon und Splash Screen)

## Ziel (Task)
Als Entwickler möchte ich ein Platzhalter-Logo (oder das finale GymClash-Logo) als App-Icon für den Homescreen und als Splash Screen beim Laden der App hinterlegen.

**Akzeptanzkriterien**
- SVG-Dateien für App-Icon und Splash Screen sind im `Resources`-Ordner des MAUI-Projekts konfiguriert.
- Die App startet auf dem Simulator (z. B. Pixel 7) mit dem GymClash-Logo.

## Ausgangslage
Das MAUI-Projekt enthält durch die Projektvorlage schon die Ordner und die Konfiguration für Icon und Splash, aber mit dem Standard-Logo (dotnet bot). Es musste also kein neuer Ordner angelegt werden, nur die Inhalte wurden ausgetauscht.

## Betroffene Dateien
| Datei | Änderung |
|---|---|
| `Resources/AppIcon/appicon.svg` | Enthält jetzt das GymClash-Logo |
| `Resources/Splash/splash.svg` | Enthält jetzt das GymClash-Logo |
| `Resources/AppIcon/appiconfg.svg` | Wird nicht mehr verwendet (früherer Vordergrund) |
| `gymclash.csproj` | Icon und Splash zeigen auf die neuen SVGs, Hintergrundfarbe angepasst |

## Das Logo
- Motiv: goldenes Schwert, gekreuzt mit einer silbernen Hantel (RPG und Fitness).
- Farben: Lila und Gold, passend zur App (Hintergrund `#3813BB`).
- Das Bild wurde mit einem KI-Bildgenerator erstellt (1024 × 1024 px, quadratisch, ohne Text).
- Für die Abnahme (SVG gefordert) wurde das Bild auf 512 × 512 px verkleinert und als PNG-Daten in eine SVG-Datei eingebettet.

## Konfiguration in `gymclash.csproj`
```xml
<!-- App Icon -->
<MauiIcon Include="Resources\AppIcon\appicon.svg" Color="#3813BB" />

<!-- Splash Screen -->
<MauiSplashScreen Include="Resources\Splash\splash.svg" Color="#3813BB" BaseSize="288,288" />
```
- `MauiIcon` erzeugt beim Build alle Icon-Größen für Android, iOS und Windows.
- `MauiSplashScreen` erzeugt den Splash. `Color` ist die Hintergrundfarbe, `BaseSize` die Größe des Logos.
- `Color` entspricht der Hintergrundfarbe des Bildes, damit am Rand keine Kanten sichtbar sind.

## Testen
1. Ziel „Android Emulator – Pixel 7“ wählen.
2. *Projektmappe bereinigen*, dann *Neu erstellen* (sonst bleibt oft das alte Logo).
3. Alte App vom Emulator deinstallieren (der Launcher cached das Icon).
4. App starten: Der Splash mit Logo erscheint, danach die Login-Seite.

## Einschränkungen
- Das SVG ist eine Hülle um ein Rasterbild und kein echtes Vektorlogo. Bei großen Darstellungen kann es unscharf wirken.
- Die Login-Seite (`LoginPage.xaml`) und die Startseite (`HomePage.xaml`) zeigen weiterhin eine lila Kachel mit dem Text „GC“. Das ist nicht das App-Icon und gehört nicht zu dieser Aufgabe.

## Mögliche nächste Schritte
- Echtes Vektor-Logo erstellen (z. B. in Inkscape oder Figma) und die SVG-Dateien ersetzen.
- Das „GC“ auf Login- und Startseite durch das Logo ersetzen (`<Image Source="gymclash_logo.png" />`).
- Das Schwert-Hantel-Logo als finales Branding festlegen und weitere Varianten (z. B. mit Schriftzug) vorbereiten.









# Sprint 3 – Gym Detailed View (Studio-Overlay auf der Battle Map)

## Ziel (User Story)
Als Nutzer möchte ich nach dem Klick auf ein Studio auf der „Battle Map“ ein Overlay mit Detailinformationen sehen, damit ich checken kann, wie lange die „Golden Hour“ dort noch aktiv ist und ob sich der Weg dorthin für den XP-Boost lohnt.

## Akzeptanzkriterien und Umsetzung

| Kriterium | Umsetzung |
|---|---|
| Modales Overlay / Bottom Sheet bei Auswahl eines Studios | Bottom Sheet über der Karte mit abgedunkeltem Hintergrund. Öffnet beim Tippen auf einen Studio-Marker. Tippen auf den dunklen Bereich schließt es |
| Name, Platzhalter-Bild, ungefähre Entfernung | Studio-Name, Emoji im farbigen Kasten als Bild-Platzhalter, Entfernung vom echten Gerätestandort |
| Prominenter Timer („Noch 45 Min.“) | Großes Label (Schriftgröße 34) mit Fortschrittsbalken, Aktualisierung jede Sekunde |
| Button am unteren Rand | „Route planen“ (öffnet Google Maps) und „Schließen“ am Ende des Sheets |
| Relevante Informationen | Besitzer (Neutral, Eigene, Feind), Battlefield-Hinweis, Boost-Info, Hinweiszeile „Lohnt sich“ / „Knapp“ |

## Betroffene Dateien
| Datei                                   | Änderung                                                                       |
| --------------------------------------- | ------------------------------------------------------------------------------ |
| `Views/MapPage.xaml`                    | Bottom Sheet als zweite Ebene im `Grid` über der Karte                         |
| `Views/MapPage.xaml.cs`                 | Marker antippbar, Overlay-Logik, Timer, Entfernung, Route                      |
| `Platforms/Android/AndroidManifest.xml` | Standort-Berechtigungen (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`)     |
| `gymclash.csproj`                       | Fehler im Target `RemoveDuplicateGeneratedAndroidResources` behoben (Zeile 97) |
| `Views/HomePage.xaml(.cs)`              | Zunächst ein eigenes Overlay, dann wieder entfernt (siehe Entscheidungen)      |

## Technische Umsetzung

### Marker antippbar
- Die Studios kommen aus `GymMapService.LoadGymsAsync()` als `GymMapMarker` und liegen als Punkte in einem `MemoryLayer`.
- Beim Tippen liefert `MapControl.Info` mit `e.GetMapInfo(layer).Feature` den getroffenen Punkt. Über das Feld `GymId` wird das passende Studio gefunden.

### Timer (Golden Hour)
- `IDispatcherTimer` mit 1 Sekunde Intervall. Angezeigt wird die Restzeit bis `BoostEndTime` („Noch 27 Min.“, unter einer Minute in Sekunden, danach „Beendet“).
- Der Fortschrittsbalken nimmt eine feste Dauer von 60 Minuten an (Konstante im Code).
- Der Timer stoppt beim Schließen des Overlays und beim Verlassen der Seite.

### Entfernung und „Lohnt sich?“
- Die Entfernung wird aus dem echten Standort des Geräts berechnet (`Geolocation`), nach Abfrage der Standort-Berechtigung (`Permissions.LocationWhenInUse`).
- Während der Ermittlung steht „Standort wird ermittelt …“. Ohne Standort steht „Standort nicht verfügbar“. Es gibt keinen Ersatzstandort.
- „Lohnt sich“: Gehzeit = Entfernung / 5 km/h. Ist sie kürzer als die Restzeit des Boosts, erscheint „Lohnt sich“, sonst „Knapp“.

### Route planen
- Öffnet `https://www.google.com/maps/dir/?api=1&destination=<lat>,<lon>` über den `Launcher`.

### Darstellung von Emojis
- Emojis und Umlaute stehen im Code als `\u`-Escapes. Eine falsch gespeicherte Datei (ANSI statt UTF-8) hatte sie zuvor zu `??` zerstört.

## Fehlersuche und Entscheidungen

| Problem | Ursache | Lösung |
|---|---|---|
| Karte war weiß | `MapControl` hatte keine Kartenebene | OpenStreetMap-Kacheln als Hintergrund |
| OSM zeigte „403 Access blocked“ | OSM verlangt einen eigenen User-Agent | `OpenStreetMap.CreateTileLayer("GymClash/1.0")` |
| 41 Fehler im Android-Ziel | Prüfung auf Google-Maps-Key brach den Build ab, Folgefehler | Datei `google-maps-api-key.txt` mit Platzhalter (liegt in `.gitignore`) |
| „Profil“-Button warf Ausnahme | `GoToAsync(nameof(ProfilePage))` ist relative Route zu einem Shell-Tab | Absolute Route `//ProfilePage` |
| Android-Emulator zeigte alte App | Android-Build scheiterte (`MSB4044` in der `.csproj`), es wurde nichts neu installiert | Bedingung `Condition="'@(_StaleAndroidResourceFileCaches)' != ''"` ergänzt. Die Datei war in Visual Studio offen und hat die Änderung zunächst überschrieben |
| `??` statt Emojis | `MapPage.xaml.cs` wurde im falschen Format gespeichert | Alle Emojis und Umlaute als `\u`-Escapes |
| Entfernung „9644 km“ auf dem Emulator | Emulator-Standard-Standort ist Kalifornien | Kein Rechenfehler, im Emulator unter *Extended Controls → Location* einen Wiener Standort setzen |
| Overlay doppelt (Startseite und Karte) | Zuerst auf beiden Seiten gebaut | Nur noch auf der Karte, Startseite wieder wie vorher |

### Wichtige Entscheidungen
- **Keine Änderung an `GymMapService` und an der Datenbank.** Der Service liest `has_xp_boost` und `boost_end_time` nicht.
- **Demo-Golden-Hour als Platzhalter:** In `MapPage` bekommen die Studios einen Demo-Boost (10 bis 59 Minuten, jedes vierte ohne Boost). Der Text im Overlay trägt den Zusatz „(Demo-Wert)“. Die Konstante `UseDemoGoldenHour` wird auf `false` gesetzt, sobald echte Daten kommen.
- **Entfernung nur vom Gerät:** Ein Wien-Zentrum als Ersatzstandort wurde bewusst verworfen, weil die Entfernung zum Nutzer passen muss.

## Aktuelle Einschränkungen
- Golden Hour kommt aus einem Demo-Wert, solange der Service keine Boost-Daten liefert.
- Marker sind klein (Skalierung 0,25). Das Antippen funktioniert am besten nach dem Hineinzoomen.
- Auf Windows braucht die Entfernung die Standortfreigabe in den Windows-Einstellungen. Auf dem Emulator braucht sie einen gesetzten Standort.
- Auf dem Android-Emulator muss in der `config.json` statt `localhost` die Adresse `10.0.2.2` stehen, wenn die Datenbank auf dem PC läuft.
- Das Overlay wurde im Code geprüft (Build), die Bedienung aber auf dem Gerät nur teilweise (Screenshots vom Android-Emulator).

## Mögliche nächste Schritte
- Echte Boost-Daten im `GymMapService` laden (`HasXpBoost`, `BoostEndTime`) und `UseDemoGoldenHour` ausschalten.
- Fest definierte Dauer der Golden Hour für den Fortschrittsbalken statt der 60-Minuten-Annahme.
- Echtes Studio-Bild statt Emoji.
- Overlay als wiederverwendbares Element (`ContentView`) auslagern.








---
tags: [gymclash, truppen, backend, mobile-app]
status: umgesetzt 
sprint: 4
erstellt: 2026-11-18
---

# Troop Logic (Sprint 4)

> **Story:** Als App-Entwickler möchte ich das C#-Datenmodell und die entsprechenden Service-Methoden implementieren, um die Truppen der Spieler aus der Supabase-Datenbank abzufragen und in der Benutzeroberfläche nutzen zu können.

## Überblick

```mermaid
flowchart LR
    A[MapPage Overlay] --> B[GymMapService.GetTroopsForNodeAsync]
    B -->|HTTP GET| C[TroopsController]
    C -->|SQL| D[(stationed_troops)]
    D --> C --> B --> A
```

Die App fragt die Truppen nicht direkt bei Supabase ab, sondern über das eigene Backend (`GymClash.Api`). So liegen keine Datenbank-Zugangsdaten in der App, und die Architektur passt zu Login, Quests und Karte, die ebenfalls über die API laufen.

## Datenbank: `stationed_troops`

| Spalte | Typ | Hinweis |
|---|---|---|
| `user_id` | uuid | Primärschlüssel (Teil 1) |
| `map_node_id` | uuid | Primärschlüssel (Teil 2), Studio |
| `troop_count` | int4 | Anzahl Truppen |
| `updated_at` | timestamp | Letzte Änderung |

> [!note] Tabellenname
> Im Ticket steht `player_troops`. Die echte Tabelle heißt `stationed_troops`.

## Mobile App

### Model: `Troop`
Datei: `mobile-app/Models/Troop.cs`

- Erbt von `BaseModel` (Supabase SDK), wie es die Story verlangt.
- `[Table("stationed_troops")]` und `[Column(...)]` auf allen Feldern.
- `JsonPropertyName` für die Deserialisierung der Backend-Antwort.
- `CombatPower` = `TroopCount * 10` (berechnet, nicht serialisiert).
- Das Supabase SDK dient hier nur für das Modell. Der Datenbankzugriff selbst läuft über das Backend.

### Service: `GetTroopsForNodeAsync`
Datei: `mobile-app/Services/GymMapService.cs`

```csharp
public static async Task<Troop?> GetTroopsForNodeAsync(string nodeId)
```

- Nimmt die E-Mail aus `AuthService.CurrentUserEmail`.
- Ruft `GET /api/troops/node/{nodeId}?email=...` auf.
- Gibt `null` zurück bei: ungültiger ID, fehlender E-Mail, HTTP-Fehler (z. B. 404), Exception.
- Der Try-Catch verhindert Abstürze und loggt nach `Debug`.

### UI: Studio-Overlay
Dateien: `MapPage.xaml`, `MapPage.xaml.cs`

- Neues `TroopLabel` im Studio-Overlay.
- `LoadTroopsAsync` läuft beim Öffnen des Overlays.
- Anzeige: `⚔️ X Truppen (Kampfkraft Y)` oder `Keine eigenen Truppen stationiert`.
- Verwirft das Ergebnis, wenn inzwischen ein anderes Studio gewählt wurde.

## Backend

Datei: `backend/GymClash.Api/Controllers/TroopsController.cs`

| Endpoint | Beschreibung |
|---|---|
| `GET /api/troops/node/{mapNodeId}?email=` | Truppen eines Spielers an einem Studio |
| `POST /api/troops/award` | Truppen nach Workout gutschreiben (`add_stationed_troops`), Zusatz, nicht Teil der Story |

Antworten von `GET`:
- `200` mit `StationedTroopDto` (`user_id`, `map_node_id`, `troop_count`, `updated_at`)
- `400` ohne E-Mail
- `404` wenn keine Truppen (`troop_count > 0`) vorhanden sind
- `500` bei Datenbankfehler

Die Abfrage verbindet `stationed_troops` über `user_id` mit der Tabelle `"User"` und filtert nach E-Mail.

## Akzeptanzkriterien

- [x] `Troop` erbt von `BaseModel`
- [x] `[Table]` und `[Column]` mappen auf die Tabelle
- [x] Async-Methode `GetTroopsForNodeAsync(string nodeId)`
- [x] Try-Catch gibt `null` zurück statt Absturz

## Offene Punkte

- [ ] Laufzeittest mit echten Daten in `stationed_troops`
- [ ] Ticket-Text auf `stationed_troops` anpassen
- [ ] `[PrimaryKey]` im Model ergänzen, falls per SDK geschrieben wird
- [ ] Entscheidung: Abfrage über Backend lassen oder direkt über das Supabase SDK
- [ ] `combat_power` im `StationedTroopDto` prüfen (in der App wird `CombatPower` selbst berechnet)

## Testen

1. Zeile in `stationed_troops` für User und Studio einfügen (`troop_count > 0`).
2. Backend starten (`dotnet run` in `backend/GymClash.Api`, Port 5052).
3. Studio-ID holen: `http://localhost:5052/api/map-nodes` im Browser öffnen und eine `id` kopieren.
4. Endpoint prüfen (ohne spitze Klammern): `curl "http://localhost:5052/api/troops/node/STUDIO-UUID?email=EMAIL"`
5. App starten, einloggen, Studio auf der Karte antippen.









---
tags: [gymclash, rangliste, leaderboard, mobile-app]
status: umgesetzt (Laufzeittest offen)
erstellt: 2026-12-13
---

# Rangliste (Leaderboard)

> **Story:** Als Spieler möchte ich in der App eine Rangliste sehen, in der ich die stärksten Fraktionen und die besten Einzelspieler Wiens vergleichen kann, um angespornt zu werden, mehr Workouts zu absolvieren.

## Überblick

```mermaid
flowchart LR
    A[HomePage Button Rangliste] --> B[LeaderboardPage]
    B --> C[LeaderboardService]
    C -->|HTTP GET| D[LeaderboardController]
    D -->|SQL| E[(leaderboard_factions / leaderboard_players)]
```

Die App greift nicht direkt auf die Datenbank zu, sondern über die Backend-API (`GymClash.Api`). Das Backend (`LeaderboardController`, `LeaderboardModels`) war schon vorhanden, in der App wurde die Oberfläche ergänzt.

## Datenbank-Views

| View | Aufgabe |
|---|---|
| `leaderboard_factions` | Summiert `member_count` und `total_points` je Fraktion und vergibt `rank` (1 bis 5) |
| `leaderboard_players` | Sortiert alle Spieler nach `total_points`, ergänzt Fraktionsname und Farbe (`faction_color_hex`) und berechnet `rank` |

Die Views speichern keine Punkte doppelt, sie berechnen sie bei jeder Abfrage aus `User`, `GymProgress`, `user_quests` und `factions`.

## Backend (bereits vorhanden)

Datei: `backend/GymClash.Api/Controllers/LeaderboardController.cs`

| Endpoint | Beschreibung |
|---|---|
| `GET /api/leaderboard/factions` | Alle 5 Fraktionen mit `rank`, `factionName`, `colorHex`, `memberCount`, `totalPoints` |
| `GET /api/leaderboard/players?email=&limit=100` | `topPlayers` (Standard Top 100) und `currentUser` (eigener Rang, gesucht über die E-Mail) |

## Mobile App

### Neue Dateien
| Datei | Zweck |
|---|---|
| `Models/LeaderboardModels.cs` | `FactionRankEntry`, `PlayerRankEntry`, `PlayerRankingResult` sowie Farbe und Platzierungstext (🥇🥈🥉, danach `#4`) |
| `Services/LeaderboardService.cs` | Ruft die API auf, gibt bei Fehlern `null` zurück (kein Absturz) |
| `Views/LeaderboardPage.xaml(.cs)` | Seite mit Umschalter, Listen und Sticky-Footer |

### Geänderte Dateien (nur ergänzt, nichts entfernt)
| Datei | Änderung |
|---|---|
| `Views/HomePage.xaml` | Button „🏆 Rangliste“ über dem Clan-Clash-Bereich |
| `Views/HomePage.xaml.cs` | Methode `OnOpenLeaderboardClicked` (Navigation zur Rangliste) |
| `AppShell.xaml.cs` | Route `LeaderboardPage` registriert |

### Umsetzung der Seite
- **Umschalter:** Zwei Buttons oben („Fraktionen“, „Spieler“). Der aktive Tab ist lila.
- **Fraktionen:** 5 Karten (`BindableLayout`) absteigend nach Punkten, mit Rand, getöntem Hintergrund und Platzierungskreis in der Fraktionsfarbe.
- **Spieler:** `CollectionView` (scrollbar) mit Platz, Name, Fraktionsfarbe und Punkten.
- **Eigener Eintrag:** Der Service vergleicht die `UserId` mit `currentUser`. Der eigene Eintrag bekommt einen dicken Rand in der Fraktionsfarbe, einen getönten Hintergrund und „(Du)“ hinter dem Namen.
- **Sticky-Footer (Bonus):** Steht der Spieler nicht in der geladenen Top-Liste, wird sein Rang unten angeheftet. Er erscheint nur in der Spieler-Ansicht.
- **Fehler:** Antwortet die API nicht, steht auf der Seite „… konnte nicht geladen werden. Läuft das Backend?“.

### Warum ein Button statt eines Tabs
Der Hauptbereich hat schon fünf Tabs (Home, Map, Workout, Essen, Profil). Android zeigt höchstens fünf ordentlich an. Deshalb ist die Rangliste über einen Button auf der Startseite erreichbar.

## Akzeptanzkriterien

- [x] Neue Seite „Rangliste“, erreichbar über Home
- [x] Umschalter oben zwischen „Fraktionen“ und „Spieler“
- [x] 5 Fraktionen absteigend nach Punkten, in Fraktionsfarbe hervorgehoben
- [x] Scrollbare Spielerliste mit Platz, Name, Fraktionsfarbe und Punkten
- [x] Eigener Eintrag farblich bzw. mit Rand hervorgehoben
- [x] Bonus: Sticky-Rang, falls nicht in den Top 100

## Offene Punkte

- [ ] Laufzeittest mit echten Daten (Backend und Views müssen laufen)
- [ ] Sticky-Footer testen (Spieler mit Rang über 100 oder kleineres `TopLimit` in `LeaderboardPage.xaml.cs`)
- [ ] Prüfen, ob die View `leaderboard_players` die Spalte `email` hat (der Controller sucht damit den eigenen Rang)
- [ ] Hex-Farben der Fraktionen im Format `#RRGGBB` prüfen (sonst Grau)

## Testen

1. Backend starten (Port 5052).
2. Im Browser prüfen: `http://localhost:5052/api/leaderboard/factions` und `http://localhost:5052/api/leaderboard/players`.
3. App starten, einloggen, auf der Startseite auf „🏆 Rangliste“ tippen.
4. Zwischen „Fraktionen“ und „Spieler“ wechseln, den eigenen Eintrag und den Footer prüfen.