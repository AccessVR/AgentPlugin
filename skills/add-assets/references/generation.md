# Generating images, videos, narration and Replica videos, and enhancing videos

All four spend the organization's tokens. Confirm before every call, restating
what will be made and that it spends tokens. The balance is in
`list-organizations-tool {scope: "mine"}` under `consumables.tokens.balance`,
for people who manage the organization.

Every generate tool takes `organization` and runs with `execute_write_tools`.
The list, get and status tools run with `execute_read_tools`.

## Generate an image, a panorama or a 360° skybox

`generate-asset-image-tool {organization?, prompt, model?, panorama?, resolution?, aspect?, count?, source_asset_ids?, replica_id?}`

- `model` picks who makes a flat image. The tool's description lists every
  model, what it's good for, the resolutions it offers and its price per
  image. Leave it out for the default, `nano-banana-2`, unless the person
  names a model or the job plays to another's strength: `gpt-image-2-5` for
  signs, labels and other text, `nano-banana-pro` for the hardest scenes,
  `flux-2-pro` or `seedream-4-5` when price matters most. `flux-2-pro` takes
  no `source_asset_ids`.
- A panorama is a wide flat image. When someone asks for a panorama, make a
  flat image at `aspect: "21:9"` and leave `panorama` out. It wraps around
  the learner as a scene's media, or on a panorama media layer (see the
  `build-experience` skill). For a panoramic version of an existing image,
  pass that image in `source_asset_ids` too.
- `panorama: true` makes a 360° image for a scene skybox, despite its
  name. Use it only when someone asks for a 360° image, a skybox or a
  backdrop to stand inside. It always renders at 4K and at 2:1, at a fixed
  price, so leave `aspect` and `model` out.
