## Pooling System

### CRC 01 - PoolingSystem

| Responsibilities | Collaborators |
| ---------------- | ------------- |
|Manages the flow of the pooling system|  OwnerSelectCampsite|

### CRC 02 - OwnerSelectCampsite

| Responsibilities | Collaborators |
| ---------------- | ------------- |
|Allows an owner to select one of their campsites to begin a draw| PoolingSystem, UserData|

### CRC 03 - EntrantLottery

| Responsibilities | Collaborators |
| ---------------- | ------------- |
|Randomly draws 5 entrants. If less than 5 entrants simply select all entrants. Communicate to entrants that they have been selected | PoolingSystem, OwnerSelectCampsite, WaitingList|

### CRC 04 - WaitingList

| Responsibilities | Collaborators |
| ---------------- | ------------- |
|The list of entrants to a specific campsites lottery| PoolingSystem, EntrantLottery|

## Availability Schedule

### CRC 01 — Campsite

| Responsibilities | Collaborators |
| ------------- | ------------- |
| Store campsite details, owner, rules and policy. Link its schedule and reservations. | AvailabilitySchedule, Reservation, ReservationController |

### CRC 02 — AvailabilitySchedule

| Responsibilities | Collaborators |
| ------------- | ------------- |
| Track available and booked dates. Validate selected dates and protect existing bookings. | Campsite, Reservation, ReservationController, ReservationRepository |

### CRC 03 — Reservation

| Responsibilities | Collaborators |
| ------------- | ------------- |
| Store the entrant, campsite, dates and reservation status. Record rules acknowledgement. | Campsite, AvailabilitySchedule, ReservationController, ReservationRepository |

### CRC 04 — ReservationController

| Responsibilities | Collaborators |
| ------------- | ------------- |
| Coordinate availability edits, booking, decline, cancellation and rejection. Request confirmation delivery. | Campsite, AvailabilitySchedule, Reservation, ReservationRepository |

### CRC 05 — ReservationRepository

| Responsibilities | Collaborators |
| ------------- | ------------- |
| Load and save schedules and reservations. Prevent conflicting or duplicate bookings. | Campsite, AvailabilitySchedule, Reservation, ReservationController |


## QR Code Scanning

### CRC 01 — QR Code

| Responsibilities | Collaborators |
|---|---|
| Identify associated campsite. Access campsite details. Generate unique QR code. | Campsite |

### CRC 02 — Campsite

| Responsibilities | Collaborators |
|---|---|
| Store information about campsites. Provide campsite information. | None |

### CRC 03 — Entrant

| Responsibilities | Collaborators |
|---|---|
| Scan QR code. View campsite details. | QR Code, Campsite |

### CRC 04 — CampsiteOwner

| Responsibilities | Collaborators |
|---|---|
| Manage campsites. View/access lottery. Access promotional code. | Campsite, QR Code, Lottery |

### CRC 05 — Lottery

| Responsibilities | Collaborators |
|---|---|
| Manage lottery status. Maintain registration activity. | None |

## Firebase Integration

### CRC 01 - CampsiteRepository
| Responsibilities | Collaborators |
|---|---|
| Save and retrieve campsite information | Campsite |
| Update or delete campsite on request | CampsiteController |
| Convert documents in firestore to Campsite objects| FirebaseFirestore |
| Listen for campsite changes |  |

### CRC 02 - ReservationRepository
| Responsibilities | Collaborators |
|---|---|
| Save and retrieve availability schedules | Reservation |
| Update stored reservation information and status | AvailabilitySchedule |
| Convert documents in firestore to Reservation objects| ReservationController |
| Listen for reservation changes | FirebaseFirestore |

## Image Upload

### CRC 01 - ImageRepository
| Responsibilities | Collaborators |
|---|---|
| Upload images to Firebase storage| FirebaseStorage |
| Remove references of uploaded image | FirebaseFirestore |
| Get reference of uploaded image| |

### CRC 02 - CampsiteRepository
| Responsibilities | Collaborators |
|---|---|
| Store and retrieve campsite information | Campsite |
| Update campsite information and image references  | ImageRepository |

### CRC 03 - ImageController
| Responsibilities | Collaborators |
|---|---|
| Request uploaded images for image gallery browsing| ImageRepository |
| Control admin image removal requests| |
| Coordinate image removal| |

### CRC 04 - UserProfileController 
| Responsibilities | Collaborators |
|---|---|
| Controls entrant profile image selection| ImageRepository|
| Coordinate updating the entrant's profile image reference| UserRepository |
| Request profile image uploads| |

### CRC 05 - CampsiteController 
| Responsibilities | Collaborators |
|---|---|
| Controls selection of campsite images| ImageRepository|
| Request campsite image uploads and updates| |

## Multi-User Interaction

### CRC 01 - User
| Responsibilities | Collaborators |
|---|---|
| Knowing the device ID and name| Role|
| Knows its set of roles| AuthService |
| Reports what role it currently has| Permissions|

### CRC 02 - Entrant
| Responsibilities | Collaborators |
|---|---|
| Default role give to a user| AuthService|
| can browse, join and leave waitlists, reserve| |
| cant access admin actions| Permissions|

### CRC 03 - User
| Responsibilities | CampsiteOwner |
|---|---|
| Register and update their campsite| AuthService|
| View and update campsite details| |
| Create and update lotteries, waitlists, and reservations| Permissions|
|Can't access admin actions| Permissions|

### CRC 04 - Role
| Responsibilities | Collaborators |
|---|---|
| Names each kind of action in the system| User|
| Lets a user have more than one role| |

### CRC 05 - Administrator
| Responsibilities | Collaborators |
|---|---|
| is granted; the user can't chose to be an admin| AuthService|
| can browse and remove campsites, profiles, images, and owners| Permissions|
| can review logs| Permissions|
| can act as an owner and/or entrant with the same profile||

### CRC 06 - AuthService
| Responsibilities | Collaborators |
|---|---|
| Identifies the user by deivce| User|
| Creates a new user with the entrant role at first| UserRepository|
| Loads the user's role after identification| Role|
| Gives or revokes a role||
| Knows the current user and current role for the session||

### CRC 07 - Permissions
| Responsibilities | Collaborators |
|---|---|
| Knows which roles can perform what actions| Role|
| Makes sure that an owner can only edit their own campsite| Campsite|
| The place where you can change access rules||

### CRC 08 - UserRepository
| Responsibilities | Collaborators |
|---|---|
| Saves and loads the users and their role set| User|
| Finds a user by device ID| AuthService|

## MODELS

### User
| Responsibilities | Collaborators |
|---|---|
| Holds user ID| UserRepository|
| Holds name, phone, email| Role|
| Holds assigned role| |
| Holds image url| |

### Role
| Responsibilities | Collaborators |
|---|---|
| Define roless: Entrant, Owner, Admin| User |

### Campsite
| Responsibilities | Collaborators |
|---|---|
| Holds campsite ID| CampsiteRepository |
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
| Holds status|LotteryRepository|

### Notification
| Responsibilities | Collaborators |
|---|---|
| Holds timestamp|Notification Repository|
| Holds message||
| Holds sender ID||
| Holds receiver ID|
| Holds notificaiton ID||


