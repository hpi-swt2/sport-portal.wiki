**_Auf Grund von recht vielen Komplikationen in der Vergangenheit, habe ich mich entschieden einen kleinen Guide zur Verwendung des Event Models zu schreiben in der Hoffnung, dass dies für etwas Klarheit sorgt._**

# Beschreibung
Das Event Model repräsentiert in unserem Projekt alle Events die in dem Sportportal angelegt werden. Da es unterschiedliche Eventarten gibt (Tournament, Liga, Rangliste) haben wir uns entschieden das Event selbst als "abstrakte" Klasse zu definieren. Allerdings existiert in Ruby das Konzept einer abstrakten Klasse nicht und vor allem für Tests ist es auch wichtig bestimmte Funktionen für Events im allgemeinen zu testen.  
**Trotzdem wichtig: _Eigentlich_ sollte nirgendwo im Projekt ein Event selbst erstellt werden**.

# Implementierung
Um die obrigen Anforderungen zu erfüllen hat sich das Team Bruteforce (SM: Felix Thiel) entschieden Events mithilfe von Single Table Inheritance zu implementieren. Gute Dokumentation hierzu findet man hier:
* [STI Rails 1](http://eewang.github.io/blog/2013/03/12/how-and-when-to-use-single-table-inheritance-in-rails/)
* [STI Rails 2](http://www.alexreisner.com/code/single-table-inheritance-in-rails)
* [STI Rails 3](http://www.archonsystems.com/devblog/2011/12/20/rails-single-table-inheritance-with-polymorphic-association/)

Eine kurze Erklärung ist: Alle Events werden in einer Tabelle gespeichert. Dies führt dazu, dass z.B. einfachere Queries für die Index Seite aller Events verwendet werden kann und wir weniger code duplication besitzen (Nutzer sollen Events joinen können und nicht einzeln Tournaments, Ligen, etc.). 
Allerdings wird diese eine Tabelle eine Menge NULL Werte besitzen, da z.B. nur eine Liga eine bestimmte Spieltagdauer besitzt, die abgespeichert werden muss aber ein Turnier und eine Rangliste dies nicht enthalten.   
Welcher Typ ein Event ist, wird durch die Spalte type repräsentiert. Dieser Spaltenname ist ein keyword für Rails, sodass erkannt wird, dass es sich hierbei um STI handelt.

# Verwendung
Da die Event-Tabelle selbst viele NULL Werte enthalten wird, ist es wichtig die validations nicht in der `Event.rb` Datei zu spezifizieren, wenn sie nicht wirklich für alle Events wichtig sind.  
Die Validations für eine Spieltagdauer sollten dementsprechend in `League.rb` geregelt werden.

Damit diese Validations auch wirklich überall richtig überprüft werden, ist es ebenfalls notwendig, dass der richtige Konstruktor aufgerufen wird. Wer also ein Turnier erstellen möchte, sollte dies nicht mithilfe von `Event.new type: 'Tournament'` tun, sondern stattdessen `Tournament.new` aufrufen.  
Dies führt im Events Controller zu ein paar switch-case Fällen (Ruby: case-when) die sich allerdings unseres Wissens nach nicht vermeiden lassen.

Für Tests ist es möglich über `FactoryBot.build(:event)` ein allgemeines Event zu erstellen, was keinen Type an sich besitzt. Dies kann benutzt werden, wenn ein Feature unabhängig von dem Eventtyp gleich funktionieren soll.

# Fragen
Sollten Fragen zu der korrekten Verwendung aufkommen, zögert nicht euch beim Team Bruteforce im Slack zu melden, wir werden uns bemühen gemeinsame eine sinnvolle Lösung zu finden.
