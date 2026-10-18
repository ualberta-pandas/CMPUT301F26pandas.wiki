# Controller Classes

**CampsiteRegisterer**
Register Campsite and specifies the dates
Upload promo images

**CampsiteOwnerTracker**
Asks the system to choose people after the week is over
Monitor progress, access the final list of everyone who reserves
Can cancel their Campsite and refund the users

**ReserveTracker**
See updates. Sees if they have been selected for the campsite
Sees the availability schedule of the campsite
Rejects or accepts a Campsite

**Notifier**
Sends a notification to ReserverTracker to notify the user that they were selected
Receives a rejection notification, and calls the PoolingSystem to select a new CampsiteReserver, and repeats the process

**PoolingSystem**
Selects five people using FIFO. Communicates with the notifier to notify the
Has a method to randomly select one person from the waiting list