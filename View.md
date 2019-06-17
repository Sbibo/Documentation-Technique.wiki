View
![view 1](https://user-images.githubusercontent.com/51446215/59266396-db38a500-8c47-11e9-8c6d-df8ff2b9c4b8.png)

new View()

Définit les valeurs par défaut du Template. 

Methods

***
* _removeItem((id))

Supprime le todo en fonction de l'identifiant

Paramètres :


> **Nom**: _id_  |   **Type** : _number_  |**Description**  : _L'identifiant de l'élement à supprimer._

* _clearCompletedButton((completedCount), (visible))

Permet de masquer les todo quand ils sont terminés.

Paramètres :


> **Nom**: _completedCount_  |   **Type** : _number_  |**Description**  : _Le nombre d’élément complété coché._

> **Nom**: _visible_  |   **Type** : _boolean_  |**Description**  : _L’élément vaut true si il est visible sinon il vaut false._


* _setFilter((currentPage))

La valeur de la page actuelle

Paramètres :


> **Nom**: _currentPage_  |   **Type** : _string_  |**Description**  : _Permet de connaître la valeur de la page actuelle elle peut valoir active,route..._




![view2](https://user-images.githubusercontent.com/51446215/59266763-bbee4780-8c48-11e9-8a55-d30e9cea02c6.png)

Methods

***
* _elementComplete((id), (completed))

Permet de savoir si l’élément est complété 

Paramètres :


> **Nom**: _id_  |   **Type** : _number_  |**Description**  : _L'identifiant de l’élément._

> **Nom**: _completed_  |   **Type** : _boolean_  |**Description**  : _Le statut de l'élement true ou false._

* _editItem((id), (title))

Permet l'édition d'un élément.

Paramètres :


> **Nom**: _id_  |   **Type** : _number_  |**Description**  : _L'identifiant de l’élément à éditer._

> **Nom**: _title_  |   **Type** : _string_  |**Description**  : _La modification de l’élément._


![view 3](https://user-images.githubusercontent.com/51446215/59266819-f0620380-8c48-11e9-98be-8be7f8e6a553.png)
Methods

***
* _editItemDone((id), (title))

Permet de remplacer l'ancien élément par le nouvel élément édité. 

Paramètres :


> **Nom**: _id_  |   **Type** : _number_  |**Description**  : _L'identifiant de l’élément qui à éditer._

> **Nom**: _title_  |   **Type** : _string_  |**Description**  : _La modification de l’élément._

![view4](https://user-images.githubusercontent.com/51446215/59267006-59e21200-8c49-11e9-8156-d0894f1fc78b.png)
Methods

***
* render((viewCmd), (parameter))

Retournes les élements dans le DOM

Paramètres :


> **Nom**: _viewCmd_  |   **Type** : _string_  |**Description**  : _La fonction active._

> **Nom**: _parameter_  |   **Type** : _object_  |**Description**  : _Les paramètres actifs._

![view5](https://user-images.githubusercontent.com/51446215/59267583-e93bf500-8c4a-11e9-8771-02c7e993ab6d.png)
Methods

***
* _itemId((element))
Permet d'ajouter un identifiant à l'élément.

Paramètres :


> **Nom**:  _element_  |   **Type** : _object_  |**Description**  : _L'élément actif._

* bindItemEditDone((handler))

EventListener sur la validation de l' édition d'un élément. 

Paramètres :


> **Nom**:  _handler_  |   **Type** : _function_  |**Description**  : _Une fonction de rappel exécuté sous certaines condition._

* _bindItemEditCancel((handler))

EventListener sur l' annulation de l' édition d'un élément. 


Paramètres :


> **Nom**:  _handler_  |   **Type** : _function_  |**Description**  : _Une fonction de rappel exécuté sous certaines condition._

![view 6](https://user-images.githubusercontent.com/51446215/59267754-420b8d80-8c4b-11e9-9469-7155bff1814f.png)

Methods

***
* bind((event), (handler))

Permet l’interaction entre les méthodes de Controller et les éléments de View.

Paramètres :


> **Nom**:  _event_  |   **Type** : _function_  |**Description**  : _L’événement actif._

> **Nom**:  _handler_  |   **Type** : _function_  |**Description**  : _Une fonction de rappel exécuté sous certaines condition._


