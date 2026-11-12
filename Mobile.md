# Mobile

## Mobile dashboard (Pocket Dash)
![Mobile dashboard (Pocket Dash)](images/mobile-status.png)

A separate, lightweight phone view lives at **`/mobile`** ("Pocket Dash").
It polls the same `/api/data` and `/api/qsos` the desktop dashboard uses and
keeps none of its own state — the main dashboard at `/` is completely
untouched. It's a single-column layout with a bottom tab bar:

- **Status** — one compact row per hotspot: state, what it's doing right
  now (caller and live timer while on air), and its link chips (DMR / D-STAR /
  YSF / P25 / NXDN, ASL linked and keyed, DVSwitch). Tap a row to open it in
  place into the full card; tap again to fold it. On-air hotspots float to
  the top and the rest keep the dashboard's order; nothing opens by itself, and
  which rows are open is remembered for the tab. Same online / idle /
  last-heard / offline / away states as the desktop. WPSD cards
  show talkgroup / mode / RSSI / BER; ASL3 cards show the linked-node list
  (the keyed node pulsing); openSPOT 4 cards show the active profile and, on
  battery, the charge level. Callsigns are tappable and open a QRZ lookup.
- **Map** — a Leaflet map (loaded only when you first open the tab) around
  where you are: a blue dot and a ring for your Nearby radius (the same saved
  location as Nearby — GPS on https, or a typed grid square), and a chip row
  to turn layers on and off — **Hotspots** (cyan and pulsing = a call in
  progress, grey = idle, red = offline), **Repeaters** (FM, DMR, YSF, D-STAR
  and AllStar, filterable by kind; crowded pins merge into a count badge),
  **Spots** (POTA and SOTA, fresh ones ringed, new-to-you flagged) and
  **Contacts** (your last logged QSOs). Tap a pin and a sheet slides up with
  its distance and bearing from you and the actions that fit it: Tune (FM
  repeaters and spots), Talkgroups (DMR), Connect node (AllStar) — each still
  asks for a confirmation tap — or "Open details" for one of your hotspots.
  A hotspot with a call in progress also gets a pulsing pin at the caller's
  location with a dashed line back to the hotspot (tap it for who, where, and
  how far from you). A small button at the right cycles the tiles: dark,
  light (OpenStreetMap) or satellite. ⌖ centres on you. Repeaters and Hotspots
  start on; your layer and tile choices are remembered on the phone.
