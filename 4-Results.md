# 1. Assemblage du génome complet et étude des gènes
## Contrôle qualité :   

### Output : 
Après le séquencage des échantillons ADN, la qualité des reads produits à été évaluée avec le logiciel FastQC.
En sortie, les 3 fichiers HTML suivant ont été produits :  
(fichier 1)  
(fichier 2)  
(fichier 3)  

### Analyse :  
Après analyse de ces derniers, le séquencage par Illumina a été de bonne qualité puisque en effet, il a montré une bonne qulité (donc un bon score) dans toutes les catégories d'analyses. 
Au contraire, les analyses des séquencage utilisant PacBio et Nanopores, ont montré une qualité faible à moyenne des reads. En effet, la plupart des reads disposent d'un phred score inférieur à 20, les pourcentages de chaques bases montrent une différences élevé de plus de 10%, une différence en GC très différentes, une distribution des longueurs des reads importantes et des séquences surreprésentées.

# 2. Etude de l’expression des gènes par ARN-seq