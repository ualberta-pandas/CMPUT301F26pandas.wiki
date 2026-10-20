# CRC Cards

## MODEL:
<table>
  <thead>
    <tr>
      <th colspan="2">User/Profile</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Knows: Device ID, name, email, phone, profile image, notification preference</li>
          <li>Update profile information and profile image</li>
          <li>Opt in or out of notifications</li>
          <li>Deletes profile</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>ProfileDatabase</li>
          <li>ProfileController</li>
          <li>ImageUploadService</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">Entrant (extends User)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Search and filter campsites</li>
          <li>Join and leave lottery waitlist before draw</li>
          <li>Scan QR codes</li>
          <li>If lottery winner, reserve or decline dates</li>
          <li>Cancel reservation</li>
          <li>View list of active and past reservations</li>
          <li>Rate visited campsites</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>EntrantWaitlistController</li>
          <li>EntrantOfferController</li>
          <li>EntrantCampsiteController</li>
          <li>QRCodeService</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">Owner (extends User)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Register, update, and view owned campsites</li>
          <li>Create and update lotteries</li>
          <li>View waitlists, reservations and booked dates</li>
          <li>Reject reservations</li>
          <li>Set campsite availability dates</li>
          <li>Set capacity for lottery waitlist</li>
          <li>Send messages and notifications to campsite entrants</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>CampsiteController</li>
          <li>LotteryController</li>
          <li>ReservationController</li>
          <li>Notifier</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">Admin (extends User)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Browse campsites, profiles, and images</li>
          <li>Remove policy-violating profiles and images</li>
          <li>Review notification and message logs</li>
          <li>Can act as owner or entrant</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>MessageLog</li>
          <li>NotificationLog</li>
          <li>CampsiteAdminController</li>
          <li>ProfileAdminController</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">Campsite</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Knows: Campsite name, location, available dates, rating, which profile it is owned by</li>
          <li>Provides its details</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Owner</li>
          <li>Location</li>
          <li>Lottery</li>
          <li>CampsiteDatabase</li>
          <li>ImageRecord</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">Location</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Provide campsite geolocation information</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Campsite</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">ProfileDatabase</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Save & load profiles (for entrant, owner, admin)</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>User</li>
          <li>ProfileController</li>
          <li>ProfileAdminController</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">CampsiteDatabase</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Save & load campsites</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Campsite</li>
          <li>CampsiteController</li>
          <li>EntrantCampsiteController</li>
          <li>CampsiteAdminController</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">LotteryDatabase</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Save & load lotteries</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Lottery</li>
          <li>LotteryController</li>
          <li>EntrantWaitlistController</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">ReservationDatabase</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Save & load campsite reservations</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Reservation</li>
          <li>ReservationController</li>
          <li>EntrantOfferController</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">Message</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Knows: sender, receiver, related reservation/lottery, text, timestamp</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Owner</li>
          <li>Entrant</li>
          <li>Notifier</li>
          <li>MessageLog</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">MessageLog</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Stores record of every message that is sent and received between owners & entrants</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Message</li>
          <li>Notifier</li>
          <li>Admin</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">Notification</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Knows: sender, receiver, type, text, timestamp</li>
          <li>Doubles as log entry for admin review</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>User</li>
          <li>Notifier</li>
          <li>NotificationLog</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">NotificationLog</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Stores record of every notification that is sent</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Notification</li>
          <li>Notifier</li>
          <li>Admin</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">ImageRecord</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Stores record of every image that is uploaded</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Campsite</li>
          <li>User</li>
          <li>ImageUploadService</li>
          <li>Admin</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">Lottery</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Knows: campsite, registration period, booking period, status, number of winners</li>
          <li>Holds waitlist and each entrants status</li>
          <li>Reports if active or waitlist full</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Campsite</li>
          <li>Entrant</li>
          <li>LotteryController</li>
          <li>PoolingSystem</li>
          <li>LotteryDatabase</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">Reservation</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Knows: campsite, entrant, booked dates, status</li>
          <li>Knows: if entrant acknowledges campsite rules</li>
          <li></li>
          <li></li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Campsite</li>
          <li>Entrant</li>
          <li>ReservationController</li>
          <li>ReservationDatabase</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## VIEW:
<table>
  <thead>
    <tr>
      <th colspan="2">ProfileScreen</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Shows user profile</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>ProfileController</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">CampsiteListScreen</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Shows campsite search results w/ summaries (name, location, rating)</li>
          <li>Lets entrant search and apply filters</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>EntrantCampsiteController</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">CampsiteDetailsScreen</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Shows campsite details and information</li>
          <li>Lets entrant join active lotterys waitlist</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>EntrantCampsiteController</li>
          <li>EntrantWaitlistController</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">QRScanScreen</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Scans QR code and opens the matching campsite</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>QRCodeService</li>
          <li>CampsiteDetailsScreen</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">EntrantReservationsScreen</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Shows entrants past and active reservations</li>
          <li>Lets entrant cancel reservation</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>ReservationController</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">LotteryResultScreen</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Shows whether entrant won or lost</li>
          <li>Shows campsite availability, rules, and lets winner reserve or decline</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>EntrantOfferController</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">AdminScreen</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Show notification and message logs and image records</li>
          <li>Lets admin remove campsites, profiles, and images</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>CampsiteAdminController</li>
          <li>ProfileAdminController</li>
          <li>NotificationLog</li>
          <li>MessageLog</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">EntrantCampsiteView</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Shows available campsites w/ key attributes and campsites entrant has been selected for</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>EntrantCampsiteController</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">EntrantOfferView</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Shows an offer w/ the campsite’s details and image</li>
          <li>Lets entrant pick dates/accept or decline</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>EntrantOfferController</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">LotteryOwnerScreen</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Shows the campsites that have had, or currently have a lottery. Each lottery includes a status</li>
          <li>Let the owner create a lottery for a campsite. With the attributes: waitlist capacity, registration period, booking period, number of winners</li>
          <li>Show who won, for lotteries in the booking period</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Lottery</li>
          <li>LotteryController</li>
          <li>Owner</li>
          <li>EntrantWaitlistController</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">ReservationsOwnerScreen</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Shows the different reservations, and the users selected for them</li>
          <li>Lets the Owner cancel reservations for each user</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Reservation</li>
          <li>ReservaitonController</li>
          <li>Owner</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">PastReservationsView</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Shows reservations that were past, cancelled, rejected or expired</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>ReservationController</li>
          <li>Reservation</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## CONTROLLER:
