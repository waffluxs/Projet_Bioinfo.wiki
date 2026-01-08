#  1. Assemblage du génome complet et étude des gènes
## Séquecage : 
Le séquencage du génome complet de la souche E745 de la bactérie E._faecium_ à été réalisé grâce à 3 technologies différentes : 
- Illumina : Cette technique de séquencage est basé sur du séquencage en synthèse. En effet, l'échantillon d'ADN va être fragmenté puis fixé à une surface appellé flow cell avant d'être amplifié et séquencé base par base grâce à des nucléotides fluorescents. Ce type de séquencage permet l'obtention de courts reads (entre 50-300pb) avec une forte précision, à haut débit et à faible cout.

- PacBio : Cette technique en comparaison au séquencage précédent, utilise un séquencage SMRT (Single Molecule Real-Time). Cette technique utilise donc l'échantillon d'ADN avec l'aide d'une ADN polymérase qui va lire cet échantillon ...??? Cette technique va au contraire générer de longs reads (10-50kpb) ce qui lui confère la capacité d'être très utilisé pour le séquencage de génome complet de novo puisqu'il permet de réduire les régions répétées tout en gardant une certaine précision avec un taux de 10-15%.

- Nanopore : Ce type de séquencage vient lui faire passer l'échantillon d'ADN directement au travers de nanopores. Ce type de séquencage permet donc un séquencage en temps réel de longs reads (en kb), avec des appareils qui peuvent être transposable. 

## Contrôle qualité : 

**Principe :** Afin de controler la qualité des reads produits après chaque types de séquencage, le logiciel Fastqc a été utilisé afin d’évaluer la qualité globale de ces reads avant leur utilisation.

**Logiciel :** FastQC

**Commande :**

```
fastqc R1
```
**Paramètres :**


## Assemblage : 

**Principe :**

**Logiciel :** SPAdes

**Commande :**


# 2. Etude de l’expression des gènes par ARN-seq : 
# Séquencage :   

# Contrôle qualité : 
**Principe :**

**Logiciel :** FastQC

**Commande :**

# Nettoyage : 
**Principe :**

**Logiciel :** Trimmomatic

**Commande :**

# Contrôle qualité : 
