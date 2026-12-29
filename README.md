<h1 align="center">Easy Ring Styler Card (Ltek)</h1>

<p align="center">
  <img src="brand/icon.png" alt="Easy Ring Styler Card" width="128">
</p>

<p align="center">
  <strong>Ring cameras and doorbells: recordings, live view, two-way audio and door release in one viewer</strong><br>
  A fully arrangeable control layout, two recording sources side by side, real-time frame capture, ding <b>and</b> motion alerts, and a complete visual editor.<br>
  <a href="CHANGELOG.md">Version history</a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/hacs_repository/?owner=Ltek&repository=easy-ring-styler-card&category=plugin"><img src="https://my.home-assistant.io/badges/hacs_repository.svg" alt="Open your Home Assistant instance and open this repository in HACS."></a>
</p>

> Requires Ring media in Home Assistant: the official [Ring integration](https://www.home-assistant.io/integrations/ring/), the [Ring-MQTT](https://github.com/tsightler/ring-mqtt) add-on, or both. Based on [thomasgregg/ring-view](https://github.com/thomasgregg/ring-view) — thanks to thomasgregg for the project that started this one.

---

## What it does

- **Arrangeable controls** — put every control and readout on any of the four edges, in any order, each placed left, middle or right on its edge. Hide any of them, or move a whole edge **outside the image** so the buttons sit in their own strip instead of over the video. Overflow degrades gracefully: labels drop, controls shrink, then the edge wraps.
- **Two recording sources at once** — the official Ring camera *and* a Ring-MQTT Event Select, each with its own button and icon. One plays at a time; tap the source you want.
- **Live view and two-way audio** — the Talk button works as hold-to-talk or latching (tap on, tap off — handy on a wall panel). It uses Home Assistant's own two-way audio where the camera supports it (official Ring on Home Assistant 2026.12 with **Settings → System → Labs → Two-way audio** on), and otherwise the card's own player.
- **Picture-in-picture** — pop Live or a recording into a floating window and keep using Home Assistant; **Return to viewer** brings it back. Talk and the door button are released while it floats. On iPhone and iPad it also works for recordings that Home Assistant plays as an MJPEG stream; if iOS needs a second tap, the card says so.
- **English, German and French**, following your Home Assistant language.
- **Real-time snapshots** — capture the frame your browser is actually decoding, not the cached still Ring hands back, and save it through Home Assistant's media source. A **popover** shows what you saved for a duration you set. Choose whether the button saves to Home Assistant, downloads a JPEG to the device you're using, or both, and optionally show it while a recording plays to capture that frame.
- **Ding and motion alerts** — a temporary alert with its own icon and wording for each, sharing one placement so they never fight for space. Doorbell events from other integrations (a `press`, `single_press` or `ding` event on a doorbell) work too, and a press reported late, for example after a reconnect, doesn't raise an alert.
- **Door access** — unlock or open a door from the card or the viewer, optionally hold-to-activate.
- **Centre tap** — a large invisible hit area in the middle of the image, clear of the edge controls, with a selectable action and an independent "also open the larger view".
- **Two render methods** — a light, periodically refreshing still image, or a real live stream embedded in the card.
- **Recording controls stay put** — a paused or finished recording keeps its scrubber, volume and fullscreen controls.
- **Steady size** — with an automatic aspect ratio the card keeps its shape when Home Assistant rotates the camera token.
- **Reduce effects** — drops the frosted-glass blur over the video on older tablets (automatic on low-end Android).
- **Full visual editor** — every option is point-and-click, grouped by what it affects, one panel open at a time; no YAML required. **Fill from this camera** finds the recording, Ring-MQTT snapshot and Event Select, ding and motion entities that belong to your Live camera and fills them in.

## Screenshots

<!-- SCREENSHOTS:START -->
<table>
  <tr>
    <td align="center" valign="top">
      <img src="screenshots/screen1.jpg" width="100%" alt="screen1">
    </td>
    <td align="center" valign="top">
      <img src="screenshots/screen2.jpg" width="100%" alt="screen2">
    </td>
    <td align="center" valign="top">
      <img src="screenshots/screen3.jpg" width="100%" alt="screen3">
    </td>
    <td></td>
  </tr>
</table>
<!-- SCREENSHOTS:END -->

## Installation

### HACS

1. Click the badge above, or in HACS → **⋮ → Custom repositories** add `https://github.com/Ltek/easy-ring-styler-card`, category **Dashboard**.
2. Install **Easy Ring Styler Card (Ltek)** and hard-refresh the browser (Ctrl/Cmd+Shift+R). HACS adds the Dashboard resource for you.

### Manual

Copy `easy-ring-styler-card.js` to `/config/www/`, then add it under **Settings → Dashboards → ⋮ → Resources** as `/local/easy-ring-styler-card.js` (JavaScript module).

To check which build is running: the browser console logs `Easy Ring Styler Card <version>` on load, and the same version is at the top of the visual editor.

## Setup

Add a card → search **Easy Ring Styler Card (Ltek)** (or just "Ltek"), and pick your cameras in the editor.

Minimal YAML:

```yaml
type: custom:easy-ring-styler-card
recording_entity: camera.front_door_last_recording
live_entity: camera.front_door_live_view
```

### Requirements

- **Home Assistant 2026.7 or newer.**
- **Ring media in Home Assistant** (see above). Recording access needs a suitable Ring subscription. The card never talks to Ring itself; it only uses entities already in Home Assistant.
- **Two-way audio** needs an HTTPS connection to Home Assistant and microphone permission, and either Home Assistant's native two-way audio for the Live camera (official Ring: Home Assistant 2026.12 and the **Two-way audio** Labs switch) or the official Ring **live view** camera for the card's own player. Ring-MQTT's live stream has no return audio. Exception: in the Home Assistant **Companion app**, Talk also works over a plain local `http://` address when the Live camera has native two-way audio, because the app opens the microphone itself (leave **Talkback provider** on *Automatic* or *Home Assistant*). Other browsers, kiosk WebViews and the card's own player still need HTTPS.
- **Snapshots to `/config/www/...`** need that folder in `allowlist_external_dirs`. `/media` folders work without it.

  ```yaml
  homeassistant:
    allowlist_external_dirs:
      - /config/www
  ```

- **Live frame capture** needs Live playing in the card, a `/media` folder — it uploads through the media source, which can't write to `/config/www` — and an **admin** user: Home Assistant only lets admins upload. For other users the card saves through Home Assistant instead (the *Ask Home Assistant* method) and says so once.

## Concepts

- **Image render method** — what the card *is*. **Still image with periodic refresh** is a plain image refreshed every ten seconds that starts no stream. **Live stream in the card** embeds the real viewer with playback.
- **Button layout** — each control belongs to one edge, at one position in that edge's order. Items on an edge form a single row (top / bottom) or column (left / right). Placement is shared by the card and the fullscreen viewer; **Outside the Parameter** (the edge strip outside the image) applies to the card only.
- **Recording sources** — up to two, each with its own button. An official Ring **Last recording** camera follows Ring's history automatically; a Ring-MQTT **Event Select** divides recordings into Ding / Motion / Person / on-demand and can be automatic (newest) or manual (a chosen event).
- **Capture method** — where a snapshot's pixels come from. *Ask Home Assistant* asks the camera integration, which for Ring is often a cached still. *Grab the frame on screen* reads the decoded live frame in the browser.
- **Alerts** — a ding or motion event raises one temporary alert for twelve seconds, in the position of the **Ding & Motion alert** item. Tapping during an alert jumps straight to Live.
- **Centre tap** — a large invisible button in the middle of the image, inset clear of the edge controls so it never swallows a button press.

## Options

Everything is in the visual editor (Card behavior · Recording playback · Live stream · Snapshots · Events · Door access · Card appearance · Button layout).

| Panel | Options |
|---|---|
| **Card behavior** | **Image render method** (still image with periodic refresh, or live stream in the card). Still image: **initial image** and its fallback (last recording, live, default, snapshot, newest). Live stream: **Start** (wait for a tap, last recording, live). **Default mode** and **remember last mode**. **Tap centre of image** (nothing, Live, last recording, snapshot) plus **also opens the larger view**. **Image shape** (automatic, 16:9, 4:3, 1:1) and **image fit** (contain, cover). |
| **Recording playback** | **Recording source** and, for a Ring-MQTT Event Select, its **event selection** (newest or selected). **Second recording source** with its own event selection — adds a second button to the mode switch. **Button icons** per source. **Play recording automatically**; **start recordings muted** (fullscreen and card). |
| **Live stream** | **Live view camera**. **Start Live muted** (fullscreen and card). **Two-way audio** (adds Talk) and **Talk button behaviour**: hold to talk, or tap on / tap off. |
| **Snapshots** | **How snapshots work** (explainer). **Capture method**: ask Home Assistant, or grab the frame on screen. **Take snapshot from**: automatic, device snapshot camera, or live view camera (skips the Ring-MQTT refresh). **Save folder**: `/media/ring-view`, `/media/snapshots`, `/config/www/snapshots`, `/config/www/ring-view`, or your own path. **Snapshot popover** and its duration (1–30 s). |
| **Events** | **Ding / button entity** (a Ring event entity or a Ring-MQTT Ding binary sensor). **Motion entity** (optional; same alert with a walking-person icon). |
| **Door access** | **Lock entity**, optional **contact sensor**, **unlock** or **open door**, visibility (live only or all views), location (viewer only, or dashboard and viewer), **hold to activate**. |
| **Card appearance** | **Camera name**, **last activity** entity, activity **under the camera name** or as its own placeable item. **Automatic recording age**: leave Last activity empty and, on Home Assistant 2026.10+, an official Ring recording source uses its *Last recording* sensor ("Recorded 3 min ago"; the editor tells you if that sensor needs enabling). **Text sizes** for the name and activity line. **Show Talk and door button text**. **Reduce effects**: Automatic, On, Off — Automatic turns it on for Android devices with 4 or fewer CPU cores or 3 GB or less memory, and when the device asks for reduced motion. |
| **Button layout** | One section per edge — **Top**, **Right**, **Bottom**, **Left** — with its **alignment** (start / centre / end / spread out) and **Outside the Parameter**. Per control: move to another edge, reorder (↑ / ↓), hide (eye), or remove from every edge. Placeable items: camera name, last activity (when separate), Recording / Live toggle, **Ding & Motion alert**, Snapshot, Expand / Close, Talk, Door. |

## Snapshots: the two capture methods

| | Ask Home Assistant | Grab the frame on screen |
|---|---|---|
| Where the pixels come from | the camera integration | the frame your browser already decoded |
| How current | often a cached still, sometimes hours old | the current moment |
| Needs Live playing | no | **yes** |
| Works without a dashboard open | yes | **no** — it runs in the browser |
| Can save to `/media` | yes | yes |
| Can save to `/config/www` | yes (with `allowlist_external_dirs`) | **no** — uploads go through the media source |
| Who can use it | any user | **admin users** — others fall back to *Ask Home Assistant* automatically |
| Resolution | Ring's stored image | whatever the stream is delivering |

### Where the snapshot goes

**When the button is pressed** (Snapshots panel) picks the destination:

- **Save to Home Assistant** (default) — the file is written to the snapshot folder, as described above.
- **Download to this device** — the browser saves a JPEG to the phone, tablet or computer you're using. Nothing is written on the server, and any user can do it. With *Grab the frame on screen* it is the frame on screen; otherwise it is the camera's current still.
- **Save to Home Assistant and download** — both.

**Also during Last recording** shows the button while a recording plays and captures the frame on screen, named with its time in the recording (`…_frame_1500ms.jpg`). Downloading works for any user. Saving it to Home Assistant needs an administrator and a `/media` folder, because the frame only exists in the browser. Some signed Ring recordings play but can't be read by the browser; the card then says it can't capture frames from that recording.

If a Ring-MQTT snapshot camera is in **interval** mode, its on-demand refresh may never arrive and *Ask Home Assistant* times out after fifteen seconds. Switch that camera's snapshot mode to one including on-demand or Ding, set **Take snapshot from** to the live view camera, or use the on-screen capture. Snapshot errors from Home Assistant are logged, and a folder missing from `allowlist_external_dirs` says so.

## How alerts are decided

- A **ding** fires on a Ring event entity whose `event_type` is `ring`, or on a binary sensor turning on. Motion events on a doorbell event entity are ignored.
- A **motion** event fires on a motion event entity or a binary sensor turning on.
- Either raises one alert for **twelve seconds**: a coloured pill on the still card, a badge in the viewer, and the tap-opens-Live override.
- **A ding always wins.** Motion never replaces an active ding alert, and a ding arriving during motion takes over immediately.

## Doorbell popups

There are two ways to bring the camera up when someone rings.

**On a screen that already shows the card** (a wall tablet on the doorbell dashboard): turn on **Open the larger view when the doorbell rings** in the Alerts panel. A ring opens the larger view in Live, with Talk and the door button. It closes after **Close the larger view after** seconds (0 keeps it open), and stays open while you touch it, talk or use the door. It needs a **Doorbell** entity.

**On every open screen and phone**, whatever page it's on: use [Easy Alerts & Popups](https://github.com/Ltek/easy-alert-popups), which shows any card as a popup. Show this card in it with `dashboard_start: live`:

```yaml
triggers:
  - trigger: state
    entity_id: binary_sensor.front_door_ding   # or your event.*_ding
    to: "on"
actions:
  - action: easy_alerts.show
    data:
      id: doorbell
      title: Someone is at the front door
      duration: 60
      card:
        type: custom:easy-ring-styler-card
        recording_entity: camera.front_door_last_recording
        live_entity: camera.front_door_live_view
        two_way_audio: true
        dashboard_behavior: interactive
        dashboard_start: live
```

Or save it once on the Easy Alerts page (**Popups → New popup**, name `doorbell`, cards: the card above) and use `popup: doorbell` in the action. Add `users:` or `devices:` to limit who gets it, and `easy_alerts.close` with `id: doorbell` to close it everywhere.

Only one card can stream a camera's Live at a time. The popup takes the stream over from a dashboard card on the same screen, and the dashboard card resumes when the popup closes. A card inside a popup never opens the larger view itself, and **Open the larger view…** waits while an Easy Alerts popup is open, so a screen doesn't get both. If you use both, the popup is the one you see.

## Notes & limitations

- **`camera.snapshot` can't produce a live Ring frame.** Both Ring paths return a stored still. On-screen capture is the only route to a current image, and only while Live is playing.
- **On-screen capture saves to `/media` only, and only for admin users.** Home Assistant's upload endpoint is admin-only; a non-admin's snapshot is saved by Home Assistant instead, which for Ring is usually a cached still.
- **A still image can't play Live on the card.** A centre tap set to Live or Recording opens the larger view in still-image mode.
- **Placement is shared by the card and the fullscreen viewer**; only **Outside the Parameter** is card-specific.
- **Recording and Live are one toggle** — a single pill with grouped keyboard navigation; the two recordings are separate buttons within it.
- **Talk needs a camera with return audio** over HTTPS: native Home Assistant two-way audio, or the official Ring live camera (Ring-MQTT's live stream has none).
- **Picture-in-picture ends when you leave the dashboard.** The floating window plays the card's own video, so switching to another dashboard closes it. It needs a browser with picture-in-picture support; the button doesn't show otherwise.
- **A failed recording start is retried once.** For the official Ring recording camera, if the video fails before it plays and its link is still valid, the card tries that same link again before switching to Home Assistant's player (which loses the timeline).
- **A recording keeps its place when Ring renews its link.** Home Assistant refreshes the signed video link regularly; for the same event the card keeps the link it is already playing, so a playing or paused recording isn't restarted.
- **One door command at a time.** While an unlock or open is being sent, the door button is disabled on every card and view using the same lock, so it can't be sent twice. With **Live only**, it waits for the video in the larger view too.
- **Which build is loaded?** Each card carries a `data-easy-ring-styler-version` attribute with its build number. Inspect the card in the browser's developer tools to check whether a device (a wall tablet, for example) is still running an older cached copy.
- **Live recovers by itself on wall panels.** If the picture freezes (for example the camera ended the session while a screensaver covered the page), the card reconnects once frames have stopped for 20 seconds, or 8 seconds just after the screen wakes. It waits for Home Assistant to reconnect before starting Live, and after *Live failed* it retries on its own while on screen (10 s, 30 s, 60 s, then every 2 minutes), or as soon as the camera is available again. It leaves a paused video, picture-in-picture and Talk alone, and does nothing while the card is hidden. Each reconnect is noted in the browser console as `[easy-ring-styler] reconnecting Live: …`.
- **Stop Live under a screensaver.** Kiosk apps draw their screensaver over the page, so the browser can't tell the screen is covered and Live would run all night. Set **Pause Live while** (Live camera panel) to the tablet's screensaver or screen entity, which kiosk apps such as Kiosk Satellite, Fully Kiosk and WallPanel publish to Home Assistant. While the screensaver is on (or the screen is off) the card stops Live and keeps its still image; when it ends, Live starts again by itself, no tap needed. A doorbell ring still starts Live. **Paused when the entity is** is automatic: *on* for an entity whose id contains `screensaver`, *off* for anything else (a screen or backlight); set it by hand if yours is the other way round.
- **No black flash on refresh.** A still image stays on screen until the next one has loaded, and stays while Home Assistant reconnects. Switching to another camera clears it at once.
- **Reserving an edge shifts the video.** With *contain* the image gains margins; with *cover* it is cropped. On a fixed-height card in a Sections dashboard, allow an extra row or use automatic height.
- **Some editor polish uses Home Assistant frontend internals** (the accordion, panel spacing, the help inside the Snapshots panel). If a release changes them, every setting still works; only the arrangement degrades.

## Credits

- **[thomasgregg](https://github.com/thomasgregg)** — [ring-view](https://github.com/thomasgregg/ring-view), the card this one forked from (0.12.2 base), used under the MIT License. The viewer, media handling, Ring and Ring-MQTT paths, talkback, door access and translations originate there; everything else is new. Two upstream fixes are ported and credited: the camera-proxy token fix (v0.12.3) and the recording controls fix (v0.12.4).
- [tsightler/ring-mqtt](https://github.com/tsightler/ring-mqtt) and the Home Assistant [Ring integration](https://www.home-assistant.io/integrations/ring/).

Not affiliated with, endorsed by, or supported by Ring LLC, Amazon, or the ring-view project. The card communicates only through Home Assistant, never directly with Ring, and contains no telemetry.

MIT licensed — see [LICENSE](LICENSE) (Ring View contributors and Ltek).
