# Changelog

## v2026.12.29.52

Ports from ring-view 0.18.0 and 0.19.0.

### Added
- **Talk in the Companion app over local HTTP.** On a plain `http://` address the browser blocks the microphone; the Home Assistant Companion app can open it itself, as Home Assistant's own camera dialog does. The card now uses that when the app supports it and the Live camera has native two-way audio (**Talkback provider** on *Automatic* or *Home Assistant*). Releasing Talk while it is still connecting stops the session as soon as the app reports it. Other browsers, kiosk WebViews and the card's own player still need HTTPS.

### Fixed
- **No black flash on still images.** The card and the larger view keep the current picture until the next one has loaded, and keep it while Home Assistant reconnects (before, the picture went blank until the camera's new token arrived). Switching to a different camera clears it straight away.
- **No blank snapshots.** If the browser reports a video frame before it has drawn it, *Grab the frame on screen* and recording snapshots wait for the next frame instead of saving an empty image.

## v2026.12.17.51

### Added
- **Pause Live while** (Live camera panel), for wall panels. Pick the tablet's screensaver or screen entity. While the screensaver is on, or the screen is off, the card stops Live (and the still image's refresh) and keeps the still image; when it ends, Live starts again by itself, with no tap. A doorbell ring still starts Live, until its alert ends. **Paused when the entity is**: *Automatic* (on for an entity whose id contains `screensaver`, off otherwise), *On* or *Off*. Unknown or unavailable states never pause.

## v2026.12.17.50

### Fixed
- **Live no longer stays stuck after a wall panel wakes.** Three causes, each now recovered without a tap or a reload:
  - **Frozen picture.** With a screensaver drawn over the page, the page never counts as hidden, so Live keeps running; when the camera ends the session the video stops on its last frame. The card now checks that frames keep arriving and reconnects after 20 seconds without one (8 seconds just after the screen wakes), or at once if the stream ends.
  - **Waking before Home Assistant does.** Live started while the app was still reconnecting and failed. It now waits for the connection, then starts.
  - **Errors that never retried.** After *Live failed*, Live retries by itself while the card is on screen (after 10 s, 30 s, 60 s, then every 2 minutes), and immediately when the camera becomes available again (an integration reload, a restart).
- It never interrupts a paused video, picture-in-picture or Talk, and does nothing while the card is hidden. After three reconnects in five minutes it shows the error and falls back to the slower retry.

## v2026.12.16.49

### Added
- **Open the larger view when the doorbell rings** (Alerts panel, needs a Doorbell entity). On screens showing the card, a ring opens the larger view in Live with Talk and the door button. **Close the larger view after** (default 60 s, 0 = stay open) closes it, unless someone is touching it, talking or using the door.
- **README: doorbell popups with Easy Alerts & Popups**, for every screen and phone, with an example automation.

### Fixed
- **A copy of the card in a popup gets the Live stream.** Only one card may stream a camera at a time, so a popup (Easy Alerts, or a Home Assistant dialog) used to show *Resume live* while a dashboard card on the same screen was streaming. The popup now takes the stream over, and the dashboard card resumes when the popup closes.

## v2026.12.15.48

Ports from ring-view 0.17.0 beta.4, beta.8 and beta.9, plus one new editor helper.

### Added
- **Fill from this camera** at the top of the editor. From the Live camera it finds the official Ring Last recording camera, the Ring-MQTT Event Select and snapshot camera (matched by device name), and the ding and motion entities, and fills them in. Only what it finds is changed; you can edit everything afterwards, and **Cancel** discards it.
- Each card has a `data-easy-ring-styler-version` attribute with its build, to spot a stale cached copy on a device.

### Fixed
- **No false ring alerts from attribute updates.** A ding sensor that is already on and only changes an attribute (battery, signal) no longer counts as a new press.
- **A new recording plays when its link arrives.** If Home Assistant sends the new event before its link, the card no longer ties the old link to the new event and stays on the old clip.
- **The card's own microphone is released at once** when the viewer closes or enters picture-in-picture, even while it is still being connected.

