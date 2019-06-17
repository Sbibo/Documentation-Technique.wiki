### Helper
![helper1](https://user-images.githubusercontent.com/51446215/59160975-cd1a4580-8adc-11e9-98e1-e1090b28e606.png)
Methods

* qs()
Permet de récupérer les éléments par le sélecteur CSS. qs signifie "querySelector" est utilisé dans View.


* qsa()
Permet de récupérer les éléments par le sélecteur CSS. qsa signifie "querySelectorAll" Utiliser dans View.
* $on((target), (type), (callback), (useCapture))
Permet d'encapsuler l'addEventListener est utilisé. Utiliser dans App. 

Paramètres :

> **Nom**: _target_   |**Type** : _object_  | **Description**  : _La cible_

> **Nom**: _type_   |**Type** : _boolean_  | **Description**  : _Définit true ou false._

> **Nom**: _callback_   |**Type** : _function _  | **Description**  : _La fonction callback._

> **Nom**: _useCapture_   |**Type** : _object_  | **Description**  : _La fonction capturée._





* $delegate((target), (selector), (type), (handler))
Délègue un événement eventlistener à un parent.
Paramètres :

> **Nom**: _target_   |**Type** : _object_  | **Description**  : _La cible_

> **Nom**: _selector_   |**Type** : _function_  | **Description**  : _Vérifie qu'il y a un lien entre enfants et parents.._

> **Nom**: _type_   |**Type** : _boolean _  | **Description**  : _Le type d'event._

> **Nom**: _handler_   |**Type** : _function_  | **Description**  : _Fonction de rappel utilisé sous certaines conditions._



![helper](https://user-images.githubusercontent.com/51446215/59161040-9a248180-8add-11e9-8568-fce7195326db.png)

* $parent((element), (tagName))
Permet de trouver le parent de l'élément avec le nom de tag : $parent(qs('a'), 'div'); est utilisé dans View. 

Paramètres :

> **Nom**: _element_   |**Type** : _object_  | **Description**  : _L’élément actif_

> **Nom**: _tagName_   |**Type** : _string_  | **Description**  : _Le tagName de l'élément._

 