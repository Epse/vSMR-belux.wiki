## Introduction

> This section copied from [the original wiki](https://github.com/pierr3/vSMR/wiki/RIMCAS)

RIMCAS stands for **R**unway **I**ncursion **M**onitoring and **C**ollision **A**voidance **S**ystem, is a tool that monitors runways for you and highlights aircraft that are potentially on a collision course.

RIMCAS will change conflicting aircraft tag colour to the colour defined in the [vSMR settings file](https://github.com/pierr3/vSMR/wiki/Editing-the-Plugin-Settings-%28.json-file%29) (or alternatively display the text "ALERT" with the defined colour depending on what settings are selected):

![RIMCAS Conflict (Stage 1)](https://w50.co.uk/images/vSMR/RIMCAS/v1.3.2/Stage%201.png)

To use RIMCAS:
* In the Alerts Menu **->** Conflict Alert ARR, select all the runways that should be monitored by RIMCAS for arrivals (meaning all arrival runways aircraft arrive on).
* In the Alerts Menu **->** Conflict Alert DEP, select all the runways that should be monitored by RIMCAS for departures (all runways that aircraft depart on).

> These runways should normally be automatically set by your selections in the EuroScope Active airport/runway selector dialog.


When an aircraft approaches an arrival runway for landing, a small popup will appear like so:

<img width="154" height="120" alt="image" src="https://github.com/user-attachments/assets/b07a1405-08e7-48ef-a880-3352db5cea27" />

The numbers on the left represent the numbers of seconds until the aircraft touches down. If an aircraft is on the runway, and an arrival is 30 seconds or less from landing, the aircraft will be highlighted in the list.
The numbers of seconds displayed before landing can be changed by changing the `timer` and `timer_lvp` options in the [vSMR settings file](https://github.com/pierr3/vSMR/wiki/Editing-the-Plugin-Settings-%28.json-file%29).

## Runway useage

You may wish to have a runway in a different configuration than simply monitored or unmonitored.
For example, you may wish extra protections when a runway is temporarily obstructed due to a crossing or inspection.
Or, you may have a runway that occasionally runs double duty as a taxiway.

In these cases, you can select the runway in question under Alerts and "Runway closed" or "Runway taxiway" respectively.
Taxiway runways will be ignored by RIMCAS and have a transparent orange overlay.
Closed runways have a red overlay and alert upon infringement.