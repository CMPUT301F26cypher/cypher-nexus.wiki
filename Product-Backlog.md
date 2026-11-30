# Product Backlog

**Campsite Reservation System Application**

**Overview:** This backlog contains all 60 numbered user stories supplied in the project description: 26 entrant stories, 24 campsite-owner stories, and 10 administrator stories.

**Planning status:** Story points, risk ratings, and halfway-checkpoint selections are initial proposals for team review. They are not confirmed estimates or release commitments.

## Story points

The Story points express relative effort, complexity, and verification work. The scale is **1, 2, 3, 5, 8**: very small, small, moderate, substantial, and complex respectively. Estimates include the Android Jetpack Compose, Firebase integration, and verification relevant to each story. 

## Risk Implementation

| Level | Meaning |
| :--- | :--- |
| Low | Well-defined work with limited integration or state-change complexity. |
| Medium | Work involving shared data, validation, external components, or coordination with other stories. |
| High | Work involving lottery execution, concurrent booking or waiting-list changes, identity and permissions, deletion effects, or reliable message delivery. |

**Halfway checkpoint:** **Yes** means proposed for release at the halfway checkpoint; **No** means proposed for the final release. A No does not remove a story from scope. Rows follow the supplied story IDs for traceability; they do not prescribe the implementation sequence.

## Entrant — 29 stories

| Story ID | User story | Story points | Risk | Halfway checkpoint |
| :--- | :--- | ---: | :--- | :---: |
| US 01.01.01 | As an entrant, I want to search for campsites. | 3 | Medium | Yes |
| US 01.01.02 | As an entrant, I want to filter campsites by location, date, and number of guests. | 5 | Medium | Yes |
| US 01.01.03 | As an entrant, I want to see a list of campsites based on my filters. | 2 | Low | Yes |
| US 01.01.04 | As an entrant, I want to see campsite summary information, including name, location, maximum occupancy, and rating. | 2 | Low | Yes |
| US 01.01.05 | As an entrant, I want to view the details of a campsite. | 5 | Medium | Yes |
| US 01.01.06 | As an entrant, I want to join an active lottery from the campsite details screen. | 1 | Low | Yes |
| US 01.02.01 | As an entrant, I want to join the waiting list for a campsite lottery. | 5 | High | Yes |
| US 01.02.02 | As an entrant, I want to leave the waiting list for a campsite lottery. | 3 | Medium | Yes |
| US 01.03.01 | As an entrant, I want to receive a notification when I win a campsite lottery. | 5 | High | Yes |
| US 01.03.02 | As an entrant, I want to receive a notification when I lose a campsite lottery. | 2 | Medium | Yes |
| US 01.04.01 | As an entrant, if I win a lottery, I want to see the available dates for which I can reserve the campsite. | 5 | High | Yes |
| US 01.04.02 | As an entrant, if I win a multiple-campsite lottery, I want to choose which campsite to reserve and which dates I want. | 8 | High | No |
| US 01.04.03 | As an entrant, if I win a lottery, I want to decline a reservation if I change my mind or none of the remaining dates work for me. | 3 | Medium | Yes |
| US 01.05.01 | As an entrant, I want to receive confirmation of my campsite reservation. | 5 | High | Yes |
| US 01.05.02 | As an entrant, I want to receive my reservation details through a notification or a downloadable CSV. | 3 | Medium | No |
| US 01.06.01 | As an entrant, I want to view a list of my active reservations. | 3 | Medium | Yes |
| US 01.06.02 | As an entrant, I want to view a list of my past reservations. | 2 | Low | No |
| US 01.07.01 | As an entrant, I want to cancel my campsite reservation. | 5 | High | No |
| US 01.07.02 | As an entrant, I want to receive confirmation of my campsite cancellation through a notification or a downloadable CSV. | 3 | Medium | No |
| US 01.07.03 | As an entrant, I want to update my personal information, such as my name, email, and phone number, on my profile. | 5 | Medium | Yes |
| US 01.08.01 | As an entrant, I want to delete my profile. | 5 | High | No |
| US 01.08.02 | As an entrant, I want to add, update, or remove my profile image.| 5 | High | No |
| US 01.09.01 | As an entrant, I want to be identified by my device so that I do not have to use a username and password. | 5 | High | Yes |
| US 01.10.01 | As an entrant, I want to opt out of receiving notifications. | 2 | Medium | Yes |
| US 01.11.01 | As an entrant, I want to see the app policy and guidelines. | 1 | Low | Yes |
| US 01.12.01 | As an entrant, I want to view campsite details by scanning the promotional QR code. | 5 | Medium | No |
| US 01.13.01 | As an entrant, I want to give a rating for a campsite. | 3 | Medium | No |
| US 01.13.02 | As an entrant, I want to post a review for a campsite. | 3 | Medium | No |
| US 01.14.01 | As an entrant, I want to message the campsite owner for a reservation that I have. | 3 | Medium | No |

## Campsite owner — 25 stories

