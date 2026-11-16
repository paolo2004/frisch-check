# 🥬 FrischCheck

**FrischCheck** ist eine interne Anwendung für die Restaurantküche. Sie erfasst Lebensmittel mit Ablaufdatum, warnt rechtzeitig per
E-Mail und/oder Telegram und zeigt eine FEFO-sortierte Übersicht (First Expired, First Out).
Produkte werden nie gelöscht, sondern als **VERBRAUCHT** oder **WEGGEWORFEN** markiert. So bleiben Verluste messbar.

**Stack:** Java 21 · Spring Boot 3.5 · Maven · JPA/Hibernate · H2 (Entwicklung) / PostgreSQL (Profil `prod`) · Thymeleaf

---

## Projektstruktur

```
frisch_check/
├── pom.xml                                maßgeblicher Build (Maven)
├── mvnw, mvnw.cmd, .mvn/                  Maven Wrapper (kein lokales Maven nötig)
├── build.gradle, settings.gradle, gradle/ Überbleibsel vom Spring-Initializr-Gerüst, wird nicht genutzt
└── src/
    ├── main/
    │   ├── java/com/codewithpaolo/frischcheck/
    │   │   ├── FrischCheckApplication.java
    │   │   ├── config/                    Konfiguration & Start-Initialisierung
    │   │   │   ├── ExpiryProperties.java          app.expiry.*  (Cron, Kategorie-Schwellen)
    │   │   │   ├── NotificationProperties.java    app.notification.*  (E-Mail, Telegram)
    │   │   │   ├── ClockConfig.java               zentrale Clock (testbares "heute")
    │   │   │   ├── SchedulingConfig.java          @EnableScheduling
    │   │   │   └── CategoryDataInitializer.java   legt Kategorien aus der YAML an
    │   │   ├── controller/
    │   │   │   ├── api/                   REST-API (JSON)
    │   │   │   │   ├── ProductApiController.java
    │   │   │   │   ├── CategoryApiController.java
    │   │   │   │   └── ExpiryCheckApiController.java
    │   │   │   └── web/                   Thymeleaf-Oberfläche (HTML)
    │   │   │       └── ProductWebController.java
    │   │   ├── dto/                       Ein-/Ausgabeobjekte der API
    │   │   │   ├── ProductRequest.java / ProductResponse.java
    │   │   │   ├── CategoryRequest.java / CategoryResponse.java
    │   │   │   ├── StatusUpdateRequest.java
    │   │   │   ├── ExpiryCheckResult.java
    │   │   │   ├── ErrorResponse.java
    │   │   │   └── ProductForm.java               Formular-Objekt für Thymeleaf
    │   │   ├── exception/                 Fachliche Fehler + zentrales Handling
    │   │   │   ├── GlobalExceptionHandler.java    @RestControllerAdvice
    │   │   │   ├── ResourceNotFoundException.java -> 404
    │   │   │   ├── BusinessRuleException.java     -> 409
    │   │   │   └── NotificationException.java
    │   │   ├── model/                     JPA-Entities & Enums
    │   │   │   ├── Product.java, Category.java
    │   │   │   └── ProductStatus, ExpiryLevel, StorageLocation, Unit
    │   │   ├── repository/                Datenbankzugriff (Spring Data JPA)
    │   │   │   ├── ProductRepository.java
    │   │   │   └── CategoryRepository.java
    │   │   └── service/                   Geschäftslogik
    │   │       ├── ExpiryService.java             ⭐ Ablauf-Berechnung (Kern)
    │   │       ├── ProductService.java
    │   │       ├── CategoryService.java
    │   │       ├── ExpiryCheckService.java        Prüfung + Nachrichtentext
    │   │       ├── ExpiryCheckScheduler.java      täglicher Trigger (08:00)
    │   │       └── notification/
    │   │           ├── NotificationSender.java    Interface je Kanal
    │   │           ├── NotificationService.java   verteilt an alle aktiven Kanäle
    │   │           ├── EmailNotificationSender.java
    │   │           └── TelegramNotificationSender.java
    │   └── resources/
    │       ├── application.yml            Standard (H2, Zeitzone, Cron, Schwellen, Kanäle)
    │       ├── application.properties     nur spring.application.name
    │       ├── application-prod.yml       PostgreSQL
    │       ├── templates/                 index.html, product-form.html, fragments.html
    │       └── static/css/app.css         mobile-first Styles
    └── test/java/com/codewithpaolo/frischcheck/
        ├── FrischCheckApplicationTests.java  Kontext startet
        └── service/
            ├── ExpiryServiceTest.java             Schwellen, Grenzfälle, FEFO
            ├── ProductServiceTest.java            Statuswechsel-Regeln
            ├── ExpiryCheckServiceTest.java        Nachricht & Versand
            └── notification/NotificationServiceTest.java
```

## Warum diese Schichten?

