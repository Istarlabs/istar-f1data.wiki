# The UDP telemetry of F1 2018

What the game sends, byte by byte, and what `istar-f1data` reads from it.

## Where it comes from

Codemasters documented the format in a forum post (*F1 2018 UDP Specification*); the post is gone from the
sources this was checked against, so the layout here comes from the community's code and was checked against it:

| Source | Used as |
|---|---|
| [jaydsteele/f1telemetry](https://github.com/jaydsteele/f1telemetry) (C++, MIT) | Documentation of the layout. Every struct and every field order here was read from its `include/`. No code is taken from it. |
| The packet sizes that other parsers print (motion 1341, lap data 841, telemetry 1085, status 1061) | Cross-check: every size below was also **added up from the fields**, and the tests build datagrams of exactly these sizes |

**Not yet checked against a real capture:** everything. The reference parser's README says it worked with the PS4
version; this library has never seen a datagram of the PC game. The first thing to do with F1 2018 running is to
capture a few seconds (`socat`/`nc -u -l 20777`) and parse them. Where a value below is assumed, it says so.

## Setting up the game

*Options > Settings > Telemetry Settings*: UDP Telemetry on, broadcast off, IP `127.0.0.1`, port `20777`, a send rate
(10 Hz is plenty; 60 Hz makes about 30 MB per lap), format 2018 (the later game versions of the series have a
different one: the header's `packetFormat` says which).

## The datagram

- **Little-endian, packed, no padding.** One packet per datagram.
- Every packet type has **one fixed size**; a datagram of another size is rejected whole (`ParseError::WrongSize`).
- All per-car arrays have **20 slots**, whatever the session holds. `PacketHeader::playerCarIndex` is the player's
  slot. The wheel arrays are in the order rear left, rear right, front left, front right.

### Header (21 bytes)

| Offset | Type | Field | |
|---|---|---|---|
| 0 | u16 | `packetFormat` | 2018 |
| 2 | u8 | `packetVersion` | version of this packet type, starts at 1 |
| 3 | u8 | `packetId` | 0 motion, 1 session, 2 lap data, 3 event, 4 participants, 5 car setups, 6 car telemetry, 7 car status |
| 4 | u64 | `sessionUid` | |
| 12 | f32 | `sessionTime` | seconds |
| 16 | u32 | `frameIdentifier` | |
| 20 | u8 | `playerCarIndex` | |

### Packet sizes

| Id | Packet | Body | Datagram |
|---|---|---|---|
| 0 | Motion | 20 × 60 + 120 | 1341 |
| 1 | Session | 126 | 147 |
| 2 | Lap data | 20 × 41 | 841 |
| 3 | Event | 4 | 25 |
| 4 | Participants | 1 + 20 × 53 | 1082 |
| 5 | Car setups | 20 × 41 | 841 |
| 6 | Car telemetry | 20 × 53 + 4 | 1085 |
| 7 | Car status | 20 × 52 | 1061 |

## 0 Motion

Per car (60 bytes): position x y z (3 × f32, metres), velocity x y z (3 × f32), forward direction x y z (3 × i16),
right direction x y z (3 × i16), g-force lateral, longitudinal, vertical (3 × f32), yaw, pitch, roll (3 × f32, radians).
The direction vectors are normalised and stored as 16-bit integers; dividing by 32767 gives the unit vector (assumed,
from the other game versions' documentation).

After the 20 cars, for the **player's car only** (120 bytes): suspension position, velocity, acceleration, wheel speed,
wheel slip (5 × 4 × f32), local velocity x y z, angular velocity x y z, angular acceleration x y z (9 × f32), front
wheels angle (f32, radians).

## 1 Session (body 126 bytes)

weather u8 · track temperature i8 · air temperature i8 · total laps u8 · track length u16 (m) · session type u8 ·
track id i8 · era u8 · session time left u16 (s) · session duration u16 (s) · pit speed limit u8 (km/h) · game paused
u8 · is spectating u8 · spectator car index u8 · SLI Pro support u8 · number of marshal zones u8 · 21 marshal zones
(f32 start as a fraction of the lap + i8 flag, 5 bytes each) · safety car status u8 · network game u8.

Values: weather 0 clear … 5 storm; session type 0 unknown, 1-3 practice, 4 short practice, 5-7 qualifying, 8 short
qualifying, 9 one-shot qualifying, 10 race, 11 race 2, 12 time trial; track id -1 unknown, 0-24 (`trackName()`: 21-24
are the short layouts); era 0 modern, 1 classic; safety car 0 none, 1 full, 2 virtual; flag -1 unknown, 0 none, 1 green,
2 blue, 3 yellow, 4 red. The reference parser indexes its track names with `trackId` directly, so -1 would be out of
bounds there; here it comes back as `Unknown (-1)`.

## 2 Lap data (41 bytes per car)

last lap time, current lap time, best lap time, sector 1 time, sector 2 time, lap distance, total distance, safety car
delta (8 × f32) · car position u8 · current lap number u8 · pit status u8 · sector u8 · current lap invalid u8 ·
penalties u8 (seconds) · grid position u8 · driver status u8 · result status u8.

Lap and total distance are negative until the start line is crossed. Pit status 0 none, 1 pitting, 2 in the pit area;
sector 0-2; driver status 0 in garage, 1 flying lap, 2 in lap, 3 out lap, 4 on track; result status 0 invalid,
1 inactive, 2 active, 3 finished, 4 disqualified, 5 not classified, 6 retired.

There is no sector 3 time in the packet: it follows from the last lap time minus the two sectors.

## 3 Event (body 4 bytes)

A four-character code. The documentation names two: `SSTA` (session started) and `SEND` (session ended). **Assumed**:
the reference parser keeps only the four bytes and lists no codes; these two are what the other game versions'
earlier documentation says for 2018. Anything else comes through as the four characters.

## 4 Participants (body 1 + 20 × 53)

Number of cars u8, then 20 slots of: AI controlled u8 (1 AI, 0 human) · driver id u8 · team id u8 · race number u8 ·
nationality u8 · name 48 bytes (UTF-8, zero-terminated, truncated with "…" if too long).

The reference parser reads only `numCars` slots. The datagram size says the packet always carries all 20, so this
library reads them all and `numCars` says which are real.

Driver ids (`driverName()`), team ids (`teamName()`, the classic cars from 10 on) and nationalities 1-87
(`nationalityName()`, 0 is none) are tables in the reference parser, copied into `names.cpp` with the gaps kept.

## 5 Car setups (41 bytes per car)

front wing u8 · rear wing u8 · on-throttle differential u8 (%) · off-throttle differential u8 (%) · front camber, rear
camber, front toe, rear toe (4 × f32) · front suspension, rear suspension, front anti-roll bar, rear anti-roll bar,
front ride height, rear ride height u8 each · brake pressure u8 (%) · brake bias u8 (%) · front tyre pressure, rear
tyre pressure (2 × f32, PSI) · ballast u8 · fuel load f32.

## 6 Car telemetry (53 bytes per car, then 4)

speed u16 (km/h) · throttle u8 (0-100) · steer i8 (-100 left to 100 right) · brake u8 · clutch u8 · gear i8 (1-8,
N 0, R -1) · engine rpm u16 · DRS u8 · rev lights u8 (%) · brake temperature 4 × u16 · tyre surface temperature
4 × u16 · tyre inner temperature 4 × u16 · engine temperature u16 · tyre pressure 4 × f32 (PSI).

After the cars: **button status u32**, bit flags of what is held on the player's controller or wheel. The reference
parser prints the number only; the bit table in `names.h` (`Button`, `heldButtons()`) is **assumed**: it is the
appendix of the game's documentation as it is remembered (cross/A 0x1, triangle/Y 0x2, circle/B 0x4, square/X 0x8,
D-pad left/right/up/down 0x10/0x20/0x40/0x80, options/menu 0x100, L1/LB 0x200, R1/RB 0x400, L2/LT 0x800, R2/RT 0x1000,
left/right stick click 0x2000/0x4000). Check it against a capture while pressing the buttons one by one.

## 7 Car status (52 bytes per car)

traction control u8 (0 off - 2 high) · anti-lock brakes u8 · fuel mix u8 (0 lean, 1 standard, 2 rich, 3 max) · front
brake bias u8 (%) · pit limiter u8 · fuel in tank f32 · fuel capacity f32 · max rpm u16 · idle rpm u16 · max gears u8 ·
DRS allowed u8 (0 no, 1 yes, the documentation says -1 for unknown: it arrives as 255) · tyre wear 4 × u8 (%) · tyre
compound u8 · tyre damage 4 × u8 (%) · front left wing, front right wing, rear wing, engine, gear box, exhaust damage
(6 × u8, %) · FIA flags i8 · ERS store energy f32 (J) · ERS deploy mode u8 (0 none, 1 low, 2 medium, 3 high, 4 overtake,
5 hotlap) · ERS harvested this lap by MGU-K f32 · by MGU-H f32 · ERS deployed this lap f32.

Tyre compound, modern: 0 hyper soft, 1 ultra soft, 2 super soft, 3 soft, 4 medium, 5 hard, 6 super hard, 7 inter,
8 wet; classic: 0-6 dry, 7-8 wet. The library reads the number and `tyreCompoundName()` uses the modern names.

## What the format does not hold

No car identity in the telemetry (the participants packet gives it), no track position as a track coordinate beyond
the world position, no sector 3 time, no tyre age or stint, no weather forecast, no damage events: those came with
the later versions of the series.
