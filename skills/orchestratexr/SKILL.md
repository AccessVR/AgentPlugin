---
name: orchestratexr
description: Use whenever someone asks to do anything in OrchestrateXR, such as building or changing an Experience, Character, Thread, Course, Asset or Guide, finding a record, getting a link to share, or checking how learners did. Explains how the product's records fit together, how to find and run its tools, which organization to work in, what to confirm before a change, how to read a refusal, and which guide covers each job.
---

# Working in OrchestrateXR

Every call runs as the signed-in person, and their memberships and roles
decide what it reaches. Read this once, then the guide for the job.

## The records and how they fit together

- **Experience**: an immersive lesson made of **scenes**, each a 360° image or
  video. A scene holds **layers**: text cards, questions, media, and
  **hotspots** that move the learner to another scene, show a card, or open a
  link.
- **Character**: what a learner talks to. It pairs a **Persona** (how it
  thinks and behaves, speaking in a **Voice**) with a **Replica** (the face a
  learner sees), and adds its own scenario and greeting.
- **Thread**: an ordered lineup of Characters a participant moves through.
- **Report Type**: how conversations are scored, built from **Measurables**
  (one criterion each). On a Character it scores each conversation with that
  Character. On a Thread it scores the whole run.
- **Goals**: targets a learner can meet during a conversation. They live in a
  library and are assigned to Characters.
- **Course**: an ordered list of Experiences, Characters, Threads, Guides and
  Assets that learners are enrolled in. A learner's enrollment is an
  Assignment.
- **Assets**: images, 360° media, video, audio and documents.
- **Guides**: written pages for learners to read and for Personas and
  Characters to draw on as knowledge.
- **Sessions** and **Conversations**: what learners did. A Session is one run
  of an Experience, Character or Thread, with its score and reports. A
  Conversation holds the transcript and the Goals reached.
- **Projects**: where an organization plans content: a brief, the people it
  answers to, the source material behind it, and the content it produces.

## Starting something new

When someone wants something new built, design it before building it. Read
`design-training`, and offer to keep the thinking in a Project
(`plan-a-project`), so the brief, the people it answers to and the source
material stay with the content it produces. Skip it for a change to something
that already exists, or when the person would rather go straight to building.

## Finding and running tools

- For a job that takes several tools, read its guide first with
  `get-skill-tool {name}`. Call it directly, the same way you call
  `search-docs-tool {q}` and `get-doc-tool {slug}` for how-to questions about
  the product.
- Otherwise call `search_tools` with the job in plain words ("publish a
  course", "who is enrolled"). Each result gives the tool's exact name, its
  arguments, and `run_with`.
- Run catalog tools through the executor `run_with` names:
  `execute_read_tools` for read-only tools, `execute_write_tools` for the
  rest. Pass exact names:
  `{"calls":[{"name":"list-courses-tool","arguments":{"search":"Onboarding"}}]}`.
  When a guide names a tool, skip the search and call the executor.
- One executor call runs up to 10 calls in order and stops at the first
  error. A batch holding a tool that belongs to the other executor is refused
  before anything in it runs. When a call needs an id from an earlier result,
  make a second executor call.
- A batch whose results are too large to return keeps the results that fit.
  The call that overflowed did run: its result says so, and the calls after it
  are listed under `not_run`. Never repeat a write to see its result; run only
  the `not_run` calls, in a new executor call.
- A tool the search can't find isn't available to this account. Don't guess
  names, and pass only the arguments a tool declares.
- Every account gets 60 tool calls a minute. Page long lists with `limit`
  and `cursor`.

## Picking the organization

- `list-organizations-tool {scope}` with `scope` "mine" lists the person's
  organizations (run with `execute_read_tools`). Each result's
  `access.can_author_content` says whether they can create content there.
- Create tools take `organization` (id or exact name). If the person belongs to
  more than one organization and hasn't said which, ask, then pass it on every
  create in the job. Without it, the create is refused, except
  `create-project-tool`, which puts the Project in the organization the
  person is working in.
- List tools span every organization the person belongs to unless you pass
  `organization`.

## People and Groups

For Org Admins and Training Directors.

- `list-users-tool {search}` finds a person and their `id`.
- **Bringing people in, changing roles, taking people out** (run with
  `execute_write_tools`):
  - `invite-to-organization-tool {name, email, role, organization?}`. A new
    address gets an account at once and a welcome email. An existing account
    is asked to join and becomes a member on accepting.
  - `change-organization-role-tool {user_id, role, organization?}` replaces
    the member's role.
  - `remove-from-organization-tool {user_id, organization?, reassign_content_to_user_id?}`
    takes someone out and keeps their account. If they own content there, the
    refusal names the members who can take it over.

  Each sends email or changes what someone can reach, so restate the person,
  the organization and the role by name first. A refused role comes back with
  the roles this person may give.
- **Invitations not yet accepted.** `list-organization-invitations-tool {organization?, include_closed?}`
  (run with `execute_read_tools`) lists them.
  `resend-organization-invitation-tool {email, organization?}` and
  `revoke-organization-invitation-tool {email, organization?}` follow up (run
  with `execute_write_tools`).
- `organization` (id or exact name) says which organization, when the person
  manages people in more than one. Left out, it's the one they're working in.
- A **Group** is a named set of an organization's people, such as a class or
  cohort, that is enrolled in Courses together. Anyone in the organization can
  be a member, whatever their role. `list-groups-tool {organization?, search?, archived?}`
  finds Groups, and `get-group-tool {id}` lists one Group's members (both run
  with `execute_read_tools`).
