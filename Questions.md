# Questions : 

## FastQC : 
**1) What is the structure of a FASTQ file ?**  
Un fichier fastq est composé d'une structure propre. En effet, il dispose tout d'abord d'une arobase "@" qui est le symbol de début. Après ce symbole, il y a le nom de la séquence donc son identifiant. Sur une seconde ligne, la séquence est ensuite présente avec toutes les bases séquencées. Puis sur une troisième ligne, il y aura un symbole "+" décrivant que la séquence est terminée et que la partie du controle qualité commence ici. Ce symbole peut etre suivit de nouveau par l'identifiant de la séquence mais cela est optionel. Enfin, sur une dernière lignes se trouvera le score de qualité de la séquence.

**2) How is the quality of the data stored in the FASTQ files ?**  
La qualité des reads est calculée grâce à un Phred score. En effet, dans un fichier fastq, la qualité est décrite au niveau de la quatrième lignes par reads, par des caractères où chacun d'entre eux correspond à la qualité d’une base. Chaque caractère est associé à un score Phred. Par exemple le caractère "!" est associé au score de 0. Ainsi, plus le score est élevé et plus la base est fiable. Les logiciels de qualité regarde donc ce score est en mesure d'autres paramètres tous regroupé dans ces rapports.

**3) How are paired reads identified ?**  
Lors d'un séquencage en paired-end, les reads sont séquencés en paires comme le nom l'indique. En effet, chaque fragment d’ADN est séquencé au niveau de ses deux extrémités, ce qui produit donc deux reads : un read 1 (R1) correspondant au début de la séquence et un read 2 (R2) correspondant à sa fin. Ces deux reads possèdent le même identifiant de base, avec une indication permettant de distinguer le sens de lecture (ici le chiffre).

**4) How is the quality of your data ?**  

**Pour le génome :** En ce qui concerne le séquencage du génome, avec la technologie Illumina, le séquencage a été de bonne qualité puisque en effet, il a montré une bonne qulité (donc un bon score) dans toutes les catégories d'analyses. Au contraire, les analyses des séquencage utilisant PacBio et Nanopores, ont montré une qualité faible à moyenne des reads. En effet, tous les reads disposent d'un phred score inférieur à 20 montrant tout d'abord une mauvaise qualité du séquencage. Pour les pourcentages de chaques bases, les résultats montrent dans le séquencage avec Nanopore obtient une différences moyenne qui affecte la qualité globale mais une bonne qualité de ce paramètre avec PacBio surement parce que cette méthode permet d'éviter les régions répétées. Cependant, au niveau de la différence en GC, une mauvaise qualité est également témoignée au vu de la forte différence entre les distributions réelles et théoriques qui est supérieure à 30%. Une mauvaise qualité est aussi percu au niveau de la distribution des longueurs des reads qui est importantes pour les 2 types de séquencages, mais aussi au niveau des séquences surreprésentées.

**Pour le transcriptome :** Pour ce qui est du transcriptome, une qualité moyenne a été perçu pour ce séquencage. En effet, malgrès la présence de bon phred score par bases, la différence des pourcentages de chaque bases sont très large pour la plupart des reads obtenues. De plus, quelques reads disposent de forte duplications et le contenu au niveau des adaptateurs est de très mauvaise qualité avec des pourcentages bien plus de 10%.
 
**5) What can generate the issues you observe in your data ? Can these cause any problems during subsequent analyses ?**  

**Pour le génome :** Cette faible qualité du séquencage du génome peut etre due à plusieurs causes. En effet, cela peut tout d'abord être du à la qualité de l'échantillon d'ADN de base qui aurait pu subir trop de modification puisque en effet, il peut etre dégradé, fragmenté ou contaminé ce qui engendrerai des reads plus courts que d'autres, une baisse de la qualité de lecture, des erreurs d’assemblage ou une mauvaise couverture. De plus, ces techniques de séquencage ne nécéssitent pas comme Illumina d'amplification massive ce qui les rend plus sensible aux cassures de l’ADN ou aux impuretés dans l’échantillon comme des contaminations. Enfin, le séquencage avec Pacbio dispose d'un taux d’erreur brut est relativement élevé en comparaison avec Illumina, mais aussi peut commêtre des erreurs d’insertion/suppression fréquentes. En ce qui concerne Nanopore, une faible qualité peut aussi être due à signal électrique bruité ou une qualité du débit de la flowcell et de son état.

