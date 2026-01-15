#  1. Assemblage du génome complet et étude des gènes
## Séquencage : 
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
fastqc ../../../../../raw_data/genome/Illumina.reads/E745.CHR.paired_dat1.fq.gz -o fastqc_report_illuminaCHR
```
**Paramètres :**  
fastqc : logiciel de qualité  
E745.CHR.paired_dat1.fq.gz: input Illumina (reads)  
-o : nom du fichier de sortie


### 2) MultiQC
**Principe :** Après avoir obtenu l'ensemble de la qualité de chaque reads avec FastQC, le logiciel MultiQC va permettre de les rassembler afin d'évaluer la qualité globale de ces reads et donc de chaque séquencage utilisés. 

**Logiciel :** MultiQC

**Commande :**
```
multiqc .
```
**Paramètres :**  
multiqc : logiciel de qualité  
. : appliquer la commande sur tous les inputs (reads) du dossier dans lequel on est (reads Illumina dans "check_quality").

**Fichiers d'entrée / sortie :**  
input : fichiers fastq  
output : Rapport html + un dossier multiqc_data contenant plus de détails sur la qualité


## Assemblage :  
**Principe :** L'étape de l'assemblage constitue une étape importante de l'analyse. En effet, les échantillons étant séquencés en paired-end, soit le début et la fin de chaque séquence, il faut les reconstituers afin de former le génome. Des logiciels tel que SPAdes ou Canu permettent selon la tailles des reads de les assembler afin de former de plus longues séquences : les contigs. Les Contig sont des séquences continues, soit un ensemble de segments d'ADN se chevauchant représentent une région consensus de l'ADN original. Ils permettent donc de reconstituer des portions continues du génome à partir des reads de séquençage.
Avec des données en paired-end, le logiciel va donc pouvoir savoir que deux reads R1 et R2 proviennent du même fragment d’ADN et quelle est la distance qui les sépare afin de relier les contigs entre eux et résoudre les zones répétées.  
Ici nous avons utilisé seulement le logiciel SPAdes car au vu des résultats obtenus au contrôle qualité pour les séquencages avec PacBio et Nanopore, nous avions que les reads d'Illumina de bonne qualité qui sont donc des reads courts.

**Logiciel :** SPAdes

**Commande :**
```
spades.py -1 ../../../raw_data/genome/illumina.reads/E745.CHR.paired_dat1.fq.gz -2 ../../../raw_data/genome/illumina.reads/E745.CHR.paired_dat2.fq.gz -o alignment_illuminaCHR
```

**Parameters :**  
spade.py : nom du logiciel  
-1 : input read forward  
-2 : input read reverse  
-o : spécifier nom et directory de l'output  

**Fichiers d'entrée / sortie :**   
input : fichiers fastq (reads)   
output : dossier contenant un fichier fasta des contigs et un fichier fasta des scaffolds issue de l'assemblage 


## Contrôle qualité :  
### 1) Quast : 
**Principe :** Un contrôle qualité est en effet nécéssaire après l'assemblage des reads ensembles pour voir si cet assemblage a été réalisé correctement. Pour cela l'utilisation de logiciels tel que Quast permet de déterminer des informations précises sur cet assemblage pour évaluer sa qualité. En effet, Quast permet d'obtenir des indices comme la taille du génome, le nombre de contigs ou le N50 et le L50. 

**Logiciel :** Quast

**Commande :**
```
python3 ../../../../software/quast-5.3.0/quast.py ../../../../assemble/genome/illumina/alignment_illuminaCHR/contigs.fasta -r ../../../../raw_data/genome/E745.CP014529.1.CHR -o quast_report_illumina_CHR
```

**Parameters :**  
-o : output directory
-r : reference genome parameter
contigs.fasta : fichiers contenant l'assemblement des reads

**Fichiers d'entrée / sortie :**   
input : fichiers FASTA (contigs)  
output : rapport HTML 

## Assemblage : 
Après ce premier controle qualité de l'assemblage des reads d'Illumina, nous avons essayé de réaliser comme dans l'article un assemblage hybride entre les reads produits par Illumina et par Nanopore. En effet, l'assemblage des reads de PacBio demande un système informatique trop puissant pour être fait.
Nous avons donc réalisé cet assemblage hybride avec cette commande : 

```
spades.py -1 ../../../raw_data/genome/illumina.reads/E745.CHR.paired_dat1.fq.gz -2 ../../../raw_data/genome/illumina.reads/E745.CHR.paired_dat2.fq.gz --nanopore ../../../raw_data/genome/Nanopore.reads/E745.Pl1.fastq -o alignment_hybridCHR.fasta --careful -t 4
```

## Contrôle qualité : 
### 1) Quast : 
Nous avons donc de nouveau analysé la qualité de l'assemblage avec le logiciel Quast afin de voir si le nombre de contigs a pu diminuer en utilisant les même références que précédement. Pour cela nous avons réuni les contigs produits ensemble est crée un nouveau fichier. Puis nous avons analyser sa qualité en prenant comme référence le fichier E745.fasta.

```
python3 ../../../../software/quast-5.3.0/quast.py ../../../../assemble/genome/hybrid/alignment_hybridCHR/contigs.fasta -r ../../../../raw_data/genome/E745.CP014529.1.CHR -o quast_report_hybrid_CHR
```

### 2) Busco : 
**Principe :** 

**Logiciel :** Busco

**Commande :**
```
busco -i ../.fasta -m genome -l E745
```

**Parameters :**  
-i : input fichier fasta (contigs)
-m : specifies the mode in which BUSCO will operate.
genome : Indicates that the input is a genome assembly.
-l : specifies the lineage dataset to be used for the analysis.
bacteria_odb10 : This dataset contains orthologous genes expected to be
present in bacterial genomes.

**Fichiers d'entrée / sortie :**   
input : fichier Fasta (contigs)
output : fichier txt contenant les statistiques de qualité


## Mapping / Alignment : 
**Principe :** Afin de vérifier la solidité de l'assemblage, de détecter de possibles erreurs, et de valider les plasmides, un mapping de notre genome hybridé à été réalisé sur les reads d'Illumina ainsi que sur la référence E745.fasta avec le logiciel BWA

**Logiciel :** BWA

### 1) Mapping sur les reads Illumina : 

**Commande :**
```
bwa index bwa index genome_hybride_complet.fasta
```
```
bwa mem ../../alignment/genome/hybrid/genome_hybride_complet.fasta ../../raw_data/genome/illumina.reads/E745.CHR.paired_dat1.fq ../../raw_data/genome/illumina.reads/E745.CHR.paired_dat2.fq > mapping_illuminaCHR.sam
```


**Parameters :**  


**Fichiers d'entrée / sortie :**  
**input :**  
**output :**  

## Conversion des données : 
**Principe :** 

**Logiciel :** Samtools

**Commande :**
```
samtools view -bS mapping_illuminaCHR.sam > mapping_illuminaCHR.bam
```
```
samtools merge mapping_total_illumina.bam mapping_illuminaCHR.bam mapping_illuminaP1.bam mapping_illuminaP2.bam mapping_illuminaP3.bam mapping_illuminaP4.bam mapping_illuminaP5.bam mapping_illuminaP6.bam
```

**Parameters :**  


**Fichiers d'entrée / sortie :**  
**input :**  
**output :** 

## Contrôle qualité : 
**Principe :** 

**Logiciel :** Samtools

**Commande :**
```
samtools sort mapping_pacbioCHR.bam -o mapping_pacbioCHR_sorted.bam
samtools stats mapping_pacbioCHR_sorted.bam > mapping_pacbioCHR_stats.txt
```

**Parameters :**  


**Fichiers d'entrée / sortie :**  
**input :**  
**output :** 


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

## Mapping / Alignement : 
**Principe :** Après 


**Logiciel :** FastQC

**Commande :**
```
bwa index genome_hybride_complet.fasta
bwa mem genome_hybride_complet.fasta ../../nettoyage/transcriptome/ERR1797969_1_clean.fastq ../../nettoyage/transcriptome/ERR1797969_2_clean.fastq > ERR1797969.sam
```

**Paramètres :**


**Fichiers d'entrée / sortie :** 


## Conversion des données :  
**Principe :**


**Logiciel :** Samtools

**Commande :**
```

```

**Paramètres :**


**Fichiers d'entrée / sortie :** 


## Contrôle qualité : 
**Principe :**


**Logiciel :** Samtools

**Commande :**
```

```

**Paramètres :**


**Fichiers d'entrée / sortie :** 