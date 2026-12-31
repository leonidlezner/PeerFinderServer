# Talk

## Overview

Talk lets Peers exchange Posts in Conversations. A **Direct conversation** is started by a Peer with one or more other Peers. A **Group conversation** exists once per Group and consists of its Members. Peers see all their Conversations in one list, get a header badge for unread Posts, and receive an email when Posts stay unread.

## Decision summary

| Feature                                                    | Verdict | Note                                                              |
| ---------------------------------------------------------- | ------- | ----------------------------------------------------------------- |
| Start a Direct conversation (from Profile or by selection) | keep    | Same set of Peers reuses the existing Conversation                |
| Who can take part                                          | change  | Peers only (Admins excluded); no blocking, no participant limit   |
| Rename a Conversation                                      | keep    |                                                                   |
| Change participants after creation                         | drop    | Start a new Conversation instead                                  |
| Group conversation                                         | keep    | One per Group, synced with Membership, Members only               |
| Write a Post                                               | keep    | Markdown, max 1000 characters                                     |
| Replies and Thread ordering                                | change  | One level of Replies; Threads ordered by latest activity          |
| Edit own Post                                              | change  | "Edited" marker added; deletion still not possible                |
| Conversations list and unread badge                        | keep    |                                                                   |
| Email for unread Posts                                     | keep    | Triggered internally; public trigger URL dropped                  |
| Account deletion                                           | change  | Conversations survive; Posts shown as "Deleted user"              |
| Join / leave a Conversation                                | drop    | Only used by Group requests, which are dropped                    |

## User stories

### Start a Direct conversation — keep

As a Peer, I want to start a Conversation with one or more Peers, so that we can talk privately.

**Acceptance criteria (target behaviour)**

- Given I view another Peer's Profile, when I click "Send message", then I see the form to start a Conversation with that Peer.
- Given I open "New conversation", when I select one or more Peers by name, then I see the form to start a Conversation with them.
- Given the form, when I submit it, then a first Post (required, max 1000 characters) is mandatory and a title (max 255 characters) is optional.
- Given no title is set, when the Conversation is shown, then its title is the names of the other participants.
- Given a Direct conversation with exactly the same set of participants (including me) already exists, when I try to start a new one, then I am taken to the existing Conversation instead.

**Code refs:** `peerfinder-old/modules/talk/src/Http/Controllers/ConversationController.php` (`select`, `createForUser`, `storeForUser`), `peerfinder-old/modules/talk/src/Talk.php` (`checkConversationCreation`, `createConversation`), `peerfinder-old/modules/talk/src/Models/Conversation.php` (`forUsers`, `getTitle`)

### Who can take part — change

As a Peer, I want to message any other Peer, so that I can reach people I find on PeerFinder.

**Acceptance criteria (target behaviour)**

- Given I am a signed-in Peer with a confirmed email, when I start a Direct conversation, then I can choose any Peer.
- Admins cannot be chosen and never take part in Conversations.
- There is no blocking and no limit on the number of participants.

**Old behaviour:** any signed-in, verified User could be selected by Username, including Admins.

**Code refs:** `peerfinder-old/modules/talk/config/talk.php` (middleware), `peerfinder-old/modules/talk/src/Http/Controllers/ConversationController.php` (`selectAndRedirect`)

### Rename a Conversation — keep

As a participant of a Direct conversation, I want to change its title, so that it is easy to recognise.

**Acceptance criteria (target behaviour)**

- Given I am a participant, when I edit the Conversation, then I can set or clear its title (max 255 characters).
- A Group conversation always shows the Group's title.

**Code refs:** `peerfinder-old/modules/talk/src/Http/Controllers/ConversationController.php` (`edit`, `update`), `peerfinder-old/modules/talk/src/Policies/ConversationPolicy.php`

### Change participants after creation — drop

As a participant, I want to add or remove participants, so that the right people are in the Conversation.

**Old behaviour:** any participant could replace the participant list when editing, including removing others. This broke the one-Conversation-per-set-of-Peers rule.

**Reason:** the participants of a Direct conversation are fixed at creation; to talk with a different set of Peers, start a new Conversation.

**Code refs:** `peerfinder-old/modules/talk/src/Http/Controllers/ConversationController.php` (`update`, `search_users`)

### Group conversation — keep

As a Member, I want a Conversation with all Members of my Group, so that the Group can coordinate.

**Acceptance criteria (target behaviour)**

- Each Group has exactly one Group conversation, shown on the Group page to Members only.
- Given a Peer becomes a Member, then they are added to the Group conversation; given they stop being a Member, then they are removed.
- Peers with a Join request are not participants.
- Given the Group is deleted, then its Group conversation is deleted.

**Code refs:** `peerfinder-old/app/Listeners/AddUserToConversationWhenJoiningPeergroup.php`, `peerfinder-old/app/Listeners/RemoveUserFromConversationWhenLeavingPeergroup.php`, `peerfinder-old/app/Listeners/DeleteConversationsForPeergroup.php`, `peerfinder-old/modules/matcher/src/Http/Controllers/PeergroupsController.php` (`show`)

