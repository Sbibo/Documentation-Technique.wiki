### Store
![store1](https://user-images.githubusercontent.com/51446215/59264231-f654e600-8c42-11e9-9da3-162b840626c7.png)

new Store((name), (callback))

Permet de créer un nouvel objet de stockage , créer un espace vide si il n'y aucun stockage existant.

Paramètres :


> **Nom**: _name_  |   **Type** : _String_  |**Description**  : _Le nom de la base de donnée que nous voulons utilisé._

> **Nom**: _callback_   |**Type** : _Function_  | **Description**  : _Fonction de rappel_




![store2](https://user-images.githubusercontent.com/51446215/59264457-6e231080-8c43-11e9-9685-fb0189d43823.png)

Methods

***
* find((query), (callback))

Permet de trouver les éléments basé sur une requête en tant qu'objet javascript.

Paramètres :


> **Nom**: _query_  |   **Type** : _Object_  |**Description**  : _Le nom de la base de donnée que nous voulons utilisé_

> **Nom**: _callback_   |**Type** : _Function_  | **Description**  : _Fonction de rappel_



* findAll((callback))

Paramètres :


> **Nom**: _callback_   |**Type** : _Function_  | **Description**  : _Fonction de rappel appelée lors de la récupération de donnés_


Permet de récupérer toutes les données

![store3](https://user-images.githubusercontent.com/51446215/59264684-f30e2a00-8c43-11e9-8825-9b7fa5058863.png)


Methods

***
* save((updateData), (callback), (id))

Sauvegarde les éléments dans la base de données et créer un nouvel élément si aucun existe.

Paramètres :


> **Nom**: _updateData_   |**Type** : _Object _  | **Description**  : _Les éléments à sauvegarder dans la base de donnée._

> **Nom**: _callback_   |**Type** : _Function_  | **Description**  : _Fonction de rappel appelée après la sauvegarde._

> **Nom**: _id_   |**Type** : _number_  | **Description**  : _Paramètre qui permet d'entrer un identifiant à l'élement mis à jour._

![store 3](https://user-images.githubusercontent.com/51446215/59264803-35d00200-8c44-11e9-9104-713f5d456ed6.png)


Methods

***
remove((id), (callback))

Permet de retirer un élément à l'aide de son identifiant.

Paramètres :


> **Nom**: _id_   |**Type** : _Number _  | **Description**  : _L'identifiant de l’élément à retirer._

> **Nom**: _callback_   |**Type** : _Function _  | **Description**  : _Fonction de rappel ._


![store 4](https://user-images.githubusercontent.com/51446215/59264907-6fa10880-8c44-11e9-82a0-5e24751b8acc.png)

Methods

***
drop((callback))

Permet le commencement d'un nouveau stockage.

Paramètres :

> **Nom**: _callback_   |**Type** : _Function _  | **Description**  : _Fonction de rappel appelée après avoir insérer des données de stockage ._




