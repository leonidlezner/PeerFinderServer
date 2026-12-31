# PeerFinder

PeerFinder connects people (**Peers**) with each other. This glossary covers the language shared by the legacy PHP app and its Django rewrite.

## Language

### People

**Guest**:
A visitor who is not signed in.
_Avoid_: Anonymous user, visitor

**User**:
A registered account of any **User Type**.
_Avoid_: Account, member

**User Type**:
The kind of **User** a person is, such as **Peer**. Future types (Moderator, Coach) are not part of the first rewrite.
_Avoid_: Role

**Peer**:
The **User Type** of the people PeerFinder exists for; the only **User Type** in the first rewrite.
_Avoid_: Member, frontend user

**Username**:
A random, unique, unchangeable identifier assigned to a **User** at registration, used only to address their profile. Not chosen or seen as a name.
_Avoid_: Handle, slug, display name

**Admin**:
A **User** who only operates the admin backend; an Admin is never a **Peer** and cannot take part in the platform (e.g. join peer groups).
_Avoid_: Backend user, staff

**Supporter**:
A **Peer** an **Admin** has marked as supporting PeerFinder; shown as a badge.

**Verified person**:
A **Peer** an **Admin** has confirmed to be who they claim; shown as a badge.

### Profiles

**Profile**:
A **Peer**'s public-to-Peers page introducing them, addressed by their **Username**.
_Avoid_: User page, account page

**Tag**:
A free-form keyword describing an interest; shared by **Profiles** and peer groups.
_Avoid_: Keyword, label

**Profile Link**:
A URL a **Peer** lists on their **Profile** pointing to themselves elsewhere (homepage, social sites).
_Avoid_: Social profile, homepage

**Peer search**:
Finding **Peers** by matching a term against their **Tags** and **Profile** text.
_Avoid_: User search

### Groups

**Group**:
A set of **Peers** who meet to work on a shared topic, found and joined through PeerFinder.
_Avoid_: Peergroup, Peer group

**Owner**:
The single **Member** responsible for a **Group**; always a **Member** of it.
_Avoid_: Founder, Creator

**Co-owner**:
A **Member** the **Owner** has given rights to manage the **Group**.

**Member**:
A **Peer** whose **Membership** in a **Group** is approved.

**Membership**:
A **Peer**'s belonging to a **Group**; either approved or a **Join request**.

**Join request**:
A **Membership** waiting for approval by the **Owner** or a **Co-owner**.
_Avoid_: Pending membership

**Closed**:
A **Group** that only invited **Peers** can join.
_Avoid_: Completed

**Invitation**:
A request to a **Peer** to join a **Group**, sent by one of its **Members**.

**Appointment**:
A scheduled meeting of a **Group**.
_Avoid_: Event, meeting

### Talk

**Conversation**:
A set of **Peers** exchanging **Posts**; either a **Direct conversation** or a **Group conversation**.
_Avoid_: Chat, Talk, Thread

**Direct conversation**:
A **Conversation** a **Peer** starts with chosen **Peers**; its participants are fixed, and there is at most one per set of participants.

**Group conversation**:
The single **Conversation** of a **Group**, whose participants are its **Members**.

**Post**:
A message written in a **Conversation**.
_Avoid_: Message, Comment

**Reply**:
A **Post** answering a top-level **Post**, within its **Thread**.

**Thread**:
A top-level **Post** together with its **Replies**.

### Dashboard

**Dashboard**:
A **Peer**'s personal home page, shown after login.
_Avoid_: Home, start page

**Infocard**:
A hint card an **Admin** writes for a **Peer** to read, which the Peer may close for good.
_Avoid_: Banner, notice
