# 📝 ON-5 (Sprint 1) – Authentifizierung (Login, Registrierung & JWT)

## 🎯 Ziel (User Story)
Als Frontend-System (Mobile App) möchte ich Benutzerdaten (E-Mail, Passwort) an das Backend senden können und bei Erfolg ein sicheres Token zurückbekommen, damit der Nutzer eingeloggt bleibt.

## ✅ Akzeptanzkriterien und Umsetzung
| Kriterium | Umsetzung |
| :--- | :--- |
| **POST-Endpunkt `/api/auth/login` bereitgestellt** | `AuthController.Login` nimmt `LoginRequest` (`Email`, `Password`) unter `[Route("api/auth")]` und `[HttpPost("login")]` entgegen. |
| **Credentials werden geprüft** | `AuthController.Login` liest das gespeicherte Passwort über eine parametrisierte `Npgsql`-Abfrage aus der Tabelle `"Login"` aus und vergleicht es mit dem eingegebenen Passwort. |
| **Erfolg: HTTP `200 OK` + JWT** | `CreateJwtToken` erzeugt ein mit HMAC-SHA256 signiertes JWT (7 Tage Gültigkeit). `Login` liefert `200 OK` mit `LoginResponse` (`Token`, `Message`); `AuthService.LoginAsync` speichert das Token in `AuthToken`. |
| **Fehler: HTTP `401 Unauthorized`** | Fehlt das Konto oder stimmt das Passwort nicht überein, gibt `AuthController.Login` `401 Unauthorized` zurück; `AuthService.LoginAsync` wandelt das in `AuthResult(false, ...)` um. |

## 📂 Betroffene Dateien
| Datei | Änderung |
| :--- | :--- |
| `GymClash.Api/Controllers/AuthController.cs` | API-Controller mit `POST /api/auth/login` (`Login`) und JWT-Erstellung (`CreateJwtToken`) implementiert. |
| `GymClash.Api/Models/AuthModels.cs` | DTO-Klassen `LoginRequest` und `LoginResponse` für Request-Body und Antwort definiert. |
| `Services/AuthService.cs` | Klassen `AuthResult`, `UserAccount` und statischer Service `AuthService` (`GetBaseApiUrl`, `LoginAsync`, `RegisterAsync`, `Logout`) implementiert. |

## 💻 Technische Umsetzung

### 1. `GymClash.Api/Controllers/AuthController.cs`

#### Klasse: `AuthController` (erbt von `ControllerBase`)
- **Attribute:** `[ApiController]` und `[Route("api/auth")]` binden den Controller an die Basisroute `/api/auth`.
- **Zweck:** Nimmt Login-Anfragen entgegen, prüft die Zugangsdaten und stellt ein signiertes JWT aus.
- **Feld & Konstruktor:** `private IConfiguration _configuration;` wird per Dependency Injection im Konstruktor `AuthController(IConfiguration configuration)` gesetzt und dient zum Auslesen von `appsettings.json`.

```csharp
private IConfiguration _configuration;

public AuthController(IConfiguration configuration)
{
    this._configuration = configuration;
}
```

#### Methode: `Login([FromBody] LoginRequest request)`
- **Route & Rückgabe:** `[HttpPost("login")]`, Rückgabewert `Task<IActionResult>`.
- **Zweck:** Prüft die empfangenen Login-Daten, fragt das Passwort aus `"Login"` ab und liefert bei Erfolg `200 OK` mit JWT, sonst `400`, `401` oder `500`.
- **Ablauf:**
  1. Prüft `request == null` sowie leere `Email`/`Password`-Werte (`400 Bad Request`) und entfernt Randleerzeichen via `.Trim()`.
  2. Liest `ConnectionStrings:Supabase` aus `_configuration` (fehlt der Wert, Rückgabe `500`).
  3. Fragt `"Passwort"` mit `LOWER("Login-Email") = LOWER(@email)` parametrisiert über `NpgsqlDataSource` und `NpgsqlCommand` ab.
  4. Gibt `401 Unauthorized` zurück, wenn kein Ergebnis vorhanden ist oder das Passwort abweicht.
  5. Erstellt per `CreateJwtToken(email)` das Token und gibt `LoginResponse` mit `200 OK` zurück.
  6. Protokolliert unerwartete Ausnahmen per `Debug.WriteLine` (`500`) und gibt `cmd` sowie `dataSource` im `finally`-Block über `DisposeAsync()` frei.

