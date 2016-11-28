# Release Planning

#### Overview:
 - [Part 3](#part3)
 - [Part 4](#part4)
 - [Part 5](#part5)
 - [Part 6](#part6)

**We will be using GitHub Issues for delegation and setting deadlines of individual tasks / subtasks.**

Here you will find the release plan for the major use cases and user stories that need to be done for the project.

# <a name="part3"></a> Part 3 
## What to get done before *Part 3* (October 24, 2016):

* UML Diagram
* Object oriented analysis
* Write the "Shell" for main classes, objects, interfaces, and activities
* Write user stories tests according to their confirmation already defined in the "User Story Tests" page
* Address TA feedback and concerns

### If time permits:
* Code the XML according to the app's UI design 

### Weekly Release Plan Before Part 3:
* **October 17 - October 24**
* UML Diagram
* Address TA feedback and concerns 

***

# <a name="part4"></a> Part 4 

## What to get done before *Part 4* (November 14, 2016):
### Produce working prototype for use cases:
1. **CreateAccount**
2. **Login**
3. **ViewAccountInfo**
4. **EditAccountInfo**
5. **RiderLookingForRide**
6. **DriverLookingForRider**

**Essential User Stories to be completed for part 4**  
### US 01.01.01
* As a rider, I want to request rides between two locations.

### US 01.02.01
* As a rider, I want to see current requests I have open.

### US 01.03.01
* As a rider, I want to be notified if my request is accepted.

### US 01.04.01
* As a rider, I want to cancel requests.

### US 01.06.01
* As a rider, I want an estimate of a fair fare to offer to drivers.

### US 01.07.01
* As a rider, I want to confirm the completion of a request and enable payment.

### US 02.01.01
* As a rider or driver, I want to see the status of a request that I am involved in

### US 03.01.01
* As a user, I want a profile with a unique username and my contact information.

### US 05.01.01
* As a driver,  I want to accept a request I agree with and accept that offered payment upon completion.

### US 05.03.01
* As a driver, I want to see if my acceptance was accepted.

### US 05.04.01
* As a driver, I want to be notified if my ride offer was accepted.

### US 08.01.01
* As an driver, I want to see requests that I already accepted while offline.

### US 08.02.01
* As a rider, I want to see requests that I have made while offline.

### US 10.01.01
* As a rider, I want to specify a start and end geo locations on a map for a request.

### US 10.02.01
* As a driver, I want to view start and end geo locations on a map for a request.


* Unit testing for above use cases
* Completed XML design according to UI layout completed in Part 2
* Documentation (Javadocs) 
* Address TA feedback and concerns

### If time permits:
Any parts delegated to part 5

### Weekly Release Plan Before Part 4:
* **October 24 - October 31**
* ~~US 01.02.01~~
* ~~US 01.04.01~~
* ~~US 02.01.01~~
* ~~US 03.01.01~~
* ~~US 08.01.01~~
* ~~US 08.02.01~~
* **October 31 - November 7**
* ~~US 01.01.01~~
* ~~US 01.06.01~~
* ~~US 10.01.01~~
* ~~US 10.02.01~~
* **November 7 - November 14**
* ~~US 01.03.01~~ 
* ~~US 01.07.01~~
* ~~US 05.01.01~~
* ~~US 05.03.01~~
* ~~US 05.04.01~~ 

***

# <a name="part5"></a> Part 5 

## What to get done before *Part 5* (November 28, 2016):

**Essential User Stories to be completed for part 5**
* **November 14 - November 21**  
* ~~US 01.05.01~~
* ~~US 01.08.01~~
* ~~US 03.02.01~~
* ~~US 03.03.01~~
* **November 21 - November 28**
* ~~US 1.10.01~~
* ~~US 1.11.01~~
* ~~US 03.04.01~~
* US 04.01.01
* ~~US 04.02.01~~
* ~~US 04.03.01~~
* ~~US 05.02.01~~
* US 08.03.01
* US 08.04.01

**Optional User Stories**  
**Requirements cluster 1 (We Chose This One):**  
* US 1.09.01 (car details)
As a rider, I should see a description of the driver's vehicle.

* US 03.04.01 (car details)
As a driver, in my profile I can provide details about the vehicle I drive.

* US 04.03.01 (price search)
As a driver, I should be able filter request searches by price per KM and price.

* US 1.10.01 (ratings)
As a rider, I want to see some summary rating of the drivers who accepted my offers.

* US 1.11.01 (ratings)
As a rider, I want to rate a driver for his/her service (1-5).

**Requirements cluster 2:**
* US 1.09.01 (car details)
As a rider, I should see a description of the driver's vehicle.

* US 03.04.01 (car details)
As a driver, in my profile I can provide details about the vehicle I drive.

* US 04.03.01 (price search)
As a driver, I should be able filter request searches by price per KM and price.

* US 04.04.01 (addresses)
As a driver, I should be able to see the addresses of the requests.
 
* US 04.05.01 (addresses)
As a driver, I should be able to search by address or nearby an address.

# <a name="part6"></a> Part 6 

### Current Status: BETA
### Release plan for Part 6:
Below are some requirements we would implement, given a 6th iteration of the project.

Profiles:
 - Implement profile pictures
 - Implement picture gallery for vehicles.

Requests:
 - Implement multi-stop requests when choosing start and end points on the map.
 - Add multiple users to a ride.
 - Add fare splitting with other riders

UI:
 - Add styling and design to the UI for better look and feel.