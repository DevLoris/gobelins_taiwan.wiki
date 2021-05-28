## Audio

Les fichiers audio sont stockés dans `/src/public/audio/` et en format Mp3. Pour pouvoir ensuite les utiliser avec l'AudioHandler dans le code en faisant des actions etc., il faut l'ajouter dans `data.json`

### data.json
* id :  identifiant pour pouvoir le jouer
* url : lien du fichier
* params : contient un volume (number) ou un loop (boolean). Par défaut, volume a 1, et loop a false.


### Exemples
```
{
    "id": "pickup",
    "url": "/public/audio/Game Reward.mp3",
    "params": {}
},
```