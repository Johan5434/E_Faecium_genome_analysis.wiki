# General overview
##  Goals 
###  Complete genome assembly of the E-facium genome. 
With PacBio reads, assemble the genome of the E-Facium bacteria. 
###  Assembly evaluation 
* Evaluate the assembly with **N50 and L50**, to see how long the contigs are. Will use these methods to try to determine how fragmented the result is.
* Use **reads mapping hack** to determine the coverage per contig, find areas with anomalies in coverage. Will use **Minimap2** or **BLASR** for long reads, then **samtools** to view statistics. 
* Will use **BLAST** to compare with referential database in order to find any faults or suboptimal sequence results. 
### Complete structural annotation 
Will be done in order to identify important sequences such as tRNA, rRNA and mRNA. Will use **Prokka** for this. 
### Synteny comparison with closely related genome
Using the software **Mauve** with a closely related referential genome to test if there are any misassembles. 
### Differential expression analysis 
Will compare the gene expression with the organism in rich medium compared to poor medium. 
### Plasmid identification 
Will use visual tools such as **Bandage** to visualise the assembly. After that, will run **BLAST** to compare with referential genome to see if any contigs are similar to known plasmids. If more precision is needed, more specified softwares such as **PlasmidFinder** to further specify the analysis. 

 



 