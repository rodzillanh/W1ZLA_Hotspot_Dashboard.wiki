# Hotspot Types

## WPSD/Pi-Star update check

If a hotspot's dashboard is a git-based checkout (true for WPSD and most
Pi-Star-derived dashboards), the dashboard periodically runs `git
rev-parse` and `git ls-remote` over the existing SSH connection to compare
the locally installed commit against its upstream remote — for **all
three** of WPSD's separate repos (WPSD-WebCode at `/var/www/dashboard`,
WPSD-Scripts at `/usr/local/sbin`, WPSD-Binaries at `/usr/local/bin`), not
just the dashboard web code. If any of them is behind its remote, an
"⬆ update" badge appears on that hotspot's card, linking directly to that
hotspot's WPSD Admin → Update page (`/admin/update.php`, opens in a new
tab) — hover it first for which component(s) are outdated, plus the
installed WebCode commit and date.
This check requires the hotspot itself to have outbound internet access
(the same access it already needs for the DMR/D-Star/etc. network), and
runs on the slow `VERSION_CHECK_INTERVAL` cadence, not every poll. If the
dashboard isn't a git checkout (or `git` isn't installed), the check
silently degrades — no badge, no error.

Each git command runs with a per-invocation `-c safe.directory='*'`
override, since WPSD's dashboard `.git` is typically owned by `www-data`
while SSH logs in as a different user — modern git otherwise refuses to
run against a repo it doesn't recognize as owned by the current user, and
fails silently under this check's error suppression. This flag doesn't
modify the hotspot's own git config; it only applies to this one command.

## WPSD radio frequency / duplex / identity display

A WPSD hotspot's card shows a few extra pieces of static info, all read
from `/etc/mmdvmhost` (WPSD's own live MMDVMHost config — confirmed
against a real install; it's not the same as upstream MMDVMHost's own
shipped config template, which has no such fields at all):

- **Frequency**, right next to Mode (e.g. "433.750 MHz (Simplex)") —
  shown as one combined number plus Simplex/Duplex for the overwhelming
  majority of hotspots; shown as "RX/TX MHz" only if RX and TX genuinely
  differ.
- **Registered callsign/DMR ID and configured location**, as a small line
  under the card's name (e.g. "W1ZLA (3100486) · Barrington, NH") — the
  hotspot's own identity as configured on the device, distinct from
  whatever name you've given the card in Settings (which might be a
  nickname) and distinct from whoever's currently keying up through it.

All of this is read on the same slow background cadence as the update
check above, not every poll — it rarely changes. Not available for ASL3
(AllStarLink has no equivalent concept) or openSPOT 4 (no SSH access at
all), so these lines simply don't appear on those card types; a field
missing from your `/etc/mmdvmhost` (e.g. no `Location` set) just omits
that piece rather than showing a placeholder.

## AllStarLink (ASL3) nodes
![AllStarLink (ASL3) nodes](images/hotspot-card-asl3.png)

A second node type alongside WPSD/Pi-Star, added in v3.0 — Settings →
Hotspots → **Node type** → "AllStarLink (ASL3)" instead of the default
WPSD/Pi-Star. Same SSH credentials as any other hotspot; add the node's
own **ASL node number** in the field that appears.

**Requires passwordless `sudo` for the SSH user.** The Asterisk control
socket (`asterisk.ctl`) is normally root/`asterisk`-group only — this
dashboard runs `sudo asterisk -rx "rpt xnode <node>"`, the same way you'd
run it by hand at a shell prompt. If that SSH user would be prompted for
a sudo password interactively, the poll (and the Settings "Test ASL node"
button) will fail silently rather than hang, since there's no way to
supply a password non-interactively — it'll look like `"Connected, but
node <N> didn't return link status"` even though the node number is
correct, since running the same command by hand at an interactive
terminal lets you type the password and see it succeed, masking the
problem. If you see that message, confirm it's this rather than a wrong
node number by running the exact command by hand over SSH — if it
prompts for a password, set up a passwordless sudo rule for that one
command (adjust the `asterisk` path if `which asterisk` differs):

```bash
echo 'youruser ALL=(ALL) NOPASSWD: /usr/sbin/asterisk' | sudo tee /etc/sudoers.d/hotspot-dashboard-asterisk
sudo chmod 0440 /etc/sudoers.d/hotspot-dashboard-asterisk
```