### Changed
- **The editor redraws only when something it shows changes** (a card entity, the entity or device registry, the language, or the list of entities), not on every state change in the house.
- The recording-age label and the card's preview observers no longer restart after the card has left the page.

## v2026.12.15.47

Ports from ring-view 0.16.0 beta.27, beta.28 and 0.17.0 beta.2.

### Fixed
- **Recordings keep their place when Ring renews the video link.** For the same event the card keeps the link already playing, so a playing or paused recording no longer jumps back to the start.
- **Snapshot downloads from a Ring-MQTT snapshot camera wait for a fresh image**, the same as saving does. Before, *Download to this device* could save the previous still.
- **Only the camera's own Take Snapshot button is pressed** to refresh a Ring-MQTT snapshot. The card no longer falls back to any MQTT button on the same device.
- **Door commands can't be sent twice.** While one is in flight, the button is disabled on every card and view using that lock; a reply that never comes ends after 30 seconds. With **Live only**, the larger view also waits for the video before allowing it.
- **Doorbell alerts** last 12 seconds from the press itself, and a press reported late (a reconnect, a restart) no longer raises one.
- The card no longer requests an empty poster image when a recording has none.

### Added
- Doorbell `event` entities from other integrations: a `press`, `single_press` or `ding` event on a doorbell device now raises the ring alert.

## v2026.12.14.46

Ports from ring-view 0.16.0 beta.16 and beta.18.

### Added
- **Download snapshots to this device.** A new **When the button is pressed** setting (Snapshots panel) chooses *Save to Home Assistant* (default, unchanged), *Download to this device* or *both*. Downloading needs no admin rights and writes nothing on the server.
- **Snapshots from a recording.** **Also during Last recording** shows the snapshot button while a recording plays and captures the frame on screen. Downloading works for anyone; saving to Home Assistant needs an administrator and a `/media` folder. Off by default.

### Fixed
- **Picture-in-picture for recordings on iPhone and iPad**, when Home Assistant plays the recording as an MJPEG stream (often in the Companion app). If iOS refuses the first tap, the card asks for one more.
- **A failed official-Ring recording start is retried once** with the same link while it is still valid, before falling back to Home Assistant's player. Recordings already playing, and Live, are never restarted.

## v2026.12.14.45

Ports ring-view 0.12.10 to 0.15.0.

### Added
- **Native Home Assistant two-way audio.** Talk can use Home Assistant's own microphone path on cameras that support it. For official Ring that needs Home Assistant 2026.12 and **Settings → System → Labs → Two-way audio**. A new **Talkback provider** setting (under the Live camera, shown when two-way audio is on) chooses *Automatic*, *Home Assistant* or the *card's own player*. Automatic tries Home Assistant first and falls back to the card's player. Existing cards use Automatic. Tap on / tap off works with both.
- **Picture-in-picture.** A new button pops Live or a recording into a floating window, from the card or the larger view; **Return to viewer** brings it back. Entering it releases the microphone and cancels a door hold. It is a new item in **Button layout**, placed beside Expand / Close on existing cards; hide it there (or set `show_pip_button: false`).
- **French**, following the Home Assistant language. Text this card added is still English in French.

### Changed
- Talk and the door button show short names (**Talk**, **Unlock**, **Open**) and keep the full instruction in the tooltip. They size to their text instead of fixed widths.
- Active Talk and the door confirmation use the theme's primary colour.

### Fixed
- The card keeps its height when switching between Live and Recording, and the larger view keeps its size; a different video shape fits inside it.
- The card scrolls under Home Assistant's dashboard tabs instead of over them, and a focused control scrolls clear of the header.
- Hold to talk stops when keyboard focus leaves the button, and with Space and Enter both pressed, the key that started the hold ends it.
- During a WebRTC reconnect in Chrome, only Home Assistant's spinner shows over the last frame.

### Not ported
- Upstream's handoff that keeps a floating window playing across dashboard changes. Here, leaving the dashboard closes it.

