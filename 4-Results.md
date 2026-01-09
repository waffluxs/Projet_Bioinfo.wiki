# 1. Assemblage du génome complet et étude des gènes
## Contrôle qualité :   

### Output : 
Après le séquencage des échantillons ADN, la qualité des reads produits à été évaluée avec le logiciel FastQC puis avec MultiQC.
En sortie, les 3 fichiers HTML suivant ont été produits :  
(fichier 1)  
(fichier 2)  
(fichier 3)  

### Analyse :  
Après analyse de ces derniers, le séquencage par Illumina a été de bonne qualité puisque en effet, il a montré une bonne qulité (donc un bon score) dans toutes les catégories d'analyses. 
Au contraire, les analyses des séquencage utilisant PacBio et Nanopores, ont montré une qualité faible à moyenne des reads. En effet, tous les reads disposent d'un phred score inférieur à 20 montrant tout d'abord une mauvaise qualité du séquencage. Pour les pourcentages de chaques bases, les résultats montrent dans le séquencage avec Nanopore obtient une différences moyenne qui affecte la qualité globale mais une bonne qualité de ce paramètre avec PacBio surement parce que cette méthode permet d'éviter les régions répétées. Cependant, au niveau de la différence en GC, une mauvaise qualité est également témoignée au vu de la forte différence entre les distributions réelles et théoriques qui est supérieure à 30%. Une mauvaise qualité est aussi percu au niveau de la distribution des longueurs des reads qui est importantes pour les 2 types de séquencages, mais aussi au niveau des séquences surreprésentées.
Ainsi, nous avons donc utiliser les reads obtenus avec le séquencage par Illumina, car il représente une meilleure qualité que les 2 autres types de séquencage.

# 2. Etude de l’expression des gènes par ARN-seq
## Contrôle qualité :  
### Output : 
Après séquencage de transcriptome de la même souche bactérienne par Illumina, la qualité des reads a aussi été évaluée avec FastQC puis avec MultiQC comme précédemment.
Un rapport HTML a été obtenu qui est le suivant : 
(fichier multiQC)

### Analyses : 
Après analyse du fichier HTML produit, une qualité moyenne a été perçu pour ce séquencage. En effet, malgrès la présence de bon phred score par bases, la différence des pourcentages de chaque bases sont très large pour la plupart des reads obtenues. De plus, quelques reads disposent de forte duplications et le contenu au niveau des adaptateurs est de très mauvaise qualité avec des pourcentages bien plus de 10%.
Ainsi un netoyage de ces reads va être necessaire pour éliminer le reste des adaptateurs ainsi que pour améliorer finalement la qualité globale de ces reads.

## Nettoyage :  
Un premier nettoyage des reads du transcriptome à été réalisé avec le fichier (adapteurs.fa) de base, donnant finalement une qualité inchangé par rapport au résultats constaté avant. Ainsi, d'autres adaptateurs ont été enlevés chacun leur tour sur les reads afin de voir lequel permettait une meilleure qualité globale des reads. Parmis eux, nous avons essayé les adaptateurs suivants: 
(fichiers adaptateurs)
La qualité à été vérifiée avec le logiciel FastQC afin de choisir celui qui convient le mieux.
Ainsi, c'est l'adaptateur TruSeq3-PE (fichier) qui permettait une meilleure qualité des reads.

### Output : 
En effet, après analyse de la qualité des reads suite au séquencage, un nettoyage à été fait avec le logiciel Trimmmomatic et avec l'adaptateur TruSeq3-PE.
Ce nettoyage a donc crée des fichiers paired et des fichiers unpaired pour chaque reads et parmis ces fichiers il y a des forward et des reverses.
(fichiers) 

### Analyses : 


## Contrôle qualité : 
### Output : 
Un fichier MultiQC a été généré suite au nettoyage avec le fichier (TruSeq3-PE.fa) et la production de tous les fichiers FastQC de ces reads.
(fichier MultiQC) 

### Analyses : 
Après avoir réalisé un nettoyage des séquences avec l'adaptateur TruSeq3-PE, la qualité a de-nouveau été vérifiée avec les logiciels FastQC et MultiQC comme précédemment.
En comparant ce rapport avec celui de départ, nous pouvons observer que la qualité globale à largement été affectée positivement. En effet, nous avons pu observer que ce nettoyage a permit d'améliorer le contenu de base GC, la duplication des séquences ainsi que le contenu des adaptateurs passant à un pourcentage inférieur à 5%. Nous avons donc utilisé ces reads néttoyé pour la suite de l'analyse.

## Assemblage : 