### Offene Fragen

Was muss genau getestet werden? Microservices? REST? ...?\
Microservice nicht testen, REST nicht testen

Proxy notwendig?\
nein


**Login**\
Zusätzlicher Login python für externe (rolle Lizenznehmer in ldap) authentisierung gleich wie bei kunden über SPA\
Lizenznehmer können sich nur über python client einloggen nicht über SPA, Kunden nur über SPA nicht über Python Client.

**Dokumentation vom Code, wie ausführlich?**\
Code kommentiert sich selbst, nur übersicht über die services

---
### Beantwortete Fragen
**Return-Werte der REST-Schnittstellen als JSON-Response?**\
Ist uns überlassen.

**Müssen wir für die Microservices auch OpenAPI verwenden?**\
Nur OpenAPI Dokumentation der Schnittstellen wird benötigt, der Aufruf an sich kann mit fetch gemacht werden.

**Jeder kunde nur eine playlist oder mehrere?**\
Nur eine, später vielleicht als Ausbaustufe mehrere.

**Wo muss das JWT gespeichert werden?**\
So, wie wir es bisher haben, reicht es.

**Was passiert nach Ablauf des JWT?**\
Neu anmelden.

**Müssen REST-Schnittstellen getestet werden?**\
Nein, unser Python Test Client reicht.

**Brauchen wir Rollen Management im Backend? Wenn ja, wie genau umsetzen?**\
Eigentliche Steuerung ist im Frontend. Nur das anzeigen was die Rolle sehen darf. Im Backend muss eine Überprüfung passieren per session facade. Funktionalität muss angepasst werden je nach User Rolle. Abseits von der facade gibt es keine Überprüfung. 

**Hat jeder Mitarbeiter eine Rolle? Was wenn nicht?**\
Jeder User brauch mindestens eine Rolle wegen Sicherheitsgründen. User ohne Rollen dürfen nichts tun können (Außer suchen durchführen).

**Last Search Query wieder anzeigen wirklich notwendig?**\
Wenn es ein zu großer Aufwand ist nicht, ansonsten gerne gesehen.

**Password hash ohne salt ok?**\
Ist ok.

**Anonyme Auth ok?**\
Ebenfalls ok.

**Password "password" wirklich notwendig? Falls ja welche berechtigungen?**\
Definitiv notwendig. Master Passwort einbauen mit dem man alle Rollen hat.

**Repository Test wie umsetzen damit nicht auf Datenbank geschrieben wird? Mocken?**
Für Tests am besten mocken.

**Kundendatenbank Zugriff mittels JPA oder nur mit JDBC?**\
Empfehlung JDBC ist einfacher, Remote Interface für die Kundendatenbank erstellen

**Wie wird auf Server deployed bzw. wie kann lokal getestet werden?**\
Nicht viele Docker Kenntnisse, direkt auf VM aufsetzen. Es wird ausführbahre jar benötigt die dann automatisch gestartet wird.\
Optional Pipeline für Client einrichten welcher heruntergeladen werden kann.\
Da Interface und DTO bei Client und Server benötigt wird, bietet sich an eine shared pipeline an.

**Kann Swing anstatt JavaFX verwendet werden?**\
Swing darf verwendet werden, Oberfläche soll java basiert sein, alternative sei .jsp, auch awt kann verwendet werden. Keine direkte Vorgaben.

**Design inwiefern wichtig/benotet?**\
Wie es aussieht ist egal, es sollte benutzbar sein. Usability > Ausehen

**Genaue Aufgaben der unterschiedlichen Rollen?**\
Operator kann neue messages erstellen, ansonsten gleich. Rollen nur in Datenbank hinterlegt, keine administrative Benutzeroberfläche.

**Vorschlag für LDAP Server unter Linux?**\
Apache, wird jedoch erst in 2. Sprint benötigt.

**OpenAPI verwenden?**\
Ja, REST Schnittstellen Design/Aufbau wird noch im Detail im Unterricht besprochen.

**Welche Funktionen werden für die Rechnung benötigt? PDF,Email?**\
Die Rechnung muss nur erstellt werden in Sprint 1/2, diese muss nicht als PDF/Email exportiert werden können. Später einfach einen Menüpunkt in welchem alle Rechnungen nach Rechnungsnummer durchsucht werden können.

