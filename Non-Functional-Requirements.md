The product owners have defined non-functional requirements in addition to the user stories which are regularly added as [issues](https://github.com/hpi-swt2/sport-portal/issues?q=is%3Aopen+is%3Aissue+label%3A%22user+story%22).

When implementing new features the developers should make sure that they – in addition to the acceptance criteria – are fulfilled.

## High Quality Software
User stories that have already been accepted should still fulfill the acceptance criteria after later changes of the system.

## Maintainability
As the system grows new user stories should still be implementable in one sprint (the product owners try to make sure that user stories have similar sizes)

## Performance
The system we are developing is a web application and should therefore be reacting in real-time. There should be no loading times longer than 1s (measured in the HPI Network with 100Mbit/s)

## Usability
There should be no additional documentation, which a user of the system needs to read, in order to be able to use the system.

## Mobile Support
The system should be just as easy to use on mobile devices (tablets and smartphones) as on desktop devices.

## Internationalization
The system should be easy to translate for future developers. The default language should be *German*.

## Security
Of course, the system should protect the users data. Only users who have permissions as defined in the functional requirements should have access to the data according to these permissions.