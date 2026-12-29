# Matcher

## Overview

Matcher is the core of PeerFinder: Peers find, create, join and run **Groups**. It covers the Group directory, the Group lifecycle (create, edit, close, hand over, delete), **Memberships** and **Join requests**, **Invitations**, **Appointments**, bookmarks, the Group image, the Guest preview, the public Group types page and Tag suggestions. Notifications, Group conversations (Talk) and Admin management of Group types and languages are specced in their own areas.

## Decision summary

| Feature                        | Verdict | Note                                                             |
| ------------------------------ | ------- | ---------------------------------------------------------------- |
| Group directory visibility     | change  | Empty result returns 200 with a "no results" message, not 404    |
| Directory filters and search   | change  | Group-type filter includes sub-types                             |
| Create / edit Group            | keep    | Fields and limits unchanged                                      |
| Joining and closing rules      | keep    | Auto-close when full; manual reopen                              |
| Owner leaving                  | change  | Owner cannot leave; must hand over ownership or delete           |
| Co-owner rights                | keep    | Everything except hand-over and delete                           |
| Hand over ownership            | keep    | Only to a current Member; old Owner stays a Member               |
| Invitations                    | keep    | No expiry; receiver can dismiss                                  |
| Appointments                   | change  | iCal uses the Peer's timezone (old: always Europe/Berlin)        |
| Bookmarks                      | keep    | Up to 20, Members only                                           |
| Group image                    | keep    | Upload/remove; random-colour placeholder                         |
| Membership comment             | keep    | Optional, editable                                               |
| Guest preview                  | keep    | Anonymised members, login/register prompts, social previews      |
| Group types page               | keep    | Public tree with descriptions                                    |
| Tag suggestions                | keep    | Autocomplete from existing Tags                                  |
| Delete Group                   | keep    | Owner only, confirm checkbox, permanent                          |

## User stories

### Group directory visibility — change

As a Peer, I want to browse Groups I can join, so that I find a Group that fits me.

**Acceptance criteria (target behaviour)**

- Only signed-in Peers with a confirmed email can open the directory (`/groups`).
- The directory lists only Groups that are neither **Closed** nor private.
- Given no Group matches, when the directory renders, then it responds with status 200 and shows a "no results" message.

**Old behaviour:** an empty result rendered the page with HTTP status 404.

**Code refs:** `peerfinder-old/modules/matcher/src/Http/Controllers/PeergroupsController.php` (`index`), `peerfinder-old/modules/matcher/src/Matcher.php` (`getFilteredPeergroups`)

### Directory filters and search — change

As a Peer, I want to narrow the directory, so that I only see relevant Groups.

**Acceptance criteria (target behaviour)**

- Filters, combinable, each showing the number of matching Groups: language (one), Group type (one), virtual (yes/no), Tag (one).
- Given a parent Group type is selected, then Groups of that type and of all its sub-types match.
- Free-text search matches Group Tags, title, description and location.
- Each active filter can be reset individually.
- Results are sorted newest first, 20 per page.

**Old behaviour:** the Group-type filter matched the exact type only, not its sub-types.

**Code refs:** `peerfinder-old/modules/matcher/src/Matcher.php` (`generateFilters`, `getFilteredPeergroups`), `peerfinder-old/modules/matcher/config/matcher.php`

### Create / edit Group — keep

As a Peer, I want to create a Group, so that others can join me. As an Owner or Co-owner, I want to edit it.

**Acceptance criteria (target behaviour)**

- Any Peer can create a Group; the creator becomes its **Owner** and first **Member**, counting toward the member limit.
- Fields: title (required, ≤100), description (required, Markdown with HTML stripped, ≤800), member limit (required, 2–20, default 6), start date (required, display only, default today), languages (required, ≥1), Group type (optional), Tags (optional), virtual (yes/no), location (optional, ≤100), meeting link (optional URL, ≤255), private (yes/no), approval required (yes/no), invitations restricted to Owner/Co-owners (yes/no), Appointments use the Group's location (yes/no).
- Each Group gets a random, unique, unchangeable address used in its URL.
- Only the Owner and Co-owners can edit a Group.

**Code refs:** `peerfinder-old/modules/matcher/src/Models/Peergroup.php` (`rules`), `peerfinder-old/modules/matcher/src/Matcher.php` (`storePeergroupData`, `addOwnerAsMemberToGroup`)

