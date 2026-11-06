# Camply — Halfway Checkpoint Implementation Plan for Part 3

**Project:** Camply  
**Checkpoint:** Part 3 — November 6, 2026  
**Scope:** 30 of 60 user stories (17 entrant, 13 owner)

## 1. Overview

For Part 3, we will implement the core functionality of Camply through a complete single campsite lottery and reservation flow.

The application will allow campsite owners to register campsites and create lotteries. Entrants will be able to discover campsites, join lotteries, receive lottery results, and confirm reservations.

Our goal is to demonstrate a working Android application with Firestore persistence and functional interactions between entrants and campsite owners.

Development will follow the recommended implementation order below. Stories within the same phase can be developed in parallel, and independent functionality can be started earlier.

Shared Firestore models should be established early to support parallel development. Sample Firestore records can also be used during development before the corresponding features are integrated.

## 2. Planned Implementation Flow

The following table outlines the planned functionality, responsible user stories, and recommended implementation order.

### Current Workload Distribution

The following table summarizes the current user story assignments for the halfway checkpoint.

| Team Member | GitHub Username | Assigned Stories |
|---|---|---|
| Filip Kosmajac | `fkosmajac` | 5 |
| Laviza Nofal | `no-viza` | 5 |
| Yifan Zhou | `WhiteOnion157` | 5 |
| Ayesha Junaid | `junaidayesha92-code` | 5 |
| Khoi Nguyen Xuan | `Khoi-Nguyen-Xuan` | 5 |
| Nguyen Hoang Long Dinh | `nguyenh2-debug` | 5 |
| **Total** | | **30** |

