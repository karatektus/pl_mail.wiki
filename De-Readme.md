<!-- translated-from: README.md sha1:f45a286d3603b3b5379a0d4d53e1caddda559de9 -->

# plMail-Dokumentation

Das Handbuch. Die [README](https://github.com/karatektus/pl_mail/blob/main/README.md) sagt, was plMail ist, und bringt dich zu einer
laufenden Instanz; hier steht alles, was danach kommt — jede Funktion und ihre Bedienung, die
Installation auf dem, was du zur Verfügung hast, die Registrierung der Google- und
Microsoft-Anwendungen, mit denen plMail spricht, und wie die Teile darunter arbeiten.

Gespiegelt ins [GitHub-Wiki](https://github.com/karatektus/pl_mail/wiki), das aus diesen
Dateien erzeugt wird. Bearbeite sie hier; im Wiki-Browser vorgenommene Änderungen überschreibt
die nächste Spiegelung.

| Wenn du … willst | Fang an bei |
|---|---|
| eine Funktion benutzen | [plMail verwenden](#plmail-verwenden) |
| es installieren oder betreiben | [Installieren und betreiben](#installieren-und-betreiben) |
| Gmail, Outlook oder einen CalDAV-Server anbinden | [Anbieter](#anbieter) |
| die Interna verstehen oder erweitern | [Wie es funktioniert](#wie-es-funktioniert) |

---

## plMail verwenden

Eine Seite pro Bereich. Jede endet mit Verweisen nach [Wie es funktioniert](#wie-es-funktioniert),
wo der Mechanismus dahinter steht.

| Seite | Worum es geht |
|---|---|
| [Mail](De-Features-Mail) | Lesen, Konversationen, Labels, Suche und ihre Operatoren, Zurückstellen, Anhänge, Verfassen, Signaturen, Emoji und eingebettete Bilder, später senden, Lesebestätigungen, Entwürfe, Senden rückgängig machen |
| [Konten und Aliase](De-Features-Accounts) | Gmail-, Outlook- und IMAP-Konten hinzufügen, Absendeadressen, Einstellungen pro Konto |
| [Zustand der Konten](De-Features-Health) | Was kaputt ist und was es behebt, ein Konto neu verbinden, ohne seine Post zu verlieren, die zwei Arten, wie Push kaputtgeht |
| [Vorlagen](De-Features-Templates) | Wiederverwendbare Nachrichten, der Ordnerbaum, der deine Konten spiegelt, Variablen für Empfänger, Absender, Signatur und Datum, Einfügen beim Verfassen |
| [Filter](De-Features-Filters) | Bedingungsbäume, Aktionen, die Rückübersetzung in einen Satz, eine Regel auf bereits eingetroffene Mail anwenden |
| [Arbeitsbereiche](De-Features-Workspaces) | Die Bereiche anordnen: nebeneinander und übereinander teilen, das Bereichsmenü, die Tastatur, gespeicherte Arbeitsbereiche, das Layout-Menü und der Bearbeitungsmodus |
| [Kalender](De-Features-Calendar) | Die vier Ansichten und das Zeitraster, Termine anlegen und bearbeiten, Wiederholungen, eine einzelne Termininstanz bearbeiten, der Kalenderbereich |
| [Einladungen und Termine aus E-Mails](De-Features-Calendar-Invitations) | Zu- und Absagen, Termine aus Einladungen und aus gewöhnlichem Fließtext, Vorschläge, „Demnächst“ |
| [Erinnerungen](De-Features-Calendar-Alerts) | Erinnerungen setzen, wie sie zugestellt werden, was eine frische Installation braucht, damit sie ankommen |
| [Verbundene Kalender](De-Features-Calendar-Sync) | Google-, Microsoft- und CalDAV-Kalender abonnieren, Abgleich in beide Richtungen, ICS-Import, -Export und Feed-Abonnements, doppelte Termine |
| [Teilen und Buchen](De-Features-Calendar-Sharing) | Freigabelinks und was jeder preisgibt, Buchungsseiten, wie eine Buchung ankommt |
| [Aufgaben](De-Features-Tasks) | Deine Aufgabenlisten neben der Mail: Mein Tag, Schritte, Wiederholungen, Erinnerungen, Dateien und Abgleich in beide Richtungen mit einem CalDAV-Server |
| [Kontakte](De-Features-Contacts) | Das Adressbuch: eigene und synchronisierte Kontakte nebeneinander, Bearbeiten, Duplikate und Zusammenführen, vCard- und CSV-Import und -Export |
| [Dateien und Integrationen](De-Features-Integrations) | Anhängen aus und Speichern in Drive, Photos, OneDrive, Dropbox, Nextcloud, OpenCloud, Immich, Paperless-ngx und WebDAV |
| [Sicherheit](De-Features-Security) | Dein Passwort ändern, Zwei-Faktor-Authentifizierung, Wiederherstellungscodes, gemerkte Geräte, App-Passwörter, Sitzungen |
| [Verschlüsselung](De-Features-Encryption) | Deine OpenPGP-Schlüssel, die Recovery-Phrase, bekannte Geräte, Schlüssel importieren und exportieren, was ein Passwort-Reset mit ihnen macht |
| [Andere Clients](De-Features-Clients) | Einen JMAP-Client verbinden, Passwörter pro App, die PWA und Browser-Benachrichtigungen |
| [Darstellung](De-Features-Appearance) | Themes, eigene Farben und Hintergrund, was eine Listenzeile zeigt, Schriftart und Textgröße, Dichte je Bereich, Import und Export, Sprache |
| [Administration](De-Features-Admin) | Benutzer und Rollen, ein Konto abschalten, Integrationen freischalten, Monitoring, Warteschlangen und der Versions-Chip |

## Installieren und betreiben

| Seite | Worum es geht |
|---|---|
| [Docker Compose](De-Install-Docker) | Der unterstützte Weg, von Anfang bis Ende |
| [Hinweise zu den Plattformen](De-Install-Platforms) | Linux, Windows über WSL2, macOS und NAS-Geräte |
| [Unraid](De-Install-Unraid) | Ein plMail-Container neben einem Postgres-Container, aus Community Applications |
| [Hinter einem Reverse Proxy](De-Install-Reverse-Proxy) | TLS, `APP_PUBLIC_URL`, `TRUSTED_PROXIES` — und was ohne sie kaputtgeht; die Pfade, die ein SSO-Gateway wie Pangolin oder Authentik durchlassen muss |
| [Konfigurationsreferenz](De-Install-Configuration) | Jede Umgebungsvariable, was sie tut und was passiert, wenn sie falsch steht |
| [Sichern und Wiederherstellen](De-Install-Backup-Restore) | Was zu sichern ist, der Verschlüsselungsschlüssel und die Wiederherstellung auf einem neuen Host |
| [Konfigurationssicherung](De-Install-Config-Backup) | Einstellungen und Zugangsdaten einer Installation als eine verschlüsselte Datei zu einer anderen tragen |
| [Aktualisieren](De-Install-Upgrading) | Migrationen laufen beim Start, was das bedeutet, und wie du erkennst, welcher Build läuft |
| [Demo-Modus](Install-Demo-Mode) | Eine öffentliche Demo betreiben: Wegwerf-Postfächer, Mail nach Drehbuch, und was dabei abgeschaltet wird |
| [Fehlersuche](De-Install-Troubleshooting) | Health-Checks, die Warteschlange, Protokolle und die Fehler, die tatsächlich vorgekommen sind |

## Anbieter

Jede Seite nennt die genaue Konsole, die genauen Häkchen und die genauen Redirect-URIs.

| Seite | Worum es geht |
|---|---|
| [Google](De-Providers-Google) | Cloud-Projekt, OAuth-Client, Scopes für Mail und Kalender, Pub/Sub für Gmail-Push, Watch-Kanäle für den Kalender und Domain-Verifizierung |
| [Microsoft](De-Providers-Microsoft) | App-Registrierung in Azure, Redirect-URIs, delegierte Berechtigungen, Wahl des Tenants, Graph-Abonnements |
| [IMAP und SMTP](De-Providers-Imap-Smtp) | Gewöhnliche Postfächer, IDLE, und die Einstellungen, über die sich die Server uneinig sind |
| [JMAP](De-Providers-Jmap) | Stalwart, Fastmail und andere JMAP-Server: Mail, Kalender und Kontakte mit einer Anmeldung, Senden über den Server, und Push |
| [CalDAV](De-Providers-Caldav) | Discovery, App-Passwörter, und die Server, die getestet wurden |
| [CardDAV](De-Providers-Carddav) | Adressbücher von Nextcloud und anderen Servern: Vorschläge beim Schreiben, Bearbeiten, und Synchronisation in beide Richtungen |
| [ICS-Feeds](De-Providers-Ics-Feeds) | Einen veröffentlichten Kalender per URL abonnieren, und warum manche Adressen abgelehnt werden |
| [Single Sign-on](De-Providers-Oidc) | Anmeldung bei plMail über Authentik, Keycloak oder einen anderen OpenID-Connect-Anbieter: Einrichtung, Verknüpfung von Konten und automatisches Anlegen |

## Wie es funktioniert

Tiefer als die Notizen in [CONTRIBUTING](https://github.com/karatektus/pl_mail/blob/main/CONTRIBUTING.md), und gedacht für jemanden, der
plMail prüft oder erweitert, statt es zu betreiben.

| Seite | Worum es geht |
|---|---|
| [Architektur](De-Internals-Architecture) | Die Schichten, was wo liegt, und die Regeln, die das so halten |
| [Mail-Ingest](De-Internals-Mail-Ingest) | Der Weg vom Anbieter in die Datenbank, Zuordnung zu Konversationen, Kategorisierung |
| [Das Kalendermodell](De-Internals-Calendar-Model) | JSCalendar in jsonb, projizierte Spalten, Termininstanzen, Wiederholungen und Ausnahmen |
| [Die Sync-Engine](De-Internals-Calendar-Sync-Engine) | Der Treibervertrag, den jeder Anbieter erfüllt, Push-Kanäle, Deduplizierung |
| [KI-Unterstützung](Internals-Ai-Assist) | Die optionalen Modell-Funktionen: was standardmäßig aus ist und warum das Vektor-Design ohne pgvector auskommt |
| [Terminerkennung](De-Internals-Event-Extraction) | Wie aus einer Einladung und wie aus einem Satz ein Kalendereintrag wird |
| [Ordner und Labels](Internals-Folders-And-Labels) | Ein Ordner ist ein Ort, ein Label eine Markierung: das Modell, die Ordneraktionen bei IMAP und die Schritte, die noch kommen |
| [JMAP](De-Internals-Jmap) | Was umgesetzt ist, was bewusst nicht, und die Id-Räume |
| [Sicherheitsmodell](De-Internals-Security-Model) | Verschlüsselung im Ruhezustand, die Geheimnisdatei, Token, und was ein öffentlicher Link erreicht |

Wer einen Client schreibt, sollte zusätzlich
[Client development](De-Client-Development) lesen — die Referenz auf Protokollebene.

---

## Konventionen auf diesen Seiten

- **Befehle** stehen so, wie du sie gegen eine Compose-Installation ausführen würdest:
  `docker compose exec php php bin/console <command>`. Lass das Präfix weg, wenn du plMail
  direkt betreibst.
- **Pfade in den Einstellungen** werden als `Einstellungen → Kalender → Verbundene Kalender`
  geschrieben.
- **Ein Abschnitt „Fallstricke“** am Ende einer Seite sammelt die Fallen — den Fehler, dessen
  Ursache sich aus dem Symptom nicht erschließt. Sie stehen dort, weil sie passiert sind.


---

*This page is generated from [`docs/de/README.md`](https://github.com/karatektus/pl_mail/blob/main/docs/de/README.md). Edit it there — changes made here are overwritten on the next push to `main`.*
