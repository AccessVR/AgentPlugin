---
name: assemble-course
description: Build or change a Course in OrchestrateXR and publish it. Use when someone wants to put Experiences, Characters, Threads, Guides or Assets in order for learners, lock items until the one before is done, add a debrief, set due dates, visibility or self-enrollment, reorder or remove Course content, publish or archive a Course, enroll or withdraw people and Groups, reset a learner's progress, or check who is enrolled and who has finished.
metadata:
  requires: authoring:course
---

# Assemble a Course

A Course is an ordered list of content that learners work through. Each
learner's enrollment in a Course is an Assignment.

## Before you start

- **New work is designed first.** If this is a new Course rather than a
  change to one that exists, and the work has no Project yet, read
  `design-training` before building, and offer to keep that thinking in a
  Project (`plan-a-project`). Once the Course exists, link it to its
  Project. Skip this when the person would rather go straight to building.
- Org Admins and Training Directors build Courses, in organizations with
  Learning Management turned on. If `create-course-tool` answers
  "Unauthorized", either the person's role can't build Courses there or
  Learning Management is off for that organization. Only OrchestrateXR
  support can turn it on. Offer a support ticket.
- If the person belongs to more than one organization and hasn't said which,
  ask, and pass `organization` when you create the Course. Every item must
  belong to that organization or be shared with it.
- Every write here runs with `execute_write_tools`. Say what will change and
  get a yes first. Restate the Course's name before publishing or deleting.

## 1. Find the content

Resolve each item to an id with its list tool. All of these run with
`execute_read_tools`, and they can go in one batch:

- Experiences: `list-experiences-tool {search, organization?}`
- Characters: `list-characters-tool {search, organization?}`
- Threads: `list-threads-tool {search, organization?}`
- Guides: `list-guides-tool {search, organization?}`
- Assets: `list-assets-tool {search, organization?}`

Each result says whether it has been published. Learners get the published
version of each item, so point out any item that has never been published.

## 2. Create the Course

`create-course-tool {organization?, name, description?, learning_objectives?, visibility?, due_date_mode?, due_date?, due_days_after_enrollment?, self_enrollment_enabled?, debrief_enabled?, debrief_character_id?, debrief_remembers_conversations?, debrief_recalls_direct_conversations?, daily_call_enabled?, daily_call_character_id?, daily_call_remembers_conversations?, daily_call_recalls_direct_conversations?, language?}`

- Only `name` is required. Propose the rest from the conversation rather than
  asking field by field.
- `visibility`: `private` (the default), `unlisted` (reachable by link and by
  members, kept out of the Courses gallery), or `secret`. Only OrchestrateXR
  support staff can make a Course `public`.
- Due dates: `due_date_mode` is `none`, `fixed` (send `due_date`), or
  `relative` (send `due_days_after_enrollment`, at least 1). Use `relative`
  when people join on a rolling basis.
- `self_enrollment_enabled` is on unless you turn it off. Off means only
  administrators enroll learners. Either way, a person can only be enrolled in
  a Course that an organization they belong to built or bought.
- `enrollment_required: false` (**Enrollment Required**) opens the Course to
  people who never enroll: anyone who can reach it opens its unlocked items and
  talks with its debrief Character at any time. Only OrchestrateXR support staff
  can set it. When the Course is `unlisted` or `public`, the update and publish
  tools answer with `warnings` naming what would stop a visitor or use the
  organization's Minutes. Relay them before publishing.
- A debrief needs a Character: set `debrief_enabled` and
  `debrief_character_id` (from `list-characters-tool`). Do this before
  turning on a debrief after an individual item.
- Memory is set on each Character where it's entered, never for the whole
  Course: on each Character item in `set-course-items-tool` (below), and here
  for the debrief Character. `debrief_remembers_conversations: true`
  (**Debrief Character Remembers Conversations**) lets the debrief Character
  remember its debriefs with each person across the Course, so a later debrief
  can pick up what an earlier one covered.
  `debrief_recalls_direct_conversations: true` (**Include Direct
  Conversations**, under **Debrief**) lets it also recall what it learned about
  each person in conversations they opened with it directly, as long as its
  debriefs are remembered. Both are off unless you turn them on.
- A daily call gives everyone enrolled one call a day with a Character, beside
  the Course's items: set `daily_call_enabled` and `daily_call_character_id`
  (**Daily Call Enabled**, **Daily Call Character**). It's for practice that
  works better a little every day. Learners find it on their **Daily Call**
  screen. It never counts toward finishing the Course, it stays after the
  Course is finished, and it runs in the Course's `language` when one is set.
  `daily_call_remembers_conversations: true` lets the Character remember each
  person from one call to the next, in the one memory it shares with its own
  Character items in the Course, and
  `daily_call_recalls_direct_conversations: true` adds what it learned in
  conversations opened with it directly. Before each call the Character is
  given the record of what the learner has done in the Course so far, and a
  Course with a debrief gives the debrief Character these calls. Say so to the
  human, since learners are told too.