**Pour le transcriptome :** La faible qualité analysé pour le séquencage du transcriptome, peut elle aussi être due à plusieurs choses. En effet, comme pour les autres types de séquencages, cela peut venir de la qualité de base de l'échantillon d'ARN. Ce dernier, aurait pu être dégradé ce qui aurait pu entraîner des reads courts et une mauvaise représentation des transcrits. De plus, cela aurait pu venir au niveau de la préparation de la librairie. En effet, une mauvaise conversion de l'ARN en ADNc, une fragmentation excessive ou insuffisante et un biais lors de la PCR peuvent e^tre des causes possibles. Une mauvaise qualité peut aussi être due une baisse de la qualité en fin de read, la présence de contamination ou une duplication excessives de reads par une amplification trop importante. La présence d'adaptateurs non retirée sur les séquence est aussi et surement la cause la plus majeures de cette mauvaise qualité. 

Une mauvaise qualité de ces séquencage peut donc avoir plusieurs conséquences par la suite. En effet, cela peut engendrer un assemblage fragmenté mais aussi une mauvaise reconstruction des plasmides et une difficulté à identifier correctement les gènes impliqués dans la résistance ou l’adaptation au sérum.

## Trimmomatic
**1) How many reads have been discarded after trimming?**   
Après avoir réalisé le nettoyage sur les reads du transcriptomes, nous avons obtenus les statistiques suivantes : 

| Échantillons | Input reads Pairs | Both surviving | Forward Only Surviving | Reverse Only Surviving | Dropped | % Dropped |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | 
| ERR1797969 | 259 647 | 126 572 | 124 526 | 4 456 | 4 093 | 1.57% |
| ERR1797970 | 266 601 | 142 272 | 115 768 | 4 292 | 4 269 | 1.60% |
| ERR1797971 | 276 469 | 136 303 | 131 064 | 4 295 | 4 807 | 1.73% |
| ERR1797972 | 271 096 | 133 641 | 128 751 | 4 303 | 4 398 | 1.62% |
| ERR1797973 | 239 803 | 132 950 | 99 397 | 3 804 | 3 652 | 1.52% |
| ERR1797974 | 232 777 | 120 208 | 104 968 | 3 418 | 4 183 | 1.79% |
|Total | 1 546 393 | 791 946 | 704 474 | 24 568 | 25 402 | 1.64% |
 
Ainsi on obtient :  
- Nombre total de reads avant trimming de 1 546 393  
- Nombre de reads conservés après trimming de 791 946  
- Nombre de reads supprimés de 25 402, soit 1.64%% des reads éliminés  

**2) How can this affect your future analyses and results?**  
L’élimination des reads de mauvaise qualité permet d'améliorer la fiabilité des résultats. En effet, cela permettra un meilleur alignement des reads sur le génome, une diminutions des erreurs, une quantification plus précise de l’expression génique et des résultats plus fiables.

**3) How is the quality of your data after trimming?**  
**Pour le transcriptome :** Nous avons utilisé un nettoyage des séquences avec l'adaptateur TruSeq3-PE et la qualité a de-nouveau été vérifiée avec les logiciels FastQC et MultiQC comme précédemment. En comparant ce rapport avec celui de départ, nous avons pu observer que la qualité globale à largement été affectée positivement. En effet, nous avons pu observer que ce nettoyage a permit d'améliorer le contenu de base GC, la duplication des séquences ainsi que le contenu des adaptateurs passant à un pourcentage inférieur à 5%. Nous avons donc utilisé ces reads néttoyés pour la suite de l'analyse.