### Joining and closing rules — keep

As a Peer, I want to join a Group or ask to join, so that I can take part.

**Acceptance criteria (target behaviour)**

- A Peer can join only if: they are not already a Member and have no open **Join request**; the Group is not full; the Group is not private, or they hold an **Invitation**; the Group is not Closed, or they hold an Invitation.
- Joining is approved immediately when the Group does not require approval or the Peer holds an Invitation; otherwise it creates a Join request. The Peer may add a comment.
- Joining deletes the Peer's Invitation to that Group.
- The Owner and Co-owners approve or decline Join requests; approving is refused while the Group is full.
- A Group becomes Closed automatically when it is full. It does not reopen automatically when a Member leaves.
- The Owner and Co-owners can close and reopen a Group by hand; reopening is refused while the Group is full.
- Any Member except the Owner can leave a Group.

**Code refs:** `peerfinder-old/modules/matcher/src/Matcher.php` (`canUserJoinGroup`, `addMemberToGroup`, `approveMember`, `completeGroup`), `peerfinder-old/modules/matcher/src/Models/Peergroup.php`

### Owner leaving — change

As an Owner, I want to leave a Group only after handing it over, so that every Group has an Owner who is a Member.

**Acceptance criteria (target behaviour)**

- The Owner is always a Member of their Group.
- Given the Owner tries to leave, then this is refused, and they are pointed to hand over ownership to another Member (or delete the Group).

**Old behaviour:** the Owner could leave their own Group and remained Owner without being a Member; they kept management rights but lost access to member-only content.

**Code refs:** `peerfinder-old/modules/matcher/src/Policies/MembershipPolicy.php` (`delete`), `peerfinder-old/modules/matcher/resources/views/partials/membership-menu.blade.php`

### Co-owner rights — keep

As an Owner, I want to make Members **Co-owners**, so that I can share running the Group.

**Acceptance criteria (target behaviour)**

- Roles: Member, Co-owner. The Owner's role cannot be changed.
- The Owner and Co-owners can: edit the Group, its image and bookmarks; close/reopen it; manage Appointments; approve/decline Join requests; invite Peers (even when invitations are restricted); remove any Member except the Owner (including Co-owners); promote Members to Co-owner and demote Co-owners.
- Only the Owner can hand over ownership and delete the Group.

**Code refs:** `peerfinder-old/modules/matcher/src/Policies/PeergroupPolicy.php`, `peerfinder-old/modules/matcher/src/Policies/MembershipPolicy.php`, `peerfinder-old/modules/matcher/src/Matcher.php` (`applyMemberRoles`)

### Hand over ownership — keep

As an Owner, I want to hand my Group to another Member, so that it continues without me in charge.

**Acceptance criteria (target behaviour)**

- The Owner picks the new Owner from the current Members (excluding themselves).
- The old Owner remains in the Group as a regular Member.

**Code refs:** `peerfinder-old/modules/matcher/src/Matcher.php` (`changeOwner`), `peerfinder-old/modules/matcher/src/Http/Controllers/PeergroupsController.php` (`editOwner`, `updateOwner`)

### Invitations — keep

As a Member, I want to invite Peers to my Group, so that people I know can join easily.

**Acceptance criteria (target behaviour)**

- Any Member can invite unless the Group restricts invitations; the Owner and Co-owners always can.
- The inviter selects one or more Peers via Username search and writes a required comment (≤500).
- Peers who are already Members, or already hold an Invitation to this Group, are skipped.
- Given the inviter is Owner or Co-owner and the invited Peer has an open Join request, then the Join request is approved instead (unless the Group is full).
- An Invitation never expires and cannot be withdrawn by the sender; the invited Peer can dismiss it.
- An Invitation lets the Peer see a private Group and join it even when private, Closed or requiring approval.

**Code refs:** `peerfinder-old/modules/matcher/src/Matcher.php` (`createInvitation`, `deleteInvitations`), `peerfinder-old/modules/matcher/src/Policies/InvitationPolicy.php`

### Appointments — change

As an Owner or Co-owner, I want to schedule Appointments, so that Members know when the Group meets.

**Acceptance criteria (target behaviour)**

