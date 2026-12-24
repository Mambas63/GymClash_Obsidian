# 📝 ON-2 (Sprint 1) – Konfigurationsklasse & Avatar-ViewModel (.NET MAUI)

## 🎯 Ziel (User Story)
Kapselung der Konfigurationslogik zum Laden der Verbindungszeichenfolge aus dem App-Paket (`DatabaseConfig`) sowie Bereitstellung des lokalen Avatar-ViewModels (`CharacterViewModel`) mit Level-, XP- und Rangsystem für die Benutzeroberfläche.

## ✅ Akzeptanzkriterien und Umsetzung
| Kriterium | Umsetzung |
| :--- | :--- |
| **Zentrale Konfiguration in der App** | Statische Klasse `DatabaseConfig` liest `config.json` asynchron ein und stellt `ConnectionString` schreibgeschützt (`private set`) sowie `HasConnectionString` bereit. |
| **Avatar-Datenbindung & Startwerte** | `CharacterViewModel` implementiert `INotifyPropertyChanged` mit Startwerten `Level = 1`, `XpProgress = 0.0`, `CurrentRank = "IronBro"` sowie `Starke`, `Ausdauer`, `Beweglichkeit` jeweils auf `0`. |
| **Training, Level-Up & Ranglogik** | `TrainierenCommand` ruft `ErhalteXp()` auf; bei `XpProgress >= 1.0` steigen Level und Attribute, anschließend prüft `CheckRankUp()` mithilfe von `UpdateRank()` auf einen Rangaufstieg. |

## 📂 Betroffene Dateien
| Datei | Änderung |
| :--- | :--- |
| `Services/DatabaseConfig.cs` | Statische Konfigurationsklasse mit `ConnectionString`, statischem Konstruktor, `HasConnectionString` und `InitializeAsync()` erstellt. |
| `ViewModels/CharacterViewModel.cs` | ViewModel für Avatar-Status, XP-Fortschritt, Attribute und Rangaufstiege erstellt. |

## 💻 Technische Umsetzung

### 1. `Services/DatabaseConfig.cs`

#### Property, Konstruktor & Prüfung: `ConnectionString`, `static DatabaseConfig()`, `HasConnectionString`
- **`ConnectionString`:** `public static string` mit `private set`, sodass nur `DatabaseConfig` den Wert verändern darf.
- **Statischer Konstruktor:** Initialisiert `ConnectionString` beim ersten Zugriff mit `string.Empty`.
- **`HasConnectionString`:** Gibt `false` zurück, wenn `ConnectionString` leer oder nur aus Leerzeichen besteht, sonst `true`.

```csharp
public static string ConnectionString { get; private set; }

static DatabaseConfig()
{
    ConnectionString = string.Empty;
}

public static bool HasConnectionString
{
    get
    {
        if (string.IsNullOrWhiteSpace(ConnectionString))
        {
            return false;
        }

        return true;
    }
}
```

#### Methode: `InitializeAsync()`
- **Zweck:** Öffnet die als `MauiAsset` verpackte `config.json`, parst den Inhalt per `JsonDocument.ParseAsync` und liest aus `ConnectionStrings` zuerst `"Supabase"` oder alternativ `"Login"` aus. Im `finally`-Block werden `doc` und `stream` manuell freigegeben.

```csharp
public static async Task InitializeAsync()
{
    Stream stream = null;
    JsonDocument doc = null;

    try
    {
        stream = await FileSystem.OpenAppPackageFileAsync("config.json");
        doc = await JsonDocument.ParseAsync(stream);

        JsonElement connStrings;

        if (doc.RootElement.TryGetProperty("ConnectionStrings", out connStrings))
        {
            JsonElement supabaseConn;
            JsonElement loginConn;

            if (connStrings.TryGetProperty("Supabase", out supabaseConn))
            {
                string value = supabaseConn.GetString();

                if (string.IsNullOrEmpty(value) == false)
                {
                    ConnectionString = value;
                }
                else
                {
                    ConnectionString = string.Empty;
                }
            }
            else if (connStrings.TryGetProperty("Login", out loginConn))
            {
                string value = loginConn.GetString();

                if (string.IsNullOrEmpty(value) == false)
                {
                    ConnectionString = value;
                }
                else
                {
                    ConnectionString = string.Empty;
                }
            }

            Debug.WriteLine("[DatabaseConfig] ConnectionString erfolgreich geladen!");
        }
    }
    catch (Exception ex)
    {
        Debug.WriteLine("[DatabaseConfig] Fehler beim Einlesen: " + ex.Message);
    }
    finally
    {
        if (doc != null)
        {
            doc.Dispose();
        }

        if (stream != null)
        {
            await stream.DisposeAsync();
        }
    }
}
```

---

### 2. `ViewModels/CharacterViewModel.cs`

