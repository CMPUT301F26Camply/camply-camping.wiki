# Camply — Part 4 Implementation Plan

**Project:** Camply  
**Checkpoint:** Part 4 — November 30, 2026, 5:00 PM  
**Scope:** 36 user stories out of 66 total (30 completed during Part 3), 4 existing story integration updates, and 1 shared implementation task.

## 1. Overview

For Part 4, we will complete the remaining Camply functionality and integrate it with the application developed for the halfway checkpoint.

Development will follow the recommended implementation order below. Dependencies should be completed before the features that use them, while independent stories can be developed in parallel.

## 2. Planned Implementation Flow and Work Distribution

The following table outlines the planned functionality, responsible user stories, and recommended implementation order.
### Current Workload Distribution

The following table summarizes the current assignments for the final checkpoint, including integration work on existing stories.

| Team Member | GitHub Username | Assigned Stories | Completed Stories | Existing Story Updates | Shared Tasks |
|---|---|---|---|---|---|
| Filip Kosmajac | `fkosmajac` | 6 | 6 | 4 | 0 |
| Laviza Nofal | `no-viza` | 6 | 6 | 0 | 1 |
| Yifan Zhou | `WhiteOnion157` | 6 | 6 | 0 | 0 |
| Ayesha Junaid | `junaidayesha92-code` | 6 | 6 | 0 | 0 |
| Khoi Nguyen Xuan | `Khoi-Nguyen-Xuan` | 6 | 6 | 0 | 0 |
| Nguyen Hoang Long Dinh | `nguyenh2-debug` | 6 | 6 | 0 | 0 |
| **Total** | | **36/36** | **36/36** | **4/4** | **1/1** |

The four existing story updates are tracked separately from the 36 Part 4 stories. All four integration updates and the shared implementation task have been completed and verified.

### Shared Implementation Work

