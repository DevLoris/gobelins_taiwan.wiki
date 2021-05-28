## Modèle

Les fichiers sont stockés dans `/src/public/sceneries/` et en format glb. Il faut l'ajouter dans `data.json`. Les fichiers doivent avoir été au préalable compressé via DracoLoader.

Les id doivent correspondre aux noms des instances meshes

### data.json
* id :  identifiant pour pouvoir le mettre dans une scène 
* path : lien du fichier


### Exemples
```
{
      "id": "appart",
      "path": "/public/sceneries/demo/QuartierAffaire.glb"
},
```