One of the many functions of this systems is *tournaments*. [Wikipedia](https://en.wikipedia.org/wiki/Tournament) describes them as follows:

> A tournament is a competition involving a relatively large number of competitors, all participating in a sport or game. More specifically, the term may be used in either of two overlapping senses:
>
> 1. One or more competitions held at a single venue and concentrated into a relatively short time interval.
> 2. A competition involving a number of matches, each involving a subset of the competitors, with the overall tournament winner determined based on the combined results of these individual matches. These are common in those sports and games where each match must involve a small number of competitors: often precisely two, as in most team sports, racket sports and combat sports, many card games and board games, and many forms of competitive debating. Such tournaments allow large numbers to compete against each other in spite of the restriction on numbers in a single match.

In our system tournaments are an event type. This means there are events of the type tournaments which have tournament specific options and a specific process.

## Testing
This section describes the result of a test testing the tournaments functionality on the 13. January 2018. The test is oriented around the basic event process given by the customer.

Every test, if possible, if performed as follows:
1. The basic process is done (e.g. create event)
2. The environment is changed to check if this influences the result (e.g. joining and event and then changing username)
3. This is repeated with four roles: **organiser of the event**, **logged-out user**, **logged-in user** and the **admin**

### Results/Issues
#### Creating
* I can set a deadline that is in the past
* I can still edit the event after the deadline has past

#### Joining
* When joining an event as an admin, I can join the team multiple times – so that the admin is also listed as an participant multiple times.
* The admin can join a team tournament as a single-player
* Joining with a team is still not possible

#### Schedule
* If there are less than two participants it is not possible to view the schedule (*Spielplan*) with any role
* The overview is **not** viewable if there is only **one** participant
* The schedule has to be calculated before the overview is visible –> meaning after every change to the event (joining, leaving, changing options) the schedule needs to be opened before I can open the overview without an error

#### Planning a game
There is no special functionality to plan a game.

#### Reservation
This function is not supported yet.

#### Results
* When entering the result of a game, I can view the match and change the teams who have played against each other and the score.
* It is not clear what the difference between *Score* and *Points* is (where points can be directly edited in the schedule and influences the next game day)
* As the opponent I could **not** verify the result
* Since results can be entered before the deadline has ended, a user can leave the event after results for the user have been added –> this leads to an error of the overview page
* It is also possible to leave the event after the deadline has passed –> the same errors can occur
* I can edit the results of matches I did not participated in – even if I am **not** logged in

#### Evaluation
Right now only the first and second place are visible after all results have been entered