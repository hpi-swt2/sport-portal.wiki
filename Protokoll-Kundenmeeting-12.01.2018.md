## Agenda

* Demonstration des Systems 
* Besprechung und Priorisierung von weiteren Features
* Namensvorschläge

## Demonstration des Systems: 

Im folgenden werden gezeigte Prozesse und dabei aufgetretene Probleme oder gewünschte Änderungen dargelegt.

#### Anmeldung/Registration auf der Seite
* OpenId soll primäre log-in Möglichkeit sein und prominenter platziert werden. 
* Bei der OpenID Registration sollen der Name und der Vorname automatisch übernommen werden. 
* Die E-Mail Adresse muss bei der Registrierung (ohne OpenID) verifiziert werden.

#### Profil managen
* _Mein Account_ und _Mein Profil_ Seiten sollen zusammengelegt werden. 
* Die Profilseite soll alle Informationen über den User anzeigen(inklusive des Profilbilds). 
* Die Profilseite ist sichtbar und aufrufbar für andere User(z.B. durch Klicken auf den Namen im Spielplan eines Events). 
* Es soll auf der Profilseite ein Feld für allgemeine Kontakte geben.
* Eine Telefonnummer soll auch ein + Beinhalten können

#### Event erstellen
* Die Felder beim Erstellen des Events sollen besser gruppiert werden(wurde beim letzen Meeting festgelegt).
* Auf der "Neuer Event" Seite (events/new) sollen die Eventarten Liga, Turnier und Rangliste kurz erklärt werden
* Die Konfiguration des Event Endes soll überarbeitet werden, das Enddatum ist nicht unbedingt nötig
* Nur umgesetzte Spielsystem im sollen Dropdown anzeigt werden
* Im Datepicker soll der aktuelle Tag highlightet sein
* Anmeldefrist darf nicht in Vergangenheit möglich sein
* Spieltage != Tage : an einem Tag sollen mehrere Spieltage möglich sein

#### Team erstellen
* hier sind keine Probleme aufgetaucht

##### Leute in ein Team einladen
* der Kapitän eines Teams (Ersteller) muss Spieler selbst durch Eingabe ihrer Email zum Team hinzufügen. Man kann sich aktuell nicht selbst bei einem Team anmelden. Dies wurde als ausreichen angenommen.

#### Event beitreten über Link/ aus der Liste
* Man kann Leuten den Link zum Event zusenden(über externes Kommunikationsmedium) und diese können sofern angemeldet beitreten.
* Das Beitreten  sollte als Team und Einzelspieler möglich sein
* Aktuell ist das Beitreten als Einzelspieler möglich, die Teamteilnahme verursacht zur Zeit aber noch Probleme.
Hier ist Joinen noch nicht möglich, an dem Problem wird aber gerade gearbeitet. 
 
#### Eventablauf durchspielen

* Der Button "zum Spielplan" sollte noch nicht angezeigt werden, wenn es noch keinen Spielplan gibt

#### Matches
* Wenn beide Player Ergebnis bestätigen, dann ist das letztendlich
* Andere Teilnehmer darf man nicht ändern können, als Teilnehmer darf man nicht in Spielen von anderen Einstellungen (Ort, Zeit, Teilnehmer, Ergebnisse) ändern dürfen. So war es möglich sich selbst ins Finale ein zu schreiben.
* Organisator soll weiterhin alles ändern dürfen
* Von Match kann man aktuell nicht mehr zurück zum Spielplan, dies muss behoben werden.
* Matches sind noch z.t auf Englisch, die wird überarbeitet
* Das Ergebnis statt der Punkte sollen im Spielplan eingegeben werden. Die Punkte werden automatisch berechnet.


#### Terminfindung
* Es ist möglich einen Termin für ein Match einzugeben. Der Gegner soll dann per E-Mail informiert werden. 

#### Event ende
* Spezieller Archiv-modus für Events als nicht so wichtig angesehen.

#### Admin
* Kann alles editieren, Events, Teams und User

#### Design
* Design Vorschlag wird nach und nach integriert. Es muss Brandbook erstellt werden.

## Besprechung und Priorisierung von Features

![image](https://user-images.githubusercontent.com/29160369/34906991-dfb3168e-f877-11e7-8360-dfb4abfb7049.png)
![image](https://user-images.githubusercontent.com/29160369/34906997-fcfb6cf0-f877-11e7-8493-04f08182baa3.png)

Um die zu Garantieren, dass die Probleme in den Kernfunktionen behoben werden können, haben wir die Zahl der neuen Features auf das wichtigste reduziert. Zunächst sollen oben angesprochene Probleme behoben werden. Darüberhinaus werden folgende Features entwickelt:

### Neue Fetures

* Kacheldesign für Events und Teams
* Ein Dashboard auf der der User schnell seine Events und Teams finden kann
* Notifications (in Form von Emails) für z.B ausstehende Spiele, etc.
* Möglichkeit Spieltage zu verschieben (Start und Enddatum manuel verändern)


## Namensvorschläge
Aus gegebenen Namensvorschlägen wurde **Sportify** ausgewählt. Falls Sportify zu Rechtsproblemen führt, wird **Sportal** benutzt. 