| Package | Aufgabe | Warum getrennt? |
|---|---|---|
| `controller` | Nimmt HTTP-Requests an, validiert Eingaben (`@Valid`), gibt DTOs zurück. **Keine Logik.** | `api` (JSON) und `web` (HTML) teilen sich dieselben Services. Eine Oberfläche kommt ohne doppelte Logik dazu. |
| `service` | Geschäftsregeln: Ablauf-Stufen, Statuswechsel, Benachrichtigung. | Ohne Web und DB mit Mockito testbar. Hier steckt der eigentliche Wert der App. |
| `repository` | Datenbankzugriff über Spring Data (Methodennamen werden zu SQL). | H2 → PostgreSQL ohne Code-Änderung austauschbar. |
| `model` | JPA-Entities (Tabellen) und Enums. | Datenbankstruktur an einer Stelle. |
| `dto` | Was die API rein- und rauslässt. | Entities bleiben intern: keine ungewollten Felder in der API, keine Lazy-Loading-Fehler, und die API bleibt stabil, auch wenn die DB sich ändert. |
| `config` | Beans, typsichere Properties, Initialdaten. | Konfiguration getrennt von Logik. Werte stehen in der `application.yml` statt im Code. |
| `exception` | Eigene Exceptions und `GlobalExceptionHandler`. | Ein einheitliches Fehlerformat, ohne try/catch in jedem Controller. |

**Ablauf-Stufen** (pro Kategorie konfigurierbar):

```
Tage bis Ablauf  < 0              -> ABGELAUFEN
Tage bis Ablauf <= critical-days  -> KRITISCH
Tage bis Ablauf <= warning-days   -> WARNUNG
sonst                             -> OK
```

Die Stufe wird bei jeder Abfrage aus Ablaufdatum und Kategorie-Schwellen berechnet und nicht gespeichert.
Ändert man die Schwellen einer Kategorie, gilt das sofort für alle Produkte. „Heute“ kommt aus einer zentralen
`Clock` in der Zeitzone `app.timezone` (Standard `Europe/Berlin`), in Tests lässt sich das Datum dadurch fest setzen.

**Statusregeln:**

```
AUF_LAGER -> VERBRAUCHT
AUF_LAGER -> WEGGEWORFEN
```

Ein abgeschlossenes Produkt (VERBRAUCHT/WEGGEWORFEN) kann weder geändert noch zurück auf `AUF_LAGER` gesetzt
werden. Der Zeitpunkt des Statuswechsels wird gespeichert (`statusChangedAt`) und dient als Grundlage für spätere
Verlust-Auswertungen. Es gibt bewusst keinen DELETE-Endpunkt.

---

## Starten

Voraussetzung: **JDK 21 oder neuer**. Maven muss nicht installiert sein, das erledigt der Wrapper.

```bash
# Windows (PowerShell)
.\mvnw.cmd spring-boot:run

# macOS / Linux / Git Bash
./mvnw spring-boot:run
```

Danach:

- **Oberfläche:** http://localhost:8080 (auch am Handy im selben WLAN: `http://<IP-deines-PCs>:8080`)
- **H2-Konsole:** http://localhost:8080/h2-console (JDBC-URL `jdbc:h2:file:./data/restaurant-db`, User `sa`, ohne Passwort)
- **Tests:** `.\mvnw.cmd test` (Mockito wird über die Surefire-Konfiguration als Java-Agent geladen, damit es auch auf neueren JDKs läuft)

Die H2-Datenbank liegt als Datei in `./data/` (per `.gitignore` ausgeschlossen). Die Daten bleiben also
über Neustarts erhalten. Zum Zurücksetzen den Ordner löschen.

> **Fehler „PKIX path building failed“ beim ersten Build?** Ein Virenscanner oder Firmen-Proxy prüft
> HTTPS-Verbindungen, und Java kennt dessen Zertifikat nicht. Lösung: Java den Windows-Zertifikatsspeicher nutzen lassen:
> ```powershell
> $env:MAVEN_OPTS='-Djavax.net.ssl.trustStoreType=Windows-ROOT'
> .\mvnw.cmd spring-boot:run
> ```

### Weboberfläche

Mobile-first Thymeleaf-Oberfläche, gedacht für das Handy in der Küche:

| Seite | Inhalt |
|---|---|
| `/` | **Bald ablaufend** (FEFO, mit Stufe und Text wie „läuft morgen ab“) und **alle Produkte auf Lager**. Je Produkt Buttons „Verbraucht“ und „Weggeworfen“. |
| `/products/new` | Formular zum Erfassen eines Produkts (Eingangsdatum ist mit heute vorbelegt) |

Die Oberfläche nutzt dieselben Services wie die REST-API. Kategorien werden aktuell nur über die API verwaltet.

### Mit PostgreSQL (Profil `prod`)

```bash
docker run -d --name frischcheck-db -e POSTGRES_DB=frischcheck -e POSTGRES_USER=frischcheck \
  -e POSTGRES_PASSWORD=frischcheck -p 5432:5432 postgres:17

./mvnw spring-boot:run -Dspring-boot.run.profiles=prod
```

Zugangsdaten per Umgebungsvariablen: `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`.

---