```csharp
[HttpPost("login")]
public async Task<IActionResult> Login([FromBody] LoginRequest request)
{
    // 1. Validierung des Request-Bodys
    if (request == null)
    {
        return this.BadRequest("Keine Daten empfangen.");
    }

    if (string.IsNullOrEmpty(request.Email) || string.IsNullOrEmpty(request.Password))
    {
        return this.BadRequest("E-Mail und Passwort müssen angegeben werden.");
    }

    string email = request.Email.Trim();
    string enteredPassword = request.Password.Trim();

    // Verbindungszeichenfolge aus appsettings.json auslesen
    string connString = string.Empty;
    if (this._configuration != null)
    {
        connString = this._configuration.GetConnectionString("Supabase");
    }

    if (string.IsNullOrEmpty(connString))
    {
        return this.StatusCode(500, "Verbindungszeichenfolge fehlt in appsettings.json.");
    }

    NpgsqlDataSource dataSource = null;
    NpgsqlCommand cmd = null;

    try
    {
        // 2. Verbindung zur Supabase-Datenbank herstellen
        dataSource = NpgsqlDataSource.Create(connString);

        // Abfrage auf die Tabelle "Login" mit "Login-Email" und "Passwort"
        string sql = "SELECT \"Passwort\" FROM \"Login\" WHERE LOWER(\"Login-Email\") = LOWER(@email) LIMIT 1;";
        cmd = dataSource.CreateCommand(sql);
        cmd.Parameters.AddWithValue("email", email);

        object dbResult = await cmd.ExecuteScalarAsync();

        // Falls kein Konto gefunden wurde -> HTTP 401 Unauthorized laut Akzeptanzkriterium
        if (dbResult == null || dbResult == DBNull.Value)
        {
            return this.Unauthorized("Ungültige E-Mail-Adresse oder falsches Passwort.");
        }

        string storedPassword = string.Empty;
        if (dbResult != null)
        {
            storedPassword = dbResult.ToString().Trim();
        }

        // Passwort-Abgleich: Falsches Passwort -> HTTP 401 Unauthorized laut Akzeptanzkriterium
        if (storedPassword != enteredPassword)
        {
            return this.Unauthorized("Ungültige E-Mail-Adresse oder falsches Passwort.");
        }

        // 3. Korrekte Daten -> JSON Web Token (JWT) generieren
        string token = CreateJwtToken(email);

        // 4. HTTP-Status 200 (OK) sowie JWT zurückgeben
        LoginResponse response = new LoginResponse(token, "Login erfolgreich!");
        return this.Ok(response);
    }
    catch (Exception ex)
    {
        Debug.WriteLine("[AuthController Error]: " + ex.Message);
        return this.StatusCode(500, "Datenbank- oder Serverfehler: " + ex.Message);
    }
    finally
    {
        // Sichere manuelle Ressourcenfreigabe
        if (cmd != null)
        {
            await cmd.DisposeAsync();
        }
        if (dataSource != null)
        {
            await dataSource.DisposeAsync();
        }
    }
}
```

#### Methode: `CreateJwtToken(string email)`
- **Zugriff & Rückgabe:** `private string`.
- **Zweck:** Erstellt und signiert das JWT für 7 Tage.
- **Ablauf:** Nutzt `Jwt:Key` aus `_configuration` (oder den hinterlegten Fallback-String), erstellt daraus einen `SymmetricSecurityKey` mit `HmacSha256`, fügt die Claims `Sub`, `Email` und `Jti` (`Guid.NewGuid()`) hinzu und gibt das fertige Token über `JwtSecurityTokenHandler.WriteToken(token)` zurück.

