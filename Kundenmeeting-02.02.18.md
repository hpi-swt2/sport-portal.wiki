# 5. Kunden Meeting

## Anwesende 
- Marcel Schmidberger
- Jonas Pohlmann (Protokollant)
- Svitlana Kalancha
- Dmitrii Zhanamakov (Zweitprotokollant)
- Keven Richly
- Ralf Teusner

## Punkte zu besprechen
  - Aktueller Stand
  - Feedback  Präsentation

## Beschlüsse
  - Labels auf der Event/Teamseite sind etwas klein
    - Diese sollen noch angepasst werden
  - Label Teilnehmeranzahl ist unintuitiv wenn man keine Anzahl eingibt
    - Daher soll es in Teilnehmerlimit umbenannt werden
  - Verständnisabgleich Best of Spiel
    - Best of 3 soll heißen, dass man maximal 3 Spielergebnisse hinzufügen kann was auch noch umgesetzt wird
  - Es wäre schön wenn es noch ein Button gibt Event starten 
    - Es ist unwahrscheinlich das es passiert, aber falls Kapazität besteht wird es noch gemacht
  - Auf dem Spielplan wäre es schön ein Button zu haben Ergebnisse hinzufügen
    - Falls noch Kapazität bestehe wird ein solcher Button noch hinzugefügt
  - Benachrichtigungseinstellungen sollen noch in das Profil wandern
    - Aktuelle Einstellungen werden in das Profil übernommen
  - Bei Team erstellen wäre ein Dropdown menü für Sportarten nett
    - Dies wäre noch optional hinzuzufügen
  - Der Kapitän ist noch nicht erkennbar
    - In einer Teamseite wird der Kapitän gehighlighted 
  - Der Kunde würde gerne sehen was für E-Mails kommen
    - Die POs werden dem Kunden zeigen was für E-Mails bisher versendet werden
  - Dem Kunde wäre wichtig einen Link in der E-Mail zu bekommen um das Match einzutragen
    - Unter der Annahme das kein großer Entwicklungaufwand nötig ist, wird ein Link in die E-Mail für die Matchansetzung zum jeweiligen Spiel eingefügt
  - Der Anfangswert einer Rangliste ist gerade noch bearbeitbar
    - Die Kunden und POs haben sich darauf geeinigt, dass ein geeigneter Wert eingetragen wird, der aber auch schon von Anfang an festgesetzt wird
  - Auf der Eventübersichtsseite fehlt noch der Eventtyp
  - Wenn wir die Kacheln der Eventseite noch verändern soll der Eventtpy direkt mit ergänzt werden
  - Unter Events Kacheln: Anmeldefrist + Max. Spieleranzahl
  - "Teilnehmeranzahl" umbenennen in "Maximale Teilnehmerzahl"
  - Design von "erweitert" in Create Event Formular bearbeiten (Rahmen um Punkteeinteilung Gewinner/Verlierer passt nicht zum Design)
  - Event Page - Design machen
  - Bildergröße für Kacheln optimieren (sollen schneller laden)
 - "Benachrichtigseinstellungen" sollen in "Profil bearbeiten" wandern

## Texte für E-Mail Benachrichtigungen
#### Team 
1. Join team

> **Subject:** Du bist dem Team `team name` beigetreten

> **Text:**
> Hallo `user name`,
> du bist dem Team `team link` beigetreten.
> Viel Erfolg beim Sport!
> Sportify Team

2. Team is registered by some event

> **Subject:** Dein Team `team name` nimmt jetzt an dem Event `event name` teil

> **Text:**
> Hallo `user name`,
> dein Team `team link` nimmt jetzt an dem Event  `event name` teil.
> Viel Erfolg beim Spielen!
> Sportify Team

#### Event
1. Event start/cancel/finish

> **Subject:** Dein Event hat gestartet/wurde abgesagt/wurde abgeschlossen

> **Text:**
> Hallo `user name`,
> das Event `event name` hat gestartet (wurde abgesagt/ wurde abgeschlossen).
> Viel Erfolg beim Training!
> `event link`

#### Match

1. a scheduled match
> **Subject:** Dein Match wurde geplant

> **Text:**
> Hallo `user name`,
> dein Spiel gegen `oponent team` in `event name` findet bald statt.
> Wann? `date` `time`
> Wo? `place`
> Viel Erfolg beim Sport!
>`Hier` (direct link to the match) kannst du die Ergebnisse eintragen.
>`Link to the event`

2. a canceled match

> **Subject:** Dein Match wurde abgesagt

> **Text:**
> Hallo `user name`,
> dein Spiel gegen `oponent team` in `event name` wurde abgesagt.
> Wann? `date` `time`
> Wo? `place`
> Viel Erfolg!
>`Hier` (direct link to the match) kannst du die Änderungen vornehmen.
>`Link to the event`

3. a postponed match

> **Subject:** Dein Match wurde verschoben

> **Text:**
> Hallo `user name`,
> dein Spiel gegen `oponent team` in `event name` wurde verschoben.
> Wann? `date` `time`
> Wo? `place`
> Viel Erfolg beim Sport!
>`Hier` (direct link to the match) kannst du die Ergebnisse eintragen.
>`Link to the event`

### Profil-Emails:

1. Welcome e-mail / new address-email:

>**Subject:** 
>Anleitung zur Bestätigung Deines Accounts

>**Text:**
>Willkommen `Vorname`!
>Folgen Sie dem untenstehenden Link, um Ihr Konto zu bestätigen: `Mein Konto bestätigen (link)`

2. E-mail changed:

>**Subject:**
>Deine E-Mail wurde geändert

>**Text:**
>Hallo `Vorname`!
>Deine E-Mail wurde von `oldmail` zu `newmail` geändert.
>Wenn du das nicht selber gemacht hast, solltest du dein Passwort ändern.

3. password changed
>**Subject:**
>Passwort wurde geändert

>**Text:**
>Hallo `Vorname`!
>Dein Passwort wurde geändert.
"Anleitung um Dein Passwort zurückzusetzen"

4. password reset email
>**Subject:**
>Anleitung um Dein Passwort zurückzusetzen

>**Text:**
>Hallo `Vorname`!
>Über den folgenden Link kannst du dein Passwort ändern: `Mein Passwort ändern (link)`
>Wenn du diese E-Mail nicht angefordert hast, dann ignoriere sie bitte.
>Dein Passwort wird sich nicht ändern, bis du auf den Link klickst und ein neues Passwort eingibst.