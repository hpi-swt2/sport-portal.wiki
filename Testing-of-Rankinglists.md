Testing was performed on 13th January on dev. Here you will find the results. Modelled workflows are attached to the Links section.

## Open questions
*Is it sensible to have Rankinglists with 0 teams?

------
* Make "Sportart" as a dropdown in creation form? Otherwise, you can put there whatever you want
* Not registered user can open event description and event list. Ok?
* What does the checkbox 'Alle Events anzeigen' mean? By checking an option you receive a list of events without start and end dates. Why?
* Why is "Spieltagdauer" mandatory field in league creation form?
* You can't see an event on the event list after registration deadline. How should I then see running events?
* Why is the number of teams/players not mandatory? You can create an event without it but you can't join it.
* The user doesn't know who the organiser of an event is. Why not? What if I want to contact this person with some questions?
* No link from "Spielplan"or "Übersicht" to the event = inconvenient 

## Bugs

### 1. Create Rankinglist

#### There is not start and end 
Creating a Rankinglist does not have the Fields Beginning date or End date even though these are shown in the properties later

#### The Label "Anfangswert" is not self-explanatory
At least this Label has to explain what "Anfangswert" means

#### The Name of a event can be infinitely long
When I name the event I can give it a very long name making the list of events unusable

#### The system allows to enter a team number of 10000000000 teams
When you enter an amount of 10000000000 the system crashes


---------------------
#### Not given participation art -> no possibility to join event
Create event without giving participation art explicitly (single player or team). When you open the created event, you see single player chosen by default. But if you try to join event as single player, you receive an error. Registration deadline is valid, the role of user - event organizer. 

#### Checkbox _Show all events_ doesn`t work correctly
Sign in on the platform. Go to _Events_ page. Choose "Show all events" results in error page. When user is signed off, the checkbox works and shows funny events without dates.

#### Registration deadline is not validated
Try to create an event with invalid registration deadline in the past. The event is successfully created but you can't find it on the event list. 

#### All deadlines are in the past -> event is still successful
If you put registration, start and end date in the right order in the past, it still works without giving an error.

### 2. Edit event data 

#### Deadline validation by editing
Trying to edit event's data after registration deadline is possible. Same for start and end date. Not good :(
#### Participation art: first bug
Create an event for single player and join it. Then change participation art to the team. You as a single participant is transformed into a team with your mail as a name (the previous name consisted of name and surname).
#### Participation art: second bug
Create an event without giving a participation art. It works. Then change it to anything and save. It works too. Then try to change it again to none. Results in an error _Teilnahmeform muss ausgefüllt werden_. Why don't I have this error in event creation?

### 3. Join league
#### Joining as a single player isn't consistent
I created some events, where I was obviously an event organizer. First I could join my events, but after some editions, I had no possibility to join my teams (received an error). Still I could join other events, that I didn't organize. Weird.
Then I discovered why and it is even weirder. When the number of teams or players is not given, nobody can join an event. BUT number of players is not a mandatory field in the creation form. Why?
#### Number of players/teams: bug 1
As described, the number of teams doesn't work correctly. If you put there 0, you still can join event. If you put there nothing, you can't. 
#### Number of players/teams: bug 2
If you put 2 in the number of players, you still can join an event even when you third player. But you are not shown in the event info("Uebersicht") or playing schedule.

#### Joining as a team has not been possible by the testing.

### 4. Finish/delete league
#### Delete is buggy
You can always delete an event (when anybody is registered, when registration is over etc.). No validation at all.
#### No possibility to finish event
When end deadline is reached, you still can change everything. 

### 5. Leave league
Leaving league is possible even after registration and start deadline. Basically, you can leave anytime :)

### 6. Playing schedule and event info (PS and EI).
#### No playing schedule for swiss system
#### Event info is weird
I joined my event with two players. In the event info you can both of us with labels "Gewinner 35" and "Gewinner 36". What does it mean? Besides, you see mail addresses of players instead of actual names (participation art - single player). 
#### Editing events doesn't influence PS and EI
I had an event for two single players and three players joined. PS and EI showed two first players. Then I changed the number of players to three. PS and EI remained unchanged. 

### 7. Event winner
**Not testable by now**

## Links
[Workflows](https://drive.google.com/file/d/11GjGfaobO8w-2L1o0Mo39grFHcordCeo/view?usp=sharing)