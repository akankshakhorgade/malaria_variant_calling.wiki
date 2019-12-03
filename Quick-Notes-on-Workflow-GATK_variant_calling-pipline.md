Welcome to the GATK_variant_calling wiki!

Steps to access Picard (on Broad cluster only):   
1. use UGER #to access compute node
2. ish -l h_vmem=10G #allocating resources
3. use  Picard-Tools #calling the dotkit 
4. java -jar $PICARD -h #checking whether the dotkit is loaded

#$PICARD is the environmental variable that has the path to picard.jar. To check the value of $PICARD i.e the path do `echo $PICARD`
