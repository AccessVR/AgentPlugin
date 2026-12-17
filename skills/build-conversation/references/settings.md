# Character and Thread settings

Some of these change the draft and reach learners only when the Character or
Thread is published. The rest apply the moment you save them, without
publishing, so confirm those as changes to what learners get now. The
**Applies** column says which.

## Character settings

Set with `update-character-tool {id}` plus only the fields that change.
`get-character-tool {id}` reads every one of them back.

| Argument | What it does | Values | Applies |
| --- | --- | --- | --- |
| `name`, `description` | Gallery name and card text. | text | on publish |
| `tags` | The whole tag list, by name. Replaces the tags it had; a new name creates the tag, and an empty list removes them all. `create-character-tool` takes it too. | list of names | at once |
| `conversational_context` | The scenario the Persona is given for every conversation with this Character. | text | on publish |
| `custom_greeting` | The opening line. | text, or null for none | on publish |
| `custom_greeting_type` | `literal` speaks the greeting word for word. `prompt` treats it as an instruction to improvise a fresh greeting each time. | `literal`, `prompt` | on publish |
| `wait_for_participant_to_greet` | Stay silent until the learner speaks first. | true, false | on publish |
| `language` | The language the Character always speaks. Whoever starts a conversation with it gets no language choice. Inside a Course that sets its own language, the Course's applies. | a language code such as `es`, or null to let each participant choose | on publish |
| `tap_to_send` | The learner taps to speak and taps again to send, and the Character waits for the second tap before it answers, however long they pause. Turn it on for a Character a beginner practises a language with, and leave it off for a coach or debrief Character speaking the learner's own language. The learner's words reach the Character as text, so a recording holds the Character's side only. | true, false | on publish |
| `persona_demeanor_key` | Conversational manner. `standard` runs the Persona as configured. `reticent` is guarded, so the learner must draw them out. `assertive` drives hard and resists being derailed. `reflective` asks structured questions and gives thinking time. | `standard`, `reticent`, `assertive`, `reflective` | on publish |
| `time_limit_enabled` | End each conversation once `max_call_duration` runs out. Off by default. | true, false | on publish |
| `max_call_duration` | Time limit for one conversation, in seconds. Does nothing while `time_limit_enabled` is off. | 60 or more | on publish |
| `show_countdown` | Show the learner a countdown clock. Only appears while `time_limit_enabled` is on. | true, false | on publish |
| `enable_recording` | Record conversations. | true, false | on publish |
| `visibility` | Who can run it. `private` (the default) is the organization's members only. `unlisted` is anyone with the link, including people without an account. `secret` is a list of email addresses. Only OrchestrateXR support staff can make one `public`. | `private`, `unlisted`, `secret` | at once |
| `is_active` | Whether the Character can be used at all. | true, false | at once |
| `replica_id`, `persona_id` | Swap the Replica or the Persona. | ids | on publish |
| `background_asset_id` | An image Asset shown behind the Replica. Null goes back to the Replica's own backdrop. A Phoenix 4.5 Replica always shows its own backdrop, so set this only on a Character with a Phoenix 4 Replica. | image Asset id, or null | on publish |
| `conversation_report_type_id` | The Report Type that scores each conversation. Null removes it. | Report Type id, or null | on publish |
| `document_retrieval_strategy` | Trade-off when searching the Character's knowledge. | `speed`, `balanced`, `quality` | on publish |
| `prebrief_enabled`, `prebriefing_content`, `prebriefing_video_asset_id` | A screen shown before the conversation: HTML content, a video Asset, or both. | true/false, HTML, video Asset id | on publish |
| `survey_url`, `survey_description`, `survey_button_text` | A link to an outside survey offered after the conversation. | URL, text | on publish |
| `allows_subscriber_duplicates` | Let organizations that subscribe to this Character copy it. | true, false | at once |
| `can_end_conversation` | Let the Character say goodbye and end the conversation itself, including when the learner asks to stop. | true, false | on publish |
| `end_conversation_when` | When to end it, in plain words. Only used while `can_end_conversation` is on. | text, or null | on publish |
| `end_after_last_objective` | End once the Character's last Objective is met. Only used while `can_end_conversation` is on. | true, false | on publish |

### Contact collection for people without an account

Use these on an `unlisted` Character, where many learners have no
OrchestrateXR account.

| Argument | What it does |
| --- | --- |
| `contact_collection_enabled` | Ask for the learner's name and email before starting. |
| `contact_collection_required` | Don't let them start until they enter it. |
| `contact_send_reports` | Email the conversation report to the address they gave. |
| `contact_webhook_enabled`, `contact_webhook_url` | Post the collected email to a URL. A Character with the webhook on and no URL can't be published. |

On a Character, asking for contact details (`contact_collection_enabled`,
`contact_collection_required`) waits for publish. Where the details and
reports go (`contact_send_reports`, `contact_webhook_enabled`,
`contact_webhook_url`) applies at once.

