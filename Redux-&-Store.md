## Récupérer 

Pour récupérer une donnée, y'a des sélecteurs (store_selector.ts). C'est un moyen de récupérer un morceau de la state de manière propre, filtrée, etc. 

Par exemple : selectStoreVersion(getState())


## Pousser 

Pour pousser une donnée dans le store, il y a des réducers (dans store.ts) ; pour les créer je vous mets des exemples dans le code (des setters ; etc.)

Pour mettre à jour le store depuis three.js par exemple : store.dispatch(incrementByAmount(10))


## Localisation

Pour voir tous les reducers et en ajouter, `src/store/store.ts`

Pour voir les modèles du store, merci de regarder les `src/store/states_interface_[...].ts`