## v2026.12.05.44

- **No more "invalid authentication" warnings for `/api/camera_proxy/` after a restart.** Two causes, both fixed:
  - While the camera integration was still starting up, the camera had no access token yet and the card requested a bare, token-less image URL. It now waits for the token.
  - A page left open across the restart (a wall tablet) could re-request with the old token before Home Assistant sent fresh states. Image requests now pause while disconnected and resume once fresh states arrive.
- These failed requests count toward an IP ban when `login_attempts_threshold` is set, so a kiosk could have locked itself out.

## v2026.11.16.43

- **Named to the Ltek standard everywhere.** The editor header, the browser console banner and the README now say **Easy Ring Styler Card**, matching HACS and the *Add card* picker, which show **Easy Ring Styler Card (Ltek)**. The card type `custom:easy-ring-styler-card` is unchanged, so dashboards are not affected.

## v2026.11.15.42

- **No more "name has already been used" error.** If the card's file was loaded twice in one page (for example from two dashboard resources, or the same file under two URLs), the second load stopped with `Failed to execute 'define' on 'CustomElementRegistry'`. It now skips anything already registered, so the card keeps working.

## v2026.10.30.41

- **Named "Easy Ring Styler Card (Ltek)" in Home Assistant's *Add card* picker**, matching its HACS name, so searching "Ltek" finds it. The card type is unchanged, so existing dashboards are not affected.

## v2026.10.16.40

Snapshots work for every user.

### Changed

- **On-screen capture falls back for non-admin users.** Home Assistant only lets admin users upload
  files, so *Grab the frame on screen* failed with "Upload rejected (401)" for anyone else. The card
  now saves through Home Assistant instead (the *Ask Home Assistant* method, which any user may use)
  and says so once per session. It does the same if an upload is rejected for any other permission
  reason. Admin users are unchanged.
- The **Capture method** help in the editor says that on-screen capture needs an admin user.

## v2026.10.16.39

Faster on older tablets, and the live stream starts sooner.

### Added

- **Reduce effects** (Card appearance): Automatic / On / Off. Removes the frosted-glass blur
  behind the controls that sit over the video, which older GPUs redraw on every video frame.
  The controls get a slightly darker background instead. Automatic turns it on for Android
  devices with 4 or fewer CPU cores or 3 GB or less memory, and when reduced motion is requested.

### Changed

- The viewer only redraws when one of its own camera's entities changes. Before, it redrew
  on every state change in Home Assistant, and re-measured its control layout each time,
  while the video was starting and playing.
- The camera player is loaded while the dashboard is idle, so the first live view doesn't
  wait for it.
- Dashboard preview images stop refreshing while a full viewer is open, so they don't
  compete with the live stream.
- The live player scans for its video once per change instead of twice, and WebRTC sends
  its queued connection candidates together instead of one after another.
- Smaller savings: related-entity lookups and the card-picker check are cached.

## v2026.10.04.38

Ports from upstream ring-view 0.12.5 – 0.12.8.

### Added

- **Automatic recording age** (Home Assistant 2026.10+). When the recording source is an
  official Ring camera and no Last activity entity is set, the card uses that camera's
  Ring *Last recording* sensor and shows "Recorded 3 min ago". Each recording source
  resolves its own sensor; an explicitly configured activity entity always wins.
- The editor explains how to enable the Last recording sensor when it exists but is
  disabled.

### Changed

- iPhone and iPad now try the direct Ring-MQTT recording first, falling back to the
  "(Transcoded)" event only if direct playback fails, as other browsers already did.
- The muted-recording announcement reads "Recording Ready. Sound disabled, use controls
  to enable."

### Fixed

- A pending or failed preview image no longer shows the browser's broken-image icon in
  the interactive card or fullscreen viewer. It reappears when a working image loads.
- Direct recordings always play at normal speed.

## v2026.09.25.37

### Added

