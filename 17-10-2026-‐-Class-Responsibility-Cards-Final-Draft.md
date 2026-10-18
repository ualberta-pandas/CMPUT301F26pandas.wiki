# Class Responsibility Cards

## Data/Model Class

**CampsiteUser**

* Search and filter campsites
* Join and leave lottery waitlist before draw
* Scan QR codes
* If lottery winner, reserve or decline dates
* Cancel reservation
* View list of active and past reservations
* Rate visited campsites

**CampsiteOwner**

* Register, update, and view owned campsites
* Create and update lotteries
* View waitlists, reservations and booked dates
* Reject reservations
* Set campsite availability dates
* Set lottery window
* Set capacity for lottery waitlist
* Send messages and notifications to campsite entrants

**Admin**

* Browse campsites, profiles, and images
* Remove policy-violating profiles and images
* Review notification and message logs
* Can act as an owner and entrant

**CampsiteDatabase**

* Save and load campsites
* Listen for real-time updates

**Location**

* Provide geolocation for campsites

**Campsite**

* Provide details about campsite

## View Class

**CampsiteWebsite**

* Users see the campsite, the number of days left in the lottery, and an option to join the campsite
* Can filter