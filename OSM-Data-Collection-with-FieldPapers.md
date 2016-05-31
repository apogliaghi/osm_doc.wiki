**OSM Data Collection with FieldPapers: Workflow**
==================================================

Summary of the process:

 1. Go to FieldPapers.org website, make an atlas of the target area, download it and print it.
 2. Download and print Survey Forms
 3. Go on the field and start collecting features using FP and Survey Forms
 4. Once back at office, do data entry (draw data in JOSM ad add features)

Variant of the process: digitize features with JOSM before generating FieldPapers atlas map.


## 1. Print an atlas map with FieldPapers
FieldPapers enables mappers to print out a piece of paper that displays either an existing OSM map, satellite imagery or a combination of both. The idea is that the mappers take the Field Papers into the field, draw on them, write notes, and add features to the map.
Later the papers can be scanned back into computer and automcatically geo-referenced to their correct locations on the globe. It it then a simple process of digitizing the notes. Notes can be hand-drawn or inserted into a Survey Form (suggested).

Link to FieldPapers (fr): http://learnosm.org/fr/mobile-mapping/field-papers/
Link to FieldPapers (en): http://learnosm.org/en/mobile-mapping/field-papers/

## 2. Download and print Survey Forms
Before going out to the field, it is important to print a sufficient number of Survey Forms. The Survey Forms have been created at the beginning of the Mapping Project based of the Data Model that have been defined.

A Data Model is a detailed description of all the data you want to collect in your field survey: the feature you want to identify and the attributes of those features you want to collect.

A good survey form should be organized, simple and clear. 

The form  should be filled with surveyor's name, the date and identification number (ID) for the part of the target area they are mapping, an ID number for the Field Paper corresponding to the form and an ID number for the specific feature being mapped.

The remainder of the form should reflect all of the attributes being collected as part of your data model. In other words, for every attributes in the data model, the survey form should have a field to fill in. For attributes that can only have values within a certain range (for example from "poor" to "good"), it is a good idea to have checkboxes or multiple-choice options on the form.


## 2. Field survey

Take your Field Paper outside, and use it as a guide to walk and identify new places that are not on the map.
Draw lines for roads, shapes for buildings, and so forth. Write notes about each location directly on the map, or write numbers on the map that relate to numbers in your Survey Forms. Fill in the Survey Form for each collected feature and write notes and detailed information about each object.

When you are satisfied with your additions on the paper map, then you can add them digitally into OpenStreetMap.

## 4. Data Entry

Once back at office, it is necessary to load the collected data into JOSM and commit to OpenStreetMap.

1. Add data in JOSM
The easiest approach is to open JOSM and draw each of collected feature. For each feature, add the relevant OSM attributes based on the data you have added in your Survey Forms and on your additional notes.
This process is quite straightforward but not very efficient, as the objects need to be drawn on JOSM. The advantage is that it can be carried out even in situation with no or limited internet connectivity.

2. Georeference FieldPapers sheet and use them as background in JOSM
Another approach is to "load" the FieldPapers sheets into JOSM and use them as georeferenced basemap to help the feature drawing process.  

In this case it is necessary to scan your Field Papers into your computer. It is possible to use a scanner or to take a picture of the paper. Once you have a scanned file, upload it to fieldpapers.org website. When the data is uploaded, open it from JOSM. (Note: it is necessary to add the "Field Papers Plugin" to JOSM). Once it is loaded, the scanned FieldPaper sheet will be loaded as a background layer in JOSM and can be used as reference to draw the collected objets in JOSM.
This approach requires a worning internet connection and may be a bit slow depending on bandwidth and image size.

Once satisfied with the data, commit it on OpenStreetMap server.

Reference (en): http://learnosm.org/en/mobile-mapping/field-papers/

Reference (fr): http://learnosm.org/fr/mobile-mapping/field-papers/

## Variant of the process: digitize features before generating Field Papers atlas map

A variant of the approach is to draw features (buildings, roads, POIs, etc) with JOSM before printing the atlas and going to the field:

1. Draw features on JOSM
2. Commit them on OpenStreetMap (even if with few attributes or no attribute at all)
3. Use FieldPapers to generate / print an Atlas Map as explained before.

The advantage of this method is that when the surveyor goes to the field, the footprints of the features to be collected already exist on the map, so the mapper does not have to draw them manually on the paper and  digitize them later with JOSM. He can concentrate on the attributes, filling the Survey Forms and linking them with the features on the map.

### References
  [1]: [FieldPapers LearnOSM Guide](http://learnosm.org/fr/mobile-mapping/field-papers/)

  [2]: [FieldPapers website](http://fieldpapers.org/)

  [3]: Open Data for Resilience Initiative: Planning an Open Cities Mapping Project