| Phase | Functionality | User Stories | Assigned To |
|---|---|---|---|
| **1. Foundation** | **User Setup:** New users complete profile setup and are automatically recognized when reopening Camply. | [`01.09.01`](https://github.com/CMPUT301F26Camply/camply-camping/issues/56)&nbsp;—&nbsp;Device&nbsp;identification | `fkosmajac` |
| **1B. Profile Management** | **Entrant:** Update personal profile information and save changes to Firestore. | [`01.07.03`](https://github.com/CMPUT301F26Camply/camply-camping/issues/54)&nbsp;—&nbsp;Update&nbsp;personal&nbsp;information | `fkosmajac` |
| **2A. Campsite Registration** | **Owner:** Register campsites, provide details and rules, view registered campsites, and update campsite information. | [`02.03.01`](https://github.com/CMPUT301F26Camply/camply-camping/issues/16)&nbsp;—&nbsp;Owner&nbsp;campsite&nbsp;list<br>[`02.01.02`](https://github.com/CMPUT301F26Camply/camply-camping/issues/12)&nbsp;—&nbsp;Campsite&nbsp;details&nbsp;and&nbsp;rules<br>[`02.01.01`](https://github.com/CMPUT301F26Camply/camply-camping/issues/11)&nbsp;—&nbsp;Register&nbsp;campsite<br>[`02.01.03`](https://github.com/CMPUT301F26Camply/camply-camping/issues/13)&nbsp;—&nbsp;Update&nbsp;campsite&nbsp;details<br>[`02.01.04`](https://github.com/CMPUT301F26Camply/camply-camping/issues/14)&nbsp;—&nbsp;View&nbsp;campsite&nbsp;details | `no-viza`<br>`no-viza`<br>`no-viza`<br>`no-viza`<br>`no-viza` |
| **2B. Campsite Discovery** | **Entrant:** Search, filter, and view campsites. | [`01.01.01`](https://github.com/CMPUT301F26Camply/camply-camping/issues/35)&nbsp;—&nbsp;Search&nbsp;campsites<br>[`01.01.02`](https://github.com/CMPUT301F26Camply/camply-camping/issues/36)&nbsp;—&nbsp;Filter&nbsp;campsites<br>[`01.01.03`](https://github.com/CMPUT301F26Camply/camply-camping/issues/37)&nbsp;—&nbsp;Filtered&nbsp;results<br>[`01.01.04`](https://github.com/CMPUT301F26Camply/camply-camping/issues/38)&nbsp;—&nbsp;Campsite&nbsp;summaries<br>[`01.01.05`](https://github.com/CMPUT301F26Camply/camply-camping/issues/39)&nbsp;—&nbsp;Campsite&nbsp;details | <code>junaidayesha92&#8288;-&#8288;code</code><br><code>junaidayesha92&#8288;-&#8288;code</code><br><code>junaidayesha92&#8288;-&#8288;code</code><br><code>junaidayesha92&#8288;-&#8288;code</code><br><code>junaidayesha92&#8288;-&#8288;code</code> |
| **3. Lottery Creation** | **Owner:** Create a single campsite lottery with registration dates, booking dates, available stay dates, and winner count. | [`02.04.01`](https://github.com/CMPUT301F26Camply/camply-camping/issues/17)&nbsp;—&nbsp;Create&nbsp;lottery<br>[`02.04.03`](https://github.com/CMPUT301F26Camply/camply-camping/issues/19)&nbsp;—&nbsp;Registration&nbsp;period<br>[`02.04.04`](https://github.com/CMPUT301F26Camply/camply-camping/issues/20)&nbsp;—&nbsp;Booking&nbsp;period<br>[`02.04.05`](https://github.com/CMPUT301F26Camply/camply-camping/issues/21)&nbsp;—&nbsp;Winner&nbsp;count | `WhiteOnion157`<br>`WhiteOnion157`<br>`WhiteOnion157`<br>`WhiteOnion157` |
| **4. Lottery Participation** | **Entrant:** Join or leave an active lottery waitlist. | [`01.02.01`](https://github.com/CMPUT301F26Camply/camply-camping/issues/41)&nbsp;—&nbsp;Join&nbsp;waitlist<br>[`01.01.06`](https://github.com/CMPUT301F26Camply/camply-camping/issues/40)&nbsp;—&nbsp;Join&nbsp;from&nbsp;campsite&nbsp;details<br>[`01.02.02`](https://github.com/CMPUT301F26Camply/camply-camping/issues/42)&nbsp;—&nbsp;Leave&nbsp;waitlist | <code>nguyenh2&#8288;-&#8288;debug</code><br><code>nguyenh2&#8288;-&#8288;debug</code><br><code>nguyenh2&#8288;-&#8288;debug</code> |
| **5A. Lottery Drawing** | **System:** Automatically select winners when registration ends and save results. | [`02.05.01`](https://github.com/CMPUT301F26Camply/camply-camping/issues/24)&nbsp;—&nbsp;Automatic&nbsp;winner&nbsp;selection | `WhiteOnion157` |
| **5B. Notifications** | **Entrant/Owner:** Display lottery results and notification history through the shared notification screen. | [`02.10.02`](https://github.com/CMPUT301F26Camply/camply-camping/issues/32)&nbsp;—&nbsp;Shared&nbsp;notification&nbsp;screen<br>[`01.03.01`](https://github.com/CMPUT301F26Camply/camply-camping/issues/43)&nbsp;—&nbsp;Winning&nbsp;notifications<br>[`01.03.02`](https://github.com/CMPUT301F26Camply/camply-camping/issues/44)&nbsp;—&nbsp;Losing&nbsp;notifications | <code>Khoi&#8288;-&#8288;Nguyen&#8288;-&#8288;Xuan</code><br><code>nguyenh2&#8288;-&#8288;debug</code><br><code>nguyenh2&#8288;-&#8288;debug</code> |
| **6. Reservation Booking** | **Entrant:** Winners view available dates, acknowledge campsite rules, and confirm or decline their opportunity. | [`01.04.01`](https://github.com/CMPUT301F26Camply/camply-camping/issues/45)&nbsp;—&nbsp;Lottery&nbsp;management&nbsp;and&nbsp;booking<br>[`02.11.01`](https://github.com/CMPUT301F26Camply/camply-camping/issues/33)&nbsp;—&nbsp;Rules&nbsp;acknowledgement<br>[`01.04.03`](https://github.com/CMPUT301F26Camply/camply-camping/issues/47)&nbsp;—&nbsp;Decline&nbsp;opportunity | <code>fkosmajac</code><br><code>Khoi&#8288;-&#8288;Nguyen&#8288;-&#8288;Xuan</code><br><code>Khoi&#8288;-&#8288;Nguyen&#8288;-&#8288;Xuan</code> |
| **7. Reservation Management** | **Entrant/Owner:** Entrants receive confirmation, view active and past reservations, and filter by reservation status. Owners can view active reservations. | [`01.05.01`](https://github.com/CMPUT301F26Camply/camply-camping/issues/48)&nbsp;—&nbsp;Reservation&nbsp;confirmation<br>[`01.06.01`](https://github.com/CMPUT301F26Camply/camply-camping/issues/50)&nbsp;—&nbsp;Entrant&nbsp;active&nbsp;reservations<br>[`01.06.02`](https://github.com/CMPUT301F26Camply/camply-camping/issues/51)&nbsp;—&nbsp;Entrant&nbsp;past&nbsp;reservations<br>[`02.07.01`](https://github.com/CMPUT301F26Camply/camply-camping/issues/26)&nbsp;—&nbsp;Owner&nbsp;active&nbsp;reservations | <code>Khoi&#8288;-&#8288;Nguyen&#8288;-&#8288;Xuan</code><br><code>Khoi&#8288;-&#8288;Nguyen&#8288;-&#8288;Xuan</code><br>`fkosmajac`<br>`fkosmajac` |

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
| `01.06.01`, `01.06.02` | Entrant reservation management with Active, Past, Cancelled, and Rejected filters. |
| `02.07.01` | Owner reservation management with Active, Past, Cancelled, and Rejected categories. |
| `02.10.02` | Shared notification screen for entrants, owners, and admins. |

The owner lottery management screen remains assigned to `02.04.06` and will be implemented during Part 4.

For halfway, owner reservation management will focus on active reservations. Functionality for the other categories will be added during Part 4.

## 5. Deferred Functionality

The following functionality will be implemented during Part 4:

- Multiple campsite lotteries
- Lottery editing and optional waitlist capacity
- Owner past, cancelled, and rejected reservation views
- Owner waitlist and booked date viewing
- Owner broadcasting and direct messaging
- QR code generation and scanning
- Campsite ratings
- Reservation cancellation and rejection
- Remaining profile management functionality, including profile deletion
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
9. Entrants can view their complete reservation history and filter reservations by status.
10. Entrants can update their personal profile information and save their changes.

The completed prototype should demonstrate a working end to end reservation process with Firestore persistence.

## 7. Rationale

This implementation plan focuses on Camply's main functionality while establishing reusable components for the remaining requirements.

By implementing the complete single campsite lottery and reservation process first, future features can reuse the existing data models, screens, and reservation logic.

The selected 30 stories provide a coherent halfway prototype while leaving the remaining 30 stories for Part 4.