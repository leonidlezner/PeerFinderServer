# Dashboard

## Overview

The Dashboard is a Peer's personal home page and the page they land on after login. It greets the Peer, shows Admin-managed **Infocards**, the next appointments of their groups, received group invitations, and the groups they are a member of or have founded, with entry points to find or start a group.

## Decision summary

| Feature                      | Verdict | Note                                                         |
| ---------------------------- | ------- | ------------------------------------------------------------ |
| Dashboard as landing page    | keep    | `/dashboard`, target after login                             |
| Welcome header               | keep    | Avatar, name, badges, "Edit profile"                         |
| Infocards                    | keep    | Admin-managed, per language (en/de), closable per Peer       |
| Next appointments            | keep    | Next upcoming appointment per group the Peer is a member of  |
| Received group invitations   | keep    | Join / Dismiss; counter badge in menu                        |
| Member of groups             | keep    | Excludes founded groups; "open groups waiting" count         |
| Founded groups               | change  | "Users waiting" count counts confirmed Peers only            |

## User stories

### Dashboard as landing page — keep

As a Peer, I want a personal home page, so that I see what matters to me right after login.

**Acceptance criteria (target behaviour)**

- Given a Peer logs in, when login succeeds, then they are redirected to `/dashboard`.
- Given a signed-in Peer, when they visit a Guest-only page (e.g. login), then they are redirected to `/dashboard`.
- The Dashboard is linked from the site header and submenu.
- Only signed-in Peers with a confirmed email can open it.

**Code refs:** `peerfinder-old/routes/verified/dashboard.php`, `peerfinder-old/app/Providers/RouteServiceProvider.php`, `peerfinder-old/app/Http/Middleware/RedirectIfAuthenticated.php`

### Welcome header — keep

As a Peer, I want to be greeted with my name and badges, so that the page feels personal and I can quickly edit my Profile.

**Acceptance criteria (target behaviour)**

- The Dashboard shows "Welcome, <name>!" with the Peer's avatar and badges (Supporter, Verified person).
- An "Edit profile" button links to Profile editing.

**Code refs:** `peerfinder-old/resources/views/frontend/profile/dashboard/index.blade.php`

### Infocards — keep

As an Admin, I want to show hint cards on the Dashboard, so that I can welcome Peers and nudge them to join or start a group.

As a Peer, I want to close a hint card, so that I don't see it again.

**Acceptance criteria (target behaviour)**

- An Admin manages **Infocards** with slug, title (optional), text, language (en/de), closable and active flags.
- The Dashboard shows at most one Infocard: the first active, not-closed card in the Peer's current language from the ordered slugs `dashboard-welcome`, `create-group-request`, `join-group`.
- Given a card is closable, when the Peer closes it, then it never appears again for that Peer (in that language).

**Code refs:** `peerfinder-old/app/Helpers/Infocards.php`, `peerfinder-old/app/Http/Controllers/InfocardsController.php`, `peerfinder-old/app/Nova/Infocard.php`

### Next appointments — keep

As a Peer, I want to see upcoming appointments of my groups, so that I don't miss a meeting.

**Acceptance criteria (target behaviour)**

- For every group the Peer is an approved member of, the Dashboard shows that group's next appointment that has not ended yet (one per group).
- Appointments are sorted by start date ascending; each shows the group title and appointment details and links to the appointment page.
- The section is hidden when there are no upcoming appointments.

**Code refs:** `peerfinder-old/app/Http/Controllers/Profile/DashboardController.php`

### Received group invitations — keep

As a Peer, I want to see group invitations I received, so that I can join or dismiss them.

**Acceptance criteria (target behaviour)**

- Each invitation shows the sender (avatar, name, link to Profile), the invitation comment and the group card.
- "Join group" leads to the membership request for that group; it is hidden when the group is full.
- "Dismiss" deletes the invitation.
- The Dashboard submenu item shows a counter with the number of received invitations when there are any.
- The section is hidden when there are no invitations.

**Code refs:** `peerfinder-old/resources/views/frontend/profile/dashboard/index.blade.php`, `peerfinder-old/app/Providers/AppServiceProvider.php`

### Member of groups — keep

As a Peer, I want to see the groups I'm a member of, so that I can get to them quickly, and be invited to find more.

**Acceptance criteria (target behaviour)**

- Shows the count of groups that are open and not private ("N open groups are waiting for you!") with a "Find group" button to the group directory.
- Lists a card for every group where the Peer's membership is approved, excluding groups the Peer founded.
- Shows "You are not a member of any group." when the list is empty.

**Code refs:** `peerfinder-old/app/Http/Controllers/Profile/DashboardController.php`

### Founded groups — change

As a Peer, I want to see the groups I founded, so that I can manage them, and be encouraged to start one.

**Acceptance criteria (target behaviour)**

- Shows the count of Peers with a confirmed email ("N users waiting for your group!") with a "Start a new group" button.
- Lists a card for every group the Peer owns.
- Shows "You don't own any groups. You can start a new one!" when the list is empty.

**Old behaviour:** the count includes every account with a confirmed email, including Admins.

**Code refs:** `peerfinder-old/app/Http/Controllers/Profile/DashboardController.php`

## Open questions

- None.
