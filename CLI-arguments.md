- **genomes_file**: This is the multi-fasta file containing all of the genomes in the pool of genomes that might be sampled from. The fasta id strings (referred to as genome_id below) in this should not have any tabs in them, and ideally shouldn't have any special characters, though /, |, and spaces are ok.  It is fine for the file to contain additional genomes, not used in any given simulation (the genomes to be included are those appearing in the genome_abundances file, see below)

- **temp_folder*** Program creates subfolders genomes_folder, amplicons_folder and indices_folder here: 
these are folders used to store temporary files (cleaned up before the program exits). WARNING: DO NOT STORE ANYTHING IMPORTANT IN THESE 
FOLDERS!

- **genome_abundances**: A tab delimited file with one line per genome to be sampled from; each line has the format:
genome_id   relative_genome_abundance

- **primer_set**: Can be one of a1 (ARTIC version 1 or ARTIC version 3 without alts), a4 (ARTIC version 4), a5 (ARTIC version 5.3), n2 (Nimagen version 2) or c (custom). This sets defaults for the parameters, --primers_file, --primer_bed, and --amplicon_distribution_file, which are overwritten if separately provided. Custom privides no defaults, so each of --primers_file, --primer_bed, and --amplicon_distribution_file must be provided separately). REQUIRED.

- **primers_file**: Fastq file with formatted names of primers - see primer_sets folder for examples. Only needed if using --primer_set=custom. 

- **primer_bed**: bed formatted file of primers to use, see primer_sets folder for examples. Only needed if using --primer_bed=custom.

- **amplicon_distribution_file**: Tsv file of a prior for amplicon proportions, see primer_sets folder for examples. Only needed if using --primer_bed=custom.

- **fragment_amplicons**: Cut amplicons randomly into fragments when running ART for sequencing errors. 

- **fragment_len_mean**: Mean fragment length if using --fragment_amplicons.

- **fragment_len_sd**: Standard deviation of fragment lengths if using --fragment_amplicons.

- **output_filename_prefix**: Name for the output files, which would produce e.g. my_file_1.fastq, my_file_2.fastq, my_file.log,
, my_file_PCR_errors.vcf and my_file_amplicon_abundances_summary.tsv for the prefix "my_file".

- **output_folder**:  Folder where the 5 output files will go.

- **n_reads**: A target number of reads - the true number of reads may be lower if some amplicons drop out, and is affected (up or down) by stochastic fluctuations in random sampling

- **seqSys**: name of the sequencing system, options to use are given by the art_illumina help text, and are:  
    GA1 - GenomeAnalyzer I (36bp,44bp), GA2 - GenomeAnalyzer II (50bp, 75bp)  
    HS10 - HiSeq 1000 (100bp),          HS20 - HiSeq 2000 (100bp),      HS25 - HiSeq 2500 (125bp, 150bp)  
    HSXn - HiSeqX PCR free (150bp),     HSXt - HiSeqX TruSeq (150bp),   MinS - MiniSeq TruSeq (50bp)  
    MSv1 - MiSeq v1 (250bp),            MSv3 - MiSeq v3 (250bp),        NS50 - NextSeq500 v2 (75bp).   
Default is MSv3

- **read_length**: Lengths of the reads coming off the sequencer (default is 250). 

- **seed**: Seed for the random number generator (optional; if not set, a random seed is set and recorded in the log file)

- **quiet**: Supress verbose output for both the log file and the terminal stdout. 

- **autoremove**: Delete temporary files under genomes folder, amplicon folder and indices folder after simulation is completed.

- **amplicon_distribution**: Can be one of 'custom', 'dirichlet_1' (the default), or 'dirichlet_2'. 

- **amplicon_pseudocounts**: Scaling factor for the above vector - higher corresponds to higher 'quality', lower will have more variation in amplicon distributions between different uns. A reasonable value for this seems to be 200 (the default). 

- **no_pcr_error**: Skip high-frequency PCR error introduction. Output will contain only sequencing errors.

- **disallowed_positions**: A comma separated list of 0-based genome coordinates (relative to the reference Wuhan-Hu-1 genome) where substitutions and deletions are not allowed.

- **unique_insertion_rate**: Genome-wide unique high-frequency unique insertion error rate. See [methods](https://github.com/goldman-gp-ebi/sars-cov-2-metagenomic-simulator/wiki/SWAMPy-method#4-high-frequency-error-introduction) for information about error types. Default is 0.00002. 

- **unique_deletion_rate**: Genome-wide unique high-frequency unique deletion error rate. See [methods](https://github.com/goldman-gp-ebi/sars-cov-2-metagenomic-simulator/wiki/SWAMPy-method#4-high-frequency-error-introduction) for information about error types. Default is 0.000115. 

- **unique_substitution_rate**: Genome-wide unique high-frequency unique substitution error rate. See [methods](https://github.com/goldman-gp-ebi/sars-cov-2-metagenomic-simulator/wiki/SWAMPy-method#4-high-frequency-error-introduction) for information about error types. Default is 0.002485. 

- **recurrent_insertion_rate**: Genome-wide high-frequency recurrent insertion error rate. See [methods](https://github.com/goldman-gp-ebi/sars-cov-2-metagenomic-simulator/wiki/SWAMPy-method#4-high-frequency-error-introduction) for information about error types. Default is 0.00002.

- **recurrent_deletion_rate**: Genome-wide high-frequency recurrent deletion error rate. See [methods](https://github.com/goldman-gp-ebi/sars-cov-2-metagenomic-simulator/wiki/SWAMPy-method#4-high-frequency-error-introduction) for information about error types. Default is 0.

- **recurrent_substitution_rate**: Genome-wide high-frequency recurrent substitution error rate. See [methods](https://github.com/goldman-gp-ebi/sars-cov-2-metagenomic-simulator/wiki/SWAMPy-method#4-high-frequency-error-introduction) for information about error types. Default is 0.003357.

- **max_insertion_length**: Maximum length of a high-frequency insertion. Default is 14 .

- **subs_VAF_alpha**: Comma-separated alpha1 and alpha2 values for the Dirichlet distribution to sample allele frequencies of unique high-frequency substitution errors. (The first value of the sample is for the alternative alelle). Default is 0.29,1.89. 

- **del_VAF_alpha**: Comma-separated alpha1 and alpha2 values for the Dirichlet distribution to sample allele frequencies of unique high-frequency deletion errors. (The first value of the sample is for the alternative alelle). Default is 0.59,0.41. 

- **ins_VAF_alpha**: Comma-separated alpha1 and alpha2 values for the Dirichlet distribution to sample allele frequencies of unique high-frequency insertion errors. (The first value of the sample is for the alternative alelle). Default is 0.33,0.45. 

- **r_subs_VAF_alpha**: Comma-separated alpha1 and alpha2 values for the Dirichlet distribution to sample allele frequencies of recurrent high-frequency substitution errors. (The first value of the sample is for the alternative alelle). Default is equal to unique errors. 

- **r_del_VAF_alpha**: Comma-separated alpha1 and alpha2 values for the Dirichlet distribution to sample allele frequencies of recurrent high-frequency deletion errors. (The first value of the sample is for the alternative alelle). Default is equal to unique errors. 

- **r_ins_VAF_alpha**: Comma-separated alpha1 and alpha2 values for the Dirichlet distribution to sample allele frequencies of recurrent high-frequency insertion errors. (The first value of the sample is for the alternative alelle). Default is equal to unique errors .

see the help page:
`python simulate_metagenome.py --help`