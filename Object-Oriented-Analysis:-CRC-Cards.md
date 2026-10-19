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

### 3.  QR Code Scanning

| Class | QR Code |
|---|---|
| Responsibilities | Identify associated campsite<br>Access campsite details<br>Generate unique QR code |
| Collaborators | Campsite |

### CRC 02 — Campsite

| Class | Campsite |
|---|---|
| Responsibilities | Store information about campsites<br>Provide campsite information |
| Collaborators | None |

### CRC 03 — Entrant

| Class | Entrant |
|---|---|
| Responsibilities | Scan QR code<br>View campsite details |
| Collaborators | QR Code, Campsite |

### CRC 04 — Campsite Owner

| Class | Campsite Owner |
|---|---|
| Responsibilities | Manage campsites<br>View/access lottery<br>Access promotional code |
| Collaborators | Campsite, QR Code, Lottery |

### CRC 05 — Lottery

| Class | Lottery |
|---|---|
| Responsibilities | Manage lottery status<br>Maintain registration activity |
| Collaborators | None |