- `language` (**Language**) holds every conversation the Course launches to
  one spoken language, as a code such as `es`, `fr` or `it`, and takes the
  language choice out of the launch window. Set it on a language Course. Leave
  it out to let each learner choose, or to leave it to a Character that sets
  a `language` of its own. The Course's debrief is the exception: it
  starts in the learner's own primary language, from their profile. Setting
  `language` translates nothing, so write each Character's Persona, greeting
  and `conversational_context` in the language it will speak.
- In a language Course for beginners, turn on `tap_to_send` on the Characters
  learners practise with (`update-character-tool`, then
  `publish-character-tool`). Each then waits for the learner to tap to send
  before it answers, so a long pause doesn't end their turn. Leave it off on
  the debrief Character, which speaks the learner's own language.
- The debrief Character is given a record of what the learner did: transcripts
  of Character and Thread items, the scores from their reports, the scenes,
  hotspots, answers and score of Experience items, and the transcripts of video
  and audio Assets the learner opened. A debrief part way through covers the
  items finished since the learner's last debrief, and the closing debrief
  covers them all. So its `conversational_context` should say how to run the
  debrief, not describe what happened or say it can't see results.

Change settings later with
`update-course-tool {id, name?, visibility?, due_date_mode?, due_date?, due_days_after_enrollment?, self_enrollment_enabled?, debrief_enabled?, debrief_character_id?, debrief_remembers_conversations?, debrief_recalls_direct_conversations?, daily_call_enabled?, daily_call_character_id?, daily_call_remembers_conversations?, daily_call_recalls_direct_conversations?, language?, thumbnail_asset_id?}`.
Only the fields you pass change.

On a published Course, every setting waits for publishing except
`visibility`, which reaches learners the moment you save it. Confirm a
visibility change as a change to who can reach the Course now. A changed due
date reaches enrolled learners, their reminders included, once the Course is
published.

## 3. Set the items

`set-course-items-tool {id, items, confirm_removals?}` replaces the whole list. Each entry is
`{"type": ..., "id": ..., "gated": ..., "retry_enabled": ..., "retry_limit": ..., "debrief_enabled": ..., "remembers_conversations": ..., "story_minute": ..., "recalls_direct_conversations": ...}`,
with `type` one of `experience`, `character`, `thread`, `guide`, `asset`.
Position comes from the order of the array.

- `gated: true` locks an item until the one before it is complete. Don't gate
  the first item; nothing comes before it.
- `retry_limit` caps retries (at least 1). `null` removes a cap.
- `retry_enabled: false` turns retries off, so the item can be completed
  once. It's the **Allow Retries** switch in the Course editor.
- `debrief_enabled: true` runs the Course's debrief Character right after that
  item.
- `remembers_conversations: true` (**Remember Conversations**) lets a Character
  item's Character remember each person across the whole Course, such as a
  patient the learner sees again in a later item. Set it on every item of the
  Character that should share the memory, and leave it off for an assessment
  that should start fresh. Each Character only remembers its own
  conversations. Only Character items take it; a Thread sets it on each step
  with `set-thread-characters-tool`.
- `story_minute` (**Clock** set to **Story time**, with its **Day and Time**)
  places a Character item in the scenario's story, in minutes from the start
  of Day 1: Day 3 at 9:00 AM is `2 * 1440 + 9 * 60 = 3420`. Characters then
  forget on the story's clock, so "two hours later" in the story stays two
  hours however many days pass between classes. `null` puts the item back on
  **Real time**. Only Character items take it; a Thread sets it on each step
  with `set-thread-characters-tool`. Tell the human the day and time, never
  minutes.
- `recalls_direct_conversations: true` (**Include Direct Conversations**) lets
  a Character item's Character also recall what it learned about each person
  in conversations they opened with it directly, as long as the item is
  remembered. It can't change those memories, and what it learns in the Course
  stays in the Course. Only Character items take it; a Thread sets it on each
  step with `set-thread-characters-tool`. Leave it off where the scenario has
  the Character meeting the person for the first time.
- List each item once. A list that repeats an item is refused, and so is an
  entry with a key the tool doesn't take.

A new item gets the defaults: not gated, retries allowed with no limit, no
debrief.

