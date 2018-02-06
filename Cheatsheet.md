## Benennung der Branches
\<teamname>/#\<issue nr>/\<feature-name>

## Bennenung der Commits
- Erstes Wort groß
- Referenz zu issue/PR
- English!
- Aussagekräfige Message
- Andersartigkeit von Merge und Revert ist gewollt
- "If applied this commit will..." <message> sollte einen sinnvollen Satz ergeben

## Single vs. double qoutes
- Single qoutes wenn möglich, ansonsten double (e.g. string interpolation, escaping)
- Rubocop Standard!

## Coding Style
- zwei Spaces sind ein Tab
- Klammerung bei Methodenaufrufen so wenig wie möglich, so viel wie nötig (im Zweifel Rubocop)
- symbol:ding anstelle von :symbol=>ding wo möglich

## Tests
- user creation und sign in sollten in :before Blöcken behandelt werden

## Migrations
- Das migrations konzept sollte streng eingehalten werden

## Estimation
- Wenn ein Issue abgeschlossen wird sollte die geschätzte und die tatsächliche Arbeitszeit darunter notiert werden

## i18n
- Sollte konsequent in Code und Tests verwendet werden
- Keine bestimmte Struktur vorgegeben
- Neue übersetzungen sollten in die de.yaml und nicht in die helpers.yaml eingefügt werden