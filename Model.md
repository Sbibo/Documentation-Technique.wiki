### Model
![model1](https://user-images.githubusercontent.com/51446215/59161764-fa6bf100-8ae6-11e9-8d7c-54c4833f1114.png)

Methods
***
* create((title), (callback))
Crée un nouveau model de todo.

Paramètres :


> **Nom**: _title_  |   **Type** : _string_  |**Description**  : _Le contenu du todo._

> **Nom**: _callback_  |   **Type** : _fonction_  |**Description**  : _Fonction de rappel appelé après la création du modèle._


![model2](https://user-images.githubusercontent.com/51446215/59161809-6ea69480-8ae7-11e9-9104-78a510b7e6ab.png)

Methods
***
* read((query), (callback))

Permet de trouver et de renvoyer un model en mémoire, en utilisant une chaîne de caractère un numéro ou un objet.Si aucune requête n'est faite il vas retourner tout le contenu.

Paramètres :

> **Nom**: _query_  |   **Type** : _string | number | object  _  |**Description**  : _La requête pour faire correspondre les model._

> **Nom**: _callback_  |   **Type** : _fonction_  |**Description**  : _Fonction de rappel appelé après avoir trouver le  model._


* update((id), (data), (callback))

Permet de mettre à jour un model en lui attribuant un ID, des données et une fonction de rappellorsque la mise à jour est terminée. 

Paramètres :

> **Nom**: _id_  |   **Type** : _number_  |**Description**  : _L' ID du model à mettre à jour._

> **Nom**: _data_  |   **Type** : _object_  |**Description**  : _Les données à mettre à jour et leurs nouvelles valeurs._

> **Nom**: _callback_  |   **Type** : _fonction_  |**Description**  : _La fonction de rappel appelée lorsque la mise à jour est terminée._

* remove((id), (callback))

Supprime un model du stockage spécifique grâce à son id. 

Paramètres :

> **Nom**: _id_  |   **Type** : _number_  |**Description**  : _L' ID du model à supprimer._

> **Nom**: _callback_  |   **Type** : _function_  |**Description**  : _La fonction de rappel appelée lorsque le model est supprimé._


![model3](https://user-images.githubusercontent.com/51446215/59161873-18862100-8ae8-11e9-81dd-260da1829a8c.png)

Methods
***
* removeAll((callback))

Supprime toutes les données du stockage.

Paramètres :

> **Nom**: _callback_  |   **Type** : _function_  |**Description**  : _La fonction de rappel appelée lorsque le stockage est vidé_


* getCount()

Permet de renvoyer tous les todos.