| Story ID | User story | Story points | Risk | Halfway checkpoint |
| :--- | :--- | ---: | :--- | :---: |
| US 02.01.01 | As a campsite owner, I want to register my campsite with the app. | 3 | Medium | Yes |
| US 02.01.02 | As a campsite owner, I want to provide campsite details, including name, location, description (amenities), maximum occupancy, map location, an optional image, and tags. | 8 | High | Yes |
| US 02.01.03 | As a campsite owner, I want to update details about my campsite. | 3 | Medium | No |
| US 02.01.04 | As a campsite owner, I want to view the details of my campsite. | 2 | Low | Yes |
| US 02.02.01 | As a campsite owner, I want the system to generate a unique QR code that links to the campsite details. | 3 | Medium | No |
| US 02.03.01 | As a campsite owner, I want to view a list of my campsites. | 2 | Low | Yes |
| US 02.04.01 | As a campsite owner, I want to list my campsite in a lottery for a certain period. | 5 | Medium | Yes |
| US 02.04.02 | As a campsite owner, I want to list multiple campsites in a lottery for a certain period. | 5 | High | No |
| US 02.04.03 | As a campsite owner, I want to set a registration period. | 3 | Medium | Yes |
| US 02.04.04 | As a campsite owner, I want to set a booking period. | 3 | Medium | Yes |
| US 02.04.05 | As a campsite owner, I want to set the number of lottery winners. | 2 | Medium | Yes |
| US 02.04.06 | As a campsite owner, I want to update my campsite lottery listing. | 5 | High | No |
| US 02.04.07 | As a campsite owner, I want to optionally set a capacity for my lottery waiting list. | 3 | High | No |
| US 02.04.08 | As a campsite owner, I want be able to list multiple campsites with other campsite owners in a lottery for a certain period. | 3 | Medium | No |
| US 02.05.01 | As a campsite owner, I want the system to automatically draw winners after the registration period ends. | 8 | High | Yes |
| US 02.06.01 | As a campsite owner, I want to view the currently booked dates for my campsite. | 3 | Medium | Yes |
| US 02.07.01 | As a campsite owner, I want to view a list of active reservations. | 3 | Medium | Yes |
| US 02.07.02 | As a campsite owner, I want to view a list of past reservations. | 2 | Low | No |
| US 02.07.03 | As a campsite owner, I want to view a list of cancelled reservations. | 2 | Low | No |
| US 02.08.01 | As a campsite owner, I want to reject a reservation. | 5 | High | No |
| US 02.09.01 | As a campsite owner, I want to view a list of entrants who have joined the waiting list for my campsite lottery. | 3 | Medium | Yes |
| US 02.10.01 | As a campsite owner, I want to send notifications to entrants who have joined the waiting list for my campsite lottery. | 5 | High | No |
| US 02.10.02 | As a campsite owner, I want to view a list of all notifications I have sent. | 3 | Medium | No |
| US 02.11.01 | As a campsite owner, I want entrants to confirm that they have read the campsite rules and policies before confirming their reservation. | 3 | Medium | Yes |
| US 02.12.01 | As a campsite owner, I want to message a user who is reserving my campsite. | 5 | High | No |

## Admin — 12 stories

| Story ID | User story | Story points | Risk | Halfway checkpoint |
| :--- | :--- | ---: | :--- | :---: |
| US 03.01.01 | As an admin, I want to remove registered campsites. | 5 | High | No |
| US 03.02.01 | As an admin, I want to remove profiles. | 5 | High | No |
| US 03.03.01 | As an admin, I want to remove images. | 3 | Medium | No |
| US 03.04.01 | As an admin, I want to browse campsites. | 3 | Medium | Yes |
| US 03.05.01 | As an admin, I want to browse profiles. | 3 | Medium | No |
| US 03.06.01 | As an admin, I want to browse uploaded images so that I can remove them if necessary. | 3 | Medium | No |
| US 03.07.01 | As an admin, I want to remove campsite owners who violate the app policy. | 8 | High | No |
| US 03.08.01 | As an admin, I want to review logs of all notifications. | 3 | Medium | No |
| US 03.09.01 | As an admin, I want to remove campsite ratings that violate app policy.| 6 | Medium | No |
| US 03.10.01 | As an admin, I want to remove campsite reviews that violate app policy.| 6 | Medium | No |
| US 03.11.01 | As an admin, I want to be able to act as a campsite owner and/or entrant using my administrator profile. | 5 | High | No |
| US 03.12.01 | As an administrator, I want to review logs of all messages from campsite owners to entrants who reserved their campsite. | 3 | Medium | No |

## Proposed release allocation

| Role | Total stories | Total points | Halfway stories | Halfway points | Final-release stories | Final-release points |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Entrant | 29 | 107 | 18 | 62 | 8 | 34 |
| Campsite owner | 25 | 92 | 13 | 48 | 11 | 41 |
| Administrator | 12 | 53 | 1 | 3 | 9 | 38 |
| **Total** | **66** | **252** | **32** | **113** | **28** | **113** |

The halfway proposal focuses on the single-campsite reservation flow: campsite registration and details, search and filtering, lottery setup, waiting-list entry and withdrawal, automatic drawing, win/loss notifications, available dates, reservation confirmation, and active reservation records. It also includes entrant profile updates, device identification, notification preferences, policy viewing, rules acknowledgement, and administrator campsite browsing. The remaining stories are allocated to the final release. 

Story-point estimates, risk ratings, and release allocations will be reviewed with the team and updated as requirements and implementation progress evolve.

