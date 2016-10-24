# Storyboard & App Mock-up
## Diagram of Layout Flow; Summary of Major Dialogs (Subject to Change)
![](http://i.imgur.com/ERqrogf.png)
[View Source ](http://i.imgur.com/ERqrogf.png)
![](http://i.imgur.com/YNJJt7X.jpg)
[View Source ](http://i.imgur.com/YNJJt7X.jpg)

##The storyboard presented here details:
1. The user opening the app.
2. Registering for a new account as rider.
3. Checking their profile.
3. Requesting a ride to have it be accepted by multiple drivers.

## Slide 1: Opening page
### This is the page that displays when the app opens. The user will be able to either register for a new account, or sign in with their pre-existing account
**Layout Functionalities:**
* Pressing "Sign In" will prompt the user to sign in (Not covered in this storyboard, we are assuming new user). 
* Pressing back will exit the app.
* Pressing "Get Started" will send the user account registration 
![](https://i.imgur.com/YHlMMEl.jpg)

### User presses "Get Started" and proceeds to slide 2
***

## Slide 2: Account Registration 
### This page allows the user to create an account by entering the required information
**Layout Functionalities:**
* User can enter text in each of the text fields.
* All text fields must be filled. 
* Pressing back will warn the user their input will not be saved and take the user back to slide 1.
* Pressing "Done" will send the user to Slide 3.
![](http://i.imgur.com/IzjaR8D.png)

### User enters all information and presses "Done" and proceeds to slide 3
***


## Slide 3: Picking Between Rider and Driver
### This page allows the user to choose whether they want to be a rider or driver
**Layout Functionalities:**
* Pressing back will take the user back to slide 2.
* User can pick to be either a driver or rider (This can be changed later) and will take the user to slide 4.
![](https://i.imgur.com/gOPYuK1.png)

### User presses "Request a ride?" and proceeds to slide 4
***

## Slide 4: User Profile
### This page displays the user's profile
**Layout Functionalities:**
* User can view and edit their profile. 
* Pressing back will exit the app. 
* User can navigate to different views with the menu bar.
![](https://i.imgur.com/Fb1ibXp.png)

### User presses top menu "request" and proceeds to slide 5
***

## Slide 5: Empty Request View
### This page displays the menu ("Profile", "Request", and "Status") as well as display all of the user's requests
**Layout Functionalities:**
* User can view their requests and sort them according to various criteria set by the user (Top right corner, 3 bars icon).
* User can click on a request and view more information regarding that request.
* User can navigate to different views with the menu bar.
* Pressing back will exit the app. 
* User can create new requests by pressing the "plus" button.
![](https://i.imgur.com/X0ognDK.png)

### User presses "plus" button to create a new request and proceeds to slide 6
***

## Slide 6: Map View
### This page allows the user to pick their current location and destination
**Layout Functionalities:**
* Pressing the "GPS" icon can locate the user's current location
* Pinching and stretching the map will zoom in and out respectively. 
* Pressing any location will set the user's destination
* Pressing back will leave the map view without saving any progress.
* Pressing the top right forward arrow will take the user to request summary.
![](https://i.imgur.com/vOYsTTN.png)

### User presses top right forward arrow to get a request summary and proceeds to slide 7
***

## Slide 7: New Request Summary
### This page presents the user with information regarding their current location, destination, time, price etc. 
**Layout Functionalities:**
* Pressing back will cancel the request.
* Pressing "Change Time" will allow the user to change pick up time (Otherwise default time will be used)
* **Have not decided an implementation for default time, this will come**
* **Have not decided a functionality for top right 3 bar icon, this will come**
* Pressing back will take the user back to the map view. 
* Pressing the check mark will finalize the request. 
![](https://i.imgur.com/WsycMB6.png)

### User presses the check mark and gets back to the request view, but this time with an open request displayed. Proceed to slide 8
***

## Slide 8: New Request View
### Now there is an open request that is displayed. It is the request the user just opened. 
**Layout Functionalities:**
* Same functionality as before but now the user can click on the request and view more information.
* The request list item will let the user know the current status of the request.
![](https://i.imgur.com/9XGK1z4.png)

### User waits and 4 drivers accept the request. Proceed to slide 9
***

## Slide 9: New Request View
### Now the open request displays a different status icon (This time letting the user know drivers have accepted the request).
**Layout Functionalities:**
* Same functionality as before but now the user can click on the request and view more information.
![](https://i.imgur.com/kqnQEhf.png)