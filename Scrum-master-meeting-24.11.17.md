Agenda and sum up of the Scrum master meeting from the 24th November

### Agenda
Organisatorisches:
- Glossar
- [Linkliste](Linkliste)
- Duplikate
- Schnittstelle zu POs

Branches & Branching
- Verfahren bei Bugs im Pull Request?
  - Neuer Branch? 
- Wann kommt eine Änderung in den Master
- DoD: merge vor okay von PO?
  - nur POs dürfen mergen?
- Benennung der Branches
  - Raute am Anfang der Branch Namen führt zu schwerer git Handhabung in der Konsole
  - für Sourcetree wäre Benennung mit Teamnamen am Anfang sinnvoll
- http://danger.systems/ruby/ für das Checken von Konventionen (z.b. korrektes Branch Naming) etc.

Features
- i18n
  - Fehlende Locals
  - I18N Englisch oder Deutsch: laut POs Deutsch vs. bestehende Seite Englisch
  - Struktur der i18n YAMLs
    - en-locale löschen wegen Problemen mit 'translation missing' vs feature files testen auf Englisch?
- Mobile-Optimierung: laut POs sollte das für neue Features passieren vs. bestehende Seite nicht wirklich responsive

<br>

### Beschlüsse
- Glossar
  - Wird nicht umgesetzt, da eindeutige Übersetzungen bereits in den i18n-Dateien drin stehen bzw. dort ergänzt werden sollten. So wird sichergestellt, dass Code und Dokumentation nicht voneinander abweichen können.
- Linkliste
  - Die Liste mit nützlichen Links wurde auf der Homapage des GitHub-Wikis ergänzt.
- Duplikate
  - Um Duplikate bei den User stories bzw. den Arbeitspaketen der Teams aufzudecken gibt bei kommenden SM-Treffen immer eine kurze Runde bei denen jeder SM kurz zusammenfasst, woran sein Team arbeitet.
  - Diese Runde sollte nicht länger als 10 Minuten dauern
  - Diese Runde wird erstmal auf Probe eingeführt und fortgesetzt sollte sie sich bewähren.
- Schnittstelle zu POs
  - Die POs werden gebeten ihre Treffen ebenfalls zu dokumentieren, damit beide Seiten sich über die Beschlüsse der anderen informieren können.
  - Von einem PO bei kommenden SM-Meetings wird erstmal abgesehen, da sie bei einem Scrum-of-Scrums meistens keine wirkliche Rolle hätten und viele Nachfragen wahrscheinlich eh erst mal mit den anderen POs absprechen müssten, daher soll eher die Kommunikation zwischen SMs und POs zwischen den Treffen ausgebaut werden.

- Verfahren bei Bugs in einem bereits gemergten Pull Request
  - Es wird ein neues Issue erstellt und mit einem Bug-Tag versehen
  - daraus wird ein neuer Branch erzeugt, der nach dem Fix wieder über einen PR gemergt wird
- Wann kommen Änderungen in den Master?
  - Der Dev wird in den Master gemergt wenn nach Ende eines Sprints alle Teams ihre Meetings hatten.
- DoD: merge vor okay des PO?
  - Kollektive Meinung: der Dev ist für die Entwicklung und darf auch Features enthalten die noch nicht alle Akzeptanzkriterien erfüllen
  - Vorgeschlagener Prozess für Merge und Abnahme
    - PRs werden in den Dev gemergt
    - POs nehmen die Änderungen dort ab
    - Werden die Akzeptanzkriterien nicht erfüllt wird der Branch offen gehalten und die User Story wieder geöffnet
    - Werden die Akzeptanzkriterien erfüllt (direkt oder nach Fix) wird der Branch geschlossen.
- Benennung der Branches
  - Durch die Probleme mit Rauten in der Kommandozeile und der Gliederung in Sourcetree gibt es ein neues Schema
  - \<teamname\>/#\<nr\>/\<feature-name\>
  - bestehende Branches müssen nicht umbenannt/umgezogen werden, aber jeder neue sollte diesem Schema folgen
- Tote Branches
  - SMs sind zukünftig angehalten nach Abschluss eines Sprints nach toten Branches zu gucken, die gemergt sind und entfernt werden können.
- Konventions-Checker z.B. für korrekte Bennenung der Branches
  - SMs halten die Idee grundsätzlich für interessant
  - Moritz Manner bzw. ein Teil seines Teams guckt mal wie es sich einsetzen lassen würde und welche Probleme auftreten
- Erwähnung von SMs auf Git
  - Es wurde eine Scrum master Gruppe angelegt, sodass die SMs kollektiv hinzugefügt werden können.

- Nationalisierung
  - großteils erledigt durch PR [#111](https://github.com/hpi-swt2/sport-portal/pull/111)
  - Cucumber Tests sind noch auf Englisch eingestellt (mittlerweile gefixt durch PR [#114](https://github.com/hpi-swt2/sport-portal/pull/114))
  - Einige Tests besitzen aber wohl noch hart kodierte Strings. SMs sind angehalten ihre Teams noch mal darauf hinzuweisen
- Mobilumsetzung
  - SMs stellten fest, dass POs den Teams unterschiedliche Anweisungen gaben: einige Teams machen jetzt kein Mobil, einige teilweise, einige immer.
  - SMs kamen über folgendes überein, was den POs nochmal mitgeteilt werden soll
    - Wir halten eine Implementierung im Nachinein für deutlich aufwendiger, währenddessen sorgt aber für mindestens 1/3 an Mehraufwand, wodurch natürlich weniger Features bearbeitet werden können
    - Wir sind ebenfalls der Meinung, dass die Unterstützung von Mobilgeräten ein wesentliches Feature für ein Sportportal ist.
    - Wir würden uns sehr freuen, wenn die POs in der Sache eine, über alle Teams hinweg, einheitliche Entscheidung treffen könnten, da wir eine nur teilweise Umsetzung für nicht zielführend halten.
  - Feststellung: Der Application Stub ist in Theorie bereits responsive, allerdings fehlt ein Header (Edit: mittlerweile gefixt durch [#116](https://github.com/hpi-swt2/sport-portal/pull/116))
- Authorisierung und Authentifizierung
  - Es wird das Gem CanCanCan eingesetzt
  - die Rechte und Rollen werden über ein zentrales Ability File definiert. Änderungen und Erweiterungen von Nutzerrechten sollten dort vorgenommen werden