Welcome to the methylAnalPIPE wiki!

## methylAnalPIPE



### Prerequisites

Create a work directory (e.g. `methylAnalPIPE`) for the methylAnalPIPE project, which contains `data` and `scripts`.

For example:

```bash
tree methleAnalPIPE

# .
# ├── data
# │   ├── ref
# │   │   └── genome.fa
# │   └── WGBS
# │       ├── Chnaive_R6_rep1_R1.fq.gz
# │       ├── Chnaive_R6_rep1_R2.fq.gz
# │       ├── Chnaive_R6_rep2_R1.fq.gz
# │       ├── Chnaive_R6_rep2_R2.fq.gz
# │       ├── Chprimed_R6_rep1_R1.fq.gz
# │       ├── Chprimed_R6_rep1_R2.fq.gz
# │       ├── Chprimed_R6_rep2_R1.fq.gz
# │       └── Chprimed_R6_rep2_R2.fq.gz
# └── scripts
#     ├── 01trimGalore
#     │   └── run_trimGalore.sh
#     ├── 02bismark_mapping
#     │   └── run_bismarkMapping.sh
#     └── 03bismark_calling
#         └── run_bismarkCalling.sh
```

In order to run the following pipeline, you will need to install the following tools and ideally available in the `PATH` environment.

* Trim Galore
* cutadapt
* multiqc
* bismark
* samtools
* bowtie2

We recommend to install these tools by `mamba`, a lightweight and efficient package manager that can handle both Python and non-Python packages.

First, ensure that you have `mamba` installed. Once `mamba` is installed, you can create a new environment and install the required tools:

```bash
mamba create --name methylAnalPIPE -c bioconda -c conda-forge trim-galore cutadapt multiqc bismark samtools bowtie2
```

Activate the environment:

```bash
mamba activate methylAnalPIPE
```



### Adaptive quality and adapter tirmming

