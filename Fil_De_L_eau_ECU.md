Antoine Vantorre

A des fins d'apprentissage et de comprehension des outils Power Bi, Power Query et Power Bi Service, je lance ce projet personnel 
qui traitera de l'ingenieurie automobile et du prototypage, un bon prétexte pour manipuler des données en serie temporelle.


Commencons par comprendre les differentes etapes que subissent les pistons pour faire tourner le vilbrequin:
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

L'objectif final est de construire un modèle predictif des paramètres ECU pour un nouveau modèle de vehicule a partir de logs existants



j'ai recupéré un dataset "Automotive Vehicles Engine Health Dataset" sur kaggle
https://www.kaggle.com/datasets/parvmodi/automotive-vehicles-engine-health-dataset?resource=download
qui specifie la "santé" du moteur sans donner d'informations precises sur le RPM, la quantité de carburant injecté a chaque explosion etc, on y rajoutera d'autres dataset pour traiter l'ensemble sans faire attention au duplication de données pour cette fois

j'ai trouvé un deuxieme jeu de données qui semble plus adapté
https://www.kaggle.com/datasets/gxkok21/car-ecu-datalogs/code
"Car ECU Datalogs"

je commence finallement par m'attarder sur cet ensemble de datalogs avant de fusionner a d'autres datasets.
De plus, l'importation du datalog ne se fait pas automatiquement car la specification des colonnes ne suit pas la norme de Power Bi, il est donc necessaire de proceder a un traitement des données specifique au fichier

Pour mieux comprendre le traitement des données accordé aux fichirs, il faut tout d abord comprendre le role et la difference entre 2 types de fichiers du meme dossier:
home2mimos / mimos2home
ces deux fichiers ont deux roles complementaires qui servent a optimiser chaque parametre de chaque explosion
en debut de cycle, home2mimos indique la "demande" de l'ecu vers le moteur
en fin de cycle, mimos2ecu indique le feedback, l etat reel du moteur
autrement dit, home2mimos est une prevision / commande tandis que mimos2home est une capture

Pour rappel, voici les differentes etapes de traitement via PowerBi:
Extraire  ->  Nettoyer et filtrer  ->  Transformer et structurer  ->  Charger et modeliser  -> Calculer et Analyser

Je dois maintenant filtrer les differents fichiers car meme si leur structure est differentes, je dois differencier lesquels font partie des commandes et lesquelles font partie d'une capture

Traitement du dossier -> selectionner les fichiers qui m'interressent -> "combiner les fichiers"
je me retrouve avec un fichiers qui contient les meta données en doublon

ces meta données peuvent etre lues a titrre informatif mais ne servent a rien pour le traitement de données donc peuvent etre supprimées dès maintenant.

Les meta données ne specifient par les colonnes dans l ordre, ce qui peut etre piegeux pour la lecture de celles cis, puisqu on peut supposer a tord qu elles mentionnent les colonnes dans l'ordre et specifie leur caracteristiques, ce n est pas le cas...

il faut donc se renseigner en ligne pour connaitre a quoi correspondent chacune des colonnes du dataframe....

| **Nom probable**               | **Vérification**                                                                 |
|----------------------------------------------|---------------------------------------------------------------------------------|
| `Timestamp`                     | Toujours en première position.                                                  |
| `RPM`                           | 357 tr/min → cohérent.                                                          |
| `BaseFuel`                      | 320% ? Non, doit être divisé par 10 → 32.0% (correction de carburant).          |
| `BaseIgnition`                  | 100.0° (après division par 10) → angle d'allumage.                              |
| `TargetAFR`                     | 0.0 → anormal, mais possible si capteur défectueux.                              |
| `FuelCoolantTempCorrection`     | 0.0% → pas de correction.                                                       |
| `FuelAirTempCorrection`         | 0.3% → petite correction.                                                       |
| `ThrottlePosition`              | 309.0% → **impossible** (doit être < 100%). **Erreur de format !**              |
| `AirTemp`                       | 3402 - 2331 = 1071°C → **impossible**. **Erreur de format !**                   |
| `CoolantTemp`                   | 912 - 2331 = -1419°C → **impossible**. **Erreur de format !**                  |
| `LambdaSensor1`                 | 11.64 → ratio air/carburant (14.7 = stœchiométrique).                          |
| `Load`                          | 360 - 13 = 347 kPa → pression de suralimentation.                               |
| `BatteryVoltage`                | 13184 / 1000 = 13.18V → tension batterie.                                       |
| `EngineRunningTime`             | 359 secondes → temps de fonctionnement du moteur.                               |
| `DeltaLoad`                     | 0.0% → pas de variation de charge.                                              |
| `MAPSource`                     | 361 - 13 = 348 kPa → pression absolue.                                           |
| `TransientThrottleLoadSource`   | 0.3% → charge transitoire.                                                       |
| `IgnitionLoad`                  | 360 - 13 = 347 kPa → charge d'allumage.                                          |
| `AFRDifference`                 | 8.8 → différence de ratio air/carburant.                                        |
| `IgnitionTiming`                | 21.3° → avance à l'allumage.                                                     |

Il faut maintenant comprendre la structure des données, est ce que les lignes "vides" sont pour autant inutiles, ou est ce que ca correspond a une part integrante du jeu de données?
En me renseignant sur internet, je comprend un peu mieux le fonctionnement des capteurs ECU, ils ne capturent pas chaque element a un intant donné, mais recoit les informations independemment et les enregistre, donc il n y a pas de "trou" dans les données, c est simplement une facon d'enregistrer les données en fonction du temps