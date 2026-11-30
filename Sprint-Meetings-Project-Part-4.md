Sprint 1 (Nov.18 - Nov.24):

Alex:
- US 02.04.01 - list campsite in lottery for certain period
- US 02.05.01 - automatically draw winners after lottery period ends
- US 02.04.07 - set capacity for lottery waiting list (optionally)
- US 01.01.06 - join an active lottery from campsite details screen
- geolocation stuff
- 

Dom:
- US 01.05.01 - As an entrant, I want to receive confirmation of my campsite reservation
- US 03.03.01 - As an admin, I want remove images.
- US 03.06.01 - As an admin, I want to browse uploaded images so I can remove them if necessary 
- US 03.08.01 - As an admin I want to review logs of all notifcations
- Fix Campsite Image Upload (optional image upload on creation and can change or remove picture upon editing campsite)


Elizabeth:
- US 02.09.01 - need to fix this, it didnt get added to the navcontroller
- US 03.04.01 - make it less ugly
- US 01.08.02 - add this to the edit profile screen
- US 03.11.01 - make it so admins can change their role after their acc is created

Juan: 
- US 01.01.04 —  View campsite summary - As an entrant, I want to see campsite summary information including name, location, maximum occupancy, and rating.
- US 01.01.05 — View campsite details - As an entrant, I want to see details of a campsite.
- US 01.01.01 — Search for campsites - As an entrant, I want to search for campsites.

Arpit:
- US 02.04.03 As a campsite owner, I want to set a registration period.
- US 02.04.04 As a campsite owner, I want to set a booking period.
- US 02.04.06 As a campsite owner, I want to update my campsite lottery listing.
- US 02.07.01 As a campsite owner, I want to view a list of active reservations.
- US 02.07.03 As a campsite owner, I want to view a list of cancelled reservations.
- US 02.08.01 As a campsite owner, I want to reject a reservation.

Cesar:
- US 02.10.02: Owner can see all notifications they have sent
- US 01.04.02: If multiple campsite lotteries are won, entrant can choose which to reserve



Sprint 2 (Nov.24 - Nov.30):

General things:
- Sign out button
- Browse Campsites Details button being at weird orientation?
- should Admins be able to remove other Admins?
- QR Scan page has nothing
- Profile page has nothing
- would be good to show on campsite details for a lottery what days are available for registration

Alex:
- fix the way My Campsites (to follow the way it is on figma)
- are there other ramifications from the delete lottery that need to be accounted for?
- need to make sure the an owner can make a new lottery for a campsite thats already had a completed one before, need to make sure this can't happen until booking period is over?
- would be nice to make the ui for pick a campsite match the My Lotteries
- redraw screen when join lottery is pressed so it can update
- Owner lotteries screen needs update
- Owner campsite screen needs booking

Dom:
- Add inbox feature 
- Finish Admin Profile Review and Removal
- Implement Inbox feature (Messaging)
- US 03.12.01 As an admin, I want to review logs of all messages from campsite owners to entrants who reserved their campsite.
- US 01.05.02 As an entrant, I want to receive reservation by notification or downloadable CSV. 
- US 01.07.02 As an entrant, I want to receive confirmation of my campsite cancellation by notification or downloadable CSV. method to create csv
- US 01.14.01 As an entrant, I want to message the campsite owner for a reservation that I have. 
- US 02.12.01 As a campsite owner, I want to message a user who is reserving my campsite. 


Elizabeth:
- US 03.01.01: Admins can remove registered campsites
- US 03.10.01, US 03.09.01, US 03.07.01: Admins can remove campsite reviews, ratigns, and owners, that violate the appy policy

**Arpit:**

* Entrant Reservations (Frames 61–65): Active / Past lists, View Campsite, and Cancel with a popup
  * US 01.06.01, US 01.06.02: Entrant can view active and past reservations
  * US 01.07.01: Entrant can cancel a reservation
  * US 01.07.02: Entrant gets a cancellation confirmation by notification
* Real-date calendar (replaces May 2027) for both owner and entrant
  * Shared calendar with month arrows: CalendarDates, MonthCalendar, AvailabilitySchedule, AvailabilityRepository
  * Owner Availability screen (Frames 22–23), also used by Update Lottery (Frames 26, 28)
  * Entrant booking calendar switched to real dates (Frames 56–57); cancel and reject give the nights back
* Removed the old May 2027 demo screens (AvailabilityScreen, EntrantBookingScreen, ReservationController)
* Fixed Update Lottery: Cancel on the calendar no longer flashes the Add Lottery screen
* Removed the TEMP "Add test reservations" button before submission

Cesar:
- Fixed profile page
- Implemented sign out button for all roles
- Made login first screen and unified colour scheme with the rest of the app
- Fixed browse campsites' details button's position
- Made lottery details visible for entrant
- Made reservation dates visible for entrant
- Fixed save image button position and colour for owner
- Implemented entrant view and owner view for admin accounts 