```csharp
private string CreateJwtToken(string email)
{
    string secretKey = "GymClashSuperSecretKeyFuerTokenSignierung2026!";
    if (this._configuration != null && string.IsNullOrEmpty(this._configuration["Jwt:Key"]) == false)
    {
        secretKey = this._configuration["Jwt:Key"];
    }

    byte[] keyBytes = Encoding.UTF8.GetBytes(secretKey);
    SymmetricSecurityKey securityKey = new SymmetricSecurityKey(keyBytes);
    SigningCredentials credentials = new SigningCredentials(securityKey, SecurityAlgorithms.HmacSha256);

    Claim[] claims = new Claim[]
    {
        new Claim(JwtRegisteredClaimNames.Sub, email),
        new Claim(JwtRegisteredClaimNames.Email, email),
        new Claim(JwtRegisteredClaimNames.Jti, Guid.NewGuid().ToString())
    };

    JwtSecurityToken token = new JwtSecurityToken(
        issuer: "GymClashApi",
        audience: "GymClashMobileApp",
        claims: claims,
        expires: DateTime.UtcNow.AddDays(7),
        signingCredentials: credentials);

    JwtSecurityTokenHandler handler = new JwtSecurityTokenHandler();
    return handler.WriteToken(token);
}
```

---

### 2. `GymClash.Api/Models/AuthModels.cs`

#### Klasse: `LoginRequest`
- **Zweck:** Nimmt `Email` und `Password` aus dem JSON-Request-Body entgegen. Der parameterlose Konstruktor setzt beide Properties auf `string.Empty`.

```csharp
public class LoginRequest
{
    public string Email { get; set; }
    public string Password { get; set; }

    public LoginRequest()
    {
        this.Email = string.Empty;
        this.Password = string.Empty;
    }
}
```

#### Klasse: `LoginResponse`
- **Zweck:** Antwortobjekt für `HTTP 200 OK` mit dem signierten JWT (`Token`) und einer Statusmeldung (`Message`).

```csharp
public class LoginResponse
{
    public string Token { get; set; }
    public string Message { get; set; }

    public LoginResponse(string token, string message)
    {
        this.Token = token;
        this.Message = message;
    }
}
```

---

### 3. `Services/AuthService.cs` (.NET MAUI)

#### Klassen: `AuthResult` & `UserAccount`
- **`AuthResult`:** Einheitlicher Rückgabetyp für Login und Registrierung (`Success`, `Message`).
- **`UserAccount`:** Repräsentiert ein Benutzerkonto (`Email`, `Password`, `RegisteredAt` mit Standardwert `DateTime.UtcNow`).

```csharp
public class AuthResult
{
    public bool Success { get; set; }
    public string Message { get; set; }

    public AuthResult(bool success, string message)
    {
        this.Success = success;
        this.Message = message;
    }
}

public class UserAccount
{
    public string Email { get; set; }
    public string Password { get; set; }
    public DateTime RegisteredAt { get; set; }

    public UserAccount()
    {
        this.Email = string.Empty;
        this.Password = string.Empty;
        this.RegisteredAt = DateTime.UtcNow;
    }
}
```

#### Statische Felder der Klasse `AuthService`
- **`AuthToken`:** Speichert das vom Backend empfangene JWT.
- **`CurrentUserEmail`:** Speichert die E-Mail des aktuell angemeldeten Benutzers.
- **`LastRegisteredEmail`:** Übergibt die zuletzt registrierte E-Mail an die Login-Maske.
- **`BaseApiUrl`:** Wird einmalig über `GetBaseApiUrl()` ermittelt.
- **`httpClient`:** Zentraler `HttpClient` für die API-Aufrufe.

```csharp
public static string AuthToken = string.Empty;
public static string CurrentUserEmail = string.Empty;
public static string LastRegisteredEmail = string.Empty;
private static string BaseApiUrl = GetBaseApiUrl();
private static HttpClient httpClient = new HttpClient();
```

#### Methode: `GetBaseApiUrl()`
- **Zweck:** Gibt auf Android `http://10.0.2.2:5052` (Host-Adresse aus Sicht des Emulators) und sonst `http://localhost:5052` zurück.

