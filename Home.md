# The simplified Reachy project.
The main goal of this project is to build a simplified version of the Reachy robot from https://www.pollen-robotics.com/reachy/ using only two motor for the plain and tilt movements of the neck and building only the head.

## The hardware part of things

The first step to make this project is to know how to make and edit 3D pieces in order to be able to modify the Reachy pieces provided by the Pollen community to fit our version of Reachy. The first part to make is a support to check if the chosen mottors fit in the head.


[[https://github.com/Alberto-D/Reachy-TFG/blob/main/Pieces/Motor_head_support.png|alt=octocat]]
[[https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/models/Soporte-servo.png|alt=octocat]]

To start the TFG I have to print Reachys head, first I use FreeCAD to cut a piece of the head in so it is no necessary to print the whole head just to test if the motors fit.


The file Head-back v3.stl appears in FreeCAD as a Mesh, so i made a Mesh in the form of a cube to later perform the boolean AND operation an the just  the part of the head that i need (the attachment of the motors).


Doing that the error "EXPORT-WARNING: Exported object may not be a valid 2-manifold and may need repair  freecad" appears, and after a while the solution that worked was to use the file head-back_head v3.step which FreeCAD detects as a Part and not a Mesh.