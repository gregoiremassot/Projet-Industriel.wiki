## Installer R et Rstudio

Le logiciel R est le noyau dur qui permet d'executer les commandes R.
Il faut télécharger R à cette [adresse](https://cran.rstudio.com/) puis l'installer.

Rstudio est l'interface graphique qui permet de grandement faciliter l'utilisation de R.
Il faut télécharger Rstudio à cette [adresse](https://www.rstudio.com/products/rstudio/download/) puis l'installer en spécifiant le répertoire d'installation de R.

## Télécharger la BDD

La BDD est disponible [ici](http://www.gregoire-massot.com/stockage/ProjetIndustriel/base_ano.txt) et mettez la à part dans un dossier de travail.

## Changer le workspace et installer les bibliothèques

Il ne reste plus qu'à changer le *workspace*. Dans Rstudio : Barre de menus -> Session -> Set Working Directory -> Choose Directory.

Et choisissez le dossier ou vous avez téléchargé la BDD.

## Installer les bibliothèques manquantes

Installez la bibliothèque xgboost 'install.package(xgboost)' Ouvrez le script (File -> Open) et lancez le.