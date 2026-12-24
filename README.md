# Quick Camera

A one-page WebRTC dog cam. An old Android phone stays plugged in as the
camera; your phone watches it from anywhere. Signaling is PeerJS's public
broker, media is peer-to-peer with a TURN relay fallback for hostile
networks (hotel Wi-Fi). Hosted as a
static page on GitHub Pages — `index.html` is the whole app.

## Setup

1. Enable GitHub Pages for this repo: Settings → Pages → deploy from
   branch `main`, root. The app lands at
   `https://benjaminmedeirosai.github.io/quick-camera/`
2. On the camera phone, open that URL and tap **This phone is the camera**,
   then **Start camera**. Grant camera + mic. Bookmark the `?cam` page.
   On later loads it restarts by itself if permission is still granted.
3. Scan the QR it shows with your phone, tap Watch, then tap
   **Approve** on the camera phone. That pairs your phone; bookmark the
   watch page. You only scan once per device — later visits authenticate
   with the device's own key. Repeat with a fresh QR for each additional
   viewer (the QR rotates after every pairing).

## Controls

From the watching phone you control **both** devices:

- **Dog cam**: camera on/off, mic on/off, speaker on/off + volume (your
  voice coming out of the camera phone), flip front/rear, torch.
- **Capture**: Picture (PNG of the current frame), Save last 15/30/60s,
  and Record start/stop. While you watch, the stream is re-encoded
  locally into a rolling ~75-second in-memory buffer, so the "save last"
  clips cover time before you tapped. An explicit recording keeps
  everything from its start (~19MB/min of memory at the 2.5Mbps cap)
  and downloads when you stop it. Clips are WebM (VP9/VP8 + Opus) on
  Android Chrome; a saved clip may start with a fraction of a second
  from when the stream connected, and some players misreport its
  duration — Chrome and VLC play them fine.
- **This phone**: my camera on/off (off by default; one-way until you
  turn it on), my mic/talk on/off, my speaker on/off + volume, flip,
  fullscreen, reconnect.

Camera/mic permissions on the watching phone are only requested the
first time you turn each on.

Under each device's controls, every setting that phone's camera/mic
actually exposes (via `getCapabilities()`) gets a control: resolution,
frame rate, zoom, focus/exposure/white-balance modes and their manual
values, brightness/contrast/etc. where supported, pan/tilt where
supported, and mic echo-cancel/noise-suppress/auto-gain. If the phone
exposes its separate lenses as separate cameras, a Lens/camera picker
appears too — that is the only true optical-zoom route on the web; the
Zoom slider is the browser/HAL zoom constraint, which is digital crop
on most phones (some logical multi-cameras switch lenses inside the
HAL as zoom rises, but the web API can't tell you if yours does).
**Scale down with zoom** (on by default, both devices): as zoom rises,
the sender scales its encoded resolution down by the zoom factor
(720p at 4× sends ~180p) and caps bitrate to match, instead of sending
upsampled full-height frames. Turn it off if the zoomed picture is
visibly sharper at full height — that means the HAL is cropping from a
high-res sensor readout with real detail to spare. The list is
generated per device, so the two phones may show different settings;
the camera phone shows the same list locally. Manual values (focus
distance, exposure time, color temperature) generally only take effect
when the matching mode is set to manual. Each setting has a **?** with
an explanation, and after you change one it reports what the device
actually settled on: ✓ device reports X, ⚠ asked X / device reports Y
(ignored or clamped — often a mode dependency), or ✗ with the error.
**View zoom** on the watching phone is separate: pinch or +/− zooms
the received picture digitally, drag pans within it, double-tap
resets. If the camera exposes hardware pan/tilt, dragging at 1× view
zoom instead shifts the camera's field of view.

## Keeping the camera alive

- Keep the camera page in the foreground and the phone plugged in.
  Android stops the camera if the page backgrounds or the screen sleeps;
  the page holds a wake lock, and the **Dim screen** button (or the
  automatic dim a minute after the first viewer connects) blacks the
  screen out while the camera keeps running. Tap to wake.
- Set Chrome's battery usage to Unrestricted on the camera phone, and
  don't let a battery-saver mode kill it.
- If the page reloads, it rejoins the same room automatically (same QR).

## Privacy / security

Full pairing, like a smart-home device. The room ID (random 128-bit)
is only the PeerJS address: the broker sees it, peer listing is off by
default on the PeerJS cloud, and knowing or guessing it grants nothing.
Each watching device generates its own ECDSA P-256 keypair; the private
key never leaves that device (IndexedDB, non-extractable). Pairing a
new device takes three things: scan the QR (which carries a one-time
pairing token in the URL fragment, rotated after every pairing), the
device presents its public key with a signature proving possession,
and someone taps **Approve** on the camera phone. After that, the
camera answers only paired devices, verifying a signature over a fresh
nonce on every connection — calls from unpaired devices are held
unanswered and dropped, and commands from them are ignored. Paired
devices are listed on the camera phone and can be renamed or revoked
(revoking also drops a live connection). **Reset room** rotates the
room ID and removes all pairings. Media and data are
DTLS/SRTP-encrypted peer-to-peer; the broker sees signaling metadata
(peer IDs, IPs), not content.

## Debugging connection drops

Both pages keep a persistent debug log (last 400 events, survives
reloads) under **Debug log**, with Copy/Clear buttons. While connected,
the devices exchange a ping/pong pulse every 5 seconds both ways; the
log records pulse loss/recovery with RTT, broker disconnects, ICE state
changes, auth/pairing events, visibility changes, network online/
offline, wake-lock release, battery/charging state (camera), video
track end/mute (camera), and — key for diagnosing a plugged-in camera
that still drops — gaps in the page's own timer, which reveal Android
suspending or throttling the page. Viewer drops from locking/leaving
show up as pagehide/visibility + timer-gap entries on the viewer and
"data conn closed (last pulse Ns ago)" on the camera, so the two logs
together distinguish viewer-side, camera-side, network, and broker
failures.

## Limits

- Hotel/corporate Wi-Fi often blocks UDP or isolates clients, which
  kills direct peer-to-peer even after captive-portal login. The
  **TURN relay fallback** (on by default, toggle on both pages) adds
  OpenRelay TURN servers on ports 80/443 incl. TLS, which look like
  normal web traffic; ICE still prefers a direct path and only relays
  when direct fails. Media stays DTLS-encrypted end to end — the relay
  sees ciphertext and connection metadata, not video. The public demo
  credentials can be rate-limited or revoked; for a private relay,
  create a free Metered account (or run coturn) and swap the
  credentials in `peerOpts()` in `index.html`. Note each device must
  still complete the hotel captive-portal login itself, and portal
  sessions expire.
- Signaling depends on PeerJS's free public broker being up. Media never
  passes through it.
- 720p/24fps cap to keep the old phone cool. No motion detection, and
  capture only exists while a viewer is watching — nothing is recorded
  on the camera phone itself.
