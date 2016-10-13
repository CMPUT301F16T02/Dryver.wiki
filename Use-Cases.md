#Use Cases

##Use Case 1:
|Use Case Name       |RiderLookingForRide               |
|--------------------|----------------------------------|
|Participating Actors|Rider                             |
|Goal                |Find a Ride, Arrive at Destination|
|Trigger             |Select "Rider" after Login        |
|Preconditions       |Has Account, Logged In            |
|Postconditions      |Complete ride, arrived at dest.   |
|Exceptions          |Invalid destination, No payment method set, Invalid pickup location, No driver found|

|   |Basic Flow:                                |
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

##Use Case 2:
|Use Case Name       |DriverLookingForRider                     |
|--------------------|------------------------------------------|
|Participating Actors|Driver                                    |
|Goal                |Find a rider to transport to a destination|
|Trigger             |Select "Driver" after Login               |
|Preconditions       |Has Account, Logged in                    |
|Postconditions      |has found and transported rider to destination  |
|Exceptions          |No rider found, no payment method for rider, invalid pickup or dropoff destination|

|      |Basic Flow:                       |
|-----|---------------------|
|1    |User taps "Be a Driver"                     |
|2    |Driver chooses a request from a list                     |
|3    |Driver confirms a request from list|
|4    |Driver and Rider are paired|
|5    |Driver heads to to the pick-up location|
|6    |Rider gets in Driver's vehicle|
|7    |Driver takes Rider to desired drop-off destination|
|8    |Driver confirms ride completion|
|9    |Driver confirms payment was received|