**Changing an existing Course.** Read it first with `get-course-tool {id}`
(run with `execute_read_tools`). Its `items` come back in the same shape this
tool takes. Edit that list and send all of it back.

- An item you leave out is removed, once you confirm the removal (below).
- An item already in the Course keeps any setting its entry leaves out, so
  `{"type": ..., "id": ...}` alone moves it without changing how it behaves.
  Name a setting only to change it.
- **Removing an item takes it out of every learner's Course once you
  publish.** Until then learners keep working through it. Their completion
  records are kept, and adding the same item back restores them. A list that
  leaves items out is refused, with nothing changed. The refusal names each
  item and how many completion records it holds, and gives the
  `confirm_removals` value to send. Tell the person which items would be
  removed, and get a yes for that specifically. Then send the same `items` with that `confirm_removals`.
  A confirmation that names an item the list keeps is refused too.
  Reordering and changing settings keep learners' progress.
- Relay the `warnings` the response returns.

## 4. Publish

`publish-course-tool {id}` makes the current items and settings what learners
get. Until then, learners keep the
published order, gating and retry settings, so a change to them doesn't lock
or unlock anything for a learner yet. An unpublished Course shows learners
nothing. Publishing a Course with no
items is allowed, but nobody can start it, and the response warns you.

After any change to a published Course, remind the person to publish again.
Check the draft state with `get-course-tool {id}`: `publish.has_unpublished_changes`.

## 5. Enrolling learners

Publish first: learners can't see an unpublished Course, and enrolling still
emails them.

1. Find who to enroll with
   `list-enrollment-targets-tool {id, search?, limit?}` (run with
   `execute_read_tools`). It returns the `people` and `groups` that can be
   enrolled in this Course. Each person's `enrollment_status` is `null` if
   they've never been on it, otherwise `active`, `completed` or `withdrawn`.
   Each Group says whether it's `enrolled`.
2. Name the Course and every person and Group, say that each person newly
   enrolled gets an email, and get a yes.
3. `enroll-in-course-tool {id, user_ids?, group_ids?}` (run with
   `execute_write_tools`). Send at least one of the two lists.

- A Group's current members are enrolled, and so is anyone who joins it
  later, so adding someone to an enrolled Group with
  `update-group-members-tool {id, add_user_ids}` (run with
  `execute_write_tools`) enrolls them too.
- Someone who had been withdrawn comes back with their earlier progress and
  isn't emailed again. Someone already enrolled is left as they are.
- Relay the `warnings`. The response lists who was `enrolled`, `reinstated`
  and `already_enrolled`, and how many members each Group added.

The Course's **Share** button gives the link learners use to find the Course
and enroll themselves. Give the person the Course's `url` from a tool result
to open that screen. Never build a learner link yourself.

### Withdrawing learners or Groups

`withdraw-from-course-tool {id, user_ids?, group_ids?}` (run with
`execute_write_tools`). Name the Course and everyone being withdrawn, and get
a yes first. Nobody is emailed.

- A withdrawn person keeps their progress. Enrolling them again picks up where
  they left off.
- Withdrawing a Group removes only the enrollments that Group made, and stops
  enrolling its new members. People who enrolled themselves or came through
  another Group stay.

### Resetting a learner's progress

`reset-course-progress-tool {id, user_ids}` (run with `execute_write_tools`)
starts enrolled learners over. **It permanently deletes their completion
records for every item and debrief in the Course, and can't be undone.**
Restate the Course's name and each learner's name, say their progress will be
erased for good, and get a yes for that specifically. Their Sessions and
Conversations are kept. If anyone named isn't enrolled, nothing is reset.

## 6. Who is enrolled, and who has finished

`list-assignments-tool {course_id, status?, search?, limit?, cursor?}` (run
with `execute_read_tools`) lists enrollments, newest first, with each
learner's name and email, `enrolled_at`, `completed_at`, and
`source_group` when a Group enrolled them. `status` is `active`,
`completed`, or `withdrawn`. Pass `user_id` instead of `course_id` for
everything one person holds.

An Assignment is complete only when every item and every debrief is done. The
tool doesn't report progress item by item. For how far someone got, or how
they scored, read `get-skill-tool {name}` with `review-results`.

## Archiving a Course

`delete-course-tool {id}` archives the Course. It disappears from learners'
lists, and enrollments and progress stay in the archive. OrchestrateXR support
can recover it. Before calling, read `enrollment_count` from
`get-course-tool {id}` and restate the Course's name and that count.

## If you're working in a Project

Link the new Course to the Project as a deliverable with
`link-project-content-tool {project, action, type, id}` (run with
`execute_write_tools`; `action` "link", `type` "course").
