### Agenda

Organisatorisches:
- SoSMs (Scrum of Scrum Masters)

Prozesse:
- Verhalten bei Finden von Bugs auf dem dev
- Anlegen zusätzlicher Tasks
- Code Reviews über Teamgrenzen hinweg

Konventionen & Guidelines
- Anzahl Spaces pro Tab
- Strukturierung der i18n YAMLs
- Klammerung bei Methodenaufrufen
- Key-Value-Notation bei Hashes
- Guidelines für Tests (before/after, user creation / sign in, gerade bei Merging)

Technisches und Probleme:
- Unterschiedlicher Kenntnisstand zu Migrations
- Konsequente Nutzung von i18n in allen Teams (auch in Tests)
- Nichtdeterministische Tests

Fragen:
- An die POs: Pius hatte angedeutet, dass ein PO sich regelmäßig mit einem SM zusammensetzen will um für den anderen Relevante Änderungen zu besprechen. Ist das noch geplant?

  
### Beschlüsse
- Verhalten bei Finden von Bugs auf dem dev
  - Bugs werden als issues angelegt und mit dem bug-tag versehen
    - der PO / die POs müssen referenziert werden
    - Bugs, die mit keiner User Story im Sprint Backlog zu tun habe, müssen geschätzt und in einen Sprint aufgenommen werden
    - Der bugs channel im Slack stellt nach Meinung der SMs einen unnötigen Parallelkanal dar, bei dem nicht klar wird was schon bearbeitet wurde und was nicht. POs sollten besser Issues anlegen.
    - Die Teams werden angehalten mal darüber zu beraten ob sie in kommenden Sprints ressourcen für eventuell auftretende Bugs freihalten wollen, auf Kosten eines geringeren Durchsatzes an User stories
- Anlegen zusätzlicher Tasks
  - Wenn ein neuer Task für eine einzelne User story benötigt wird, wird er in dieser User story vermerkt
  - Für Tasks die zu mehreren User stories gehören wird ein neues Issue (ohne besondere tags neben dem Team-tag) angelegt, welches dann auch seinen eigenen Branch hat.
  - Handelt es sich um Refactoring soll das neue Issue neben dem Team-tag auch das tag "Refactoring" haben
- Code Reviews über Teamgrenzen hinweg
  - Die Teams werden noch mal darauf hingewiesen, dass sie auch gerne Mitglieder anderer Teams in die Reviews miteinbeziehen dürfen und sollten wenn die Änderung diese ebenfalls betreffen oder sie mit dem bearbeiteten Modul besonder vertraut sind.
  - Es geht bei dem Prozess nicht darum die User stories möglichst schnell fertig zu machen, sondern sie richtig zu machen.
- Anzahl Spaces pro Tab
  - HTML files werden von Rubocop nicht gecheckt, daher gibt es dort einige Inkonsistenzen
  - 2 Spaces sind ein Tab. Die Devs sind angehalten dies zu korrigieren wenn sie darauf stoßen, dass es mehr oder weniger sind.
- Code Climate
  - Verweigert hin und wieder den Merge wegen "sinnloser" algorithmischen Vorgaben (es ist gut, allerdings nicht perfekt)
  - Dafür gibt es die Möglichkeit einen Merge trotzdem zu approven und damit die Einwände von Code Climate zu übersteuern
    - Genauer Workflow für den override kommt noch von den SMs
  - Prozess im Team:
    - Entwickler merkt im PR an, was und warum er es nicht für sinnvoll hält und referenziert dabei die Reviewer
    - Der Reviewer muss setzt sich mit Code Climate und den Anmerkungen des Devs auseinander.
    - Erst wenn der Reviewer damit einverstanden ist darf Code Climate übersteuert werden.
- Strukturierung der i18n YAMLs
  - Vorerst keine starren Strukturvorgaben geplant
  - Der Übersichtlichkeit halber sollten neue Strings nur der "de YAML" hinzugefügt werden
  - Vor dem Hinzufügen muss geprüft werden ob der String nicht bereits vorkommt um Duplikationen zu vermeiden
- Klammerung bei Methodenaufrufen
  - So wenig wie möglich, so viele wie nötig
  - Im Zweifelsfall an Rubocop halten
- Key-Value-Notation bei Hashes
  - Doppelpunktnotationen um den Key von dem Value zu trennen
  - Der SM Jakob Edding wird mal das ganze Repo "Rubocoppen", damit alles auf einem Stand ist (done siehe #193)
- Guidelines für Tests (before/after, user creation / sign in, gerade bei Merging)
  - User Creation und sign ins gehören in einen before block bei Tests
    - Ruby on rails ist D.R.Y. --> Don't repeat yourself
  - Die Teams sind angehalten ihre Test auf eventuelle Dopplungen zu prüfen
- Unterschiedlicher Kenntnisstand zu Migrations
  - Eigentlich gedacht für Überführung von Daten
  - In den Teams soll mal darüber geredet werden was Migrations sind und wie sie verwendet werden
  - In der Zukunft sollen Migrations nicht mehr geändert werden sobald sie für andere verfügbar gemacht wurden (nach dem Push auf einen Branch). Stattdessen sollen neue angelegt werden wenn Änderungen nötig sind.
- Konsequente Nutzung von i18n in allen Teams (auch in Tests)
  - Es gibt immer noch Tests ohne Internationalisierung
  - Die Teams sollen noch mal daran erinnert werden, dass auch die Tests keine hardgecodeten Strings enthalten sollen
- Nichtdeterministische Tests
  - Tests mit zufälligen Daten sollten vermieden werden, da sie schwer zu verstehen und bei einem Fehlschlag schwer nachzuvollziehen sein können
- An die POs: Treffen von SM und PO
  - SM Felix Thiel spricht seinen PO (Marcel Schmidberger) noch mal drauf an
- Estimated Time vs. Actual Time
  - Sollte im Issue für Tobias (Dürschmid) vermerkt werden
  - Beispiel: [#27](https://github.com/hpi-swt2/sport-portal/issues/27)
- Akzeptanzkriterien die von einem PO als nicht mehr wichtig angesehen werden
  - Können aus SM-Sicht problemlos aus der User story gelöscht werden
- Wafflebot schließt Issues automatisch
  - "Closes" wird beim PR nur reingeschrieben wenn der PO es bereits abgenommen haben sollte
- Merge auf dem Master
  - Der aktuelle Stand des Devs wurde am 01.12.17 von SM Jakob Edding auf den Master gemergt


