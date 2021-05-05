Explication du fichier data.json et le contenu des différentes sections : 

```
{
  "scenes": [
    {
      "id":  "NOM DE LA SCENE",
      "collectibles": [
        {
          "collectible_id": "ID DU COLLECTIBLE DANS LA LISTE PLUS BAS",
          "trigger": "SUR QUEL ELEMENT ON CLIQUE POUR DECLENCHER"
        }
      ],
      "scene": {
        "background": "COULEUR DE LA SKYBOX"
      },
      "camera": {
        "position": {
          "x": 0,
          "y": 0,
          "z": -20
        }
      },
      "orbit": {
        "center": {
          "x": 0,
          "y": 1,
          "z": 0
        },
        "minPolar": 0, // Angle Minimum Caméra
        "maxPolar": 1.65, // Angle Maximum Caméra
        "minDistance": 0.2, // Distance Minimum 
        "maxDistance": 100 // Distance maximum
      },
      "content": {
        "elements": [ // elements de la scène 
          {
            "type": "cube",
            "id": "pickup",
            "color": "#ff00ff",
            "options": {
              "scale": [1, 1, 1],
              "position": [3, 1, 3]
            }
          },
          {
            "type": "object_container",
            "id": "scene",
            "gltf": "appart", // nécessite d'être ajouté dans la section models 
            "options": {
              "scale": [1, 1, 1],
              "position": [0, 0, 0]
            }
          }
        ],
        "lights": [// lumière de la scène 
          {
            "type": "hemisphere",
            "coords": {
              "x": 0,
              "y": 10,
              "z": 0
            },
            "color": "#ffffff",
            "groundColor": "#000000",
            "intensity": 0.2
          },
          {
            "type": "directional",
            "coords": {
              "x": 5,
              "y": 2,
              "z": 8
            },
            "color": "#ffffff",
            "intensity": 0.8
          },
          {
            "type": "ambient",
            "color": "#ff00ff",
            "intensity": 0.2
          }
        ]
      }
    }
  ],
  "models": [ // un id & le path pour chaque model 
    {
      "id": "demoModel",
      "path": "/public/sceneries/demo/LittlestTokyo.glb"
    },
    {
      "id": "appart",
      "path": "/public/sceneries/demo/QuartierAffaire.glb"
    },
    {
      "id": "GridBottom",
      "path": "/public/sceneries/demo/GridBottom.glb"
    },
    {
      "id": "GridSolo",
      "path": "/public/sceneries/demo/GridSolo.glb"
    },
    {
      "id": "GridTop",
      "path": "/public/sceneries/demo/GridTop.glb"
    },
    {
      "id": "GridDouble",
      "path": "/public/sceneries/demo/GridDouble.glb"
    },
    {
      "id": "FleurA",
      "path": "/public/sceneries/demo/FleurA.glb"
    },
    {
      "id": "FleurB",
      "path": "/public/sceneries/demo/FleurB.glb"
    },
    {
      "id": "RaoheGate",
      "path": "/public/sceneries/demo/raoheGate.glb"
    }
  ],
  "collectibles": [
    { // chaque collecible a un id, un type (hint, pre_pickup, pickup) qui définit l'intéraction etc ; l'assets est l'image du carte ; text est un petit text descriptif et additional contient toutes les images, vidéos et textes additionels dans le carnet 
      "id": "tomate",
      "type": "hint",
      "name": "Tomate",
      "asset": "/public/tomate-classique_1.png",
      "text": "Les tomates c'est bon",
      "additional": [
        {
          "type": "text",
          "value": "xccyxcxy"
        }
      ]
    },
    {
      "id": "test",
      "type": "hint",
      "name": "Test",
      "asset": "/public/tomate-classique_1.png",
      "text": "Les tests c'est cool",
      "additional": []
    }
  ]
}
```