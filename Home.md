# Guide d'utilisation de Saturne

Saturne est une application de création d'interfaces custom Tkinter. 
Important : Ceci est un démonstrateur de l'application, ne comprenant que des notions de python du niveau terminal de NSI,
Pour utiliser la version finale de l'application, Veuillez utiliser l'application du dépôt [Saturne-main-app](https://github.com/epsilonkn/Saturne-main-app)

Saturne utilise la librairie custom tkinter, pour plus d'information sur cette dernière : [documentation custom tkinter](https://customtkinter.tomschimansky.com/documentation/)



***



## **Installation et règle de bon sens de l'utilisation d'application**

Avant d'utiliser l'application, Veillez à bien installer la librairie custom Tkinter et à utiliser la version 3.11 ou plus de python.


> installation de custom tkinter : py -m pip install customtkinter

> installation de colorPicker : py -m pip install CTkColorPicker

> installation de Pillow : py -m pip install Pillow

Saturne est une application développée pour fonctionner **SANS** accéder au fichiers de l'application.
Il est donc très fortement déconseillé d'ouvrir, de modifier, ou de supprimer les fichiers de l'application, au risque de corrompre des projets, voire l'application en elle-même.
Si des erreurs critiques empêchent complètement l'utilisation de l'application, veuillez le faire remonter via github.

## Créer un projet

Pour démarrer l'application, exécutez le module "main.py".
Une fois cela fait, l'interface de projet va s'ouvrir, celle-ci contient un projet exemple montrant de manière rapide ce qui est possible de faire dans l'application.
Pour créer un projet, il suffit d'entrer le nom du projet dans l'entrée texte au lancement de la fenêtre des projets, appuyez sur le bouton "Ajouter un projet"

![image](https://private-user-images.githubusercontent.com/122348530/315318704-673c412e-699b-40ea-a932-6c00fdbc9240.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTEwMjk4NDIsIm5iZiI6MTcxMTAyOTU0MiwicGF0aCI6Ii8xMjIzNDg1MzAvMzE1MzE4NzA0LTY3M2M0MTJlLTY5OWItNDBlYS1hOTMyLTZjMDBmZGJjOTI0MC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwMzIxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDMyMVQxMzU5MDJaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT02MDAxNGQ4NDlhZDY3MmM2NjlmNmZkZjZmYmViNGM1NGIxYzRjN2M4MTNjZTQ0N2QxMzc2YTExNTIwYTkwYjA3JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.z4iyz6Ba0noZ-29yEfktEXC5qjRwR6bn2XTIvSrkFpU)

Une fois le projet créé, appuyez sur son bouton correspondant à gauche. Une interface de personnalisation du projet s'ouvre à ce moment. 
* Le nom du projet est le nom utilisé pour nommer le dossier référence du projet
* le nom de l'interface est le nom utilisé pour la fenêtre
* la hauteur est celle de la fenêtre créé
* la largeur est aussi celle de la fenêtre

![](https://private-user-images.githubusercontent.com/122348530/315331278-ea9178e0-a4e1-47be-bdb7-aec7806dbfb8.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTEwMzE3OTIsIm5iZiI6MTcxMTAzMTQ5MiwicGF0aCI6Ii8xMjIzNDg1MzAvMzE1MzMxMjc4LWVhOTE3OGUwLWE0ZTEtNDdiZS1iZGI3LWFlYzc4MDZkYmZiOC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwMzIxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDMyMVQxNDMxMzJaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0wY2I1YWY1MTRjYjAxMzZiN2JhMDc4OTQ0ZmE1ODQyNmY5N2I2YTIxYWE5NzE0ZjlkMjc3ZGNhMDdmNTVmOTk4JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.tHD6Ha_vk82yvB7FfjFu4i7mlsIHsM_Y7aOboL01Hws)

* "Supprimer" supprime le projet définitivement
* "Modifier" enregistre les modifications apportées
* "ouvrir" ouvre le projet dans l'interface principale


## Ajouter des éléments dans l'interface

Une fois le projet ouvert, l'interface principale s'ouvre. 
Pour ajouter un élément dans le projet, il suffit de cliquer sur le bouton "Ajouter", puis de sélectionner le widget désiré dans la fenêtre ouverte.

![](https://private-user-images.githubusercontent.com/122348530/315355077-1703302a-551c-4177-9bc5-a68061a16eda.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTEwMzMyNzEsIm5iZiI6MTcxMTAzMjk3MSwicGF0aCI6Ii8xMjIzNDg1MzAvMzE1MzU1MDc3LTE3MDMzMDJhLTU1MWMtNDE3Ny05YmM1LWE2ODA2MWExNmVkYS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwMzIxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDMyMVQxNDU2MTFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT02NDlhNzg4MDVmZDliMGRlMmNmODA4ZDc0ZGFjZTQ0M2JiNjRjYmViMGMyNTcxNmFiNWVmMThlNzVhNWM3NmIxJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.lOsu4Y2fNbVlxE1RWWUeIrB3vRKPDpQR7PRH_gyPwAg)

Une fois celui-ci ajouté, il faut appuyer sur son bouton correspondant sur le côté, sous le bouton "Ajouter".
La Fenêtre de modification va alors s'ouvrir, permettant les modifications du widget.

![](https://private-user-images.githubusercontent.com/122348530/315355339-ac868b79-c958-4db4-91ad-fe3b93d7ee62.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTEwMzM4NDUsIm5iZiI6MTcxMTAzMzU0NSwicGF0aCI6Ii8xMjIzNDg1MzAvMzE1MzU1MzM5LWFjODY4Yjc5LWM5NTgtNGRiNC05MWFkLWZlM2I5M2Q3ZWU2Mi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwMzIxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDMyMVQxNTA1NDVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0wNzViM2VhNjAyYzliMGMyMjZiYjM3NjFmNDBiYmE2MWE5MzAzYWJjNDIwMTM5N2NlMWFkNjdhNGJmZjgzMDY1JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.nIs3nVAJubjpYDGYr0VkNWihMaleLd-WCliUCatslgY)

> Note 1 : Tant qu'un widget n'est pas modifié au moins une fois, il n'est pas ajouté dans le code

> Note 2 : Les boutons "Supprimer" et "Modifier" sont liés au widget ouvert, ils permettent respectivement de le supprimer et de le modifier ( attention, toute action est irréversible ! )

Une fois les éléments ajouté, vous pouvez tester votre interface via le bouton "Aperçu", et copier le code via le bouton "Copier" ( la fonction de copie écrase le presse-papier actuel pour le remplacer par le code ).

## Divers

### Paramètres de l'application : 

Résolution : dimensions souhaitées de l'interface principale, est écrasée par le paramètre plein écran.

Plein écran : Affichage de l'interface principale en plein écran.

Afficher les tooltip : affichage des boites d'aide sous certaines fonctionnalités de l'application ( ex : les paramètres des widgets, les boutons de l'application ).

Niveau de détails : niveau d'affichage des paramètres des widgets, simple affiche les paramètres de base, normal affiche la majorité des paramètres, complet affiche l'entièreté des paramètres.

Langue :  permet de changer la langue de l'application, n'a pas d'effet sur les paramètres des widgets qui sont affichés en anglais par défaut ; langues disponibles : français, anglais, japonais

Couleur : couleur de l'application ; couleur implémentées : bleu, bleu foncé, vert

Thème : Thème de l'application, thèmes de l'application : foncé, clair, système ( soit le thème utilisé par votre ordinateur )

### raccourcis clavier de l'interface principale : 

Alt + p : ouvre les paramètres
Contrôle + c : copie le code

Contrôle + p : ouvre l'aperçu de la fenêtre

Contrôle + o : ouvre la fenêtre des projets

Contrôle + a : ouvre la fenêtre d'ajout d'un widget

Contrôle + m : modifie le widget ouvert

Contrôle + w : supprime le widget ouvert
