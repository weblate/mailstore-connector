# Mailstore Utils

Unlock the potential of Axon Ivy's Mailstore utility to streamline your process
automation endeavors, simplifying email management within your business
processes. This versatile utility:

- Nahtlose Integration mit IMAP- und POP3-Mail-Speichern.
- Gewährleistet Datensicherheit durch robuste SSL-Verschlüsselung.
- Beschleunigen Sie Ihre Integrationsbemühungen mit einer benutzerfreundlichen,
  kopierfertigen Demo-Implementierung.

Bitte beachten Sie, dass der umfassende Funktionsumfang ausschließlich über das
IMAP-E-Mail-Protokoll zugänglich ist, während POP3 nur grundlegende Funktionen
bietet.

## Demo

Es werden zwei Demo-Prozesse bereitgestellt:

- Einer davon ist als Ivy-Unterprozess „ **” implementiert.**
- Eine als Java-Dienstfunktion „ **” implementierte Funktion.**

> Beide erfüllen dieselbe Aufgabe – wählen Sie den Integrationsstil, der Ihren
> Anforderungen entspricht.

Beide Demos verbinden sich mit einem IMAP-Posteingang von **** .

Zu Testzwecken können Sie Folgendes verwenden:

- Ein Docker-Container wie
  [`virtua-sa/docker-mail-devel`](https://github.com/virtua-sa/docker-mail-devel)
- Ein öffentlicher IMAP-Testdienst wie [Ethereal](https://ethereal.email/)
- Jeder IMAP-fähige Client wie [Thunderbird](https://www.thunderbird.net/de/)

Die Demo liest Nachrichten aus dem Standard-Posteingang, die den folgenden Text
enthalten: `Test 999` (wobei `999` eine beliebige Zahl ist).

Für jede übereinstimmende Meldung gilt Folgendes:

- Speichert die Nachricht als Dokument im Fall „ **“.**
- Extrahiert alle Bildteile aus „ **“**
- Protokolliert relevante Metadaten im Ivy-Protokoll „ **“.**

> Um dies zu testen, bereiten Sie solche Nachrichten im Posteingang vor.\
> Die Nachrichten befinden sich unter **und werden nicht gelöscht oder
> verschoben**, damit die Tests wiederholbar und sicher sind.

### 📝 Ausgabe & Ausblick

- Alle Ausgaben werden in das Ivy-Protokoll „ **“ geschrieben:**.
- In einer zukünftigen Version wird möglicherweise eine einfache GUI hinzugefügt
  – bleiben Sie dran!

## Verwendung

### Aus Java oder Ivy Script

1. Use
   `com.axonivy.utils.mailstore.MailStoreService.messageIterator(String, String, String, boolean, Predicate<Message>, Comparator<Message>)`
   to obtain an iterator over new emails in a specific folder of a mail store.
   You can then iterate through these messages based on the provided filter and
   configuration flags.
  - Wenn ein Zielordner „ **“ angegeben ist (** ), werden erfolgreich
    bearbeitete Nachrichten dorthin verschoben ( **) (** ).
  - Wenn das Löschflag „ **“** gesetzt ist, werden erfolgreich bearbeitete
    Nachrichten stattdessen aus dem Quellordner gelöscht **** .


2. Es kann ein Filter definiert werden, der nur bestimmte Nachrichten auswählt.
   Es stehen Standardfilter zur Verfügung, um Teile des Betreffs **,**, **, des
   Absenders**, **, der Empfänger** und mehr auszuwählen.
  - Filter basieren auf der Standard-Java- `-Schnittstelle Predicate<message>`
    und können mithilfe von Standard-Java-Funktionen wie `Predicate.and(...)`
    oder `Predicate.or(...)` einfach definiert und kombiniert werden.</message>


3. Ähnlich wie der Filter folgt auch die Sortierung der Standard-Java-
   `-Schnittstelle Comparator<message>` und kann nach Sendedatum, Empfangsdatum,
   Betreff usw. sortieren.</message>

4. Ein typischer Aufruf, der E-Mails mit einem bestimmten Betreff wie „
   `Request 12345` ” aus dem Posteingang „ `” im Ordner „` ” liest und sie nach
   erfolgreicher Verarbeitung in das Archiv „ `” im Ordner „` ” verschiebt, kann
   wie folgt geschrieben werden:

```java
MessageIterator it = MailsStoreService.messageIterator("etherealImaps", "INBOX", "archive", true, MailStoreService.subjectMatches(".*Request [0-9]+.*"), new MessageComparator())
```

Wenn Sie eine E-Mail erfolgreich bearbeitet haben, sollten Sie die Funktion „
`handledMessage(boolean)` ” aufrufen.\
Dadurch wird der Iterator angewiesen, die konfigurierte Aktion (z. B.
Verschieben oder Löschen) für diese Nachricht auszuführen.

Wenn Sie **statt** aufrufen oder wenn Sie es mit `false` aufrufen, bleibt die
Nachricht im Speicher und wird beim nächsten Durchlauf erneut zugestellt.


### Als Teilprozess

All Email-handling can also be performed calling the provided sub-process
`MailStoreUtils.handleMessages` and overriding the process to handle a single
email `MessageHandler.handleMessage`. Handling of emails will be marked as
successful, when the overridden process returns with `handled=true` (and does
not throw an error).

### Nachrichtenverarbeitung

Handling a single message is easily supported by the
`com.axonivy.utils.mailstore.MessageService.getAllParts(Message, boolean, Predicate<Part>)`
and other convenience functions. The functions support old style mails with text
only and also MIME mails which can contain many different parts and even
email-attachments. The basic idea is to pass a message and a filter to this
function and then get back a list of `parts` matching the filter. Again, filters
follow the standard Java `Predicate<Message>` interface and can be easily
defined and combined with existing Java functionality (like `Predicate.and` or
`Predicate.or`).

Ein typischer Aufruf zum Extrahieren aller Bilder aus einer E-Mail würde wie
folgt aussehen:

```java
Collection<Part> images = MessageService.getAllParts(message, false, MessageService.isImage("*"));
```

Zusätzliche Komfortfunktionen werden bereitgestellt, um

* Laden und Speichern von Nachrichten
* Extrahieren Sie alle Texte.
* Binärinhalt eines Teils lesen

## Setup

Konfigurieren Sie einen oder mehrere Mailstores in globalen Variablen. Ein
Mailstore wird durch einen Namen und einen globalen Variablenabschnitt mit
Zugriffsinformationen identifiziert. Das folgende Beispiel zeigt die
Verbindungsinformationen für einen Mailstore, der unter dem Namen
`etherealImaps` zugänglich sein sollte. Fügen Sie diesen Variablenblock in Ihr
Projekt ein. Mindestens `protocol`, `host`, `user` und `password` müssen
definiert sein (beachten Sie das verschlüsselte `password` und die Werteliste
für `protocol`, die später einige Eingabehilfen im Engine-Cockpit bereitstellen
wird).

If you want to see utility logs, enable the `debug` switch.\
If your utility requires special settings, you can define them in the
`properties` section.


```yaml
Variables:
  mailstoreUtils:
    etherealImaps:
      # [enum: pop3, pop3s, imap, imaps]
      protocol: 'imaps'
      # Host for store utility
      host: 'imap.ethereal.email'
      # Port for store utility (only needed if not default)
      port: -1
      # User name for store utility
      user: 'myname@ethereal.email'
      # Password for store utility
      # [password]
      password: '${encrypt:mypassword}'
      # show debug output for utility
      debug: true
      # Additional properties for store utility,
      # see https://javaee.github.io/javamail/docs/api/com/sun/mail/imap/package-summary.html
      properties:
          # mail.imaps.ssl.checkserveridentity: false
          # mail.imaps.ssl.trust: '*'
```

OAuth 2.0-Unterstützung: Azure client_credential/password Grant Flow

## Übersicht

Dieses Dokument beschreibt die Schritte zur Konfiguration der OAuth
2.0-Unterstützung mithilfe des
Azure-Client-Anmeldeinformations-Gewährungsflusses.

### Konfigurationsschritte
1. Stellen Sie sicher, dass die erforderlichen Eigenschaften für JavaMail
   aktiviert sind, damit OAuth 2.0 unterstützt wird. Weitere Informationen
   finden Sie in der
   [JavaMail-API-Dokumentation](https://javaee.github.io/javamail/docs/api/com/sun/mail/imap/package-summary.html#:~:text=or%20confidentiality%20layer.-,OAuth%202.0%20Support,-Support%20for%20OAuth).

```yaml
properties:
          # only set below credential when you go with oauth2
          mail.imaps.auth.mechanisms: 'XOAUTH2'
          mail.imaps.sasl.enable: 'true'
          mail.imaps.sasl.mechanisms: 'XOAUTH2'
```

2. Hinzufügen von Anmeldeinformationen für die Azure-Authentifizierung Fügen Sie
   Ihre Azure-Anmeldeinformationen in die Authentifizierungskonfiguration ein.
```yaml
# Basic: username and password, AzureOauth2UserPasswordProvider: currently only support OAuth2 client credentials grant flow
      # com.axonivy.utils.oauth.BasicUserPasswordProvider for Basic Authentication
      # com.axonivy.utils.oauth.AzureOauth2UserPasswordProvider for AzureOauth2UserPasswordProvider
      userPasswordProvider: 'com.axonivy.utils.oauth.AzureOauth2UserPasswordProvider'

      # only set below credential when you go with oauth2
      # tenant to use for OAUTH2 request.
      # set the Azure Directory (tenant) ID, for application requests.
      tenantId: ''
      # Your Azure Application (client) ID, used for OAuth2 authentication
      appId: ''
      # Secret key from your applications "certificates & secrets" (client secret)
      secretKey: ''
      # for client_credentials: https://outlook.office365.com/.default
      scope: ''
      #[client_credentials]
      grantType: '
```

3. Stellen Sie eine vollständige YAML-Konfigurationsdatei bereit Stellen Sie
   sicher, dass eine vollständig konfigurierte YAML-Datei für die Anwendung
   verfügbar ist.
```yaml
Variables:
  mailstoreUtils:
    localhostImapAzureOauth2Authentication:
      # [enum: pop3, pop3s, imap, imaps]
      protocol: 'imap'
      # Host for store connection
      host: 'localhost'
      # Port for store connection (only needed if not default)
      port: -1
      # User name for store connection
      user: 'debug@localdomain.test'
      # Password for store connection
      # [password]
      password: ''
      # show debug output for connection
      debug: true
      # Additional properties for store connection,
      # see https://javaee.github.io/javamail/docs/api/com/sun/mail/imap/package-summary.html
      properties:
          mail.imaps.ssl.checkserveridentity: false
          mail.imaps.ssl.trust: '*'
          # only set below credential when you go with oauth2
          mail.imaps.auth.mechanisms: 'XOAUTH2'
          mail.imaps.sasl.enable: 'true'
          mail.imaps.sasl.mechanisms: 'XOAUTH2'

      # Basic: username and password, AzureOauth2UserPasswordProvider: currently only support OAuth2 client credentials grant flow
      # com.axonivy.utils.oauth.BasicUserPasswordProvider for Basic Authentication
      # com.axonivy.utils.oauth.AzureOauth2UserPasswordProvider for AzureOauth2UserPasswordProvider
      userPasswordProvider: 'com.axonivy.utils.oauth.AzureOauth2UserPasswordProvider'

      # only set below credential when you go with oauth2
      # tenant to use for OAUTH2 request.
      # set the Azure Directory (tenant) ID, for application requests.
      tenantId: ''
      # Your Azure Application (client) ID, used for OAuth2 authentication
      appId: ''
      # Secret key from your applications "certificates & secrets" (client secret)
      secretKey: ''
      # for client_credentials: https://outlook.office365.com/.default
      scope: ''
      #[client_credentials/password]
      grantType: ''
  # login url microsoft azure
  azureOAuth:
    loginUrl: 'login.microsoftonline.com'
```
> [!NOTE] The variable path `mailstore-utils` is renamed to `mailstoreUtils`
> from 13.

4. Set Up the Authentication Provider Before calling the mailstore utility, you
   need to provide an authentication provider.
```java
Class<?> clazz = Class.forName("com.axonivy.utils.oauth.AzureOauth2UserPasswordProvider");
	UserPasswordProvider userPasswordProvider = (UserPasswordProvider) clazz.getDeclaredConstructor().newInstance();
  MailStoreService.registerUserPasswordProvider(storeName, userPasswordProvider);
```
