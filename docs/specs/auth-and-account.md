# Auth & account

## Overview

How a Guest becomes a Peer and how a Peer manages their own account: registration, email confirmation, login/logout, password, email change, avatar, language/timezone settings, and account deletion. Profile editing and notification settings live under `/account` in the old app but are specced in "Profile & users" and "Notifications".

## Decision summary

| Feature                | Verdict | Note                                                        |
| ---------------------- | ------- | ----------------------------------------------------------- |
| Registration           | keep    | Name, email, password; locale & timezone detected           |
| Username               | keep    | Opaque random unique ID, used only in profile URLs          |
| Email confirmation     | keep    | Required before using the app                               |
| Login                  | keep    | Email + password, remember me, rate limited                 |
| Logout                 | change  | Deliberate POST action instead of a GET link                |
| Password reset         | keep    | By email link                                               |
| Password change        | keep    | Requires current password                                   |
| Email change           | keep    | Re-confirmation; allowed while unconfirmed                  |
| Avatar                 | keep    | Upload / delete, placeholder                                |
| Language & timezone    | keep    | en/de only                                                  |
| Account deletion       | keep    | Password-confirmed, permanent, blocked while owning groups  |
| Two-factor auth        | —       | Not present in the old app; nothing to rebuild              |

## User stories

### Register — keep

As a Guest, I want to create an account, so that I can take part as a Peer.

**Acceptance criteria (target behaviour)**

- Given the registration form, when I submit name (≤255), email (valid, unique, ≤255), password and matching confirmation, then a Peer account is created.
- Password must meet the minimum rule (at least 8 characters).
- My timezone is detected automatically from the browser.
- My language is taken from the browser's preferred language if it is an available language (en, de), otherwise the default language.
- A Username is assigned automatically (see "Username").
- A confirmation email is sent; until I confirm, I cannot use the app beyond the confirmation notice and email change.

**Code refs:** `peerfinder-old/app/Actions/Fortify/CreateNewUser.php`, `peerfinder-old/config/fortify.php`, `peerfinder-old/resources/views/frontend/auth/register.blade.php`

### Username — keep

As a Peer, I want a stable profile address, so that others can link to my profile.

**Acceptance criteria (target behaviour)**

- On registration, every Peer gets a random, unique, opaque Username (old app: 17 random alphanumeric characters; exact format is a build choice).
- The Username is used only in the profile URL; the Peer never chooses or edits it.

**Code refs:** `peerfinder-old/app/Models/User.php` (`boot`), `peerfinder-old/app/Helpers/Urler.php` (`createUniqueSlug`)

### Confirm email — keep

As a Peer, I want to confirm my email address, so that the platform knows it reaches me.

**Acceptance criteria (target behaviour)**

- Given an unconfirmed email, when I open any app page other than the confirmation notice or email change, then I am sent to the confirmation notice, where I can resend the email.
- When I follow the link in the email, then my email is confirmed and I can use the app.

**Code refs:** `peerfinder-old/routes/verified/`, `peerfinder-old/app/Providers/FortifyServiceProvider.php`

### Log in — keep

As a Guest, I want to log in with email and password, so that I can use my account.

**Acceptance criteria (target behaviour)**

- Given correct credentials, when I log in, then I land on the Dashboard.
- I can tick "remember me" to stay logged in across browser sessions.
- After 5 attempts per minute for the same email + IP, further attempts are refused until the minute passes.

**Code refs:** `peerfinder-old/app/Providers/FortifyServiceProvider.php`, `peerfinder-old/resources/views/frontend/auth/login.blade.php`

### Log out — change

As a Peer, I want to log out, so that nobody else can use my session.

**Acceptance criteria (target behaviour)**

- When I click "Log out", then my session ends and I land on the homepage.
- Logging out is a deliberate form submission (POST, CSRF-protected); merely visiting a URL or loading an embedded link does not log me out.

**Old behaviour:** `GET /logout` logs out, so any page could log a Peer out by embedding the link.

**Code refs:** `peerfinder-old/routes/web.php`

### Reset forgotten password — keep

As a Guest, I want to reset my password by email, so that I can regain access.

**Acceptance criteria (target behaviour)**

- When I request a reset for my email, then I receive a reset link.
- When I open the link and set a new password (with confirmation, same rules as registration), then I can log in with it.

**Code refs:** `peerfinder-old/app/Actions/Fortify/ResetUserPassword.php`

### Change password — keep

As a Peer, I want to change my password, so that I can keep my account secure.

**Acceptance criteria (target behaviour)**

- Given my correct current password and a valid new password with confirmation, then my password is changed.
- Given a wrong current password, then the change is refused with an error.

**Code refs:** `peerfinder-old/app/Http/Controllers/Account/PasswordController.php`, `peerfinder-old/app/Actions/Fortify/UpdateUserPassword.php`

### Change email — keep

As a Peer, I want to change my email address, so that notifications reach me.

**Acceptance criteria (target behaviour)**

- Given a new valid, unique email, then it is saved as unconfirmed, a confirmation email is sent, and I am shown the confirmation notice.
- Submitting the unchanged email changes nothing and tells me so.
- This is possible even while my current email is unconfirmed (to fix a mistyped address).

**Code refs:** `peerfinder-old/app/Http/Controllers/Account/EmailController.php`, `peerfinder-old/routes/verified/account.php`

### Manage avatar — keep

As a Peer, I want to upload or remove a profile picture, so that others recognise me.

**Acceptance criteria (target behaviour)**

- I can upload an image at least 300×300 px and at most 5 MB; it is auto-rotated and stored as JPEG, replacing any previous avatar.
- I can delete my avatar.
- Wherever an avatar is shown at a requested size, Peers without one see a placeholder.

**Code refs:** `peerfinder-old/app/Http/Controllers/Account/AvatarController.php`, `peerfinder-old/app/Helpers/Avatar.php`, `peerfinder-old/config/user.php`

### Language & timezone settings — keep

As a Peer, I want to choose my language and timezone, so that the app and its emails speak my language and show my local times.

**Acceptance criteria (target behaviour)**

- I can choose a language from the available languages (en, de) and any valid timezone.
- Emails to me use my chosen language.

**Code refs:** `peerfinder-old/app/Http/Controllers/Account/SettingsController.php`, `peerfinder-old/config/app.php`

### Delete account — keep

As a Peer, I want to delete my account, so that my data is removed.

**Acceptance criteria (target behaviour)**

- Given I still own peer groups, when I try to delete my account, then I am refused and told to hand over or delete them first.
- Given I own no peer groups, when I confirm with my correct password, then I am logged out and my account is deleted permanently and immediately (no grace period).
- On deletion: my avatar, notification settings, Matcher data and group requests are removed; my Talk replies remain without an author; Talk conversations I own are deleted (details in "Talk").

**Code refs:** `peerfinder-old/app/Http/Controllers/Account/AccountController.php`, `peerfinder-old/app/Models/User.php` (`deleting`), `peerfinder-old/modules/talk/src/Talk.php` (`cleanupForUser`)

## Open questions

- None. Two-factor auth and a deletion grace period are possible new features, tracked on the map's "Not yet specified".