**4) What do the LEADING, TRAILING and SLIDINGWINDOW options do?**  
LEADING:n : permet de supprimer les bases au début du read tant que leur qualité est inférieure à n  
TRAILING:n : permet de supprime les bases à la fin du read tant que leur qualité est inférieure à n  
SLIDINGWINDOW:window:quality : permet d'enlever les bases avec une qualité moyenne en dessous d'un certain seuil  

## Genome Assembly : 
**1) What’s the genome size ?**  
D'après l'article, le génome de la souche E._faecium_ E745 se compose d'un chromosome de 2 765 010 nt ainsi que de 6 plasmides dont les tailles varient entre 9,3 kbp et 223,7 kbp. L'ensemble du chromosome et des plasmides compte 3 095 séquences codantes prédites.

**2) Report from the paper the accession numbers of the submitted sequences.**  
Le génome de cette souche est disponible dans la base de données NCBI Genbank sous les numéros d'accession CP014529 à CP014535.

**3) How many contigs do you expect? How many do you obtain?**  
L'approche initiale combinant les lectures PacBio corrigées et l'assembleur Celera a pu produire 15 contigs, incluant un contig couvrant l'intégralité du chromosome de 2,77 Mbp.  
En ce qui concerne nos résultats, nous avons obtenus un nombre de contigs variant entre 138 et 1, soit des valeurs similaires aux références testées. Cependant, après association des reads d'Illumina et de Nanopore, nous obtenons un nombre de contigs variants de 1 à 9, améliorant ainsi énormément la qualité de l'assemblage. En effet, nous savons que plus le nombre de contigs est faible plus l'assemblage est bien.

Cependant il est important de noter que cet assemblage à été réalisé avec des reads de Nanopore qui ont donnés une mauvais qualité de départ avec le logiciel FastQC. Ainsi nous ne pouvons pas être sur à 100% que l'assemblage hybride soit parfait.

**4) What is the difference between a ‘contig’ and a ‘unitig’?**  
Les contig désignent des séquence continues, soit d'un ensemble de segments d'ADN se chevauchant représentent une région consensus de l'ADN original.
Au contraire, les Unitig sont donc des contigs uniques, soit des contigs formés à partir de reads dont les chevauchements ne sont pas ambigus. Un unitig représente une séquence qui ne peut pas être étendue davantage sans rencontrer une ambiguïté (souvent causée par des répétitions dans le génome).
 
**5) What is the difference between a ‘contig’ and a ‘scaffold’?**  
Un Contig est une séquence d'ADN continue obtenue par l'assemblage de reads, sans aucune lacune (sans gap).
Un Scaffold est une structure composée de plusieurs contigs orientés et ordonnés, séparés par des gaps de taille connue représentées par des "N" dans la séquence.

**6) What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?**  
Un k-mer est une sous-séquence d'ADN de longueur k. Les assembleurs tel que SPAdes décomposent les reads en k-mers pour construire des graphes d'assemblage. Le choix de ces k-mer dépend de la longueur des reads et de la complexité du génome.
Le choix de petits k-mer permet une meilleure sensibilité pour trouver des chevauchements dans les zones de faible couverture ou avec des erreurs, mais augmente le risque de fausses jonctions dans les zones répétitives car les séquences courtes sont moins spécifiques.
Le choix de grand k-mer permet lui une meilleure résolution des répétitions (plus spécifique), produisant donc des contigs plus longs. Cependant cela nécessite une couverture plus élevée et est plus sensible aux erreurs de séquençage.

**7) Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**  
En effet, certains logiciels d'assemblage permettent une étape de correction des reads. Cette étape vise à corriger les erreurs de base tel que les mésappariements, les insertions ou encore les délétions, présentes dans les reads brutes avant assemblage. 
Dans l'article étudié, l'utilisation des reads produits par Illumina (séquencage très précis) a permit de corriger les contigs assemblés à partir des reads de PacBio ou Nanopore présentant plus d'erreurs. Cela permet donc d'augmenter la précision finale de la séquence consensus et de faciliter le travail de l'assembleur.

