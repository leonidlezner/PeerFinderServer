# Group requests

## Overview

In the old app, a Group request is a post on a board at `/requests` (menu item "Requests"). A Peer uses it to look for others who want a Group on a topic that doesn't have one yet. Each request has a title, a Markdown description and languages, plus a public Conversation that any Peer can join. **The whole area is dropped:** the rewrite has no Group requests.

## Decision summary

| Feature                                  | Verdict | Note                                     |
| ---------------------------------------- | ------- | ---------------------------------------- |
| Requests board (own / others' lists)     | drop    | Whole feature not rebuilt                |
| Create / edit / delete a request         | drop    | Whole feature not rebuilt                |
| Public Conversation on a request         | drop    | Whole feature not rebuilt                |
| Cleanup of requests on account deletion  | drop    | Nothing to clean up                      |
| Admin management of requests             | drop    | Nothing to manage                        |

## User stories

### Group requests — drop

As a Peer, I want to post a request for a Group that doesn't exist yet and talk with interested Peers, so that a new Group can form.

**Old behaviour:**

- Any signed-in Peer can list requests. A confirmed email is not required.
- Any signed-in Peer can create a request (title up to 255 characters, Markdown description up to 500, at least one language) and view any request.
- Only the author can edit or delete a request; deleting asks for confirmation first.
- Each request gets one Conversation, which starts with only the author. Any Peer can join or leave it.
- Deleting a request deletes its Conversation. Deleting an account deletes that Peer's requests.
- Admins can edit a request's user, title and description in Nova.
- Requests are never linked to Groups.

**Reason:** the user decided to skip the feature entirely.

**Code refs:** `peerfinder-old/modules/group_requests/`, `peerfinder-old/app/Nova/GroupRequest.php`, `peerfinder-old/modules/talk/src/Policies/ConversationPolicy.php` (`join`/`leave`), `peerfinder-old/modules/talk/src/Models/Conversation.php` (`isOwnerGroupRequest`)

## Open questions

- None.