> In this step, we use Trim Galore to perform quality control on the WGBS data. Ensuring high-quality reads through these quality control steps is crucial for accurate further analysis. First, low-quality bases from the 3' end of the reads are trimmed. Then, adapter sequnecs from the 3' end of the reads are removed using `Cutadapt`. For more details, please refer to the [Trim Galore documentation](https://github.com/FelixKrueger/TrimGalore/blob/master/Docs/Trim_Galore_User_Guide.md).

First, configure the parameters in the script `scripts/01trimGalore/run_trimGalore.sh`.
* `R1_ext` and `R2_ext` define the suffixes for paired-end reads.
* `samples` is an array of sample names, which should be modified according to your specific data.
* `workDir` specifies the path to your working directory.

> **Note**: Please make sure the WGBS data `${sample}${R1_ext}` and `${sample}${R2_ext}` are exist in the `data/WGBS/`.

For example:

```bash
...
# Run trim_galore
R1_ext="_R1.fq.gz"
R2_ext="_R2.fq.gz"
samples=(Chnaive_R6_rep1 Chnaive_R6_rep2 Chprimed_R6_rep1 Chprimed_R6_rep2)
workDir=/data6/wzy/plantMemory_1800/01methylAnalPIPE
...
```

After parameters configuration, run this script:

```bash
chmod +x scripts/01trimGalore/run_trimGalore.sh
bash scripts/01trimGalore/run_trimGalore.sh $threads
```

You can specify `$threads` to process the data in multiple threads. If you not specify it, `$threads` will be set to 5 automatically.

Some scripts will be generated after running the script `run_trimGalore.sh`. For example:

```bash
tree scripts/01trimGalore

# script/01trimGalore
# ├── run_1_Chnaive_R6_rep1_trimGalore.sh
# ├── run_2_Chnaive_R6_rep2_trimGalore.sh
# ├── run_3_Chprimed_R6_rep1_trimGalore.sh
# ├── run_4_Chprimed_R6_rep2_trimGalore.sh
# ├── run_trimGalore.sh
# └── shell_master_trimGalore.sh
```

Finally, run the script `shell_master_trimGalore.sh` to perform the quality control steps for WGBS data in all samples:

```bash
chmod +x script/01trimGalore/*.sh
bash script/01trimGalore/shell_master_trimGalore.sh > log.trimGalore.txt 2>&1
```

**Output:**
* `01trimGalore/{sample}/*_trimming_report.txt`: Trimming reports for each sample.
* `01trimGalore/{sample}/*_val_1.fq.gz` & `01trimGalore/{sample}/*_val_2.fq.gz`: **Paired-end WGBS reads after quality control**, which can be used for further analysis.
* `01trimGalore/{sample}/*fastqc*`: `FastQC` quality control reports.
* `01trimGalore/multiqc/multiqc_report.html`: `MultiQC` quality control reports merged all samples.



### Bismark read alignment

> In this step, we first use the supplementary `bismark_genome_preparation` script from `Bismark` to prepare the genome, `Bismark` will generate a C->T converted genome and a G->A converted genome. Then, `Bismark` performs read alignments to the OT and OB strands, suitable for directional bisulfite sequencing libraries. We have customized the `Bowtie2` alignment parameters for Bismark mapping (`--score_min L,0,-0.6`) based on [msPIPE pipeline](https://github.com/jkimlab/msPIPE). Finally, Bismark BAM output will be sorted and deduplicated using `samtools` and `deduplicate_bismark`, respectively. For more information, please see [Bismark documentation](https://felixkrueger.github.io/Bismark).

First, configure the parameters in the script `scripts/02bismark_mapping/run_bismarkMapping.sh`.
* `R1_ext` and `R2_ext` define the suffixes for paired-end reads after quality control.
* `samples` is an array of sample names, which should be modified according to your specific data.
* `workDir` specifies the path to your working directory.

> **Note**: Please make sure the WGBS data `${sample}${R1_ext}` and `${sample}${R2_ext}` are exist in the `01trimGalore/${sample}`.

For example:

```bash
...
# Run bismark mapping
samples=(Chnaive_R6_rep1 Chnaive_R6_rep2 Chprimed_R6_rep1 Chprimed_R6_rep2)
workDir=/data6/wzy/plantMemory_1800/01methylAnalPIPE
...
```

After parameters configuration, run this script:

```bash
chmod +x scripts/02bismark_mapping/run_bismarkMapping.sh
bash scripts/02bismark_mapping/run_bismarkMapping.sh $threads
```

You can specify `$threads` to process the data in multiple threads. If you not specify it, `$threads` will be set to 5 automatically.

Some scripts will be generated after running the script `run_bismarkMapping.sh`. For example:

```bash
tree scripts/02bismark_mapping

# script/02bismark_mapping
# ├── run_1_Chnaive_R6_rep1_bismarkMapping.sh
# ├── run_2_Chnaive_R6_rep2_bismarkMapping.sh
# ├── run_3_Chprimed_R6_rep1_bismarkMapping.sh
# ├── run_4_Chprimed_R6_rep2_bismarkMapping.sh
# ├── run_bismarkMapping.sh
# └── shell_master_bismarkMapping.sh
```

Finally, run the script `shell_master_bismarkMapping.sh` to perform the bismark mapping steps for all samples:

```bash
chmod +x script/02bismark_mapping/*.sh
bash script/02bismark_mapping/shell_master_bismarkMapping.sh > log.bismarkMapping.txt 2>&1
```

**Output:**
* `02bismark_mapping/{sample}/*_bismark.bam`: Bismark BAM output.
* `02bismark_mapping/{sample}/*02bismark_mapping.txt`: Bismark mapping reports.
* `02bismark_mapping/{sample}/*_bismark.sorted.bam`: Sorted Bismark BAM output.
* `02bismark_mapping/{sample}/*.sorted.deduplicated.bam`: **Deduplicated Bismark BAM output**, which can be used for further analysis.
* `02bismark_mapping/{sample}/*.sorted.deduplication_report.txt`: Bismark deduplication reports.



### Bismark methylation extraction

> In this step, we use the supplementary `bismark_methylation_extractor` script from `Bismark` to extract the methylation call for every single C analyzed. Then convert bismark methylation extractor output into bedGraph format. For more information, please see [Bismark documentation](https://felixkrueger.github.io/Bismark).

Before performing bismark methylation extraction, we should check `Per Base Sequence Content` in MultiQC report (`01trimGalore/multiqc/multiqc_report.html`). Based on the plot of the proportion of each base position, we can set ignore parameters (e.g. `--ignore_3prime 5 --ignore_r2 10 --ignore_3prime_r2`) in `bismark_methylation_extractor` to disregard the biased position when running the methylation extractor. For more on this topic, please see [this post on QCFail.com](https://sequencing.qcfail.com/articles/library-end-repair-reaction-introduces-methylation-biases-in-paired-end-pe-bisulfite-seq-applications/)

First, configure the parameters in the script `scripts/03bismark_calling/run_bismarkCalling.sh`.
* `samples` is an array of sample names, which should be modified according to your specific data.
* `workDir` specifies the path to your working directory.
* `ignoreParams` is a set of parameters to ignore bases from the 5'/3' end of Read 1/2 when processing the methylation call string.

For example:

```bash
...
# Run bismark calling
samples=(Chnaive_R6_rep1 Chnaive_R6_rep2 Chprimed_R6_rep1 Chprimed_R6_rep2)
workDir=/data6/wzy/plantMemory_1800/01methylAnalPIPE
ignoreParams="--ignore_3prime 5 --ignore_r2 10 --ignore_3prime_r2 5"
...
```

After parameters configuration, run this script:

```bash
chmod +x scripts/03bismark_calling/run_bismarkCalling.sh
bash scripts/03bismark_calling/run_bismarkCalling.sh $threads
```

You can specify `$threads` to process the data in multiple threads. If you not specify it, `$threads` will be set to 5 automatically.

Some scripts will be generated after running the script `run_bismarkCalling.sh`. For example:

```bash
tree scripts/03bismark_calling

# script/03bismark_calling
# ├── run_1_Chnaive_R6_rep1_bismarkCalling.sh
# ├── run_2_Chnaive_R6_rep2_bismarkCalling.sh
# ├── run_3_Chprimed_R6_rep1_bismarkCalling.sh
# ├── run_4_Chprimed_R6_rep2_bismarkCalling.sh
# ├── run_bismarkCalling.sh
# └── shell_master_bismarkCalling.sh
```

Finally, run the script `shell_master_bismarkCalling.sh` to perform the bismark calling steps for all samples:

```bash
chmod +x script/03bismark_calling/*.sh
bash script/03bismark_calling/shell_master_bismarkCalling.sh > log.bismarkCalling.txt 2>&1
```

**Output:**
* `03bismark_calling/{sample}_CpG.cov.txt`: CpG-context mathylation bedGraph output.
* `03bismark_calling/{sample}_CHG.cov.txt`: CHG-context mathylation bedGraph output.
* `03bismark_calling/{sample}_CHH.cov.txt`: CHH-context mathylation bedGraph output.
* `03bismark_calling/{sample}/*.cytosine_context_summary.txt`: Context-specific methylation summary report.
* `03bismark_calling/{sample}/*_splitting_report.txt`: Final cytosine methylation report.
* `03bismark_calling/multiqc_report.txt`: `MultiQC` mathylation calling reports merged all samples.