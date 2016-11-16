# Testing User Stories

### [Requests](#requests_l)
[US 01.01.01](#01.01.01)  
[US 01.02.01](#01.02.01)  
[US 01.03.01](#01.03.01)  
[US 01.04.01](#01.04.01)  
[US 01.05.01](#01.05.01)  
[US 01.06.01](#01.06.01)  
[US 01.07.01](#01.07.01)  
[US 01.08.01](#01.08.01)  
[US 01.09.01](#01.09.01)  
[US 01.10.01](#01.10.01)  
[US 01.11.01](#01.11.01)  
### [Status](#status_l)
[US 02.01.01](#02.01.01)  
### [User Profile](#profile_l)
[US 03.01.01](#03.01.01)  
[US 03.02.01](#03.02.01)  
[US 03.03.01](#03.03.01)  
[US 03.04.01](#03.04.01)   
### [Searching](#searching_l)
[US 04.01.01](#04.01.01)  
[US 04.02.01](#04.02.01)  
[US 04.03.01](#04.03.01)  
### [Accepting](#accepting_l)
[US 05.01.01](#05.01.01)  
[US 05.02.01](#05.02.01)  
[US 05.03.01](#05.03.01)  
[US 05.04.01](#05.04.01)  
### [Offline Behavior](#offline_l)
[US 08.01.01](#08.01.01)  
[US 08.02.01](#08.02.01)  
[US 08.03.01](#08.03.01)  
[US 08.04.01](#08.04.01)  
### [Location](#location_l)
[US 10.01.01](#10.01.01)  
[US 10.02.01](#10.02.01)  


# <a name="requests_l"/>Requests</a>:

## **<a name="01.01.01"/>US 01.01.01</a>: As a rider, I want to request rides between two locations.**
### Test: 
* Try prompting user for usage of GPS to determine current location.
* If GPS is disabled, use Google maps to allow the user to pick their current location.
* Use google maps to allow the user to pick their destination. 
* Try letting the user input invalid addresses. 
* Try letting the user input the same address for current location and destination.
* Try letting the user input destinations that are outside the selected city or impossible/unrealistic to reach by vehicle.

## **<a name="01.02.01"/>US 01.02.01</a>: As a rider, I want to see current requests I have open.**
### Test:
* Try letting the user pick which request view to display (Open, accepted, completed, etc) and see if the correct view is displayed.
* Try it when there are no open requests.
* Try letting some open requests expire and see if they show up in the current open requests list. 
* Try refreshing the list view when the user cancels or creates a new open request and see if the list updates. 

## **<a name="01.03.01"/>US 01.03.01</a>: As a rider, I want to be notified if my request is accepted.**
### Test:
* Try letting 1 driver accept the open request.
* Then let more drivers accept the open request to see if more notifications are sent. 
* Try letting drivers accept expired requests (Not permitted, therefore no notifications). 

## **<a name="01.04.01"/>US 01.04.01</a>: As a rider, I want to cancel requests.**
### Test:
* Try letting the rider cancel open requests.
* Try letting the rider cancel accepted requests.
* Try letting the rider cancel expired requests.
* Check the list view to see if canceled requests disappear (as they should).

## **<a name="01.05.01"/>US 01.05.01</a>: As a rider, I want to be able to phone or email the driver who accepted a request.**
### Test:
* Try letting users sign up without email or phone (should give error).
* Try letting users view other user's profile page and see if their email or phone number is displayed while in the request "object".

## **<a name="01.06.01"/>US 01.06.01</a>: As a rider, I want an estimate of a fair fare to offer to drivers.**
### Test:
* Try calculating the distance between the rider's current location and destination and calculating the fare from that information (Related to user story [US 01.01.01](#01.01.01)).
* Try the above with different algorithms.

## **<a name="01.07.01"/>US 01.07.01</a>: As a rider, I want to confirm the completion of a request and enable payment.**
### Test: 
* Let the user select their payment option when editing their profile.
* Try letting the rider select nothing for their payment method (should give error). 
* Try letting the driver view the rider's profile and see if their payment method is displayed correctly.

## **<a name="01.08.01"/>US 01.08.01</a>: As a rider, I want to confirm a driver's acceptance. This allows us to choose from a list of acceptances if more than 1 driver accepts simultaneously.**
### Test:
* Let 1 driver accept an open request, check the list size.
* Let more drivers accept an open request, check the list size.
* Then, Let some drivers cancel their acceptance, check the list size.  
* Try interacting with the list and see if the driver's profile opens up when their spot is clicked.

## **<a name="01.09.01"/>US 01.09.01</a>: As a rider, I should see a description of the driver's vehicle.**
###Test:
* Enter a sample driver's vehicle description
* Accept a request from the sample driver
* Check to see if the description matches the sample driver

## **<a name="01.10.01"/>US 01.10.01</a>: As a rider, I want to see some summary rating of the drivers who accepted my offer.**
###Test:
* Create a sample list of drivers with a given rating and summary.
* Check to see if the summary list is accurate.

## **<a name="01.11.01"/>US 01.11.01</a>: As a rider, I want to rate a driver for his/her service (1-5).**
###Test:
* Accept a ride from a driver
* Upon completion the rating activity should be available.
* Check the driver to see if the rating completed properly


# <a name="status_l"/>Status</a>

## **<a name="02.01.01"/>US 02.01.01</a>: As a rider or driver, I want to see the status of a request that I am involved in**
### Test:
* Let the rider successfully create a new open request, check the status of rider through the request object.
* Let a driver accept the request, check status again. 
* Let the rider select a driver, check status again.
* Try letting the rider cancel the request, check status again.
* Let an open request expire, check status again. 

# <a name="profile_l"/>User Profile</a>

## **<a name="03.01.01"/>US 03.01.01</a>: As an user, I want a profile with an unique username and my contact information.**
### Test:
* Try letting the user leave the username field empty.
* Try letting 2 users input the same username.
* Try letting the user leave the contact information field empty.

## **<a name="03.02.01"/>US 03.02.01</a>: As an user, I want to edit the contact information in my profile.**
### Test:
* Try letting the user leave the contact information field empty.
* Try letting the user view another user's profile and see if the option to edit becomes available.
* Try letting the user exit the edit page without saving their edits.
* Once the user edits their profile, check preexisting requests and see if the user's profile has reflected the changes from another user's view. 

## **<a name="03.03.01"/>US 03.03.01</a>: As a user, I want to, when a username is presented for a thing, retrieve and show its contact information.**
### Test:
* Try clicking on an user in the context of a request (In a list of drivers, or a rider who created the request) and see if the correct information is displayed.
* Change the user's profile and attempt clicking on the user again to see if the changes are reflected. 

## **<a name="03.04.01"/>US 03.04.01</a>: As a driver, in my profile I can provide details about the vehicle I drive.**
###Test:
* Create a new driver profile.
* Input desired vehicle properties in the creation option.
* Check the created driver's vehicle description for equality.

# <a name="searching_l"/>Searching</a>

## **<a name="04.01.01"/>US 04.01.01</a>: As a driver, I want to browse and search for open requests by geo-location.**
### Test:
* Create some open requests with differing addresses.
* Let the driver set his/her location of interest (Assuming the address is valid like in user story [US 01.01.01](#01.01.01)).
* See if the correct requests are displayed.

## **<a name="04.02.01"/>US 04.02.01</a>: As a driver, I want to browse and search for open requests by keyword.**
### Test:
* Try letting the driver search by address.
* Try letting the driver search by landmarks or city names. 
* Try letting the driver search by time of pickup. 
* Try letting the driver search by distance. 
* Try letting the driver search by status of request. 
* Try letting the driver search by method of payment. 
* Try letting the driver search by all, or blank. 

## **<a name="04.03.01"/>US 04.03.01</a>: As a driver, I should be able to filter request searches by price per KM and price.**
###Test:
* TODO


# <a name="accepting_l"/>Accepting</a>

## **<a name="05.01.01"/>US 05.01.01</a>: As a driver,  I want to accept a request I agree with and accept that offered payment upon completion.**
### Test:
* Try letting the driver click on an open request and check if the necessary information is displayed with respect to all parties involved in the request. 
* Try letting the driver accept a request and try changing the rider's payment method (Should not be permitted). 

## **<a name="05.02.01"/>US 05.02.01</a>: As a driver, I want to view a list of things I have accepted that are pending, each request with its description, and locations.**
### Test:
* Try letting the driver accept some open requests.
* Let some of the riders accept the driver.
* Change list view mode to requests the driver has accepted and pending, see if list view populates correctly

## **US <a name="05.03.01"/>US 05.03.01</a>: As a driver, I want to see if my acceptance was accepted.**
### Test:
* Let the driver accept an open request.
* Let the rider cancel the request.
* Let the rider pick the driver. 
* Let the rider pick a different driver.

## **<a name="05.04.01"/>US 05.04.01</a>: As a driver, I want to be notified if my ride offer was accepted.**
### Test:
* Same test cases as [US 05.03.01](#05.03.01)

# <a name="offline_l"/>Offline Behavior</a>

## **<a name="08.01.01"/>US 08.01.01</a>: As an driver, I want to see requests that I already accepted while offline.**
### Test:
* Try letting the driver find some open requests.
* Turn off connectivity and let the driver accept the open requests.
* Turn list view to offline and see if the correct requests populate the list.

## **<a name="08.02.01"/>US 08.02.01</a>: As a rider, I want to see requests that I have made while offline.**
### Test:
* Try letting the rider make some requests while online.
* Turn off connectivity, and try letting the riders make some requests while offline
* Turn list view to offline and see if the correct requests populate the list.

## **<a name="08.03.01"/>US 08.03.01</a>: As a rider, I want to make requests that will be sent once I get connectivity again.**
### Test:
* Same steps as [US 08.02.01](#08.02.01), but turn on connectivity, change list view to online and see if the correct requests populate the list.

## **<a name="08.04.01"/>US 08.04.01</a>: As a driver, I want to accept requests that will be sent once I get connectivity again.**
### Test:
* Same steps as [US 08.01.01](#08.01.01), but turn on connectivity, change list view to online and see if the correct requests populate the list.

# <a name="location_l"/>Location</a>

## **<a name="10.01.01"/>US 10.01.01</a>: As a rider, I want to specify a start and end geo-locations on a map for a request.**
### Test:
* Same test as [US 01.01.01](#01.01.01)

## **<a name="10.02.01"/>US 10.02.01</a> (added 2016-02-29): As a driver, I want to view start and end geo-locations on a map for a request.**
### Test: 
* Try letting a driver click on an open request.
* Try letting the driver click on the address within the current city.