#### Felder, Properties & Konstruktor
- **Properties:** `AvatarName`, `Level`, `XpProgress` (löst zusätzlich `OnPropertyChanged(nameof(XpPercentage))` aus), `XpPercentage` (berechneter Prozent-String), `CurrentRank`, `Starke`, `Ausdauer`, `Beweglichkeit` sowie `TrainierenCommand`.
- **Konstruktor:** Verknüpft `TrainierenCommand` mit `ErhalteXp` und setzt über `UpdateRank()` den Start-Rang.

```csharp
private string _avatarName = "";
private int _level = 1;
private double _xpProgress = 0.0;
private string _currentRank = "IronBro";

private int _starke = 0;
private int _ausdauer = 0;
private int _beweglichkeit = 0;

public string AvatarName { get => _avatarName; set { _avatarName = value; OnPropertyChanged(); } }
public int Level { get => _level; set { _level = value; OnPropertyChanged(); } }

public double XpProgress
{
    get => _xpProgress;
    set { _xpProgress = value; OnPropertyChanged(); OnPropertyChanged(nameof(XpPercentage)); }
}

public string XpPercentage => $"{(int)(XpProgress * 100)} %";
public string CurrentRank { get => _currentRank; set { _currentRank = value; OnPropertyChanged(); } }

public int Starke { get => _starke; set { _starke = value; OnPropertyChanged(); } }
public int Ausdauer { get => _ausdauer; set { _ausdauer = value; OnPropertyChanged(); } }
public int Beweglichkeit { get => _beweglichkeit; set { _beweglichkeit = value; OnPropertyChanged(); } }

public ICommand TrainierenCommand { get; }

public CharacterViewModel()
{
    TrainierenCommand = new Command(ErhalteXp);
    UpdateRank();
}
```

#### Methode: `ErhalteXp()`
- **Zweck:** Erhöht `XpProgress` pro Training um `Math.Max(0.02, 0.35 - (Level * 0.01))`. Ab `1.0` erfolgt ein Level-Up (`Level++`, `XpProgress = 0.0`), die Attribute steigen (`Starke += 2`, `Ausdauer += 1`, `Beweglichkeit += 1`) und `CheckRankUp()` wird aufgerufen.

```csharp
private void ErhalteXp()
{
    double xpGain = Math.Max(0.02, 0.35 - (Level * 0.01));
    XpProgress += xpGain;

    if (XpProgress >= 1.0)
    {
        Level++;
        XpProgress = 0.0;

        Starke += 2;
        Ausdauer += 1;
        Beweglichkeit += 1;

        CheckRankUp();
    }
}
```

#### Methode: `CheckRankUp()`
- **Zweck:** Vergleicht den bisherigen Rang mit dem neu ermittelten Rang aus `UpdateRank()` und zeigt bei einem Aufstieg ein Pop-up über `Shell.Current.DisplayAlertAsync` an.

```csharp
private async void CheckRankUp()
{
    string alterRang = CurrentRank;
    UpdateRank();

    if (CurrentRank != alterRang)
    {
        if (Shell.Current != null)
        {
            await Shell.Current.DisplayAlertAsync(
                "Rangaufstieg! 🎉",
                $"Glückwunsch zum Rangaufstieg! Du bist nun {CurrentRank}.",
                "Weiter so!");
        }
    }
}
```

#### Methode: `UpdateRank()`
- **Zweck:** Ordnet dem aktuellen `Level` den zugehörigen Rang zu (`IronBro` ab 1, `BronzeBro` ab 10, `SilverBro` ab 20, `GoldBro` ab 30, `PlatinBro` ab 40, `DiamondBro` ab 50).

```csharp
private void UpdateRank()
{
    if (Level >= 50) CurrentRank = "DiamondBro";
    else if (Level >= 40) CurrentRank = "PlatinBro";
    else if (Level >= 30) CurrentRank = "GoldBro";
    else if (Level >= 20) CurrentRank = "SilverBro";
    else if (Level >= 10) CurrentRank = "BronzeBro";
    else CurrentRank = "IronBro";
}
```

#### Event & Methode: `PropertyChanged` & `OnPropertyChanged([CallerMemberName] string? propertyName = null)`
- **Zweck:** Informiert die .NET MAUI Benutzeroberfläche über geänderte Property-Werte, damit Bindings automatisch aktualisiert werden.

```csharp
public event PropertyChangedEventHandler? PropertyChanged;
protected void OnPropertyChanged([CallerMemberName] string? propertyName = null)
{
    PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
}
```

## 🛑 Fehlersuche & Besonderheiten
- **Symptom:** Unterschiedliche Schlüsselnamen für die Verbindungszeichenfolge in `config.json`.
- **Ursache:** Je nach Entwicklungsstand wurde `"Supabase"` oder `"Login"` als JSON-Schlüssel verwendet.
- **Lösung:** `DatabaseConfig.InitializeAsync()` prüft zuerst `"Supabase"` und fällt bei Bedarf automatisch auf `"Login"` zurück.
- **Besonderheit:** `CharacterViewModel` verwaltet die Avatar-Werte aktuell ausschließlich lokal im Arbeitsspeicher (`XpProgress` als `double` von `0.0` bis `1.0`).

