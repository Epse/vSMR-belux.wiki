This page will give an overview of the different radar returns, symbols, tags, colours and miscellaneous bits of text you may encounter when operating an vSMR AMS RDD scope.

## Radar targets

The yellow plane-like shapes are primary ground radar returns
In real life, these would look more like amorphous blobs, but for the VATSIM environment we chose to maintain the orientation information.
If you hover over them, a selector symbol appears, allowing you to select that radar target and associated flight plan with a click.
Note [[TopSky-compatibility]] for those using TopSky.

Blue versions of these symbols are drawn behind aircraft, showing where they were and giving you a rough indication of speed.

<figure>

![Screenshot 2024-03-04 145631](https://github.com/Epse/vSMR-belux/assets/10013355/55d41156-e7be-4b44-9463-3391751b2016)

<figcaption>An RPS with selector symbol</figcaption>
</figure>

## Target Symbols

When the radar system is able to recognise a RPS (radar blob) as a plane, it will draw a symbol around it.
Squares are used for primary-only targets, circles are used for targets that have their transponder set to at least mode C.
Primary returns are only recognised from background returns when the target is moving with some speed and will be lost shortly after they stop.
The back-up tags will show up under roughly the same conditions as primary target acquisition, but more on that later.

Either of these can be manually acquired or released by using the Target menu in the top bar, respectively showing or hiding the associated tag regardless of correlation and transponder state.

<figure>

![Screenshot 2024-03-04 150150](https://github.com/Epse/vSMR-belux/assets/10013355/297f4e12-2dbb-441d-b860-1345f28e3df1)
<figcaption>A primary target symbol</figcaption>
</figure>

<figure>

![Screenshot 2024-03-04 150305](https://github.com/Epse/vSMR-belux/assets/10013355/5d47512a-440d-4ba3-bbc8-4bddb9274c39)
<figcaption>A larger aircraft showing a secondary (mode C) target symbol</figcaption>
</figure>

## Tags

### Back-up Tags

Somewhat unrealistically, but very useful for the VATSIM environment, are the back-up tags.
These appear roughly whenever a primary target is acquired (square symbol) and display only the callsign and any applicable RIMCAS errors (more on that later).
These are very useful for sending contactme's or walloping, whatever is appropriate.

If Belux Pro Mode is set to Easy Mode, these will show up for all targets that do not have mode C set as well.

<figure>

![Screenshot 2024-03-04 150637](https://github.com/Epse/vSMR-belux/assets/10013355/25404132-a16f-4316-905d-5eb2d8312bd9)
<figcaption>A back-up tag with stage one RIMCAS alert</figcaption>
</figure>

### Correlated Tags

Full correlated tags are highly configurable, for a full explanation of all the fields I must refer to local setups and plugin manuals.
However, here are some features that appear across all of them.

#### Tag background

The tag backgrounds correspond to assigned SIDs, except for airborne tags whose background is black.
The background is slighly brighter for the currently selected tag.

#### Borders

Tags can have three colours of border: yellow, orange or red.
A yellow border is drawn around the selected (ASEL) target or flightplan tag.
A red border is drawn when an error condition exists, currently this is only when the current squawk mismatches the assigned squawk.
If a tag with red border is selected, the border turns orange.

Airborne tags do not get borders, they get yellow text when selected and lack any error indications.

| Status | Example |
| -- | -- |
| ASEL | ![Screenshot 2024-03-04 151239](https://github.com/Epse/vSMR-belux/assets/10013355/79ce5711-ddbf-4086-a3a0-6f7e0278a7ee) |
| Error | ![Screenshot 2024-03-04 151254](https://github.com/Epse/vSMR-belux/assets/10013355/9489a7a7-8dc0-4346-a5a5-d039ee7f247b) |
| ASEL + Error | ![Screenshot 2024-03-04 151251](https://github.com/Epse/vSMR-belux/assets/10013355/8bfc0527-58c3-418d-b1ab-af3f69392fbc) |
| Airborne + ASEL | ![Screenshot 2024-03-04 151415](https://github.com/Epse/vSMR-belux/assets/10013355/4d72e726-da7b-44eb-9fca-bf3bf55e3351) |

#### Error Lines

Whenever an error border appears, an extra line will appear on the top of the tag, indicating what the error is in textual form.
In the case of a squawk mismatch, this will be `SSR/FPL` as in the Error example above.

If desired, these error lines can be disabled using the "Tag Error Lines" toggle under "Display" in the top menu bar.
This setting is stored per ASR.

#### Clearance indicators

One of three clearance indicators can be appended to the callsign: line-up, takeoff or landing.
Line-up clearance is not implemented at this time, as there is no standard method of communicating this clearance.

A takeoff clearance flag looks like an upwards arrow and is set whenever the ground status is set to `DEPA`.

The landing clearance consists of a downwards arrow and is set whenever either the TopSky "Mark" or "Freq" is enabled,
or when a K or R is found in flight strip field 7.

<figure>

![Screenshot 2024-03-04 151907](https://github.com/Epse/vSMR-belux/assets/10013355/884dabbb-959c-4064-9d2f-e5ff8d24d3b8)
<figcaption>A takeoff clearance indicator</figcaption>
</figure>

<figure>

![Screenshot 2024-03-04 152015](https://github.com/Epse/vSMR-belux/assets/10013355/fd566ff8-0b0a-40a8-9b1d-b2e465aec3ca)
<figcaption>A landing clearance, on a right-aligned tag</figcaption>
</figure>



## RIMCAS

RIMCAS will show stage one and stage two warnings in a line above the tag, matching the tag width.
Stage one alerts get orange, stage two gets red.
This does not trigger an error border.
The tag cannot be dragged by the RIMCAS text, even if the border expands to surround it.