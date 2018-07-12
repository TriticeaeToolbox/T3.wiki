These are three related database tables
* allele_bymarker_exp_101 - stores genotype experiments in format used by R scripts
* allele_bymarker_exp_ACTG - stores genotype experiments in format used by TASSEL
* allele_bymarker_expidx - index used with above tables

These tables contain all the genotype data organized for fast retrieval by experiment. The data can be filtered by marker but it would be slow to filter by line_record.