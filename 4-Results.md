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


### Analyse : 
