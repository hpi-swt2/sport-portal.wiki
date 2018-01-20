**Anwesende:** @MarcelSchmidberger @JonasPohlmann (Protokollant) @SvitlanaKalancha @PiusLadenburger @KevinRichley @RalfTeussner

## Agenda

* display sample events (team and single user join)
* display team join
* display design(Team page, event list, dashboard)
* meeting protocol feedback

## Questions

* Spieltage festlegen (ausreichend ohne Stunden?) 
  * Antwort: Ja Stunden können vernachlässigt werden
* Turniere ohne Spieltagdaten 
  * Antwort: Spieltagdaten wären bei Turnieren hilfreich, falls sie einfach zu implementieren sind
* Feedback zur Spieltabelle: 
  * Antwort: Tordifferenz nutzen um Platzierung bei Punktgleichstand zu bestimmen
* [Vereinfachter Spielplan](https://github.com/hpi-swt2/sport-portal/issues/300): Spielergebnisse direkt im Spielplan oder auf der Matchseite eintragen? (Matchseite eventuell als popup)
   * Wäre schön, wenn Ergebnisse auch auf dem Spielplan eingetragen werden könnten, dies ist aber nur für Organizer/Admin relevant, da Spieler nur eigene Matches bearbeiten können sollen
-   Feedback zum Protokoll
    -   Wir werden in Zukunft das Protokoll weiter strukturieren\
        _Ergebnis_
        -   Anwesende werden oben ergänzt
        -   Es werden Ergebnisse festgehalten nicht der Verlauf
-   "Kostenlos Anmelden" Button
    -   Es wurde bemängelt, dass der Button "Kostenlos Anmelden noch da ist" (Dies suggeriert das es in Zukunft etwas kosten wird)\
        _Ergebnis_
        -   Dieser wird im nächsten Sprint zu "Anmelden" geändert
-   Bilder auf der Landingpage
    -   Bilder auf der Landingpage wären besser wenn sie HPI Bilder wären, weil unklar war ob wir dafür überhaupt die Rechte haben\
        _Thema_
    -   Wir werden in nächsten Sprint HPI spezifischere Bilder ergänzen\
        _Ergebnis_
-   Seed User
    -   Es wurde bemängelt, dass es bisher noch keine initialen Teams und User erstellt werden da jetzt nicht sinnvolle Daten eingetragen wurden\
        _Thema_
    -   Die POs haben versichert, dass User automatisch in diesem Sprint erstellt werden\
        _Ergebnis_
-   Messages können wieder verschwinden
    -   Messages werden oben beim erstellen von einem Team etc angezeigt und bleiben dort. Es wäre besser wenn diese nach einer gewissen Zeit verschwinden\
        _Thema_
    -   Falls Kapazität besteht für den zukünftigen Sprint sollen solche Benachrichtigungen wieder nach kurzer Zeit verschwinden\
        _Ergebnis_
-   Profil bearbeiten und Profil Menü
    -   Es war unklar was der Unterschied zwischen Profil bearbeiten und Profil etc. war\
        _Thema_
    -   Die POs haben versichert, dass es nur noch eine Möglichkeit gibt nach diesem Sprint auf sein Profil zuzugreifen\
        _Ergebnis_
-   Telegram Benutzersymbol
    -   Das Telegram Benutzersymbol unter Profil wurde nicht korrekt angezeigt\
        _Thema_
    -   Die POs haben versichert, dass dieses Symbol noch an das Design angepasst wird\
        _Ergebnis_
-   Umleitung Profilseite nach Profilaktualisierung
    -   Wenn das Profil aktualisiert wird, wird man zurzeit auf das Dashboard umgeleitet\
        _Thema_
    -   Nach Profilaktualisierung soll man auf die Teamseite geleitet werden\
        _Ergebnis_
-   Event erstellen --> Teilnehmerzahl
    -   Wenn man ein Event erstellt soll das Feld für die Teilnehmerzahl umbenannt werden in "Maximale Teilnehmerzahl"\
        _Ergebnis_
-   Event erstellen --> Datepicker
    -   Es wurde bemängelt das der Datepicker bisher noch auf Englisch ist und auch in Englischer schreibweise erscheint\
        _Thema_
    -   Falls noch Kapazitäten vorhanden sind soll\
        _Ergebnis_
        -   Die Woche mit Montag starten
        -   Das Datumsformat in deutscher Schreibweise sein
        -   Die Bennenung der Tage auch in Deutsch ist
-   Event erstellen --> Teilnahmeform
    -   Das Label Teilnahmeform in Event erstellen soll aussagekräftiger sein\
        _Thema_
    -   Das Label wird in "Team" und "Einzelspieler" umbenannt\
        _Ergebnis_
-   Schöneres Aussehen Liga
    -   Es wurde bemängelt, dass die Übersicht der Ligen noch unübersichtlich ist\
        _Thema_
    -   In diesem Sprint bekommt man eine Übersicht der Ligen in Kachelform\
        _Ergebnis_
-   Wording Punkte und Tore
    -   Für viele Spielarten gibt es keine Tore sondern sie würden eher Punkte heißen.\
        _Thema_
    -   Der Kunde macht sich darüber gedanken wie diese beiden Punktarten genannt werden soll\
        _Ergebnis_
-   Rangliste Teilnehmeranzahl
    -   Es war unklar ob eine Teilnehmeranzahl bei einer Rangliste Sinn macht\
        _Thema_
    -   Die POs und der Kunde haben sich geeinigt, dass das Feld Teilnehmeranzahl da bleibt\
        _Ergebnis_
-   Design
    -   Es wurde das zukünftige Design der Events, Teampages etc gezeigt\
        _Thema_
    -   Es wurde vom Kunden für Gut befunden\
        _Ergebnis_
-   Stand Teilnehmer in Teams
    -   Der Kunde fande die Idee gut bei der Kachelübersicht der Events zu sehen wie voll diese Events sind\
        _Thema_
    -   Falls zusätzliche Kapazitäten bestehen können wir gerne noch dieses Feature implementieren\
        _Ergebnis_
-   Event erstellen --> Freitext für Sportarten
    -   Man soll die Möglichkeit haben einen Freitext für die Sportart eintragen\
        _Thema_
    -   Die POs werden ihre Entwickler bitten, dass falls es nicht zu schwierig ist die Möglichkeit des Freitexts zu implementieren\
        _Ergebnis_
-   Eintragung Ergebnis
    -   Man soll die Ergebnisse direkt in der Tabelle eintragen können wenn es ein Einzahl Ergebnis ist\
        _Thema_
    -   Wenn ein Spiel nur ein Einzahl Ergebnis hat, dann soll man ein Ergebnis in der Tabelle eintragen können. Sonst kann man das Ergebnis nur für das einzelne Spiel eingetragen werden\
        _Ergebnis_
-   Team beitreten
    -   Im Design Konzept steht ein Button Team beitreten. Dies ist im Moment noch nicht implementiert, da nur Team Mitglieder jemand anderen hinzufügen können\
        _Thema_
    -   Wir brauchen ein Text der sagt, dass man eins der Teammitglieder fragen muss damit man hinzugefügt werden.\
        _Ergebnis_
-   Treffen vor Präsentation
    -   Vor der Präsentation wurde angefragt noch ein Meeting zu erstellen in dem man sich noch einmal hinsetzt und die Workflows Stück für Stück durchklickt\
        _Thema_
    -   Wir werden dem Kunden ein Termin für ein Meeting schicken\
        _Ergebnis_
