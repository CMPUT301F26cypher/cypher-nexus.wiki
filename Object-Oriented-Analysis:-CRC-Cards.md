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

## Image Upload

### CRC 01 - ImageRepository
| Responsibilities | Collaborators |
|---|---|
| Upload images to firebase | FirebaseStorage, CampsiteRepository|
| Remove Image  |  |
| Retrieve uploaded Images| |


### CRC 02 - CampsiteRepository
| Responsibilities | Collaborators |
|---|---|
| Store and Retrieve campsite information | Campsite, ImageRepository|
| Update campsite information and image references  |  |


### CRC 03 - ImageController
| Responsibilities | Collaborators |
|---|---|
| Retrieve list of uploaded images| ImageRepositroy, ImageManagementScreen|
| Handle admin image removal|  |
| Coordinate confirmation and deletion| |

### CRC 04 - ImageManagementScreen
| Responsibilities | Collaborators |
|---|---|
| Display uploaded images for admin view| ImageController|
| Allow admin to select images|  |
| Display selection/removal confirmation| |




