# Optional Cards

## HF Conditions card
![HF Conditions card](images/hf-conditions-card.png)

Optional dashboard card (Settings → Cards → "Show HF Conditions
card", off by default) — solar and band propagation data from
[N0NBH's free public feed](https://www.hamqsl.com/solar.html), no API
key or signup needed. Same treatment as every other extra card: one
card, position it anywhere in the same drag-and-drop **Card order**
list.

- **Band conditions table** (80–40m, 30–20m, 17–15m, 12–10m, Day and
  Night) is the headline — N0NBH's own calculated Good/Fair/Poor
  ratings, not something computed here, shown as color-coded pills.
  This is the actually actionable part; the raw indices below it mean
  little to most people at a glance.
- **Key indices** — Solar Flux Index, A-index, K-index, and sunspot
  count in a small stats row.
- **Secondary stats** — X-ray flare class, aurora index, geomagnetic
  field state, and signal/noise floor, in a quiet footer row rather
  than competing with the band table for attention.
- **Polled roughly every 15 minutes**, cached server-side for an hour
  — the feed itself only updates on a similar cadence, so anything
  faster is just extra load on someone else's free service for no
  fresher data.

## Band Plan card
![Band Plan card](images/band-plan-card.png)

Optional dashboard card (Settings → Cards → "Show Band Plan card", off
by default) — a static FCC Part 97.301 frequency/mode reference for the
HF bands, General and Extra class privileges shown together on one card.
No network client at all — the only card in the app with no Python
module of its own, just data baked into the template.

- **General privileges** are the primary numbers shown per band; on the
  4 bands where Extra gets more (80m/40m/20m/15m), a small purple
  "↳ Extra: ..." note underneath marks where the wider Extra segment
  starts. The other 6 bands are identical for both classes.
- **Reference only** — a caveat line links to ARRL's own band chart.
  This is regulatory data baked into the app rather than pulled live,
  so it can go stale if the FCC amends Part 97.301 — check the linked
  chart before operating, don't rely on this card alone.
- Same drag-and-drop **Card order** placement as every other extra card.

## Beacons card
![Beacons card](images/beacons-card.png)

Optional dashboard card (Settings → Cards → "Show Beacons card", off by
default) — shows which of the 18 **NCDXF/IARU International Beacon
Project** stations is transmitting right now, on whichever of the 5
monitored bands you select (14.100 / 18.110 / 21.150 / 24.930 / 28.200
MHz), plus who's coming up next. No network client, no Python module,
no setup — like Band Plan above, it's pure clock math baked into the
template.

- Every 10 seconds a beacon steps up to the next band and the next
  station in the 18-beacon ladder starts on the vacated one — the whole
  cycle repeats every 3 minutes, confirmed directly against
  [ncdxf.org](https://www.ncdxf.org/beacon/index.html)'s own published
  schedule before building this.
- Tune the selected band and listen — whichever beacons you can actually
  copy is a real, live, zero-cost read on propagation to that part of
  the world right now, the same way hams have used this network for
  decades.
- **Tap-to-tune**: with [Rig control](#rig-control-rigctld) configured,
  clicking a band button also tunes your radio there (CW — the only
  mode any beacon ever transmits).
- Beacon callsigns link to QRZ, same as every other callsign in the app.
- Same drag-and-drop **Card order** placement as every other extra card.

## Nearby Repeaters card
![Nearby Repeaters card](images/repeaters-card.png)

Optional dashboard card (Settings → Cards → "Show Nearby Repeaters card",
off by default) — a free, no-account worldwide repeater directory from
[hearham.com](https://hearham.com), filtered to a radius (default 50
miles, adjustable under Settings → Integrations) around your
`station_grid`.

- **Filter chips by mode** (FM / DMR / D-STAR / Fusion / P25 / NXDN) —
  only the modes actually present nearby get a chip, so an all-FM area
  doesn't show three dead digital-mode buttons.
- Each row shows **frequency, offset, and tone/code** (a CTCSS tone for
  FM, a Color Code for DMR, a module letter for D-Star — whatever the
  mode actually uses), plus **distance and bearing** from your station.
- **Tap-to-tune** works for FM repeaters when
  [Rig control](#rig-control-rigctld) is configured — DMR/D-Star/Fusion/
  P25/NXDN aren't frequencies a conventional CAT-controlled rig can be
  "tuned" into the way an FM repeater's input/output pair can, so those
  show as plain text instead.
- Callsigns link to QRZ, same as every other callsign in the app.
- Same drag-and-drop **Card order** placement as every other extra card.

## Shortwave card
![Shortwave card](images/shortwave-card.png)

Optional dashboard card (Settings → Cards → "Show Shortwave card", off by
default) — shortwave broadcasts on the air right now, from two free public
schedules:

- [HFCC](http://www.hfcc.org/data/) — the schedule international and US
  private broadcasters register each season (frequency, times, site, power,
  target zones).
- [EiBi](http://www.eibispace.de/) — Eike Bierwirth's volunteer list, which
  adds stations HFCC misses (Radio Habana Cuba, most US private stations'
  everyday names, pirates, time signals).

What the card does:

- **Likely here** (the default view) ranks everything on the air by how
  likely you are to hear it at your `station_grid`. Each row gets a
  **Likely / Possible / Long shot** badge; hover it for the reasons:
  whether the broadcast is aimed at North America, transmitter power,
  distance (including the night-time skip zone on 41 m and up), whether the
  path is dark or daylit right now, and the [HF Conditions](#hf-conditions-card)
  band rating. It's a prediction, not a guarantee.
- **All on air**, **Pirates** and **Time signals** views, plus a band picker.
  Pirates shows the usual 6850–6985 kHz frequencies and named regulars from
  EiBi; most have no fixed schedule. Pirate rows get both AM and USB tune
  buttons, since many pirates run USB.
- **Tap a frequency to tune the rig** in AM when
  [Rig control](#rig-control-rigctld) is set up. The row you're tuned to is
  highlighted.
- **Heard?** — tap it when you hear a station; stations you've marked rank
  higher next time. Tap again in the same browser tab to undo.
- **☰ Browse** opens a drawer with On air now, Coming up (the next three
  hours) and All stations, all searchable by station, language or kHz.

Both schedules download once a day into the config folder
(`shortwave/`). A new season starts on the last Sunday of March and of
October; until a source publishes its new season's file, the card keeps
using the previous one and says so in the footer tooltip. Digital (DRM)
broadcasts and utility stations (coast guard, aviation, navy, fax) are left
out.

## SSTV card
![SSTV card](images/sstv-card.png)

Optional dashboard card (Settings → Cards → "Show SSTV card", off by
default) — a **receive-only slow-scan TV decoder** that shows the last
picture heard on your HF rig. It needs [wfweb](https://github.com/adecarolis/wfweb)
(the wfview web fork), because that is where the receive audio comes
from: set its host/port under Settings → Integrations (the same fields
the Rig Panel's power control uses).

- **What it decodes**: Martin, Scottie, Robot, PD, Wraase SC2-180 and
  Pasokon modes, found by their VIS header. The card shows the last
  picture with its mode, when it arrived, and a Good/Fair/Weak signal
  grade; **⚙** opens a drawer with the settings, an audio-stream test,
  and a grid of the recent pictures (12 by default, stored on the data
  volume).
- **Four states**: the last image; a live partial image filling in from
  the top while one is being received; **Standby** (the rig is in use, or
  auto-listen is off); and empty (nothing decoded yet).
- **Automatic listening is a separate opt-in** (⚙ drawer → "Listen for
  SSTV when the rig is idle", off by default — merely showing the card
  never touches your radio). Once the rig has been idle for a set time
  (default 25 minutes: no transmitting, no frequency/mode change, no
  dashboard rig use), it tunes to your chosen SSTV frequency and listens
  (**14.230 MHz USB** by default; the ⚙ drawer also offers 3.845, 7.171,
  21.340 and 28.680 MHz — the analog SSTV entries in ARRL's Considerate
  Operator's Frequency Guide — plus a Custom entry). It needs
  [Rig control](#rig-control-rigctld) configured for that retune.
- **It never transmits, and it never fights you.** Turn the knob, use
  wfweb, or tap a tune chip and it stops listening at once; the idle clock
  restarts. **Stop** on the card puts the rig back on its previous
  frequency and mode (if "Restore my frequency" is on). A dashboard
  restart while it is listening resumes cleanly and still remembers where
  the rig was.
- **Noise never reaches the card**: every decode is checked before it is
  shown, and pictures that are just static, blank, or that lost audio in
  transit are discarded (counted as "rejected as noise" in the drawer). A
  header alone is not trusted — real 14.230 MHz audio produced headers
  that decoded to pure static. The check measures how much *picture
  structure* survives (not pixel smoothness), so a weak, speckled but real
  picture is kept and graded Weak/Fair instead of being thrown away.
- **Two decoders, best result kept**: Martin 1/2 and Scottie 1/2 are also
  decoded by a built-in noise-robust demodulator that fits the line timing
  across the whole picture (the decoder library can lose sync on a noisy
  signal); the more coherent of the two pictures is shown, and noisy ones
  get a light clean-up and are marked as cleaned. Other modes use the
  library decoder.
- **Joining a picture in progress**: an SSTV header is sent only once, so if
  you start listening (or tune onto a station) partway through a picture, the
  header is gone. Every line carries a sync pulse at its mode's own period, so
  the card identifies the mode from those alone and, for Martin 1/2 and
  Scottie 1/2, decodes the lines it heard (labelled "from mid-picture"). Other
  modes can't be read from the middle: the card says the start was missed and
  waits for the next picture.
- **When a signal is dropped**, the card says why in its footer (with the
  partial picture and the audio to download), and the drawer always offers
  the audio of the last signal, so a signal that should have decoded can be
  examined instead of guessed at.
- **Be realistic about the band**: SSTV on 14.230 is sporadic, and a
  picture needs a signal roughly at or above the noise to be readable, so
  the card will often say "nothing decoded yet". The **Test audio stream**
  button checks that wfweb's audio is arriving cleanly.
- Requires the `numpy`, `Pillow` and `sstv` packages (installed
  automatically by a Docker rebuild or `update.sh`). `sstv` ships
  prebuilt for x86-64 and 64-bit ARM only; on other platforms the card
  reports that the decoder isn't available and the rest of the app is
  unaffected.
- Same drag-and-drop **Card order** placement as every other extra card.

## License Quiz card
![License Quiz card](images/license-quiz-card.png)

Optional dashboard card (Settings → Cards → "Show License Quiz card",
off by default) — one random practice question at a time from any of the
three US amateur license classes (Technician, General, Extra — picked
via the dropdown in the card's header), auto-rotating to a new one every
~10 minutes, or on demand via "New Question". Pool data is bundled
server-side (`license_quiz.py`) and never sent to the browser in bulk —
each poll fetches exactly one question.

- **All three current pools**, each sourced from a machine-readable
  export of NCVEC's official public-domain release and cross-checked
  question-for-question against NCVEC's own current (most-recent-errata)
  PDF before bundling — see `license_quiz.py`'s docstring for the exact
  sources, licenses, and per-pool verification notes:
  - **Technician** ([2026-2030](https://ncvec.org/index.php/2026-2030-technician-question-pool), effective July 1, 2026): 397 questions
    (12 diagram-based questions excluded since the referenced figures
    aren't bundled).
  - **General** ([2023-2027](https://ncvec.org/index.php/2023-2027-general-question-pool-release), effective through June 30, 2027): 418
    questions (5 diagram-based excluded).
  - **Extra** ([2024-2028](https://ncvec.org/index.php/2024-2028-extra-class-question-pool-release), effective through June 30, 2028): 571
    questions (28 diagram-based excluded).
- **Click an answer to reveal** correct (green) / wrong (red); the other
  choices dim. Two-column layout keeps the card's height in line with
  the others regardless of answer length.
- **Per-section accuracy tracker** — a 10-pip row (subelement 0 through
  9 for whichever class is selected) that colors green/yellow/red per
  subelement group once you've answered at least one question from it,
  with rollup "Answered"/"Accuracy" stats and a reset button. This is
  stored in the browser's **localStorage**, not on the server — this app
  has no user accounts, so "your" progress (and which class you're
  currently studying) can only mean "this browser's". Different devices
  viewing the same dashboard get independent stats and can each study a
  different class. Subelement codes are unique per class (T-/G-/E-
  prefixed), so switching classes never overwrites another class's saved
  stats.
- Same drag-and-drop **Card order** placement as every other extra card.

## Satellites card
![Satellites card](images/satellites-card.png)

Optional dashboard card (Settings → Cards → "Show Satellites card", off
by default) — upcoming pass predictions for a small list of amateur radio
satellites, plus a live ground-track overlay on the **Live map**.

- **Pass predictions** — AOS time ("in 12 min"), max elevation,
  mode/downlink/uplink frequency, and which direction to look (e.g.
  "rises NW, sets SE") for each tracked satellite's next passes over
  your station, sorted soonest-first. A pass currently in progress is
  highlighted. Needs a **station grid square** set (Settings → Cards,
  same field the Band Activity card uses) — without one, the card shows
  a prompt instead of pass times.
- **Live map overlay** — each tracked satellite's current position (🛰️
  icon), visibility footprint (the area it's above the horizon for), and
  ground track (roughly one orbit, centered on now) drawn directly on
  the Live map. Works independently of the station grid square — this
  part doesn't need an observer location, only the pass-time list does.
  Has its own "Satellites" checkbox in the map legend (off by default),
  separate from the card itself — clicking a satellite's name in the
  pass list switches to the map, turns this overlay on if it was off,
  and pans to that satellite.
- **Tracked satellites** are editable in Settings → Cards → "Tracked
  satellites" (NORAD catalog ID + display name/mode/frequency per
  entry) — default list is ISS, SO-50, AO-91, and PO-101. Orbital data
  itself comes live from [CelesTrak](https://celestrak.org) (free, no
  key); mode/frequency for satellites you add yourself can be looked up
  at [SatNOGS DB](https://db.satnogs.org).
- Real orbital mechanics (SGP4 propagation), not an approximation —
  verified against a live ground-truth satellite position before
  shipping. Satellite operational status changes over time (satellites
  go silent, decay, or get replaced), so the default list is
  intentionally small and editable rather than exhaustive.
- **Polar elevation scope** — a small sky-dome next to the pass list.
  Center is straight overhead (zenith), the rim is your horizon, and
  azimuth runs around the edge like a compass — deliberately a
  different shape than the Flights Overhead card's radar (which plots
  bearing + ground distance): a satellite pass is about how high in
  the sky it is, not how far away on the ground. Any tracked satellite
  currently above your horizon shows as a live pulsing dot at its real
  elevation/azimuth; a dashed arc previews the next upcoming pass's
  rise-to-set track across the sky even before it's risen.
- **Naked-eye visibility prediction** — each pass is checked for
  whether it'd actually be visible to the eye, not just above your
  horizon: the satellite has to be sunlit (not in Earth's shadow) *and*
  your own sky has to be dark enough (Sun below -6°, nautical
  twilight). A pass meeting both gets a "👁 visible" tag next to the
  existing "● overhead" one. Verified against a real published sunset
  time before shipping.
- **Possible Starlink train sightings** (Settings → Cards → "Show
  possible Starlink train sightings", off by default) — when a
  Starlink launch batch is currently tracked by
  [CelesTrak](https://celestrak.org)'s supplemental-elements feed, its
  predicted visible-only passes show in a labeled sub-section of this
  card. Explicitly marked **best-effort** — unlike every other
  integration in this app, finding "the current launch batch" means
  scraping a CelesTrak page (there's no documented API for that
  specific lookup), and the tracked satellite count can be incomplete
  in the hours right after a launch, before the full ~20-28 satellites
  get their own individually catalogued orbits. If nothing's currently
  tracked, or nothing's predicted visible, the section either stays
  hidden or says so plainly rather than showing an error.
- **Pass alerts** — get a Notifications alert (and optionally a phone
  push) before a good pass. See "Satellite passes" under "Notifications
  card".

## Flights Overhead card
![Flights Overhead card](images/flights-card.png)

Optional dashboard card (Settings → Cards → "Show Flights Overhead
card", off by default) — live nearby aircraft on a small radar scope +
list, from [OpenSky Network](https://opensky-network.org)'s free,
anonymous, no-signup feed. Needs a **station grid square** set (Settings
→ Cards, same field Band Activity/Satellites use) — without one, the
card shows a prompt instead of aircraft.

- **Radar scope + list** — aircraft plot on the scope by real bearing
  and distance from your station, heading-oriented plane glyphs when a
  heading is known. The list beside it ranks nearest-first: callsign,
  distance/bearing/speed, altitude (feet below 18,000ft, flight level
  above), and a climb/level/descend indicator. Fixed ~25 mile radius,
  not currently configurable.
- **Click a callsign** to open a detail drawer with the full live
  picture — position, vertical rate, squawk, aircraft type/registration/
  manufacturer/owner, and (when known) the callsign's usual route with
  the airline name, plus a link out to FlightAware for that flight's
  full track and history. OpenSky's own live feed doesn't carry
  aircraft type or route — those two fields come from a second,
  on-demand lookup against [adsbdb.com](https://www.adsbdb.com) (a
  free, keyless API), fetched only when you actually open a flight's
  drawer, not for the whole list on every poll. The route shown is
  "this callsign's usual route," not a live flight-plan lookup for
  this exact flight — labeled as such rather than overclaiming
  precision. GA/private aircraft with no commercial route on file say
  so plainly instead of showing nothing.
- Anonymous OpenSky access has a modest daily rate limit, so this card
  refreshes every 5 minutes server-side, shared across every browser
  tab viewing the dashboard.

## Recent Contacts card
![Recent Contacts card](images/recent-contacts-card.png)

Optional dashboard card (Settings → Cards → "Show Recent Contacts card",
off by default) — a newest-first list of your logged QSOs, drawing on
the same `qsos.json` the Live map's QSO layer already plots (ADIF bulk
import and/or live WSJT-X logging — see the Live map section below).
No separate data source or configuration; this is just a different view
onto QSOs already being tracked.

Each row shows: a country flag (when known), callsign, the other
operator's name (when known), city/state, band and mode, frequency,
signal report (RST sent/received), distance worked, grid square, and how
long ago it was logged. Name/RST/distance and flag/city/state/country
all degrade gracefully when the source data isn't there — an older
logging app or a plain FT8 exchange with no free-text name won't have
all of these, and the row just omits whatever's missing rather than
showing a placeholder. The flag comes from QRZ's own `country` field (if
a QRZ subscription is configured) or the ADIF log's own `COUNTRY` field
— **not** a guessed callsign-prefix DXCC lookup, so a contact with
neither source just shows no flag rather than a potentially wrong one.
Distance uses the same miles/km preference as the Weather card
(Settings → Weather → "Temperature in °F").

Click a row (not the callsign, which still opens QRZ/RadioID directly)
to slide out the full detail: a small live map centered on the contact
(with a line back to your station's QTH when known), band/mode/
frequency/RST/grid/distance/location, and a "View on full map" button
for exploring further on the actual Live map.

If **QRZ Logbook sync** is configured (see Integrations), contacts also
in your QRZ logbook are folded into this list, and a green **✓ QRZ**
badge marks the ones QRZ has confirmed — the detail drawer shows the
confirmation date.

## Hotspot Status card
![Hotspot Status card](images/hotspot-status-card.png)

Optional dashboard card (Settings → Cards → "Show Hotspot Status card",
off by default) — a compact, one-card-width list showing every hotspot
in your fleet, two lines each: a status dot, name, type badge (WPSD/
ASL3/openSPOT4), and current activity on top; digital-voice mode chips
(or an ASL-specific linked-node/DVSwitch summary) and a temperature/
uptime/update readout below. It's deliberately fleet-wide regardless of
which dashboard tab a hotspot lives on (see "Second dashboard tab"
below) — the whole point is one glance at everything, even if some of
those hotspots are actually parked on your second tab. Clicking a row
opens that hotspot's own settings/detail drawer, same as its full-size
card.

A **⚙ button** on the card opens its own drawer for customizing this
card's list specifically — check a hotspot off to hide it from just this
card (its full-size card elsewhere on the dashboard is unaffected), or
use the ▲/▼ buttons to reorder rows within the list. This is entirely
separate from the main dashboard's own hotspot order/visibility.

## QSO Stats card
![QSO Stats card](images/qso-stats-card.png)

Optional dashboard card (Settings → Cards → "Show QSO Stats card", off
by default) — a quick summary over the same logged QSOs Recent Contacts
shows: total contacts, unique countries worked, unique grid squares
worked (at 4-character Maidenhead precision — e.g. "FN42" — the
standard grid-square-award granularity, not the finer 6-character
precision some logs store), unique bands worked, and a per-band mode
breakdown — every band you've worked, ranked by contact count, each with
its own mode split underneath (e.g. "20m — 484 total" then "FT8 411 ·
SSB 46 · CW 27"). Scrolls if you've worked more bands than fit at once,
so nothing's hidden. Below that, a 14-day sparkline of logging activity
with today's bar highlighted. Pure client-side aggregation, no new data
source or backend query.

## Top 5 Activity card
![Top 5 Activity card](images/top-activity-card.png)

Optional dashboard card (Settings → Cards → "Show Top 5 Activity card",
off by default) — ranks **your own fleet's** most active callsigns (who
transmitted) over the last 24 hours, as a simple bar-ranked list, each
linking to QRZ (or RadioID.net if QRZ isn't configured) same as the
Recent Contacts card. WPSD entries also show the talkgroup that callsign
was most recently heard on (e.g. "TG 3172"); AllStarLink has no separate
concept here, since the linked node is already baked into the callsign
itself. Needs "Show hotspot activity card" enabled too — it reads the same
activity log that card's chart is built from, just a different aggregate
query (ranked totals instead of a time series).

This is deliberately scoped to your own fleet, not a network-wide "what's
busy right now" feed — Brandmeister/TGIF/AllStarLink/YSF were each
investigated for a clean, free, REST-pollable "busiest talkgroups
network-wide" endpoint and none had one (Brandmeister and TGIF's
real-time activity both live behind a persistent Socket.IO connection
rather than a periodic poll — see the Notifications card's Brandmeister
favorite alerts above for the one place this dashboard *does* use a
Brandmeister live connection, for a different, narrower purpose).

## Spots card
![Spots card](images/pota-card.png)

Optional dashboard card (Settings → Cards → "Show Spots card", off by
default) — despite the setting name, it's grown into a general **Spots**
card merging four feeds: **POTA**, **SOTA**, and two opt-in live
firehoses, **RBN** (Reverse Beacon Network CW/RTTY skimmer spots) and
**DX cluster** (human-spotted CW/SSB/digital from a classic packet
cluster). It's a **fixed-size card** — a
one-line stat glance, filter chips, then a ranked spot list at a fixed
height that scrolls — so it sits level with your other cards no matter
what.

The **☰ Browse** button opens a drawer with a **Spots** tab (every spot
from all four feeds, with search across callsign, reference and park/summit
name, plus source, mode and sort filters that don't disturb the card's own
list) and a **POTA Stats** tab (your hunter stats and recent hunts).

**POTA** spots come from the same live `api.pota.app/spot/activator`
feed the Live map's "POTA spots" overlay uses, but **ranked** rather
than newest-first: "Smart rank" (the default) surfaces parks that are
new to you, freshly spotted, close to you, and early in the activation
(a low QSO count means you'll get through and the activator still needs
contacts). Other views: **New parks only**, **Nearest**, **Freshest**,
or by mode (CW / SSB / FT8·FT4). A **🚩 NEW** tag marks parks you
haven't worked — checked against the POTA references in your logged
QSOs (ADIF imports keep `POTA_REF` / `SIG_INFO`) plus your recent POTA
hunts.

**SOTA** spots share the same list and the same sort/filter controls,
each with real distance/bearing from your station (SOTA's own feed
carries no coordinates at all, so the app resolves each summit's
position separately — same as the Live map's "SOTA spots" overlay).

**RBN** and **DX cluster** are a different kind of feed entirely — live
worldwide firehoses (RBN alone runs several spots *per second*), so both
are **off by default** even once configured, each toggled per-view with
its own filter chip. Turning either on swaps the sort dropdown for a
**band filter** and caps the list to the most recent spots after
deduping (the same call heard by several skimmers/spotters in one
pileup collapses to a single row). **RBN** is fully automated (CW/RTTY
skimmers only, no phone) — set it up under Settings → Integrations →
Reverse Beacon Network, a single free public feed, no account needed.
**DX cluster** connects to a real human-run packet cluster (DXSpider or
AR-Cluster) — since these are federated (not one canonical feed like
RBN), the host is a plain editable `host:port` field under Settings →
Integrations → DX Cluster, defaulting to a confirmed-active node but
changeable to any cluster you prefer. Because a DX cluster's spots come
from real operators, it's your best source of **phone/SSB** spots —
RBN's automated skimmers can't hear voice at all. Neither field's
callsign is a credential; it's only used to log in to the feed.

Every row (POTA, SOTA, RBN, or DX) shows the callsign (linked to QRZ, or
a program-appropriate profile page when QRZ isn't configured), a
reference/park/summit where applicable, frequency/band/mode, age, and
extra per-program detail (distance/bearing, QSO count, CW speed/SNR, or
a spotter's free-text comment).

The **⚙ Stats** button (or the glance line) opens a side drawer with
your POTA **hunter stats** — parks, QSOs, awards, endorsements — and
your recent hunts (SOTA/RBN have no equivalent hunter concept, so this
stays POTA-specific). That needs your callsign under Settings →
Integrations → Parks on the Air. It's a plain callsign, **not a login**:
every `api.pota.app` endpoint used here is public, no account or key.
Without a callsign the card still works — it just shows the spot list
without stats.

**Tap-to-tune:** with [Rig control](#rig-control-rigctld) configured,
every spot's frequency — POTA, SOTA, RBN, or DX cluster — becomes a button that
tunes your radio to it (and sets the mode, optionally). A pill in the
card header shows whether the rig server is reachable; when it isn't,
the frequency is plain text.

## HF Favorites card
![HF Favorites card](images/hf-favorites-card.png)

Optional dashboard card (Settings → Cards → "Show HF Favorites card",
off by default) — a **tap-to-tune memory bank** of common HF activity
frequencies, 80 m through 6 m, grouped by band. It's the same
fixed-size scrolling shape as the POTA card, and it uses the same
[Rig control](#rig-control-rigctld) path: click a frequency and your
radio jumps to it, sending the stored **mode** (USB / LSB / CW / data /
AM / FM) along with it.

It ships with a **curated ~20-entry default set** — one FT8 and one
phone frequency per band, plus FM simplex on 10 m / 6 m. On first run
that set is copied into `hf_favorites.json` as ordinary rows: **add your
own**, **edit any row in place** (frequency, label, mode), or delete
what you don't use. There's no "default vs custom" distinction after the
first run — a **Restore default set** button in the edit drawer just
re-adds any of the curated entries you've since deleted. SSTV, FT4, JS8,
PSK31, beacons, MSK144 and AM windows aren't in the defaults on purpose;
add the ones you want.

The card header shows the **live rig dial frequency** (from the same
reachability probe the pill uses), and whichever favorite you're
currently tuned to is highlighted **ON AIR**. A mode filter (all / FT8 &
data / phone / CW) sits in the card and remembers its last setting per
browser.

Needs "Rig control" configured under Settings → Integrations. Without a
reachable rig server the card still lists everything — the frequencies
are just plain text instead of buttons.

## Rig Panel card
![Rig Panel card](images/rig-panel-card.png)

Optional dashboard card (Settings → Cards → "Show Rig Panel card", off
by default) — a **read-only software front panel** for your radio, over
the same [Rig control](#rig-control-rigctld) connection.
When a wfweb host is set under Settings → Integrations, the card's title
is a link that opens wfweb's web UI in a new tab.

- **Frequency, mode, filter, VFO, split** (with the TX frequency when
  split's on)
- **S-meter** on receive
- On **transmit**: SWR, ALC, power (watts if the rig reports them,
  otherwise the power setting), and speech compression, as bars
- **PA (finals) temperature** with a short sparkline. Radios like the
  IC-7300 run hot at 100% duty (FT8, RTTY, JS8) — this answers "am I
  cooking the finals?" at a glance. `rigctld` reports the PA meter as a
  raw 0–100% of full scale; enter a 2-point °C calibration under
  Settings → Integrations if you know your rig's curve, otherwise it
  shows a percentage
- **Status pills** for ATU, noise blanker, noise reduction, auto-notch,
  compression, antenna — only the ones your rig actually reports
- **TX/RX** indicator with a keyed timer

Every field degrades on its own: a reading the rig or Hamlib build
doesn't expose just shows a dash. **How much you get, and how fast,
depends on the rigctld.** WFView's built-in RigCtld works but is a
lean re-implementation: its TX meters (SWR, forward power) are cached on
WFView's own slow cadence, so they lag a few seconds behind a key-up and
sit at a resting value until then; PA temperature it doesn't expose at
all (comes back as a flat 0, shown as "not reported"). A stock Hamlib
`rigctld` talking to the radio's CI-V port maps the full set and updates
promptly. The **⚙ drawer's "Raw readings"** section shows exactly what
your rigctld is answering for each field, so it's easy to see what's
real vs. defaulted vs. still settling.

Polling is split so it stays light on the CAT link (shared with your
logger and WSJT-X): the fast readings — frequency, mode, S-meter, PTT,
and the TX meters — refresh about once a second, while the slower ones —
PA temperature, ATU / NB / NR / notch / antenna — refresh every few
seconds. Raise `RIG_PANEL_POLL_SEC` if the radio ever feels busier with
the card on.

The **⚙ drawer** holds the **Operating Timeline**: every band and mode
the rig has sat on since the dashboard started ("20 m FT8 14:02–14:37 ·
40 m SSB 14:37–now"), built by watching the frequency change. It's
in-memory only — it starts fresh after a restart.

**PA-temperature alerts:** turn on "Rig PA-temperature alerts in
Notifications" (Settings → Cards) and the [Notifications card](#notifications-card)
gains a 7th source — one alert when the finals meter sits above your
threshold for a sustained spell, and one when it drops back. The
threshold (% of full scale) is under Settings → Integrations → Rig
control. This works whether or not the Rig Panel card itself is shown.

## QRZ Quick Log card
![QRZ Quick Log card](images/qrz-quick-log-card.png)

Optional dashboard card (Settings → Cards → "Show QRZ Quick Log card",
off by default) — a fast one-QSO logger that pre-fills itself from your
station's live state.

- **Frequency, band, mode, and power** come straight from the
  [Rig Panel](#rig-panel-card) connection (works even if that card
  itself is hidden — enabling this one is enough)
- **Callsign match**: your current dial frequency is cross-referenced
  against the [Spots card](#spots-card)'s already-merged POTA, SOTA,
  RBN, and DX cluster feeds. A match auto-fills the callsign — and for
  a POTA/SOTA match, the Comment field with the park/summit reference
  — with a cyan-tinted border showing it came from the match, not you.
  This is a **best-effort heuristic, not a precise identification**:
  FT8/FT4 share one fixed dial frequency for every simultaneous QSO on
  that channel, so a match there narrows things down to "someone active
  on this channel" rather than uniquely confirming who. CW/SSB/RTTY
  operators tune to QSO-specific frequencies, so a match there is a
  much stronger signal. Every auto-filled field stays fully editable —
  clear or overwrite anything before you submit
- **RST sent/received** — you type these; the placeholder switches
  between a 3-digit RST (phone/CW) and a dB-style digital report
  depending on the current mode
- **📤 Log to QRZ** submits the QSO via QRZ's Logbook API, then adds it
  to [Recent Contacts](#recent-contacts-card) immediately too — one
  click, one write path
- **✏ Manual** (header button, always available) switches to a fully
  manual entry form — optional Freq/Mode/Power fields, no rig reading,
  no spot matching — for logging a contact that never came from the rig
  or a spot at all (a phone contact, something worked earlier, a
  paper-log entry). Only the callsign is required. Toggle it off to
  return to whatever the rig is reporting right now

Needs [Rig control](#rig-control-rigctld) turned on AND a QRZ Logbook
API key (Settings → Integrations → "QRZ Logbook sync" — the same key
used for the read-only sync into Recent Contacts). Your own station
callsign for the log (ADIF's STATION_CALLSIGN) is set in that same
section.

## Big Ass Clock card
![Big Ass Clock card](images/big-clock-card.png)

Optional dashboard card (Settings → Cards → "Show Big Ass Clock card",
off by default) — a large clock, purely client-side (no backend module,
no network call — same as the static Band Plan card). Three selectable
styles via a dropdown in the card header:

- **Digital** — large tabular time + date. A 12/24-hour toggle in the
  card's own controls (UTC/Zulu is always forced 24-hour — the real
  ham radio/aviation convention).
- **Analog** — a proper clock face: 60 minute ticks with bolder hour
  marks, numerals, tapered hands with a counterweight tail, and a
  subtle gradient face/bezel. Two extra toggles appear alongside it:
  - **Square face** — swaps the round dial for a squared-off
    "instrument panel" case: ticks and the 12/3/6/9 numerals are traced
    directly on the case's own edges/corners (not a circle sitting
    inside a rounded square), with corner rivets and a recessed inner
    bezel line. When it's the only clock shown, the case stretches into
    a true rectangle to fill the card's actual width instead of staying
    a small fixed square — a second clock still shows two plain squares
    side by side.
  - **Show date** — a small recessed date window at 3 o'clock, watch-style,
    showing today's month + day. Works on both the round and square
    faces; the 3 o'clock numeral steps aside while it's on, the same way
    a real watch's index does next to its own date window.
- **TIX** — a dot-matrix "TIX clock" style display: each digit shown as
  a grid of lit dots, count = digit value. Tens digits get a smaller
  grid sized to what they actually need (hour tens only ever needs 0-1,
  minute/second tens only ever needs 0-5) rather than the full 9-dot
  grid units digits use. Always 12-hour, no second clock — kept
  deliberately simple/glanceable.
- **Second clock** — Digital and Analog can both show a second
  clock alongside the first, in any of several common timezones or
  UTC/Zulu. Digital's pair stacks vertically; Analog's sits side by
  side (two faces — round or square, matching whichever face is
  selected — read naturally next to each other).
- Style, format, face shape, date, and second-clock/timezone choices are
  all saved in the browser's **localStorage**, not settings.json —
  nothing here needs to sync across every device viewing the same
  dashboard.
- Same drag-and-drop **Card order** placement as every other extra card.

## Band Activity card
![Band Activity card](images/band-activity-card.png)

Optional dashboard card (Settings → Cards → "Show Band Activity card",
off by default, needs a **station grid square** set below the toggle) —
live WSPR beacon-spot activity within 500km of your station, for six
band groups (160m, 80-40m, 30-20m, 17-15m, 12-10m, 6m — the same
groupings HF Conditions uses). This is a fundamentally different kind of
data than HF Conditions: real observed spot counts from
[WSPR Live](https://wspr.live/), not a solar-index prediction.

- **24h sparkline per band group**, not a single snapshot number — a
  spot-count trend is far more informative than "N spots right now,"
  which swings with whatever happened to transmit in the last few
  minutes. Hover any sparkline for its peak value/hour.
- **Localized to your station** — set a Maidenhead grid square (e.g.
  `FN42`) in Settings → Cards; the dashboard converts it to lat/lon
  server-side and filters WSPR Live's data to receivers within 500km.
  Without a grid square set, the card shows an "unavailable" message
  instead of guessing a location.
- **Expect sparser data than HF Conditions** — localizing trades a
  smooth global curve for a spikier, more personally-relevant one. On a
  quiet band (160m and 6m especially) some hours may show a genuine
  zero rather than a small nonzero number — that's real data, not a
  rendering bug.
- **Higher spot counts mean more activity, not necessarily better
  conditions** — 20m/30m are consistently the busiest bands simply
  because they have the most WSPR stations running, independent of
  actual propagation quality.
- Cached ~30 minutes server-side (`wspr_activity.py`) — an hourly-
  bucketed chart doesn't need fresher data than that, and WSPR Live's
  free API is rate-limited (20 requests/minute, non-commercial use).
- Same drag-and-drop **Card order** placement as every other extra card.

## Hotspot Health card
![Hotspot Health card](images/hotspot-health-card.png)

Optional (Settings → Cards → "Show Hotspot Health card"). Uptime,
temperature, CPU and reboots for every hotspot, so a Pi that's slowly
overheating or a link that keeps dropping shows up before it becomes an
outage.

- **7-day strip** — one bar per hour: green online, red offline, grey for a
  portable hotspot that was away (away time never counts as downtime).
- **Uptime %**, the current temperature and a 24-hour temperature line.
  The line turns amber with "↑ N° vs last week" when a hotspot is running
  warmer than the week before.
- **Click a row** for its drawer: 7- or 30-day temperature and CPU charts
  with the warm threshold drawn in, and a list of outages, reboots and
  warm spells.
- **Every hotspot's own drawer** (gear icon) has a *Health · 7 days*
  section too, whether or not this card is on.
- **Running-warm alerts** go to the Notifications card's hotspot events
  and to Pocket Dash push. Set the threshold under Settings → Cards
  (default 70 °C; a Raspberry Pi starts slowing itself down at 80 °C).

![Hotspot Health card](images/hotspot-health-drawer.png)

No extra SSH: temperature, CPU and uptime already come back with every
poll, and one sample per hotspot is saved every 5 minutes in `health.db`
(kept 30 days). A reboot is spotted when a hotspot's uptime goes down,
which catches reboots too quick to ever show as offline. Temperatures
follow your weather unit (°F or °C). openSPOT4 has no SSH, so it gets the
online strip and, on battery units, board temperature only.

## My Signal card
![My Signal card](images/my-signal-card.png)

Optional (Settings → Cards → "Show My Signal card"). Where your own signal
is being heard right now, from [PSK Reporter](https://pskreporter.info),
using the PSK Reporter callsign under Settings → Integrations.

- **Mini map** — your station in amber, a line to every station that
  decoded you. Hover a dot for its callsign, distance, SNR and how long
  ago.
- **15m / 30m / 60m** switch in the card header — instant, no extra
  request.
- **Band rows** — farthest station, modes heard (FT8, FT4…), how many
  heard you and the best SNR. Tap a band to show only that band.
- **☰ drawer** — every report sorted by distance, and **Open on the Live
  map** (turns the map's PSK Reporter overlay on).

![My Signal card](images/my-signal-drawer.png)

PSK Reporter only covers digital modes, so the card says "Not heard in
the last 30 min" after a phone-only session. It rate-limits hard, so the
data refreshes every 10 minutes at most; the footer shows how old it is.
