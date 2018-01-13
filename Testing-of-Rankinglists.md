Testing was performed on 13th January on dev. Here you will find the results. Modelled workflows are attached to the Links section.

## Open questions
*Is it sensible to have Rankinglists with 0 teams?

-------------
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

#### When I create a Rangliste I don't have to fill out the number of teams
When I do this I can still join the team but get an error when doing so 


### 2. Edit event data 



### 3. Join Rankinglist/Event
#### Joining as a event with large text or large number of teams is not possible 
When doing this with another account it gives a error message

#### When a rankinglist has 0 teams I can still join it

#### Joining as a team is not possible


### 4. Finish/delete league
#### Delete is buggy
You can always delete an event (when anybody is registered, when registration is over etc.). No validation at all.
#### No possibility to finish event
When end deadline is reached, you still can change everything. 

### 5. Leave league
Leaving league is possible even after registration and start deadline. Basically, you can leave anytime :)

### 6. Playing schedule and event info (PS and EI).
#### No playing schedule due to an error


### 7. Event winner
**Not testable by now**

## Links
[Workflows](https://drive.google.com/file/d/11GjGfaobO8w-2L1o0Mo39grFHcordCeo/view?usp=sharing)