- `create-group-tool {name, organization?, description?, user_ids?}`,
  `update-group-tool {id, name?, description?, archived?}` and
  `update-group-members-tool {id, add_user_ids?, remove_user_ids?}` change
  them (run with `execute_write_tools`). Read the Group first. Restate the
  Group and each person by name, and say that a person added is enrolled at
  once in the open Courses the Group is enrolled in, which emails them.
  Taking someone out of a Group, or archiving it, doesn't withdraw anyone from
  a Course. `archived: false` restores an archived Group.

## Before changing anything

- Read-only tools need no confirmation. Before any `execute_write_tools`
  call, say which record and what will change, and get a yes.
- For publishing, deleting, granting, spending tokens, or sending anything,
  restate the record by name and get an explicit yes.
- Some tools replace a whole list, such as a Course's items or a Thread's
  lineup. Whatever you leave out is removed. Read the current list first.
- Relay any warnings a write returns. If a record is locked by another editor,
  say who and don't retry.

## Draft, then publish

Edits to content change the draft. Learners keep the published version until
the matching publish tool runs: `publish-experience-tool`,
`publish-character-tool`, `publish-persona-tool`, `publish-thread-tool`,
`publish-report-type-tool`, `publish-course-tool`, or `publish-guide-tool`.
After editing something learners already use, remind the person to publish.

Some settings skip the draft and apply the moment they're saved: visibility
everywhere; a Character's recording, time limit, report type, prebrief,
survey and contact collection; every Thread setting outside its lineup; and a
Course's enrollment, dates and thumbnail. Each update tool's description lists which of its fields
apply at once. Confirm those as changes to what learners get now.

## Reading refusals

- **"wasn't found, or isn't available to you"**: the id is wrong or out of
  reach. Check it with the list tool the message names. Don't repeat the call.
- **"Unauthorized"**: the person isn't signed in, or can't use that tool at
  all. Stop and explain. Don't retry or look for a way around it.
- **"MCP access is turned off for this OrchestrateXR account"**: every
  call will be refused until OrchestrateXR support turns it back on. Stop and
  tell the person. Don't retry or reconnect.
- **"Content from another organization cannot be referenced here"**:
  OrchestrateXR support can subscribe the organization to that content.
  Offer a ticket with
  `create-support-ticket-tool {subject, description}` (run with
  `execute_write_tools`), reading both back to the person first.

## Changing the organization's own settings

An organization's Org Admins and its owner can change its name, description
and Guides address (`slug`), its logo, skybox and header images, its brand
colors, its public profile links, its billing and technical contacts, and a
few preferences. Other members can't.

1. `get-organization-tool {id}` (run with `execute_read_tools`). Its
   `settings` block holds exactly the keys this person may change, with their
   current values. No `settings` block means they can't change any.
2. Say what will change and get a yes. Changing `slug` breaks existing links
   to the organization's published Guides.
3. `update-organization-tool {id, ...}` (run with `execute_write_tools`) with
   only the confirmed keys. `color_palette` replaces the whole palette, so
   send back the colors that aren't changing too. Images are image Asset ids.
   A new contact email gets a confirmation link and takes effect once it's
   clicked.

Feature switches, seats, the contract, the trial, the email domain and single
sign-on are changed by OrchestrateXR support. A request that includes one is
refused, naming it, and nothing changes. Offer a support ticket.

## Links

Share only URLs a tool returned. Never build one from an id.

- `url` opens the record's screen, for the people who work on it.
  `share_url` is the link to send to learners. Unless it's clear, ask which
  one the person wants.
- When `share_url` is null, give the reason the tool gives. Never offer `url`
  in its place: the people it's sent to can't open it.
- To put an Experience, Character or Thread in a learning management system
  (LMS), `get-scorm-package-tool {type, id, scorm_version?}` (run with
  `execute_read_tools`) builds a SCORM package and returns its
  `download_url`, for the person to download and upload to the LMS. `type`
  is `experience`, `character` or `thread`. Leave `scorm_version` out for
  SCORM 2004, and pass `scorm-1.2` only when the LMS won't accept 2004. The
  link expires after an hour; call the tool again rather than reusing an old
  one.

## Guides for each job

| Job | Guide |
| --- | --- |
| Work out what to build: the behavior to change, why it isn't happening, objectives, and what kind of content fits | `design-training` |
| Plan in a Project: its brief, people, resources, deliverables and stage | `plan-a-project` |
| Build or change an Experience: scenes, layers, hotspots, questions | `build-experience` |
| Set up a Character, its Persona and Replica, its Goals, and the Thread and Report Type around it | `build-conversation` |
| Upload, import or generate images, video, audio and documents | `add-assets` |
| Turn documents and websites into Guides a Persona can draw on | `knowledge-from-sources` |
| Put content in a Course, publish it, enroll learners, and see who is enrolled | `assemble-course` |
| See how learners did: Sessions, transcripts, scores, Goals, Course progress | `review-results` |

Read one with `get-skill-tool {name}`. When a guide points to a reference
file, read it with `get-skill-tool {name, file}`. A guide that creates or
changes one kind of content is hidden from an account whose role can't create
that kind.
