# Quelques Généralités :
L'Analyse en Composantes Principales (**PCA**) est aussi appelée _Transformée de Karhumen-Loeve_.
Elle fut tout d'abord utilisée dans le cadre d'une représentation des visages humains plus efficacement, puis en 1991 cette technique a été reprise dans un cadre de la reconnaissance faciale sous le nom de _méthode des Eigenfaces_.

La méthode PCA possédait cependant un gros point faible : 
En effet elle demande que les images soient mises sous formes de vecteur ce qui a pour conséquence de détruire la structure géométrique de l'image. Afin de palier à ce point faible une méthode _PCA bi-dimensionnelle_ (**2-D PCA**) à été étudiée. Elle prend en entrée des images et non plus des vecteurs comme c'était le cas dans la méthode PCA classique.

lien bibliographique (http://www.memoireonline.com/01/14/8585/m_Identification-des-personnes-par-reconnaissance-de-visage-pour-la-securite-d-une-institution-banca15.html)

OPEN CV Eigenfaces : En C http://docs.opencv.org/2.4/modules/contrib/doc/facerec/facerec_tutorial.html

Meme chose en python : PCA et LDA : http://bytefish.de/pdf/facerec_python.pdf

https://github.com/bytefish/facerec/tree/master/py/facerec

*Code