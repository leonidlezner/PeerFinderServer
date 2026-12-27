# Profile & users

## Overview

Every Peer has a **Profile**: a page that introduces them to other Peers, with personal details, **Tags**, **Profile Links**, badges and their public group memberships. Peers edit their own Profile and find other Peers through **Peer search**. Admins award the **Supporter** and **Verified person** badges and can see when a Peer was last active. Avatar, language and timezone are specified in [Auth & account](auth-and-account.md).

## Decision summary

| Feature                       | Verdict | Note                                                              |
| ----------------------------- | ------- | ----------------------------------------------------------------- |
| View a Profile                | keep    | Only signed-in Peers with a confirmed email; no Guests             |
| Edit Profile details          | keep    | Name, slogan, about, company                                      |
| Profile Links                 | change  | Up to 5 free URLs, replacing homepage + 4 fixed social fields     |
| Tags                          | keep    | Free-form with autocomplete, shared with group tags               |
| Group memberships on Profile  | keep    | Approved memberships in public groups only                        |
| Peer search                   | keep    | Full-text over tags, name, about, slogan                          |
| Recipient name lookup         | keep    | Name autocomplete for picking message recipients                  |
| Supporter / Verified person   | keep    | Set by Admin only; shown as badges                                |
| Last seen / online status     | keep    | Admin only                                                        |
| Location                      | drop    | Unused column with no screen                                      |

## User stories

### View a Profile — keep

As a Peer, I want to view another Peer's Profile, so that I can learn who they are.

**Acceptance criteria (target behaviour)**

- Given a signed-in Peer with a confirmed email, when they open `/u/<username>`, then they see the avatar, name, slogan, Tags, badges, company, Profile Links and "About me"; empty fields are hidden.
- Given a Guest, or a Peer whose email isn't confirmed, when they open a Profile, then access is denied (sign-in / confirmation required).
- Given the Profile is the viewer's own, then "Edit profile" and "Edit avatar" actions are shown; otherwise a "Send message" action is shown.
- `/u/` redirects to the viewer's own Profile.

**Code refs:** `peerfinder-old/routes/verified/profile.php`, `peerfinder-old/app/Http/Controllers/Profile/UserController.php`, `peerfinder-old/resources/views/frontend/profile/user/show.blade.php`

### Edit Profile details — keep

As a Peer, I want to edit my Profile details, so that others see an up-to-date picture of me.

**Acceptance criteria (target behaviour)**

- Given a Peer on the Profile edit page, when they save, then these fields are updated: name (required, ≤255), slogan (≤255), about (≤1000), company (≤255).
- Invalid input is rejected with field errors; on success a confirmation message is shown.

**Code refs:** `peerfinder-old/app/Http/Controllers/Account/ProfileController.php`, `peerfinder-old/app/Models/User.php` (`rules()`)

### Manage Profile Links — change

As a Peer, I want to list links to my homepage and other sites, so that others can find me elsewhere.

**Acceptance criteria (target behaviour)**

- A Peer can add up to 5 Profile Links; each is a URL only (no label).
- A URL without a scheme gets `https://` prepended; invalid URLs are rejected.
- On the Profile, each link shows its domain, with a site icon for known sites (e.g. LinkedIn, X, GitHub) and a generic icon otherwise; links open in a new tab.

**Old behaviour:** a separate homepage field plus four fixed fields (Facebook, Twitter, LinkedIn, XING), sanitised per platform.

**Code refs:** `peerfinder-old/app/Helpers/Urler.php`, `peerfinder-old/database/migrations/2021_08_08_164602_extend_user_profile.php`

### Tag my Profile — keep

As a Peer, I want to add Tags to my Profile, so that others with shared interests can find me.

**Acceptance criteria (target behaviour)**

- Given the Profile edit page, when a Peer types in the tag field, then existing Tags are suggested; new free-form Tags can also be entered. No limit on count.
- Tags are the same vocabulary as group tags.
- Saving with no Tags removes all Tags.
- Tags are shown on the Profile and are matched by Peer search.

**Code refs:** `peerfinder-old/app/Http/Controllers/Account/ProfileController.php`, `peerfinder-old/database/migrations/2021_11_13_105412_create_tag_tables.php`

### See group memberships on a Profile — keep

As a Peer, I want to see which groups another Peer belongs to, so that I can find groups through people.

**Acceptance criteria (target behaviour)**

- The Profile lists groups where the Peer's membership is approved and the group is public; private groups and pending memberships never appear.
- With none, an empty-state message is shown.

**Code refs:** `peerfinder-old/app/Http/Controllers/Profile/UserController.php` (`show`)

### Search for Peers — keep

As a Peer, I want to search for other Peers, so that I can find people with shared interests.

**Acceptance criteria (target behaviour)**

- Given a search term of at least 2 characters, then results are Peers with a confirmed email whose Tags contain the term, or whose name, about or slogan contain it.
- Results show avatar, name and slogan, link to the Profile, and are paginated.
- With no matches, a "no Peers found" message is shown.

**Code refs:** `peerfinder-old/app/Http/Controllers/Profile/UserController.php` (`search`), `peerfinder-old/resources/views/frontend/profile/user/search.blade.php`

### Look up recipients by name — keep

As a Peer, I want name suggestions while picking message recipients, so that I can address people quickly.

**Acceptance criteria (target behaviour)**

- Given at least 2 characters, then up to 15 Peers with a confirmed email whose name contains the term are suggested (name + username).

**Code refs:** `peerfinder-old/app/Http/Controllers/Profile/UserController.php` (`search`, JSON branch), `peerfinder-old/config/user.php`

### Award Supporter / Verified person — keep

As an Admin, I want to mark a Peer as Supporter or Verified person, so that their status is recognised.

**Acceptance criteria (target behaviour)**

- Only an Admin, in the admin backend, can set or clear either flag; Peers cannot change them.
- A flagged Peer shows the full badge(s) on their Profile and badge icons beside their name on their dashboard.

**Code refs:** `peerfinder-old/app/Nova/User.php`, `peerfinder-old/resources/views/components/ui/user/awards.blade.php`

### See Peer activity — keep

As an Admin, I want to see when Peers were last active, so that I can gauge platform usage.

**Acceptance criteria (target behaviour)**

- Each authenticated request records the Peer's last-seen time.
- In the admin backend, a Peer is "online" if last seen within 5 minutes; the backend shows last seen per Peer and a count of online Peers.
- Peers never see last-seen or online status.

**Code refs:** `peerfinder-old/app/Http/Middleware/SaveUserLastSeenTime.php`, `peerfinder-old/app/Nova/Metrics/OnlineUsers.php`

### Location — drop

Unused: the column exists but no screen reads or writes it.

**Code refs:** `peerfinder-old/database/migrations/2021_08_25_183916_add_location_to_users.php`

## Open questions

- None.
