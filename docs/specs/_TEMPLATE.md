# <Area>

<!--
Spec conventions (decided in "Spec format and template", issue #2):

- English only. When unsure how to translate a German term from the old app, ask.
- Use terms from GLOSSARY.md.
- Actors: Guest, Peer, Admin. An Admin only operates the admin backend and is never a Peer.
  Supporter / Verified person are attributes of a Peer; write a separate story only where behaviour differs.
- Verdicts (one per story):
  - keep:   rewrite behaves the same from the user's point of view (wording, UI, internals may differ).
  - change: feature stays, behaviour changes. Acceptance criteria describe the new behaviour;
            "Old behaviour" records the difference.
  - drop:   not rebuilt; one-line reason. Data-migration concerns belong to the (out-of-scope) migration effort.
- Acceptance criteria describe the target behaviour for the Django rewrite.
-->

## Overview

<One paragraph: what this area is for and who uses it.>

## Decision summary

| Feature | Verdict | Note |
| ------- | ------- | ---- |
|         |         |      |

## User stories

### <Story title> — keep | change | drop

As a <Guest | Peer | Admin>, I want <goal>, so that <benefit>.

**Acceptance criteria (target behaviour)**

- Given … when … then …

**Old behaviour** (change/drop only): <what the PHP app does today>

**Code refs:** `peerfinder-old/...`

## Open questions

- …
