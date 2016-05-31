
**Workflow with OpenMapKit**
==========================

Summary of the process:

1.	Install ODK Collect and OpenMapKit on the tablet
2.	Configure ODK Collect (account ONA or account on local ODK server) and download forms from the server
3.	Download OSM data and load them on the device
4.	Download Tiles (mbtiles) and load them on the device
5.	Start surveying on the field: fill in the relevant forms based on the object type (buildings, roads, poi)
6.	Send filled forms to server
7.	Once at office, get the submitted data from the server, open them with JOSM and finish editing.
8.	Get data from the server, edit with JOSM and commit to OpenStreetMap


## OpenMapKit
[OpenMapKit](http://openmapkit.org/) est une application mobile sur Android qu’est utilisé pour recueillir les objets et les attributs dans le champ et les ajouter à OpenStreetMap.

Il est conçu pour être utilisé avec OpenDataKit (ODK).


## 1. Installer ODK Collect et OpenMapKit sur le tablet
Installer la dernière version de ODK Collect et de OpenMapKit sur l’appareil mobile Android. 
Il est possible d'installer ces applications directement à partir de Google Play Store.

## 2. Configurer ODK Collect
Une fois que les deux applications ont été installèes, is est possible de pèrocéder: il faut configurer ODK Collect afin qu’il puisse se connecter au serveur pour telecharger les Survey Forms.

Il y a deux facons de utiliser le serveur :

1.	Utiliser le service gratuit [ONA](https://ona.io/home/)
ONA est une entreprise sociale qui offre un service en ligne pour la gestion du type de donneé utilisé par ODK Connect. On doit se inscrire sur le site et obtenir un nom d’utilizateur et un mot de pass.

2. Utiliser OpenMapKit Server ([OMK](https://github.com/AmericanRedCross/OpenMapKitServer))
OMK Server est le composant serveur de OpenMapKit qui permet de gerer la collecte et l’agregation des donnees d’une manière similaire à ONA.

Quel que soit le type du serveur utilisé, il faut configurer ODK Collect avec l’URL correcte.
Sur votre appareil mobile, ouvriez l’application ODK Collect et dans la configuration generale (dans la section de la plateforme), definir l’URL du serveur et le nom / mot de passe.

Pour example:
 
*	URL http://192.168.10.28:3210 (OpenMapKit Server)

*	URL https://odk.ona.io

On the main ODK Collect menu go to Get Blank Form to download your completed forms from the OMK Form Server.

## 3. Telecharger le donnees OSM e les copier sur l'appareil mobile.

Il faut telecharger le donness OSM. Un fichier OSM est un type de fichier XML que contient les donnees OpenStreetMap.

Pour le telecharger, on peut utilizer des procedures differentes, pour example:

1. Utilizer JOSM pour telecharger la partie specifique du territoire dans laquelle on veut faire la collecte des donnees, la saufguarder come fichier OSM e la copier sur le tablet.

2. Utilizer le service Overpass API. 
Overpass API est une API de seule lecture qui sert pour selectioner et telecharger des parties personnalisées des données OSM a partir de la base de donnees OpenStreetMap . Il se comporte comme une base de données sur le Web : le client envoie une requête à l'API et récupère l'ensemble de données correspondant à la requête.

Il faut utilizer requête (queries) specifiques, en fonction de le type de collecte que on veut faire (pour example, seulement batiments, rues, points, etc).

Il est important que le fichier OSM que on met sur le tablet est à jour, de sorte que vous voyez la dernier version du donneés.

Il faut copier le fichier OSM sur le tablet a l’interieur de le dossier ```/openmapkit/osm```. Le dossier ```/openmapkit ```devrait exister parce que vous avez installé l’application OpenMapKit.

Si vous avez un câble USB pour connecter votre appareil mobile Android à un ordinateur, il peut être utilisé pour transférer des fichiers d’imageries aériennes et utiliser un fond cartographique.

Examples de requetes OverPass API:

* OSM Data from the Overpass API, American Red Cross ([link](https://github.com/americanredcross/openmapkitandroid/wiki/OSM%20Data%20from%20the%20Overpass%20API))

* OSM Data Piura, Peru Guide ([link](https://gist.github.com/d3netxer/9873d33c28ec10739384))

* Example with buildings and highways:

`(`

   `// get all buildings`

   `way[building]({{bbox}});`

   `// get all roads`

   `way[highway]({{bbox}});`

`);`

`out meta;`

`\>;`

`out meta qt;`


## 4. Telecharger le tiles et les copier sur le tablet

Copy Satellite Imagery and OSM tiles to your phone as basemaps, inside of the ```openmapkit/mbtiles``` folder. 
These tiles serve as the map background you see on your mobile device, having an up to date map background on your mobile device makes it easier to identify existing mapping features when you are out in the field.

Different options:

1. Create own MBtiles Basemapfile, for instance using ```tl``` ([link](https://github.com/AmericanRedCross/OpenMapKitAndroid/wiki/Creating-Your-Own-MBTiles-Basemap-File))
2. ( ? Use TileMill?? )

## 5. Completer le Forms (Field collection workflow)

* On the main ODK Collect menu go to Fill Blank Form and select the form you want to use depending on the type of feature you want to collect or modify (building, road, or point of interest).

* Fill out the form (see examples). You continue filling out the form by swiping to the right (swiping forward). Part of this process is launching OpenMapKit from the form. In OpenMapKit you will either click on an existing feature or drop a new pin. You will then be able to edit any of the tags for the feature type.

* When you are done with the tagging in OpenMapKit you will confirm and save the tag edits to ODK Collect and it will take you back to finalizing and saving the form in ODK Collect.

Repeat this process for each object you collect or modify in the field.

## 6. Send the data to the server
After field collection you need to submit your forms back into the server one you have an active internet connection.

## 7. Get data from the server, edit with JOSM and commit to OpenStreetMap
After your forms are in the server, you can download them onto your computer.

* If the account is on Ona, then for each type of form download a zip folder of media attachments.
* If the server is OpenMapkitServer, connect to the shared folder and copy the data

In any case, open JOSM Editor and load the OSM files. Now you can evaluate the features you collected from the field, verify/validate them and commit them to OpenStreetMap. In case of conflicts, features need to be merged.

For more information about [JOSM](https://josm.openstreetmap.de/) usage, check [LearnOSM](http://learnosm.org/fr/josm/start-josm/)  website.


### References
[1] American Red Cross: Piura, Peru [Guide](https://github.com/AmericanRedCross/OpenMapKitAndroid/wiki/Piura,-Peru-Guide)

[2] OpenMapKit.org [walkthrough:](http://openmapkit.org/docs_walkthrough.html)

[3] American Red Cross - [Creating own mbtiles basemap:]
(https://github.com/AmericanRedCross/OpenMapKitAndroid/wiki/Creating-Your-Own-MBTiles-Basemap-File)