## Assembly Evaluation : 
**1) What do measures like N50, N90, etc. mean?**  
Les paramètres tel que le N50, le N90 et les autres décrit dans les rapport de contrôle qualité, sont des statistiques mesurant la continuité d'un assemblage. En effet, le N50 correspond à la longueur du contig qui permet d'atteindre 50 % de la taille totale de l'assemblage. De la même façon, le N90 est la longueur du contig qui permet d'atteindre 90 % de la taille totale.
 
**2) How can they help you evaluate the quality of your assembly?**  
Ces statistiques permettent en effet de décrire la qualité de l'assemblage. Prenons l'exemple du paramètre N50.
Un N50 élevé signifie que l'assemblage à bien été fait avec de longs contigs, facilitant par la suite l'annotation des gènes et la formation du génome. Et un N50 faible signifie donc que l'assemblage est très fragmenté ce qui peut être le cas lorsque il y a des zones répétitives difficiles à lire ou la présence d'une faible profondeur de séquençage.  
Ainsi, ces mesures détermine bien la continuité de l'assmeblages des reads.

**3) Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)**  
Il n'y a pas vraiment de meilleure mesure puisqu'elles mesurent toutes un paramètre différent. Cependant, la qualité d'un assemblage est basé sur quelques paramètres principaux : la taille du génome, le nombre de contigs et de gènes, le N50 et le L50.

**4) How does your assembly compare with the reference assembly? What can have caused the differences?**  
**Pour le génome :** En ce qui concerne l'assemblage du génome, nous avons eu le même nombre de contigs que les références. Cela témoigne donc du bon assemblages des reads produits par Illumina.

**5)Why do you think your assembly is better/worse than the public one?**  
Notre assemblage ne semble ni pire ni meilleur car tous les reads ont tous été assemblé correctement.

## Improve Assembly : 
**1) What type of reads were used for correction (short, paired-end, long reads)?**  
Pour une étape de correction, ce sont les reads Illumina qui ont servi donc en paired-end puisqu'ils disposent d'une fiabilité presque sure avec une précision très forte permettant de corriger les petites erreurs (Indels et substitutions). En effet, les reads en paired-end offrent une meilleure spécificité pour être mapper correctement sur le génome.

**2) What parameters were used in BWA, and how did they impact the results?**  
bwa mem : logiciel et algorithme utilisé  
genome_hybride_complet.fasta : génome de référence en fichier fasta  
E745.CHR.paired_dat1.fq / E745.CHR.paired_dat2.fq : fichier fastq (reads Illumina) input  
mapping_illuminaCHR.sam : output en fichier .sam  


**3) Use BLAST to verify whether all the plasmids have been properly assembled.**   
En utilisant Blastn, nous avons pu voir avec la commande ci-dessous que les pourcentages d'identités sont tous au dessus de 90% et très proche pour la pluspart de 99% témoignant de la validité des plasmides.  

```
blastn -query ../../../alignment/Hybrid/genome_hybride_complet.fasta -subject ../../../raw_data/genome/E745.fasta -outfmt 6 > blast_genomecomplet_results.tsv
```

## Mapping : 

**1) What percentage of your reads map back to your contigs? Why do you think that is ?**   
**Pour le génome :** Lorsque nous avons fais le mapping du génome en mappant les reads issus d’Illumina et notre génome complet, nous obtenons 100% des reads qui ont pu être mapper. En effet, nous pouvons voir dans le fichier “resume_mapping_illumina.txt” que la sequence totale fait 423 660 reads et que le nombre de reads mappé est également de 423 660. Puisque les deux nombres sont identiques, cela veut dire que tous les reads ont trouvé leur place sur l'assemblage. De plus, il y a 99,9% des reads qui sont "properly paired" (423 424 reads), ce qui signifie que les paires-ends sont orientées correctement et à la bonne distance les uns des autres.
 
