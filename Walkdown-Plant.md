# Walkdown Plant

Walkdown Plant is a walkable 3D combined-cycle plant for training: a plant you can walk through and operate, which
looks, sounds and behaves like a real one while everything underneath is reduced. It is a separate app from Walkdown,
made with Godot, for Android, Windows and Linux. The plant is generic and invented: it is not a copy of any real plant,
and no real plant's data, drawings or procedures go into it.

- **Get it:** the releases tagged `plant-v…` on the [releases page](https://github.com/5wHN28Dg/kks-explorer/releases)
  (an APK, an MSIX for Windows and a Flatpak). How they are made: [[Releasing]].
- **Build and test it:** `apps/plant3d/README.md` in the repository.
- **Where it started:** the requirements, [[3D plant]].

![The pressure transmitter in the Workshop, cut away](images/workshop/pressure_transmitter_cutaway.png)

## What it has (November 2026)

- **The first train**, walkable and operable: a gas turbine with its generator, its HRSG, the steam turbine and
  generator, a wet cooling tower with the condenser and circulating water pumps, the transformers, the pipe rack and the
  balance of plant. The control room's screens, alarms, procedures and tours, and the instructor's faults.
- **The water treatment plant** and its intake, walkable and operable, with its own procedures and faults.
- **The site and the camp:** the plant gate, the administration building, the road and the workers' camp, with rooms
  that load as you reach their doors.
- **Staff with roles and the full day:** operators, maintenance crews, chemists, supervisors, the HSE officer, drivers
  and guards follow their rosters through the day: shift changes at the gate, buses, meals and off-duty time in the
  camp. The trainee can take a role, and gets a debrief at the end.
- **Permits to work and isolations:** works need a permit, and the equipment is isolated and locked first; an
  isolated transmitter shows as such on the operator's screen.
- **Lifts and hoists:** a rack-and-pinion service lift on the HRSG's stair tower, which the staff ride too, and hoists
  for heavy parts, such as the HRSG's roof hoist, worked from their pendants.
- **Weather**, seen and heard: dust haze, sandstorms, rain and thunderstorms by season. See [[Weather]].
- **The Workshop:** one piece of equipment by itself, taken apart and put back step by step, run on its bench and seen
  inside (X-ray, cutaway, section), with faults to find. The pressure transmitter is done; the turbines come next. See
  [[Workshop]].
- **Hands-on work in the field:** at the condenser pressure transmitters the trainee takes tools from the I&C toolbox,
  works under the permit in a close-up work view (the cover, the terminals, the multimeter, the mA clamp and the HART
  communicator, each with its own screen), finds a hidden cause and puts it right. See
  [Hands-on work](#hands-on-work-the-transmitter-in-the-field) below.
- **Generated P&IDs** of the invented plant, with hot spots to the equipment.
- **Multiplayer on a LAN:** players join a session with a code or a QR code and see each other in the plant. Online
  sessions through the plant's own relay, and voice, are being built.
- **The realism programme**, in progress: the engine underneath now carries wear, the weather's effects and
  hands-on work with tools; next come the transmitter worked in the field, ageing equipment, condition monitoring,
  equipment manuals and more of the crafts.

The newest release can be behind this list: features merged after it are in the next one.

## Hands-on work: the transmitter in the field

Transmitter 2 of the condenser pressure reads low against its two partners. The cause is hidden: a drifted sensor
or a loose signal terminal. The technician takes the tools from the I&C toolbox in the maintenance workshop, has the
permit accepted at the transmitter, and opens the **work view**: the Workshop's model of the transmitter stands in
place of the plant's, and the trainee picks a tool and a part and acts on it. The wrong order or the wrong tool is
refused with the reason. The meters read what the model says: the multimeter at the test terminals, the clamp round
one wire (round the whole cable it reads 0), and the HART communicator's PV and loop current. Closing the job clears
the fault only when the fix matched the cause: a sensor trim for the drift, re-tightened terminals for the loose
terminal. An NPC technician given the job does the same steps and chooses its fix from what it read.

| The transmitter in the plant | The work view, cover on | Cover off, meters connected |
|---|---|---|
| ![plant](images/plant/hw2_plant.png) | ![cover on](images/plant/hw2_cover_on.png) | ![meters](images/plant/hw2_cover_off_meters.png) |

| A wrong tool refused | Closed up |
|---|---|
| ![refused](images/plant/hw2_refused.png) | ![closed](images/plant/hw2_closed.png) |

## How it is built

- One behaviour engine, deterministic, checked bit for bit against an independent Python reference. That is what
  lets saved runs, the instructor's faults and multiplayer agree on every device.
- The equipment is made by code from parameters (the parts kit), so the plant and the Workshop show the same part.
- Every change that alters what is drawn or run is measured on a mid-range phone (a Galaxy Note 9) against fixed
  frame-time rules before it ships.

The specifications are in the repository: `docs/PLANT3D.md` (the content format) and `docs/plant3d/` (the first
train, staff, water treatment, site, multiplayer, Workshop, realism, and the milestones with their state). The
decisions are in `docs/decisions/` (0041, 0054 and on).
