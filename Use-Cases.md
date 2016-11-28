#Use Cases

### [Use Cases](#use_case_1)
[Use Case 1: CreateAccount](#use_case_1)  
[Use Case 2: Login](#use_case_2)  
[Use Case 3: RiderLookingForRide](#use_case_3)  
[Use Case 4: DriverLookingForRider](#use_case_4)  
[Use Case 5: DriverViewingRequests](#use_case_5)  
[Use Case 6: RiderViewingCurrentRequestStatus](#use_case_6)  
[Use Case 7: ViewPastRides](#use_case_7)  
[Use Case 8: RiderReceivingAcceptedRideNotification](#use_case_8)  
[Use Case 9: RiderCancelsRequest](#use_case_9)  
[Use Case 10: DriverCancelsRequest](#use_case_10)  
[Use Case 11: ViewAccountInfo](#use_case_11)  
[Use Case 12: EditAccountInfo](#use_case_12)  
[Use Case 13: DriverViewingAcceptancesOffline](#use_case_13)  
[Use Case 14: RiderViewingRequestsOffline](#use_case_14)  
[Use Case 15: RiderSendingRequestOffline](#use_case_15)  
[Use Case 16: DriverAcceptingRequestOffline](#use_case_16)  
[Use Case 17: RiderViewsProfileForPossibleDrivers](#use_case_17)  
[Use Case 18: DriverViewsProfileForAcceptedDriver](#use_case_18)  
[Use Case 19: RiderPhonesDriver](#use_case_19)  
[Use Case 20: RiderEmailsDriver](#use_case_20)  
[Use Case 21: RiderRatingDriver](#use_case_20)  
[Use Case 22: DriverSearchingForRequests](#use_case_20)  

##<a name="use_case_1"/>Use Case 1</a>:
|Use Case Name       |CreateAccount|
|--------------------|----------------------------------|
|Participating Actors|User|
|Goal                |Valid account is created|
|Trigger             |User opens app|
|Preconditions       |Does Not Have Account, downloaded and installed app|
|Postconditions      |Account created successfully|
|Exceptions          |Invalid password, invalid username, timeout, other bad responses|

|   |Basic Flow:|
|---|--------------------------------|
|1  |App displays the login screen with a password and username field, and register and submit button|
|2  |User selects register|
|3  |Application displays the register screen asking for relevant information such as name, dirvers license(optional if no intention to drive)|
|4  |User enters required information such as email / pw / name / etc... and submits it|
|5  |Application sends authentication email to user|
|6  |User recieves email prompting them to click the link, They click the link|

##<a name="use_case_2"/>Use Case 2</a>:
|Use Case Name       |Login|
|--------------------|----------------------------------|
|Participating Actors|User|
|Goal                |Login to the application using account|
|Trigger             |User opens app|
|Preconditions       |Has Account, downloaded and installed app|
|Postconditions      |Logged in|
|Exceptions          |Invalid password, invalid username, timeout, other bad responses|

|   |Basic Flow:|
|---|--------------------------------|
|1|App displays the login screen with a password and username field, and register and submit button|
|2|User enters his/her username in the form of email, and their password, then selects submit|
|3|Username/Password are posted to server, response is sent back including relevant info including auth_token|
|4|Application switches view to the main select Driver/Rider application screen, meaning login was successful|

##<a name="use_case_3"/>Use Case 3</a>:
|Use Case Name       |RiderLookingForRide|
|--------------------|----------------------------------|
|Participating Actors|Rider, Driver|
|Goal                |Find a Ride, Arrive at Destination|
|Include             |Login| 
|Trigger             |Select "Rider"|
|Preconditions       |Has Account, Logged In|
|Postconditions      |Complete ride, arrived at dest.|
|Exceptions          |Invalid destination, no payment method set, invalid pickup location, no driver found, lost internet service, Rider cancels request, rider does not accept acceptance|

|   |Basic Flow:|
|---|--------------------------------|
|1  |Rider taps request ride|
|2  |Rider inputs a destination|
|3  |Rider estimates a price they are willing to pay|
|4  |Rider confirms request|
|5  |A driver accepts the Rider's request|
|6  |Rider waits to be picked up at current destination (destination upon confiming request)|
|7  |Driver arrives at Rider's location|
|8  |Rider gets in Driver's car and is driven to destination|
|9  |Rider confirms completion of their request|
|10 |Rider enables payment|

##<a name="use_case_4"/>Use Case 4</a>:
|Use Case Name       |DriverLookingForRider|
|--------------------|------------------------------------------|
|Participating Actors|Driver, Rider|
|Goal                |Find a rider to transport to a destination|
|Include             |Login| 
|Trigger             |Select "Driver" after Login|
|Preconditions       |Has Account|
|Postconditions      |has found and transported rider to destination|
|Exceptions          |No valid license, no rider found, no payment method for rider, invalid pickup or dropoff destination, lost internet service, Rider cancels request, no valid requests found|

|      |Basic Flow:|
|-----|---------------------|
|1    |Driver taps view open requests|
|1    |Driver specifies a search keyword, or uses geolocation to search for request|
|2    |Driver chooses a request from a list|
|3    |Driver confirms a request from list|
|4    |Driver and Rider are paired|
|5    |Driver heads to to the pick-up location|
|6    |Rider gets in Driver's vehicle|
|7    |Driver takes Rider to desired drop-off destination|
|8    |Driver confirms ride completion|
|9    |Driver confirms payment was received|

##<a name="use_case_5"/>Use Case 5</a>:
|Use Case Name       |DriverViewingRequests|
|--------------------|------------------------------------------|
|Participating Actors|Driver|
|Goal                |View all requests and relevant info|
|Include             |Login| 
|Trigger             |Select view all acceptances|
|Preconditions       |"Driver" selected after Login|
|Postconditions      |Correct data displayed|
|Exceptions          |No acceptances found|

|     |Basic Flow:|
|-----|---------------------|
|1    |A popup window appears listing all current acceptances|
|2    |Driver selects a request to view more details|
|3    |View changes to specific acceptance showing cost, locations, etc...|

##<a name="use_case_6"/>Use Case 6</a>:
|Use Case Name       |RiderViewingCurrentRequestStatus|
|--------------------|------------------------------------------|
|Participating Actors|Rider|
|Goal                |View all requests|
|Trigger             |Rider selects view current request|
|Include             |Login|
|Preconditions       |Select "Rider" after Login, has open request|
|Postconditions      |Current request status displayed correctly|
|Exceptions          |No requests, lost internet service, Rider cancels request|

|     |Basic Flow:|
|-----|---------------------|
|1    |Rider taps View Current Request|
|2    |Popup window displays showing whether request has been accepted, viewed, cost, pickup and destination locations. If a driver has been accepted, show map view of driver location|
|3    |If Driver, Rider selects Call or email|
|4    |Email with sepcified message is send to driver, or call is made to driver|

##<a name="use_case_7"/>Use Case 7</a>:
|Use Case Name       |ViewPastRides|
|--------------------|------------------------------------------|
|Participating Actors|Rider, Driver|
|Goal                |View all past requests|
|Include             |Login|
|Trigger             |User selects view past requests|
|Preconditions       |Selected "Rider" or "Driver" after Login|
|Postconditions      |Current request status displayed correctly|
|Exceptions          |No history, lost internet service|

||Basic Flow:|
|-----|---------------------|
|1|Rider or Driver taps on History|
|2|User chooses the Rider tab or Driver tab|
|3|New window appears showing past requests that have been accepted or canceled along with the total cost and time are also displayed.
|4|If Driver, Rider taps on a past request/ride, a new view opens with details and map view.|

##<a name="use_case_8"/>Use Case 8</a>:
|Use Case Name       |RiderReceivingAcceptedRideNotification|
|--------------------|------------------------------------------|
|Participating Actors|Rider|
|Goal                |Be notified when Driver accepts ride |
|Trigger             |User has requested a ride|
|Preconditions       |Has Account, Logged in , Selected "Rider" after Login|
|Postconditions      |User is notified|
|Exceptions          |Ride canceled by driver/rider, lost internet service|

||Basic Flow:|
|-----|---------------------|
|1|Rider has app closed or open|
|2|Driver accepts a existing ride request|
|3|New notification appears on Rider's phone stating ride have been accepted.|

##<a name="use_case_9"/>Use Case 9</a>:
|Use Case Name       |RiderCancelsRequest|
|--------------------|------------------------------------------|
|Participating Actors|Rider, Driver|
|Goal                |Rider cancels existing request |
|Trigger             |Rider wants to cancel a request|
|Preconditions       |Has Account, Logged in , Selected "Rider" after Login, Has open request for ride|
|Postconditions      |Riders request is canceled, Driver is notified|
|Exceptions          |Ride canceled by driver, lost internet service|

||Basic Flow:|
|-----|---------------------|
|1|Rider decides to cancel request|
|2|Rider views current open request|
|3|Rider tapps on the cancel option|
|4|Rider is prompted to confirm their choice|

##<a name="use_case_10"/>Use Case 10</a>:
|Use Case Name       |DriverCancelsRequest|
|--------------------|------------------------------------------|
|Participating Actors|Rider, Driver|
|Goal                |Driver cancels existing accepted request |
|Trigger             |Driver wants to cancel a request|
|Preconditions       |Has Account, Logged in , Selected "Driver" after Login, Has open request for ride|
|Postconditions      |Driver pickup request is canceled, Rider is notified|
|Exceptions          |Ride canceled by Rider, lost internet service|

||Basic Flow:|
|-----|---------------------|
|1|Driver decides to cancel request|
|2|Driver views current open request|
|3|Driver tapps on the cancel option|
|4|Driver is prompted to confirm their choice|

##<a name="use_case_11"/>Use Case 11</a>:
|Use Case Name       |ViewAccountInfo|
|--------------------|------------------------------------------|
|Participating Actors|User|
|Goal                |View Accout Info|
|Include             |Login|
|Trigger             |User selects view past requests|
|Preconditions       |Selected "Rider" or "Driver" after Login|
|Postconditions      |Account Info Displayed Correctly|
|Exceptions          |No history, lost internet service|

||Basic Flow:|
|-----|---------------------|
|1|Rider taps options menu and selects account info|
|2|Applications switches view to account info view.
|3|Application posts request to server for info|
|4|View displays info such as name, email, phone number, default payment method, and license number (smartly displaying sensitive info) Also had buttons for editing said fields|

##<a name="use_case_12"/>Use Case 12</a>:
|Use Case Name       |EditAccountInfo|
|--------------------|------------------------------------------|
|Participating Actors|Rider, Driver|
|Goal                |Change Value in Account Info (New requirement: Driver can add his/her vehicle)|
|Include             |Login, ViewAccountInfo|
|Trigger             |User selects edit button next to account info value|
|Preconditions       ||
|Postconditions      |Account info displayed again with correctly changed info|
|Exceptions          |Invalid input|

||Basic Flow:|
|-----|---------------------|
|1|User inputs new value, e.g. new pw for password, new email for email, new creditcard number etc... and submits it|
|2|App validates input. Sends new verification for email change, check that creditcard is valid etc...|
|3|Edit window closes, and account info is now displayed again with the changed value|

##<a name="use_case_13"/>Use Case 13</a>:
|Use Case Name       |DriverViewingAcceptancesOffline|
|---|---|
|Participating Actors|Driver|
|Goal                |View all requests and relevant info|
|Include             |Login| 
|Trigger             |Select view all acceptances|
|Preconditions       |"Driver" selected after Login, Driver has Lost Internet Connection|
|Postconditions      |Correct data displayed|
|Exceptions          |No acceptances found|

|     |Basic Flow:|
|-----|---------------------|
|1    |A popup window appears listing all acceptances that the driver had at time of disconnect, Offline Tag is Visible|
|2    |Driver selects a request to view more details|
|3    |Editing options are greyed out, as the driver is offline|

##<a name="use_case_14"/>Use Case 14</a>:
|Use Case Name       |RiderViewingRequestsOffline|
|---|---|
|Participating Actors|Rider|
|Goal                |View all requests and relevant info|
|Include             |Login| 
|Trigger             |Select view all requests|
|Preconditions       |"Rider" selected after Login, Rider has Lost Internet Connection|
|Postconditions      |Correct data displayed|
|Exceptions          |No requests found|

|     |Basic Flow:|
|---|---|
|1  |Rider selects t oview their requests|
|2  |All of the Rider's requests since they disconnected are displayed|

##<a name="use_case_15"/>Use Case 15</a>:
|Use Case Name       |RiderSendingRequestOffline|
|---|---|
|Participating Actors|Rider|
|Goal                |View all requests and relevant info|
|Include             |Login| 
|Trigger             |Select view all requests|
|Preconditions       |"Rider" selected after Login, Rider has Lost Internet Connection|
|Postconditions      |Request queued until reconnect, Request sent on reconnect, never reconnect|
|Exceptions          ||

|   |Basic Flow:|
|---|---|
|1  |Rider selects to send request|
|2  |App communicates to the rider that they are offline, and that the request will be sent when they reconnect|
|3  |User enters request info, then submits it|
|4  |When the rider reconnects, request is sent| 

##<a name="use_case_16"/>Use Case 16</a>:
|Use Case Name       |DriverAcceptingRequestOffline|
|---|---|
|Participating Actors|Driver|
|Goal                |View all requests and relevant info|
|Include             |Login| 
|Trigger             |Driver Selects To Accept Request|
|Preconditions       |"Driver" selected after Login, Driver has Lost Internet Connection|
|Postconditions      |Correct data displayed|
|Exceptions          |No requests found, Already accepted on reconnect, never reconnects|

|   |Basic Flow:|
|---|---|
|1  |Driver selects to view requests, it only displays ones since disconnect|
|2  |Driver selects to accept a request|
|3  |App queues acceptance to be sent on reconnect|
|4  |App reconnects|
|5  |Acceptance sent|

##<a name="use_case_17"/>Use Case 17</a>:
|Use Case Name       |RiderViewsProfileForPossibleDrivers|
|---|---|
|Participating Actors|Driver|
|Goal                |View unnacepted driver's profile|
|Include             |Login, Selected Rider, Driver Rating, Vehicle Description| 
|Trigger             |Select request to view drivers|
|Preconditions       |Has made request, request has been accepted|
|Postconditions      |Correct data displayed|
|Exceptions          ||

|   |Basic Flow:|
|---|---|
|1  |List of possible drivers appears|
|2  |Rider selects driver to view profile for|
|3  |App displays profile with contact info|

##<a name="use_case_18"/>Use Case 18</a>:
|Use Case Name       |DriverViewsProfileForAcceptedDriver|
|---|---|
|Participating Actors|Driver|
|Goal                |View all requests and relevant info|
|Include             |Login| 
|Trigger             |Select request to view drivers|
|Preconditions       |Selected Rider, Has made request, request has been accepted, has accepted a driver|
|Postconditions      |Correct data displayed|
|Exceptions          ||

|   |Basic Flow:|
|---|---|
|1  |Select request|
|2  |Select to view driver's profile|
|3  |App displays contact info|

##<a name="use_case_19"/>Use Case 19</a>:
|Use Case Name       |RiderPhonesDriver|
|---|---|
|Participating Actors|Rider, Driver|
|Goal                |Phone Driver|
|Include             |RiderViewsProfileForPossibleDrivers| 
|Trigger             |Select request to view drivers|
|Preconditions       |Has made request, request has been accepted|
|Postconditions      |Correct data displayed|
|Exceptions          ||

|   |Basic Flow:|
|---|---|
|1  |Select phone number|
|2  |Select call|
|3  |App connects opens native call/phone app with phone number filled in|

##<a name="use_case_20"/>Use Case 20</a>:
|Use Case Name       |RiderEmailsDriver|
|---|---|
|Participating Actors|Rider, Driver|
|Goal                |Send email to Driver|
|Include             |RiderViewsProfileForPossibleDrivers| 
|Trigger             |Select request to view drivers|
|Preconditions       |Has made request, request has been accepted|
|Postconditions      |Email sent|
|Exceptions          ||

|   |Basic Flow:|
|---|---|
|1  |Select driver's email address|
|2  |Select send mail|
|3  |Compose emial and send it from tied email address|

# NEW REQUIREMENTS
##<a name="use_case_21"/>Use Case 21</a>:
|Use Case Name       |RiderRatingDriver|
|--------------------|------------------------------------------|
|Participating Actors|Rider|
|Goal                |Rider rates driver|
|Trigger             |Rider selects views completed request|
|Include             |RiderViewsProfileForPossibleDrivers|
|Preconditions       |Completed a request with a driver|
|Postconditions      |Rider gives the driver a rating|
|Exceptions          |lost internet service|

|     |Basic Flow:|
|-----|---------------------|
|1    |Rider taps View Completed Request|
|2    |Popup window displays detail regarding the finished request|
|3    |Rider selects the driver's profile|
|4    |Rider gives the driver a rating|

##<a name="use_case_22"/>Use Case 22</a>:
|Use Case Name       |DriverSearchingForRequests|
|--------------------|------------------------------------------|
|Participating Actors|Driver|
|Goal                |Driver searches for request based on keyword|
|Trigger             |Driver selects the parameter for search (Geo-location, Keyword, KM, Price, Address)|
|Include             |DriverViewingRequests|
|Preconditions       |Driver can see a list of requests|
|Postconditions      |Driver searches/sorts the requests|
|Exceptions          |No requests|

|     |Basic Flow:|
|-----|---------------------|
|1    |Driver selects search parameter|
|2    |Driver enters search value|
|3    |Request list updates accordingly|