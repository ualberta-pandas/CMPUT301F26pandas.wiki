# Class Responsibility Cards

October 17th, 2026 - Final Draft was made by Carter Keele and David Ola
October 18th, 2026 - Group made comments about the final draft, draft was revised and turned into Class-Responsibility Cards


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
* Can filter the Campsites by some criteria

**QRCode/QRCodeGenerator** (something with image here)

* Contains image of campsite
* Redirects to the campsite url on the Campsite website

## Controller Classes

**CampsiteRegisterer**

* Register Campsite and specifies the dates
* Upload promo images

**CampsiteOwnerTracker**

* Asks the system to choose people after the week is over
* Monitor progress, access the final list of everyone who reserves
* Can cancel their Campsite and refund the users

**ReserveTracker**

* See updates. Sees if they have been selected for the campsite
* Sees the availability schedule of the campsite
* Rejects or accepts a Campsite

**Notifier**

* Sends a notification to ReserverTracker to notify the user that they were selected
* Receives a rejection notification, and calls the PoolingSystem to select a new CampsiteReserver, and repeats the process

**PoolingSystem**

* Selects five people using FIFO. Communicates with the notifier to notify the
* Has a method to randomly select one person from the waiting list

## Use Case

* CampsiteUser -> QRCodeGeneator -> CampsiteWebsite -> ReserverTracker -> Notifier -> Then can accept it on the CampsiteWebsite
* CampsiteOwner -> CampsiteWebsite -> CampsiteRegistrer -> Database -> CampsiteOwnerTracker
* CampsiteOwnerTracker -> Pooling System -> Notifier -> CampsiteWebsite -> ReserveTracker