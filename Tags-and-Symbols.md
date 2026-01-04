This page will give an overview of the different radar returns, symbols, tags, colours and miscellaneous bits of text you may encounter when operating an vSMR AMS RDD scope.

## Radar targets

The yellow amorphous blobs are primary ground radar returns. Much like real life, they don't much look like a plane because the wings don't reflect horizontal radar very well. The size and shape of the blob largely correlates to vertical stabiliser height, and fuselarge length.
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

### Predicted Track Lines

vSMR always shows a track line for correlated radar returns.
This line shows how far the target will move in a specific number of seconds.
The default is 15 seconds and fairly close to IRL, but you may wish to change this via the menu,
under Target, Predicted Track Line.

There you will also find an option "Always".
With this toggled on, the line will always be drawn even for stationary targets,
so you can get an idea of where they are pointing.
This is not a realistic option,
but may be useful when determining orientation. You can also trigger this temporarily by using [Alt mode](#alt-mode)

Under the Target menu, you will also find Airborne Speed Vector, with similar length options and an "In Main View" toggle.
This determines the length of the speed vectors in the inset windows. If the toggle is on,
it will also be used for airborne aircraft in the main radar overview.
An aircraft is considered airborne for this purpose if it's elevation is more than 50ft above aerodrome elevation.
Note that this is _not_ the same logic the tags follow to switch to airborne display.

<figure>

<img width="1168" height="613" alt="Screenshot 2025-10-18 161419" src="https://github.com/user-attachments/assets/5c40eb06-c1e4-4048-9197-42d8c62db2c1" />
<figcaption>
Traffic on ELLX with the Always option enabled. Note the small lines from aircraft on stand like ANZ361,
and the bigger lines from moving aircraft.
</figcaption>
</figure>


## Tags

### Back-up Tags

Back-up TAGs only show up when belux easy mode is enabled, and provide a way to reference callsigns for uncorrelated callsigns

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


## ALT mode

ALT mode can be triggered by holding ALT (doh). 
This makes all TAGs behave as if fully correlated, aka. they show in full for all targets, ignoring filters.

You may change they keycode used to trigger ALT mode using the command `.smr alt-mode <keycode>`.
This value is stored in the ASR, all values from [this table](https://learn.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes) are acceptable.
Do note that this table specifies _hexadecimal_ values, whereas the command requires _decimal_.
As an example, `0x12` refers to ALT and should be entered as `18`.

## Context Menu

As of v1.12.0, right clicking a radar target no longer spins the label (why was that a feature??).
Instead, a context menu opens, currently featuring three actions.
Drop and Acquire work as more easily accessible versions of the menu bar actions,
except they also show whether they already active by appearing as XDrop or XAcquire and toggling said state.
The Land / XLand button toggles the landing clearance state already described above,
so that it can be changed outside of TopSky or the strip.

The context menu is closed by clicking on empty space or changing the ASEL aircraft.