<table>
  <thead>
    <tr>
      <th colspan="2">CampsiteController</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Registers, updates and removes owners campsites</li>
          <li>Lists owners campsites and the status of each</li>
          <li>Sets campsite availability</li>
          <li>Provides list of entrants who reserved</li>
          <li>Asks ImageUploadService to upload promo images</li>
          <li>Asks QRCodeService to generate the campsites QR code</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Campsite</li>
          <li>Location</li>
          <li>CampsiteDatabase</li>
          <li>ImageUploadService</li>
          <li>QRCodeService</li>
          <li>Owner</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">QRCodeService</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Generates QR code that links to campsite information</li>
          <li>Decodes scanned QR code into campsite lookup</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Campsite</li>
          <li>QRScanScreen</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">PoolingSystem</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Randomly selects N entrants from a lotterys waitlist (N = # of lottery winners)</li>
          <li>Randomly selects one replacement entrant when someone declines or an offer expires</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Lottery</li>
          <li>LotteryController</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">Notifier</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Sends notification when entrant is selected or not selected or when reservation is rejected or cancelled</li>
          <li>Sends messages to and from owner and entrant</li>
          <li>Respects entrants notification opt-out</li>
          <li>Writes each notification to NotificationLog and message to MessageLog</li>
          <li>Builds CSV confirmation</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Notification</li>
          <li>Message</li>
          <li>NotificationLog</li>
          <li>MessageLog</li>
          <li>User</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">LotteryController</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Creates and updates a lottery from the owners given details</li>
          <li>Provides lottery data so views stay current when lottery is added or its status changes</li>
          <li>Triggers PoolingSystem to draw winners automatically at the end of registration, and again when someone declines or an offer expires</li>
          <li>Asks notifier to send selected and not-selected notifications</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Lottery</li>
          <li>LotteryDatabase</li>
          <li>PoolingSystem</li>
          <li>ReservationController</li>
          <li>Notifier</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">ReservationController</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Creates an offer for each selected entrant</li>
          <li>Expires an offer if the entrant hasn’t responded in time, and asks LotteryController for a replacement</li>
          <li>Handles owner rejection and entrant cancellation</li>
          <li>Provides active, past, and cancelled reservations to entrants and owners</li>
          <li>Asks Notifier to notify entrant when owner rejects or cancels</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Reservation</li>
          <li>ReservationDatabase</li>
          <li>LotteryController</li>
          <li>Notifier</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">ImageUploadService</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Uploads promo and profile images</li>
          <li>Deletes images and creates and removes the matching ImageRecord</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>ImageRecord</li>
          <li>CampsiteController</li>
          <li>ProfileController</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">ProfileController</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Identifies user by device</li>
          <li>Updates and deletes users own profile</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>User</li>
          <li>ProfileDatabase</li>
          <li>ImageUploadService</li>
          <li>ProfileScreen</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">CampsiteAdminController</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Lists and searches campsites for admin to browse</li>
          <li>Removes campsites and their attached promo images</li>
          <li></li>
          <li></li>
        </ul>
      </td>
      <td>
        <ul>
          <li>CampsiteDatabase</li>
          <li>ImageRecord</li>
          <li>Admin</li>
          <li>AdminScreen</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">ProfileAdminController</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Lists and searches profiles for admin to browse</li>
          <li>Removes profiles, profile images, and policy violating users</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>ProfileDatabase</li>
          <li>ImageRecord</li>
          <li>Admin</li>
          <li>AdminScreen</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">EntrantCampsiteController</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Lists, searches, and filters campsites by location, date, and guests</li>
          <li>Provides campsite details</li>
          <li>Records rating and updates campsite rating</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>CampsiteDatabase</li>
          <li>Campsite</li>
          <li>CampsiteListScreen</li>
          <li>CampsiteDetailsController</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">EntrantOfferController</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Provides offer details and available dates to entrant winner</li>
          <li>On accept: checks date conflicts, records chosen dates and the rules acknowledgement, and marks the reservation accepted</li>
          <li>On decline: marks the offer declined and asks LotteryController for replacement</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Reservation</li>
          <li>ReservationDatabase</li>
          <li>LotteryController</li>
          <li>Notifier</li>
          <li>LotteryResultScreen</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="2">EntrantWaitlistController</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>Adds entrant to lottery waitlist, checking registration period and capacity</li>
          <li>Removes the entrant from a waitlist before the draw</li>
          <li>Supports joining and leaving multiple waitlists</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Lottery</li>
          <li>LotteryDatabase</li>
          <li>Entrant</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## TEMPLATE:
<table>
  <thead>
    <tr>
      <th colspan="2">ClassName</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
    <tr>
      <td>
        <ul>
          <li></li>
          <li></li>
          <li></li>
          <li></li>
        </ul>
      </td>
      <td>
        <ul>
          <li></li>
          <li></li>
          <li></li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>
