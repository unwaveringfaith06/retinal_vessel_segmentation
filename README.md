# retinal_vessel_segmentation
## Description du projet

Ce projet de groupe porte sur la segmentation automatique des
vaisseaux rétiniens à partir de photographies du fond d’œil de la
base DRIVE. L’objectif est de produire un masque binaire permettant
de distinguer les vaisseaux du fond de l’image.

Nous avons développé une architecture U-Net compacte avec
TensorFlow et Keras, dans Google Colab. Le pipeline comprend
l’exploration des données, le prétraitement, l’augmentation des
images d’entraînement, l’apprentissage supervisé, la prédiction
et l’analyse des erreurs.

Les photographies RGB sont redimensionnées en 512 × 512 pixels
et normalisées entre 0 et 1. Le modèle est entraîné sur 16 images,
avec 4 images réservées à la validation. Il comporte 1 941 105
paramètres entraînables et utilise une fonction de perte combinant
la Binary Cross-Entropy et la Dice loss.

## Résultats

Les résultats suivants sont calculés sur les quatre images de
validation, au seuil de 0,5 et uniquement à l’intérieur du champ
rétinien. Les valeurs correspondent à des moyennes par image.

| Métrique | Résultat |
|---|---:|
| Dice | 0,7589 |
| IoU | 0,6119 |
| Sensibilité | 74,11 % |
| Précision | 78,41 % |

Le modèle détecte les principaux vaisseaux et plusieurs de leurs
ramifications. Les limites observées concernent surtout les
vaisseaux fins, parfois manquants ou interrompus, ainsi que
quelques fausses détections.

Les 20 images du jeu de test ont également été segmentées.
Cependant, leurs annotations vasculaires étant absentes de la
copie utilisée, aucune métrique quantitative de test n’est présentée.

Ces résultats de validation ont servi à sélectionner le modèle ;
ils ne constituent pas une évaluation indépendante sur le test.
