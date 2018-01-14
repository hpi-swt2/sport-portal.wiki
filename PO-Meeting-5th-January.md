# PO Meeting Protocol of the 05.01.2018

## Agenda

* recap from the last customer meeting
* plan next sprint: What needs to be done to finish the project/ essential tasks?
* presentation
* customer meeting planning
* Arian meeting planning
 

## Customer meeting resume

* display existing events with tile like optic(event needs an image)
* filter events on event list page (Sportart/ Einzel, Teamsport)
* private events: not display in event list but in dashboard 
* playing schedule should be easily printable
* print playing schedule
  * Use CSS to make a special layout for printing(no pdf export necessary)
* calculation of playing schedule
  * automatical calculate them after the playing schedule
  * can be manually done by organizer as well
* unified process for team and single player login
* order/ structure fields in event creation better
* no strict deadlines for entering match results
* after the end an event should be archived 
  * organizer archives/finishes his event explicitly
  * winner is crowned
  * not editable any more

## next sprint

* Tile design for event list
  * events need a picture (lower priority) upload picture on event page not event creation process
* event list filter
* event list
  * struture in join/running/finished

![image](https://user-images.githubusercontent.com/29160369/34611450-d86c1838-f225-11e7-96b9-98665207fa97.png)


## Other TODOS

* Name for the plattform
* OpenID as primary login 
* Profile Image should load immeadiatly after upload 
* Generic ontact information field rather than just telegram
* after changing your profile and saving it you enter a useless user information page with only the name
* change password is unintuitive (name password to new password)
* join button for organizer seems to bee missing in leagues
* make icons for actions (show, edit, delete)
* create impressum
* add player who signed up with OpenID to tea: mail requires uni-potsdam.de (unintuitive)
* teams: add player is unintuitive
* event details should be displayed nicer (kachel style?)
* player names rather than mail adresses should be displayed in playing schedule
* after editing a match we should come back to the playing schedule
* mail confirmation for new accounts?
* why is every singel user added to the teamlist after joining an event?
* when checking the all events checkbox an error occures






## Other plans for next weeks

* long customer walk through -> let them use and test the software
* meeting with Arian 

## Presentation

![image](https://user-images.githubusercontent.com/29160369/34613439-1ed01a42-f22e-11e7-9f0e-64b9b1b42f2c.png)


## Questions

* What to do with the the match configuration?
  * customer wants them in the event creation form.
* Whats the state of the Notification system?
  * 
* What about official and private leagues?
  * wont make official leagues (ask customer)
* Whats the state of the date finding?
  *
* What happens with events after their completion?
  * organizer sets them finished
* What about event analytics? (KO Tree)
  * low proority
* What about badges?
  * no time
* Whats the state of the admin role?
  * admin needs to be able to edit all events
* Whats the progress of the mobile version?
  * looks good
* Whats with multiple organizers per event?
  * needs to be done
* What happens when you delete an Event? (what if its running? inform Users? )
  * send all participants an email
* Dashboard
* Search filters for event list
* What about joining? (Queue, selection by organizer?)
  * in working progr
* Customer wanted game day to be "shiftable" to enshure all matches are played
  * organizer can edit dates for game days (following gamedays will be adjusted) 
* how are participants informed about their matches?
* How are courts booked?
* Process of entering game results: confirmation by organizer/ other player? or only the organizer enters them
* calender export integration ICAL?
* date finder for teams? 
  * all members need to agree
* Template events?
* Rankkings - do all players start at zero when they join
* export of playingschedule as PDF
* global portal statistics
* history of all event participations for an player

### Questions for Arian
- Final presentation
  - who is the target group
  - what should be included
  - discuss existing ideas
- sprint planing

### Next customer meeting
[Customer Meeting preparation](https://github.com/hpi-swt2/sport-portal/wiki/Kundentreffen)
