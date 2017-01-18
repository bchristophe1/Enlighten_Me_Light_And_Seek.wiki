> L'ensemble de ce document est fait pour que le code soit uniforme et homogène, on ne demande pas à ce que chaque convention de nommage lié au C++ ou à Qt soit respectées à la lettre mais que le code soit lisible et compréhensible facilement.

L'ensemble du code et des commentaires seront rédigés en **Anglais**.

----------


Indentation
-------------

 - 4 *espaces* seront utilisés pour l'indentation, ne pas confondre *espaces* et les *tabs*

Déclarer une variable
-------------

 - Déclarer chaque variables sur des lignes séparées 
 - Eviter les noms de variables trop court, privilégier les noms de variables qui ont du sens
 - Les noms de variables et fonctionnalités sont nommés de la façon suivante (*SnakeCase*) :
 
```cpp
int nameOfThis;
``` 

Voici un exemple de déclaration de variable correcte et incorrecte : 

```cpp
     // Wrong
	 int a, b;
	 char *c, *d;
	 
	 // Correct
	 int height;
	 int width;
	 char *nameOfThis;
	 char *nameOfThat;
``` 
    
	 
Accolades
-------------

 - Utilisé des accolades attachées :

```cpp
         // Wrong
	     if (codec)
	     {
	     }
	     else
	     {
	     }
	     
	     // Correct
	     if (codec) {
	     } else {
	     }
``` 

         

## Ressources ##

 - Pour d'autres ressources, voici les conventions de nommages officielles de Qt dont est largement inspiré cette page :
	 - [Lien documentation convention de nommage / Style du code](https://wiki.qt.io/Qt_Coding_Style)

Voici un autre lien un peu plus complet que le précédent sur les convention de nommages appliqué au C++ et à Qt :

- [Lien convention de nommage C++ / Qt](https://wiki.qt.io/Coding_Conventions#Including_headers)