## Outlook CalDav Synchronizer ##

> Dies ist die deutsche Übersetzung der [README](https://github.com/aluxnimm/outlookcaldavsynchronizer/blob/master/README.md) des Projekts [aluxnimm/outlookcaldavsynchronizer](https://github.com/aluxnimm/outlookcaldavsynchronizer).

Outlook-Plugin, welches Ereignisse, Aufgaben und Kontakte zwischen Outlook und Google, SOGo, Horde oder einem anderen CalDAV- oder CardDAV-Server synchronisiert. Unterstützte Outlook-Versionen sind 2021, 2019, 2016, 2013, 2010 und 2007 sowie Office 365 für Desktop.

### Projekt-Homepage ###
[http://caldavsynchronizer.org](http://caldavsynchronizer.org)

### Lizenz ###
[Affero GNU Public License](https://www.gnu.org/licenses/agpl-3.0.html)

### Autoren ###

- [Gerhard Zehetbauer](https://sourceforge.net/u/nertsch/profile/)
- [Alexander Nimmervoll](https://sourceforge.net/u/nimm/profile/)

Dieses Projekt wurde 2015 zunächst als Masterarbeit an der [Technischen Universität Wien](http://www.technikum-wien.at) im Studiengang Software Engineering gestartet und wird jetzt von Generalize-IT Solutions OG, FN 466962i, 1210 Wien, Österreich betrieben.

Outlook CalDav Synchronizer ist eine freie und Open-Source-Software (FOSS). Sie können das Projekt jedoch unterstützen, indem Sie bei Sourceforge oder direkt bei PayPal spenden.

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=PWA2N6P5WRSJJ&lc=US).

### Recall.ai - Kalenderintegrations-API für Meeting-Aufzeichnungen ###

Wenn Sie Tools entwickeln, die Meeting-Aufzeichnungen automatisieren und Daten aus Kalenderereignissen verwenden, sehen Sie sich die [kostenlose Kalenderintegrations-API von Recall.ai](https://www.recall.ai/product/calendar-integration-api?utm_source=github&utm_medium=sponsorship&utm_campaign=aluxnimm-outlookcaldavsynchronizer) an. Sie verbindet sich mit Google Calendar und Outlook, um Meeting-Bots für Zoom, Google Meet, Microsoft Teams und weitere Dienste zu planen, und verknüpft Transkripte und Teilnehmerdaten mit Kalenderereignissen.

### Zusammenarbeit mit Nextcloud ###

Zu unserer Zusammenarbeit mit Nextcloud siehe [https://nextcloud.com/blog/nextcloud-offers-caldav-synchronizer-for-outlook-users/](https://nextcloud.com/blog/nextcloud-offers-caldav-synchronizer-for-outlook-users/).

Für eine mögliche Unternehmensunterstützung (Enterprise-Kunden) kontaktieren Sie uns bitte [hier](https://caldavsynchronizer.org/enterprise/contact/)!

### Empfohlener Android DAV-Client ###

Wir arbeiten eng zusammen und testen die Interopabilität mit DAVx⁵ für Android. Siehe [https://www.davx5.com](https://www.davx5.com), wir können es wirklich weiterempfehlen! Zusammen mit DAVx⁵ haben wir jetzt experimentelle Unterstützung für die Farbgebung nach Ereignissen eingebaut, indem die Farbe der Outlook-Kategorie dem Attribut COLOR des Ereignisses zugeordnet wird.

### Getestete CalDAV-Server ###

- Baïkal
- Cozy Cloud
- cPanel
- Cyrus Imap 2.5
- DAViCal
- EGroupware
- FastMail
- Fruux
- GMX
- Google Calendar
- Group-Office
- Horde Kronolith
- iCloud
- Kolab
- Landmarks
- Mac OS X Server
- mail.ru
- mailbox.org
- Nextcloud
- One.com
- Open-Xchange
- Owncloud
- Posteo
- Radicale
- SabreDAV
- SmarterMail
- SOGo
- Synology DSM
- Tine 2.0
- Yahoo
- Yandex
- Zimbra 8.5
- Zoho Calendar

### Features ###

- Open Source AGPL, das einzige kostenlose Outlook CalDav-Plugin
- Zwei-Wege-Synchronisation
- Unterstützung für Lokalisierung
- SSL / TLS-Unterstützung, Unterstützung für selbstsignierte Zertifikate und Authentifizierung von Clientzertifikaten
- Manuelle Proxy-Konfigurationsunterstützung für NTLM oder Basic-Auth-Proxys
- Automatische Erkennung von Kalendern und Adressbüchern
- Konfigurierbarer Synchronisationsbereich
- Synchronisieren Sie mehrere Kalender pro Profil
- Synchronisieren Sie Erinnerungen, Kategorien, Wiederholungen mit Ausnahmen, Wichtigkeit, Transparenz
- Synchronisieren Sie Organizer und Teilnehmer und den eigenen Antwortstatus
- Task-Unterstützung
- Google native Kontakte-API-Unterstützung mit Zuordnung von Google-Kontaktgruppen zu Outlook-Kategorien.
- Unterstützung für Google-Tasklisten (Synchronisierung über Google Task Api mit Outlook-Aufgabenordnern)
- CardDAV-Unterstützung zum Synchronisieren von Kontakten
- Ordnen Sie Outlook-Verteilungslisten Kontaktgruppen im SOGo VLIST-, KIND: GROUP- oder iCloud-Gruppenformat zu
- Zeitgesteuerte Synchronisation
- Änderungsgesteuerte Synchronisation
- Manuell ausgelöste Synchronisation
- Unterstützung für die Synchronisierung der WebDAV-Sammlung (RFC 6578)
- Kategoriefilterung (CalDAV-Kalender / -Tasks mit Outlook-Kategorien synchronisieren)
- Ordnen Sie die CalDAV-Serverfarben den Outlook-Kategorienfarben zu
- Zeigt Berichte über die letzten Synchronisierungsläufe und den Status an
- Taskleistensymbol mit Benachrichtigungen
- Massenerstellung mehrerer Profile
- Verwenden Sie die Servereinstellungen aus dem Outlook IMAP / POP3-Kontoprofil
- Ordnen Sie die Windows- den Standard-IANA / Olson-Zeitzonen zu
- Konfigurierbare Zuordnung von benutzerdefinierten Eigenschaften von Outlook
- Erstellen Sie DAV-Serverkalender / Adressbücher mit MKCOL
- Zuordnen von Outlook-formatierten RTF-Objekten zu HTML-Beschreibungen über das Attribut X-ALT-DESC
- Unterstützung für RFC7986-Farbverarbeitung für Ereignisse, Zuordnung der Farbe der Outlook-Kategorie zum Attribut COLOR

### Verwendete Bibliotheken ###

-  [DDay.iCal](http://www.ddaysoftware.com/Pages/Projects/DDay.iCal/)
-  [Apache log4net](https://logging.apache.org/log4net/)
-  [Thought.vCard](http://nugetmusthaves.com/Package/Thought.vCards)
-  [NodaTime](http://nodatime.org/)
-  [Unicolour](https://github.com/waacton/Unicolour)

### Installationsanweisungen ###

**WARNUNG**: Ab Release 4.0.0 ist .NET Framework 4.8 die Mindestanforderung.

Laden Sie die `OutlookCalDavSynchronizer-<Version>.zip`-Datei herunter, entpacken Sie sie in ein beliebiges Verzeichnis und starten Sie die Datei setup.exe. Sie können den Standardinstallationspfad ändern, aber Sie müssen ein Verzeichnis auf dem `C:\` -Laufwerk verwenden. Wenn sich das Installationsprogramm über die fehlenden Visual Studio 2010-Tools für Office Runtime beschwert, installieren Sie es manuell über [Microsoft Download-Link](https://www.microsoft.com/en-us/download/details.aspx?id=105671).
Sie sollten auch manuell auf die neuesten Visual Studio 2010 Tools für Office Runtime (Version 10.0.60912) aktualisieren, wenn Sie eine ältere Version installiert haben, da einige COMExceptions behoben wurden.

Ab Version 2.9.0 ist das Standardinstallationsverzeichnis `ProgramFilesDir\CalDavSynchronizer\` und das Installationsprogramm speichert das Verzeichnis für die nächsten Updates. Die Installationsoption für die Installation von Jeder anstelle des aktuellen Benutzers funktioniert jetzt für Outlook 2010 und höher, wenn Sie das Add-In für alle Benutzer auf dem aktuellen Computer installieren möchten. Für Outlook 2007 können Sie das Add-In nur für den aktuellen Benutzer installieren.

Es wird empfohlen, auf das neueste .NET-Framework zu aktualisieren. Die minimal erforderliche Version ist .NET 4.8, die unter Windows XP, Windows 8 und Windows Vista nicht unterstützt wird. Wenn Sie Outlook CalDav Synchronizer für Windows XP benötigen, können Sie von [hier](https://sourceforge.net/projects/outlookcaldavsynchronizerxp/) einen Backport auf .Net 4.0 herunterladen, danke, [Salvatore Isaja](https://sourceforge.net/u/salvois/profile/) für die großartige Arbeit!

### Änderungsprotokoll ###

#### 4.7.1 ####
- Erschienen am 17.08.2026
- Fehlerbehebungen
	- Leere Adressen bei der Teilnehmerzuordnung korrigiert, GitHub-Issues #478 und #479, SourceForge-Tickets #2181 und #2179.

#### 4.7.0 ####
- Erschienen am 10.08.2026
- Sicherheitskorrekturen
	- XML-Verarbeitung gehärtet, um XXE-Angriffe (XML External Entity Injection) zu verhindern.
- Neue Features
	- NuGet-Pakete aktualisiert.
	- Postassl-Profil hinzugefügt.
- Fehlerbehebungen
	- Anzeigenamen werden korrekt in Anführungszeichen gesetzt, wenn Teilnehmer oder Organisatoren in E-Mail-Adresssyntax an Outlook übergeben werden.

#### 4.6.0 ####
- Erschienen am 04.06.2025
- Neue Features
	- NuGet-Pakete aktualisiert.
	- Aruba-Profil hinzugefügt.

#### 4.5.0 ####
- Erschienen am 26.12.2024
- Neue Features
	- NuGet-Pakete aktualisiert.
	- Farbvergleich auf die Bibliothek Unicolour umgestellt und das Paket ColorMine entfernt.
	- Neue Versionen werden über eine JSON-Seite abgefragt.

#### 4.4.1 ####
- Erschienen am 06.04.2023
- Fehlerbehebungen
	- Regression bei wiederkehrenden Ereignissen und Aufgaben mit COUNT!=0 behoben, GitHub-Issue #388, SourceForge-Ticket #1770.

#### 4.4.0 ####
- Erschienen am 21.03.2023
- Neue Features
	- PKCE für OAuth2-Anfragen an Swisscom implementiert.
	- NuGet-Pakete aktualisiert.
	- Logo von mailbox.org aktualisiert.
	- vCardStandardReader/Writer optimiert und auf LINQ umgestellt.
	- Neuen RemoveInvalidXmlCharacterStreamReader für die Option "Akzeptiere ungültige Zeichen in Serverantwort" implementiert.
- Fehlerbehebungen
	- Tippfehler korrigiert und Übersetzung für den Dialog zum Schließen des Profilfensters hinzugefügt.
	- Leere Foto-URIs werden ignoriert, SourceForge-Ticket #1822.
	- Basic-Authentifizierung wird für neue Profile standardmäßig erzwungen, da es mit CredentialCache Probleme mit Akzentzeichen in Passwörtern gibt, Ticket #1774, GitHub-Issue #363.
	- Passwort und Salt werden bei Profilen mit aktiviertem UseAccountPassword nicht mehr serialisiert, GitHub-Issue #364.
	- ProxyPassword wird nicht mehr serialisiert, wenn DefaultProxy aktiviert ist.
	- Mögliche Ausnahmen beim Zugriff auf MAPI-Ordner während der Abfrage von ItemCount werden abgefangen. Profile sollten sich dadurch auch laden lassen, wenn auf Ordner nicht zugegriffen werden kann, GitHub-Issues #310 und #381.
	- NoEndDate wird für wiederkehrende Ereignisse und Aufgaben explizit auf true gesetzt, GitHub-Issue #334.
	- Ungültige XML-Zeichen werden aus kodierten Termin-, Aufgaben- und vCard-Zeichenketten entfernt.

#### 4.3.0 ####
- Erschienen am 05.07.2022
- Sicherheitskorrekturen
	- NuGet-Pakete aktualisiert (behebt eine Sicherheitslücke in Newtonsoft.Json).
- Neue Features
	- Übersetzung für vereinfachtes Chinesisch (中国) [zh-CN] hinzugefügt. Danke an Liu Yihua (yihuajack).
	- Profiltyp für untermStrich hinzugefügt.
- Fehlerbehebungen
	- PasswordBox wird ausgeblendet, wenn UseAccountPassword aktiviert ist, um das Anlegen von Profilen im Dialog ServerSettings zu verbessern.
	- Tippfehler in der französischen Übersetzung (fr-FR) korrigiert.
	- WebDavSync-Einstellung in der Profilauswahl nach einem Ordnerwechsel korrigiert.

#### 4.2.0 ####
- Erschienen am 02.03.2022
- Sicherheitskorrekturen
	- NuGet-Paket für log4net aktualisiert, CVE-2018-1285, GitHub-Issue #343.
- Fehlerbehebungen
	- Verhalten beim Schließen des Optionsfensters korrigiert.
	- Es werden alle Telefonnummern zurückgesetzt, nicht nur die Hauptnummern, GitHub-Issue #342.
	- Das Swisscom-Profil wird validiert und es wird geprüft, ob ein Kontaktordner ausgewählt ist.
	- Beim Anlegen mehrerer Google-Profile wird standardmäßig CardDAV verwendet, da sich die native API geändert hat und die Anbindung aktualisiert werden muss.
	- Automatische Erkennung korrigiert und Fehler 400 bei der Abfrage der Google-CardDAV-Adressbuchressource wird ignoriert.
- Bekannte Probleme
	- Die Google Contacts API hat sich geändert und wird daher nicht mehr unterstützt. Bitte verwenden Sie vorerst CardDAV anstelle der nativen Google-API.

#### 4.1.0 ####
- Erschienen am 12.05.2021
- Neue Features
	- Neue Behandlung von Adressbuchprofilen für den Profiltyp Swisscom.
	- Google-OAuth-Bibliothek wird für die Authentifizierung im Swisscom-Profil verwendet.
	- Google-NuGet-Bibliotheken aktualisiert.
- Fehlerbehebungen
	- CurrentUICulture wird beim Start des ComponentContainer gesetzt, um Probleme mit fehlender Lokalisierung in einigen Dialogen zu vermeiden, z. B. GitHub-Issue #241.
	- Naive Behandlung von Zeichenketten in der vCard-Parser-Bibliothek verbessert. Das behebt Leistungsprobleme beim Synchronisieren großer Bilder, GitHub-Issue #299.

#### 4.0.0 ####
- Erschienen am 30.11.2020
- **WARNUNG**: Diese Version ist ein größeres Upgrade und setzt mindestens .NET Framework 4.8 voraus. Das automatische Upgrade funktioniert nicht, wenn nur .NET Framework 4.6.1 installiert ist. Installieren und aktualisieren Sie in diesem Fall manuell!
- Neue Features
	- Unterstützung für .NET Framework 4.8.
	- Unterstützung für TLS 1.3.
	- Google Task API aktualisiert.
	- NuGet-Bibliotheken aktualisiert.
	- Fuago als Kontakt für Outlook Sync für OX hinzugefügt, Kontakt: [OSfO@fuago.io](mailto:OSfO@fuago.io).
- Fehlerbehebungen
	- Synchronisation leerer Aufgabenlisten korrigiert und Prüfung auf ausgeblendete Aufgaben ergänzt (für erledigte Aufgaben erforderlich), Ticket #1377 und GitHub-Issue #280.
	- PostBuildEvent korrigiert, sodass auch setup.exe signiert wird.
	- Referenz auf Microsoft.Bcl.Build entfernt.
	- Auf Paketreferenzen und VS 2019 umgestellt.

#### 3.8.2 ####
- Erschienen am 30.06.2020
- Fehlerbehebungen
	- Breite der Schaltfläche "Installiere neue Version" für nicht englische Sprachen korrigiert.
	- Assembly-Info-Version für das Projekt OAuth.Swisscom korrigiert und mit den CalDavSynchronizer-Dateien verknüpft.

#### 3.8.1 ####
- Erschienen am 24.06.2020
- Fehlerbehebungen
	- HOTFIX: JavaScript-Fehler während der OAuth-Anmeldung bei Swisscom werden unterdrückt.

#### 3.8.0 ####

- Erschienen am 09.04.2020
- Neue Features
	- Bei der Zuordnung von Verteilerlisten werden nun auch externe Mitglieder mit E-Mail und CN in iCloud-Gruppen unterstützt.
- Fehlerbehebungen
	- Google API und andere NuGet-Pakete aktualisiert.
	- Zeitstempel für aVersion LastModification werden im Cache in UTC gespeichert, um eine vollständige Neusynchronisation bei einer Änderung der Windows-Zeitzone zu vermeiden, Ticket #1266.
	- Zertifikat für die Codesignatur aktualisiert.

#### 3.7.0 ####

- Erschienen am 14.11.2019
- Neue Features
	- Unterstützung für Ressourcen mit urn:uuid-Werten und der Eigenschaft EMAIL bei Teilnehmern hinzugefügt.
	- principal-property-search-Report hinzugefügt, um die Ressourcen-ID anhand des Anzeigenamens zu ermitteln.
	- Unterstützung für X-KIND und X-MEMBER in vCards für Kontaktgruppen hinzugefügt, Ticket #1267.
- Fehlerbehebungen
	- Zuordnung erledigter Aufgaben korrigiert, wenn PercentComplete nicht gesetzt ist, Tickets #1211 und #1273.
	- Titel des Fensters für den Profilimport korrigiert, Ticket #1235.

#### 3.6.2 ####

- Erschienen am 26.06.2019
- Fehlerbehebungen
	- Der Authorization-Header wird manuell gesetzt, wenn forceBasicAuthentication aktiviert ist. Das behebt Probleme mit Serverkonfigurationen, die sonst mit 401 fehlschlagen.
	- WebResourcUrls auf https aktualisiert.
	- Layout des Über-Dialogs und Lizenztext aktualisiert.
	- Globale Optionen für den Integrationstest korrigiert.

#### 3.6.1 ####
- Erschienen am 23.04.2019
- Fehlerbehebungen
	- Synchronisation der Google-Kontakte nach Änderung der nativen API korrigiert.
	- NuGet-Pakete der Google-API aktualisiert.
	- Google-Integrationstests angepasst.

#### 3.6.0 ####
- Erschienen am 10.04.2019
- Neue Features
	- Zuordnung der Outlook-Kontaktfelder AssistantName, Spouse und ManagerName zu X-ASSISTANT, X-SPOUSE und X-MANAGER in vCards hinzugefügt.
	- Profillogo von mailbox.org aktualisiert.
	- NuGet-Pakete aktualisiert.
- Fehlerbehebungen
	- Die Farbe wird aus der bestehenden Kategorie statt aus dem Dictionary übernommen, um eine KeyNotFoundException zu verhindern, GitHub-Issue #251.
	- Höhe des Optionsfensters reduziert, um die Darstellung auf kleineren Bildschirmen zu verbessern.

#### 3.5.0 ####
- Erschienen am 26.02.2019
- Neue Features
	- Profiltyp für EGroupware hinzugefügt.
	- Profiltyp für FastMail hinzugefügt.
	- Formatierte Beschreibungen aus dem Google Kalender werden zugeordnet.
	- Serverzugriffe für die Kontaktsynchronisation werden im Hintergrund ausgeführt.
	- Allgemeine Option "Ungültige Einstellungen korrigieren" entfernt.
- Fehlerbehebungen
	- GetOwner verbessert. Wird keine Eigentümer-Eigenschaft gefunden, wird auch die Organisator-Eigenschaft geprüft (Workaround für Open-Xchange).
	- SOGo-Profil verbessert und Zuordnung von VLIST-Verteilerlisten zu den Standardeinstellungen des Profils hinzugefügt.
	- Anlegen mehrerer Profile verbessert: Der richtige Synchronisationsmodus wird gesetzt und E-Mail-Adresse und Meeting-Einstellungen des Servers werden aktualisiert.
	- Für RECURRENCE-ID werden derselbe Werttyp und dieselbe TZID wie für DTSTART verwendet, um RFC 5545 zu entsprechen.
	- Erzeugung von originalOutlookDatesWithExceptions korrigiert. Es wird immer die Zielzeitzone verwendet.

#### 3.4.0 ####
- Erschienen am 13.01.2019
- Neue Features
	- Calendar-Proxy-Unterstützung für die automatische Erkennung hinzugefügt (calendar-proxy-read-for, calendar-proxy-write-for), Feature-Request 103.
	- Zugriffsrechte werden bei der Ressourcenauswahl der automatischen Erkennung angezeigt.
	- Option hinzugefügt, um den Organisator im Namen der Serveridentität zu setzen.
	- Erkennung der Server-E-Mail-Adresse hinzugefügt. "Handle im Namen der Serveridentität" ist nun Standard für freigegebene Kalender mit Schreibzugriff.
	- Tooltips in SelectResourceForm verbessert. Ressourcen-URI und Farbwerte werden nun als Tooltip angezeigt.
	- Einrichtung des Swisscom-Profils aktualisiert.
	- Option zur Kontaktzuordnung hinzugefügt, um Jahrestage zu synchronisieren. Gelesen werden die Eigenschaften ANNIVERSARY, X-ANNIVERSARY und X-MS-ANNIVERSARY, geschrieben wird ANNIVERSARY.
	- Option hinzugefügt, um Aufgabenerinnerungen als absoluten DATE-TIME-Wert zuzuordnen (für iOS erforderlich), Feature-Request 105.
	- Übersetzung für brasilianisches Portugiesisch hinzugefügt. Danke an Flávio Zarur Lucarelli!
- Fehlerbehebungen
	- Leere PHOTO-Eigenschaften in vCards werden ignoriert.
	- Ist in QueryOutlookFolderByGetTableStrategy keine Langzeit-ENTRYID verfügbar, wird die Kurzzeit-ENTRYID verwendet, um eine ArgumentException in row.BinaryToString() zu vermeiden.
	- Fehler beim Löschen von Entitäten werden protokolliert.
	- GetCurrentUserPrincipalUrl korrigiert. Es wird nur der href-Knoten ausgewählt.
	- Aufgabenerinnerungen relativ zum DUE-Datum korrigiert.
	- Tippfehler in der Benutzeroberfläche und Übersetzungen korrigiert.

#### 3.3.0 ####
- Erschienen am 09.12.2018
- Neue Features
	- Profiltyp für Open-Xchange hinzugefügt.
	- Profiltyp für iCloud Kalender hinzugefügt.
- Fehlerbehebungen
	- Alarme, deren ACTION nicht DISPLAY ist, werden ignoriert, damit E-Mail-Alarme nicht als Outlook-Erinnerungen synchronisiert werden, Ticket #978.
	- Der Organisator einer Ausnahme muss nun mit dem Organisator des Ereignisses übereinstimmen, um eine SameOrganizerForAllComponentsException zu vermeiden, GitHub-Issues #240 und #244.
	- using-Block in Create in den try/catch-Block verschoben, um Probleme mit SaveAndReload bei neuen leeren AppointmentItems zu vermeiden.
	- Deserialisierung von SOGo-VLISTs verbessert.
	- Namen von CalDAV-Ressourcen auf 255 Zeichen begrenzt.

#### 3.2.1 ####
- Erschienen am 11.09.2018
- Fehlerbehebungen
	- BusyStatus wird für ganztägige Ereignisse ohne TRANSP standardmäßig auf "Frei" gesetzt, Ticket #951.
	- WebResourceName wird unter Beachtung der Groß-/Kleinschreibung verglichen, um Probleme mit DavMail-URIs zu vermeiden.
	- Unit-Tests korrigiert.
	- Integrationstests verbessert.
	- Die Internetverbindung wird asynchron geprüft, um Blockaden bei DNS-Problemen zu vermeiden, Ticket #968.

#### 3.2.0 ####
- Erschienen am 17.05.2018
- Neue Features
	- Französische und italienische Übersetzungen hinzugefügt.
	- NuGet-Pakete aktualisiert.
- Fehlerbehebungen
	- Doppelte Kategorien werden entfernt (Ticket #881).
	- In OutlookUtility-Funktionen werden nicht nur COMExceptions abgefangen, GitHub-Issue #229.
	- Tippfehler in der deutschen Übersetzung korrigiert.

#### 3.1.1 ####
- Erschienen am 02.05.2018
- Fehlerbehebungen
	- E-Mail-Adresse aus dem CN des Empfängers entfernt. Das sollte Teilnehmer der Form Name (E-Mail) <E-Mail> vermeiden.
	- Backslashes werden maskiert (Workaround für DDay.iCal), Ticket #810, GitHub-Issue #226.

#### 3.1.0 ####
- Erschienen am 25.03.2018
- Neue Features
	- Der Status "Mit Vorbehalt" wird TRANSP:OPAQUE statt TRANSPARENT zugeordnet, Feature-Request 94.
	- Option zur Terminzuordnung hinzugefügt, um öffentliche Outlook-Termine der Standardsichtbarkeit statt PUBLIC zuzuordnen, Feature-Request 98. Für Google-Profile ist diese Option standardmäßig aktiviert.
- Fehlerbehebungen
	- Übersetzung der Symbolleiste für Outlook 2007 korrigiert, Ticket #821.
	- Einige russische und deutsche Übersetzungen aktualisiert.
	- Integrationstests korrigiert.
	- Auswahl von Reports in der Listenansicht korrigiert.
	- Parsen von Reportnamen bei großen Sequenznummern korrigiert.
	- Ticket #842: Es werden alle Seiten des Google Task Service gelesen.
	- Ist das Sync-Token ungültig, wird die Abfrage ohne Sync-Token wiederholt.
	- Zuordnung der Wiederholungsregel für Wochentage mit FREQ=DAILY;BYDAY=MO,TU,WE,TH,FR korrigiert, Ticket #847.

#### 3.0.0 ####
- Erschienen am 10.02.2018
- **WARNUNG**: Diese Version ist ein größeres Upgrade und setzt mindestens .NET Framework 4.6.1 voraus. Das automatische Upgrade funktioniert nicht, wenn nur .NET Framework 4.5 installiert ist. Installieren und aktualisieren Sie in diesem Fall manuell!

- Neue Features
	- Umstellung auf .NET Framework 4.6.1.
	- Unterstützung für Lokalisierung hinzugefügt.
	- Deutsche und russische Übersetzungen hinzugefügt (weitere folgen, Hilfe ist willkommen, kontaktieren Sie uns!).
	- Allgemeine Option zum Wechseln der Sprache der Benutzeroberfläche hinzugefügt (wird erst nach einem Neustart von Outlook wirksam).
	- Allgemeine Optionen mit einem WPF TabControl neu gestaltet.
	- Barrierefreiheit durch Tastaturkürzel (Keytips) im Menüband verbessert.
	- Profiltyp für Swisscom hinzugefügt.
	- Google-API und andere NuGet-Pakete aktualisiert.
	- Synchronisationsreports werden sortiert.
- Fehlerbehebungen
	- Viele Tippfehler behoben.
	- Einige Inkonsistenzen der Benutzeroberfläche und Probleme mit der Anpassung an die Bildschirmgröße behoben.
	- Protokollierung verbessert.
	- Profilstatus verbessert.
	- Integrationstests verbessert.

#### 2.27.0 ####
- Erschienen am 23.12.2017
- Neue Features
	- Kolab-Profil hinzugefügt. Danke an Achim Leitner.
	- Standardverhalten von Schaltflächen verbessert.
	- Zuordnung von Outlook OfficeLocation zum Attribut ExtendedAddress der Arbeitsadresse hinzugefügt.
	- Profiltypen überarbeitet und neu strukturiert.
- Fehlerbehebungen
	- Im vCardStandardReader wird nun auch die Maskierung von Doppelpunkten aufgelöst, um Probleme mit Servern zu vermeiden, die vCard NOTES falsch kodieren, Ticket #741.
	- "Synchronisiere Organisator und Teilnehmer" ist für Google nun standardmäßig deaktiviert.
	- Ergebnisse der Synchronisationsläufe werden zwischengespeichert, damit TransientProfileStatusesViewModel beim Öffnen nicht leer ist, GitHub-Issue #217.
	- Behandlung der vCard-Eigenschaft ORG bei der Zuordnung von Organisation und Abteilung zu den Outlook-Eigenschaften CompanyName und Department korrigiert.
	- Ausnahme beim Rekonstruieren des Hauptereignisses behoben, Ticket #777.
	- Protokollierung verbessert.
	- Integrationstests korrigiert.

#### 2.26.0 ####
- Erschienen am 15.11.2017
- Neue Features
	- Neues Logo und Anwendungssymbol. Danke an Michael C. Krieter!
	- Unterstützung für absolute Alarme und Alarme relativ zum Terminende hinzugefügt. Sie werden Outlook-Erinnerungen zugeordnet, sofern der Alarm vor dem Terminbeginn liegt (alles andere unterstützt Outlook nicht), Feature-Request 82.
- Fehlerbehebungen
	- Zuordnung von Farben und Tastenkürzeln verbessert.
	- IsCategoryFilterSticky ist nun auch für Termine standardmäßig deaktiviert.
	- Trennung der Profile verbessert.
	- Outlook-Elemente werden mit dem Standard-ItemType des Ordners erstellt, wenn includeCustomMessageClasses aktiviert ist, Feature-Request 80.
	- Integrationstests verbessert.
	- PercentCompleted wird im TaskMapper erst nach dem Aufgabenstatus gesetzt, damit der Wert nicht verloren geht, wenn der Status nicht "In Bearbeitung" ist.

#### 2.25.0 ####
- Erschienen am 07.10.2017
- Neue Features
	- Optionalen WebDAV Collection Sync (RFC 6578) für Kalender und Adressbücher hinzugefügt. Er beschleunigt die Erkennung von Änderungen auf dem Server erheblich, lässt sich aber nicht mit dem Zeitfilter kombinieren.
	- Zuordnung von Terminfarben zu Kategorien verbessert. Bestehende Kategorien werden verwendet, wenn die Farbe übereinstimmt.
- Fehlerbehebungen
	- Für die ClickOnce-Codesignatur wird ein offizielles Zertifikat verwendet.
	- InvalidCastExceptions in QueryOutlookFolderByGetTableStrategy werden verhindert.
	- Das Statusfenster wird nicht mehr im Speicher gehalten, wenn es nicht sichtbar ist.
	- IsCategoryFilterSticky standardmäßig deaktiviert und Warnungen bei falscher Verwendung des Kategoriefilters hinzugefügt.
	- Beim Ändern des Kategoriefilters werden Kategorien nicht mehr automatisch umgestellt.
	- Beim Beantworten von Besprechungseinladungen werden nicht nur COMExceptions abgefangen, Ticket #721.

#### 2.24.0 ####
- Erschienen am 12.09.2017
- Neue Features
	- Unterstützung für Farben pro Ereignis nach RFC 7986 hinzugefügt. Die Farbe der Outlook-Kategorie wird dem Attribut COLOR zugeordnet, Feature-Request 76.
	- Profiltyp für mail.de hinzugefügt.
	- Profiltyp für iCloud-Kontakte hinzugefügt.
	- Unterstützung für die Zuordnung von Verteilerlisten zu iCloud-Kontaktgruppen hinzugefügt.
	- Beim Herunterladen von Fotos per URL werden Zugangsdaten und Proxy des Profils verwendet. Das korrigiert die Synchronisation von Kontaktfotos für iCloud und andere, Feature-Request 71.
	- Allgemeine Optionen hinzugefügt, um a) die Reports aller Entitäten zu protokollieren und b) die Namen der Entitäten in die Reports aufzunehmen.
- Fehlerbehebungen
	- ArgumentNullException bei Zeitzonenumrechnungen mit NodaTime vermieden, Tickets #674 und #677.
	- Redundante Entitäten in GetTransformedEntities werden ignoriert.
	- Ungültiges DTSTART in VTIMEZONE korrigiert, GitHub-Issue #210.
	- Code teilweise aufgeräumt und überarbeitet.

#### 2.23.0 ####
- Erschienen am 13.08.2017
- Neue Features
	- Profiltyp für SmarterMail hinzugefügt.
	- Die Eigenschaft REV wird in vCards aktualisiert, GitHub-Issue #204.
	- NuGet-Pakete für die Google-API auf 1.28.0 und NodaTime auf 2.2.0 aktualisiert.
- Fehlerbehebungen
	- IndexOutOfRangeException beim Parsen von IMAddress vermieden, Ticket #652.

#### 2.22.2 ####
- Erschienen am 12.07.2017
- Fehlerbehebungen
	- Bei Outlook-Zeitzonen-IDs wird die Groß-/Kleinschreibung nicht mehr beachtet und eine ArgumentException verhindert, Tickets #640 und #649.
	- Übrig gebliebene Entitäten werden gelöscht, wenn das Erstellen in Outlook fehlschlägt.
	- InvalidOperationException im vCardStandardReader bei unbekannten IM-ServiceTypes vermieden, Ticket #645.
	- Die Synchronisation in Blöcken ist nun standardmäßig aktiviert.

#### 2.22.1 ####
- Erschienen am 22.06.2017
- Fehlerbehebungen
	- InitialMatching für GoogleContacts und GoogleTasks korrigiert, wenn es mehr neue OutlookItems als ChunkSize gibt, und InvalidOperationException vermieden (Cannot access a disposed object!), Ticket #632.
	- Tickets #611 (CalDAV hängt Outlook auf) und #613 (CalDav blockiert Outlook) behoben. Dazu wurde der DoEvents-Aufruf im Fortschrittsbalken entfernt.

#### 2.22.0 ####
- Erschienen am 21.06.2017
- Neue Features
	- Option zur Kontaktzuordnung hinzugefügt, um das Standardprotokoll beim Schreiben von IM-Adressen auszuwählen, Ticket #543.
	- Option zur Kontaktzuordnung hinzugefügt, um IM-Adressen als IMPP-Attribut statt als X-PROTOCOL (z. B. X-AIM) zu schreiben, Ticket #543.
	- SIP als IMServiceType hinzugefügt und Unterstützung für X-SIP im vCardStandardReader ergänzt.
	- Synchronisationsprofil für web.de hinzugefügt.
	- EntityMatching für sehr große Kalender (mehr als 5000 Einträge) verbessert. Für den Abgleich wird EventServerEntityMatchData statt iCalendar verwendet.
- Fehlerbehebungen
	- Fehler "Access denied" bei der Google-OAuth2-Authentifizierung unter Windows 7/8.1 ohne Administratorrechte behoben.
	- Protokollierung verbessert.

#### 2.21.0 ####
- Erschienen am 30.05.2017
- Neue Features
	- NodaTime auf Version 2 aktualisiert, um Zeitzonenberechnungen zu verbessern.
	- NuGet-Pakete der Google-APIs aktualisiert.
- Fehlerbehebungen
	- Die Synchronisation in Blöcken ist nicht mehr standardmäßig aktiviert.

#### 2.20.0 ####
- Erschienen am 29.05.2017
- Neue Features
	- Vollständige Unterstützung für die Synchronisation in Blöcken.
- Fehlerbehebungen
	- NullReferenceException im vCardStandardReader vermieden, wenn TYPE in der Eigenschaft X-SOCIALPROFILE leer ist, Ticket #599.
	- Zuordnung von Outlook EmailAddress1 konfigurierbar gemacht (HOME oder WORK), GitHub-Issue #193.
	- Lesen des vCard-Attributs KEY korrigiert, wenn die Kodierung nicht explizit auf base64 gesetzt ist, GitHub-Issue #195.

#### 2.19.2 ####
- Erschienen am 13.05.2017
- Fehlerbehebungen
	- Die Blockgröße wird auch bei Lesezugriffen auf die Google Contacts API berücksichtigt, Ticket #586.
	- Zuordnung der E-Mail-Adressen getauscht: HOME wird zu email1 und WORK zu email2. Das ist konsistenter, GitHub-Issue #193.
	- Login-Hinweis (Login-Hint) für die Google-Autorisierung hinzugefügt.
	- Größere Synchronisationsintervalle hinzugefügt, Feature-Request 70.
	- Layout der Schaltflächen OK und Abbrechen in GeneralOptionsForm korrigiert.
	- Integrationstests verbessert.

#### 2.19.1 ####
- Erschienen am 18.04.2017
- Fehlerbehebungen
	- Fehlenden Zugriff auf die Symbolleiste in Outlook 2007 behoben, Ticket #570.
	- Integrationstests verbessert.

#### 2.19.0 ####
- Erschienen am 16.04.2017
- Neue Features
	- Die Synchronisation wird abgebrochen und verschoben, wenn der Server HTTP 429 meldet.
	- Die Synchronisation wird bei netzwerkbedingten Ausnahmen abgebrochen. Die ersten beiden Male gelten diese nur als Warnung. Das sollte Fehler vermeiden, wenn ein Laptop aus dem Ruhezustand startet oder das VPN noch nicht bereit ist, GitHub-Issues #104 und #181.
	- Die Initialisierung der Komponenten blockiert den Start von Outlook nicht mehr. Das sollte verhindern, dass Outlook das Add-in nach einem langsamen Start deaktiviert.
	- Integrationstests überarbeitet.
- Fehlerbehebungen
	- MapDistListMembers2To1 für Mitglieder korrigiert, die nicht über das Adressbuch aufgelöst werden.
	- Zuordnung zu Outlook Email1Address korrigiert, wenn ein Google-Kontakt nur eine private E-Mail-Adresse hat, Ticket #561.

#### 2.18.0 ####
- Erschienen am 26.03.2017
- Neue Features
	- Zuordnung von Verteilerlisten zu Kontaktgruppen mit KIND:group hinzugefügt.
	- Profiltyp für Easy Project / Easy Redmine mit speziellem Einrichtungsassistenten hinzugefügt.
	- Profiltyp für mailbox.org hinzugefügt.
	- Profilauswahl auf WPF umgestellt.
- Fehlerbehebungen
	- Vor dem Anzeigen der Protokolldatei erscheint nun ein Hinweis, dass sie vertrauliche Daten enthalten kann.
	- Option zur Aufgabenzuordnung hinzugefügt, um Beginn und Fälligkeit von Outlook-Aufgaben ohne Zeitzoneninformation zuzuordnen. Das vermeidet Probleme mit Aufgaben über Zeitzonen hinweg, Ticket #530.
	- NuGet-Pakete aktualisiert.

#### 2.17.0 ####
- Erschienen am 26.02.2017
- Neue Features
	- Allgemeine Option hinzugefügt, um den Fortschrittsbalken der Synchronisation ein- oder auszublenden und den Schwellwert für die Anzeige festzulegen.
	- Einstellung für reines Software-Rendering in WPF (SoftwareOnly) in der App.config hinzugefügt, um Probleme mit Grafikkartentreibern und Hardwarebeschleunigung zu vermeiden, Ticket #480.
- Fehlerbehebungen
	- System.Collections.Generic.KeyNotFoundException bei der Google Contacts API vermieden und Paging beim Abrufen von Google-Gruppen berücksichtigt, Ticket #511.
	- WebDavClient folgt nun auch Weiterleitungen mit Statuscode 303, Ticket #516.

#### 2.16.0 ####
- Erschienen am 14.02.2017
- Neue Features
	- Warnung hinzugefügt, wenn der Einweg-Synchronisationsmodus dazu führen würde, dass ein nicht leerer Outlook-Ordner gelöscht oder ein leerer Ordner auf den Server repliziert wird.
	- Die Ausführung in Blöcken ist nun auch für Google-Kontakte möglich.
	- Option hinzugefügt, um das Beibehalten von Elementen zu deaktivieren, die nicht mehr zum Kategoriefilter passen (Sticky-Filter).
	- Zuordnung von ROLE zum Outlook-Kontaktfeld Profession hinzugefügt, Ticket #505.
- Fehlerbehebungen
	- SOGo-VLIST-Mitglieder werden als Empfänger besser behandelt, sodass der zugrunde liegende Kontakt verwendet wird.
	- HTTP 404 wird nur dann als leeres Adressbuch gewertet, wenn die Adressbuchressource existiert.

#### 2.15.1 ####
- Erschienen am 31.01.2017
- Fehlerbehebungen
	- Ausnahme in QueryAppointmentFolder vermieden, wenn auf GlobalAppointmentID nicht zugegriffen werden kann oder der Wert null ist, Ticket #491.
	- Das Fenster der allgemeinen Optionen lässt sich nun in der Größe ändern und hat eine Bildlaufleiste. Das vermeidet Probleme auf Geräten mit niedriger Auflösung.

#### 2.15.0 ####
- Erschienen am 29.01.2017
- Neue Features
	- Zugriff auf Outlook-Ordnerdaten stark beschleunigt, wenn sich nichts geändert hat, da nicht mehr alle Elemente abgerufen werden. Die Art der Ordnerabfrage lässt sich über eine allgemeine Option einstellen.
	- Viele Verbesserungen der Benutzeroberfläche, darunter ein Link zum Ein- und Ausblenden erweiterter Einstellungen und eine allgemeine Option für den Standardwert.
	- Allgemeine Optionen neu sortiert und gruppiert.
	- Viele Verbesserungen des vCard-Readers, Unterstützung für verschiedene X-Eigenschaften für IM-Adressen hinzugefügt, Ticket #463.
	- Nicht erkannte Eigenschaften werden in vCard OtherProperties gespeichert.
- Fehlerbehebungen
	- DateTimeZoneNotFoundException wird abgefangen, Ticket #484.
	- E-Mail-Adressen werden nicht mehr doppelt hinzugefügt.
	- FormatException im vCardStandardReader wird abgefangen und Warnungen der vCard-Deserialisierung werden protokolliert.
	- Bei RRULE COUNT=0 wird gewarnt. COM-Ausnahmen durch ungültige Werte für Occurrences oder PatternEndDate im RecurrencePattern werden vermieden.
	- RRULE COUNT wird nicht gesetzt, wenn Occurrences eine ungültige Zahl ist.
	- NullReferenceException vermieden, wenn eine SOGo-VLIST eine Mitgliedskarte ohne FN enthält. Leere Mitglieder werden ebenfalls vermieden.
	- Mögliche COMException beim Beantworten einer Besprechungseinladung wird abgefangen.
	- Workaround für falsch kodierte PHOTO-Attribute in vCards aus globalen SOGo-Adressbüchern, die aus LDAP-/AD-Avatarbildern stammen.

#### 2.14.1 ####
- Erschienen am 17.01.2017
- Fehlerbehebungen
	- Installationsprogramm aktualisiert, um die Abhängigkeit von Thought.vCards zu korrigieren.

#### 2.14.0 ####
- Erschienen am 16.01.2017
- Neue Features
	- Erste Unterstützung für das Synchronisieren von Kontaktgruppen/Verteilerlisten (derzeit nur das SOGo-eigene VLIST-Format).
	- Eigene Version von Thought.vCards von [https://github.com/aluxnimm/Thought.vCards](https://github.com/aluxnimm/Thought.vCards) anstelle des NuGet-Pakets eingebunden und vCardImprovedWriter entfernt.
	- vCardWriter verbessert und Unterstützung für verschiedene IM-Diensttypen hinzugefügt, Ticket #463.
	- Unterstützung für Postfach und erweiterte Adresse in ADR hinzugefügt, Feature-Request 17.
- Fehlerbehebungen
	- Umbrochene Zeilen werden im vCardStandardReader vor der Weiterverarbeitung zusammengeführt. Das behebt Probleme mit langen Untereigenschaften wie X-ABCROP-RECTANGLE.
	- DTSTART wiederkehrender Aufgaben wird auf PatternStartDate gesetzt, damit es nicht fehlt, Ticket #465.
	- ProgressWindow auf WPF umgestellt, um DPI-Probleme zu vermeiden.
	- Projekt-URLs im Über-Dialog aktualisiert.

#### 2.13.0 ####
- Erschienen am 03.01.2017
- Upgrade-Anweisungen
	- Outlook, Google und einige andere CalDAV-Server berechnen bei wiederkehrenden Ereignissen unterschiedlich, welche in den Zeitraum fallen. Das kann zu doppelten oder gelöschten Ereignissen führen. Wählen Sie daher einen Zeitraum, der größer ist als das größte Intervall Ihrer wiederkehrenden Ereignisse (z. B. 1 Jahr für Geburtstage). Der Standardzeitraum für neue Profile wurde von 180 auf 365 Tage in die Zukunft geändert. Bei bestehenden Profilen müssen Sie ihn bei Bedarf manuell anpassen!
- Neue Features
	- Option zur Zuordnung hinzugefügt, um auch Termine/Aufgaben ohne Kategorie in den Kategoriefilter einzubeziehen.
- Fehlerbehebungen
	- Standardzeitraum des Zeitfilters auf 365 Tage in die Zukunft gesetzt sowie Tooltip und Warnung für den Zeitfilter hinzugefügt, Ticket #450.
	- Zeitzonenprobleme bei Google-Aufgaben behoben, Ticket #452.
	- X-ALT-DESC wird nicht hinzugefügt, wenn der Beschreibungstext leer ist.

#### 2.12.1 ####
- Neue Features
	- NuGet-Pakete der Google-API auf Version 1.20.0 aktualisiert.
- Fehlerbehebungen
	- NullReferenceExceptions verhindert, die nach Ladefehlern durch einen nicht initialisierten ComponentContainer entstehen.
	- Umwandlung zwischen HTML und RTF für Terminbeschreibungen verbessert.
	- Werden Beginn und Fälligkeit einer Aufgabe auf dem Server entfernt, wird das nun nach Outlook synchronisiert, Ticket #446.
	- Absoluter Aufgabenalarm hinzugefügt, wenn Beginn und Fälligkeit nicht gesetzt sind, Ticket #445.

#### 2.12.0 ####
- Neue Features
	- Allgemeine Option hinzugefügt, um die TLS-Authentifizierung mit Clientzertifikaten zu aktivieren, Feature-Request 55.
	- Der formatierte RTFBody aus Outlook wird über das Attribut X-ALT-DESC der HTML-Beschreibung zugeordnet.
- Fehlerbehebungen
	- mailto wird in den URIs von Organisator und Teilnehmern kleingeschrieben, um Probleme mit einigen Clients zu vermeiden, Ticket #426.

#### 2.11.0 ####
- Neue Features
	- Kalender und Adressbücher können nun auf dem DAV-Server angelegt werden.
	- Berechtigungsprüfung beim Verbindungstest verbessert.
	- SCHEDULE-STATUS wird dem Outlook-Flag FINVITED zugeordnet, das anzeigt, ob die Einladung per E-Mail verschickt wurde, GitHub-Issue #162.
	- PostBuildEvent zum Signieren der Installationsdateien hinzugefügt, um bei der Installation die Warnung vor einem nicht vertrauenswürdigen Herausgeber zu vermeiden.
	- NuGet-Pakete der Google-API auf Version 1.19.0 aktualisiert.
- Fehlerbehebungen
	- UseGlobalAppointmentID ist nun Standard für SOGo-Profile, um doppelte Termine zu vermeiden, wenn Outlook Einladungen verschickt.
	- Zuordnung des VTODO-Status NEEDS-ACTION zu Outlook olTaskNotStarted korrigiert, Ticket #418.
	- Löst FindSystemTimeZoneById eine Ausnahme aus, wird die lokale Zeitzone verwendet, Ticket #421.
	- Protokollierung für Alarme korrigiert und Warnung bei mehreren Alarmen aus dem Synchronisationsreport entfernt.
	- Einladungen der Serveridentität werden nicht gelöscht.

#### 2.10.0 ####
- Neue Features
	- Profiltyp für Nextcloud hinzugefügt.
	- Allgemeine Option zum Aktivieren von useUnsafeHeaderParsing hinzugefügt (für Yahoo und cPanel Horde erforderlich).
	- Automatische Erkennung verbessert.
- Fehlerbehebungen
	- Installationsprogramm für 64-Bit-Versionen von Office bei der Bereitstellung für alle Benutzer korrigiert. Die Registrierungsschlüssel werden nun an die richtige Stelle in HKLM kopiert, Ticket #410.
	- Bildlaufleiste zum Inhaltsbereich der Synchronisationsprofile hinzugefügt, GitHub-Issue #176.
	- Automatische Erkennung für iCloud CardDAV korrigiert, Ticket #414.
	- Die Synchronisation wird auch beim Start von Outlook ausgelöst, wenn TriggerSyncAfterSendReceive in den allgemeinen Optionen aktiviert ist, Ticket #415.
	- COMException wird abgefangen, wenn ein Outlook-Element aus einem Synchronisationsreport nicht gefunden wird.

#### 2.9.1 ####
- Hotfix
	- Zuordnung von Erinnerungen bei der Einstellung "Nur zukünftige Erinnerungen" korrigiert (Regression aus 2.9.0), Ticket #406.
- Neue Features
	- CheckForNewVersions, StoreAppDatainRoamingFolder und IncludeCustomMessageClasses stehen nun auch als Schlüssel in der app.config zur Verfügung. So lassen sich bei einer Bereitstellung für alle Benutzer die Standardwerte ändern.
- Fehlerbehebungen
	- Validierung von CustomPropertyMapping verbessert. Leere Eigenschaften werden erkannt, um NullReferenceExceptions zu vermeiden.
	- NuGet-Pakete der Google-API aktualisiert.

#### 2.9.0 ####
- Neue Features
	- Import und Export von Profilen hinzugefügt.
	- Installationsprogramm verbessert: Hersteller aus DefaultLocation entfernt und InstallDir wird für Updates in der Registry gespeichert.
	- Updates werden passiv installiert.
	- Schaltflächen zum Auf- und Einklappen aller Knoten in den Synchronisationsprofilen hinzugefügt.
	- Allgemeine Option hinzugefügt, um alle Knoten in den Synchronisationsprofilen standardmäßig aufzuklappen.
- Fehlerbehebungen
	- COMException wird abgefangen, wenn auf SyncObjects nicht zugegriffen werden kann, GitHub-Issue #175.
	- Installationsprogramm für die Bereitstellung für alle Benutzer korrigiert.
	- Einstellung "Nur zukünftige Erinnerungen" für wiederkehrende Termine korrigiert, Ticket #398.

#### 2.8.2 ####
- Fehlerbehebungen
	- Anlegen neuer Kalender- und Aufgabenprofile korrigiert. Die Konfiguration customPropertyMapping wird nun richtig initialisiert.
	- Initialisierung von UserDefinedCustomPropertyMappings korrigiert, um NullReferenceExceptions zu vermeiden.
	- Formatierung von errorMessage bei der Profilvalidierung korrigiert.

#### 2.8.1 ####
- Fehlerbehebungen
	- NullReferenceExceptions vermieden, wenn die Optionen nach dem Upgrade auf 2.8.0 nicht gespeichert wurden, GitHub-Issue #174.

#### 2.8.0 ####
- Neue Features
	- Benutzerdefinierte Eigenschaften für Termine und Aufgaben können konfigurierbar zugeordnet werden.
	- NuGet-Pakete für die Google-API und NUnit aktualisiert.

#### 2.7.0 ####
- Neue Features
	- Bei neuen Besprechungen wird die UID der GlobalAppointmentID zugeordnet, um doppelte Ereignisse durch E-Mail-Einladungen zu vermeiden (nur ab Outlook 2013 möglich).
	- Option hinzugefügt, um die CalDAV-/CardDAV-Synchronisation in Blöcken mit einstellbarer Größe auszuführen und so OutOfMemoryExceptions zu vermeiden, Ticket #390.
	- Schaltfläche hinzugefügt, die das Datenverzeichnis des Profils zur Fehlersuche öffnet.
- Fehlerbehebungen
	- ArgumentNullException vermieden, wenn Termine keine GlobalAppointmentID haben. Stattdessen wird eine Warnung protokolliert, Ticket #389.
	- Das Profilsymbol in den Optionen wird aktualisiert, wenn sich der OutlookFolderType des Profils ändert.
	- ToolBarButtons in den Optionen korrigiert.

#### 2.6.1 ####
- **WARNUNG**: Diese Version ändert die interne Cache-Struktur. Bei einem Downgrade auf eine ältere Version wird der Cache gelöscht und eine neue Erstsynchronisation durchgeführt!
- Fehlerbehebungen
	- Cache-Konvertierung für Aufgaben korrigiert.
	- Der Synchronisationskontext wird bei jedem Klick auf eine Schaltfläche sichergestellt.

#### 2.6.0 ####
- **WARNUNG**: Diese Version ändert die interne Cache-Struktur. Bei einem Downgrade auf eine ältere Version wird der Cache gelöscht und eine neue Erstsynchronisation durchgeführt!
- Neue Features
	- Bessere Unterstützung für Besprechungseinladungen.
	- Bereinigung doppelter Ereignisse verbessert.
	- NuGet-Pakete der Google-APIs auf 1.16.0 aktualisiert.
	- GlobalAppointmentId in den RelationCache aufgenommen.
- Fehlerbehebungen
	- Angenommene Besprechungseinladungen werden aktualisiert, statt sie zu löschen und neu zu erstellen. Das vermeidet falsche Absage-E-Mails vom CalDAV-Server.
	- OverflowException bei ungültigen Geburtstagen in Kontakten wird abgefangen, Ticket #386.
	- DuplicateEventCleaner: Ausnahme wird abgefangen, wenn ein Termin nicht mehr existiert.
	- NullReferenceException vermieden. Serverressourcen ohne gültiges VEVENT oder VTODO werden nicht hinzugefügt, GitHub-Issue #167.
	- Es wird geprüft, ob die CalDAV-Ressource nicht leer ist, um eine ArgumentOutOfRangeException zu vermeiden.

#### 2.5.1 ####
- Neue Features
	- Kontotyp für Cozy Cloud hinzugefügt und UseIanaTz dafür als Standard gesetzt.
- Fehlerbehebungen
	- BusyStatus wird für unbeantwortete Besprechungseinladungen auf "Mit Vorbehalt" gesetzt.
	- WebDavRequests folgen nun auch Weiterleitungen mit Statuscode 307. Das korrigiert die automatische Erkennung für Telstra BigPond.
	- Es wird sichergestellt, dass die URIs erkannter Ressourcen mit einem Schrägstrich enden.
	- Probleme mit Zeilenumbrüchen in vCards von Open-Xchange behoben, Ticket #290.
	- Bei CardDAV-Profilen erhält die erste Outlook-E-Mail-Adresse TYPE=WORK und die zweite TYPE=HOME. Umgekehrt wird bei CardDAV- und Google-Kontaktprofilen die geschäftliche Adresse der ersten und die private der zweiten Outlook-E-Mail-Adresse zugeordnet.
	- Standardzuordnung für Mobil-, Geschäfts- und Privatnummern hinzugefügt, wenn beim Synchronisieren vom CardDAV-Server die PhoneTypes fehlen. So gehen keine Telefonnummern verloren.
	- Empfangene Besprechungen werden von der sofortigen Synchronisation ausgenommen, um Probleme mit doppelten Ereignissen zu vermeiden.

#### 2.5.0 ####
- Neue Features
	- Option zur Zuordnung hinzugefügt, um IANA-Zeitzonen anstelle von Windows-Zeitzonen zu verwenden.
	- Start des Add-ins und EntityMapper laufen nun asynchron.
	- Fortschrittsbalken hinzugefügt. Neue Versionen werden asynchron heruntergeladen, GitHub-Issue #156.
- Fehlerbehebungen
	- SCHEDULE-AGENT=CLIENT wird auch bei den Teilnehmern gesetzt, Ticket #354.
	- Leeres PARTSTAT vermieden, Standardwert ist NEEDS-ACTION.
	- Option KeepOutlookFileAs für Kontakte hinzugefügt (standardmäßig true), damit ein vorhandenes FileAs nicht mit dem Attribut FN überschrieben wird.
	- FullName des Outlook-Kontakts wird ersatzweise auf FN gesetzt, wenn N in der vCard fehlt.
	- Outlook-Aufgaben werden auf "Erledigt" gesetzt, wenn ein Erledigungsdatum vorhanden ist und percentComplete 100 beträgt, auch wenn der VTODO-Status fehlt, GitHub-Issue #154.
	- Zuordnung des Organisators korrigiert, wenn CN und E-Mail identisch sind, GitHub-Issue #157.
	- UTC-Aufrufe in DDay.iCal vermieden und stattdessen NodaTime für die Umrechnung verwendet, GitHub-Issue #159.

#### 2.4.0 ####
- Neue Features
	- Das Outlook-Kontopasswort kann nun auch beim Anlegen mehrerer Profile verwendet werden. Außerdem lassen sich die Servereinstellungen (DAV-URL, E-Mail, Benutzername) aus dem IMAP/POP3-Konto in Outlook übernehmen.
	- Zuordnung für Aufgabenalarme mit absolutem Datum/Uhrzeit hinzugefügt.
	- Kategoriefilter auch für Aufgaben hinzugefügt, Feature-Request 48.
	- Kontaktfotos werden heruntergeladen, wenn sie als URL angegeben sind. Das korrigiert die Zuordnung von Kontaktfotos für GMX, Ticket #358.
- Fehlerbehebungen
	- URL-Pfad im SOGo-Kontoprofil in /SOGo/dav/ geändert.
	- Zuordnung von PostalAddress Country in der Google Contacts API korrigiert.
	- Zuordnung von PostalCode für Google-Kontakte korrigiert, Ticket #352.
	- NuGet-Pakete der verwendeten externen Bibliotheken aktualisiert.
	- Bei wiederkehrenden Ereignissen und Aufgaben mit ungültigem RRULE BYMONTH wird eine Warnung protokolliert und eine COM-Ausnahme vermieden, Ticket #334.
	- In Reports wird der richtige Request-URI verwendet, wenn der Server-URI anders kodiert ist als der Ressourcen-URI, GitHub-Issue #152.

#### 2.3.1 ####
- Fehlerbehebungen
	- Positionieren und Speichern der Symbolleiste in Outlook 2007 korrigiert, Ticket #351.
	- DuplicateEventCleaner verwendet nur noch Beginn, Ende und Betreff, Ticket #330.

#### 2.3.0 ####
- Neue Features
	- Position und Sichtbarkeit der Symbolleiste in Outlook 2007 werden in der Registry gespeichert, GitHub-Issue #102.
	- Bereinigung doppelter Ereignisse in der Termin-Mapping-Konfiguration implementiert.
	- CalDavConnectTimeout als allgemeine Option hinzugefügt (Feature-Request 46).
- Fehlerbehebungen
	- Befehlsleiste für Outlook 2007 korrigiert, Ticket #339.
	- Einige Korrekturen bei Wiederholungsausnahmen, wenn die Zeitzone des Termins von der lokalen Outlook-Zeitzone abweicht.
	- Setzen des Organisatornamens in Outlook aus CommonName und Email korrigiert.
	- Die allgemeine Option zum Anzeigen von Reports bei Warnungen und/oder Fehlern gilt nun auch für Benachrichtigungen in der Taskleiste, GitHub-Issue #143.
	- Auch Standardtermine werden auf "Privat" gesetzt, wenn die entsprechende Option aktiviert ist, Ticket #329.
	- ProgressForm nimmt beim Anzeigen nicht mehr den Fokus weg (#328, Fenster stiehlt beim Start der Synchronisation den Fokus).
	- Eingaben in GeneralOptionsForm werden validiert.

#### 2.2.0 ####
- Neue Features
	- Allgemeine Option hinzugefügt, um die Synchronisation nach dem Senden/Empfangen in Outlook auszulösen, GitHub-Issue #141.
	- Option zur Terminzuordnung hinzugefügt, um CLASS:PUBLIC dem Outlook-Flag "Privat" zuzuordnen, Feature-Request 45.
	- DNS-Abfragen (SRV und TXT) für die automatische Erkennung anhand der E-Mail-Adresse implementiert.
- Fehlerbehebungen
	- Automatische Erkennung korrigiert, wenn der Server mehrere hrefs für calendar-home-set zurückgibt, GitHub-Issue #139.

#### 2.1.3 ####
- Neue Features
	- Option zur Terminzuordnung hinzugefügt, um die Outlook GlobalAppointmentID für das UID-Attribut zu verwenden, Ticket #318.
- Fehlerbehebungen
	- Bei ganztägigen Ereignissen ohne DTEND wird keine Warnung mehr protokolliert, Ticket #316.
	- Nicht nur bei Besprechungen, sondern bei allen Ereignissen mit dem Status "Abgesagt" wird der Betreff mit einem Präfix versehen, da Android diesen Status statt EXDATE für Wiederholungsausnahmen verwendet, Ticket #307.

#### 2.1.2 ####
- Neue Features
	- Profiltyp für SOGo hinzugefügt.
- Fehlerbehebungen
	- Erkennung gelöschter Termine in Ordnern lokaler PST-Dateien bei Verwendung des Kategoriefilters korrigiert, Ticket #297.

#### 2.1.1 ####
- Neue Features
	- Profiltyp für Landmarks hinzugefügt.
- Fehlerbehebungen
	- Synchronisationsschleifen werden vermieden und neue Ereignisse gelöscht, wenn sie eine Einladung der Serveridentität darstellen.
	- Zuordnung von TRANSP zum Outlook BusyStatus korrigiert, dabei wird X-MICROSOFT-CDO-BUSYSTATUS verwendet.
	- Verhalten der automatischen Erkennung bei leerem URL-Feld korrigiert.

#### 2.1.0 ####
- Neue Features
	- Mehrere Profile können nun auf einmal angelegt werden. Für jede erkannte Serverressource (Kalender, Adressbuch, Aufgaben) lässt sich der Ordner auswählen.
	- Bei der automatischen Erkennung wird supported-calendar-component-set abgefragt und nach VEVENT- und VTODO-Ressourcen gefiltert.
- Fehlerbehebungen
	- Mehrere Gruppen mit demselben Namen werden in der Google Contacts API nun unterstützt.
	- Die alte CalendarUrl wird wiederhergestellt, wenn die automatische Erkennung bei Google fehlschlägt oder abgebrochen wird.
	- Der Standardwert von ResponseStatus wird in MapParticipation1To2 auf NEEDS-ACTION abgebildet, um eine Ausnahme zu vermeiden.

#### 2.0.2 ####
- Neue Features
	- Zuordnung von TRANSP und STATUS zum Outlook BusyStatus verbessert (Beitrag von Florian Saller).
	- Automatische Erkennung verbessert.
	- Profiltyp für Sarenet hinzugefügt.
- Fehlerbehebungen
	- Fehler durch ungültiges XML in EntityRelationDataAccess werden ignoriert, solange keine neue Version gespeichert wurde.
	- Alle Google-Kontakte werden mit einer einzigen Anfrage abgerufen, um 503-Fehler zu vermeiden.
	- Über die Google Contacts API werden nur Kontakte der Standardgruppe abgefragt.
	- Es wird kein Fehler protokolliert, wenn Löschen oder Aktualisieren wegen gleichzeitiger Zugriffe fehlschlägt.
	- Auf AddressEntry wird nur zugegriffen, wenn der Empfänger aufgelöst werden kann. Mögliche COMExceptions werden abgefangen.

#### 2.0.1 ####
- Neue Features
	- Erste Unterstützung für mail.ru.
	- Option zur Kontaktzuordnung hinzugefügt, um das Foto in Outlook beizubehalten.
- Fehlerbehebungen
	- COMException wird abgefangen, wenn in Outlook kein Geburtstag gesetzt werden kann, Ticket #276.
	- Die aktuelle Mapping-Konfiguration bleibt erhalten, wenn kein Ordner ausgewählt ist.
	- Behandlung der eigenen Identität bei der Terminzuordnung korrigiert (insbesondere für Exchange-Konten).
	- Mögliche NullReferenceException in CardDavDataAccess.GetEntities behoben.
	- Vor dem Hinzufügen zu targetExceptionDatesByDate in MapRecurrence1To2 wird geprüft, ob der Schlüssel existiert, Ticket #270.
	- Die Verzeichnisressource wird übersprungen, wenn die Kalenderabfrage sie zurückgibt, da mail.ru auch das Verzeichnis selbst mit einem ETag liefert.
	- Die übrigen Kontrollkästchen der Meeting-Einstellungen werden deaktiviert, wenn "Synchronisiere Organisator und Teilnehmer" nicht aktiviert ist.
	- X-ABCROP-RECTANGLE aus den Fotoattributen der vCards entfernt, da der Deserializer den base64-Wert nicht parsen kann, Ticket #274.
	- Schaltfläche "Synchronisiere jetzt" wird während eines Synchronisationslaufs deaktiviert.

#### 2.0.0 ####
- Neue Features
	- Unterstützung für die Google Contacts API hinzugefügt, um Outlook-Kontaktordner mit Google-Kontakten zu synchronisieren. Das verbessert Zuordnung und Leistung, da die CardDAV-API von Google einige Probleme hat (erste offizielle Veröffentlichung, Beta).
	- Unterstützung für Google-Kontaktgruppen, die mit Outlook-Kategorien synchronisiert werden.
	- Kontaktfotos, Webseiten, Notizen, Vertraulichkeit und Hobbys werden für Google-Kontakte synchronisiert.
	- Zuordnung für Jahrestage, Beziehungen (Ehepartner, Kind usw.) und IM-Adressen für Google-Kontakte hinzugefügt. (Beitrag von Florian Saller [https://sourceforge.net/u/floriwan/profile/](https://sourceforge.net/u/floriwan/profile/), vielen Dank!)
	- Alte Benutzeroberfläche für Synchronisationsprofile entfernt.
- Fehlerbehebungen
	- TYPE=JPEG zu den Fotoattributen der vCards hinzugefügt. Ausnahmen in MapPhoto2To1 werden abgefangen.
	- COM-Ausnahme beim Abrufen von Elementen aus Outlook wird abgefangen (Ticket #263, Fehler beim Löschen von Kontakten bei aktivierter sofortiger Synchronisation).
	- Mögliche NullReferenceException in CardDavDataAccess behoben.
	- Kontrollkästchen ForceBasicAuthentication in der WPF-Oberfläche korrigiert.
	- Verbindungstests korrigiert und vereinfacht.
	- Das Kontaktfoto wird in Outlook gelöscht, wenn es auf dem CardDAV-Server gelöscht wurde.

#### 1.24.0 ####
- Neue Features
	- Allgemeine Option hinzugefügt, um ungültige Zeichen in der Serverantwort zu ignorieren.
	- Synchronisationsprofile können in der WPF-Oberfläche umsortiert werden.
- Fehlerbehebungen
	- Behandlung von VALARM-Triggern mit einer Dauer von null korrigiert, Ticket #253.
	- Anzeigeprobleme bei Reports behoben, Ticket #259.
	- Fehlendes Kontrollkästchen in WPF EventMappingConfigurationView hinzugefügt (Filter negieren und alle Termine außer dieser Kategorie synchronisieren).
	- TimeRangeView wird für alle Ordnertypen außer Terminen und Aufgaben ausgeblendet.
	- Proxy-Einstellungen in der neuen WPF-Oberfläche korrigiert.
	- ConflictResolution wird in der WPF-Oberfläche bei Einweg-Synchronisation deaktiviert.

#### 1.23.0 ####
- Neue Features
	- Erste Version der komplett neu gestalteten Oberfläche für Synchronisationsprofile auf Basis von WPF.
	- Allgemeine Option zum Wechseln zwischen moderner WPF- und klassischer WinForms-Oberfläche.
	- Behandlung von Updates verbessert. Nach der Installation einer neuen Version wird die README heruntergeladen.
- Fehlerbehebungen
	- Ungültige BYMONTHDAY-Werte in Wiederholungsregeln werden ignoriert. Die COMException wird abgefangen und als Warnung protokolliert.
	- HasTime wird für COMPLETED von VTODOs gesetzt, um VALUE=DATE in der Zeitzone GMT zu vermeiden und dem RFC zu entsprechen, Ticket #247.
	- Ausnahmebehandlung verbessert.
	- Der SynchronizationContext wird VOR dem Aufruf asynchroner Methoden sichergestellt. Alle Aufrufe asynchroner Methoden sind in try/catch eingeschlossen, Ticket #248.
	- Besteht die Serverressource nur aus Wiederholungsausnahmen, wird versucht, das Hauptereignis zu rekonstruieren und die Ausnahmen richtig nach Outlook zu synchronisieren.

#### 1.22.0 ####
- Neue Features
	- Option in TaskMappingConfiguration hinzugefügt, um die Zuordnung wiederkehrender Aufgaben ein- oder auszuschalten. Das vermeidet Probleme mit Servern, die keine wiederkehrenden Aufgaben unterstützen.
	- Option in ContactMappingConfiguration hinzugefügt, um beim Synchronisieren vom Server nach Outlook das Format von Telefonnummern zu korrigieren, sodass Outlook Länder- und Ortsvorwahl erkennt, Feature-Request 34.
	- Für FN in der vCard wird die E-Mail-Adresse verwendet, wenn FileAs, Name und Firma des Outlook-Kontakts leer sind.
- Fehlerbehebungen
	- Erzeugung von DTSTART in VTIMEZONE für Zeitzonen mit jährlich wechselnden Sommerzeitregeln wie Jerusalem beim Synchronisieren mit Google korrigiert, Ticket #244 (Workaround für einen Fehler in der Bibliothek DDay.iCal).
	- Die Filterkategorie wird nicht zu den Outlook-Kategorien hinzugefügt, wenn der Filter negiert ist, Ticket #245.

#### 1.21.0 ####
- Neue Features
	- Option in den Netzwerk- und Proxy-Einstellungen hinzugefügt, um Basic-Authentifizierung zu erzwingen. Sie ist für Server nötig, bei denen Aushandlung oder Digest-Authentifizierung nicht richtig funktionieren, und behebt Verbindungsprobleme mit OS-X-Servern.
	- Allgemeine Option zum Ein- und Ausschalten des Taskleistensymbols hinzugefügt.
	- Debug-Protokollierung verbessert.
- Fehlerbehebungen
	- NullOutlookAccountPasswordProvider wird verwendet, wenn der Name des Outlook-Profils null ist, Ticket #239.
	- Proxy-Unterstützung in der Google-Task-Bibliothek und bei OAuth-Anfragen korrigiert, Ticket #234.
	- Zeilenumbrüche in Notizen und Straßenadressen von vCards korrigiert, um \r zu vermeiden.

#### 1.20.3 ####
- Fehlerbehebungen
	- Absturz von Outlook 2007 beim Öffnen der Synchronisationsprofile behoben, Tickets #230 und #231.

#### 1.20.0 ####
- Neue Features
	- Neue Implementierung der Teilsynchronisation, die unmittelbar nach dem Erstellen, Ändern oder Löschen eines Elements in Outlook startet (mit 10 Sekunden Verzögerung). Sie funktioniert jetzt auch für Kontakte und Aufgaben.
	- Option hinzugefügt, um das IMAP/POP3-Passwort des Outlook-Kontos zu verwenden, das dem Ordner zugeordnet ist. Das Passwort wird aus dem Eintrag des Outlook-Profils in der Windows-Registry gelesen.
	- Kontrollkästchen in EventMappingConfiguration hinzugefügt, um alle Outlook-Termine außer denen einer bestimmten Kategorie zu synchronisieren (negiert den Kategoriefilter), Feature-Request 30.
	- Der Kategoriefilter wird nun über eine Auswahlliste mit allen verfügbaren Outlook-Kategorien statt über ein Textfeld gewählt.
	- Kontotypen für Fruux, Posteo, Yandex und GMX mit vordefinierten DAV-URLs sowie Logos im Dialog zur Kontoauswahl hinzugefügt.
- Fehlerbehebungen
	- Well-known-URIs gemäß RFC korrigiert, sie enthalten keinen abschließenden Schrägstrich. Das korrigiert die automatische Erkennung für Fruux.
	- ArgumentNullException bei GoogleTasks vermieden, wenn die Aufgabenliste leer ist, Ticket #229.
	- Kontaktattribute werden in Outlook geleert, wenn sie auf dem Server entfernt wurden. Das behebt bei CardDAV einige Probleme mit Aktualisierungen vom Server nach Outlook.

#### 1.19.0 ####
- Neue Features
	- Taskleistensymbol mit Kontextmenü und Benachrichtigungen über Synchronisationsläufe mit Fehlern und Warnungen hinzugefügt.
	- Synchronisationsstatus mit Zeitpunkt und Status des letzten Synchronisationslaufs hinzugefügt, erreichbar über das Taskleistensymbol oder das Menüband.
	- TaskMappingConfiguration hinzugefügt. Damit lässt sich die Zuordnung von Erinnerung, Priorität und Beschreibungstext ein- und ausschalten.
- Fehlerbehebungen
	- COMException beim Zugriff auf IsInstantSearchEnabled des Outlook-Speichers wird abgefangen, Ticket #223.
	- Fehler beim Öffnen älterer Profile ohne Proxy-Optionen behoben, Ticket #224.

#### 1.18.0 ####
- Neue Features
	- Der Präfixfilter für benutzerdefinierte Nachrichtenklassen ist nun standardmäßig deaktiviert und als allgemeine Option einstellbar, da er den Windows-Suchdienst benötigt, der nicht überall verfügbar ist.
	- Schaltfläche "Überprüfe auf Updates" im Über-Dialog hinzugefügt.
- Fehlerbehebungen
	- Bei Verwendung des Präfixfilters wird IsInstantSearchEnabled für den Speicher nun richtig geprüft.
	- Ungenutzte allgemeine Option DisplayAllProfilesAsGeneric entfernt.
	- Nicht benötigte enableTaskSynchronization in app.config entfernt.
	- Zuordnungsfehler werden nun als Warnungen protokolliert.

#### 1.17.0 ####
- Neue Features
	- Formatierte Ansicht für Synchronisationsreports verbessert. Outlook- und Server-Entitäten, die Warnungen oder Fehler bei der Zuordnung verursachen, können nun angezeigt werden.
	- Benutzeroberfläche verbessert: "Erweiterte Optionen" in "Netzwerk- und Proxy-Optionen" umbenannt und die Schaltfläche in die Servereinstellungen verschoben. Die Schaltfläche für die Mapping-Konfiguration ist aus den erweiterten Optionen in das Hauptformular des Profils gewandert.
	- In den Outlook-Repositories wird ein Präfixvergleich verwendet, um auch benutzerdefinierte Nachrichtenklassen zu filtern.
- Fehlerbehebungen
	- Einstellungstest korrigiert: Ein Outlook-Aufgabenordner ist nur noch für eine Google-Aufgabenliste zulässig, nicht für einen Google-Kalender.
	- Hintergrundfarbe aller Formulare und Textfelder in SystemColors.Window geändert.
	- Zeilenumbruch im Änderungsprotokoll des Update-Fensters korrigiert. Die Größe des Fensters lässt sich nun ändern, Feature-Request 24.
	- Schlägt das Entschlüsseln des Passworts fehl, wird ein leeres Passwort verwendet, Ticket #165.

#### 1.16.0 ####
- Neue Features
	- Unterstützung für Google Tasks hinzugefügt. Google-Aufgabenlisten lassen sich über die Google Task API mit Outlook-Aufgabenordnern synchronisieren. Verwenden Sie dazu ein Google-Profil, wählen Sie einen Aufgabenordner aus und starten Sie die automatische Erkennung, um die Google-Aufgabenliste auszuwählen.
	- UpdateChecker verbessert und Schaltfläche hinzugefügt, die die neue Version automatisch herunterlädt, entpackt und das Installationsprogramm startet.
	- Synchronisationsreports mit formatierter Ansicht verbessert.
	- Kleinere Verbesserungen der Benutzeroberfläche und Layoutänderungen.
	- Links zu Hilfeseite und Wiki im Über-Dialog hinzugefügt.
	- Automatische Erkennung in Google-Profilen verbessert und Schaltfläche zum erneuten Starten hinzugefügt.
- Fehlerbehebungen
	- Workaround für leere Sammlungen auf Synology NAS korrigiert, die fälschlicherweise 404 NotFound zurückgeben, Ticket #203.
	- Gibt das Aktualisieren eines Google-Ereignisses den HTTP-Fehler 403 zurück, wird das Ereignis gelöscht und neu erstellt, Ticket #205.
	- Protokollierung des Serverressourcen-URI in Synchronisationsreports korrigiert.
	- Falsche Behandlung von Ordnern in OutlookTaskRepository behoben.
	- WebClient wird in UpdateChecker und bei der IsOnline-Prüfung richtig freigegeben.

#### 1.15.0 ####
- **WARNUNG**: Diese Version ändert die interne Cache-Struktur. Bei einem Downgrade auf eine ältere Version wird der Cache gelöscht und eine neue Erstsynchronisation durchgeführt!
- Neue Features
	- Behandlung von URIs verbessert. WebDAV-Ressourcen werden über die eigene Klasse WebResourceName statt über System.Uri identifiziert. Das sollte verschiedene Probleme mit Dateinamen beheben, die falsch kodierte Sonderzeichen wie Schrägstriche oder Leerzeichen enthalten, insbesondere bei ownCloud, siehe Ticket #193 und Diskussionen.
	- Erweiterte Option für die präemptive Authentifizierung hinzugefügt und für neue Profile als Standard gesetzt, Feature-Request aus Ticket #198.
	- Tabs in den Optionen lassen sich nun verschieben.
	- Caches mit einer anderen als der erforderlichen Version werden gelöscht. Konvertierung des Caches von Version 0 auf 1 implementiert.
	- InitialTaskEntityMatcher verbessert. Beim Abgleich von Aufgaben werden auch Beginn und Fälligkeit verglichen, sofern vorhanden.
- Fehlerbehebungen
	- PatternEndDate einer Wiederholung wird auf PatternStartDate gesetzt, wenn es ungültig vor dem Beginn des VEVENT liegt, um eine COMException zu vermeiden, Ticket #197.
	- Das Erledigungsdatum von Aufgaben wird nicht mehr in lokaler Zeitzone gesetzt, da COMPLETED eines VTODO in UTC sein muss. Das behebt eine Regression aus 1.14.0.
	- UTC-Umrechnung in InitialEventEntityMatcher vermieden und lokale Zeitzone verwendet, um NullReferenceExceptions der Bibliothek DDay.iCal bei einigen ungewöhnlichen Zeitzonen zu vermeiden, Ticket #154. Außerdem Abgleich ganztägiger Ereignisse korrigiert, das Datum wird nun geprüft.
	- COMException beim Abrufen von AddressEntryUserType eines Empfängers wird abgefangen, GitHub-Issue #109.

#### 1.14.2 ####
- Fehlerbehebungen
	- Wiederholung an jedem Arbeitstag korrigiert und INTERVAL=0 vermieden, das vom Outlook-Objektmodell falsch gesetzt wird. Das behebt ein Problem mit bestimmten Versionen von SabreDAV/ownCloud, bei denen INTERVAL=0 zu einem internen Serverfehler führt.
	- Mögliche ArgumentException in MapRecurrence1To2 beim Abrufen des AppointmentItem eines geänderten Serientermins wird ebenfalls abgefangen.
	- Umgang mit abgelehnten (DECLINED) und abgesagten Besprechungen verbessert.
	- Dem Betreff des AppointmentItem wird "Cancelled: " vorangestellt, wenn der Status des Ereignisses CANCELLED ist.
	- Neu erstellte vCards erhalten die Endung .vcf statt .vcs.
	- Zuordnung von Telefonnummern verbessert: Outlook OtherPhoneNumber und OtherFaxNumber werden zugeordnet und PrimaryPhoneNumber erhält TYPE=MAIN.
	- Zuordnung von HOME- und WORK-URLs für vCards verbessert.
	- IsOnline()-Prüfung überarbeitet, um Probleme in Proxy-Umgebungen zu vermeiden, Ticket #189.

#### 1.14.0 ####
- Neue Features
	- Synchronisationsläufe werden übersprungen, wenn das Netzwerk nicht verfügbar ist, um Fehlerreports zu vermeiden. Eine neue allgemeine Option prüft die Internetverbindung mit einer DNS-Abfrage von www.google.com. Deaktivieren Sie diese Option in lokalen Netzwerken ohne DNS oder mit blockiertem google.com.
	- Optionen in EventMappingConfiguration implementiert, um das Flag "Privat" mit CLASS:CONFIDENTIAL zu synchronisieren und umgekehrt, Feature-Request 15.
- Fehlerbehebungen
	- Zuordnung der Outlook-Aufgabendaten zu DTSTART und DUE korrigiert. Für den Beginn wird 00:00:00 und für die Fälligkeit 23:59:59 in lokaler Zeitzone verwendet und DURATION entfernt, um RFC 5545 zu entsprechen, siehe Ticket #170. Einheitlich wird auch für COMPLETED die lokale Zeit statt UTC verwendet. Sommerzeitregeln in VTIMEZONE für Aufgaben korrigiert.
	- Jährliche Wiederholung mit Intervall=1 für Aufgaben korrigiert.
	- Nicht erkannte PARTSTAT-Werte werden gemäß RFC 5545 wie NEEDS-ACTION behandelt.
	- Zuordnung von Teilnehmern vom Typ Ressource/Raum oder mit unbekannter Rolle korrigiert. X-LOCATION wird dem Typ Ressource zugeordnet und Ressourcen erhalten CUTYPE=RESOURCE.
	- COMException beim Setzen des Wiederholungsintervalls wird abgefangen. Ungültige Intervalle werden bei Terminen und Aufgaben ignoriert, Ticket #174.
	- Protokollierung der UID von Ereignissen bei Wiederholungsfehlern korrigiert.
	- COMException bei ungültigem Organisator in MapAttendeesAndOrganizer2To1 vermieden. Der Organisator wird übersprungen, wenn weder E-Mail noch CN gültig sind.
	- In VTIMEZONE-Definitionen wird vor dem Deserialisieren der iCal-Daten das Jahr 0001 durch 1970 ersetzt, da DDay.iCal sonst extrem langsam ist. Erforderlich für eM Client, siehe Ticket #150.

#### 1.13.2 ####
- Fehlerbehebungen
	- SetOrganizer und GetMailUrl in EventEntityMapper überarbeitet, um NullReferenceExceptions zu vermeiden und COMExceptions abzufangen.
	- COMExceptions beim Zugriff auf die Zeitzone eines AppointmentItem werden abgefangen. In diesem Fall wird UTC verwendet.
	- COMException wird abgefangen, wenn das AppointmentItem einer Ausnahme nicht existiert. Die Ausnahme wird dann ignoriert, da sich die Änderungen nicht abrufen lassen. Das passiert, wenn das wiederkehrende Ereignis nicht in der lokalen Outlook-Zeitzone liegt.
	- Zeilenumbruch in newFeaturesTextBox aktiviert, damit die neuen Funktionen besser lesbar sind, Feature-Request 24.
	- VEVENTs werden auf ungültiges DTEND geprüft. Die COMException beim Setzen von EndTime wird abgefangen und stattdessen DTSTART verwendet.
	- COMException in GetEventOrganizer() wird abgefangen. Das behebt Probleme mit Outlook 2007.
	- Mögliche NullReferenceExceptions in MapAttendeesandOrganizer2To1 vermieden.
	- Mögliche COMException in MapOrganizer1To2 wird abgefangen.
	- UriFormatException wird auch in Map2To1 abgefangen, wenn der Server ungültige E-Mail-Adressen für Teilnehmer sendet, Ticket #168.

#### 1.13.0 ####
- Neue Features
	- Unterstützung für den GMX-Kalender hinzugefügt. Neue Ereignisse müssen in UTC erstellt werden, siehe Abschnitt GMX in der README.
	- Anzeigen und Löschen des Protokolls sowie Auswahl des Log-Levels in den allgemeinen Optionen implementiert (Feature-Request 22).
	- Synchronisationsintervalle von 1 und 2 Minuten nach mehrfacher Nachfrage hinzugefügt.
	- Option in ContactMappingConfiguration hinzugefügt, um die Zuordnung von Kontaktfotos zu deaktivieren, da sie in Outlook 2007 nicht richtig funktioniert.
- Fehlerbehebungen
	- EnsureSynchronizationContext wird bei Callbacks aus Outlook aufgerufen. Das behebt Fehler beim Anzeigen von Synchronisationsreports, wenn Elemente sofort nach Änderungen synchronisiert werden.
	- Repositories werden nicht mehr mit leeren Abfragen aufgerufen. Das behebt HTTP-400-Fehler mit GMX.
	- In den OutlookRepositories wird über PR_MESSAGE_CLASS nur nach AppointmentItems/TaskItems gefiltert. Das sollte Konvertierungsfehler beheben, wenn andere Elemente im Ordner liegen.
	- Layout der Schaltflächen in MappingConfiguration und OptionsDisplay korrigiert.
	- Option in EventMappingConfiguration hinzugefügt, um Ereignisse in UTC zu erstellen. Das ist z. B. für GMX nötig, da die lokale Windows-Zeitzone dort zum HTTP-Fehler 403 führt, Ticket #162.
	- System.UnauthorizedAccessExceptions in ContactEntityMapper werden abgefangen.
	- Startcode wird nur noch einmal ausgeführt. Das sollte den Fehler aus Ticket #161 beheben.
	- NullReferenceException vermieden, wenn AddressEntry eines Empfängers nicht abgerufen werden kann, Ticket #163.

#### 1.12.0 ####
- Neue Features
	- Hinzugefügte Entitäten werden bei jedem Synchronisationslauf abgeglichen. Das sollte Duplikate und Fehler vermeiden, wenn dasselbe Ereignis auf Server und Client hinzugefügt wird, z. B. eine (automatisch angenommene) Besprechungseinladung.
	- Schaltfläche zum Zurücksetzen des Caches hinzugefügt. Sie löscht den Sync-Cache und startet beim nächsten Synchronisationslauf eine neue Erstsynchronisation.
	- Der zugehörige Geburtstagstermin wird gelöscht, wenn ein ContactItem in Outlook gelöscht wird, Feature-Request 21.
	- Veraltete Synchronisationsreports werden nach einer einstellbaren Zeitspanne bereinigt.
- Fehlerbehebungen
	- Probleme behoben, die durch das Ladeverhalten von Steuerelementen auftreten konnten.
	- Export von DateCompleted für Aufgaben korrigiert. Laut RFC muss es ein DATE-TIME-Wert sein, siehe Ticket #156.
	- DateCompleted wird für Aufgaben bei der Zuordnung nach Outlook von UTC in das lokale Datum umgerechnet.
	- Reports zu den Schaltflächen der Symbolleiste in Outlook 2007 hinzugefügt.
	- Antworten auf Besprechungen werden nur aktualisiert, wenn MapAttendees in MappingConfiguration gesetzt ist.
	- Jährliche Wiederholung mit Intervall=1 korrigiert, Patch von Jonathan Westerholt, Ticket #159.
	- "GlobalAppointmentID für neue Ereignisse statt einer zufälligen GUID verwenden, um doppelte Ereignisse durch Einladungen für den eigenen Teilnehmer zu vermeiden" rückgängig gemacht. Das führte zu Problemen mit Google, wenn gelöschte Ereignisse mit derselben UID neu erstellt wurden.
	- Veraltete Synchronisationsreports werden bereinigt.
	- Kontextmenü zum Öffnen des Cache-Verzeichnisses auch für den Google-Profiltyp hinzugefügt.
	- In OptionsForm wird der neue Tab ausgewählt, wenn ein neues Profil hinzugefügt wird.

#### 1.11.0 ####
- Neue Features
	- Erweiterte Protokollierung und konfigurierbare Synchronisationsreports nach jedem Synchronisationslauf. Sie können einstellen, ob Reports für jeden Lauf oder nur bei Fehlern oder Warnungen erstellt und ob sie direkt danach angezeigt werden. Im Reports-Fenster lassen sich Reports auch löschen oder als ZIP-Datei speichern.
	- Unterstützung für Zoho Calendar, Patch von Suki Hirata <thirata@outlook.com>
- Fehlerbehebungen
	- Gemeinsame Zuordnungsfunktionen für Ereignisse und Aufgaben ausgelagert und Prioritäten 1-9 gemäß RFC 5545 zugeordnet.

#### 1.10.0 ####
- Neue Features
	- Die Farbe des Serverkalenders kann nun auf die ausgewählte Kategoriefarbe gesetzt werden.
	- Das Tastenkürzel der Kategorie kann angegeben werden, Oberfläche von EventMappingConfiguration verbessert.
	- Meeting-Einstellungen in EventMappingConfiguration hinzugefügt, für Teilnehmer wird RSVP gesetzt. (Sie können wählen, ob SCHEDULE-AGENT:CLIENT oder für SOGo X-SOGO-SEND-APPOINTMENT-NOTIFICATIONS:NO gesetzt wird.)
- Fehlerbehebungen
	- Einfache Anführungszeichen im Kategoriefilter werden maskiert. Der Filter wird in EventMappingConfiguration validiert und darf keine Kommas oder Semikolons enthalten, um Ausnahmen zu vermeiden.
	- DASL-Filter statt JET-Syntax verwendet, um den Kategoriefilter für Outlook 2010 (64 Bit) zu korrigieren.
	- Relative Weiterleitungen werden berücksichtigt (korrigiert die automatische Erkennung für einige Server auf Basis von cPanel/Horde).
	- UTC-Umrechnung der Bibliothek DDay.iCal bei der Prüfung auf zukünftige Erinnerungen vermieden.
	- GlobalAppointmentID wird für neue Ereignisse statt einer zufälligen GUID verwendet, um doppelte Ereignisse durch Einladungen für den eigenen Teilnehmer zu vermeiden.

#### 1.9.0 ####
- Neue Features
	- Farben des CalDAV-Servers werden Outlook-Kategoriefarben zugeordnet. Die Kategoriefarbe lässt sich manuell auswählen oder vom Server laden und wird dann der ähnlichsten unterstützten Outlook-Farbe zugeordnet.
- Fehlerbehebungen
	- In den an den Server gesendeten Daten werden keine umgebungsspezifischen Zeilenumbrüche mehr verwendet.
	- URIs, die in XML-Dokumente eingefügt werden, werden maskiert.
	- Ungenutztes calDavReadWriteTimeout aus der Konfiguration entfernt.

#### 1.8.0 ####
- Neue Features
	- Filter auf Outlook-Seite hinzugefügt, sodass sich mehrere CalDAV-Kalender über eine Outlook-Kategorie in einen Outlook-Kalender synchronisieren lassen.
	- Mapping-Optionen für Kontakte hinzugefügt (Zuordnung von Geburtstagen ein- oder ausschalten, Feature-Request 12).
	- Beim Löschen wird die Version der Entität (ETag) übergeben und der If-Match-Header gesetzt.
	- Option hinzugefügt, um nur zukünftige Erinnerungen zu synchronisieren.
	- Automatische Erkennung verbessert: XML-Ausnahmen werden ignoriert (bei einigen falschen ownCloud-Serverpfaden nötig). Sind Well-known-URLs nicht verfügbar, wird auch der Hostname ohne Pfad versucht. Das korrigiert die Erkennung für Posteo (https://posteo.de:8443). Es wird angezeigt, wenn über Well-known-URLs keine Ressourcen gefunden wurden.
- Fehlerbehebungen
	- SOGo-VLISTs (Content-Type text/x-vlist) werden herausgefiltert, da sie derzeit nicht geparst werden können. So werden VLISTs nicht als leere vCard synchronisiert und beim Zurücksynchronisieren nach SOGo nicht zerstört.
	- Leerzeichen am Anfang und Ende von Kategorienamen werden bei der Zuordnung von Ereignissen, Aufgaben und Kontakten zu CalDAV entfernt.
	- Für binäre Attribute wird gemäß vCard-3.0-Spezifikation ENCODING=b statt BASE64 verwendet.

#### 1.7.0 ####
- Neue Features
	- Oberfläche für Google-Profile neu gestaltet, um Einrichtung und automatische Erkennung von Google-Konten zu vereinfachen. Beim Anlegen eines neuen Profils können Sie zwischen einem generischen CalDAV-/CardDAV-Profil und einem Google-Profil wählen. Für Google genügt die E-Mail-Adresse. Sobald OAuth eingerichtet ist, sucht die automatische Erkennung nach Ressourcen.
	- Logik der automatischen Erkennung verbessert.
	- Kalenderfarben werden nun in SelectResourceForm der automatischen Erkennung angezeigt. Das Synchronisieren von Farben mit Outlook-Kategorien ist in Arbeit.
	- Gruppenbeschriftung im Menüband hinzugefügt sowie ScreenTips und SuperTips gesetzt.
- Fehlerbehebungen
	- Telefonnummern in Outlook werden vor dem Aktualisieren geleert. Das behebt doppelte private und geschäftliche Nummern, Ticket #142.
	- Reihenfolge der TabIndex-Werte geändert, Ticket #140.
	- Der Profil-Cache wird auch gelöscht, wenn der Benutzername geändert wird. Das hilft beim Wechsel der Google-ID, Ticket #141.
	- Der Profil-Cache wird auch gelöscht, wenn der Zeitfilter geändert oder deaktiviert wird, Ticket #138.
	- calDavDateTimeFormatString korrigiert. Der Zeitfilter geht nun vom heutigen Tag statt vom aktuellen Zeitpunkt aus.
	- Fehlende Anführungszeichen bei ETags an den Systemgrenzen ergänzt.

#### 1.6.0 ####
- Neue Features:
	- Beim Aktualisieren wird die Version der Entität (ETag) übergeben und der If-Match-Header gesetzt.
	- Eigenen vCardImprovedWriter implementiert, um Serialisierungsprobleme des vCardStandardWriter zu beheben und aufwendige Regex-Workarounds zu vermeiden.
	- TYPE=HOME für private Webseiten hinzugefügt.
- Fehlerbehebungen:
	- Zuordnung von HomeFaxNumber für vCards korrigiert, Ticket #134.
	- Ausnahmen bei Verbindungstests werden protokolliert. Kalender und Adressbücher werden bei leeren Home-Sets nicht mehr aufgelistet, GitHub-Issue #82.
	- GetContacts für Yandex korrigiert, da Yandex auch das Verzeichnis selbst mit einem ETag zurückgibt.
	- Fehlerbehandlung verbessert.
	- Für vCards von Yandex benötigte TYPE-Untereigenschaften korrigiert.
	- Es wird sichergestellt, dass ETags beim Hinzufügen in den Entity-Repositories in doppelten Anführungszeichen stehen, da einige CalDAV-Server wie Yandex sie ohne Anführungszeichen senden.

#### 1.5.4 ####
- Neue Features:
	- Allgemeine Optionen in der Benutzeroberfläche zum Ändern der SSL-Optionen und anderer globaler Einstellungen hinzugefügt.
	- Option hinzugefügt, um Statusinformationen in AppData\Roaming statt in Local zu speichern, Ticket #125.
	- Mapping-Optionen für Termine hinzugefügt (Zuordnung von Erinnerungen, Teilnehmern oder Beschreibungstext ein- oder ausschalten).
	- Spendenlink im Über-Dialog hinzugefügt.
	- Kontextmenü zum Öffnen des Cache-Verzeichnisses in den Optionen hinzugefügt.
- Fehlerbehebungen:
	- Zuordnung der Eigenschaft ORG zu CompanyName und Department für vCards korrigiert, Ticket #127.
	- COM-Ausnahmen beim Hinzufügen ungültiger Outlook-Elemente in Repositories werden abgefangen, Ticket #130.
	- Auflösen maskierter Zeichen in relativen URLs für Entitäts-IDs korrigiert, Ticket #129.

#### 1.5.3 ####
- NullReferenceException vermieden, die die Synchronisation verhinderte, wenn die Konfigurationsdatei keine Proxy-Einstellungen enthält, Fehler #124.
- Beim Übertragen von Kontakten wird der richtige MIME-Typ text/vcard gesetzt.

#### 1.5.2 ####
- Der Profil-Cache wird gelöscht, wenn der Outlook-Ordner oder die URL des CalDAV-Servers geändert wird, Ticket #117. Das verhindert Datenverlust und erzwingt in solchen Fällen eine neue Erstsynchronisation.
- Probleme mit Zeilenumbrüchen bei Open-Xchange behoben, übernommen aus Pull-Request #79, danke an bjoernbusch.

#### 1.5.1 ####
- Neue Features:
	- Proxy-Konfiguration in der Benutzeroberfläche hinzugefügt. Damit lassen sich manuelle Proxy-Einstellungen sowie Proxys mit Basic Auth und NTLM verwenden.
- Fehlerbehebungen:
	- ContactItemWrapper wird verwendet und Elemente werden neu geladen, um eine zweite Synchronisation durch eine veränderte Änderungszeit in Outlook zu vermeiden, siehe Ticket #111.
	- Bei selbst organisierten Besprechungen wird keine Antwort mehr gesendet.
	- Unnötige Verbindungstests bei der automatischen Erkennung vermieden. Das korrigiert die Erkennung für Google CardDAV.

#### 1.5.0 ####
- Neue Features:
	- Automatische Erkennung für CardDAV-Adressbücher.
	- Änderungsgesteuerte Teilsynchronisation (Termine werden sofort nach einer Änderung in Outlook synchronisiert).
	- Unterstützung für den CalDAV-Server von Yandex.
	- Viele Verbesserungen für CardDAV.
	- OAuth-Scope für Google CardDAV hinzugefügt.
- Fehlerbehebungen:
	- Synchronisation von Kontaktnotizen mit Umlauten korrigiert.
	- TimeRangeFiltering wird deaktiviert, wenn ein Kontaktordner ausgewählt ist.
	- Es wird sichergestellt, dass FN in vCards nicht leer ist, da es sich um ein Pflichtattribut handelt (Fehler #109).
	- AccessClassification von vCards wird zugeordnet.
	- Es wird sichergestellt, dass die UID von vCards auch bei Aktualisierungen nicht leer ist.
	- Die Adressbuchsammlung selbst wird beim Abrufen von vCards aus ownCloud übersprungen.
	- Für den Dateinamen in PUT-Anfragen wird die vorhandene UID verwendet.
	- Das ETag wird per PROPFIND abgerufen, wenn es nicht im Header zurückgegeben wird, um eine NullReferenceException zu vermeiden.
	- Beim Ermitteln der Zugriffsrechte auf Kalender wird auch das Schreibrecht geprüft.
	- Weitere Telefonnummerntypen in vCards werden zugeordnet.
	- RevisionDate wird bei vCard-Aktualisierungen berücksichtigt, falls vorhanden (Fehler #111).
	- InitialEventEntityMatcher korrigiert, wenn DTEnd null ist (Fehler #110).
	- In GetTable des ContactRepository wird nur nach ContactItems gefiltert, um COM-Ausnahmen zu vermeiden, da Gruppen und Verteilerlisten derzeit nicht synchronisiert werden.
	- Ausnahme im DoubleClick-EventHandler der automatischen Erkennung beim Klick auf die Kopfzeile vermieden.

#### 1.4.5 ####
- Regex im Workaround für das Parsen von Zeitzonen in DDay.iCal korrigiert. Das sollte Fehler #105 beim Synchronisieren mit ownCloud/DAVdroid beheben.
- Erzeugung der EXDATEs überarbeitet, um fehlende Elemente in der Exception Collection von Outlook zu umgehen. Das behebt Fehler #91 und andere Wiederholungsausnahmen mit komplexen Mustern.

#### 1.4.4 ####
- Weitere Korrektur der VTIMEZONE-Definition für Google. Das behebt hoffentlich die Probleme mit den Zeitzonen der USA und Moskaus.
- Beim Erstellen einer vCard wird eine UID hinzugefügt, da sie laut RFC verpflichtend ist.
- Weitere Korrektur für Wiederholungsausnahmen und EXDATEs, Fehler #101.
- Ausnahmen beim Aktualisieren von Outlook-Ordnern und beim Laden der Profile während des Starts werden behandelt.

#### 1.4.3 ####
- Weiterer Workaround für DDay.iCal, um die Erzeugung von VTIMEZONE für Zeitzonen mit wechselnden Sommerzeitregeln wie Moskau oder Kairo zu korrigieren.
- Fehlerbehebung: Für den Vergleich wird die Zeitzonen-ID verwendet, damit VTIMEZONE-Definitionen nicht doppelt exportiert werden.
- Optionen hinzugefügt, um Keep-Alive abzuschalten und ungültige Header zu akzeptieren.

#### 1.4.2 ####
- StartTimeZone und EndTimeZone von Ereignissen werden verwendet, wenn sie von der Systemzeitzone abweichen.
- Zeitzonen des Servers werden Windows-Zeitzonen zugeordnet und die Zeit in StartTimeZone gesetzt. Das korrigiert wiederkehrende Ereignisse, die über eine Zeitumstellung hinweggehen (behebt Fehler #94).
- Viele Fälle korrigiert, in denen Wiederholungsausnahmen über Zeitumstellungen hinweg oder bei unterschiedlichen Zeitzonen von Outlook und Server falsch zugeordnet oder nicht gefunden wurden.
- Fehler #101, falsche Berechnung der EXDATEs, behoben.
- Berechnung von originalDate bei Wiederholungsausnahmen korrigiert, wenn diese in UTC auf den Vortag fallen.
- Historische Zeitzonendaten vor 1970 werden nicht exportiert.

#### 1.4.1 ####
- Zuordnung von IMAddress für Kontakte hinzugefügt.
- Zuordnung von Kontaktnotizen hinzugefügt.
- vCard-Zuordnung für Faxnummern und den Adresstyp "Weitere" korrigiert.
- Doppelklick in der automatischen Erkennung hinzugefügt.
- Verhalten von TestConnection korrigiert, sodass sich die automatische Erkennung abbrechen lässt.
- Zuordnung von Kontaktfotos hinzugefügt.
- Zuordnung von FormattedName für Kontakte.
- Zuordnung von X.509-Zertifikaten für Kontakte (z. B. S/MIME) zum vCard-Attribut KEY hinzugefügt.
- Zuordnung von EmailAddress für Exchange-Kontakte (Typ "EX") implementiert.

#### 1.4.0 ####
- Erste CardDAV-Unterstützung zum Synchronisieren von Kontakten (Alpha).
- Automatische Erkennung überarbeitet.
- Schaltflächen für Optionen und Über in Outlook 2007 korrigiert.

#### 1.3.4 ####
- Unterstützung für Outlook 2007 hinzugefügt. Danke an PierreMarieBaty (Pull-Request #67).
- Automatische Erkennung überarbeitet.
- URL-Validierung und Einstellungstest überarbeitet.
- Option hinzugefügt, um Synchronisationseinstellungen automatisch zu korrigieren.
- ArgumentOutOfRangeException beim Auslesen der E-Mail-Adresse von Teilnehmern vermieden.

#### 1.3.3 ####
- Zeitspanne der Erinnerung korrigiert.

#### 1.3.2 ####
- Erinnerungen für Google korrigiert.
- Hinweise beim Einstellungstest für schreibgeschützte Ressourcen verständlicher formuliert. Der Synchronisationsmodus wird entsprechend gesetzt.

#### 1.3.1 ####
- Es wird verhindert, dass ein SynchronizationWorker mehrfach gleichzeitig läuft.
- Zuordnung der Priorität für Aufgaben korrigiert.
- Erste Implementierung wiederkehrender Aufgaben.

#### 1.3.0 ####
- Unterstützung für die automatische Erkennung von CalDAV-URLs hinzugefügt.
- Workaround: Da DDay.iCal Ereignisse mit unsortierten TimeZoneComponents nicht parsen kann, werden diese vorher sortiert.

#### 1.2.2 ####
- Fehler in InitialEventEntityMatcher behoben, durch den Ereignisse dupliziert wurden, wenn ein Profil gelöscht und neu angelegt wurde.
- UriFormatExceptions bei Teilnehmer- und Organisatorwerten aus CalDAV werden abgefangen.
- Bei Protokollfehlern enthält die Ausnahme nun die Antwort des Servers.

#### 1.2.1 ####
- Problem mit Weiterleitungen im HttpClient behoben, das die Zimbra-Integration betraf.

#### 1.2.0 ####
- Option hinzugefügt, um eine neue Version zu ignorieren und auf das nächste Update zu warten.
- Workaround für Group-Office hinzugefügt, der leere VALARMs toleriert.
- SynchronizeNowButton wird während der Synchronisation deaktiviert.
- TestConnectionButton wird während eines laufenden Tests deaktiviert.
- Ressourcen von Webnachrichten werden richtig freigegeben.

#### 1.1.0 ####
- Unterstützung für Google OAuth.
- Alle Webzugriffe laufen im Hintergrund.

#### 1.0.4 ####
- TimeRange-Filter für Ereignisse korrigiert.

#### 1.0.3 ####
- Prüfung auf neuere Versionen hinzugefügt (Ticket #61).

#### 1.0.2 ####
- Fehlerbehebung: Die UID bleibt beim Aktualisieren eines Ereignisses erhalten.

#### 0.99.16 ####
- Der Zeitfilter ist nun optional.

#### 0.99.15 ####
- Optionen in der app.config implementiert, um die Prüfung von SSL/TLS-Zertifikaten zu deaktivieren und SSL3/TLS12 ein- oder auszuschalten.

#### 0.99.14 ####
- BYSETPOS wird auch für andere Fälle aus Outlook verwendet. Das korrigiert den ersten/zweiten/... Wochentag oder Wochenendtag im Monat.

#### 0.99.13 ####
- BYSETPOS -1 wird verwendet, um monatliche/jährliche Wiederholungen am letzten (Arbeits-)Tag aus Outlook zu korrigieren.
- UserAgent-Header zu Anfragen hinzugefügt (z. B. für Baïkal erforderlich).

#### 0.99.12 ####
- Falsche Zuordnung behoben, wenn das Hauptereignis nicht das erste Ereignis in der CalDAV-Ressource ist.
- Problem mit der Protokollierung behoben.
- Wiederholung am letzten Wochentag im Monat aus Outlook korrigiert.

#### 0.99.10 ####
- Das ETag wird vom Server abgerufen, wenn es in der Antwort auf eine Aktualisierung fehlt.
- CalDavWebClient aus CalDavDataAccess ausgelagert.

#### 0.99.9 ####
- Ordner werden in OptionDialog wieder freigegeben.
- Nach jedem Synchronisationslauf wird der GarbageCollector aufgerufen, um Probleme mit Wiederholungsausnahmen zu vermeiden.

#### 0.99.8 ####
- Einige Timeout-Probleme mit CalDAV behoben. WebRequests werden richtig freigegeben.

#### 0.99.7 ####
- Es wird geprüft, ob die Adresse des Organisators leer ist, um eine COM-Ausnahme in GetMailUrl zu vermeiden.
- Berechnung der EXDATEs für verschobene Wiederholungsausnahmen korrigiert.

#### 0.99.6 ####
- 404-Antworten für leere CalDAV-Repositories von Synology werden abgefangen.
- Allgemeine Überarbeitung des Codes.

#### 0.99.4 ####
- Outlook-Ordner werden nach der Verwendung freigegeben.
- Weitere Korrekturen für Wiederholungsausnahmen:
- Liefert Outlook eine geänderte und eine gelöschte Ausnahme mit demselben Originaldatum, wird die gelöschte Ausnahme verworfen.
- Terminausnahmen werden beim Verschieben nicht mehr übersprungen.
- Reihenfolge bei der Verarbeitung von ExceptionDates und RecurrenceIDs getauscht.
- Protokollierte Fehlermeldung verständlicher formuliert.
- Es wird geprüft, ob eine neue Ausnahme im Ziel bereits vorhanden ist.

#### 0.99.3 ####
- Zeitzonendefinition korrigiert.

#### 0.99.2 ####
- Zeitzonenprobleme bei der Synchronisation wiederkehrender Ereignisse von Outlook nach CalDAV behoben.
- Neue CalDAV-Ereignisse enthalten nun Informationen zur lokalen Zeitzone.
- Beginn und Ende von CalDAV-Ereignissen werden in lokaler Zeitzone statt in UTC gesetzt.
- Wiederkehrende Ereignisse korrigiert, die über eine Zeitumstellung hinweggehen.
- Berechnung der EXDATEs für Wiederholungsausnahmen korrigiert.
- Datumsberechnung für GetOccurrence korrigiert.
- BYSETPOS wird bei monatlichen und jährlichen Wiederholungsregeln beachtet.

#### 0.99.1 ####
- Validierung der Kalender-URL im Optionsdialog verbessert.

#### 0.99 ####
- Korrekturen für Google.

#### 0.98 ####
- SCHEDULE-AGENT=CLIENT für den Organisator hinzugefügt, damit Einladungen in SOGo nicht doppelt gesendet werden, siehe Ticket #45.

#### 0.97.8 ####
- Debug-Protokollierung für CalDAV-Anfragen hinzugefügt.

#### 0.97.7 ####
- Weitere Korrekturen für Exchange-E-Mail-Adressen von Teilnehmern und bessere Protokollierung.
- COM-Ausnahme bei nicht gefundenen Wiederholungsausnahmen wird abgefangen.

#### 0.97.6 ####
- Weitere Korrekturen für GetMailUrl.
- Behandlung von WebExceptions verbessert.

#### 0.97.5 ####
- Korrekturen für GetMailUrl für Exchange und GAL.
- WebException-Ausnahmen behoben.
- Der Antwort-Header "location" darf einen relativen URI enthalten.

#### 0.97.3 ####
- Intervall für jährliche Wiederholungsregeln korrigiert.

#### 0.97.2 ####
- Synchronisationskontext wird hinzugefügt, falls er fehlt.
- Aufgabensynchronisation korrigiert, wenn Beginn und Fälligkeit gleich sind.

#### 0.97.1 ####
- Standardwerte der Synchronisationszeiträume im Optionsdialog getauscht.
- Ausnahmen werden abgefangen, wenn die Eigenschaft PR_SMTP_ADDRESS nicht verfügbar ist.
- MeetingStatus wird auf NonMeeting gesetzt, wenn es nur den eigenen Organisator und keine Teilnehmer gibt.

#### 0.97 ####
- Erste Unterstützung für das Synchronisieren von Aufgaben (Alpha).
- CalDAV-Anfragen laufen asynchron, sodass Outlook während des Abrufs bedienbar bleibt.
- Einige Korrekturen bei Wiederholungen.
- Anzeige des Gesamtfortschritts verbessert.

#### 0.96 ####
- Korrekturen für Google.

#### 0.95.1 ####
- Ermittlung der SMTP-Adresse für Exchange-Benutzer korrigiert.

#### 0.95 ####
- Weiterleitungen mit Statuscode 301 und 302 implementiert, um Zimbra zu unterstützen.
- Validierung der Optionen hinzugefügt.

#### 0.94 ####
- Ausnahme bei der ersten Zuordnung behoben, wenn Betreff oder Zusammenfassung des Ereignisses null ist.

## Benutzerdokumentation ##

Nach der Installation des Plugins wird in Outlook ein neues Menüband mit dem Namen 'Caldav Synchronizer' mit 6 Menüelementen hinzugefügt.
- Jetzt synchronisieren
- Synchronisationsprofile
- Allgemeine Optionen
- Über
- Berichte
- Status

Zur Erleichterung der Zugänglichkeit unterstützt das Menüband auch Tastentipps, die über die ALT-Taste gefolgt von CDS und SN, SP, GO, AB, RE bzw. ST für die 6 Elemente verfügbar sind.

Verwenden Sie das Dialogfeld "Synchronisationsprofile", um verschiedene Synchronisationsprofile zu konfigurieren. Jedes Profil ist für die Synchronisierung eines Outlook-Kalender-/Aufgaben- oder Kontaktordners mit einem Remoteordner eines CalDAV-/CardDAV-Servers verantwortlich.

Ab Version 2.15.0 sind die erweiterten Konfigurationseinstellungen standardmäßig ausgeblendet. Sie können sie aktivieren, indem Sie auf *Erweiterte Einstellungen anzeigen* klicken, und sie wieder deaktivieren, indem Sie auf *Erweiterte Einstellungen ausblenden* klicken. Das Standardverhalten kann auch als allgemeine Option konfiguriert werden, siehe unten.

Die Symbolleiste im linken oberen Teil bietet die folgenden Optionen:

- **Neues Profil hinzufügen** fügt ein neues leeres Profil hinzu
- **Mehrere Profile hinzufügen** Massenprofilerstellung, um mehrere Profile gleichzeitig hinzuzufügen und den Ordner für jede erkannte Serverressource (Kalender, Adressbuch und Aufgabe) auszuwählen.
- **Ausgewähltes Profil löschen** löscht das aktuelle Profil
- **Ausgewähltes Profil kopieren** kopiert das aktuelle Profil in ein neues
- **Ausgewähltes Profil nach oben verschieben** Reihenfolge in der Baumansicht ändern *(nur in den erweiterten Einstellungen)*
- **Ausgewähltes Profil nach unten verschieben** Reihenfolge in der Baumansicht ändern *(nur in den erweiterten Einstellungen)*
- **Datenverzeichnis des ausgewählten Profils öffnen** Verzeichnis mit zwischengespeicherter Beziehungsdatei zum Debuggen im Explorer anzeigen *(nur in den erweiterten Einstellungen)*
- **Cache löschen** Den Sync-Cache löschen und mit dem nächsten Sync-Lauf eine neue Anfangssynchronisierung starten.
- **Alle Knoten erweitern** Alle Knoten in der Strukturansicht erweitern, standardmäßig aktiviert, können aber in den allgemeinen Optionen *geändert werden (nur in den erweiterten Einstellungen)*
- **Alle Knoten ausblenden** Alle Knoten in der Baumansicht *ausblenden (nur in den erweiterten Einstellungen)*
- **Profile in Datei exportieren** und
- **Profile aus Datei importieren** Siehe Profilimport / -export

Beim Hinzufügen eines neuen Profils können Sie zwischen einem generischen CalDAV-/ CardDAV-, einem Google-Profil zur Vereinfachung der Google-Profilerstellung und vordefinierten CalDAV-/CardDAV-Profilen für iCloud Calendar und Kontakte, SOGo, Fruux, Posteo, Yandex, GMX, Sarenet, Sehenswürdigkeiten, Cosy Cloud, Nextcloud, mailbox.org, Open-Xchange, EasyProject, Web.de, SmarterMail, Mail.de, Kolab, Swisscom-Adressbücher, EGroupware und FastMail auwählen, bei denen bereits die DAV-URL für die automatische Erkennung eingetragen ist.

Die folgenden Eigenschaften müssen für ein neues generisches Profil festgelegt werden:

- *Profilname*: Ein beliebiger Name für das Profil, der in der Baumansicht angezeigt wird.
- *Outlook-Einstellungen*:
- **Outlook-Ordner:** Outlook-Ordner, der für die Synchronisierung verwendet werden soll. Sie können einen Kalender, einen Kontakt oder einen Aufgabenordner auswählen. Je nach Ordnertyp muss der entsprechende Serverressourcentyp in den Servereinstellungen verwendet werden.
- **Elemente sofort nach Änderung synchronisieren** Einen Teil-Synchronisationslauf sofort nach dem Erstellen, Ändern oder Löschen eines Elements in Outlook auslösen (mit einer Verzögerung von 10 Sekunden).
- *Server Einstellungen*:
- **DAV-URL:** URL des entfernten CalDAV- oder CardDAV-Servers. Sie sollten hier aus Sicherheitsgründen eine HTTPS-Verbindung verwenden! Die URL muss mit einem **/** enden, z. **https://myserver.com/**
- Wenn Sie nur über ein selbstsigniertes Zertifikat verfügen, fügen Sie das selbstsignierte Zertifikat den vertrauenswürdigen Stammzertifizierungsstellen des lokalen Computers hinzu. Sie können das Zertifikat importieren, indem Sie die MMC als Administrator ausführen. Wenn dies fehlschlägt, siehe Abschnitt *'Erweiterte Optionen'*
- **Benutzername:** Benutzername, um eine Verbindung zum CalDAV-Server herzustellen
- **Passwort:** Passwort für die Verbindung. Das Passwort wird verschlüsselt in der Konfigurationsdatei der Option gespeichert.
- **IMAP / POP3-Kontokennwort verwenden** Anstelle des Kennworts können Sie das IMAP / Pop3-Kennwort aus dem Outlook-Konto verwenden, das dem Ordner zugeordnet ist. Das Kennwort wird aus dem Windows-Registrierungseintrag des Outlook-Profils abgerufen. *(nur in erweiterten Einstellungen)*
- **WebDAV-Synchronisierung verwenden** WebDAV-Sync ist eine Protokollerweiterung, die in RFC 6578 definiert ist und nicht von allen Servern unterstützt wird. Test- oder Discovery-Einstellungen prüfen, ob dies unterstützt wird. Diese Option kann die Erkennung von Serveränderungen erheblich beschleunigen, schließt jedoch die Verwendung des Zeitbereichsfilters aus. *(nur in erweiterten Einstellungen)*
- **E-Mail-Adresse:** E-Mail-Adresse des Kalenderbesitzers, die als Remote-Identität für den CalDAV-Server verwendet wird, zur Identifizierung des tatsächlichen Organisators von Meetings und als Organisator anstelle der Outlook-Identität, wenn die Planungsoption *Für Serveridentität handelt* aktiviert ist. Falls verfügbar, wird die E-Mail-Adresse während der *Test- oder Erkennungseinstellungen* automatisch erkannt. Wenn die DAV-URL leer ist, kann die E-Mail-Adresse auch für die automatische Erkennung über DNS-Lookups verwendet werden, siehe Abschnitt Automatische Erkennung.
- **DAV-Ressource erstellen** Sie können Server-DAV-Ressourcen (Kalender oder Adressbücher) hinzufügen. Sie können den Anzeigenamen der Ressource konfigurieren und festlegen, ob die URL mit einer zufälligen Zeichenfolge oder dem Anzeigenamen erstellt werden soll. Bei Kalendern können Sie auch die Serverkalenderfarbe ändern. *(nur in erweiterten Einstellungen)*

- *Sync-Einstellungen*:
	- Synchronisationseinstellungen
- **Outlook -> Server (Replikat):** Alles von Outlook zum Server synchronisieren (one way).
- **Outlook <- Server (Replikat):** Alles vom Server nach Outlook synchronisieren (one way).
- **Outlook -> Server (Merge):** Synchronisiert alles von Outlook auf den Server, ändert jedoch keine auf dem Server erstellten Ereignisse.
- **Outlook <- Server (Merge):** Synchronisiert alles vom Server mit Outlook, ändert jedoch keine in Outlook erstellten Ereignisse.
- **Outlook <-> Server (bidirektional):** Bidirektionale Synchronisierung zwischen Outlook und dem Server mit einer der folgenden Konfliktlösungen.
- Konfliktlösung (wird nur im bidirektionalen Synchronisationsmodus verwendet und ist nur in den *erweiterten Einstellungen verfügbar*)
- **Outlook gewinnt:** Wenn seit dem letzten Snyc ein Ereignis in Outlook und auf dem Server geändert wurde, wird die Outlook-Version verwendet. Wenn ein Ereignis in Outlook geändert und seit dem letzten Snyc auf dem Server gelöscht wurde, wird auch die Outlook-Version verwendet. Wenn ein Ereignis in Outlook gelöscht und auf dem Server geändert wird, wird es auch auf dem Server gelöscht.
- **Server gewinnt:** Wenn seit dem letzten Snyc ein Ereignis in Outlook und auf dem Server geändert wurde, verwendet es die Serverversion. Wenn ein Ereignis in Outlook geändert und seit dem letzten Snyc auf dem Server gelöscht wird, wird es auch in Outlook gelöscht. Wenn ein Ereignis in Outlook gelöscht und auf dem Server geändert wird, wird es in Outlook neu erstellt.
- **Automatisch:** Wenn das Ereignis in Outlook und auf dem Server seit dem letzten Snyc geändert wurde, verwendet es die zuletzt aktualisierte Version. Wenn ein Ereignis in Outlook geändert und seit dem letzten Snyc auf dem Server gelöscht wird, wird es auch in Outlook gelöscht. Wenn ein Ereignis in Outlook gelöscht und auf dem Server geändert wird, wird es auch auf dem Server gelöscht.
- **Synchronisationsintervall (Minuten):** Wählen Sie das Synchronisationsintervall in Minuten aus. Wenn Sie die Option "Nur manuell" auswählen, wird keine automatische Synchronisierung durchgeführt. Sie können jedoch den Menüpunkt "Jetzt synchronisieren" verwenden
- **Synchronisation in Abschnitten** und durchführen
- **Chunk-Größe** Durchführen der CalDAV- / CardDAV-Synchronisierung in Chunks mit konfigurierbarer Chunk-Größe, um OutOfMemoryEceptions zu vermeiden, die standardmäßig aktiviert sind, da der Speicherverbrauch bei großen Ressourcen geringer ist. *(nur in erweiterten Einstellungen)*
- **Verwenden Sie den Zeitbereichsfilter** und
- **Synchronisationszeit vergangene (Tage)** und
- **Zukünftige Synchronisierungszeit (Tage)** *(nur in den erweiterten Einstellungen)* Aus Leistungsgründen ist es sinnvoll, nur eine bestimmte Zeitspanne eines großen Kalenders zu synchronisieren. Insbesondere vergangene Ereignisse sind normalerweise nicht erforderlich, um nach einer bestimmten Zeit zu synchronisieren. Beachten Sie jedoch, dass Outlook und Google sowie einige andere CalDAV-Server die Schnittmenge mit dem Zeitbereich für wiederkehrende Ereignisse unterschiedlich berechnen, was zu doppelten oder gelöschten Ereignissen führen kann. Es wird daher empfohlen, einen Zeitbereich auszuwählen, der größer als das größte Intervall Ihrer wiederkehrenden Ereignisse ist (z. B. 1 Jahr für Geburtstage). Sie können den Zeitbereichsfilter nicht zusammen mit der Synchronisierung der WebDAV-Sammlung verwenden.

- **Aktiviertes Kontrollkästchen in der Baumansicht** Wenn deaktiviert, wird das aktuelle Profil nicht mehr synchronisiert, ohne dass das Profil gelöscht werden muss.

Wenn Sie die Baumansicht des Profils erweitern, können Sie Netzwerk- und Proxyoptionen sowie Zuordnungskonfigurationsoptionen konfigurieren. *(nur in erweiterten Einstellungen)*

- **Netzwerk- und Proxy-Optionen**: Hier können Sie erweiterte Netzwerkoptionen und Proxy-Einstellungen konfigurieren.
- **Verbindung nach jeder Anforderung schließen** Verwenden Sie KeepAlive nicht für Server, die diese nicht unterstützen.
- **Präventive Authentifizierung verwenden** Senden des Authentication-Header mit jeder Anforderung, um 401-Antworten zu vermeiden und die Anforderung erneut zu senden. Deaktivieren Sie diese Option nur, wenn der Server Probleme mit der präemptiven Authentifizierung hat.
- **Standardauthentifizierung erzwingen** Legen Sie Standardauthentifizierungsheader fest, um Probleme mit der Aushandlung oder Digestauthentifizierung bei Servern wie OS X zu vermeiden. Dies wird nur empfohlen, wenn Sie eine sichere HTTPS-Verbindung verwenden. Andernfalls werden Passwörter im Klartext gesendet.
- **System Default Proxy verwenden** Proxy-Einstellungen aus Internet Explorer oder Konfigurationsdatei verwenden, verwendet Standardberechtigungsnachweise, falls für die NTLM-Authentifizierung verfügbar.
- **Verwenden der manuellen Proxy-Konfiguration.** Geben Sie die Proxy-URL als http://<Ihre-Proxy-Domäne>:<Ihr-Proxy-Port> und optional Benutzername und Kennwort für die Basisauthentifizierung an.
	
- **Zuordnungskonfiguration**: Hier können Sie konfigurieren, welche Eigenschaften synchronisiert werden sollen.
	- Bei Terminen können Sie auswählen, ob Sie Erinnerungen (nur kommende, alle oder keine) und den Beschreibungstext zuordnen möchten.
	- *Exportiere HTML-Beschreibung X-ALT-DESC konvertiert aus RTF-Body* Wenn diese Option aktiviert ist, konvertieren Sie den formatierten RTF-Body eines Outlook-Termins in HTML und exportieren Sie ihn als X-ALT-DESC-Eigenschaft. Die Konvertierung von RTF in HTML ist experimentell. Inline-Bilder und einige Formatierungseigenschaften können nicht konvertiert werden! Beachten Sie, dass einige Server wie Google Calendar dieses Attribut verwerfen!
	- *RTF-Body aus X-ALT-DESC-HTML-Beschreibung festlegen* Wenn aktiviert, konvertieren Sie die X-ALT-DESC-Beschreibung für die HTML-Eigenschaft in RTF und legen Sie den RTF-Body für Outlook-Termine fest. Die Konvertierung von HTML in RTF ist experimentell. Es können nicht alle HTML-Formatierungsoptionen konvertiert werden! Dies überschreibt auch den Klartext-Body!
	- *Zeitzoneneinstellungen* Siehe Abschnitt Zeitzonen-Mapping unten.
	- *Verwenden der GlobalAppointmentID für das UID-Attribut:* Verwenden Sie Outlook GlobalAppointmendID anstelle der zufälligen Guid für das UID-Attribut in neuen CalDAV-Ereignissen. Dadurch können doppelte Ereignisse von Einladungen vermieden werden.
	- In *Datenschutzeinstellungen* können Sie konfigurieren, ob private Outlook-Termine CLASS: CONFIDENTIAL und umgekehrt zugeordnet werden sollen. Dies kann beispielsweise für Owncloud nützlich sein, wenn Sie Ihren Kalender für andere Personen freigeben und deren Anfangs- und Enddatum Ihrer privaten Termine angezeigt werden. Sie können auch alle CLASS: PUBLIC-Ereignisse privaten Outlook-Terminen zuordnen. Für Google Kalender ist es nützlich, alle öffentlichen Outlook-Ereignisse der Standardsichtbarkeit anstelle von PUBLIC zuzuordnen.
	- In *Zeitplaneinstellungen* können Sie konfigurieren, ob Sie Teilnehmer und Organisator zuordnen möchten und ob Benachrichtigungen vom Server gesendet werden sollen. 
	- Verwenden Sie *Keine Terminbenachrichtigungen für SOGo-Server senden* und SCHEDULE-AGENT=CLIENT für andere Server, wenn Sie Einladungen aus Outlook senden und vermeiden wollen, dass der Server auch Einladungen sendet. Beachten Sie jedoch, dass nicht alle Server (z. B. Google) die SCHEDULE-AGENT=CLIENT-Einstellung unterstützen.
	- Verwenden Sie *Im Auftrag der Serveridentität handeln*, um die Serveridentität (E-Mail-Adresse in den Servereinstellungen des Synchronisierungsprofils) als Organisator neu erstellter Besprechungen und die Outlook-Identität festzulegen, die im Auftrag der SENT-BY-Eigenschaft agiert. Dies kann nützlich sein, wenn Outlook und Serveridentität nicht übereinstimmen, um Einladungen zu vermeiden, die von der falschen E-Mail gesendet werden, oder wenn Besprechungen in einem freigegebenen Kalender im Auftrag des Kalenderbesitzers erstellt werden.
	- In *Outlook-Einstellungen* können Sie auch eine Filterkategorie definieren, so dass mehrere CalDAV-Kalender über die definierte Kategorie in einen Outlook-Kalender synchronisiert werden können (siehe Kategorie Filter und Farbe unten).
	- *Bereinigen doppelter Ereignisse nach jedem Synchronisierungslauf:* Entfernt doppelte Outlook-Termine basierend auf Start-, End- und Betreff der Ereignisse nach jedem Synchronisierungslauf. Beachten Sie mögliche Performance-Probleme bei aktivierter Option.
	- Für Kontakte können Sie konfigurieren, ob Geburtstage zugeordnet werden sollen oder nicht. Wenn Geburtstage zugeordnet werden, erstellt Outlook für jeden Kontakt mit einem definierten Geburtstag außerdem einen wiederkehrenden Termin. Ähnlich können Sie konfigurieren, ob Jubiläen zugeordnet werden sollen oder nicht.
	- Sie können auch konfigurieren, ob Kontaktfotos zugeordnet werden sollen oder nicht. Das Zuordnen von Kontaktfotos von Outlook zum Server funktioniert in Outlook 2007 nicht. Sie können auch eine Option hinzufügen, um das Kontaktfoto in Outlook nicht zu überschreiben, wenn es auf dem Server geändert wird. Dies kann beispielsweise passieren, wenn andere mobile Clients die Auflösung reduzieren.
	- Überschreibt FileAs in Outlook nicht, verwendet die Outlook-Einstellungen für FileAs und überschreibt die Kontakt-FileAs nicht mit dem FN vom Server.
	- Das importierte Telefonnummernformat wird korrigiert und fügt der Ortskennzahl der Telefonnummern runde Klammern hinzu, sodass Outlook korrekte Telefonnummerndetails mit Länder- und Ortskennzahl anzeigen kann, z.B. +1 23 45678 wird auf +1 (23) 45678 abgebildet.
	- Ordnet OutlookEmailAddress1 auf WORK anstelle von HOME zu. Aktivieren Sie diese Option, wenn Sie die Reihenfolge der E-Mail-Adresszuordnung ändern müssen.
	- Schreibt IM-Adressen als IMPP-Attribute. Wenn aktiviert, wird IMPP anstelle von X-AIM, X-ICQ, X-JABBER usw. zum Schreiben von Instant Messenger-Adressen in vCards verwendet.
	- Standard-IM-Protokoll. Wählen Sie das Standardprotokoll für den IM-Servicetyp aus, das beim Schreiben von vCards aus Outlook in das Chat-Adressfeld eingefügt wird. Der Standardwert ist AIM.
	- Kartenverteilungslisten ermöglichen die Synchronisierung von Kontaktgruppen-/Verteilerlisten. Die DAV-Kontaktgruppenformate SOGo VLIST, vCards mit KIND:Gruppe oder iCloud-Gruppen sind verfügbar, siehe **Verteilerlisten** unten.
	- Für Aufgaben (nicht für Google-Aufgabenprofile) können Sie konfigurieren, ob Sie Erinnerungen (nur anstehende, alle oder keine) zuordnen möchten, die Priorität der Aufgabe, den Beschreibungstext und ob wiederkehrende Aufgaben synchronisiert werden sollen.
	- Sie können auch definieren, ob Aufgabenbeginn und Fälligkeitsdatum als Floating ohne Zeitzone zugeordnet werden sollen, um Probleme mit Aufgaben in verschiedenen Zeitzonen zu vermeiden.
	- Ähnlich wie Kalender können Sie auch eine Filterkategorie definieren, so dass mehrere CalDAV-Joblisten über die definierte Kategorie in einen Outlook-Aufgabenordner synchronisiert werden können.
	
### Zeitzoneneinstellungen ###

Outlook und Windows verwenden andere Zeitzonen als die meisten CalDAV-Server und anderen Clients. Beim Hinzufügen neuer Ereignisse auf dem Server haben Sie verschiedene Möglichkeiten, wie die Zeitzone des neu erstellten VEVENT generiert wird. In der Standardeinstellung werden die Standard-Windows-Zeitzone von Outlook (z. B. Westeuropa-Standardzeit) oder die ausgewählten Zeitzonen für den Beginn und das Ende des Termins verwendet. Da einige Server Probleme mit diesen Zeitzonen-Definitionen haben, können Sie dieses Verhalten in der Ereigniszuordnungskonfiguration mit den folgenden Optionen ändern:

- *Erstelle Ereignisse auf dem Server in UTC* Verwendet UTC anstelle von Outlook Appointment Timezone zum Erstellen von Ereignissen auf dem CalDAV-Server. Nicht für die allgemeine Verwendung empfohlen, da Wiederholungsausnahmen über DST-Änderungen nicht zugeordnet werden können und Termine mit unterschiedlichen Start- und Endzeitzonen nicht dargestellt werden können.
- *Erstelle Ereignisse auf dem Server in heruntergeladenen IANA-Zeitzonen* Verwendet Iana anstelle von Windows-Zeitzonen zum Erstellen von Ereignissen auf dem CalDAV-Server. Wird für Server benötigt, die keine Standard-Windows-Zeitzonen wie beispielsweise GMX akzeptieren. Zeitzonen-Definitionen werden von heruntergeladen von [http://tzurl.org.](http://tzurl.org).
- *Verwende die IANA-Zeitzone* Verwendet diese IANA-Zeitzone für die Standardzeitzone von Outlook / Windows. Manuell ausgewählte andere Zeitzonen in Outlook-Terminen werden der ersten entsprechenden IANA-Zeitzone zugeordnet.
- *Vollständige IANA-Zone mit historischen Daten einschließen* Verwendet die vollständige Definition der IANA-Zeitzone mit historischen Daten. Benötigt mehr Bandbreite und kann beim manuellen Import in Outlook inkompatibel sein.

### Verwalten von Meetings und Einladungen ###

Outlook kann nur Meeting-Antworten und Einladungen im Hauptkalenderordner nachverfolgen. Wenn Sie Besprechungen von Outlook aus planen, die mit dem CalDAV-Server synchronisiert werden, haben Sie zwei Möglichkeiten, doppelte Einladungsmails für alle Teilnehmer zu vermeiden. Erstens können Sie die Option *SCHEDULE-AGENT=CLIENT* (oder *Keine Terminbenachrichtigungen (von SOGo) senden* für SOGo-Server) aktivieren und nur die Besprechungseinladungen von Outlook senden, wenn der Server diese Option unterstützt. Zweitens können Sie diese Option deaktivieren und den Server die Besprechungen nach der Synchronisierung der Besprechung planen lassen. Anschließend müssen Sie die von Outlook gesendeten Einladungs-E-Mails deaktivieren. Dies ist möglich, indem Sie das Kontrollkästchen links neben dem Namen des Teilnehmers im Besprechungsplanungsdialogfeld deaktivieren. Wenn Sie Besprechungen auf den Server in Outlook synchronisieren, wird die Option *Nutze GlobalAppointmentID für UID-Attribut* empfohlen, um doppelte Ereignisse durch Einladungen zu vermeiden.

Wenn Sie Besprechungen in Outlook erstellen, können Sie auch *Achte auf die Namen der Serveridentität* verwenden, um die Serveridentität (E-Mail-Adresse in den Servereinstellungen des Synchronisierungsprofils) als Organisator festzulegen und die Outlook-Identität unter Berücksichtigung der SENT-BY-Eigenschaft festzulegen. Dies kann nützlich sein, wenn Outlook und Serveridentität nicht übereinstimmen, um Einladungen zu vermeiden, die von der falschen E-Mail gesendet werden oder wenn Besprechungen in einem freigegebenen Kalender im Auftrag des Kalenderbesitzers erstellt werden.

Der Antwortstatus aller Teilnehmer kann von Outlook mit dem Server synchronisiert werden. Aufgrund der Einschränkungen des Outlook-Objektmodells kann jedoch nur der Status der eigenen Outlook-Identität (sofern in den Teilnehmern enthalten) vom Server mit Outlook synchronisiert werden.

Wenn Sie Einladungen vom CalDAV-Server und per E-Mail in Ihrer INBOX empfangen, erstellt Outlook automatisch eine vorläufige Besprechung im Hauptkalenderordner (Dies kann mit der Outlook-Option "Besprechungsanfragen und Antworten auf Besprechungsanfragen und Abfragen automatisch bearbeiten" gesteuert werden).

Um Doppelbesprechungen zu vermeiden, wird die Option *Bereinigen doppelter Ereignisse nach jedem Synchronisierungslauf* in der Ereigniszuordnungskonfiguration empfohlen.

### Frei-/Gebucht-Lookups ###

Sie können Frei-/Gebucht-Lookups global in den Outlook-Optionen konfigurieren.
Wählen Sie Optionen/Kalender und dort Frei-/Gebucht-Informationen aus und verwenden Sie eine Frei-/Gebucht-URLs Ihres Servers mit einem Platzhalter wie%Name%, z. http://myserver/freebusy.php/%Name%
Dann wird jeder Teilnehmer in der Outlook-Planungsansicht mit dieser URL aufgelöst, um eine Frei-/Gebucht-Suche nach Ihrem Server durchzuführen.

### Planen von Einstellungen und Ressourcen ###

Wenn Ihr Server Ressourcen unterstützt (für SOGo siehe [http://wiki.sogo.nu/ResourceConfiguration](http://wiki.sogo.nu/ResourceConfiguration)), deaktivieren Sie "set SCHEDULE-AGENT=CLIENT" in der Zuordnungskonfiguration, damit der Server die Ressourceneinladungsmails verarbeiten kann, fügen Sie die Ressourcen-E-Mail-Adresse im Outlook-Termin als Teilnehmer hinzu und wählen Sie den Typ Ressource (Haussymbol).
 
### Kategoriefilter und Farbe ###

Wenn Sie mehrere CalDAV-Kalender oder -Tasklisten in einem Outlook-Ordner synchronisieren möchten, können Sie in der *Mapping-Konfiguration* eine Outlook-Kategorie für die Filterung konfigurieren. Sie können eine Kategorie aus der Dropdown-Liste aller verfügbaren Outlook-Kategorien auswählen oder einen neuen Kategorienamen eingeben.
Für alle Ereignisse/Aufgaben vom Server wird die definierte Kategorie in Outlook hinzugefügt. Wenn Sie eine Synchronisierung von Outlook auf den Server durchführen, werden nur Termine / Aufgaben mit dieser Kategorie berücksichtigt, die Filterkategorie wird jedoch entfernt. Der Kategoriename darf keine Kommas oder Semikolons enthalten!
Mit der Checkbox *Synchronisiere auch Termine ohne Kategorie* werden auch alle Termine/Aufgaben ohne Kategorie mit dem Server synchronisiert.
Mit der Checkbox unten können Sie alternativ den Filter negieren und alle Termine/Aufgaben außer dieser Kategorie synchronisieren. Bei Kalendern ist es auch möglich, die Farbe der Kategorie auszuwählen oder die Kalenderfarbe vom Server abzurufen und sie der nächstgelegenen unterstützten Outlook-Kategorienfarbe mit der Schaltfläche *Wähle Farbe* zuzuordnen. Mit *Setze DAV-Farbe* ist es auch möglich, die ausgewählte Kategoriefarbe wieder zu synchronisieren, um die Serverkalenderfarbe entsprechend einzustellen. Mit *Kategorie-Tastenkombination* können Sie die Tastenkombination der ausgewählten Kategorie definieren, um beim Erstellen von Terminen den Zugriff zu erleichtern.

Die experimentelle Zuordnung der ersten Kategoriefarbe des Termins auf das entsprechende COLOR-Attribut des Ereignisses ist auch mit der Option *Zuordnen der Ereignisfarbe zur Kategorie* verfügbar. Beim Zuordnen einer FARBE vom Server zu Outlook wird die erste übereinstimmende Outlook-Kategorie mit dieser Farbe verwendet. Die Zuordnung kann jedoch manuell in der Konfigurationsdatei options.xml geändert werden. Zusammen mit DAVdroid für Android [https://davdroid.bitfire.at](https://davdroid.bitfire.at) können Sie einzelne Ereignisfarben von Android nach Outlook zuordnen, aber nicht alle Kalender-Apps unterstützen dies oder können sogar abstürzen. Siehe auch [https://davdroid.bitfire.at/faq/entry/setting-event-colors-crash](https://davdroid.bitfire.at/faq/entry/setting-event-colors-crash/).

### Erinnerungen ###

In der Konfiguration der Ereignis- und Aufgabenzuordnung können Sie festlegen, ob Sie Erinnerungen (alle/nicht/nur bevorstehende Ereignisse) zuordnen möchten. Wenn Sie folgende Fehlermeldung erhalten, wenn Sie versuchen, Erinnerungen in Outlook festzulegen
> Die Erinnerung wird nicht angezeigt, da sich das Element in einem Ordner befindet, der keine Erinnerungen unterstützt.

Sie können versuchen, die Outlook-Optionen wie in [http://answers.microsoft.com/en-us/office/forum/office_2016-outlook/outlook-2016-calendar-reminders/8f40bcdd-e3fc-4f29-acaf-544f48d63992](http://answers.microsoft.com/en-us/office/forum/office_2016-outlook/outlook-2016-calendar-reminders/8f40bcdd-e3fc-4f29-acaf-544f48d63992) beschrieben zu ändern oder probieren Sie folgendes aus, das von #Todo18 berichtet wurde.

1. Erstellen Sie in Outlook über das Menü Datei, Info, Kontoeinstellungen einen neuen Speicherordner. Auf der Registerkarte Datendateien können Sie eine neue (.pst-)Datendatei hinzufügen. Nachdem die Datei hinzugefügt wurde, legen Sie sie als Standarddatei fest, und schließen Sie den Dialog.
2. Gehen Sie zum Kalenderfenster, klicken Sie mit der rechten Maustaste auf den Kalender, der Probleme bereitet, und wählen Sie Kalender verschieben. Wählen Sie im Dialogfeld die Datendatei aus, die Sie im ersten Schritt erstellt haben, und bestätigen Sie die Auswahl. Vergessen Sie nicht, den Speicherordner in den CalDav Synchronizer-Einstellungen zu aktualisieren!

### Benutzerdefinierte Eigenschaftszuordnung ###

Wenn Sie die Strukturansicht des Profils für Ereignisse und Aufgaben erweitern, können Sie die Zuordnung von benutzerdefinierten Eigenschaften konfigurieren.

- *Ordnen Sie alle benutzerdefinierten Eigenschaften von Outlook den X-CALDAVSYNCHRONIZER-Attributen zu* Wenn diese Option aktiviert ist, werden alle benutzerdefinierten Outlook-Texteigenschaften des Termins/Tasks den DAV-Attributen mit dem Präfix X-CALDAVSYNCHRONIZER- und umgekehrt zugeordnet.
- Sie können auch manuelle Zuordnungspaare aus benutzerdefinierten Outlook-Attributen und DAV-X-Attributen definieren. Dadurch wird die allgemeine Zuordnung aller benutzerdefinierten Outlook-Eigenschaften überschrieben, wenn beide aktiviert sind. Outlook-Eigenschaften, die nicht vorhanden sind, werden erstellt. DAV-Eigenschaften MÜSSEN mit X- beginnen. Nur benutzerdefinierte Outlook-Eigenschaften des Typs Text können zugeordnet werden.  

### Verteilerliste ###

Wenn diese Option in der Kontaktzuordnungskonfiguration aktiviert ist, können Sie jetzt auch Outlook-Verteilerlisten mit Ihren Serverkontaktgruppen synchronisieren. Da verschiedene Server unterschiedliche Formate zum Speichern von Kontaktgruppen verwenden, können Sie das verwendete DAV-Kontaktgruppenformat auswählen. Derzeit wird das VLIST-Format für SOGo-Server, vCards mit KIND:Gruppe- und iCloud-Gruppen unterstützt. Aktivieren Sie keine dieser Optionen, wenn Ihr Server dies nicht unterstützt!

Da Outlook-Verteilerlisten auch Listenmitglieder unterstützen, die nicht im Adressbuch enthalten sind, SOGo-VLISTs jedoch nicht, werden diese als benutzerdefinierte X-Attribute hinzugefügt. Mit dieser Problemumgehung werden diese Mitglieder nicht in SOGo angezeigt, gehen jedoch beim Synchronisieren mit Outlook nicht verloren.

Da vCard in Version 3.0 keine Kontaktgruppen unterstützt, verwenden wir X-ADDRESSBOOK-SERVER-Attribute für KIND und MEMBER für Kontaktgruppen und ordnen das Mitglied CN und EMAIL für vCards mit KIND:Gruppe oder die Member-UID für die icloud-Gruppen zu.

### Einstellungen für Google Kalender/Adressbücher/Aufgaben ###

Für Google können Sie das neue Google-Typenprofil verwenden, das die Einrichtung vereinfacht. Sie müssen nur die E-Mail-Adresse Ihres Google-Kontos eingeben. Beim Testen der Einstellungen werden Sie zu Ihrem Browser umgeleitet, um das Kennwort Ihres Google-Kontos einzugeben und über das sichere OAuth-Protokoll Zugriffsrechte für Ihren Google Kalender, Kontakte und Aufgaben für OutlookCalDavSynchronizer zu erteilen. Nach dieser automatischen Suche wird versucht, verfügbare Kalender-, Adressbuch- und Aufgabenressourcen zu finden. 

Sie können steuern, welche Kalender über CalDAV verfügbar sind und in den Kalendereinstellungen automatisch erkannt werden, siehe [https://calendar.google.com/calendar/syncselect](https://calendar.google.com/calendar/syncselect)

Aktivieren Sie für Kontakte das Kontrollkästchen **Google native API verwenden**. Dies verbessert die Leistung und andere Zuordnungsprobleme, da die Google Contacts-API mehr Funktionen als die generische CardDAV-API unterstützt. Im Vergleich zu CardDAV wird Folgendes hinzugefügt:

- Unterstützung für Google-Kontaktgruppen, die mit Outlook-Kategorien synchronisiert werden.
- Mapping für Jubiläum, Verwandte (Ehepartner, Kind usw.) und IMs für Google-Kontakte hinzugefügt (Beitrag von Florian Saller, vielen Dank!).

Beim Umschalten zwischen der nativen API und CardDAV wird der Synchronisierungscache gelöscht und beim nächsten Synchronisierungslauf wird eine vollständige anfängliche Synchronisierung durchgeführt.

Für Aufgaben können Sie die Jobliste auswählen, die Sie mit einem Outlook-Aufgabenordner synchronisieren möchten. Die ID der Aufgabenliste wird in der erkannten URL angezeigt. Mit der Schaltfläche "Url bearbeiten" können Sie die Url noch manuell ändern, z. Wenn Sie einen freigegebenen Google-Kalender mit einem anderen Konto synchronisieren möchten.

Wenn Sie bei unzureichendem Zugriff einen Fehler erhalten, müssen Sie das Token aktualisieren, indem Sie das vorherige Token in `C:\Users\<your Username>\AppData\Roaming\Google.Apis.Auth` löschen.

### GMX-Kalendereinstellungen ###

Für GMX-Kalender verwenden Sie den GMX-Kalender-Kontotyp, der die automatische Ermittlungs-DAV-URL `https://caldav.gmx.net` festlegt. Da GMX das Erstellen von Ereignissen mit den Windows-Zeitzonen-IDs nicht zulässt, ist für das GMX-Konto das Kontrollkästchen `Ereignisse auf Server mit heruntergeladenen IANA-Zeitzonen erstellen` in Zuordnungskonfiguration standardmäßig aktiviert, um Fehler beim Erstellen von Ereignissen und beim Synchronisieren von Outlook nach GMX zu vermeiden.

Verwenden Sie für das GMX-Adressbuch die DAV-URL `https://carddav.gmx.net`

### Synology-NAS-Einstellungen ###

Bei den Testeinstellungen für Ihr Synology NAS-Profil können Sie die Warnung ignorieren "Die angegebene URL unterstützt keine Kalenderabfragen. Einige Funktionen wie der Zeitbereichsfilter funktionieren möglicherweise nicht!".Ein Benutzer meldete jedoch, dass die Einstellung "Verzeichnis durchsuchen deaktivieren" **für den Kalenderordner nicht aktiviert werden darf**, damit der Kalenderordner ordnungsgemäß synchronisiert werden kann.

Für Synology NAS mit SSL-Support nutzen Sie Port 5006 und die folgenden Einstellungen auf ihrem NAS:
In Synology DSM Navigieren Sie zu Systemsteuerung > Terminal & SNMP
Wählen Sie SSH aktivieren
Gehen Sie zu Erweiterte Einstellungen und setzen Sie es auf Hoch.
Nun wird es auf Port 5006 mit https funktionieren.

### iCloud-Einstellungen ###

Apple hat kürzlich (Juni 2017) seine Sicherheitsrichtlinie geändert. Sie müssen die Zwei-Faktor-Authentifizierung und ein app-spezifisches Kennwort für CalDavSynchronizer aktivieren, siehe [https://support.apple.com/en-us/HT204397](https://support.apple.com/en-us/HT204397).

Wählen Sie zum Synchronisieren von iCloud Calendar den vorkonfigurierten Profiltyp des iCloud Calendar aus, der die folgende CalDAV-URL verwendet

    https://caldav.icloud.com

Nur als Fallback, wenn die automatische Erkennung fehlschlägt, können Sie das folgende Verfahren verwenden.
Um die richtige DAV-URL für iCloud zu finden, benötigen Sie einige Informationen von MacOS, mit dem Sie mit Ihrem Kalender verbunden sind.

Mit Textedit öffnen: `~/Library/Calendars/*.caldav/Info.plist` 
(Es befindet sich in der verborgenen Benutzerbibliothek)

Überprüfen Sie den iCloud-Pfad: PrincipalURL 
    `<string>https://p**-caldav.icloud.com/*********/principal/</string>`

Prüfen Sie: DefaultCalendarPath 
    `<string>/*********/calendars/********-****-****-****-************</string>`

Dann erhalten Sie die DAV-URL des Kalenders:
    `https://p**-caldav.icloud.com/*********/calendars/********-****-****-****-************/`

Wählen Sie zum Synchronisieren von iCloud-Kontakten den vorkonfigurierten Profiltyp für iCloud-Kontakte aus, der die folgende CardDAV-URL verwendet

    https://contacts.icloud.com
und drücken Sie '*Testen oder entdecken Sie die Einstellungen*' für die automatische Erkennung. Die endgültige URL sollte folgendermaßen aussehen
    
    https://contacts.icloud.com:443/<YOUR UNIQUE Apple USER_ID>/carddavhome/card/

Es gibt PHP-Dateien, die Ihre Apple-USER_ID ermitteln, siehe

    https://icloud.niftyside.com/

    https://github.com/muhlba91/icloud

### One.com-Einstellungen ###

Der caldav-Server von one.com hat Probleme mit der Escape-Funktion. Wenn also Ihre Kalender-URL in etwa so aussieht

    https://caldav.one.com/calendars/users/USERNAME@DOMAIN.COM/calendar/
Verwenden Sie die URL

    https://caldav.one.com/calendars/users/USERNAME%40DOMAIN.COM/calendar/

### Autodiscovery ###

Wenn Sie ein IMAP-/POP3-Konto mit denselben Servereinstellungen (Benutzername, E-Mail-Adresse) verwenden, können Sie *IMAP-/ POP3-Kontoeinstellungen abrufen* aufrufen, um diese Einstellungen zu ermitteln. Die DAV-URL wird über die DNS-Suche von der E-Mail-Adresse des Kontos oder der IMAP-/ POP3-/SMTP-Server-URL ermittelt, falls dies fehlschlägt. Zusammen mit dem Kontrollkästchen *IMAP-/POP3-Kontokennwort verwenden* können Sie die Servereinstellungen von Ihrem vorhandenen Konto aus vollständig automatisch konfigurieren.

Anstatt die genaue Kalender-/Adressbuch-URL zu verwenden, können Sie die Serveradresse oder die URL des Prinzipals verwenden und die Schaltfläche "Einstellungen testen oder ermitteln" im Optionsdialogfeld verwenden, um zu versuchen, verfügbare Kalender und Adressbücher auf dem Server automatisch zu erkennen. 

Wenn der Server Kalender-Proxy-Unterstützung bietet (Calendar-Proxy-Read-For, Calendar-Proxy-Write-For), siehe [https://github.com/apple/ccs-calendarserver/blob/master/doc/Extensions/caldav-proxy.txt](https://github.com/apple/ccs-calendarserver/blob/master/doc/Extensions/caldav-proxy.txt), kann der freigegebene Kalender auch entdeckt werden. Sie können dann im neuen Fenster einen der gefundenen Kalender oder Adressbücher auswählen.

Wenn Ihr Server über Weiterleitungen für bekannte URLs verfügt (`./well-known/caldav/` und `./well-known/carddav/`), müssen Sie nur den Servernamen eingeben (ohne Pfad). Wenn Ihre Domäne DNS SRV- und/oder TXT-Suchvorgänge konfiguriert hat, können Sie die DAV-URL auch leer lassen und anhand der eingegebenen E-Mail-Adresse oder des Benutzernamens über DNS-Suchvorgänge ermitteln. Beispiel:

    _carddavs._tcp 86400 IN SRV 10 20 443 dav.example.org.
    _caldavs._tcp 86400 IN SRV 10 20 443 dav.example.org.

### Proxy-Einstellungen ###
Sie können jetzt manuelle Proxy-Einstellungen im Dialogfeld *Netzwerk- und Proxy-Optionen* in jedem Profil festlegen. Um die Standard-Proxy-Einstellungen von Windows Internet Explorer zu überschreiben, können Sie auch Einstellungen in der App-Konfigurationsdatei angeben. Weitere Informationen finden Sie unter Konfigurationsoptionen.
Weitere Informationen finden Sie unter [https://msdn.microsoft.com/en-us/library/sa91de1e%28v=vs.110%29.aspx](https://msdn.microsoft.com/en-us/library/sa91de1e%28v=vs.110%29.aspx)

### Allgemeine Optionen und SSL-Einstellungen ###
Im Dialogfeld "Allgemeine Optionen" können Sie Einstellungen ändern, die für alle Synchronisationsprofile verwendet werden.

- *Allgemeine Einstellungen*
	- **Automatisch nach neueren Versionen suchen** Auf false setzen, um die Suche nach Updates zu deaktivieren.
	- **Überprüfen Sie die Internetverbindung vor dem Synchronisierungslauf** Prüft, ob eine Schnittstelle aktiv ist, und probiert zuerst die DNS-Abfrage an dns.msftncsi.com. Wenn dies fehlschlägt, versuchen Sie, vor jedem Synchronisierungslauf http://www.msftncsi.com/ncsi.txt mit dem konfigurierten Proxy herunterzuladen, um Fehlerberichte zu vermeiden, wenn das Netzwerk beispielsweise nach dem Ruhezustand nicht verfügbar ist. Deaktivieren Sie diese Option, wenn Sie sich in einem lokalen Netzwerk befinden, in dem DNS und diese URL blockiert sind.
	- **Fügen Sie benutzerdefinierte Nachrichtenklassen in den Outlook-Filter ein** Diese Option ist standardmäßig deaktiviert, wenn Sie über benutzerdefinierte Formulare mit anderen Nachrichtenklassen als dem Standard-IPM.Appointment/Contact/Task verfügen. Für eine bessere Leistung sollte der Windows-Suchdienst nicht deaktiviert werden, wenn diese Option aktiviert ist.
	- **Verwenden Sie schnelle Abfragen für Outlook-Ordner** Standardmäßig aktiviert, es werden beim Zugriff auf Outlook-Ordner schnelle GetTable-Abfragen verwendet. Deaktivieren Sie nur, wenn Sie Fehler in GetVersions erhalten. Wenn diese Option deaktiviert ist, muss jedes Element angefordert werden, was zu einer Leistungsverschlechterung führt!
	- **Synchronisation nach Outlook Senden/Empfangen und beim Start auslösen** Wenn diese Option aktiviert ist, wird eine manuelle Synchronisierung ausgelöst, nachdem das Senden/Empfangen von Outlook und der Start von Outlook abgeschlossen sind.
	- **Speichern Sie die Daten im Roaming-Ordner** Setzen Sie den Wert auf true, wenn Sie Status- und Profildaten im Verzeichnis AppData\Roaming\ für servergespeicherte Profile in einer AD-Domäne speichern müssen. Beim Ändern dieser Option ist ein Neustart von Outlook erforderlich.
- *UI-Einstellungen*
	- **Erweiterte Einstellungen als Standard anzeigen** Zeigt die erweiterten Einstellungen standardmäßig in Synchronisationsprofilen an, sofern aktiviert.
	- **Erweitern Sie alle Knoten in Synchronisationsprofilen** Diese Option ist standardmäßig aktiviert und erweitert alle Knoten in den Synchronisationsprofilen, um die Unteroptionen für die Netzwerkeinstellungen und die Mapping-Konfiguration anzuzeigen.
	- **Taskleistensymbol aktivieren** Standardmäßig aktiviert, Sie können das Taskleistensymbol in der Windows-Taskleiste deaktivieren, wenn Sie es nicht benötigen.
	- **Sync-Fortschrittsbalken anzeigen** und **Schwellenwert für die Sync-Fortschrittsleiste (Elemente)** Standardmäßig aktiviert, zeigen Sie eine Fortschrittsleiste an, wenn während eines Synchronisierungslaufs mehr als der Schwellenwert von Elementen geladen werden muss. Wenn diese Option deaktiviert ist, wird keine Fortschrittsleiste angezeigt. Beachten Sie jedoch, dass Outlook bei größeren Änderungen einfrieren kann, da einige Vorgänge im Outlook-Hauptthread ausgeführt werden müssen.
	- **Sprache** Wählen Sie die Sprache der Benutzeroberfläche. Beim Ändern dieser Option ist ein Neustart von Outlook erforderlich.
- *Server-Einstellungen*
	- **Akzeptieren Sie ungültige Zeichen in der Serverantwort** Wenn aktiviert, sind ungültige Zeichen in XML-Serverantworten zulässig. Ein typisches ungültiges Zeichen, das von einigen Servern gesendet wird, ist der Formfeed (0x0C).
	- **Aktivieren Sie useUnsafeHeaderParsing** Aktivieren Sie diese Option, wenn der Server ungültige http-Header sendet. Weitere Informationen finden Sie unter Häufige Netzwerkfehler. Wird beispielsweise für Yahoo- und cPanel-Horde-Server benötigt. Die allgemeine Option überschreibt die Einstellung in der Datei app.config.
	- **CalDav-Verbindungszeitlimit (secs)** Bei langsamen Serververbindungen können Sie den Timeout-Wert erhöhen (Standardeinstellung 90 Sekunden).
- *SSL/TLS-Einstellungen*
	- Wenn Sie Probleme mit SSL-/TLS und selbstsignierten Zertifikaten haben, können Sie die folgenden Einstellungen auf eigene Gefahr ändern. Die empfohlene Methode wäre, das selbst signierte Zertifikat den vertrauenswürdigen Stammzertifizierungsstellen des lokalen Computers hinzuzufügen. Sie können das Zertifikat importieren, indem Sie die MMC als Administrator ausführen.
	- **Zertifikatsüberprüfung deaktivieren** Setzen Sie diese Option auf "true", um die Validierung von SSL-/ ´TLS-Zertifikaten zu deaktivieren. Große Sicherheitsrisiken. Vorsicht!
	- **Aktiviere Client-Zertifikate** Wenn aktiviert, werden die verfügbaren Clientzertifikate aus dem Windows-Benutzerzertifikatspeicher automatisch bereitgestellt.
	- **Aktiviere Tls12** Auf false setzen, um TLS12 zu deaktivieren, nicht empfohlen .
	- **Aktiviere Ssl3** Setzen Sie diese Option auf true, um veraltetes SSLv3 zu aktivieren, ein großes Sicherheitsrisiko, mit Vorsicht verwenden!
- *Synchronisationsberichte*
	- Siehe **Berichte über Synchronisierungsläufe** unten. 
- *Allgemeine Protokollierung*
	- In der **Allgemeine Protokollierung**-Sektion können Sie die Protokolldatei anzeigen oder löschen und die Protokollebene festlegen. Mögliche Loglevel sind `INFO` und `DEBUG`.

### Profil-Import/Export ###

In der Symbolleiste der Synchronisationsprofile können Sie alle Profile in eine Datei exportieren und Profile aus einer zuvor exportierten Datei importieren. Beim Exportieren können Sie einen Dateinamen auswählen, die Erweiterung ist *.cdsp und alle Optionen werden im XML-Format in dieser Datei gespeichert. Beim Importieren der Datei werden vorhandene Profile mit den importierten zusammengeführt. Wenn der ausgewählte Outlook-Ordner für das Profil während des Imports nicht vorhanden ist, müssen Sie einen Ordner manuell auswählen, bevor Sie die Optionen speichern können. Diese Optionen werden nicht automatisch erstellt. Sie müssen auch wissen, dass gespeicherte Profilkennwörter auf anderen Konten oder Computern nicht funktionieren, da die Verschlüsselung vom aktuellen Benutzer abhängt. Sie können jedoch das Kontokennwort aus dem IMAP-/POP3-Konto verwenden, sofern verfügbar. Allgemeine Optionen werden nicht in dieser Datei gespeichert, sondern in der Registry unter `HKEY_CURRENT_USER\Software\CalDavSynchronizer`.

### Berichte über Synchronisierungsläufe ###

Sie können auch Synchronisationsberichte für alle Profile konfigurieren. Dies kann über allgemeine Optionen konfiguriert werden:

- **Log** Sie können wählen, ob Sie Berichte für erstellen möchten für *"Nur Synchronisierungsläufe mit Fehlern loggen"* or *"Nur Synchronisierungsläufe mit Fehlern oder Warnungen loggen"* or *"Alle Synchronisierungsläufe loggen"*.
- **Zeige sofort** Konfiguriert, ob die Sync-Berichte sofort nach einem Sync-Lauf mit Fehlern, Warnungen oder Fehlern angezeigt werden sollen oder nicht.
- **Berichte löschen, die älter als (Tage) sind** Löscht automatisch Berichte, die älter sind als die konfigurierten Tage.
- **EntityNamen loggen** Aktivieren Sie diese Option, um die Zusammenfassung des Ereignisses oder der Aufgabe oder den Namen des Kontakts anzuzeigen, um die Entität im Synchronisierungsbericht zu identifizieren.
- **Alle Entitäten protokollieren, auch ohne Warnungen oder Fehler** Aktivieren Sie diese Option, wenn ein vollständiger Bericht aller geänderten Entitäten benötigt wird.

Sie können Berichte manuell mit der Schaltfläche **Berichte** in der CalDav Synchronizer-Multifunktionsleiste anzeigen. Dort können Sie aus verfügbaren Berichten (angezeigt als Profilname mit Zeitstempel des Synchronisierungslaufs) auswählen und Informationen zu synchronisierten Elementen sowie zu Warnungen oder Fehlern anzeigen. Sie können Berichte auch löschen oder über das Kontextmenü zu einer ZIP-Datei hinzufügen. Wenn der letzte Synchronisierungslauf zu Fehlern führte, wird ein Warnsymbol in der Multifunktionsleiste angezeigt oder das Berichtsfenster wird geöffnet, sofern dies in den allgemeinen Optionen konfiguriert ist.

### Synchronisationsstatus und System TrayIcon mit Benachrichtigungen ###

Mit der Schaltfläche **Status** in der CalDav Synchronizer-Multifunktionsleiste oder per Doppelklick über TrayIcon können Sie auf den Status der aktiven Synchronisationsprofile zugreifen, wobei der letzte Synchronisierungslauf in Minuten zuvor angezeigt wurde und der Status OK, Fehler oder Warnung angezeigt wird. Wenn Sie auf den Profilnamen klicken, gelangen Sie zu den entsprechenden Synchronisationsprofileinstellungen. Wenn Sie auf das Statussymbol klicken, können Sie den entsprechenden Synchronisierungsbericht öffnen. Wenn bei einem Synchronisierungslauf Fehler oder Warnungen angezeigt werden, erhalten Sie eine Benachrichtigung von CalDav Synchronizer TrayIcon.

## Fehlerbehebung ##

Optionen und Statusinformationen werden normalerweise im folgenden Ordner gespeichert:

    C:\Users\<Your Username>\AppData\Local\CalDavSychronizer
Wenn Sie "Daten in Roaming-Ordner speichern" aktiviert haben, wird der Speicherort in den folgenden Ordner geändert:

    C:\Users\<Your Username>\AppData\Roaming\CalDavSychronizer

Es gibt eine `options_<Ihr Outlook-Profil>.xml`-Datei, in der die Optionen für jedes Outlook-Profil gespeichert werden. Für jedes Synchronisationsprofil gibt es einen Unterordner mit Statusinformationen, die nach der ersten Synchronisierung in einer Datei `relations.xml` gespeichert sind. Wenn Sie diesen Ordner löschen, wird eine neue Anfangssynchronisierung durchgeführt. Im Dialogfeld "Synchronisationsprofile" ist in jedem Profil ein Kontextmenü (rechte Maustaste) verfügbar, mit dem das Cache-Verzeichnis geöffnet und die Datei `relations.xml` gelesen werden kann.

Jeder Synchronisationsversuch wird in der `log.txt`-Datei protokolliert. Dort finden Sie Informationen zur Dauer der Synchronisierung und die Anzahl der hinzugefügten, gelöschten oder geänderten Ereignisse. Fehler und Ausnahmen werden ebenfalls protokolliert. Sie können die Protokolldatei in **Allgemeine Optionen** anzeigen und löschen. Dort können Sie auch den Log-Level von `INFO` in `DEBUG` ändern.

### Debugging und weitere Konfigurationsoptionen ###

Im Installationsverzeichnis (Die Standardeinstellung ist `'C:\Program Files (x86)\CalDavSynchronizer'`) finden Sie die App-Konfigurationsdatei

    CalDavSynchronizer.dll.config
In dieser XML-Datei können Sie Timeout-Parameter und Konfigurationsoptionen im Abschnitt `appSettings` konfigurieren. Nach dem Ändern der Parameter müssen Sie Outlook neu starten.

- **wpfRenderModeSoftwareOnly**: Deaktivieren Sie mit true die Hardwarebeschleunigung und verwenden Sie nur Software-Rendering. Nützlich bei Problemen mit WPF und dem Grafikkartentreiber.

Sie können auch die Standardeinstellungen für einige der allgemeinen Optionen wie CheckForNewVersions, StoreAppDatainRoamingFolder, IncludeCustomMessageClasses und SSL-/TLS-Optionen ändern. Diese Optionen sind für die Bereitstellung für alle Nutzer nützlich, da allgemeine Optionen pro Benutzer in der HKCU-Registrierungsstruktur gespeichert werden.

Im Abschnitt `system.net` können Sie Proxy-Einstellungen definieren, z. Verwendung von NTLM-Anmeldeinformationen

    <defaultProxy useDefaultCredentials="true">
    </defaultProxy>

In diesem Abschnitt können Sie auch UnsafeHeaderParsing zulassen, wenn der Server ungültige http-Header sendet.

    <system.net>
    	<settings>
    		<servicePointManager expect100Continue="false" />
    		<httpWebRequest useUnsafeHeaderParsing="true" />
    	</settings>
    </system.net>

Diese Einstellung kann ab Version 2.10.0 auch in den allgemeinen Optionen aktiviert werden.

Im Abschnitt `log4net` können Sie die Protokollebene für das Hauptprotokoll festlegen (jetzt auch in den allgemeinen Optionen möglich). Für den Caldav-Datenzugriff kann der Wert für die Ebene DEBUG oder INFO sein, z. B.:

	<root>
      <level value="DEBUG" />
      <appender-ref ref="MainLogAppender" />
    </root>
    
### Häufige Netzwerkfehler ###

- System.Net.Http.HttpRequestException: Der Antwortstatuscode gibt keinen Erfolg an: '401' ('Unauthorized').
	- Falscher Benutzername und/oder Passwort angegeben.
- System.Net.Http.HttpRequestException: Beim Senden der Anfrage ist ein Fehler aufgetreten. ---> System.Net.WebException: Die zugrunde liegende Verbindung wurde geschlossen: Eine Verbindung, von der erwartet wurde, dass sie am Leben bleibt, wurde vom Server geschlossen.
	- Der Server hat KeepAlive deaktiviert. Benutzen Sie *"Verbindung nach jeder Anfrage schließen"* in den **Netzwerk- und Proxy-Optionen**.
- System.Net.Http.HttpRequestException: Beim Senden der Anfrage ist ein Fehler aufgetreten. ---> System.Net.WebException: Der Server hat eine Protokollverletzung begangen. Section=ResponseStatusLine
	- Der Server sendet ungültige Header. Aktivieren Sie die allgemeine Option **Aktiviere useUnsafeHeaderParsing** oder die auskommentierte Option **useUnsafeHeaderparsing** in der App-Konfigurationsdatei, siehe **Debugging und weitere Konfigurationsoptionen** oben.
