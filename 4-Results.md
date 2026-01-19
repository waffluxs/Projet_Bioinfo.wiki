# 1. Assemblage du génome complet et étude des gènes
## Contrôle qualité :   

### Output : 
Après le séquencage des échantillons ADN, la qualité des reads produits à été évaluée avec le logiciel FastQC puis avec MultiQC.  
En sortie, les 3 fichiers HTML suivant ont été produits :  

[multiqc_report_illumina.html](https://github.com/user-attachments/files/24690052/multiqc_report_illumina.html)

[multiqc_report_nanopore.html](https://github.com/user-attachments/files/24690054/multiqc_report_nanopore.html)

[multiqc_report_pacbio.html](https://github.com/user-attachments/files/24690056/multiqc_report_pacbio.html)

La qualité des reads est calculée grâce à un Phred score. En effet, dans un fichier fastq, la qualité est décrite au niveau de la quatrième lignes par reads, par des caractères où chacun d'entre eux correspond à la qualité d’une base. Chaque caractère est associé à un score Phred. Par exemple le caractère "!" est associé au score de 0. Ainsi, plus le score est élevé et plus la base est fiable. Les logiciels de qualité regarde donc ce score est en mesure d'autres paramètres tous regroupé dans ces rapports.

### Analyse :  
Après analyse des rapports produits, le séquencage par Illumina a été de bonne qualité puisque en effet, il a montré une bonne qulité (donc un bon score) dans toutes les catégories d'analyses. 
Au contraire, les analyses des séquencage utilisant PacBio et Nanopores, ont montré une qualité faible à moyenne des reads. En effet, tous les reads disposent d'un phred score inférieur à 20 montrant tout d'abord une mauvaise qualité du séquencage. Pour les pourcentages de chaques bases, les résultats montrent dans le séquencage avec Nanopore obtient une différences moyenne qui affecte la qualité globale mais une bonne qualité de ce paramètre avec PacBio surement parce que cette méthode permet d'éviter les régions répétées. Cependant, au niveau de la différence en GC, une mauvaise qualité est également témoignée au vu de la forte différence entre les distributions réelles et théoriques qui est supérieure à 30%. Une mauvaise qualité est aussi percu au niveau de la distribution des longueurs des reads qui est importantes pour les 2 types de séquencages, mais aussi au niveau des séquences surreprésentées.  

Cette faible qualité peut etre due à plusieurs causes. En effet, cela peut tout d'abord être du à la qualité de l'échantillon d'ADN de base qui aurait pu subir trop de modification puisque en effet, il peut etre dégradé, fragmenté ou contaminé ce qui engendrerai des reads plus courts que d'autres, une baisse de la qualité de lecture, des erreurs d’assemblage ou une mauvaise couverture. De plus, ces techniques de séquencage ne nécéssitent pas comme Illumina d'amplification massive ce qui les rend plus sensible aux cassures de l’ADN ou aux impuretés dans l’échantillon comme des contaminations. Enfin, le séquencage avec Pacbio dispose d'un taux d’erreur brut est relativement élevé en comparaison avec Illumina, mais aussi peut commêtre des erreurs d’insertion/suppression fréquentes. En ce qui concerne Nanopore, une faible qualité peut aussi être due à signal électrique bruité ou une qualité du débit de la flowcell et de son état.  

Une mauvaise qualité de ces séquencage peut avoir plusieurs conséquences pour la suite. En effet, cela peut engendrer un assemblage fragmenté, c'est à dire avec beaucoup de contigs, mais aussi une mauvaise reconstruction des plasmides et une difficulté à identifier correctement les gènes impliqués dans la résistance ou l’adaptation au sérum.

**Conclusion :** Ainsi, nous avons donc utiliser les reads obtenus avec le séquencage par Illumina, car il représente une meilleure qualité que les 2 autres types de séquencage.


## Assemblage : 
### Output : 
Après avoir analysé la qualité des reads des 3 types de séquencages, nous avons assembler les reads du séquencage issus d'Illumina. Nous avons donc obtenu un dossier contenant un fichier fasta contenants les contigs et les scaffolds. En effet, un nettoyage des reads n'a pas été nécessaire ici car ces derniers était déja de bonne qualité.  

### Analyses : 
Cette étape repose donc sur le chevauchement de reads entre eux, où les parties identiques ou très similaires sont utilisées pour relier les fragments et former des séquences plus longues : les contigs. Ils constitues donc le regroupement de plusieurs reads. Ces contigs peuvent ensuite être organisés en scaffolds où les parties non reconnues sont taguées avec des 'N' pour 'unknown'. Ce scaffold constitue donc l'assemblage 'final' des reads. Ainsi pour évaluer la qualité de cet assemblage, un contrôle qualité est nécéssaire.

## Contrôle qualité :  
### 1) Quast :  
#### Output :  
La qualité de l'assemblage a donc tout d'abord été analysée avec le logiciel Quast. Pour évaluer cette qualité nous avons utiliser comme références les fichiers présent dans les "raw_data" pour chacun des assemblages ainsi que la référence E745.fasta avec une fusion des contigs obtenus. Ce logiciel nous a donc permit d'obtenir des dossiers contenant un rapport HTML témoignant de la qualité de ces assemblages, ainsi que d'autres fichiers précisant cette qualité.  
[quast_report_genome_illumina_complet.html](https://github.com/user-attachments/files/24712191/quast_report_genome_illumina_complet.html)  
[quast_report_illumina_CHR.html](https://github.com/user-attachments/files/24690188/quast_report_illumina_CHR.html)  
[quast_report_illumina_PL1.html](https://github.com/user-attachments/files/24690190/quast_report_illumina_PL1.html)  
[quast_report_illumina_PL2.html](https://github.com/user-attachments/files/24690191/quast_report_illumina_PL2.html)  
[quast_report_illumina_PL3.html](https://github.com/user-attachments/files/24690192/quast_report_illumina_PL3.html)  
[quast_report_illumina_PL4.html](https://github.com/user-attachments/files/24690193/quast_report_illumina_PL4.html)  
[quast_report_illumina_PL5.html](https://github.com/user-attachments/files/24690194/quast_report_illumina_PL5.html)  
[quast_report_illumina_PL6.html](https://github.com/user-attachments/files/24690195/quast_report_illumina_PL6.html)  


#### Analyses: 
En regardant les fichiers produits, nous pouvons observer que la plupart des assemblages sont corrects. En effet, en comparant chacun à la référence qui correspond certes le nombre de contigs n'est pas le même mais il reste quand même "faible" pour une longueur d'échantillon tel que celle ci. 
Tout d'abord pour l'assemblage du chromosome, nous pouvons voir une présence de 138 contigs, ce qui reste une quantité énorme mais pour une longueur totale de 2 765 010 bp cela reste un bon nombre de contigs comparé à la référence qui possède seulement 1 contigs. Parmi cette taille il y a 2 625 485 bp qui ont été alignés où le contig le plus large fait une taille de 114 326 bp avec 1 seul assemblages incorects. En ce qui concerne le N50 nous avons une valeur de 44 079 bp et pour le L50 une valeur de 17. En effet, le N50 correspond à la longueur du contig qui permet d'atteindre 50 % de la taille totale de l'assemblage et le L50 correspond au nombre de contigs permettant d'atteindre 50% de la taille totale de l'assemblage. Ces mesures indiquent le degré de fragmentation. Un N50 élevé signifie que l'assemblage à bien été fait avec de longs contigs, facilitant par la suite l'annotation des gènes et la formation du génome. Et un N50 faible signifie donc que l'assemblage est très fragmenté ce qui peut être le cas lorsque il y a des zones répétitives difficiles à lire ou la présence d'une faible profondeur de séquençage. Ainsi pour cette séquence du chromosome, les valeurs statistiques sont correct pour un alignement fait exclusivement avec les reads d'Illumina. En effet, ce type de séquencage est très précis mais dispose de difficultés avec les régions répétitives et riches en GC.

Pour les autres résultats, nous avons également de bon assemblages avec 0 assemblages incorects et avec des tailles moindres puisqu'il s'agit de plasmides. Nous notons que les nombres de contigs ne sont pas les mêmes que ceux des références mais s'en rapprochent beaucoup. En effet, le plasmide 1 possède le plus grand nombre de contigs étant de 39, puis ce nombre rétrécie pour les autres plasmides avec 8 contigs pour le 2eme, 1 pour le 3eme, 3 pour le 4eme, 1 pour le 5eme et 2 pour le 6eme. Cela témoigne donc de la bonne qualité de l'assemblage.
De plus, quand nous regardons le rapport crée par l'ensemble des contigs, nous pouvons confirmer ces chiffres, ou le génome complet possèderait un N50 de 43 564 et un L50 de 21 pour une taille de  3 168 410 bp.

Cependant, nous savons que plus le nombre de contigs est faible est mieux l'assemblage l'est. Ainsi nous avons par la suite essayé comme dans l'article un assemblage hybride entre les reads Illumina et les reads produits par Nanopore afin d'améliorer la qualité de l'assemblage entre précision apportée par Illumina et complétude par Nanopore.


## Assemblage : 
### Output : 
L'assemblage hybride a donc donner comme précédemment des dossiers contenants les contigs (et scaffolds) de chaque séquences. Nous avons comme précédemment fusionner aussi les contigs obtenus afin de de nouveau analyser la qualitée.

## Contrôle qualité : 
### 1) Quast : 
#### Output : 
Après l'assemblage hybride avec les reads produits par Illumina et Nanopore, nous avons obtenus donc comme précédemment, des fichiers html témoignant de leur qualité et donc de si le nombre de contigs à pu réduire.

[quast_report_hybridCHR.html](https://github.com/user-attachments/files/24690522/quast_report_hybridCHR.html)  
[quast_report_hybridP1.html](https://github.com/user-attachments/files/24690523/quast_report_hybridP1.html)  
[quast_report_hybridP2.html](https://github.com/user-attachments/files/24690524/quast_report_hybridP2.html)  
[quast_report_hybridP3.html](https://github.com/user-attachments/files/24690525/quast_report_hybridP3.html)  
[quast_report_hybridP4.html](https://github.com/user-attachments/files/24690526/quast_report_hybridP4.html)  
[quast_report_hybridP5.html](https://github.com/user-attachments/files/24690527/quast_report_hybridP5.html)  
[quast_report_hybridP6.html](https://github.com/user-attachments/files/24690528/quast_report_hybridP6.html)  
[quast_report_genome_hybrid_complet.html](https://github.com/user-attachments/files/24690529/quast_report_genome_hybrid_complet.html)  

[quast_report_genomecomplet_comparison.html](https://github.com/user-attachments/files/24713727/quast_report_genomecomplet_comparison.html)  

#### Analyses : 
Nous pouvons voir dans ces analyses, qu'en effet, le nombre de contigs à pu réduire pour la plupart des parties. 
En effet, en ce qui concerne le chromosome, le nombre de contigs est passé de 138 à 9. De plus, l'assemblage incorrect qui était présent à pu être rectifié. Pour le plasmide 1, le nombre de contigs est passé de 39 à 3, et le plasmide 2 de 8 à 1. Cependant, les plasmides 4 et 6 ont connus un ajout d'un contig comparé à la version sans l'hybridation des reads. Les autres plasmides sont resté à 1 contigs ce qui justifie leur bonne qualité d'assemblage.  
Ainsi, cet assemblage hybride à bien permit d'augmenter positivement la qualité de l'assemblage. En effet, la combinaison des reads longs de Nanopore et des reads courts d'Illumina a permit de cumuler les avantages de deux technologies complémentaires pour obtenir un génome correctement assemblé. Les reads longs produits par Nanopore sont capables de traverser intégralement les régions répétitives qui fragmentent habituellement les assemblages classiques permettant de combler des gaps facilitant la fermeture complète du chromosome et des 6 plasmides. Même si les reads produits par Nanopore présentent un taux d'erreur plus élevé (notamment par des indels), l'ajout des reads d'Illumina, permet de garantir que la séquence finale est exacte afin d'identifier sans erreur les gènes et les mutations de résistance. En effet, étant donné que les reads d'Illumina sont extrement précis, ils servent d'étape de « polissage » (polishing).

Afin de vérifier la bonne qualité de cet assemblage, nous avons utilisé un autre logiciel détaillant d'autres paramètres de qualité.

### 2) Busco : 
#### Output : 
Les résultats de cette analyse ont donc été réalisé par d'autres personnes qui nous ont envoyé les rapport suivants : 

[short_summary.specific.firmicutes_odb10.busco_output_P3.txt](https://github.com/user-attachments/files/24690609/short_summary.specific.firmicutes_odb10.busco_output_P3.txt)  
[short_summary.specific.firmicutes_odb10.busco_output_P4.txt](https://github.com/user-attachments/files/24690610/short_summary.specific.firmicutes_odb10.busco_output_P4.txt)  
[short_summary.specific.firmicutes_odb10.busco_output_P5.txt](https://github.com/user-attachments/files/24690611/short_summary.specific.firmicutes_odb10.busco_output_P5.txt)  
[short_summary.specific.firmicutes_odb10.busco_output_P6.txt](https://github.com/user-attachments/files/24690612/short_summary.specific.firmicutes_odb10.busco_output_P6.txt)  
[short_summary.specific.firmicutes_odb10.busco_output.txt](https://github.com/user-attachments/files/24690613/short_summary.specific.firmicutes_odb10.busco_output.txt)  
[short_summary.specific.firmicutes_odb10.busco_output_P1.txt](https://github.com/user-attachments/files/24690614/short_summary.specific.firmicutes_odb10.busco_output_P1.txt)  
[short_summary.specific.firmicutes_odb10.busco_output_P2.txt](https://github.com/user-attachments/files/24690615/short_summary.specific.firmicutes_odb10.busco_output_P2.txt)  

Le logiciel Busco, permet de donner des informations sur la qualité de l'assemblage. En effet il permet d'avoir des informations sur : 
- C (Complete) : Le pourcentage de gènes essentiels trouvés  
- S (Single-copy) : Gènes trouvés en un seul exemplaire  
- D (Duplicated) : Gènes trouvés en plusieurs copies  
- F (Fragmented) : Gènes trouvés mais incomplets  
- M (Missing) : Gènes totalement absents dans l'assemblage  

#### Analyses : 
En regardant ces analyses, nous pouvons voir en globalité (sur le fichier genome_hybride_complet.fasta) qu'il y a 99,5% des gènes qui ont été trouvé avec 97,7% d'entres eux en un seul exemplaire, 1,8% en dublicats, 0,5% des gènes qui sont incomplet. Nous pouvons également voir qu'aucun gène n'ont pas été retrouvé. Nous pouvons retrouvé également d'autres statistiques sur l'assemblage tel que le nombre de scaffolds et de contigs ou encore la taille de la séquence.  
En effet, nous pouvons voir avec ce rapport que la séquence contiendrait une taille de 3 161 622bp et 55 contigs.

**Conclusion : Ainsi, cet assemblage hybride présente une qualité très bonne**

Cependant, nous pouvons remarquer des incohérences entre les 2 rapports Quast et Busco. En effet, XXX

## Mapping / Alignement : 
Nous avons décidé de réaliser un mapping de notre génome complet avec les reads issus d'Illumina afin de vérifier sa précision et sa complétude.  

### Output :  
Nous avons donc obtenus des fichiers .sam après indéxation de notre génome complet pour chaque reads.

## Conversion de données : 
### Output :  
Après le mapping, nous avons du convertir les fichiers .sam en fichier .bam car en effet, ils restent des fichiers assez volumineux et demandent donc beaucoup de stockage comparé aux fichiers .bam, accélérant donc l'analyse du mapping.

## Contrôle qualité : 
### Output :  
Après avoir convertis les fichiers, nous les avons fusionés et donc analysés à l'aide du logiciel Samtools où l'on en a extrait les informations statistiques principales que voici :  
[resume_mapping_illumina.txt](https://github.com/user-attachments/files/24720716/resume_mapping_illumina.txt)  


### Analyses : 
L'analyse des statistiques à pu montrer un alignement d'une qualité exceptionnelle entre les reads d'Illumina et l'assemblage génomique que nous avons réalisé. En effet, au niveau de l'efficacité du Mapping, le taux de mapping est de 100 %, avec 423 660 reads alignés sur 423 660 séquences totales, ce qui signifie qu'aucun read n'a été laissé de côté. Au niveau de la qualité de l'appariement, le pourcentage de reads correctement appariés (properly paired) est extrêmement élevé puisqu'il s'élève à 99,9 %, indiquant que la structure de l'assemblage est très cohérente avec la distance et l'orientation attendues des fragments de séquençage. Nous pouvons également remarquer que le taux d'erreur est très faible étant de 0,198 %, et que la qualité moyenne des bases est de 36,4%, ce qui garantit une grande fiabilité dans l'identification des nucléotides. Enfin, au niveau de la fiabilité des données, aucune séquence n'a été dupliquée, et le nombre de reads avec un score de qualité de mapping nul (MQ0) reste raisonnable puisqu'il atteint la valeur d'environ 7,5 %, suggérant une faible ambiguïté d'alignement malgré la nature répétitive potentielle de certaines zones du génome.  

# 2. Etude de l’expression des gènes par ARN-seq
## Contrôle qualité :  
### Output : 
Après séquencage de transcriptome de la même souche bactérienne par Illumina, la qualité des reads a aussi été évaluée avec FastQC puis avec MultiQC comme précédemment.  
Un rapport HTML a été obtenu qui est le suivant :  
[multiqc_report_illumina.html](https://github.com/user-attachments/files/24716573/multiqc_report_illumina.html)  

### Analyses : 
Après analyse du fichier HTML produit, une qualité moyenne a été perçu pour ce séquencage. En effet, une bonne qualité est perçue au niveau de la qualité moyenne des bases, avec un bon score par séquences, mais nous pouvons voir qu'au niveau du contenu des séquences par base est moyennement voir pas très bonne. En effet, la différence des pourcentages de chaque bases sont très large pour la plupart des reads obtenues. De plus, quelques reads disposent de forte duplications et le contenu au niveau des adaptateurs est de très mauvaise qualité avec des pourcentages bien plus de 10%. Ainsi, malgrès la bonne distribution des longueur, la très faible présence de bases non-reconnues et de bon phred-score, la qualité de ces reads reste moyenne est nécéssite une correction.

Cette qualité moyenne peut être due à plusieurs choses. En effet, comme pour les autres types de séquencages, cela peut venir de la qualité de base de l'échantillon d'ARN. Ce dernier, aurait pu être dégradé ce qui aurait pu entraîner des reads courts et une mauvaise représentation des transcrits. De plus, cela aurait pu venir au niveau de la préparation de la librairie. En effet, une mauvaise conversion de l'ARN en ADNc, une fragmentation excessive ou insuffisante et un biais lors de la PCR peuvent e^tre des causes possibles. Une mauvaise qualité peut aussi être due une baisse de la qualité en fin de read, la présence de contamination ou une duplication excessives de reads par une amplification trop importante. La présence d'adaptateurs non retirée sur les séquence est aussi et surement la cause la plus majeures de cette mauvaise qualité.

**Conclusion :** Ainsi un netoyage de ces reads va être necessaire pour éliminer le reste des adaptateurs ainsi que pour améliorer finalement la qualité globale de ces reads.


## Nettoyage :  
Un premier nettoyage des reads du transcriptome à été réalisé avec le fichier "adapteurs.fa" de base, donnant finalement une qualité inchangé par rapport au résultats constaté avant.

Ainsi, nous avons testé d'autres adaptateurs chacun leur tour sur les reads afin de voir lequel permettait une meilleure qualité globale des ces derniers. Parmis eux, nous avons essayé les adaptateurs suivants :  
- NexteraPE-PE  
- TruSeq2-PE  
- TruSeq3-PE  
- TruSeq3-PE2  

### Output : 
En effet, après analyse de la qualité des reads suite au séquencage, un nettoyage à été fait avec le logiciel Trimmmomatic et avec plusieurs adaptateurs. Ce nettoyage a donc crée des fichiers paired et des fichiers unpaired pour chaque reads (forward et reverse) et chaque adaptateurs testés.

### Analyses : 
En effet, lorsque les séquences sont nettoyées, 2 types de fichiers sont crées par reads : un fichier paired et un fichier unpaired. Ces fichiers permettent ainsi de différencier les séquences qui seront gardées pour la suite et les parties rejetées. Ainsi pour des données en paired-end (forward et reverse), on obtient 4 fichiers de sortie. Les fichiers paired sont donc les fichiers contenant les reads conservés qui seront donc utilisés pour la suite des analyses. Et les fichiers unpaired sont donc les fichiers contenant les reads non conservés. 
Pour savoir si le nettoyage à été réalisé correctement et si cela a permit d'améliorer la qualité des reads, une étape de controle qualité est requise avec les logiciels FastQC et MultiQC.

## Contrôle qualité : 
### Output : 
La qualité à donc été vérifiée avec les logiciel FastQC et MultiQC afin de choisir lequel de ces adaptateurs permetait une meilleure qualité globale.
Pour les adaptateurs "de base" nous avons eu le rapport HTML suivant :   
[multiqc_report_adapters.fa.html](https://github.com/user-attachments/files/24717312/multiqc_report_adapters.fa.html)  

Au vu de sa qualité nous avons testés d'autres adaptateurs qui ont donnés les rapport HTML suivant : 
[multiqc_report_NexteraPE.html](https://github.com/user-attachments/files/24717324/multiqc_report_NexteraPE.html)  
[multiqc_report_TruSeq2PE.html](https://github.com/user-attachments/files/24717420/multiqc_report_TruSeq2PE.html)  
[multiqc_report_TrueSeq3PE.html](https://github.com/user-attachments/files/24717432/multiqc_report_TrueSeq3PE.html)  
[multiqc_report_TruSeq3PE2.html](https://github.com/user-attachments/files/24717463/multiqc_report_TruSeq3PE2.html)  


### Analyses : 
Après avoir réalisé un nettoyage des séquences avec plusieurs adaptateurs, la qualité a de-nouveau été vérifiée avec les logiciels FastQC et MultiQC comme précédemment.  
En comparant ces rapports avec celui de départ, nous avons pu observer que la qualité globale à largement été affectée positivement et nottament grâce au nettoyage avec l'adaptateur TruSeq3-PE. En effet, nous avons pu observer que ce nettoyage a permit d'améliorer le contenu de base GC, la duplication des séquences ainsi que le contenu des adaptateurs passant à un pourcentage inférieur à 5%. Nous avons donc utilisé ces reads néttoyés pour la suite de l'analyse.  
Ainsi, c'est l'adaptateur TruSeq3-PE qui permettait une meilleure qualité des reads. Nous avons donc utilisé les reads nettoyés de cette adaptateur pour la suite des analyses.

## Mapping / Alignement : 
### Ouput : 
Lors du mapping des reads du transcriptome avec comme référence le génome complet précédemment assemblé, nous avons du indéxer ce dernier fichier. Puis nous avons réalisé le mapping avec le logiciel BWA nous donnant donc un fichier .sam pour chaque séquences (6 fichiers en tout).

## Conversion des données : 
### Output : 
Les fichiers .sam obtenu après l'alignement avec comme référence notre génome complet hybride, nous les avons convertis en fichier .bam afin qu'ils soient lisibles, nous donnant de la même façon, 6 fichiers .bam (1 par séquences).

### Analyses : 
En effet, la conversion de fichiers .sam, qui sont des fichiers en format texte très volumineux, en fichiers .bam qui sont quant à eux des fichiers en format binaire compressés et indexés,  constitue une étape fondamentale pour optimiser le stockage et la vitesse de traitement des données de séquençage.

## Contrôle qualité : 
### Output : 
Après conversion, les fichiers ont été analysés toujours avec le logiciel Samtools, qui ont ensuite donnés des fichiers de statistiques. Nous en avons extrait les résumés pour que l'analyse soit plus compréhensible que voici :  
 
[resume_ERR1797969.txt](https://github.com/user-attachments/files/24719864/resume_ERR1797969.txt)  
[resume_ERR1797970.txt](https://github.com/user-attachments/files/24719865/resume_ERR1797970.txt)  
[resume_ERR1797971.txt](https://github.com/user-attachments/files/24719867/resume_ERR1797971.txt)  
[resume_ERR1797972.txt](https://github.com/user-attachments/files/24719873/resume_ERR1797972.txt)  
[resume_ERR1797973.txt](https://github.com/user-attachments/files/24719875/resume_ERR1797973.txt)  
[resume_ERR1797974.txt](https://github.com/user-attachments/files/24719876/resume_ERR1797974.txt)  

### Analyses : 
Avec un taux de reads correctement appariés comprit entre 97,0 % et 97,5 %  et un taux de mapping global supérieur à 97 % pour tous les échantillons, les séquences transcriptomiques correspondent donc presque parfaitement à l'assemblage de notre génomique hybride. En effet, voici les résultats donnés :  

| Échantillons | Reads Totaux | Reads Mappés | % Mapping |
| :--- | :---: | :---: | :---: |
| ERR1797969 | 253 144  | 250 871  | 97.0% |
| ERR1797970 | 284 544  | 282 238 | 97.1% |
| ERR1797971 | 272 606 | 270 259  | 97.3% |
| ERR1797972 | 267 282  |  265 027  | 97.3% |
| ERR1797973 | 265 900  | 263 584  | 97.2% |
| ERR1797974 | 240 416  | 238 505  | 97.5% |
| **Moyenne** | - | - | **97.23%** |

Ces résultats, montrent donc que la plupart des reads ont pu retrouvé leur place par rapport à la référence. Cependant, il ne sont donc pas parfait à 100% car en effet, il existe tout d’abord des bruit de fond, où certains reads de l'ARN sont qui sont surement de moins bonne qualité ou trop courts pour être alignés de manière unique. De plus, il y a peut-être la présence de contaminations. En effet il peut y avoir des traces d'ARN provenant de l'environnement ou de la manipulation qui ne correspondent pas à la bactérie étudiée ici.  
De plus, nous avons pu observer qu'il n'y aucunes reads dupliqués, aucun contrôle qualité qui à échoué, que la qualité moyenne des bases est excellente (Phred score de 37,3) et que le taux d'erreur est très faible (d'environs 0,45% pour toutes les séquences), ce qui valide la précision de l'assemblage au niveau des régions codantes. La distribution de la taille des inserts autour de 137 à 150 pb, est cohérente pour une bibliothèque RNA-seq et confirme donc la robustesse de nos contigs.

**Conclusion :** L'analyse des rapports du mapping montre donc une qualité exceptionnelle et homogène sur l'ensemble des échantillons. En effet, Le taux de mapping confirme que la quasi-totalité des transcrits trouve leur correspondance exacte dans l'assemblage. Cela prouve que les gènes ne sont pas seulement présents, mais qu'ils ont été correctement reconstruits lors de la fusion des contigs, sans cassures majeures au sein des séquences codantes. De plus, l'assemblage offre une précision de séquence suffisante pour garantir que les codons et les cadres de lecture des gènes sont fiables.