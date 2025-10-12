As this is a fork of Pierre's original vSMR system, most of the [original wiki](https://github.com/pierr3/vSMR/wiki) still very much applies.

# Major changes
## Belux Pro Mode
Hides tags when not squawking mode C

## CPDLC
- DCL requests without a flightplan now auto-reject
- Logon requests are now auto-rejected with a well-formatted message
- Hoppie connection now actually works
- Connection or logon errors are reported back to the user

## Clearance arrows
As the IRL system, we draw an upwards arrow after the callsign when cleared for takeoff and a downwards arrow when cleared to land.
The takeoff clearance is assumed when the DEPA ground status is set.
Landing clearance is set whenever the TopSky "Freq" or "Mark" is set,
or using the Land button in the PRS right click menu in the main radar view, or inset window.

Lineup clearance is at this time not implemented due to lack of symbol
and lack of consistent method of communicating this clearance.