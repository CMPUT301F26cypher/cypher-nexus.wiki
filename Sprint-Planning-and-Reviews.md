## SPRINT 1:
### GENERAL NOTES
-Main Menu Linkint to all functionality

-Set android studio project up github

-Make Spreadsheet for product backlog to better track stories

## SPRINT 2:
### GENERAL NOTES
-Assign User stories to each memeber

-Restructure Storyboard

-Create issues on Github using user stories for better clarity 

## SPRINT 3:
### GENERAL NOTES
-Have navigation fully functional

-Create needed screen files

## Juan
What I said I was working on: 
	
Connect the creation of the qr and the scanner of the qr with the firebase, get rid of the fakeRepository and connect with the firebase. 
	
What I did: 
- US 02.01.01 - Implemented the creation of campsites and connected it with Firebase. (AddCampsiteScreen.kt, CampsiteController.kt, CampsiteRepository.kt)
- US 02.01.02 - Added the campsite information like name, location, description, amenities, maximum occupancy, map coordinates, and tags. (Campsite.kt, AddCampsiteScreen.kt)
- US 02.01.03 - Implemented the option to edit and update campsite information in Firebase. (AddCampsiteScreen.kt, CampsiteController.kt)
- US 02.01.04 - Added a screen where owners can see the details of their campsites. (OwnerCampsiteDetailsScreen.kt)
- US 02.02.01 - Connected the QR code generation with Firebase, so each campsite has its own QR code. (QRCodeScreen.kt, QRCodeManager.kt)
- US 02.03.01 - Implemented the list of campsites for the owner, getting the information from Firebase. Also added the option to delete campsites. (OwnerCampsiteScreen.kt, CampsiteRepository.kt)
- US 01.12.01 - Connected the QR scanner with Firebase, got rid of the FakeRepository, and made it open the campsite details after scanning the QR code. (QRCodeScannerScreen.kt, EntrantCampsiteDetailsScreen.kt)
- Also configured the Android emulator to use my computer camera instead of the virtual camera to test the QR scanner, and the scanner worked, but I still need to configurate that it works for every person.


## Elizabeth
What I said I was working on:

Create account screen, setting up login, setting up differences between the roles.

CreateAccountScreen.kt
- Users can create an account as a regular user(entrant) or a campsite owner
- They need to put their name, email, phone, and password
- Password must be > 8 characters

Role.kt
- An enum class that holds the types of roles (Entrant, Owner, Admin)

AdminCampsiteBrowseScreen.kt US 03.04.01 
- Admins can browse campsites
- It will show the campsite name, ID, location, and description

elizScreenTesting.kt
- A personal thing i made to test my own screens.


UserRepository.kt  US 01.09.01
- Made it so it works with firebase
- Store user info (name, email, phone, deviceI, profile image, and if they have notifications enabled
- User device ID is remembered, so they can log in without an email or password after creating their account

OwnerWaitingListScreen.kt US 02.09.01
- Owners can view who is in the waiting list for the lottery


ProfileScreen.kt US 01.07.03 & US 01.08.01
- Users can edit their profile info (name, email phone)
- The edited info will be updated in firebase
- Users have the option to delete their profile,
- Their info gets deleted from the fire base as well

PolicyGuidelineScreen.kt US 01.11.01
- When users create an account, they will see the policy & guidelines
- They must click “I have read and accept” before they can create their account

## Cesar

-US 01.01.02
-US 01.01.03
-Set up Firebase integration
-Implemented Reservation repository and updated to match current availability schedule structure
-Implemented Campsite controller
-Implemented campsite list screen for search
-Implemented campsite repository
-progress towards unifying duplicate classes (campsite, campsite repository)