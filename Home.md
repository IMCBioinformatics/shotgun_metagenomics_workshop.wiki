# Welcome to the shotgun_metagenomics_workshop !!!


This workshop is designed for students who have some background in metagenomics but are new to bioinformatics. That being said, you will need to know some basics of unix and be able to use command line tools.

In this three day workshop our goal is to go on a pace that ensures that majority of the students are following along. For this to happen, please ask a lot of questions so everyone can learn more!!

## Schedule

Each day the workshop will start at 9:30 am with a 10 minute coffee break at 10:55 am and 2pm. There will be a 45 minute lunch break at 12 pm. The session will end at 3 pm.

| Days    | Description |
| ----------- | ----------- |
| Day 1      | Unix, cluster, KneadData       |
| Day 2   | Metaphlan, Humann        |
| Day 3 | Downstream analysis



## Quick login commands

### For mac user do type this on the terminal

```
ssh USERNAME@talc.ucalgary.ca
```

### For windows open putty
Type `talc.ucalgary.ca` for host 
and then on the prompt enter USERNAME and then password.


Once on talc, first thing you should do is request an interactive node:

```
salloc --time 5:00:00 --partition cpu16 --mem 32GB
```

When you are on the interactive node, if you need to activate a conda environment do this

```
conda activate ENVIRONMENT
```

To deactivate 
```
conda deactivate
```