```csharp
private static string GetBaseApiUrl()
{
    if (DeviceInfo.Platform == DevicePlatform.Android)
    {
        return "[http://10.0.2.2:5052](http://10.0.2.2:5052)";
    }
    return "http://localhost:5052";
}
```

#### Methode: `LoginAsync(string email, string password)`
- **Zweck:** Sendet `email` und `password` per HTTP-`POST` als JSON an `/api/auth/login`, liest bei `200 OK` die JSON-Property `"token"` in `AuthToken` aus, setzt `CurrentUserEmail` und behandelt `401 Unauthorized`, sonstige Statuscodes sowie Verbindungsfehler mit `AuthResult`.

```csharp
public static async Task<AuthResult> LoginAsync(string email, string password)
{
    if (string.IsNullOrEmpty(email) || string.IsNullOrEmpty(password))
    {
        return new AuthResult(false, "Bitte gib sowohl deine E-Mail als auch dein Passwort ein.");
    }

    email = email.Trim();
    password = password.Trim();

    if (email.Length == 0 || password.Length == 0)
    {
        return new AuthResult(false, "Bitte gib sowohl deine E-Mail als auch dein Passwort ein.");
    }

    try
    {
        string url = BaseApiUrl + "/api/auth/login";
        string jsonBody = "{\"email\":\"" + email + "\",\"password\":\"" + password + "\"}";
        StringContent content = new StringContent(jsonBody, Encoding.UTF8, "application/json");

        HttpResponseMessage response = await httpClient.PostAsync(url, content);
        string responseString = await response.Content.ReadAsStringAsync();

        if (response.StatusCode == HttpStatusCode.OK)
        {
            JsonDocument doc = JsonDocument.Parse(responseString);
            JsonElement root = doc.RootElement;

            if (root.TryGetProperty("token", out JsonElement tokenElement))
            {
                AuthToken = tokenElement.GetString();
            }

            CurrentUserEmail = email;
            doc.Dispose();

            return new AuthResult(true, "Willkommen zurück, " + email + "!");
        }

        if (response.StatusCode == HttpStatusCode.Unauthorized)
        {
            return new AuthResult(false, "Falsches Passwort oder ungültige E-Mail-Adresse.");
        }

        return new AuthResult(false, "Fehler bei der Anmeldung (Status: " + Convert.ToInt32(response.StatusCode) + ").");
    }
    catch (Exception ex)
    {
        Debug.WriteLine("[AuthService API Error]: " + ex.Message);
        return new AuthResult(false, "Verbindung zur API fehlgeschlagen: " + ex.Message);
    }
}
```

#### Methode: `RegisterAsync(string email, string password)`
- **Zweck:** Validiert E-Mail (`@`, `.`), Passwortlänge (`>= 6`) und `DatabaseConfig.HasConnectionString`, prüft Duplikate in `"Registration"`, legt den Benutzer in `"Registration"` an, synchronisiert den Eintrag innerhalb eines eigenen `try/catch` in `"Login"`, speichert `LastRegisteredEmail` und gibt alle `Npgsql`-Ressourcen im `finally`-Block frei.