### Write a Post — keep

As a participant, I want to write Posts, so that I can talk with the others.

**Acceptance criteria (target behaviour)**

- Given I am a participant, when I submit a Post, then it is saved (max 1000 characters) and the Conversation's latest activity is updated.
- Posts are written in Markdown; raw HTML is stripped; single line breaks are kept.
- Only participants can view a Conversation and its Posts.

**Code refs:** `peerfinder-old/modules/talk/src/Http/Controllers/RepliesController.php` (`store`), `peerfinder-old/modules/talk/src/Talk.php` (`createReply`, `renderReplyMessage`), `peerfinder-old/modules/talk/src/Models/Reply.php` (`rules`)

### Replies and Thread ordering — change

As a participant, I want to reply to a Post, so that discussions stay readable.

**Acceptance criteria (target behaviour)**

- Given a top-level Post, when I reply to it, then my Reply is added to its Thread.
- Given a Reply, when I reply to it, then my Reply is added to the same Thread (one level only) and shows which Post it answers.
- Threads are ordered by latest activity (newest first) and paginated, 20 Threads per page.
- On opening a Conversation, the most recent Post is highlighted and can be jumped to.

**Old behaviour:** Replies could nest without limit; Threads were ordered by the creation time of their top-level Post.

**Code refs:** `peerfinder-old/modules/talk/src/Models/Conversation.php` (`getReplies`), `peerfinder-old/modules/talk/src/Talk.php` (`repliesTree`)

### Edit own Post — change

As a participant, I want to edit my own Posts, so that I can fix mistakes.

**Acceptance criteria (target behaviour)**

- Given a Post I wrote, when I edit it, then the new text is saved (same rules as a new Post), with no time limit.
- An edited Post shows an "edited" marker to all participants.
- Posts cannot be deleted.

**Old behaviour:** edits were possible without any marker.

**Code refs:** `peerfinder-old/modules/talk/src/Http/Controllers/RepliesController.php` (`show`, `update`), `peerfinder-old/modules/talk/src/Policies/ReplyPolicy.php`

### Conversations list and unread badge — keep

As a Peer, I want to see all my Conversations and know when something is unread, so that I don't miss Posts.

**Acceptance criteria (target behaviour)**

- "My conversations" lists my Direct and Group conversations, ordered by latest activity; unread ones are highlighted.
- A Conversation is unread for me when someone else posted since I last opened it; opening it marks it as read.
- The header shows a messages badge while I have unread Conversations; it refreshes without reloading the page.
- Given I click the badge, when I have unread Conversations, then the most recent unread one opens; otherwise the list opens.

**Code refs:** `peerfinder-old/modules/talk/src/Components/ConversationsList.php`, `peerfinder-old/modules/talk/src/Talk.php` (`dynamicConversationsUrl`), `peerfinder-old/app/Http/Controllers/HeartbeatController.php`, `peerfinder-old/resources/views/components/ui/sections/header.blade.php`

### Email for unread Posts — keep

As a Peer, I want an email when Posts stay unread, so that I notice them while away.

**Acceptance criteria (target behaviour)**

- Given a Conversation has been unread for me for 60 minutes, then I get one email naming the Conversation with a link to it.
- No further email is sent for that Conversation until I have read it, even if more Posts arrive.
- Given I have disabled unread-message notifications in my settings, then no email is sent; every email contains an unsubscribe link.
- Emails are sent by an internal scheduled mechanism; there is no public trigger URL.

**Old behaviour:** sending was triggered by an unauthenticated public `GET /conversations/api/process-receipts` (called by the old host's web cron), one email per call.

**Code refs:** `peerfinder-old/modules/talk/src/Talk.php` (`sendNotificationsForReceipts`), `peerfinder-old/modules/talk/routes/api.php`, `peerfinder-old/app/Listeners/SendUserHasUnreadReplies.php`, `peerfinder-old/app/Notifications/UserHasUnreadReplies.php`

### Account deletion — change

As a Peer, I want my Conversations to stay intact when another participant deletes their account, so that I don't lose them.

**Acceptance criteria (target behaviour)**

- Given a Peer deletes their account, then their Posts remain and are shown as written by "Deleted user", and they are removed from all Conversations.
- Conversations the deleted Peer started are kept for the remaining participants.
- Given a Direct conversation is left with only one participant, then it stays readable but no new Posts can be written.

**Old behaviour:** Conversations the deleted Peer had started were deleted for everyone, including all others' Posts.

**Code refs:** `peerfinder-old/modules/talk/src/Talk.php` (`cleanupForUser`), `peerfinder-old/app/Http/Controllers/Account/AccountController.php`

### Join / leave a Conversation — drop

As a Peer, I want to join or leave an open Conversation.

**Old behaviour:** only Conversations of Group requests could be joined or left.

**Reason:** Group requests are dropped (see `group-requests.md`).

**Code refs:** `peerfinder-old/modules/talk/src/Policies/ConversationPolicy.php` (`join`, `leave`)

## Open questions

- None.
