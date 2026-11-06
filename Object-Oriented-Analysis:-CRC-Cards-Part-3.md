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
| Holds entrant ID| ReservationRepository|
| Holds campsite ID||
| Holds reservation ID||
| Holds reservation status||
| Holds occupied dates||

### AvailabilitySchedule
| Responsibilities | Collaborators |
|---|---|
| Holds available days| ReservationRepository|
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