- The Owner and Co-owners create, edit and delete Appointments.
- Fields: subject (required, ≤100), details (optional, ≤800), start and end date/time (required, end after start), location (optional, ≤255).
- Given the Group uses its own location for Appointments, then the Appointment's location is the Group's meeting link (virtual Group) or location (otherwise) and cannot be edited.
- Times are entered in the Peer's timezone and stored in UTC.
- Only Members can see Appointments; the list is newest first and marks Appointments happening now or in the past.
- Members can download an Appointment as an iCal file with a reminder 60 minutes before; the file uses the downloading Peer's timezone.

**Old behaviour:** the iCal file always used Europe/Berlin regardless of the Peer's timezone.

**Code refs:** `peerfinder-old/modules/matcher/src/Http/Controllers/AppointmentsController.php`, `peerfinder-old/modules/matcher/src/Models/Appointment.php`, `peerfinder-old/modules/matcher/src/Matcher.php` (`downloadAppointment`)

### Bookmarks — keep

As an Owner or Co-owner, I want to keep useful links on the Group page, so that Members find shared resources.

**Acceptance criteria (target behaviour)**

- Up to 20 bookmarks, each a URL (≤255) and optional title (≤255).
- Only the Owner and Co-owners edit them; only Members see them.

**Code refs:** `peerfinder-old/modules/matcher/src/Http/Controllers/BookmarksController.php`, `peerfinder-old/modules/matcher/resources/views/partials/bookmarks-list.blade.php`

### Group image — keep

As an Owner or Co-owner, I want to set a Group image, so that the Group is recognisable.

**Acceptance criteria (target behaviour)**

- Upload an image (minimum dimensions and maximum file size enforced); it is cropped to a fixed size and a half-size thumbnail is made.
- The image can be removed.
- Given a Group has no image, then a placeholder in a random pastel colour is shown.

**Code refs:** `peerfinder-old/modules/matcher/src/Http/Controllers/ImageController.php`, `peerfinder-old/modules/matcher/src/Matcher.php` (`storeGroupImage`, `generatePlaceholderImage`)

### Membership comment — keep

As a Peer, I want to add a note when I join, so that the Group knows something about me.

**Acceptance criteria (target behaviour)**

- Optional comment (≤500) when joining; the Member can edit it later.

**Code refs:** `peerfinder-old/modules/matcher/src/Models/Membership.php`, `peerfinder-old/modules/matcher/src/Http/Controllers/MembershipsController.php` (`edit`, `update`)

### Guest preview — keep

As a Guest, I want to see what a Group is about, so that I decide whether to register.

**Acceptance criteria (target behaviour)**

- Given a Guest opens a non-private Group, then they see its title, image, description and member list with names hidden, plus login and register prompts.
- The page carries social link-preview metadata (title, description, image).
- After logging in, the Peer returns to the Group.
- A signed-in Peer without confirmed email is sent to email confirmation, then back to the Group.
- Private Groups have no preview.

**Code refs:** `peerfinder-old/modules/matcher/src/Http/Controllers/PeergroupsController.php` (`preview`, `show`), `peerfinder-old/modules/matcher/resources/views/peergroups/preview.blade.php`

### Group types page — keep

As a Guest or Peer, I want to read what each Group type means, so that I choose the right one.

**Acceptance criteria (target behaviour)**

- A public page lists all Group types as a tree, sorted by title in the current language, with descriptions.

**Code refs:** `peerfinder-old/modules/matcher/src/Http/Controllers/GroupTypesController.php`, `peerfinder-old/modules/matcher/src/Models/GroupType.php`

### Tag suggestions — keep

As a Peer, I want existing Tags suggested while typing, so that Tags stay consistent.

**Acceptance criteria (target behaviour)**

- While typing a Tag, matching existing Tags are suggested.

**Code refs:** `peerfinder-old/modules/matcher/src/Http/Controllers/PeergroupsController.php` (`searchTags`)

### Delete Group — keep

As an Owner, I want to delete my Group, so that it disappears when it is no longer needed.

**Acceptance criteria (target behaviour)**

- Only the Owner can delete; a confirmation checkbox is required.
- Deletion is permanent and removes the Group's Memberships, Join requests, Invitations, Appointments, bookmarks and image.
- Afterwards the Owner lands on the Dashboard.
- A Peer cannot delete their account while owning Groups (see `auth-and-account.md`).

**Code refs:** `peerfinder-old/modules/matcher/src/Matcher.php` (`deleteGroup`), `peerfinder-old/modules/matcher/src/Models/Peergroup.php` (`deleting`)

## Open questions

- None.
