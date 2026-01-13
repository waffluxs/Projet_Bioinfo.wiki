#  1. Assemblage du génome complet et étude des gènes
## Séquecage : 
La première étape de cette analyse est donc le séquencage du génome complet de la souche E745 de la bactérie E._faecium_, qui à donc été réalisé grâce à 3 technologies différentes : 
- Illumina : Cette technique de séquencage est basé sur du séquencage en synthèse (SBS). En effet, l'échantillon d'ADN va être fragmenté puis fixé à une surface appellé flow cell avant d'être amplifié et séquencé base par base grâce à des nucléotides fluorescents. Ce type de séquencage permet l'obtention de courts reads (entre 50-300pb) avec une forte précision de 99,9%, un haut débit et à faible cout. Cependant, cette technique va lutter contre les régions répétitives et riches en bases G et C.

- PacBio : En comparaison a la technique précédente, elle utilise un séquencage SMRT (Single Molecule Real-Time). Cette technique utilise donc une ADN polymérase qui va permettre l'incorporation de nucléotides fluorescents sur l'échantillon d'ADN en temps réel. Cette technique va donc générer de longs reads (10-50kb) ce qui lui confère la capacité d'être très utilisé pour le séquencage de génome complet de novo puisqu'il permet de réduire les régions répétées tout en gardant une forte précision (99%). Cette technique vient donc compléter le séquencage réalisé avec Illumina.

- Nanopore : Ce type de séquencage vient quant à lui, faire passer l'échantillon d'ADN directement au travers de nanopores et mesure les changements de courants. Ce type de séquencage permet donc un séquencage en temps réel de longs reads (plus de 2Mb) avec une précision plus faible que les autres types de séquencage mais reste assez élevé (85-95%) pour une machine pouvant être transposable. Le taux d'erreur nécessite donc quand même des corrections.

## Contrôle qualité : 

### 1) FastQC
**Principe :** Afin de controler la qualité des reads produits après chaque types de séquencage, le logiciel Fastqc a été utilisé afin d’évaluer la qualité globale de ces reads avant leur utilisation. Ce logiciel va ainsi mesurer pour chaque read (fichiers fastq) : la qualité de la séquence des bases, des tuiles, le scores de qualité par séquence, le contenu par séquence de base, le contenu par séquence de base GC, le contenu par base de N (base non reconnues), la distribution de la longueur des séquences, le niveaux de duplication des séquences, les séquences surreprésentées, et le contenu des adaptateurs.

**Fichiers d'entrée / sortie :**  
**input :** fichier fastq  
Un fichier fastq est composé d'une structure propre. En effet, il dispose tout d'abord d'une arobase "@" qui est le symbol de début. Après ce symbole, il y a le nom de la séquence donc son identifiant. Sur une seconde ligne, la séquence est ensuite présente avec toutes les bases séquencées. Puis sur une troisième ligne, il y aura un symbole "+" décrivant que la séquence est terminée et que la partie du controle qualité commence ici. Ce symbole peut etre suivit de nouveau par l'identifiant de la séquence mais cela est optionel. Enfin, sur une dernière lignes se trouvera le score de qualité de la séquence.  
**output :** Rapport html + fichier .zip qui contient les résultats détaillés

**Logiciel :** FastQC

**Commande :**
```
fastqc E745.CHR.paired_dat1.fq.gz -o ../check_quality/genome/
```
**Paramètres :**  
fastqc : logiciel de qualité  
E745.CHR.paired_dat1.fq.gz: input Illumina (reads)


### 2) MultiQC
**Principe :** Après avoir obtenu l'ensemble de la qualité de chaque reads avec FastQC, le logiciel MultiQC va permettre de les rassembler afin d'évaluer la qualité globale de ces reads et donc de chaque séquencage utilisés. 

**Logiciel :** MultiQC

**Commande :**
```
multiqc .
```
**Paramètres :**  
multiqc : logiciel de qualité  
. : appliquer la commande sur tous les inputs (reads) du fichier dans lequel on est (reads Illumina dans "check_quality").

**Fichiers d'entrée / sortie :**  
input : fichiers fastq  
output : Rapport html + un dossier multiqc_data contenant plus de détails

## Assemblage : 

**Principe :**

**Logiciel :** SPAdes

**Commande :**


# 2. Etude de l’expression des gènes par ARN-seq : 
## Séquencage :   
Cette étape à été réalisé avec la technologie Illumina comme expliquée précédement.  

## Contrôle qualité : 
### 1) FastQC
Cette étape est similaire à la partie précédente. Le logiciel FastQC à été utilisé pour contrôler la qualité des reads produits.

**Logiciel :** FastQC

**Commande :**
```
fastqc ERR1797969.subsampled_1.fastq.gz -o ../check_quality/transcriptome/
```

### 2) MultiQC
Cette étape est similaire à la partie précédente. Le logiciel MultiQC à été utilisé pour rassembler la qualité de tous les reads produits.

**Logiciel :** MultiQC

**Commande :**
```
multiqc . 
```

## Nettoyage : 
**Principe :** Si une mauvaise qualitée des reads est perçu, un nettoyage peut être réalisé avec différents logiciels afin d'augmenter leur qualité finale. En effet, ici c'est le logiciel Trimmomatic que nous avons utilisé afin d'enlever la mauvaise qualité des reads et surtout au niveau des adaptateurs. Avec une technologie de séquencage utilisant Illumina il est en effet possible que les adaptateurs insérées on put resté sur la séquence générant donc une mauvaise qualité des reads. Ainsi, nous avons utiliser ce logiciel pour corriger ce problème.

**Logiciel :** Trimmomatic

**Commande :**
```
java -jar trimmomatic-0.39.jar PE ../../rawdata/transcriptome/ERR1797969.subsampled_1.fastq.gz ../../rawdata/transcriptome/ERR1797969.subsampled_2.fastq.gz output69_R1.fastq output69_R1_s.fastq output69_R2.fatsq output69_R2_s.fastq ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
```
**Paramètres :**  
ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 : pour enlever la séquence adaptatrices  
SLIDINGWINDOW:4:15 : pour enlever les bases avec une qualité moyenne en dessous d'un certain seuil  
MINLEN:36 : Retirer les reads plus courts que cette taille  

**Fichiers d'entrée / sortie :**  
input : fichiers fastq (reads)  
output : fichiers fastq paired + fichiers fastq unpaired


## Contrôle qualité : 
### 1) FastQC
Cette étape est similaire à la partie précédente. Le logiciel FastQC à été utilisé pour contrôler la qualité des reads produits.

**Logiciel :** FastQC

**Commande :**
```
fastqc output69_R1.fastq output69_R2.fatsq -o ../
```

### 2) MultiQC
Cette étape est similaire à la partie précédente. Le logiciel MultiQC à été utilisé pour rassembler la qualité de tous les reads produits.

**Logiciel :** MultiQC

**Commande :**
```
multiqc . 
```

