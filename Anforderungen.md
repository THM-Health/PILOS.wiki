# Muss-Kriterien
- [x] BBB Server erstellen, bearbeiten, löschen, deaktivieren, aktivieren
- [x] Nutzeranmeldung LDAP
- [ ] Nutzeranmeldung Email nach Einladung via Email. _Token nutzen, keine Email in DB speichern, da sonst DSGVO Problem. Die Speicherung der Email und des Namens nur vom Nutzer ausgehend. Auch der Versand ist evtl. schwierig, so aber auf der sichereren Seite_
- [x] Raum erstellen, bearbeiten, löschen
- [x] Raum Einstellungen Name, Begrüßungsnachricht, Max. Teilnehmer, Dauer, Zugangscode, Sicherheitstufe (Öffentlich, Intern, Geschlossen), Berechtigungen (vgl. Greenlight), Einschränkungen für BBB (Kamera, Mirko, etc.)
- [x] Raum über Button öffnen -> Meeting starten
- [x] Raum über Button beitreten -> Meeting beitreten, wenn noch nicht offen warten oder öffnen (je nach Berechtigungseinstellung)
- [x] Callback BBB API, wenn Raum beendet wurde
- [ ] Zwei-Faktor-Authentisierung
- [ ] Brute-Force-Protection
- [x] Rollen-Rechte-Konzept
- [x] Benutzerverwaltung

# Soll-Kriterien
- [x] Personalisierte Gast-Einladungslinks mit opt. festgelegtem Namen und Ablaufdatum für jeden Raum erstellbar, änderbar und löschbar, ignoriert die Sicherheitsstufe
- [x] Liste alle Räume mit Suchfunktion
- [x] Raum dauerhaft beitreten opt. mit Zugangscode, wenn Berechtigung das erlaubt
- [x] Dauerhafte Teilnehmer eines Raumes hinzufügen (vgl. Raum teilen) entfernen & Status ändern (Teilnehmer, Moderator)
- [x] Statistische Auswertung der Meetings
- [x] Upload von Vorlesungsunterlagen (PDF, PPT, etc.)
- [x] Berechtigung für Download der Vorlesungsunterlagen
- [x] Auswahl der Vorlesungsunterlagen, die vor öffnen des Raumes in das BBB Meeting geladen werden sollen
- [ ] Zeitpunkte (Uhrzeit und Wochentag) für Meetings

# Kann-Kriterien
- [ ] BBB Server neustarten, config. ändern
- [x] Upload Profilfoto
- [ ] Feedback nach jedem Meeting für Dozent und Technik
- [ ] Anzeige der vorraussichtlichen Auslastung für die BBB-Server (berechnet durch Teilnehmer und Räume zur gleichen Uhrzeit)
- [ ] Kalender als Übersicht, wann Veranstaltungen in den Räumen stattfinden
