### Fonction Controller


![controller](https://user-images.githubusercontent.com/51446215/59160643-53805880-8ad8-11e9-801b-6193abbf3e5a.png)

La fonction Controller permet l’interaction entre model et view

Paramètres :


> **Nom**: _Model_  |   **Type** : _Objet_  |**Description**  : _Instance model_

> **Nom**: _View_   |**Type** : _Objet_  | **Description**  : _Instance view_

 




![controller2](https://user-images.githubusercontent.com/51446215/59344974-78124580-8d0f-11e9-8e26-fddcdb0935b3.png)

Methods

***
* setView((locationHash))

Charge et initialise View. 

Paramètres :

> **Nom**: _locationHash_   |**Type** : _string_  | **Description**  : _Le hash de la page en cours, peut avoir les valeures : '' | 'active' | 'completed' ._


* showAll()

Affiche tous les éléments dans le todo-list. 


* showActive()

Retourne toutes les tâches en cours, ayant en paramètre completed: false. 


* showCompleted()


Retourne toutes les tâches terminées, ayant en paramètre completed: true. 


![controller3](https://user-images.githubusercontent.com/51446215/59345183-de976380-8d0f-11e9-927d-6858236e98a4.png)

Methods

***
* addItem((title))

Evénement à déclencher lorsque vous souhaitez ajouter un élément. Il suffit de passer dans l'objet événement et il va gérer l'insertion DOM et la sauvegarde du nouvel élément. 

Paramètres :

> **Nom**: _title_   |**Type** : _string_  | **Description**  : _Le contenu du todo._


* editItem((id))

Evénement à déclencher lorsque vous souhaitez éditer un élément

Paramètres :

> **Nom**: _id_   |**Type** : _number_  | **Description**  : _L'identifiant du todo._



![controller4](https://user-images.githubusercontent.com/51446215/59345782-2d91c880-8d11-11e9-8051-abcb22ae46f3.png)

Methods

***
*  editItemSave((id),(title))

 Confirme le mode d'édition d'élément.


Paramètres :

> **Nom**: _id_   |**Type** : _number_  | **Description**  : _L'identifiant du todo._

> **Nom**: _title_   |**Type** : _string_  | **Description**  : _Le contenue du todo._




*  editItemCancel((id))

 Annule le mode d'édition d'élément.

Paramètres :

> **Nom**: _id_   |**Type** : _number_  | **Description**  : _L'identifiant du todo._


![controller5](https://user-images.githubusercontent.com/51446215/59346151-f53eba00-8d11-11e9-9abb-26acebb6534f.png)
Methods

***
* removeItem((id))

 Supprime un élément de la liste.

Paramètres :

> **Nom**: _id_   |**Type** : _number_  | **Description**  : _L'identifiant du todo à supprimer._


* removeCompletedItems()

 Supprime tous les éléments terminés.

![controller6](https://user-images.githubusercontent.com/51446215/59346972-ce818300-8d13-11e9-970b-4e61a7b06104.png)
Methods

***
* toggleComplete((id), (checkbox), (silent))

 Met à jour l' affichage des éléments en fonction de leur statut.

Paramètres :

> **Nom**: _id_   |**Type** : _number_  | **Description**  : _L'identifiant du todo à supprimer._

> **Nom**: _checkbox_   |**Type** : _object_  | **Description**  : _La case à cocher pour validé le statut de l' élément.._


> **Nom**: _silent_   |**Type** : _boolean_  | **Description**  : _Empêche le double des élements._



* toggleAll((checkbox))

 Permet de basculer de l' activation à la  désactivation des cases.

Paramètres :

> **Nom**: _checkbox_   |**Type** : _object_  | **Description**  : _Les cases à cocher._

![controller7](https://user-images.githubusercontent.com/51446215/59347100-17d1d280-8d14-11e9-8e66-a4a9c4e824a4.png)

Methods

***
* _updateCount()

 Met à jour les éléments de la page qui changent en fonction du nombre restant de todos.

* _filter((force))

Permet le filtre des élements en fonction de la route active.

Paramètres :

> **Nom**: _force_   |**Type** : _boolean_  | **Description**  : _Filtres les élements._


![controller8](https://user-images.githubusercontent.com/51446215/59347226-5cf60480-8d14-11e9-98aa-3addfec41002.png)

Methods

***
_updateFilterState((currentPage))

Permet de mettre à jours les routes dans l'URL.

Paramètres :

> **Nom**: _currentPage_   |**Type** : _string_  | **Description**  : _Met à jour les routes de l'URL avec '' || active || completed._

