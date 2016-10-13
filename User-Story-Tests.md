# Testing User Stories

## Requests:

## **US 01.01.01: As a rider, I want to request rides between two locations.**
### Test: 
* Try prompting user for usage of GPS to determine current location.
* If GPS is disabled, use Google maps to allow the user to pick their current location.
* Use google maps to allow the user to pick their destination. 
* Try letting the user input invalid addresses. 

## **US 01.02.01: As a rider, I want to see current requests I have open.**
### Test:
* Try letting the user pick which request view to display (Open, accepted, completed, etc) and see if the correct view is displayed.
* Try it when there are no open requests.
* Try refreshing the list view when the user deletes or creates an open request to see if the list updates. 

## **US 01.03.01: As a rider, I want to be notified if my request is accepted.**
### Test:
* Try letting 1 driver accept the open request.
* Then let more drivers accept the open request to see if more notifications are sent. 
* Try letting drivers accept expired requests (no notifications should be sent). 

## **US 01.04.01: As a rider, I want to cancel requests.**
### Test:
* Try letting the rider cancel open requests.
* Try letting the rider cancel accepted requests.
* Try letting the rider cancel expired requests (Should give error).
* Check the list view to see if canceled requests disappear (as they should).

US 01.05.01
As a rider, I want to be able to phone or email the driver who accepted a request.

US 01.06.01
As a rider, I want an estimate of a fair fare to offer to drivers.

US 01.07.01
As a rider, I want to confirm the completion of a request and enable payment.

US 01.08.01
As a rider, I want to confirm a driver's acceptance. This allows us to choose from a list of acceptances if more than 1 driver accepts simultaneously.


Status

US 02.01.01
As a rider or driver, I want to see the status of a request that I am involved in

User profile

US 03.01.01
As a user, I want a profile with a unique username and my contact information.

US 03.02.01
As a user, I want to edit the contact information in my profile.

US 03.03.01
As a user, I want to, when a username is presented for a thing, retrieve and show its contact information.

Searching

US 04.01.01
As a driver, I want to browse and search for open requests by geo-location.

US 04.02.01
As a driver, I want to browse and search for open requests by keyword.

Accepting
US 05.01.01
As a driver,  I want to accept a request I agree with and accept that offered payment upon completion.

US 05.02.01
As a driver, I want to view a list of things I have accepted that are pending, each request with its description, and locations.

US 05.03.01
As a driver, I want to see if my acceptance was accepted.

US 05.04.01
As a driver, I want to be notified if my ride offer was accepted.



Offline behavior
US 08.01.01
As an driver, I want to see requests that I already accepted while offline.

US 08.02.01
As a rider, I want to see requests that I have made while offline.

US 08.03.01
As a rider, I want to make requests that will be sent once I get connectivity again.


US 08.04.01
As a driver, I want to accept requests that will be sent once I get connectivity again.



Location
US 10.01.01 
As a rider, I want to specify a start and end geo locations on a map for a request.

US 10.02.01 (added 2016-02-29)

As a driver, I want to view start and end geo locations on a map for a request.