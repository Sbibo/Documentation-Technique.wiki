### Template

![template1](https://user-images.githubusercontent.com/51446215/59265788-644edc80-8c46-11e9-97ad-942442e641cc.png)

new Template()

Permet de définir les valeurs par défauts du template.

![template 2](https://user-images.githubusercontent.com/51446215/59265892-9a8c5c00-8c46-11e9-88cc-ad94e946556a.png)

Methods

***

* show((data)) → {string}

Permet de créer une chaîne HTML.

Paramètres :


> **Nom**: _data_  |   **Type** : _Object_  |**Description**  : _L'objet contenant les clés que vous souhaitez trouver dans le modèle à remplacer. _


![template 3](https://user-images.githubusercontent.com/51446215/59266004-e4754200-8c46-11e9-9778-ad920f5dcece.png)

Methods

***
* itemCounter((activeTodos)) → {string}

Permet d'afficher un compteur du nombre de todos actifs.

Paramètres :


> **Nom**: _activeTodos_  |   **Type** : _number_  |**Description**  : _Le nombre de todo actif._

* clearCompletedButton((completedTodos)) → {string}

Permet de mettre à jour le texte dans le bouton "clearcompleted"

Paramètres :


> **Nom**: _completedTodos_  |   **Type** : _number_  |**Description**  : _Le nombre de todo terminée._

