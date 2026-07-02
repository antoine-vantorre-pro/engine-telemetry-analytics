Antoine Vantorre

A des fins d'apprentissage et de comprehension des outils Power Bi, Power Query et Power Bi Service, je lance ce projet personnel 
qui traitera de l'ingenieurie automobile et du prototypage, un bon pretexte pour manipuler des données en serie temporelle.


Commencons par comprendre les differentes etapes que subissent les pistons pour faire tourner le vilbreuquin:
![alt text](image.png)

* Adiabatic = pas d'echange de chaleur avec l'exterieur
* isothermal = pas de changement de temperature


[Admission] -> Isobare (L'air entre à la pression du turbo)
     |
[Compression] -> Adiabatique (Le piston remonte vite, pression et T° grimpent)
     |
[Combustion] -> Isochore (L'étincelle jaillit, pic de pression max à volume fixe)
     |
[Détente] -> Adiabatique (Les gaz poussent le piston vers le bas, créant la puissance)
     |
[Échappement] -> Isochore puis Isobare (La soupape s'ouvre, la pression chute d'un coup)



j'ai recupéré un dataset "Automotive Vehicles Engine Health Dataset" sur kaggle
https://www.kaggle.com/datasets/parvmodi/automotive-vehicles-engine-health-dataset?resource=download
qui specifie la "santé" du moteur sans donner d'informations precises sur le RPM, la quantité de carburant injecté a chaque explosion etc, on y rajoutera d'autres dataset pour traiter l'ensemble sans faire attention au duplication de données pour cette fois