- A flat image takes `resolution` `1K`, `2K` or `4K`, among those its model
  offers (`1K` by default, or the model's lowest), and `aspect` `1:1`
  (default), `2:3`, `3:2`, `3:4`, `4:3`, `9:16`, `16:9` or `21:9`
  (ultra-wide).
- `count` makes 1 to 4 variations, each charged.
- `source_asset_ids` lists up to 5 library images to base the result on. A
  360° skybox takes at most 1.
- `replica_id` features a person: when someone wants one of their Replicas
  in the image ("Anna explaining the exit route"), find it with
  `list-replicas-tool` and pass its id. Its face goes along as one more
  reference image, so it counts toward the model's limit; `flux-2-pro`
  can't take it, and a 360° skybox can't feature one.

Tokens are reserved when you call. State the model, the count, the
resolution, the shape (including whether it's a 360° skybox) and the price
from the tool's description, and get a yes. "Not enough
tokens" leaves nothing behind; tell the person and don't retry.

Then `get-asset-generation-status-tool {ids}` with the returned `ids`, every
several seconds, until `all_done`. An image is done once it's `processed`,
which is what publishing needs; `ready` shows in the editor but is still
processing. A failed image releases its tokens. Read `failure_reason` before
trying again.

## Generate a video

A short video made from a prompt: a forklift crossing a warehouse, a dock
door rolling up. It can start from a library image and land on another. It
lands in the library as a flat `video` asset (not 360°) to play on a screen in
a scene, as a media layer, or in a Guide.

`generate-asset-video-tool {organization?, prompt, model?, resolution?, duration?, aspect?, sound?, start_asset_id?, end_asset_id?, start_replica_id?, end_replica_id?}`

- `model` is `kling-v3` (default), `kling-v3-turbo`, `kling-v4`,
  `minimax-h3-max`, `minimax-h3-max-turbo` or `gemini-omni-flash`. Choose by
  what the person needs:
  - Sound they choose to have or not: `kling-v3`, the only model that offers
    both.
  - Sound at a lower price: `gemini-omni-flash` (16:9 or 9:16 only).
  - Longer than 15 seconds: `kling-v4`, up to 30.
  - A cheap draft to try a prompt: `minimax-h3-max-turbo`. The `minimax`
    models are always silent.
  - `4k`: `kling-v3` or `gemini-omni-flash`.
- `resolution` is `720p`, `1080p` (default) or `4k`; the `minimax` models
  take `768p` instead of `720p`. `duration` is whole seconds, 3 to 15 (30 for
  `kling-v4`), default 5.
- `aspect` is `16:9` (default), `9:16` or `1:1`; `kling-v4` and the
  `minimax` models also take `21:9`, the `minimax` models `4:3` and `3:4`,
  and `gemini-omni-flash` only `16:9` or `9:16`. A start frame sets the
  shape, so leave `aspect` out with one, except for `gemini-omni-flash`,
  which still uses it.
- `start_asset_id` and `end_asset_id` are library images. An end frame needs
  a start frame, and `kling-v3-turbo` doesn't take one.
- To feature one of their Replicas, pass `start_replica_id` (or
  `end_replica_id`) instead: the video starts (or ends) on that Replica's
  face. Describe what the person does in the prompt. With an end frame,
  `gemini-omni-flash` makes at most 10 seconds.
- The prompt describes what happens: the subject, the action, how the camera
  moves, the light and the sound.

The price is known before it starts, from the model, resolution, sound and
length. A 10-second 1080p `kling-v3` video with sound is 48 tokens, a
10-second 1080p `gemini-omni-flash` is 36, a 10-second 768p
`minimax-h3-max-turbo` is 12, and a 30-second `kling-v4` at 1080p is 202.
State the
model, resolution, length, sound and the token cost, and get a yes. If you
don't know the cost, call once the person has agreed to the settings, and
report the `tokens_reserved` it returns.

"AI video generation is turned off" means the organization has switched it
off; an organization admin can turn it back on. Don't retry.

Then `get-asset-generation-status-tool {ids}` with the returned `id`, every
30 seconds or so, until `all_done`. A video takes several minutes, and a long
one more. A failed video releases its tokens; read `failure_reason` before
trying again.

## Enhance a video

Enhancing makes a sharper, larger copy of a flat video already in the
library: a blurry 720p screen recording, a 1080p clip that looks soft on a
big screen. The copy is a new `video` asset up to 4K (3840 × 2160, or
2160 × 3840 upright), named after the original with "(Enhanced)" added. The
original is left as it is.

It works only in an organization that has Video Enhancement turned on; the
tools say so when it doesn't, and there is no setting the person can change.

Only a video whose `video_type` is `2D_video` can be enhanced. Don't offer it
for `360_video`, `180_video` or any 3D type: it can't be done, and the tools
refuse. A video already 4K or close to it, or longer than 60 minutes, is
refused too.

1. `estimate-video-enhancement-tool {asset_id}` says whether the video can be
   enhanced and, if so, the size it goes `from` and `to` and the `tokens` it
   costs. When `enhanceable` is false, tell the person the `problem` and stop.
2. State the size it goes from and to and the token cost, and get a yes.
3. `enhance-asset-video-tool {organization?, asset_id}` starts it and returns
   the copy's `id` and the `tokens_reserved`.
4. `get-asset-generation-status-tool {ids}` with that `id`, every minute or
   so, until `all_done`. A short clip takes several minutes; a long video can
   take an hour or more. A failed copy releases its tokens.

To use the copy, put it in place of the original wherever the person wants
it: a scene's media, a layer, a Guide. Nothing is swapped automatically.

## Generate narration

Narration is a script read aloud in a Voice: a voiceover for a scene, a
narrated intro, spoken instructions. It lands in the library as an `audio`
asset.

1. Pick the Voice with `list-voices-tool {search?}`. Only a ready, active
   Voice is accepted, and it must be a stock Voice or one the organization
   the audio lands in holds. A Voice from another of the person's
   organizations is refused; it can't be used there.
2. Agree the script (up to 5,000 characters) and the Voice. Tags such as
   `[whispers]` or `[excited]` direct the reading.
3. It costs about 6 tokens per 1,000 characters of the script, and at least
   1. Restate the Voice and the script, say it spends tokens, and get a yes.
   The tool returns the exact count as `tokens_charged`.
4. `generate-narration-tool {organization?, voice_id, script, name?}`.
5. The tokens are charged once the audio is spoken. "Not enough tokens", or
   a reading that fails, leaves nothing behind and charges nothing; tell the
   person, and don't retry the tokens refusal.
6. The audio is usually `processed` when the tool returns. If `state` is
   still `processing`, poll `get-asset-generation-status-tool {ids}` with the
   returned `id`.

To play it in an Experience, add it to a scene as an audio layer with
`add-layer-tool` (see the build-experience skill).

## Generate a Replica video

1. Pick the Replica with `list-replicas-tool {search?}`, matching its
   `description` (how it looks and where it's standing) to the video, or
   use the Replica on `get-character-tool {id}` to have a Character deliver
   it. Pick a Voice, if needed, with `list-voices-tool {search?}`.
2. Agree the script (up to 5,000 characters), the Replica and the voice. The
   script is read in the Replica's linked Voice when it has one, otherwise in
   its own voice. `voice_id` picks another Voice; `use_replica_voice: true`
   uses the Replica's own voice.
   Tags such as `[whispers]` direct a Voice, but the Replica's own voice
   reads them aloud. A Voice's narration must run at least 3 seconds.
3. Tokens are charged by the script's length. Restate the Replica, the voice
   and the script, say it spends tokens, and get a yes.
4. `generate-replica-video-tool {organization?, replica_id, script, name?, voice_id?, use_replica_voice?, transparent_background?}`.
5. Poll `get-asset-generation-status-tool {ids}` with the returned `id` until
   `all_done`. It takes several minutes, and the video is `processed` when it
   finishes.

"Your organization does not have enough tokens available" is refused before
anything is spent. Tell the person, and don't retry. A Replica still being
prepared is refused too.

To use the video as a prebrief, pass its id as `prebriefing_video_asset_id`
to `update-character-tool` or `update-thread-tool`.

