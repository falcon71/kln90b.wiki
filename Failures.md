# Failures

> [!NOTE]  
> Failures are only available beginning version 2.3


The KLN 90B can fail the way a real unit does, so that you can practice what the Pilot's Guide expects of you: notice
the failure, read the message, and carry on with other means of navigation. Failures are opt-in. With the random rate
off (the default) and nothing failed, the unit behaves exactly as before.

**Failures act on the KLN only.** A failure never degrades the other GPS units of the aircraft, the sim's own GPS or a
Working Title GNS in a hot swap. For hardware failures that is the real behavior, because every unit has its own
antenna, receiver and wiring. The failures that come later in the series, GPS jamming and spoofing, would reach every
receiver of an aircraft in reality, so they are best practiced without a second GPS unit to cross-check with.
(Those later failures are not part of this release; this page lists what is.)

### What can fail

Interfaces of the unit. Each failure stops that interface the way a broken wire or a dead part would, and the unit
reports it with the message of Appendix B of the Pilot's Guide where there is one:

- the ARINC 429 output (the driven course pointer, roll steering, the digital cross track, and the nav data and the
  RMI bearing when they are routed there). It is always offered, whatever the routing: `ARINC 429 OUTPUT FAIL`
- the RS-232 output (the nav data when routed there): `RS-232 OUTPUT ERROR`
- the RMI output (only with `Output.RmiInterface` OBI and `Output.RmiInstalled` true): no message
- the OBS input (the unit can no longer read the course from the indicator): no message
- the RS-232 input, lost or garbled: `NO RS-232 DATA`, `RS-232 DATA ERROR`
- the ARINC 429 air data input: `ARINC 429 AIR DATA FAIL`
- the altitude input: `ALTITUDE FAIL`

A failure only applies to a part your aircraft has. The RS-232 failures, for example, exist only when a fuel computer,
RS-232 air data, a baro source or an RS-232 heading is configured in panel.xml (see
[panel.xml customization](panel.xml-customization)). The Self Test page shows a flashing `TEST FAIL` instead of
`ANNUN ON` while a failure that the real unit's self-test would find is active.

A failed output port sends nothing, so the equipment on that port loses its data: a GPS-coupled autopilot loses its
guidance, and with it a flight plan that other equipment read from the unit (see
[Accessing the Flight Plan](Accessing-the-Flight-Plan)).

### The FLR pages

The failure pages are fictional: the real unit has none. Open SET 10 and press ENT on `FAILURES`. The inner knob moves
between FLR 1, FLR 2 and FLR 3; the outer knob leaves them.

- **FLR 1**: `MTBF` is the mean time between random failures, from 1 to 999 hours (OFF is the default; 0 or CLR sets it
  to OFF). The unit fails one of its failable parts at random, on average once per MTBF of flight time (sim time, only
  while the unit is on). `SERVICE?` asks `CONFIRM?`; ENT again repairs everything and the status line shows `SERVICED`.
- **FLR 2**: the failures that are active. CLR on an entry asks `REPAIR    ?`; ENT repairs it, CLR cancels.
- **FLR 3**: the failures that can happen on this aircraft and are not active. ENT on an entry asks `FAIL      ?`;
  ENT again fails it at once, also with the MTBF off. CLR cancels.

Failures persist between flights, per aircraft, until you repair them.
