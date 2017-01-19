Groupe
-------

La classe groupe permet de représenter au sein de l'applications les "groupes" d'utilisateurs. 
En effet, chaque bracelet appartient à un utilisateur et aussi à un groupe. Un groupe est donc un ensemble d'utilisateurs.

Voici l'architecture de cette classe : 

![diagramme de classe groupe](https://raw.githubusercontent.com/bchristophe1/Enlighten_Me_Light_And_Seek/master/images/GroupClassDiagram.png)

La classe groupe comporte 2 attributs qui sont :
```c++
unsigned int _ID;
```
Un numéro d'identifiant unique pour chaque groupe.

```c++
QString _name;
```
Un nom permettant de nommer le groupe en question.

```c++
QJsonObject serialize();
```
La méthode ```serialize()``` permet de formater les données du groupe au format Json, pour pouvoir les écrire plus facilement ultérieurement dans un fichier.

Utilisateur
-------

Les utilisateurs ont chacun un bracelet, chaque utilisateur est unique au sein de l'application. Cette classe représente donc les utilisateurs au sein de l'application de configuration : 

![](https://raw.githubusercontent.com/bchristophe1/Enlighten_Me_Light_And_Seek/master/images/UserClassDiagram.png)
