## Vidéo

Les fichiers vidéos sont stockés dans `/src/public/videos/` et en format Mp4. Pour pouvoir ensuite les utiliser avec l'AudioHandler dans le code en faisant des actions etc., il faut l'ajouter dans `video.json`

### video.json
* id :  identifiant pour pouvoir la jouer
* path: lien du fichier


### Exemples
```
{
 "id": "opening",
 "path": "/public/videos/loris.mp4"
},
```