**2) What percentage of reads map to genes?**  
**Pour le transcriptome :** D’autre pars, lorsque nous avons fait le mapping des reads du transcriptome sur notre génome complet, nous obtenons des résultats différents.  

| Échantillons | Reads Totaux | Reads Mappés | % Mapping |
| :--- | :---: | :---: | :---: |
| ERR1797969 | 253 144  | 250 871  | 97.0% |
| ERR1797970 | 284 544  | 282 238 | 97.1% |
| ERR1797971 | 272 606 | 270 259  | 97.3% |
| ERR1797972 | 267 282  |  265 027  | 97.3% |
| ERR1797973 | 265 900  | 263 584  | 97.2% |
| ERR1797974 | 240 416  | 238 505  | 97.5% |
| **Moyenne** | 263 982 | 261 747 | **97.23%** |

Ces résultats, ne sont donc pas parfait à 100% car en effet, il existe tout d’abord des bruit de fond, où certains reads de l'ARN sont donc de moins bonne qualité ou trop courts pour être alignés de manière unique. De plus, il y a peut-être la présence de contaminations. En effet il peut y avoir des traces d'ARN provenant de l'environnement ou de la manipulation qui ne correspondent pas à la bactérie étudiée ici. 

**3) What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?**  
En effet, quelques plusieurs facteurs peuvent empêcher un bon mapping du transcriptome. Cela va dépendre de la qualité des données si il y a des erreurs de séquençage ou la présence de reads trop courts, ou encore si il y a des erreurs d'annotation. 
En effet, il peut y avoir des différences entre prokaryotes et eukaryotes puisque en ce qui concerne les eukaryotes, le problème est l'épissage. En effet, avec un aligneur comme BWA les reads qui chevauchent deux exons ne seront pas mappés car ils seront coupés par un intron sur le génome. Par ailleurs, en ce qui concerne les prokaryotes, il n'y a pas d'introns. Ainsi, le mapping est plus simple et est linéaire. Cependant, le problème vient souvent de gènes très proches où les reads peuvent se chevaucher.

**4) How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?**  
**Pour le génome :** Nous avons vu que le pourcentage de mapping était de 100% donc aucun reads n'a pas pu être mappé sur le génome complet que nous avons assemblé à partir de ces reads.

**Pour le transcriptome :**  
Voici le nombre de reads non-mappé sur le génome complet hybride :  

| Échantillons | Reads Totaux | Reads Non-Mappés |
| :--- | :---: | :---: |
| ERR1797969 | 253 144  | 2 273 |
| ERR1797970 | 284 544  | 2 306 |
| ERR1797971 | 272 606 | 2 347 |
| ERR1797972 | 267 282  | 2 255 |
| ERR1797973 | 265 900  | 2 316  |
| ERR1797974 | 240 416  | 1 911  |

Donc, contrairement au mapping précédent, plusieurs reads n'ont pas pu être mappé. Cela peut être du à plusieurs causes comme dit précédemment, soit, la présence de contaminations, mais aussi à causes de la qualité des reads eux même, des séquences répétées ou du à la qualité de l'assemblage.

**5) What do you interpret from your read coverage differences across the genome?**  
Les différences de couverture observées le long du génome reflètent directement la dynamique transcriptionnelle de la souche E745. Les régions à haute couverture indiquent que les gènes sont fortement exprimés, tandis que les régions sans couverture correspondent aux gènes non transcrits. Cette distribution hétérogène est caractéristique d'une donnée transcriptome, comparée à la couverture uniforme d'un séquençage génomique.

**6) Do you see big differences between replicates?**  
D'après les résultats du mapping du transcriptome, aucune différence majeure n'a été observée entre les réplicats. En effet, les statistiques montrent une homogénéité entre les échantillons, avec des pourcentages de mapping et des nombres de reads totaux comparables (tableaux ci-dessus). Cela confirme donc la bonne reproductibilité technique de l'expérience.