- **Talk button behaviour** — choose **Hold to talk** (microphone open only while the
  button is held, as before) or **Tap on / tap off**, which latches: one tap starts
  talking, the next stops. The button's wording follows the mode.

### Removed

- Drop the remembered-state migration that copied `ring-view-*` browser storage keys.
  A browser that never loaded a build between 2026.09.25.33 and .36 starts with no
  remembered mode.

## v2026.09.25.36

### Changed

- Replace the four per-edge alignment settings and the per-row edge dropdown with
  a **Position on edge** selector on each item — Left / Middle / Right on
  horizontal edges, Top / Middle / Bottom on vertical ones. Each zone anchors
  independently, so a centred item is centred on the container rather than drifting
  with its neighbours' widths. `space-between` equalised the gaps, which left the
  middle item off-centre by half the difference between the outer two.
- Existing cards migrate automatically: a zone is derived from the previous
  `layout_<edge>_align` value, and `space-between` maps by order — first item Left,
  last Right, anything between Middle.

## v2026.09.25.35

### Removed

- Drop the `custom:ring-view` and `custom:easy-ring-styler` element aliases. All
  cards use `custom:easy-ring-styler-card`. Keeping `ring-view` registered would
  have collided with the upstream card if both were installed together.

## v2026.09.25.34

### Changed

- Card type is `custom:easy-ring-styler-card`, matching the repository name.

## v2026.09.25.33

### Changed

- Rename the card, its elements, CSS custom properties, storage keys and default
  snapshot folder from `ring-view` to `easy-ring-styler`.

## v2026.09.25.32

### Fixed

- Keep the native recording controls available while a direct recording is paused
  and after playback finishes. Ported from upstream v0.12.4.

## v2026.09.18.x – v2026.09.17.x

### Added

- **Button layout** — place every control and readout on any of the four edges,
  ordered within the edge, with per-item visibility. Overflow degrades by dropping
  labels, then shrinking controls, then wrapping.
- **Outside the Parameter** — reserve a strip beside the image for an edge instead
  of overlaying the video (dashboard card only).
- **Second recording source** — configure an official Ring camera and a Ring-MQTT
  Event Select together, each with its own button and user-selectable MDI icon.
  One source plays at a time.
- **Live frame capture** — a capture method that reads the frame the browser has
  already decoded and uploads it through the media source, instead of asking the
  camera integration for a still that Ring often serves from cache.
- **Snapshot source** — capture from the device snapshot camera, the live view
  camera, or automatically.
- **Snapshot popover** — briefly show the captured image over the card, for a
  configurable duration.
- **Motion alerts** — an optional motion entity raises the same temporary alert as
  a ding, with a walking-person icon and its own wording, in the same position. A
  ding always takes precedence.
- **Centre tap** — a large invisible hit area in the middle of the image, inset
  clear of the edge controls, with a selectable action and an independent
  "also opens the larger view".
- **Text sizing** — independent sizes for the camera name and the last-activity
  line, which can be one block or two separately placed items.
- Editor preview now renders every control, inert, so placement can be judged.

### Changed

- Settings regrouped into Card behavior, Recording playback, Live stream,
  Snapshots, Events, Door access and Card appearance, with an accordion so only
  one section is open at a time, and a **How snapshots work** explainer.
- **Image render method** replaces the previous dashboard-behaviour naming, and
  describes what it selects: a periodically refreshing still image, or a live
  stream in the card.
- Tapping anywhere on the still image no longer opens the viewer; the centre tap
  area carries that action.

### Fixed

- The card no longer resizes itself minutes after load. Home Assistant rotates
  camera access tokens on a five-minute timer, and a token-only change to the
  poster URL looked like a new image, resetting the measured shape to a 16:9
  fallback. Ported from upstream v0.12.3.
- Surface the real Home Assistant error when a snapshot fails, and name the cause
  when a folder sits outside `allowlist_external_dirs`.
- Treat a changed `entity_picture` token as a valid snapshot-refresh signal, and
  proceed rather than failing when no refresh signal is observable at all.
