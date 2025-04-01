# General overview
##  Goals 
###  Complete genome assembly of the E-facium genome. 
With PacBio reads, assemble the genome of the E-Facium bacteria. 
###  Assembly evaluation 
* Evaluate the assembly with **N50 and L50**, to see how long the contigs are. Will use these methods to try to determine how fragmented the result is.
* Use **reads mapping hack** to determine the coverage per contig, find areas with anomalies in coverage. Will use **Minimap2** or **BLASR** for long reads, then **samtools** to view statistics. 
* Will use **BLAST** to compare with referential database in order to find any faults or suboptimal sequence results. 


 