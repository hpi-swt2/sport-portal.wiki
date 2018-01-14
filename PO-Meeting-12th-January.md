## Agenda
* Customermeeting Protocol
* Collection of all major processes the platform should support
* Testingroutine of Functionality

## Customermeeting Protocol

The protocol of the customer meeting from the 12.1.18 can be found [here](https://github.com/hpi-swt2/sport-portal/wiki/Protokoll-Kundenmeeting-12.01.2018).

## Collection of important processes

The following processes should be supported:

![image](https://user-images.githubusercontent.com/29160369/34904977-4fd3aa50-f850-11e7-87a7-edc5c0376065.png)

## How to test the platform's functionality

Beside the acceptance tests of the responsible PO there should be a second thorough test of all the mayor functionalities.
Therefore to each epic (epics: profile, team, design, league, tournament, rankinglist) another PO is assigned who is responsible for testing all features concerned with this epic.

The assignment is as follows:

| Epic  |    responsible PO     | link to documentation|
|----------|:-------------:|------:|
| Profil | Dimitrii | todo |
| Teams | Marcel | [teams testing] (https://github.com/hpi-swt2/sport-portal/wiki/%5BFunctionality%5D-Teams)|
| Matches | Merlin | [look here](https://github.com/hpi-swt2/sport-portal/wiki/Testing-of-Matches-(not-only-but-primarily)) |
| League | Svitlana |[League testing](https://github.com/hpi-swt2/sport-portal/wiki/Testing-of-Leagues) |
| [Tournament](https://github.com/hpi-swt2/sport-portal/wiki/%5BFunctionality%5D-Tournaments) | Pius | [Docs](https://github.com/hpi-swt2/sport-portal/wiki/%5BFunctionality%5D-Tournaments) |
| Rankinglist | Jonas | [Testing of Rankings](https://github.com/hpi-swt2/sport-portal/wiki/Testing-of-Rankinglists) |



### Testing scope

As tester your are responsible to find bugs and problems concerning your epic.
It is important to focus not only on your own epic but also test functionality of the interaction between multiple others. 
For example as tester of _team_ you need to test the process of joining an event as team, or what happens if you change your email/name in your personal account and whether this is updated on the team page as well.

### Documentation

Your testing needs to be documented in such a form that problems become clear and are easily reproducable for someone else.
As documentation there should be a wiki page for each epic. The page should contain all the tested processes, so someone else can check easily whether something is missing. The Wikipages should be linked [here](https://github.com/hpi-swt2/sport-portal/wiki/Sportify-functionality) and in the table above.

The processes itself should be documented in a process diagram. (Example will follow soon)

All Diagrams should be build using [draw.io](https://www.draw.io/) and the documents should be saved in this [GDrive Folder](https://drive.google.com/drive/folders/1rAFmOwCR_G5l0bv7owSfaCxbI5t4xOaJ). For each epic there should be a separate folder and the diagrams should be named like this: **epic_descriptiveName** example: _team_teamErstellen_
This should be done as soon as possible and we plan to asses the discovered issues in the meeting on sunday.