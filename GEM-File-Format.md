# GEM File
GEM is the IES Geometry File format for importing geometry into IES. It is an IES native file format unlike gbXML which is agnostic across multiple software.

The GEM file is effectively a text file, and is structured in a very specific manner. The structure is outlined on this page.

## File Structure - single volumetric space
The following file structure could be copied into a text file (saved with a `.gem` format) and will import as a single box model into IES. This demonstrates the full GEM file.

```
LAYER
1
COLOUR
1
CATEGORY
1
TYPE
1
COLOURRGB
16711690
IES Office L04 ext
8 6
 2.537590 -1.411210 39.930000
 2.537590 -7.536209 39.930000
 6.587590 -7.536209 39.930000
 6.587590 -1.411210 39.930000
 2.537590 -7.536209 43.560000
 2.537590 -1.411210 43.560000
 6.587590 -1.411210 43.560000
 6.587590 -7.536209 43.560000
4 4 7 8 3
0
4 1 6 7 4
0
4 2 5 6 1
0
4 3 8 5 2
1
4 0
 2.875000 0.150000
 3.875000 0.150000
 3.875000 2.850000
 2.875000 2.850000
4 7 6 5 8
0
4 2 1 4 3
0 
```

## Every space has generic information
```
LAYER
1
COLOUR
1
CATEGORY
1
TYPE
1
COLOURRGB
16711690
```
This information is generic but every space must have it to be a valid GEM file, even if the data is the same across both spaces.

## Space Definition
The space is defined by its name, and the coordinates which make up the panels that enclose it.

```
IES Office L04 ext
8 6
 2.537590 -1.411210 39.930000
 2.537590 -7.536209 39.930000
 6.587590 -7.536209 39.930000
 6.587590 -1.411210 39.930000
 2.537590 -7.536209 43.560000
 2.537590 -1.411210 43.560000
 6.587590 -1.411210 43.560000
 6.587590 -7.536209 43.560000
```
The first line is the space name, preceded by `IES ` at the start. The rest of the string defines the name of the space.

The second line is the number of vertices of the space, and how many panels (faces) the space is enclosed by. In this example, the space has **8** vertices comprised from **6** panels (faces).

The final part are the coordinates which are in 3D space, arranged as XYZ values respectively.

## Panel definition
Each space then defines the panels which make up the space. The number of panels listed should match the number provided in the previous step.

A panel is defined by 2 lines as a minimum.

```
4 4 7 8 3
0
```

The first number on the first line states how many coordinates are needed to draw the panel. The remaining numbers are references to the list of coordinates for the space. This example is saying, for the given panel, draw it using coordinates 4, 7, 8, and 3 from the space coordinates list. The order of these points is counter-clockwise when viewing from within the space (i.e. ensure the normal of the panel is pointing away from the space).

The second line displays the number of openings (windows, doors, holes) that the panel hosts. In this example, the panel hosts no openings, so the number is 0.

## Openings
If a panel does have openings, then the second line of the example above contains the number of openings hosted by the panel. See below as an example panel with an opening.

```
4 3 8 5 2
1
4 0
 2.875000 0.150000
 3.875000 0.150000
 3.875000 2.850000
 2.875000 2.850000
```

The first two lines are the definition of the panel (4 coordinates with the space list) followed by the statement of **1** opening.

The third line states how many coordinates make up the opening (**4**), and what type of opening it is.

| IES Opening Type  | Definition |
| ------------- | ------------- |
| 0 | Window |
| 1 | Door |
| 2 | Hole (air wall) |

The coordinates that follow are constructed in a new plane, given as XY coordinates. The origin (0,0) of the plane is currently understood to be the bottom right corner of the host panels bounding box.

The bottom right corner is found by being within the space, looking out through the panel.

The location of the corner point of the bounding box may differ depending on the opening shape (tilt, orientation, etc.), so care should be taken to identify the correct corner point to begin offsetting any openings against.

## Repeat
The structure explained above is repeated for every space you want to include in the GEM file. The example layout at the top of this page shows a single box model as one space for a GEM file. As a cheat sheet, see below an image also outlining this information.

![GEM file layout](https://user-images.githubusercontent.com/18049174/63165171-89831100-c022-11e9-8d60-324148388840.png)