Rather than tailing an MMDVM log, an ASL3 hotspot is polled by running
`asterisk -rx "rpt xnode <node>"` over the same SSH connection, which
dumps `app_rpt`'s dialplan variables — including `RPT_ALINKS`, which
gives real per-linked-node keyed state (`<node><mode><K or U>` per link),
confirmed against a real node rather than assumed. This is what lets the
card show which specific linked node is currently transmitting, not just
"something is active."

Linked node numbers are resolved to callsigns via AllStarLink's free,
public stats API (`stats.allstarlink.org`) — not every linked node has a
callsign on file (private/unregistered nodes just show their bare
number). Once resolved, a callsign gets the same QRZ/RadioID enrichment
and favorites/APRS-alert treatment as a DMR caller does.

The card uses a side-by-side layout: node number/temperature/CPU (same
generic Linux commands as WPSD) sit in a narrow left column, and a
**Linked:** list on the right shows every currently connected node —
callsign (or bare node number if it has none on file), plus its
frequency/description and location where AllStarLink has that data,
with a pulsing dot next to whichever one is currently keyed. Putting
the linked-node list on the right rather than stacking it below keeps
the card from growing taller as more nodes link in. The active/
last-heard state above it uses the same live timers as every other
card. There's no WPSD-equivalent concept for
mode/RSSI/BER/color-code/timeslot/Brandmeister, so those don't appear on
an ASL3 card — and the WPSD-specific git update check is skipped for
this node type entirely, rather than running a check that could never
apply.

