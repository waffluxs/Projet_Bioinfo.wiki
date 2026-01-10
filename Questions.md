# Questions : 

## FastQC : 
**1) What is the structure of a FASTQ file ?**  
Un fichier fastq est composé d'une structure propre. En effet, il dispose tout d'abord d'une arobase "@" qui est le symbol de début. Après ce symbole, il y a le nom de la séquence donc son identifiant. Sur une seconde ligne, la séquence est ensuite présente avec toutes les bases séquencées. Puis sur une troisième ligne, il y aura un symbole "+" décrivant que la séquence est terminée et que la partie du controle qualité commence ici. Ce symbole peut etre suivit de nouveau par l'identifiant de la séquence mais cela est optionel. Enfin, sur une dernière lignes se trouvera le score de qualité de la séquence.

**2) How is the quality of the data stored in the FASTQ files ?**  
La qualité des reads est calculée grâce à un Phred score. En effet, dans un fichier fastq, la qualité est décrite au niveau de la quatrième lignes par reads, par des caractères où chacun d'entre eux correspond à la qualité d’une base. Chaque caractère est associé à un score Phred. Par exemple le caractère "!" est associé au score de 0. Ainsi, plus le score est élevé et plus la base est fiable. Les logiciels de qualité regarde donc ce score est en mesure d'autres paramètres tous regroupé dans ces rapports.

**3) How are paired reads identified ?**  
Lors d'un séquencage en paired-end, les reads sont séquencés en paires comme le nom l'indique. En effet, chaque fragment d’ADN est séquencé au niveau de ses deux extrémités, ce qui produit donc deux reads : un read 1 (R1) correspondant au début de la séquence et un read 2 (R2) correspondant à sa fin. Ces deux reads possèdent le même identifiant de base, avec une indication permettant de distinguer le sens de lecture (ici le chiffre).

**4) How is the quality of your data ?**  

 
**5) What can generate the issues you observe in your data ? Can these cause any problems during subsequent analyses ?**  
Cette faible qualité peut etre due à plusieurs causes. En effet, cela peut tout d'abord être du à la qualité de l'échantillon d'ADN de base qui aurait pu subir trop de modification puisque en effet, il peut etre dégradé, fragmenté ou contaminé ce qui engendrerai des reads plus courts que d'autres, une baisse de la qualité de lecture, des erreurs d’assemblage ou une mauvaise couverture. De plus, ces techniques de séquencage ne nécéssitent pas comme Illumina d'amplification massive ce qui les rend plus sensible aux cassures de l’ADN ou aux impuretés dans l’échantillon comme des contaminations. Enfin, le séquencage avec Pacbio dispose d'un taux d’erreur brut est relativement élevé en comparaison avec Illumina, mais aussi peut commêtre des erreurs d’insertion/suppression fréquentes. En ce qui concerne Nanopore, une faible qualité peut aussi être due à signal électrique bruité ou une qualité du débit de la flowcell et de son état.

## Mapping : 

What percentage of your reads map back to your contigs? Why do you think that is? • What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects? • What percentage of reads map to genes? • How many reads do not map to genes? What does that mean? How does that • relate to the type of sequencing data you are mapping? • What do you interpret from your read coverage differences across the genome? • Do you see big differences between replicates?


