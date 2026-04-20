#  EuroSAT : Voir la Terre autrement grâce au Deep Learning

### Pourquoi ce projet ?
Comprendre notre environnement est l'un des plus grands défis de notre époque. Que ce soit pour suivre l'étalement urbain, protéger nos forêts ou surveiller nos cours d'eau, l'imagerie satellite est un outil surpuissant. 

J'ai réalisé ce projet pour explorer comment le **Deep Learning** peut transformer des milliers de pixels capturés depuis l'espace en informations concrètes et utiles. Pour moi, c'est aussi une manière de rendre ces technologies complexes plus accessibles et compréhensibles en les appliquant à des cas réels de géographie et d'écologie.

---

##  Le défi : Classifier 27 000 images
Le dataset **EuroSAT** est une collection incroyable de 27 000 photos (64x64 pixels) classées en 10 catégories de paysages :
* **Nature** : Forêts, rivières, mers et lacs.
* **Agriculture** : Cultures annuelles, pâturages, cultures permanentes.
* **Activités humaines** : Zones résidentielles, zones industrielles, autoroutes.

---

##  Ma démarche (Le "Pipeline")

Pour obtenir les meilleurs résultats, je ne me suis pas arrêtée au premier modèle. J'ai testé trois approches :

1. **La Baseline (Le débutant)** : Un petit modèle CNN simple créé de toutes pièces. Il m'a servi de point de repère (≈ 90% de précision).
2. **Le modèle musclé** : J'ai ajouté des couches plus profondes, de la "Data Augmentation" (rotation, flip des images) et de la "Batch Normalization" pour stabiliser l'apprentissage (≈ 95%).
3. **Le Transfer Learning (L'expert)** : J'ai utilisé **ResNet50**, un modèle déjà entraîné sur des millions d'images. C'est ici que j'ai obtenu les meilleurs scores (jusqu'à **98%** !).

---

##  Ce que j'ai appris des résultats

###  Les victoires
* **Précision chirurgicale** : Le modèle distingue presque parfaitement les forêts des zones résidentielles.
* **Efficacité du Transfer Learning** : C'est bluffant de voir comment un modèle déjà entraîné apprend vite sur des données spécifiques.

###  Les zones de confusion
Rien n'est parfait ! Le modèle a parfois hésité entre :
* **Rivière vs Mer/Lac** : L'eau reste de l'eau, et la forme est parfois trompeuse.
* **Autoroute vs Zone Industrielle** : Les textures de bitume et de béton se ressemblent beaucoup vue du ciel.

---

##  Technologies utilisées
* **PyTorch** & **Torchvision** (Le cœur du réacteur).
* **Matplotlib / Seaborn** (Pour y voir clair dans les chiffres).
* **Kaggle API** (Pour récupérer les données proprement).

---

## Et après ?
Ma vision pour la suite :
* **Aller plus loin** : Utiliser des modèles encore plus récents comme les Vision Transformers (ViT).
* **Application concrète** : Créer une interface où l'on pourrait glisser n'importe quelle photo satellite pour obtenir instantanément son analyse.
* **Partage** : Utiliser ce projet comme support pédagogique pour expliquer le Deep Learning à ceux qui pensent que c'est de la magie.

---

##  L'auteur
**Houleymatou Diallo**

*"Parce qu'une IA n'est vraiment utile que si elle nous aide à mieux comprendre le monde qui nous entoure."*
