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