Here you will find the results of league testing. Modelled workflows are attached to the Links section.

## Open questions
* Make "Sportart" as a dropdown in creation form? Otherwise, you can put there whatever you want
* Not registered user can open event description and event list. Ok?
* What does the checkbox 'Alle Events anzeigen' mean? By checking an option you receive a list of events without start and end dates. Why?
* Why is "Spieltagdauer" mandatory field in league creation form?
* You can't see an event on the event list after registration deadline. How should I then see running events?

## Bugs

### 1. Create league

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
 

## Links
[Workflows](https://drive.google.com/file/d/11GjGfaobO8w-2L1o0Mo39grFHcordCeo/view?usp=sharing)