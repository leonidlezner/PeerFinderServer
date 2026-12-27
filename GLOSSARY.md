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
