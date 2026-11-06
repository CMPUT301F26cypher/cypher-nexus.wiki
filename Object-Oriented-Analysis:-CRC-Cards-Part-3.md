## MODELS

### User
| Responsibilities | Collaborators |
|---|---|
| Holds user ID| Role|
| Holds name, phone, email| |
| Holds assigned role| |
| Holds image uri| |

### Role
| Responsibilities | Collaborators |
|---|---|
| Define roless: Entrant, Owner, Admin| User |

### Campsite
| Responsibilities | Collaborators |
|---|---|
| Holds campsite ID| |
| Holds owner ID| |
| Holds location| |
| Holds description||
| Holds rules||
| Holds campsite images||

### Lottery 
| Responsibilities | Collaborators |
|---|---|
| Holds status|LotteryRepository|
| Holds number of winners||
| Holds capacity||
| Holds startTimestamp||
| Holds endTimestamp||
| Holds campsite reference||
| Holds campsiteID||
| Holds waiting list||
| Holds winners of lotteries||

### Reservation
| Responsibilities | Collaborators |
|---|---|
| Holds entrant ID| |
| Holds campsite ID||
| Holds reservation ID||
| Holds reservation status||
| Holds occupied dates||

### AvailabilitySchedule
| Responsibilities | Collaborators |
|---|---|
| Holds available days| |
| Holds unavilable days||
| Holds booked dates for a campsite||

### Notification
| Responsibilities | Collaborators |
|---|---|
| Holds timestamp|Notification Repository|
| Holds message||
| Holds sender ID||
| Holds receiver ID|
| Holds notificaiton ID||

### Actions
| Responsibilities | Collaborators |
|---|---|
| Define available actions | Permissions|
| Provide action constants for specific user roles||

### Permissions
| Responsibilities | Collaborators |
|---|---|
| Determines what actions each role can make| Role |
| Check to see if user role permits aciton| Action |
| Defines actions allowed for each role||

### CampsiteRepository
| Responsibilities | Collaborators |
|---|---|
| Saves new campsites to firebase| Campsite|
| store campsite information into firebase||
| Edit existing campsite records||
| Delete campsites records||
| Gather campsites by ID||
| Gather campsites by owner||

### Reservation Repository
| Responsibilities | Collaborators |
|---|---|
| Stores reservations and availibility schedule| Reservation|
| Gathers reservations and availability schedules| AvailabilitySchedule|
| Maintains reservations status changes| FirebaseFirestore|
| Update Reservation records| |
| Update campsite availability to account for new reservations| |

### LotteryRepository
| Responsibilities | Collaborators |
|---|---|
| Stores lotteries and waiting lists| Lottery|
| Gathers lotteries and waiting lists|FirebaseFirestore|
| Gathers active lotteries asspcoated with campsites|  |


### ImageRepository
| Responsibilities | Collaborators |
|---|---|
| Upload image reference to firebase| FirebaseFirestore | 
| Gather specific image references| UserRepository | 
| When images are uploaded from device sort into campsite images and user profile images| CampsiteRepository| 

### NotificationRepository
| Responsibilities | Collaborators |
|---|---|
| Save notification records in firebase| Notification |
| Gather notifications records based off userID | FirebaseFirestore|
| Gather all notifications||

## CONTROLLERS
### UserController
| Responsibilities | Collaborators |
|---|---|
| Identifies users by device | User |
| Initializes default role | Role |
| Manages current sessions and screens| UserRepository |
| Coordinates user profile updates, inlcuding name, email, profile image, phone number | ImageRepository|

### CampsiteController
| Responsibilities | Collaborators |
|---|---|
| Register new campsites| Campsite |
| Ensure required campsite information is provided| CampsiteRepository |
| Handle campsite updates|  |
| Handle campsites deletion||

### ReservationController
| Responsibilities | Collaborators |
|---|---|
| Create campsite reservations| User |
| Confirm correct booking dates and campsite availbililty| Campsite|
| Check guest eligibility and reservation permissions| Permissions |
| Allow guests to decline reservation opportunity | Reservation|
| Gather active and confirmmed reservations| ReservationRepository|

### QRCodeManager
| Responsibilities | Collaborators |
|---|---|
| Validate QR code content||
| Generate QR code images||
| Create the content for QR code| |
| Get Campsite ID from QR code||

### NotificationController
| Responsibilities | Collaborators |
|---|---|
| Send notifications to users| NotificationRepository|
| Check notfication preferences | User|
| Display notifictions on device| |
| Gather received notfications| |
| Gather sent notifications if owner||
| Gather all notifications for admin view||

## VIEWS

### WelcomeScreen
| Responsibilities | Collaborators |
|---|---|
|Display main menu and navigation||
| Allows user to navigate to campsite management||
| Allows user to navigate to policies and test menu||

### OwnerCampsiteScreen
| Responsibilities | Collaborators |
|---|---|
| Display owner's campsites| Campsite |
| Allows owner to add campsite| |
| Allows owner to remove campsite||
| Select campsites to view specific details||

### OwnerCampsiteDetailsScreen
| Responsibilities | Collaborators |
|---|---|
| Display campsite information| Campsite|
| Display campsite image| |
| Display amenities and max occupancy||
| Option to see QR code||

### LotteryScreen
| Responsibilities | Collaborators |
|---|---|
| Display lottery setup| Lottery|
| Lottery Draw| LotterRepository|
| Owners can set end date of lottery and winners| |
| Add users to the lottery waiting list| |
| Run lottery and display winners||

### AvailabilityScreen
| Responsibilities | Collaborators |
|---|---|
| Display campsite availability calendar| AvailabilitySchedule|
| Allow selection of specific dates| |
| Mark selected dates as available or unavailable||
| Save or discard change made| |

### QRCodeScannerScreen
| Responsibilities | Collaborators |
|---|---|
| Open QR code scanner| GMSBarcodeScanning|
| Read Scanned QR code| |
| pass QR code data to QRCodeManager||

### QRCodeScreen
| Responsibilities | Collaborators |
|---|---|
| Generate QR code for campsite| QRCodeManager|
| Display QR code and campsite name| |

### ProfileScreen
| Responsibilities | Collaborators |
|---|---|
| Display user profile information| User |
| Allows uers to edit profile information| |
| Save updated profile information| |
| Confirm profile deletion | |


