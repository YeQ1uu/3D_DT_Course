# Exercises – Answer Sheet

**Student name:** Yutong Zhang
**Date:** 16/12/2026

## Chosen track

- [x] Track A – no programming: the 5 initial exercises
- [ ] Track B – advanced (programming needed): cross-domain digital twin and sensor data integration
- [ ] Bonus: I completed both tracks

The five exercises used the University of Twente campus as a practice area. My final course project is based on my urban heat research in Soest. I plan to bring temperature data or research results together with urban spatial layers for visualisation. My research proposal identifies CesiumJS as the platform for the three-dimensional display.

**Project files:** [Download my files for exercises A1–A5 (ZIP, about 675 MB)](https://github.com/YeQ1uu/3D_DT_Course/releases/download/midterm-track-a-v1/Digital_Twins_Exercise.zip)

## Track A – no programming

### Exercise A1: Visualising existing data from AHN and 3DBAG

**Result**

![Exercise A1 result](figures/track-a/a1_result.png)

**Reflection**

**What did you do?**

I prepared the existing terrain and buildings for the campus scene. In TerreSculptor, I processed the AHN3 elevation data and resampled the heightmap to 2017 × 4033 pixels before exporting a 16-bit grayscale PNG. I also imported two 3DBAG LoD2.2 building tiles into Blender, combined the campus data and exported the buildings as an OBJ file with its MTL file. These outputs were used in the later exercises.

**What did you struggle with, and how did you solve it?**

Some parts of the software interface differed from the tutorial. I could not find the UE button shown in the instructions, so I used Modify → Resample and entered the required dimensions directly. Importing the building tiles also took more than one attempt. The first import created many separate objects, which made it difficult to manage the data. I repeated the import with the Split options disabled and checked the two tiles together before exporting them. I learned to check what an import setting actually changes rather than leaving every option at its default.

**How useful is it for your own digital twin? Will you use it in your final?**

For Soest, I can use what I learned about preparing existing spatial data and checking them after import. My proposal uses existing LoD2 buildings to provide the city context in CesiumJS. Working with the campus files gave me practice in checking coverage, orientation and the level of detail. I would apply these checks to the Soest data and examine how the temperature layers line up with the city geometry in the web display.

### Exercise A2: QGIS to Blender

**Result**

![Exercise A2 result](figures/track-a/a2_result.png)

**Reflection**

**What did you do?**

I drew the proposed building footprint and water-channel layout in QGIS, then brought the layers into Blender using BlenderGIS. I used the campus reference image to check their positions. In Blender, I worked with the inner and outer boundaries to create faces around the water opening. The result was a layout that I could develop into a 3D building in the next exercise.

**What did you struggle with, and how did you solve it?**

The coordinate settings caused the main problem during import. BlenderGIS was using a different coordinate system from the QGIS data. I checked the original setting and manually added Amersfoort / RD New (EPSG:28992) in the import window. Using the same coordinate system allowed me to place the building and water channel correctly relative to each other. Once this was working, I particularly enjoyed selecting the boundary edges and creating the faces. I could see the outline I had drawn in QGIS gradually becoming editable geometry.

**How useful is it for your own digital twin? Will you use it in your final?**

The coordinate problem is particularly relevant to the Soest project, where I want to show temperature information alongside urban spatial layers. A layer in the wrong position could make a temperature pattern appear to be associated with the wrong surroundings. I can use the import and alignment checks from this exercise when preparing that display. The final project will focus on integrating the research information, so I would not need to repeat the proposed building and water-channel design.

### Exercise A3: 3D building in Blender

**Result**

![Exercise A3 result](figures/track-a/a3_result.png)

**Reflection**

**What did you do?**

I developed the footprint from the previous exercise into a 3D building. I modelled the main building levels, a locally higher section, the courtyard, and an opening for the waterway at ground level. I then added windows, frames, an entrance and materials, and exported the building as an FBX file. Seeing the completed building from different angles was the most satisfying part of this exercise. The flat footprint had become something I could inspect as a whole.

**What did you struggle with, and how did you solve it?**

Making the opening for the waterway took the most time. From below, the faces looked similar, and I had trouble identifying which ones belonged to the opening. I checked the edges around the cut and used the Z value to confirm that the selected faces were at ground level. After moving them up by four metres, I rotated the model to inspect the passage from the side. Earlier, I had also needed to redo an extrusion after moving geometry unintentionally. Separating the extrusion from the movement along the Z axis made the operation easier to control.

**How useful is it for your own digital twin? Will you use it in your final?**

I used this building again in the Twinmotion exercise. For Soest, the modelling experience is more useful than the building itself. My proposal plans to use existing LoD2 buildings from the official NRW 3D Tiles service in CesiumJS. Understanding building geometry will help me inspect that city context and its alignment with the temperature layers. The exercise also showed me how much time detailed modelling takes. For the heat display, I would focus first on whether the available geometry shows the surroundings clearly.

### Exercise A4: Preparing and modelling the road network

**Result**

![Exercise A4 result](figures/track-a/a4_result.png)

**Reflection**

**What did you do?**

I prepared the campus road network and parking areas from OpenStreetMap data in QGIS. I selected the relevant features, clipped the data to the study area and buffered the road categories to create surfaces. I exported the road layers and parking layer as shapefiles, imported them into Blender, and gave the surfaces a thickness of 0.3 metres. I also worked on the surface normals and UV mapping before exporting the road model.

**What did you struggle with, and how did you solve it?**

Working with the QGIS attribute table was the most time-consuming part. There were many fields and road categories, and I often had to check which information was needed for a selection. Creating separate layers involved repeated filtering and checking. In Blender, I found that the extrusion had not affected all the intended objects: the parking area had thickness while some road objects were still flat. This was difficult to judge from above. Checking the Z dimensions helped me identify the problem and correct the remaining roads.

**How useful is it for your own digital twin? Will you use it in your final?**

I used the road layout in the Twinmotion campus exercise. The part that carries over to Soest is the preparation of spatial data: selecting the study area, organising attributes and checking layers before combining them with other information. Whether roads need to be modelled in 3D depends on how they would help someone read the temperature results. Next time, I would organise my QGIS selections more carefully and check each object's dimensions before adding materials.

### Exercise A5: Campus visualisation and video in Twinmotion

**Result**

![Exercise A5 result](figures/track-a/a5_result.png)

**Reflection**

**What did you do?**

I assembled the terrain, existing buildings, road network and my own building in Twinmotion. I applied materials, shaped the central water area and added trees, shrubs, a bench and a bicycle-lane marking. I created an animated bicycle path and a camera route that moves from the campus overview towards the building and waterway before rising back above the site. I exported the finished sequence as a one-minute MP4 at 1920 × 1080 pixels.

**What did you struggle with, and how did you solve it?**

Getting the imported parts to line up took considerable time. I checked their scale, orientation and position against the campus layout and corrected the alignment before adding details. I also needed an editable landscape to sculpt and paint the ground around the building. For the camera route, one end of the waterway was closed by a wall, so I adjusted the final movement to rise above it before pulling back. Previewing the route was necessary because an acceptable view at one keyframe did not guarantee a clear path between keyframes.

**How useful is it for your own digital twin? Will you use it in your final?**

The exercise made me think more carefully about what a viewer can understand from a 3D scene. In my Soest proposal, I plan to use CesiumJS to display and compare temperature information with the surrounding urban features. The experience of aligning imported layers and choosing clear viewpoints is useful for that work. The proposed web display includes time selection and layer comparison, so the dates, units and legends will also need careful checking. The Twinmotion video is the result of the campus exercise; CesiumJS is the planned platform for the Soest research display.