- **Activity** — a **Recent contacts** row (like Notifications, it shows a
  one-line summary — how many are logged and the last one — and opens the
  full list, newest first, in its own screen; the same `qsos.json` the Live
  map and Recent Contacts card read). If the
  [QRZ Quick Log card](#qrz-quick-log-card) is enabled, a "Log a QSO" row
  opens the same freq/mode/power auto-fill and spot-matching in a
  full-screen mobile view — same one-tap submit to QRZ, same rig-network
  requirement as the desktop card.
- **More** — links back to the full dashboard, Settings, changelog and
  README, the notification controls below, and a **This connection** line
  showing how the dashboard sees your phone (LAN, Tailscale or other) and
  whether control actions are allowed from it.
- **ASL Control** (button on each ASL3 card) — Connect, Monitor and Local
  monitor for any node number or favorite, Disconnect per link, and a
  separate, more heavily confirmed Disconnect all.
- **Digital links** (button on WPSD cards with Brandmeister or
  ircDDBGateway set up) — link or unlink Brandmeister static talkgroups and
  D-STAR reflectors, with your saved favorites as one-tap chips.
- **Nearby** (More tab) — repeaters around your phone: FM, Brandmeister DMR
  (with each repeater's static talkgroups), YSF/Fusion, D-STAR, and AllStar
  nodes with their node numbers, nearest first. Use **Use my location**
  (GPS), type a grid square or `lat, lon`, or fall back to the dashboard's
  station grid. FM rows can tune the rig and AllStar rows can connect your
  ASL3 hotspot, each with a confirmation tap. **Browsers only allow GPS on
  secure (https) pages**, so over a plain `http://` LAN or Tailscale IP use
  the typed location, or serve the dashboard over HTTPS (Tailscale's HTTPS
  works). Data: the repeater directory the Nearby Repeaters card uses,
  Brandmeister's public device list, and AllStarLink's node database.
- **Band plan** (More tab) — the desktop Band Plan card's US HF privileges
  in a phone-sized list.
- **License quiz** (More tab, when the License Quiz card is enabled) — the
  same question pools as the desktop card in a phone-sized practice screen:
  pick Technician / General / Extra, tap an answer, see the right one, keep a
  streak, and drill a single subelement or your weakest one. Progress is
  stored on the phone (the same saved stats the desktop card uses in that
  browser). **Mock exam** runs a full-length practice test (35 questions for
  Technician/General, 50 for Extra; 74% to pass) with answers revealed at the
  end, a per-subelement breakdown and every missed question.
- **Notifications** (top of the Activity tab) — the same sources as the
  desktop Notifications card in one newest-first list (including satellite
  passes and hotspots running warm), with source chips and an unread count
  that's remembered per phone.
- **Activity patterns** (Activity tab, when the Hotspot Activity card is
  on) — the desktop heatmap one day at a time: 24 hour bars, regular nets
  outlined, and each net's **📅 Add** calendar link.
- **Worked Before badges** — the same badges as the desktop; tap one for
  your QSO history with that station.
- **SSTV** and **Spots** (Activity tab rows, shown when those cards are
  enabled) — the SSTV picture / live preview / gallery with Listen now and
  Stop, and POTA / SOTA / DX / RBN spots with search and an optional Tune
  button.
- **Control safety** — every link change asks for a confirmation tap
  first. Control actions (from the phone and the desktop)
  are only accepted from your LAN, loopback or Tailscale addresses
  (editable under Settings → General), and are refused for a hotspot that is
  offline.

![Mobile dashboard (Pocket Dash)](images/mobile-map.png)
![Mobile dashboard (Pocket Dash)](images/mobile-map-sheet.png)
![Mobile dashboard (Pocket Dash)](images/mobile-activity.png)
![Mobile dashboard (Pocket Dash)](images/mobile-contacts.png)
![Mobile dashboard (Pocket Dash)](images/mobile-quick-log.png)

![Mobile dashboard (Pocket Dash)](images/mobile-status-open.png)
![Mobile dashboard (Pocket Dash)](images/mobile-asl-control.png)
![Mobile dashboard (Pocket Dash)](images/mobile-nearby.png)
![Mobile dashboard (Pocket Dash)](images/mobile-band-plan.png)
![Mobile dashboard (Pocket Dash)](images/mobile-digital-links.png)
![Mobile dashboard (Pocket Dash)](images/mobile-notif-feed.png)
![Mobile dashboard (Pocket Dash)](images/mobile-activity-patterns.png)
![Mobile dashboard (Pocket Dash)](images/mobile-spots.png)
![Mobile dashboard (Pocket Dash)](images/mobile-sstv.png)
![Mobile dashboard (Pocket Dash)](images/mobile-quiz.png)

### Installing it as an app

Open `/mobile` in the phone's browser and use **Add to Home Screen**. It
installs as a standalone app called *Pocket Dash*, launches without browser
chrome, and a service worker caches the shell so it still opens on a weak
signal. On iPhone this step is required for notifications — iOS only
delivers web push to an installed PWA, not a Safari tab.

Installing and push both need the dashboard reachable over **HTTPS** with a
valid certificate (a plain `http://` LAN address works for *viewing* but not
for installing or notifications). The simplest way to get that without
opening any ports is [Tailscale](https://tailscale.com/) with
`tailscale serve` in front of the dashboard.

### Push notifications
![Mobile dashboard (Pocket Dash)](images/mobile-notifications.png)

Under **More → Notifications**, tap **Enable notifications** and allow the
browser prompt. From then on the phone gets a push when:

- a hotspot **stops responding** (and again when it **recovers**), or
- a **call starts** on any hotspot.

A per-hotspot cooldown keeps a flapping node or a busy repeater from
spamming. A tapped notification opens a glanceable full-screen view of just
the hotspot it's about — the triggering callsign large, the talkgroup, and a
live timer — rather than the whole list.

![Mobile dashboard (Pocket Dash)](images/mobile-focus.png)

The VAPID keypair the server needs is generated automatically on first run
and stored in `settings.json`. There's one contact field
(`push_vapid_contact`, a `mailto:` the push services can reach you at about
delivery problems) which ships as a placeholder — set your own in
Settings → Integrations if you like, but it isn't required for delivery.
Subscriptions live in `push_subscriptions.json`; dead ones are pruned
automatically.

### Per-hotspot alerts and muting
![Mobile dashboard (Pocket Dash)](images/mobile-alert-prefs.png)

**More → Notifications → Customize per hotspot** opens a screen with one row
per hotspot: an **Offline & recovery** toggle, a **Call starts** toggle, and
a **Mute** control (1 hour / 4 hours / 24 hours). New hotspots default to
offline alerts **on** and call-start alerts **off**. A muted hotspot shows
an amber border and a countdown until it un-mutes.

You can also **long-press a hotspot card** on the Status tab for a quick
mute sheet without opening the settings screen.

Preferences are stored in `notification_prefs.json` and are shared across
every subscribed device — muting a hotspot on your phone mutes it
everywhere.
