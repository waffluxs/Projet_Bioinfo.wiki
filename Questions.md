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
Après avoir réalisé le nettoyage sur les reads du transcriptomes, nous avons obtenus : 
- Nombre total de reads avant trimming : XXXX
- Nombre de reads conservés après trimming : XXXX
- Nombre de reads supprimés : XXXX
Soit environ XX % des reads éliminés.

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


**2) Report from the paper the accession numbers of the submitted sequences.**  


**3) How many contigs do you expect? How many do you obtain?**  


**4) What is the difference between a ‘contig’ and a ‘unitig’?**  

 
**5) What is the difference between a ‘contig’ and a ‘scaffold’?**  


**6) What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?**  


**7) Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**  


## Assembly Evaluation : 
**1)What do measures like N50, N90, etc. mean?**  

 
**2)How can they help you evaluate the quality of your assembly?**  


**3)Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)**  


**4)How does your assembly compare with the reference assembly? What can have caused the differences?**  


**5)Why do you think your assembly is better/worse than the public one?**  



## Mapping : 

**1) What percentage of your reads map back to your contigs? Why do you think that is ?**


2) What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?


3) What percentage of reads map to genes?


4) How many reads do not map to genes? What does that mean? How does that • relate to the type of sequencing data you are mapping?


5) What do you interpret from your read coverage differences across the genome?


6) Do you see big differences between replicates?