**SA818 radio frequency (and CTCSS/DCS tone, if set).** Many simplex
ASL3 builds (e.g. a SHARI-style Pi hotspot) use an SA818 RF module,
configured via the `sa818-menu` tool. If `/etc/sa818.conf` is present,
its last-programmed frequency shows as a **Freq** stat right in the
node/temp/CPU column, with a **Tone** stat underneath it whenever a
CTCSS or DCS tone is actually configured (e.g. "CTCSS 110.9" or "DCS
023") — omitted entirely if no tone is set. The hotspot's own detail
drawer (gear icon) has a fuller "Radio (SA818)" section, which also
explains *why* there's no frequency shown when there isn't one: either
`sa818-menu` was run but nothing was ever programmed (still its
`000.0000` placeholder), or there's no SA818 config file on that host
at all. Since the module can't be read back over the air, this is only
ever a record of what that specific host last wrote — if the radio was
reprogrammed from a different machine, this won't reflect it.

**Brief keyups can be missed between polls.** Unlike the WPSD path (which
tails a log with a short rolling history buffer), each ASL3 poll only
sees the *instant* it connects — there's no history. A keyup shorter than
the poll interval (`POLL_INTERVAL`, default 5s) can start and end
entirely between two polls and never get captured. Confirmed against a
real node: a brief test keyup was missed, but a sustained one (5-10+
seconds) showed up correctly. This is an inherent tradeoff of polling
point-in-time state rather than a log, not a bug to chase.

**"ACTIVE: &lt;callsign&gt;" identifies the linked node, not the individual
operator talking through it.** `RPT_ALINKS` only reports which *node* is
currently keyed — AllStarLink/`app_rpt` has no per-transmission caller ID
equivalent to DMR's talker alias. If the keyed node is a shared hub/
reflector, its registered callsign can stay pinned on the card (and
`tx_start` won't reset) across several different people keying up one
after another through that same node, since the dashboard has no way to
tell them apart — it only sees "this node is keyed," same as any other
ASL3 monitoring tool (AllScan included). Not something pollable/fixable
via SSH; a protocol ceiling, not a bug.

## DVSwitch card
![DVSwitch card](images/dvswitch-card.png)

One optional card, shared by every ASL3 node that also runs a DVSwitch
(Analog_Bridge) audio bridge — distinct from the DVSwitch mode on the
**Fleet Activity** card above; that's just an activity count, this is a
full status card. A **"Show:" picker** in the header switches between
nodes if you have more than one — enabling DVSwitch on a second node adds
it to that list, not a second card. Turn it on per node the same place as
the Fleet Activity mode (Settings → Hotspots → edit the ASL3 node →
"This node also runs DVSwitch (Analog_Bridge)"), then list one or more
**bridge ports** (comma or newline separated — Analog_Bridge supports
running multiple instances on one node, each identified by its own port).
All of this reuses the same SSH connection/credentials already configured
for that node — no separate login or remote-access setup needed.

When there's genuinely nothing to report — no bridge tuned, no call in
progress, nothing heard yet this session — the card collapses to a single
quiet status line instead of always showing the full layout below.
Otherwise it shows:

- **Header badge** — lights up only while a transmission is actually in
  progress, alongside how many configured bridges are currently tuned to
  something vs. idle. A bridge sitting tuned to a static talkgroup with
  nobody talking through it doesn't light the badge on its own — that's a
  configuration fact, not activity.
- **Bridge chips** — one per configured port that's currently tuned, with
  the talkgroup/reflector it's tuned to. "Tuned" reflects whether
  Analog_Bridge's own live status file has a value set, not a fully
  verified connect/link state — see the caveat below. Untuned ports are
  summarized in a single muted line rather than a full chip each.
- **Last heard** — the two most recent callers heard through any of this
  node's bridges, with elapsed time. Callsign links go to QRZ if
  configured, RadioID.net otherwise, same as every other clickable
  callsign in this app.
- **Vocoder pill** — whether Analog_Bridge is using its hardware AMBE chip
  or has fallen back to a software vocoder. Read from each bridge's own
  live status file every poll (so it can't go stale), falling back to a
  one-time log line from Analog_Bridge's own startup only if that live
  data isn't available.
- **Sparkline** — a small recent-activity trend, reusing the same logged
  data the Fleet Activity card's DVSwitch mode already writes.
- **Live RX/TX row** — a pulsing "W1ZLA → TG 603" style indicator for a
  transmission that's actually in progress right now, plus DMR master /
  D-Star link status. Unlike everything else on this card, this is
  sourced from a *second* DVSwitch log file (`MMDVM_Bridge.log`, not
  `Analog_Bridge.log`) that has real start-and-end transmission markers —
  scoped to DMR and D-Star only; YSF/P25/NXDN each log to their own
  separate file and aren't covered.

**Three honest caveats, not hidden anywhere else in this app's docs:**
Analog_Bridge's own log has no confirmed "transmission ended" line, so
"Last heard" shows time since a transmission started, not how long it
lasted. And the exact value Analog_Bridge's status file uses to mean
"nothing currently tuned" was never confirmed against a real device beyond
one live test — if a bridge that's actually idle ever shows as tuned (or
vice versa), that's the mostly likely reason; the underlying status data
itself is otherwise real, not simulated. And the live RX/TX row is
re-checked fresh on every poll with no memory of the previous one — if an
unusually long transmission's own start line scrolls out of the recent
log window before the call ends, the indicator can under-report idle
rather than guess.

Its position is part of the same drag-and-drop **Card order** list as
everything else (Settings → Hotspots) — one position for the whole card,
same as Fleet Activity/ASL Favorites, not one per node.

## ASL3 live audio-level VU meter
![ASL3 live audio-level VU meter](images/hotspot-card-asl3.png)

An optional, real (not synthetic) VU meter for ASL3 hotspot cards. WPSD/
openSPOT4 cards already have one driven by RSSI/BER/dejitter telemetry —
ASL3 has none of that (it's IAX2/Asterisk, not a radio modem), so this
taps the node's own repeater audio directly instead.

**One-time setup per node**, run *on the node itself* over SSH:

```
sudo bash provision-audio-meter.sh <your-node-number>
```

This loads four Asterisk modules (already present on a stock ASL3 build,
just not loaded by default) and installs a small, isolated dialplan file
of its own — it never edits your existing `extensions.conf`/`modules.conf`
content, only appends an `#include` line and a `load =>` line if they're
not already there. Safe to re-run. Then, back in the dashboard, tick
**"Live audio-level VU meter"** for that hotspot (Settings → Hotspots →
edit the node, or the card's own gear-icon drawer).

No SSH credentials or ports to configure beyond what's already there —
the dashboard triggers a `ChanSpy`/`AudioSocket` dialplan call over the
same SSH login already stored for that hotspot, and tunnels the audio
back to itself over that same connection (an SSH reverse port forward),
so nothing new needs opening on your network or firewall.

The meter updates several times a second, not just once per poll cycle,
so it visibly tracks real signal dynamics rather than stepping between
infrequent samples.

Confirmed working live against real hardware (see CLAUDE.md for the full
diagnostic story) — as a one-time sanity check after provisioning a new
node, this should show at most one matched pair while the meter is
active, and none while idle:

```
sudo asterisk -rx "core show channels concise" | grep dashboard-audiospy
```

## openSPOT 4 (SharkRF) nodes

A third node type alongside WPSD/Pi-Star and ASL3, added in v3.38 —
Settings → Hotspots → **Node type** → "openSPOT 4 (SharkRF)". Unlike the
other two types, an openSPOT4 is a closed embedded device with no SSH
access at all — there's no user field to fill in, just the device's own
admin password (the same field WPSD/ASL3 use for the SSH password).

Monitored over the device's own HTTP + WebSocket API rather than SSH:
logging in gets a JWT, then a persistent WebSocket connection
(`ws://<ip>/<jwt>`) streams live status and call events, so the card
updates the moment a call starts or ends rather than waiting on a poll
cycle. This whole API was verified live against a real openSPOT 4 Pro
(browser dev-tools network capture) — SharkRF's own published API docs
turned out to describe an older, incompatible openSPOT generation with
different endpoint names.

The device resolves DMR-ID-to-callsign itself and reports it directly;
that callsign still gets the same QRZ/RadioID enrichment (name,
location, photo) and favorites/APRS-alert treatment as any other card.
Mode/RSSI/BER and the linked talkgroup show the same way a WPSD card
does — there's no Linux host access, so board temperature/CPU don't
appear the way they do for WPSD/ASL3 (the openSPOT4's own board
temperature shows in its Battery section instead, on a battery-powered
unit). Uptime, battery status, WiFi signal, network round-trip latency,
the active config profile, and its own built-in APRS messaging all show
on the card/drawer too — none of this is in openSPOT4's documented HTTP
API, all of it comes over the same WebSocket feed.

**The IP address field can be a hostname, not just a numeric IP.**
openSPOT4 runs its own mDNS responder and answers to a `.local` name
derived from its configured hostname (e.g. `openspot4.local`) — if that
resolves for you (test with `ping openspot4.local` from the same
network), you can put that hostname straight into the Settings IP field
instead of a raw IP, so a DHCP-assigned address change no longer breaks
the connection. Confirmed working from a bare Windows/macOS/Linux
machine on the LAN. **Docker/Unraid needs one extra step for this to
work**: mDNS depends on multicast traffic reaching the real network,
which Docker's default bridge network doesn't reliably pass through —
`docker-compose.yml`/`docker-update.sh`/the Unraid template all default
to `--network host` for exactly this reason (see the tradeoff explained
in their own comments). If you'd rather keep the container's isolated
bridge network, a plain numeric IP (optionally with a DHCP reservation
on your router, so it stops changing) works exactly as before with no
extra step needed at all.

**DMR and C4FM(YSF) verified so far.** Call start/end tracking has been
confirmed against real calls on both DMR (Homebrew/BrandMeister-style
connectors) and C4FM/YSF (YSF Reflector connectors, e.g. TGIF) — these
two turned out to behave differently enough under the hood (see
`CLAUDE.md`) that getting DMR working didn't automatically mean YSF
would work too, and it initially didn't. D-STAR and NXDN/P25 are still
unverified — active-call info may not populate correctly in those modes
until confirmed against a real call the same way.

**Each openSPOT4 config profile can have its own separate password.**
Switching the device to a different profile (which reboots it) can mean
the password saved in Settings no longer works, even though the IP
hasn't changed. Rather than having to update the password every time you
switch profiles, add each profile's password under **Additional profile
passwords** (one per line) in the openSPOT4 hotspot's Settings form — the
dashboard tries the primary password first, then each additional one in
turn, until one works, since only one profile is ever active on the
device at a time. If the card still shows Offline and the Settings
"Test" button reports a 401 after all of that, none of the stored
passwords matched the currently active profile.

## ASL Favorites & Control
![ASL Favorites & Control](images/asl-favorites-card.png)

Optional dashboard card (Settings → Cards → "Show ASL favorites &
control card", off by default), inspired by
[AllScan](https://github.com/davidgsd/AllScan)'s favorites/scan/connect
model. Lets you keep a list of ASL node numbers you care about (a
different list from the DMR callsign Favorites tab) and connect or
disconnect them from one of your ASL3 hotspots with one tap.

The card itself is deliberately minimal — a glance-and-tap surface, not a
management screen:

- **Tile grid** — 5 pinned favorites, each one a tile you tap to
  connect or disconnect. A tile's color/dot shows its live state (🔴
  keyed, 🟢 connected, amber for "recently active elsewhere on the
  network but not through your hub right now") straight from the
  selected hotspot's already-polled link table — no extra polling or
  external API calls.
- **A 6th, reserved tile** — always set aside for whatever you're
  connected to *outside* your 5 pinned favorites, never a 6th favorite.
  A quiet placeholder when nothing extra is connected; fills in with its
  own status and ☆ Pin / Disconnect buttons the moment something is.
- **Quick connect** — a field next to the "ASL Control" button, right on
  the card. Type any node # and hit Go — no need to save it as a
  favorite first, and no need to open the drawer. Hover it for a
  reminder of what it does and where the connection shows up.
- **Multi-connect** — a checkbox right on the card (see below).
- **Control from** — a dropdown picks which of your configured ASL3
  hotspots originates the connect/disconnect command, if you have more
  than one.
- A small status pill next to the card's name shows keyed/connected
  counts across every pinned favorite — nothing shown at all when
  everything's idle.

Everything else — adding/removing favorites, choosing *which* favorites
are pinned to the card, and Monitor mode — lives one tap away in the
**ASL Control drawer** (the card's own "ASL Control" button, or, per
below, any ASL3 hotspot's own card):

- **Pin/unpin** — a ★/☆ next to each favorite in the drawer's list
  chooses whether it takes one of the card's 5 tile slots. Pin a 6th
  while already full and the longest-pinned favorite steps aside
  automatically to make room — the card always shows exactly who you
  chose, never an arbitrary "most recent" or "most active" cutoff.
- **Add / remove a favorite** — node number + optional label. A resolved
  callsign (via the same `aslstats.py` lookup ASL3 cards already use) is
  shown automatically if the label is left blank. A newly added favorite
  is pinned by default (same "step the oldest one aside if full" rule).
- **Monitor mode** — receive-only, no transmit capability, for any node
  number whether or not it's a saved favorite (Quick Connect itself lives
  on the card now — see above).
- **Local Monitor** — a third Quick Connect option next to Connect and
  Monitor. Also receive-only, but unlike Monitor it does **not** relay
  what it hears onward to your other linked nodes — useful for quietly
  listening in on a node without exposing it (or your own traffic) to
  whatever else you're connected to. A Local-Monitor'd link shows up as
  its own cyan "🎧 Local Mon" state, and plain Monitor gets a matching
  amber "🎧 Monitor" state — on the hotspot's own card, the ASL Favorites
  card, the ASL Control drawer, and the hotspot's detail drawer — so
  neither is ever indistinguishable from a normal connection, and
  Disconnect already works on both everywhere a link can show up. A node
  still mid-handshake shows a "Connecting…" tag too. Where there's room
  (the hotspot's own detail drawer, and as a hover tooltip elsewhere),
  each link also shows how long it's been connected.
- **Disconnect all links on this node** — a separate, deliberately
  de-emphasized action near the bottom of the drawer, behind a confirm
  dialog that names the actual node. Unlike every other action here,
  this affects the node's **entire** link table at once, not just
  favorites this app tracks — including any permanent/backbone
  connections — so it gets real friction instead of sitting next to
  Connect/Monitor as a peer button.
- **Local node status** — the *controlling* hotspot's own live state
  (idle/keyed, uptime, temperature), which the compact card itself never
  shows since it's only ever displaying favorites' state.
- **Import a `favorites.ini`** — pulls in AllScan's own favorites file
  format directly, for anyone migrating from an existing AllScan setup.
- **AllScan link** — jumps straight to that node's own AllScan control
  panel, if it's running one, at `http://<node ip>/allscan`.

**Connect / Disconnect** runs `asterisk -rx "rpt cmd <node> ilink <code>
<remotenode>"` over the same SSH connection already used for polling.
This is **not** the DTMF-simulated `rpt fun <node> *3<node>` form (which
requires replicating `app_rpt`'s digit-collection state machine and
proved unreliable in testing) — `rpt cmd` takes the function code and
node as plain separate arguments, confirmed both against a real node and
by checking how AllScan itself — a mature, widely-used tool — does the
same thing. Connects are temporary (transceive), not permanent — there's
no "connect permanently" option here; use WPSD/AllStarLink's own admin
tools for that.

By default, connecting to a favorite first disconnects any *other*
favorite currently connected/keyed on that same hotspot, so you don't end
up stacking links by accident. **Multi-connect** (a checkbox on the card
itself, and again next to the favorites list in the drawer — both toggle
the same shared setting, so checking one instantly checks the other)
skips that and just connects. This only ever touches favorites tracked in
this app — it won't disconnect a link made some other way (e.g. a
permanent link configured directly on the node).

**ASL Control stays reachable even with this card turned off entirely** —
every ASL3 hotspot's own card has an "Open in ASL Control" button in its
own detail drawer (the ⚙ on that card), landing you on that node already
selected. Turning off the compact Favorites card only removes the
glanceable multi-node tile view; Quick Connect, Monitor mode, and
favorite management are still one tap away from any ASL3 node.

By default the card appears first, before any hotspot cards. Its position
is part of the same drag-and-drop **Card order** list as the hotspot cards
(Settings → Hotspots) — drag it anywhere in that list to move it.