`participant_absent_timeout` can be read on `get-character-tool` but only
OrchestrateXR support can change it.

## Thread settings

Set with `update-thread-tool {id}` plus the fields that change. The lineup is not set here; use
`set-thread-characters-tool`.

Thread settings change the draft and reach learners when the Thread is
published with `publish-thread-tool`, like the lineup and its slot settings. A
few apply at once.

| Argument | What it does | Applies |
| --- | --- | --- |
| `name`, `description` | As for a Character. | on publish |
| `visibility`, `tags` | As for a Character. `create-thread-tool` takes `tags` too. | at once |
| `thumbnail_asset_id` | The image on the Thread's card. Null shows the first Character's Replica. | on publish |
| `conversation_report_type_id` | The Report Type that scores the whole run. Null removes it. A run keeps the one it started with. | on publish |
| `prebrief_enabled`, `prebriefing_content`, `prebriefing_video_asset_id` | A prebrief shown before the first conversation. If a Character in the lineup has its own prebrief, both show, the Thread's first. | on publish |
| `survey_enabled`, `survey_url`, `survey_description`, `survey_button_text` | The end-of-Thread survey. | on publish |
| `contact_collection_enabled`, `contact_collection_required` | Contact collection, as for a Character. | on publish |
| `contact_send_reports`, `contact_webhook_enabled`, `contact_webhook_url` | Where contact details and reports are sent, as for a Character. | at once |
| `allows_subscriber_duplicates` | As for a Character. | at once |

The demo settings on `update-thread-tool` are for OrchestrateXR support only.

## A subscribing organization's own settings

When the person's organization subscribes to a Character or Thread that another
organization owns, `update-character-tool` and `update-thread-tool` refuse it:
those change the record for every organization using it. What the subscriber
can change is its own organization's settings, which apply only to its own
conversations, at once, with no publishing.

`get-character-tool` and `get-thread-tool` return them as
`your_organization_settings`, each null where the organization uses the
owner's value. It is null as a whole when the organization owns the record or
the person can't change these settings. Changing them takes an Org Admin or a
Training Director.

Set with `update-character-organization-settings-tool {id}` or
`update-thread-organization-settings-tool {id}` plus only the settings that
change. Null for a setting goes back to the owner's value.

| Record | Arguments |
| --- | --- |
| Character | `replica_id`, `enable_recording`, `conversation_report_type_id`, `max_call_duration`, `survey_url`, `contact_collection_enabled`, `contact_collection_required`, `contact_send_reports`, `contact_webhook_enabled`, `contact_webhook_url` |
| Thread | `survey_enabled`, `survey_url`, `contact_collection_enabled`, `contact_collection_required`, `contact_send_reports`, `contact_webhook_enabled`, `contact_webhook_url` |

A subscriber's Objectives and extra Goals go through
`set-character-objectives-tool` and `assign-goals-tool`, as for an owner.

## Lineup slot settings

Each entry in the `characters` list of `create-thread-tool` or
`set-thread-characters-tool`. Position comes from the order of the list.

| Field | What it does | Default |
| --- | --- | --- |
| `character_id` | The Character in this slot. Required. `id`, as `get-thread-tool` returns it, is accepted too. | |
| `auto_continue` | Move the learner straight to the next Character when this conversation ends. Off shows a Continue button instead. | on |
| `receives_context` | Give this Character the transcripts of the earlier conversations in the Thread. Off starts it fresh. | on |
| `show_prebrief` | Show this Character's own prebrief, if it has one. | on |
| `show_survey` | Offer this Character's own survey. Only the last slot can use it. | off |
| `time_limit_enabled`, `max_call_duration`, `show_countdown` | A time limit for this slot, in seconds, and whether the learner sees a countdown. Each one left out uses the Character's own setting, and `max_call_duration` only applies while the time limit is on. | the Character's |
| `remembers_conversations` | **Remember Conversations**: the Character remembers its conversations with the person for the rest of the run, or across the Course when the Thread runs inside one. Turn it on for every step of a Character that should share the memory. | off |
| `story_minute` | **Clock** set to **Story time**, with its **Day and Time**: when in the scenario's story this conversation happens, in minutes from the start of Day 1 (Day 3 at 9:00 AM is 3420). The Character is told the day and time, and forgets on the story's clock. `null` puts it back on **Real time**. | `null` (**Real time**) |
| `recalls_direct_conversations` | **Include Direct Conversations**: when this step is remembered, the Character also recalls what it learned about the person in conversations they opened with it directly. It never changes those memories. | off |

Defaults apply only to a Character new to the lineup. A Character already in
it keeps any setting its entry leaves out. When the same Character appears more
than once, its entries match its existing slots in order.

Slot settings belong to the Thread. Changing them takes `set-thread-characters-tool`
with the whole lineup, then `publish-thread-tool`.
