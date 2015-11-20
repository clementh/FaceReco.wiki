# Description du projet 6 : "FaceReco"

Notre projet consiste en l'analyse d'une série de photos de visages de 15 personnes avec quelques différences dans les expressions faciales, l'éclairage, etc... Le but est de pouvoir identifier ces différentes personnes sur les photos. 


# Description du jeu de données :

Le jeu de données consiste en un dossier compressé (zip) contenant 166 images au format GIF. Ces images réprésentent individuellement le visage de 15 personnes. Pour chaque personne, il y a 11 photos la représentant, sous différentes expressions faciales ou avec un attribut particulier (des lunettes par exemple). Les images sont toutes en noir et blanc.


# Identification des étapes et outils clés :

Afin d'atteindre notre objectif, nous avons besoin 
+ d'extraire les images du fichier compressé, 
pour l'instant nous ne transformerons pas les images car elles sont déjà toutes en niveaux de gris. Cependant, certaines images ont une ombre, ou un contrejour; il faudra donc les modifier afin que toutes les images soient normalisées. 

+ comprendre la méthode d'analyse suivante : PCA, SVR

+ utiliser les méthodes particulières de traitement suivantes : 

+ utiliser les bibliothèques python suivantes : numpy, opencv

Le travail est distribué comme suit entre nous :
dans un premier temps, nous allons directement écrire un programme pour la reconnaissance des visages, sans traitement (étape 3 du plan cf à la fin du document )

Nous reviendrons sur les étapes 1 et 2 ensuite. 

- Clément: préparation de la partie 1 et 2
- Etienne : PCA (étape 3)
- Myriam : PCA (étape 3)
- Mansour : préparation de la partie 1 et 2


# Références et bibliographie :

Nous avons identifié les exemples / tutoriels / références suivantes dans le cadre de notre travail de recherche préliminaire :
+ lien 1
L'auteur décrit une approche générale sur comment détecter un visage sur une image : http://axelbellec.fr/articles/facial-recognition/

+ lien 2
Ce lien décrit un traitement particulier sur les données afin de normaliser les images : http://dspace.univ-tlemcen.dz/bitstream/112/4799/1/FaceRec.pdf#section.7.1

+ lien 3 
L'utilisation de la PCA et explique une fonction qui nous permettra de reconnaitre les visages de chacun : http://dspace.univ-tlemcen.dz/bitstream/112/4799/1/FaceRec.pdf#section.7.1 (page 15 du doc)
*** 
Notre programme sera divisé en 3 grandes étapes :

1) Détection des visages: cette étape consiste à trouver les visages sur chaque photo (LIEN 1) 
Nous pensons utiliser la Haar-cascade Detection se trouvant dans openCV (http://docs.opencv.org/master/d7/d8b tutorial_py_face_detection.html#gsc.tab=0)

2) Normalisation géométrique et photométrique: instaurer un nouveau cadre à l'image pour que toutes les photographies aient la même taille : 
"La normalisation géométrique consiste à extraire la zone du visage de l’image originale, ensuite une rotation du visage est effectuée afin d’aligner l’axe des yeux avec l’axe horizontal. Enfin, une réduction proportionnelle à la distance entre les centres des deux yeux est appliquée. On obtient alors une image de visage dont la distance entre les centres des yeux est fixe. Les dimensions de l’image du visage sont calculées à partir de la distance à obtenir entre les centres des deux yeux" (LIEN 2)

" Le but de la normalisation photomètrique est d’harmoniser la répartition des niveaux de gris de l’image. Elle permet de tendre vers un même nombre de pixels pour chacun des niveaux de l’histogramme. Cette opération vise à augmenter les nuances dans l’image et donc son contraste" (LIEN 2) 

3) Reconnaissance du visage de chacun : nous allons utiliser la méthode de la PCA (ou en francais ACP : analyse en composante principale), qui a pour principe le suivant : étant donné un ensemble de visages, il s'agit tout d'abord de trouver les composantes principales de ces visages. 
Si les résultats ne sont pas satisfaisants on utilisera la ADL (analyse discriminante linéaire) à la suite de la PCA.  (LIEN 2)