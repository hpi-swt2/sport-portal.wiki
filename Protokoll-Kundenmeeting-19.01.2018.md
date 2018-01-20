## Agenda

* display sample events (team and single user join)
* display team join
* display design(Team page, event list, dashboard)
* meeting protocol feedback

## Questions

* Dropdownfelder für "Sportarten"
  * Es sollte Freitext Eingabe trotzdem möglich sein
* Spieltage festlegen (ausreichend ohne Stunden?) 
  * Antwort: Ja Stunden können vernachlässigt werden
* Turniere ohne Spieltagdaten 
  * Antwort: Spieltagdaten wären bei Turnieren hilfreich, falls sie einfach zu implementieren sind
* Feedback zur Spieltabelle: 
  * Antwort: Tordifferenz nutzen um Platzierung bei Punktgleichstand zu bestimmen
* [Vereinfachter Spielplan](https://github.com/hpi-swt2/sport-portal/issues/300): Spielergebnisse direkt im Spielplan oder auf der Matchseite eintragen? (Matchseite eventuell als popup)
   * Wäre schön, wenn Ergebnisse auch auf dem Spielplan eingetragen werden könnten, dies ist aber nur für Organizer/Admin relevant, da Spieler nur eigene Matches bearbeiten können sollen
 

### Protokol Jonas
4. Kunden Meeting

"#d-18-01-19"

- Anwesende: @MarcelSchmidberger @JonasPohlmann (Protokollant) @Svitlana @KevinRichley @RalfTeussner 
- Feedback zum Protokoll
  - Wir werden in Zukunft das Protokoll weiter strukturieren
    "Ergebnis"
    - Anwesende werden oben ergänzt
    - Es werden Ergebnisse festgehalten nicht der Verlauf
- "Kostenlos Anmelden" Button
  - Es wurde bemängelt das der Button "Kostenlos Anmelden noch da ist" (Dies suggeriert das es in Zukunft etwas kosten wird)
    "Ergebnis"
    - Dieser wird im nächsten Sprint zu "Anmelden" geändert
- Bilder auf der Landingpage
  - Bilder auf der Landingpage wären besser wenn sie HPI Bilder wären, weil unklar war ob wir dafür überhaupt die Rechte haben
    "Thema"
  - Wir werden in nächsten Sprint HPI spezifischere Bilder ergänzen
    "Ergebnis"
- Seed User
  - Es wurde bemängelt, dass es bisher noch keine initialen Teams und User erstellt werden da jetzt nicht sinnvolle Daten eingetragen wurden
    "Thema"
  - Die POs haben versichert, dass User automatisch in diesem Sprint erstellt werden
    "Ergebnis"
- Messages können wieder verschwinden
  - Messages werden oben beim erstellen von einem Team etc angezeigt und bleiben dort. Es wäre besser wenn diese nach einer gewissen Zeit verschwinden
    "Thema"
  - Falls Kapazität besteht für den zukünftigen Sprint sollen solche Benachrichtigungen wieder verschwinden
    "Ergebnis"
- Profil bearbeiten und Profil Menü
  - Es war unklar was der Unterschied zwischen Profil bearbeiten und Profil etc. war
    "Thema"
  - Die POs haben versichert, dass es nur noch eine Möglichkeit gibt nach diesem Sprint auf sein Profil zuzugreifen
    "Ergebnis"
- Telegram Benutzersymbol
  - Das Telegram Benutzersymbol unter Profil wurde nicht korrekt angezeigt
    "Thema"
  - Die POs haben versichert, dass dieses Symbol noch an das Design angepasst wird
    "Ergebnis"
- Umleitung Profilseite nach Profilaktualisierung
  - Wenn das Profil aktualisiert wird, wird man zurzeit auf das Dashboard umgeleitet
    "Thema"
  - Nach Profilaktualisierung soll man auf die Teamseite geleitet werden
    "Ergebnis"
- Event erstellen --> Teilnehmerzahl 
  - Wenn man ein Event erstellt soll das Feld für die Teilnehmerzahl umbenannt werden in "Maximale Teilnehmerzahl"
    "Ergebnis"
- Event erstellen --> Datepicker
  - Es wurde bemängelt das der Datepicker bisher noch auf Englisch ist und auch in Englischer Schreibweise geschrieben
    "Thema"
  - Falls noch Kapazitäten vorhanden sind soll 
    "Ergebnis"
    - Die Woche mit Montag starten
    - Das Datumsformat in deutscher Schreibweise sein
    - Die Bennenung der Tage auch in Deutsch ist
- Event erstellen --> Teilnahmeform
  - Das Label Teilnahmeform in Event erstellen soll aussagekräfitger sein
    "Thema"
  - Das Label wird in "Team" und "Einzelspieler" umbenannt
    "Ergebnis"
- Schöneres Aussehen Liga
  - Es wurde bemängelt, dass die Übersicht der Ligen noch unübersichtlich ist
    "Thema"
  - In diesem Sprint bekommt man eine Übersicht der Ligen in Kachelform
    "Ergebnis"
- Wording Punkte und Tore
  - Für viele Spielarten gibt es keine Tore sondern sie würden eher punkte heißen. 
    "Thema"
  - Der Kunde macht sich darüber gedanken wie diese beiden Punktarten genannt werden soll
    "Ergebnis"
- Rangliste Teilnehmeranzahl
  - Es war unklar ob eine Teilnehmeranzahl bei einer Rangliste Sinn macht
    "Thema"
  - Die POs und der Kunde haben sich geeinigt, dass das Feld Teilnehmeranzahl da bleibt
    "Ergebnis"
- Design 
  - Es wurde das zukünftige Design der Events, Teampages etc gezeigt
    "Thema"
  - Es wurde vom Kunden für Gut befunden 
    "Ergebnis"
- Stand Teilnehmer in Teams
  - Der Kunde fande die Idee gut bei der Kachelübersicht der Events zu sehen wie voll diese Events sind 
    "Thema"
  - Falls zusätzliche Kapazitäten bestehen können wir gerne noch dieses Feature implementieren
    "Ergebnis"
- Event erstellen --> Freitext für Sportarten
  - Man soll die Möglichkeit haben einen Freitext für die Sportart eintragen 
    "Thema"
  - Die POs werden ihre Entwickler bitten, dass falls es nicht zu schwierig ist die Möglichkeit des Freitexts zu implementieren
    "Ergebnis"
- Eintragung Ergebnis
  - Man soll die Ergebnisse direkt in der Tabelle eintragen können wenn es ein einzahl Ergebnis ist
    "Thema"
  - Wenn ein Spiel nur ein Einzahl Ergebnis hat, dann soll man ein Ergebnis in der Tabelle eintragen können. Sonst kann man das Ergebnis nur für das einzelne Spiel eingetragen werden
    "Ergebnis"
- Team beitreten
  - Im Design Konzept steht ein Button Team beitreten. Dies ist im Moment noch nicht implementiert, da nur Team Mitglieder jemand anderen hinzufügen können
    "Thema"
  - Wir brauchen ein Text der sagt, dass man eins der Teammitglieder fragen muss damit man hinzugefügt werden.
    "Ergebnis"
- Treffen vor Präsentation
  - Vor der Präsentation wurde angefragt noch ein Meeting zu erstellen in dem man sich noch einmal hinsetzt und die Workflows stück für stück durchklickt
    "Thema"
  - Wir werden dem Kunden ein Termin für ein Meeting schicken
    "Ergebnis"
- 