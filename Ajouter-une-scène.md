# Les bases d'une scène

Une scène est composée d'un multitude d'éléments, permettant son bon fonctionnement.  

## data.json
`src/data/data.json`

Chaque scène est définie dans le fichier data.json, permettant de dire le type de caméra.

Elle contient les éléments suivants : 

- **id** :  id technique, utilisé pour la sauvegarde, la localisation etc. Cet ID peut être aussi référencé dans les SCENES_VARS, pour qu'on puisse variabiliser le tout dans le code
- **name** : nom de la zone, utilisée sur la carte
- **ambient** : son d'ambience, que l'on entend sur la scène


### Collectibles

Sous objet collectibles, contenant les éléments relatifs à la zone.

- **collectible_id** : id du collectible (voir la page de wiki relatives au wiki)
- **trigger** : élément de la scène lié à ce collectible
- **focus** :  coordonnées et rotation de caméra sur l'élément focus

### Scene

Sous objet scene, contenant des petits éléments

- **background** : couleur de la skybox

### Caméra

Sous objet camera, content la position de la caméra

- **position (x,y,z)** : position de la caméra sur la scène 

### Orbit

Sous objet orbit, contenant les réglages d'orbit control

- **enabled** : si l'orbit control est activé ou non 
- **center** : la position du point autour duquel on tourne
- **minPolar** & **maxPolar** : intervalle pour la rotation
- **minDistance** & **maxDistance** : intervalle pour le "zoom"

### Content 

Sous objet content qui contient différents éléments de la scène sur sa construction graphique.

- **elements** : contient des elements (voir le fonctionnement des éléments)
- **lights** : contient les lumières 
- **effects** : effets graphiques