```csharp
public static async Task<AuthResult> RegisterAsync(string email, string password)
{
    if (string.IsNullOrEmpty(email) || string.IsNullOrEmpty(password))
    {
        return new AuthResult(false, "Bitte gib sowohl eine E-Mail-Adresse als auch ein Passwort ein.");
    }

    email = email.Trim();

    if (email.Contains("@") == false || email.Contains(".") == false)
    {
        return new AuthResult(false, "Bitte gib eine gültige E-Mail-Adresse ein.");
    }

    if (password.Length < 6)
    {
        return new AuthResult(false, "Das Passwort muss mindestens 6 Zeichen lang sein.");
    }

    if (DatabaseConfig.HasConnectionString == false)
    {
        return new AuthResult(false, "Keine Datenbankverbindung konfiguriert.");
    }

    DateTime registeredAt = DateTime.UtcNow;

    UserAccount newAccount = new UserAccount();
    newAccount.Email = email;
    newAccount.Password = password.Trim();
    newAccount.RegisteredAt = registeredAt;

    NpgsqlDataSource dataSource = null;
    NpgsqlCommand checkCmd = null;
    NpgsqlCommand insertRegCmd = null;
    NpgsqlCommand insertLoginCmd = null;

    try
    {
        dataSource = NpgsqlDataSource.Create(DatabaseConfig.ConnectionString);

        // 1. Prüfen, ob die E-Mail bereits existiert (Spalte User_Email in Registration)
        string checkSql = "SELECT COUNT(*) FROM \"Registration\" WHERE LOWER(\"User_Email\") = LOWER(@email);";
        checkCmd = dataSource.CreateCommand(checkSql);
        checkCmd.Parameters.AddWithValue("email", email);

        object countResult = await checkCmd.ExecuteScalarAsync();
        long count = Convert.ToInt64(countResult);

        if (count > 0)
        {
            return new AuthResult(false, "Ein Konto mit dieser E-Mail existiert bereits.");
        }

        // 2. In Registration eintragen (Spalten User_Email und User_Password)
        string insertRegSql = "INSERT INTO \"Registration\" (\"User_Email\", \"User_Password\") VALUES (@email, @password);";
        insertRegCmd = dataSource.CreateCommand(insertRegSql);
        insertRegCmd.Parameters.AddWithValue("email", email);
        insertRegCmd.Parameters.AddWithValue("password", password.Trim());
        await insertRegCmd.ExecuteNonQueryAsync();

        // 3. Synchron in Login eintragen (Spalten "Login-Email" und "Passwort")
        try
        {
            string insertLoginSql = "INSERT INTO \"Login\" (\"Login-Email\", \"Passwort\") VALUES (@email, @password);";
            insertLoginCmd = dataSource.CreateCommand(insertLoginSql);
            insertLoginCmd.Parameters.AddWithValue("email", email);
            insertLoginCmd.Parameters.AddWithValue("password", password.Trim());
            await insertLoginCmd.ExecuteNonQueryAsync();
        }
        catch (Exception exSync)
        {
            Debug.WriteLine("[AuthService Sync to Login]: " + exSync.Message);
        }

        LastRegisteredEmail = email;
        return new AuthResult(true, "Konto für " + email + " erfolgreich registriert!");
    }
    catch (Exception ex)
    {
        Debug.WriteLine("[AuthService Register Error]: " + ex.Message);
        return new AuthResult(false, "Datenbankfehler: " + ex.Message);
    }
    finally
    {
        if (checkCmd != null)
        {
            await checkCmd.DisposeAsync();
        }
        if (insertRegCmd != null)
        {
            await insertRegCmd.DisposeAsync();
        }
        if (insertLoginCmd != null)
        {
            await insertLoginCmd.DisposeAsync();
        }
        if (dataSource != null)
        {
            await dataSource.DisposeAsync();
        }
    }
}
```

#### Methode: `Logout()`
- **Zweck:** Setzt `AuthToken` und `CurrentUserEmail` auf `string.Empty` zurück.

```csharp
public static void Logout()
{
    AuthToken = string.Empty;
    CurrentUserEmail = string.Empty;
}
```

## 🛑 Fehlersuche & Besonderheiten
- **Symptom:** Der Android-Emulator erreicht die lokal laufende API unter `http://localhost:5052` nicht.
- **Ursache:** Im Android-Emulator verweist `localhost` auf das virtuelle Gerät selbst.
- **Lösung:** `GetBaseApiUrl()` schaltet bei `DevicePlatform.Android` automatisch auf `http://10.0.2.2:5052` um.
- **Besonderheit:** `AuthToken` wird aktuell nur statisch im Arbeitsspeicher gehalten und die JSON-Erstellung in `LoginAsync` erfolgt per String-Verkettung; `RegisterAsync` prüft und schreibt direkt per `Npgsql` statt über einen API-Endpunkt.