This task supports multiple notification stories but is not a separate open user story. Integration with previously completed notification events is tracked in [Part 3 Integration Updates](#part-3-integration-updates).

| Work | Functionality | Depends On | Assigned To |
|---|---|---|---|
| **S1. Device Notification Foundation** | Implement one shared mechanism for sending Android device notifications. Keep the existing notifications screen and saved notification records. | [`02.10.02`](https://github.com/CMPUT301F26Camply/camply-camping/issues/32)&nbsp;—&nbsp;Part&nbsp;3 | `no-viza`|

### Implementation Flow

The following table outlines the planned implementation order, functionality, and dependencies for each user story. The **Depends On** column indicates where each prerequisite or integration requirement was completed or is scheduled to be completed.

<table>
  <thead>
    <tr>
      <th>Phase</th>
      <th>Functionality</th>
      <th>User Stories</th>
      <th>Depends On</th>
      <th>Assigned To</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2"><strong>1A. Settings and Policies</strong></td>
      <td rowspan="2"><strong>Entrant:</strong> Manage device notification preferences and view app policies.</td>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/57"><code>01.10.01</code></a>&nbsp;—&nbsp;Notification&nbsp;preferences</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/32"><code>02.10.02</code></a>&nbsp;—&nbsp;Part&nbsp;3</span><br><span><code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S1</code>&nbsp;—&nbsp;Shared&nbsp;Work</span></td>
      <td><code>junaidayesha92-code</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/58"><code>01.11.01</code></a>&nbsp;—&nbsp;App&nbsp;policies</td>
      <td>None</td>
      <td><code>junaidayesha92-code</code></td>
    </tr>
    <tr>
      <td><strong>1B. Profile Images</strong></td>
      <td><strong>Entrant:</strong> Add, update, and remove profile images through the existing profile screen.</td>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/96"><code>01.08.02</code></a>&nbsp;—&nbsp;Profile&nbsp;images</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/54"><code>01.07.03</code></a>&nbsp;—&nbsp;Part&nbsp;3</span></td>
      <td><code>fkosmajac</code></td>
    </tr>
    <tr>
      <td rowspan="2"><strong>1C. Campsite Ratings and Reviews</strong></td>
      <td rowspan="2"><strong>Entrant:</strong> Submit campsite ratings and written reviews, including author information.</td>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/60"><code>01.13.01</code></a>&nbsp;—&nbsp;Campsite&nbsp;ratings</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/39"><code>01.01.05</code></a>&nbsp;—&nbsp;Part&nbsp;3</span></td>
      <td><code>junaidayesha92-code</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/97"><code>01.13.02</code></a>&nbsp;—&nbsp;Campsite&nbsp;reviews</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/39"><code>01.01.05</code></a>&nbsp;—&nbsp;Part&nbsp;3</span></td>
      <td><code>junaidayesha92-code</code></td>
    </tr>
    <tr>
      <td rowspan="2"><strong>1D. Promotional QR Codes</strong></td>
      <td rowspan="2"><strong>Owner/Entrant:</strong> Generate campsite QR codes, then scan them to open the corresponding campsite details.</td>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/15"><code>02.02.01</code></a>&nbsp;—&nbsp;QR&nbsp;generation</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/11"><code>02.01.01</code></a>&nbsp;—&nbsp;Part&nbsp;3</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/14"><code>02.01.04</code></a>&nbsp;—&nbsp;Part&nbsp;3</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/39"><code>01.01.05</code></a>&nbsp;—&nbsp;Part&nbsp;3</span></td>
      <td><code>no-viza</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/59"><code>01.12.01</code></a>&nbsp;—&nbsp;QR&nbsp;scanning</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/39"><code>01.01.05</code></a>&nbsp;—&nbsp;Part&nbsp;3</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/15"><code>02.02.01</code></a>&nbsp;—&nbsp;Phase&nbsp;1D</span></td>
      <td><code>no-viza</code></td>
    </tr>
    <tr>
      <td><strong>1E. Booked Dates</strong></td>
      <td><strong>Owner:</strong> View booked and available dates for registered campsites.</td>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/25"><code>02.06.01</code></a>&nbsp;—&nbsp;Booked&nbsp;dates</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/14"><code>02.01.04</code></a>&nbsp;—&nbsp;Part&nbsp;3</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/45"><code>01.04.01</code></a>&nbsp;—&nbsp;Part&nbsp;3</span></td>
      <td><code>no-viza</code></td>
    </tr>
    <tr>
      <td rowspan="2"><strong>2A. Lottery Management</strong></td>
      <td rowspan="2"><strong>Owner:</strong> Establish lottery management and editing, including optional waitlist capacity.</td>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/22"><code>02.04.06</code></a>&nbsp;—&nbsp;Lottery&nbsp;management</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/17"><code>02.04.01</code></a>&nbsp;—&nbsp;Part&nbsp;3</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/14"><code>02.01.04</code></a>&nbsp;—&nbsp;Part&nbsp;3</span></td>
      <td><code>no-viza</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/23"><code>02.04.07</code></a>&nbsp;—&nbsp;Waitlist&nbsp;capacity</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/17"><code>02.04.01</code></a>&nbsp;—&nbsp;Part&nbsp;3</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/41"><code>01.02.01</code></a>&nbsp;—&nbsp;Part&nbsp;3</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/22"><code>02.04.06</code></a>&nbsp;—&nbsp;Phase&nbsp;2A</span></td>
      <td><code>fkosmajac</code></td>
    </tr>
    <tr>
      <td rowspan="2"><strong>2B. Waitlists and Broadcasts</strong></td>
      <td rowspan="2"><strong>Owner:</strong> View lottery waitlists and send notifications to participating entrants.</td>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/30"><code>02.09.01</code></a>&nbsp;—&nbsp;View&nbsp;waitlist</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/41"><code>01.02.01</code></a>&nbsp;—&nbsp;Part&nbsp;3</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/22"><code>02.04.06</code></a>&nbsp;—&nbsp;Phase&nbsp;2A</span></td>
      <td><code>Khoi-Nguyen-Xuan</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/31"><code>02.10.01</code></a>&nbsp;—&nbsp;Owner&nbsp;notifications</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/22"><code>02.04.06</code></a>&nbsp;—&nbsp;Phase&nbsp;2A</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/57"><code>01.10.01</code></a>&nbsp;—&nbsp;Phase&nbsp;1A</span><br><span><code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S1</code>&nbsp;—&nbsp;Shared&nbsp;Work</span></td>
      <td><code>Khoi-Nguyen-Xuan</code></td>
    </tr>
    <tr>
      <td rowspan="2"><strong>2C. Multiple Campsite Lotteries</strong></td>
      <td rowspan="2"><strong>Owner/Entrant:</strong> Create lotteries containing multiple campsites and allow winners to select a campsite and available dates.</td>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/18"><code>02.04.02</code></a>&nbsp;—&nbsp;Multiple&nbsp;campsite&nbsp;lottery</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/17"><code>02.04.01</code></a>&nbsp;—&nbsp;Part&nbsp;3</span></td>
      <td><code>no-viza</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/46"><code>01.04.02</code></a>&nbsp;—&nbsp;Select&nbsp;campsite&nbsp;and&nbsp;dates</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/45"><code>01.04.01</code></a>&nbsp;—&nbsp;Part&nbsp;3</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/18"><code>02.04.02</code></a>&nbsp;—&nbsp;Phase&nbsp;2C</span></td>
      <td><code>no-viza</code></td>
    </tr>
    <tr>
      <td><strong>2D. Cross-Owner Lotteries</strong></td>
      <td><strong>Owner:</strong> Allow multiple campsite owners to contribute campsites to the same lottery.</td>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/99"><code>02.04.08</code></a>&nbsp;—&nbsp;Cross-owner&nbsp;lottery</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/18"><code>02.04.02</code></a>&nbsp;—&nbsp;Phase&nbsp;2C</span></td>
      <td><code>junaidayesha92-code</code></td>
    </tr>
    <tr>
      <td rowspan="3"><strong>3A. Reservation Confirmation and Cancellation</strong></td>
      <td rowspan="3"><strong>Entrant:</strong> Receive reservation confirmations, cancel reservations, and receive cancellation confirmations through notifications.</td>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/49"><code>01.05.02</code></a>&nbsp;—&nbsp;Reservation&nbsp;confirmation</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/48"><code>01.05.01</code></a>&nbsp;—&nbsp;Part&nbsp;3</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/32"><code>02.10.02</code></a>&nbsp;—&nbsp;Part&nbsp;3</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/57"><code>01.10.01</code></a>&nbsp;—&nbsp;Phase&nbsp;1A</span><br><span><code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S1</code>&nbsp;—&nbsp;Shared&nbsp;Work</span></td>
      <td><code>fkosmajac</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/52"><code>01.07.01</code></a>&nbsp;—&nbsp;Cancel&nbsp;reservation</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/50"><code>01.06.01</code></a>&nbsp;—&nbsp;Part&nbsp;3</span></td>
      <td><code>fkosmajac</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/53"><code>01.07.02</code></a>&nbsp;—&nbsp;Cancellation&nbsp;confirmation</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/52"><code>01.07.01</code></a>&nbsp;—&nbsp;Phase&nbsp;3A</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/32"><code>02.10.02</code></a>&nbsp;—&nbsp;Part&nbsp;3</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/57"><code>01.10.01</code></a>&nbsp;—&nbsp;Phase&nbsp;1A</span><br><span><code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S1</code>&nbsp;—&nbsp;Shared&nbsp;Work</span></td>
      <td><code>fkosmajac</code></td>
    </tr>
    <tr>
      <td rowspan="3"><strong>3B. Owner Reservation Management</strong></td>
      <td rowspan="3"><strong>Owner:</strong> View past and cancelled reservations and reject active reservations.</td>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/27"><code>02.07.02</code></a>&nbsp;—&nbsp;Past&nbsp;reservations</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/26"><code>02.07.01</code></a>&nbsp;—&nbsp;Part&nbsp;3</span></td>
      <td><code>nguyenh2-debug</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/28"><code>02.07.03</code></a>&nbsp;—&nbsp;Cancelled&nbsp;reservations</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/26"><code>02.07.01</code></a>&nbsp;—&nbsp;Part&nbsp;3</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/52"><code>01.07.01</code></a>&nbsp;—&nbsp;Phase&nbsp;3A</span></td>
      <td><code>nguyenh2-debug</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/29"><code>02.08.01</code></a>&nbsp;—&nbsp;Reject&nbsp;reservations</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/26"><code>02.07.01</code></a>&nbsp;—&nbsp;Part&nbsp;3</span></td>
      <td><code>nguyenh2-debug</code></td>
    </tr>
    <tr>
      <td rowspan="2"><strong>3C. Direct Messaging</strong></td>
      <td rowspan="2"><strong>Owner/Entrant:</strong> Implement shared reservation conversations for campsite owners and entrants.</td>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/34"><code>02.12.01</code></a>&nbsp;—&nbsp;Owner&nbsp;messaging</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/26"><code>02.07.01</code></a>&nbsp;—&nbsp;Part&nbsp;3</span></td>
      <td><code>nguyenh2-debug</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/98"><code>01.14.01</code></a>&nbsp;—&nbsp;Entrant&nbsp;messaging</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/50"><code>01.06.01</code></a>&nbsp;—&nbsp;Part&nbsp;3</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/34"><code>02.12.01</code></a>&nbsp;—&nbsp;Phase&nbsp;3C</span></td>
      <td><code>nguyenh2-debug</code></td>
    </tr>
    <tr>
      <td rowspan="4"><strong>4A. Admin Access and Browsing</strong></td>
      <td rowspan="4"><strong>Admin:</strong> Support multiple roles and browse profiles, campsites, and uploaded images.</td>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/2"><code>03.11.01</code></a>&nbsp;—&nbsp;Admin&nbsp;roles</td>
      <td><span>Existing&nbsp;profile&nbsp;system&nbsp;—&nbsp;Part&nbsp;3</span></td>
      <td><code>junaidayesha92-code</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/6"><code>03.05.01</code></a>&nbsp;—&nbsp;Browse&nbsp;profiles</td>
      <td><span>Existing&nbsp;user&nbsp;data&nbsp;—&nbsp;Part&nbsp;3</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/2"><code>03.11.01</code></a>&nbsp;—&nbsp;Phase&nbsp;4A</span></td>
      <td><code>WhiteOnion157</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/10"><code>03.04.01</code></a>&nbsp;—&nbsp;Browse&nbsp;campsites</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/16"><code>02.03.01</code></a>&nbsp;—&nbsp;Part&nbsp;3</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/14"><code>02.01.04</code></a>&nbsp;—&nbsp;Part&nbsp;3</span></td>
      <td><code>WhiteOnion157</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/5"><code>03.06.01</code></a>&nbsp;—&nbsp;Browse&nbsp;images</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/12"><code>02.01.02</code></a>&nbsp;—&nbsp;Part&nbsp;3</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/96"><code>01.08.02</code></a>&nbsp;—&nbsp;Phase&nbsp;1B</span></td>
      <td><code>fkosmajac</code></td>
    </tr>
    <tr>
      <td rowspan="4"><strong>4B. Admin Content Moderation</strong></td>
      <td rowspan="4"><strong>Admin:</strong> Remove campsites, images, ratings, and reviews through the corresponding admin screens.</td>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/7"><code>03.01.01</code></a>&nbsp;—&nbsp;Remove&nbsp;campsites</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/10"><code>03.04.01</code></a>&nbsp;—&nbsp;Phase&nbsp;4A</span></td>
      <td><code>WhiteOnion157</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/9"><code>03.03.01</code></a>&nbsp;—&nbsp;Remove&nbsp;images</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/5"><code>03.06.01</code></a>&nbsp;—&nbsp;Phase&nbsp;4A</span></td>
      <td><code>Khoi-Nguyen-Xuan</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/100"><code>03.09.01</code></a>&nbsp;—&nbsp;Remove&nbsp;ratings</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/10"><code>03.04.01</code></a>&nbsp;—&nbsp;Phase&nbsp;4A</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/60"><code>01.13.01</code></a>&nbsp;—&nbsp;Phase&nbsp;1C</span></td>
      <td><code>Khoi-Nguyen-Xuan</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/101"><code>03.10.01</code></a>&nbsp;—&nbsp;Remove&nbsp;reviews</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/10"><code>03.04.01</code></a>&nbsp;—&nbsp;Phase&nbsp;4A</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/97"><code>01.13.02</code></a>&nbsp;—&nbsp;Phase&nbsp;1C</span></td>
      <td><code>Khoi-Nguyen-Xuan</code></td>
    </tr>
    <tr>
      <td rowspan="2"><strong>4C. Admin Logs</strong></td>
      <td rowspan="2"><strong>Admin:</strong> Review notification logs and owner to entrant message histories.</td>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/3"><code>03.08.01</code></a>&nbsp;—&nbsp;Notification&nbsp;logs</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/32"><code>02.10.02</code></a>&nbsp;—&nbsp;Part&nbsp;3</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/31"><code>02.10.01</code></a>&nbsp;—&nbsp;Phase&nbsp;2B</span></td>
      <td><code>Khoi-Nguyen-Xuan</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/1"><code>03.12.01</code></a>&nbsp;—&nbsp;Message&nbsp;logs</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/34"><code>02.12.01</code></a>&nbsp;—&nbsp;Phase&nbsp;3C</span></td>
      <td><code>nguyenh2-debug</code></td>
    </tr>
    <tr>
      <td rowspan="3"><strong>5. Profile and Owner Removal</strong></td>
      <td rowspan="3"><strong>Entrant/Admin:</strong> Delete profiles and remove campsite owners after related functionality is established.</td>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/55"><code>01.08.01</code></a>&nbsp;—&nbsp;Delete&nbsp;entrant&nbsp;profile</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/54"><code>01.07.03</code></a>&nbsp;—&nbsp;Part&nbsp;3</span></td>
      <td><code>WhiteOnion157</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/8"><code>03.02.01</code></a>&nbsp;—&nbsp;Remove&nbsp;profiles</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/6"><code>03.05.01</code></a>&nbsp;—&nbsp;Phase&nbsp;4A</span></td>
      <td><code>WhiteOnion157</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/4"><code>03.07.01</code></a>&nbsp;—&nbsp;Remove&nbsp;campsite&nbsp;owners</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/6"><code>03.05.01</code></a>&nbsp;—&nbsp;Phase&nbsp;4A</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/8"><code>03.02.01</code></a>&nbsp;—&nbsp;Phase&nbsp;5</span></td>
      <td><code>WhiteOnion157</code></td>
    </tr>
  </tbody>
</table>

### Part 3 Integration Updates

These items extend or verify notification functionality completed during Part 3.

<table>
  <thead>
    <tr>
      <th>Existing Story</th>
      <th>Integration Work</th>
      <th>Depends On</th>
      <th>Assigned To</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/43"><code>01.03.01</code></a>&nbsp;—&nbsp;Lottery&nbsp;win&nbsp;notifications</td>
      <td>Add device alerts for lottery winners while retaining notifications on the existing notifications screen.</td>
      <td><span><code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S1</code>&nbsp;—&nbsp;Shared&nbsp;Work</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/57"><code>01.10.01</code></a>&nbsp;—&nbsp;Phase&nbsp;1A</span></td>
      <td><code>fkosmajac</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/44"><code>01.03.02</code></a>&nbsp;—&nbsp;Lottery&nbsp;loss&nbsp;notifications</td>
      <td>Add device alerts for entrants who lose a lottery while retaining notifications on the existing notifications screen.</td>
      <td><span><code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S1</code>&nbsp;—&nbsp;Shared&nbsp;Work</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/57"><code>01.10.01</code></a>&nbsp;—&nbsp;Phase&nbsp;1A</span></td>
      <td><code>fkosmajac</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/48"><code>01.05.01</code></a>&nbsp;—&nbsp;Reservation&nbsp;confirmation</td>
      <td>Extend the existing confirmation event with device delivery during <a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/49"><code>01.05.02</code></a>, avoiding duplicate notifications.</td>
      <td><span><code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S1</code>&nbsp;—&nbsp;Shared&nbsp;Work</span><br><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/57"><code>01.10.01</code></a>&nbsp;—&nbsp;Phase&nbsp;1A</span></td>
      <td><code>fkosmajac</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/32"><code>02.10.02</code></a>&nbsp;—&nbsp;Notifications&nbsp;screen</td>
      <td>Verify that notifications remain visible when device alerts are disabled, and that owners can still inspect sent notifications and recipient details; update if needed.</td>
      <td><span><a href="https://github.com/CMPUT301F26Camply/camply-camping/issues/57"><code>01.10.01</code></a>&nbsp;—&nbsp;Phase&nbsp;1A</span></td>
      <td><code>fkosmajac</code></td>
    </tr>
  </tbody>
</table>

### Final Checkpoint Deliverables

The following work should be reviewed and completed as needed for the final checkpoint, alongside the remaining user stories.

| Work | Assigned To |
|---|---|
| Review Part 3 TA feedback and update the product backlog, mockups, and storyboards as needed. | All Team Members |
| Review existing documentation and KDocs, update them alongside new functionality, and finalize UML class diagrams and design pattern notes. | All Team Members |
| Review and update existing tests, add tests alongside new functionality, and verify integration, persistence, permissions, and successful builds. | All Team Members |
| Maintain weekly meeting minutes, GitHub issue tracking, and team contribution information. | `fkosmajac` |
| Prepare and rehearse the live demo (under 5 minutes), record backups, and verify the final GitHub submission. | All Team Members |