# Camply — Halfway Checkpoint Implementation Plan for Part 3

**Project:** Camply  
**Checkpoint:** Part 3 — November 6, 2026  
**Scope:** 27 of 60 user stories (15 entrant, 12 owner)

## 1. Overview

For Part 3, we will implement the core functionality of Camply through a complete single campsite lottery and reservation flow.

The application will allow campsite owners to register campsites and create lotteries. Entrants will be able to discover campsites, join lotteries, receive lottery results, and confirm reservations.

Our goal is to demonstrate a working Android application with Firestore persistence and functional interactions between entrants and campsite owners.

Development will follow the recommended implementation order below. Stories within the same phase can be developed in parallel, and independent functionality can be started earlier.

Shared Firestore models should be established early to support parallel development. Sample Firestore records can also be used during development before the corresponding features are integrated.

## 2. Planned Implementation Flow

The following table outlines the planned functionality, responsible user stories, and recommended implementation order.

| Phase | Functionality | User Stories |
|---|---|---|
| **1. Foundation** | **User Setup:** New users complete profile setup and are automatically recognized when reopening Camply. | `01.09.01` — Device identification and persistent user profiles. |
| **2A. Campsite Registration** | **Owner:** Register campsites, provide details and rules, and view registered campsites. | `02.03.01` — Owner campsite list.<br><br>`02.01.02` — Campsite details form and rules.<br><br>`02.01.01` — Register and save campsite.<br><br>`02.01.04` — View saved campsite details. |
| **2B. Campsite Discovery** | **Entrant:** Search, filter, and view campsites. | `01.01.01` — Search campsites.<br><br>`01.01.02` — Filter by location, date, and guests.<br><br>`01.01.03` — Display filtered results.<br><br>`01.01.04` — Display campsite summaries.<br><br>`01.01.05` — View campsite details. |
| **3. Lottery Creation** | **Owner:** Create a single campsite lottery with registration dates, booking dates, available stay dates, and winner count. | `02.04.01` — Create lottery and define available stay dates.<br><br>`02.04.03` — Registration period.<br><br>`02.04.04` — Booking period.<br><br>`02.04.05` — Winner count. |
| **4. Lottery Participation** | **Entrant:** Join or leave an active lottery waitlist. | `01.02.01` — Join and save waitlist entry.<br><br>`01.01.06` — Join from campsite details.<br><br>`01.02.02` — Leave waitlist. |
| **5A. Lottery Drawing** | **System:** Automatically select winners when registration ends and save results. | `02.05.01` — Automatic winner selection. |
| **5B. Notifications** | **Entrant/Owner:** Display lottery results and notification history through the shared notification screen. | `02.10.02` — Shared notification screen and owner notification history.<br><br>`01.03.01` — Winning notifications.<br><br>`01.03.02` — Losing notifications. |
| **6. Reservation Booking** | **Entrant:** Winners view available dates, acknowledge campsite rules, and confirm or decline their opportunity. | `01.04.01` — Lottery management and single campsite booking.<br><br>`02.11.01` — Rules acknowledgement.<br><br>`01.04.03` — Decline opportunity. |
| **7. Reservation Management** | **Entrant/Owner:** Entrants receive confirmation, and both roles can view active reservations. | `01.05.01` — Reservation confirmation.<br><br>`01.06.01` — Entrant active reservations.<br><br>`02.07.01` — Owner active reservations. |

## 3. Firestore Persistence

Firestore will store the main application data required for the halfway flow.

| Data | Purpose |
|---|---|
| **Users** | User identities, profile information, and roles. |
| **Campsites** | Campsite details, ownership, location, and rules. |
| **Lotteries** | Associated campsites, registration periods, booking periods, available stay dates, and winner counts. |
| **Lottery Entries** | Entrant participation and lottery results. |
| **Notifications** | Lottery results, reservation confirmations, and notification history. |
| **Reservations** | Confirmed reservations, selected dates, campsites, and associated entrants. |

All saved information must remain accessible when the application is closed and reopened.

Reservation confirmation must prevent overlapping bookings for the same campsite.

## 4. Shared Screen Responsibilities

The following user stories establish the main management screens.

| Story | Responsibility |
|---|---|
| `01.04.01` | Entrant lottery management and single campsite booking. |
| `01.06.01` | Entrant reservation management. |
| `02.07.01` | Owner reservation management with Active, Past, Cancelled, and Rejected categories. |
| `02.10.02` | Shared notification screen for entrants, owners, and admins. |

The owner lottery management screen remains assigned to `02.04.06` and will be implemented during Part 4.

For halfway, owner reservation management will focus on active reservations. Functionality for the other categories will be added during Part 4.

## 5. Deferred Functionality

The following functionality will be implemented during Part 4:

- Multiple campsite lotteries
- Lottery editing and optional waitlist capacity
- Campsite editing
- Past reservation views
- Owner waitlist and booked date viewing
- Owner broadcasting and direct messaging
- QR code generation and scanning
- Campsite ratings
- Reservation cancellation and rejection
- Additional profile management
- Admin functionality

These features will extend the models, screens, and functionality established during Part 3.

## 6. Expected Halfway Checkpoint Result

By the Part 3 checkpoint, Camply should demonstrate the following complete process:

1. A user completes initial setup and is recognized when reopening the application.
2. An owner registers a campsite and provides its details.
3. The owner creates a lottery with its required settings.
4. An entrant discovers the campsite and joins its lottery.
5. Registration closes and the system automatically selects winners.
6. Entrants receive their winning or losing notifications.
7. A winner views available dates, acknowledges campsite rules, and confirms a reservation or declines their opportunity.
8. The confirmed reservation is saved and displayed to both the entrant and owner.

The completed prototype should demonstrate a working end to end reservation process with Firestore persistence.

## 7. Rationale

This implementation plan focuses on Camply's main functionality while establishing reusable components for the remaining requirements.

By implementing the complete single campsite lottery and reservation process first, future features can reuse the existing data models, screens, and reservation logic.

The selected 27 stories provide a coherent halfway prototype while leaving the remaining 33 stories for Part 4.