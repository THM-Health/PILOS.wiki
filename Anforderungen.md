* MUSS BBB Server erstellen, bearbeiten, löschen, deaktivieren, aktivieren
* KANN BBB Server neustarten, config. ändern
* MUSS Nutzeranmeldung LDAP
* MUSS Nutzeranmeldung Email nach Einladung via Email. _Token nutzen, keine Email in DB speichern, da sonst DSGVO Problem. Die Speicherung der Email und des Namens nur vom Nutzer ausgehend. Auch der Versand ist evtl. schwierig, so aber auf der sichereren Seite_
* MUSS Raum erstellen, bearbeiten, löschen
* MUSS Raum Einstellungen Name, Begrüßungsnachricht, Max. Teilnehmer, Dauer, Zugangscode, Sicherheitstufe (Öffentlich, Intern, Geschlossen), Berechtigungen (vgl. Greenlight), Einschränkungen für BBB (Kamera, Mirko, etc.)
* SOLL Personalisierte Gast-Einladungslinks mit opt. festgelegtem Namen und Ablaufdatum für jeden Raum erstellbar, änderbar und löschbar, ignoriert die Sicherheitsstufe
* SOLL Liste alle Räume mit Suchfunktion
* SOLL Raum dauerhaft beitreten opt. mit Zugangscode, wenn Berechtigung das erlaubt
* SOLL Dauerhafte Teilnehmer eines Raumes hinzufügen (vgl. Raum teilen) entfernen & Status ändern (Teilnehmer, Moderator)
* MUSS Raum über Button öffnen -> Meeting starten
* MUSS Raum über Button beitreten -> Meeting beitreten, wenn noch nicht offen warten oder öffnen (je nach Berechtigungseinstellung)
* MUSS Callback BBB API, wenn Raum beendet wurde
* SOLL Statistische Auswertung der Meetings
* KANN Upload Profilfoto
* KANN Feedback nach jedem Meeting für Dozent und Technik
* SOLL Upload von Vorlesungsunterlagen (PDF, PPT, etc.)
* SOLL Berechtigung für Download der Vorlesungsunterlagen
* SOLL Auswahl der Vorlesungsunterlagen, die vor öffnen des Raumes in das BBB Meeting geladen werden sollen
* MUSS Zwei-Faktor-Authentisierung/Brute-Force-Protection
* SOLL Zeitpunkte (Uhrzeit und Wochentag) für Meetings
* KANN Anzeige der vorraussichtlichen Auslastung für die BBB-Server (berechnet durch Teilnehmer und Räume zur gleichen Uhrzeit)
* KANN Kalender als Übersicht, wann Veranstaltungen in den Räumen stattfinden
* MUSS Rollen-Rechte-Konzept