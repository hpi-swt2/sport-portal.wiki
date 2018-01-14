## Matches:
### test-modes
* logged out user (most of the time I only used this role because it was sufficient to make all changes)
* logged in user
* Event participant
* Match participant
* Event organizer
* admin
 
## Tested walkflow: (tested matches of League, Tournament and Rankinglist)
* 1 visit a match page from the event page
* 2 edit data of a match from there:
	* 2.1 Place
	* 2.2 score
	* 2.3 date
	* 2.4 participants

## observations while testing	
### Rankinglist(RL) matches:
* no match data accessible/ editable from the detailed RL page because you cannot create a new match for now ("zum Spielplan" doesnt work)
* back button is not working as it should (try going from detailed event page to a participants page and from that twice back via the "Zurück"-button. You should get to the all events page but you get back to the players-page) <- already known bug that occurs all over the plattform (in the other events as well) I know

### League matches:
* 1 is possible, return to eventpage impossible
* data is editable before the event start, thats okay I guess
* teams cannot be empty
* non numeral score is set to zero...
* no way from match back to Spielplan except "bearbeiten" and then "Abbrechen"
* deleting the last game in a league deletes the whole league (adding of matches is not possible...)
* changing players in a match is possible, doesn't change Overview nor participant list 

### Tournament matches:
* (logged out)accessing the schedulepage from the detailed event page in an empty T. causes an error.
* (logged in)joining a T after the deadline is possible
* (logged in)joining Ts in with no amount of Teams set causes an error...
* (logged out)schedule for <=1 persons is unaccessible
* (logged out): overview error after changing the players in a match (works again after changing it back to normal)
* overview crashes if player joined and schedulepage wasn't visited yet (probably triggers recalc); leaving and reentering does the same...
* deleting a match over the match page deletes the whole tournament   
* f@g is no valid email...
* more players can join a toernament than its limit