**Lagerbestand implementieren?**\
Produkte mit relevanten Mediums (CD,Vinyl) haben einen Lagerbestand. Falls dieser 0 dann sollte von Verkäufern eine Bestellung eingeleitet werden können. Hierbei wird später eine Message an Operator geschickt. Lagerbestand wird direkt über Datenbank 

**RMI Service tests?**\
Nein keine automatischen Tests notwendig, einfach lokal testen

**Macht es Sinn frontend functionality zu testen?**\
Nein.

**Ist es, vor dem Kauf, notwendig zu überprüfen ob die ausgewählte Anzahl noch im Lager ist?**\
Beim drücken auf den Buy Button muss nochmals überprüft werden ob die im Shopping Cart vorhandenen Produkte noch in der korrekten Stückzahl vorhanden sind. Wenn nicht Fehlermeldung anzeigen.

**Wann wird der Stock aktualisiert?**\
In dem Moment wenn auf Buy gedrückt wurde.

**Soll bei der Product-Overview berücksichtigt werden, ob die quantity höher sein darf als wie der Lagerbestand?**\
Ja.

**Braucht es einen Nachweis für Umtausch? (neue Rechnung) Oder einfach nur stock erhöhen?**\
Nein nicht direkt, bei der Rechnung vermerken wieviele und welche Artikel zurückgegeben wurden.

**Soll ein Umtausch auch über die Invoicesearch möglich sein (damit auch anonyme Invoices für den Umtausch genutzt werden können)? Oder reicht ein Umtausch über das Customerprofile?**\
Umtausch über Invoicesearch universell anwendbar, besser wie über Transaktionshistorie von Kunden. Dabei muss auf der Invoice vermerkt werden was zurückgegeben wurde.

**Müssen steuern bei der Rechnung extra aufgelistet werden?**\
Nein, Preise sind inkl. Steuern

**Müssen Benutzer in der Applikationsdatenbank abgespeichert werden? Oder genügt ldap?**\
Wenn die Rollen in ldap abgespeichert werden müssen diese nicht nochmals in der Applikation abgespeichert werden.

**Wie wird die aktuell eingeloggte Rolle gespeichert? Reicht es die Frontend Buttons auszublenden?**\
Nur Buttons ausblenden reicht nicht, Login wird über eine SessionFacade realisiert welche nach erfolgreichem einloggen erstellt wird.

**Login Implementation ok wenn die Funktion im aktuellen Sprint noch nicht weiter benötigt wird?**\
Ja.

**Wie Order handling? Muss ordered product auf die Rechnung?**\
Products können nur über die Product Overview Seite mit dem Order-Button bestellt werden. Auch wenn genügend es genügend Products gibt, können welche nachbestellt werden, unabhängig davon, ob man das Product in den Warenkorb legen möchte oder nicht. Nicht verfügbare Products können nicht zum Warenkorb hinzugefügt werden - es soll eine Fehlermeldung angezeigt.

**Haben Messages eine mindest/maximale Länge?**\
Nein, es gibt keine definierte Länge.

**Soll der Name des Message Publishers angezeigt werden?**\
Nein, muss nicht angezeigt werden.

**Wie lange sollen Messages gespeichert/angezeigt werden?**\
Der Message Producer kann die Zeit festlegen. Der Consumer sollte ebenfalls die Möglichkeit haben, über einen Button bestimmte Nachrichten entfernen zu können, damit sie beim nächsten Mal nicht mehr angezeigt werden.

**Wieviele Messages sollen angezeigt werden?**\
Alle, die sich momentan in der Queue befinden.

**Kann der Operator Topics erstellen/löschen?**\
Es muss nicht sein, dass man welche anlegen kann. Die Topics können von uns dynamisch zur Verfügung gestellt werden.

**Kann eine Message in mehrere Topics gepublished werden?**\
Kann prinzipiell so gemacht werden, ist kein großer Aufwand (z.B. über Checkboxes mehrere Topics auswählen)

**Müssen Session Facade und RMI Controller getestet werden?**\
Nein.