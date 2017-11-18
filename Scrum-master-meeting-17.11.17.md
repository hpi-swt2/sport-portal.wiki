Agenda and sum up of the Scrum master meeting from the 17th November

#### Agenda
- Squash Merging
- Branching
- Protected Branches
- Reviews, wie viele und wer?
- Tags in issues to distinguish User Stories, Tasks, etc.
- Definition of Ready
- Definition of Done (see lecture slides for proposals)
  - Code review
- Cross-team blockers/dependencies/solutions
- Branch naming: https://help.waffle.io/wafflebot-basics/getting-started-with-the-wafflebot/how-to-use-wafflebot
- cucumber.io
- Traslations & mobile Seite



#### Beschlüsse
- **Squash Merging**
  - Soll nicht umgesetzt werden, da es nach Erfahrungen des Teaching Teams aus den Vorjahren zu mehr Problemen als Vorteilen führte. Vor allem cherry picking scheint ein Problem gewesen zu sein.
- **Branching**
  - Feature Branches sollen eingesetzt werden.
    - Fabian Stolps Team will weiterhin Trunking einsetzen, allerdings auf einem parallelem Branch zum Dev, in dem dieser regelmäßig reingezogen wird.
  - Bevor dem PO die Features zur Abnahme vorgelegt werden sollte der Dev in den Feature Branch gemerget werden um zu zeigen, dass es nicht nur in der lokalen Umgebung funktioiniert
  - Ein Branch pro User story, Task sind keine eigenen Issues mit Branches mehr.
    - Verhindert einzelne loose Tasks auf dem Dev, die (bestenfalls) nicht refenziert werden oder (schlimmstenfalls) in's Leere führen.
    - einzelne Tasks-Branches sollten nicht erst im Dev zusammgeführt und auf Funktion getestet werden können.
    - Tasks bzw. Arbeitspakete werden dem user story issue angehängt und deren Fortschritt (z.B. durch die Checkboxen) darüber getrackt.
- **Protected Branches**
  - Dev und Master werden beide protected.
- **Reviews, wie viele und wer?**
  - Reviews sind Vorraussetzung für einen Merge.
  - Es muss **mindestens** eine Person den Code reviewed haben. Es können vom Entwickler weitere Personen einbezogen werden, die zum Beispiel ebenfalls von den Änderungen betroffen sind oder sich mit der Materie besonders gut auskennen.
  - Idealerweise sollte ein Pull request innerhalb von 2 Tagen reviewed worden sein. Diese Vorgabe ist erstmal nur ein Versuchballon. Wir SMs beobachten wie gut das funktioniert und passen sie dann unter Umständen an.
  - Um die Kommunikationswege kurz zu halten stammt der Reviewer idealerweise aus dem selben Team, es wird allerdings auch ohne Einschränkungen möglich sein PRs aus anderen Teams zu reviewen.
  - Der Reviewer sollte idealerweise nicht an der Implementierung des Features beteiligt gewesen sein.
  - Für ein Review sollte der Code nicht nur gelesen sondern auch ausgechekt und auf seine Funktion geprüft werden.
  - Es sollte beim Review nicht nur auf Funktionalität sondern auch auf Coding Styles und over engineering geachtet werden.
- **Tags in issues to distinguish User Stories, Tasks, etc.**
  - werden Discontinued
- **Definition of Ready**
  - Die Anforderungen des Teams an die user stories des POs sollten bei nächster Gelegenheit Teamintern abgesprochen werden.
  - INVEST bietet bereits einen guten Einstieg
- **Definition of Done (see lecture slides for proposals)**
  - Code review & merge in Dev
  - Test sind grün
  - Code ist verständlich
  - "105%" Testabdeckung --> Viel Wert auf den Tests. Sie sollten so gut und vollständig wie möglich sein.
  - Akzeptanzkriterien wurden erfüllt
  - Internationalisierung --> Es finden sich keine hart codierten string.
- **Cross-team blockers/dependencies/solutions**
  - Scrum master stellen Kontakt zwischen Devs her. Bei dringenden Sachen auch außerhalb bestehender Meetings.
- **Branch naming:** https://help.waffle.io/wafflebot-basics/getting-started-with-the-wafflebot/how-to-use-wafflebot
  - Einigung auf gemeinsames Format: <nr>/<teamname>/<feature-name>
  - gibt noch Probleme mit der Erkennung durch Wafflebot, wird vielleicht noch mal geändert, wir sind dran.
- **cucumber.io**
  - Das Team um Markus Brand probiert es aus und berichtet in folgenden Meetings über ihre Erfahrungen.
  - Die SMs sind angehalten sich mit ihren Teams noch mal zu beraten ob sie es einsetzen wollen.
- **Translations & mobile Seite**
  - Klärung des Teaching Teams: Internationalisierung soll umgesetzt werden, aber es muss nur eine Sprache (Deutsch) unterstützt werden.
  - Die POs sollen untereinander klären wie wichtig ihnen Int. und mobile Seiten sind. Sollen sie als spätere User Stories umgesetzt werden oder ständiger Teil der Entwicklung sein. In letzterem Fall wäre eine Aufnahme in die DoD denkbar.
- **Commit Style**
  - Am Ende jeder Commit message sollte "Ref #<nr>" stehen, wobei <nr> die Nr. des Issues ist zu dem der Commit gehört. Das macht es in der History leichter die Zugehörigkeit von Commits zu verfolgen.
  - Commit messages sollten so formuliert sein, dass "When applied this commit will <commit message>" einen sinnvollen Satz ergibt.
- **Coding style & IDE**
  - Die SMs halten die Teams an Umgebungen zu nutzen, die auf Syntax und Linting achten.
  - Markus Brand hat Rubymine empfohlen, dass wir über die Uni-Potsdam Adresse als Studenten beziehen können
  - Das Projekt wird nach den Rubocop-Regeln evaluiert, daher bietet es sich an eine Umgebung zu nutzen die Rubocop unterstützt (Rubymine, VS Code, ect...)