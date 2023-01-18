Next steps of our analysis are going to be based on the metaphlan profiles completed on our 10 samples. 

These files are located in our shared folder. Please copy them over to your directory

```
cp -r /work/TALC/wkshp-2022-12-12/processed_files/output_SGB .

```
In this folder you will find the Metaphlan profile files for all the samples along with a python script and a bash file. The bash file has two commands which will create merged tables with estimated read values.

```
bash merge_tables_raw.sh

```

This will generate `merged_raw_counts.txt` and `merged_raw_counts_species.txt`. We will use these files for analysis in R. Please transfer this file to your laptop!



We are going to code in R from now on and for that Rstudio is the best option!

Most the downstream analysis is same as the one for 16s and you can take a look at these notes from our [microbiomeworkshop](https://imcbioinformatics.github.io/microbiomeworkshop/16sanalysis_workshop/16sworkshop/book/downstream-analysis.html#downstream-analysis)

