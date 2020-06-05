# **NTMPipeline**
#### Data processing pipeline for Illumina Whole Genome Sequence (WGS) data of Nontuberculous Mycobacteria (NTM).

# **HOW TO PROCESS A DIRECTORY OF RAW READS**

#### 1. LOAD the **python3.7.2** module. 
```bash
module load python/3.7.2
```

#### 2. CREATE your output directory and MOVE into it.
```bash
$ mkdir /path/to/out_dir
$ cd /path/to/out_dir

```

#### 3. RUN `pipelite.py` with the `--process` flag and the path to your raw reads
```bash
$ /Strong/proj/.data/ProjectNTM/NTMPipeline/pipelite.py --process /path/to/raw_reads
```

#### 4. You're done for the day. Come back tomorrow, and if you're lucky it will be finished!

# **WHAT IS THE OUTPUT FILE STRUCTURE?**
#### The SQLite database `pipeline.db` will be created as well as the directories `assemblies/`, `logs/`, `annotations`, `mapped_assemblies` and `trimmed_reads/`
```bash
out_dir/
├── assemblies/
├── logs/
├── annotations/
├── mapped_assemblies/
├── pipeline.db
└── trimmed_reads/
```
 - `logs/` contains skewer, unicycler, and pipeline logs for each sample.
 - `trimmed_reads/` contains the quality and adapter trimmed read pairs for each sample.
 - `assemblies/` contains assembled genomes with contigs arranged according to reference genome.
 - `mapped_assemblies` contains sorted BAM, MPILEUP and mapped FastA files.
 - `annotations` contains prokka annotation 
 

# **WHAT IS IN THE DATABASE?**
### The database has three tables: `Sample`, `Reference`, and `ANI`
- `Sample` stores file paths and statistics for each sample.
- `Reference` stores reference genome paths and taxa.
- `ANI` stores all of the **Average Nucleotide Identity** scores of samples to references.

### The database schema is visualized in the following diagram:
```             
 _______________________     __________________     ___________
|         Sample        |   |        ANI       |   | Reference |
|-----------------------|   |------------------|   |-----------|
| number <==============|===|=> sample_number  |   |   name    |
| name                  |   |   reference_id <=|===|=> id      |
| run                   |   |   sample_name    |   |   fasta   |
| taxon                 |   |   reference_name |   |   taxon   |
| ani                   |   |   taxon          |   '-----------'
| raw_reads             |   |   score          |
| trimmed_reads         |   '------------------'
| contigs               |
| basepairs             |
| mapped_read_count     |
| mapped_reads          |
| mapped_position_count |
| mapped_positions      |
| raw_r1                |
| raw_r2                |
| trimmed_r1            |
| trimmed_r2            |
| assembly              |
| mapped_assembly       |
| sorted_bam            |
| mpileup               |
'-----------------------'  
```
### Here is a more detailed description of the table columns:
```
                          Sample
=============================================================
<pk> number                INTEGER  sample number
 <u> name                  VARCHAR  sample name
     run                   VARCHAR  run name
     taxon                 VARCHAR  ANI identified taxon
     ani                   NUMERIC  ANI score
     raw_reads             INTEGER  number of combined raw reads
     trimmed_reads         INTEGER  number of combined trimmed reads
     mapped_read_count     INTEGER  number of mapped reads
     mapped_reads          NUMERIC  ratio of mapped_read_count to trimmed_reads 
     mapped_position_count INTEGER  number non-gap positions 
     mapped_positions      NUMERIC  ratio of mapped_position_count to total positions  
     contigs               INTEGER  number of contigs
     basepairs             INTEGER  number of basepairs
     raw_r1                VARCHAR  raw read1 filepath
     raw_r2                VARCHAR  raw read2 filepath
     trimmed_r1            VARCHAR  trimmed read1 filepath
     trimmed_r2            VARCHAR  trimmed read2 filepath
     mapped_assembly       VARCHAR  mapped FastA filepath
     sorted_bam            VARCHAR  sorted BAM filepath
     mpileup               VARCHAR  mpileup filepath
     assembly              VARCHAR  assembly filepath


                         Reference
=============================================================
<pk> id                    INTEGER  automatic sequential id
     name                  VARCHAR  reference name
     fasta                 VARCHAR  reference filepath
     taxon                 VARCHAR  reference species
     
     
                             ANI
=============================================================
<pk> id                    INTEGER  automatic sequential id
<fk> sample_number         INTEGER  Sample.number foreign key
<fk> reference_id          INTEGER  Reference.id foreign key
     sample_name           VARCHAR  Sample.name 
     reference_name        VARCHAR  Reference.name
     taxon                 VARCHAR  Reference.taxon
     score                 NUMERIC  ANI Score


```

# **HOW TO EXTRACT SQLITE TABLES AS CSV FILES**
```bash
$ sqlite3 -header -csv pipeline.db < "SELECT * FROM Sample;" > sample.csv
$ sqlite3 -header -csv pipeline.db < "SELECT * FROM ANI;" > ani.csv
$ sqlite3 -header -csv pipeline.db < "SELECT * FROM Reference;" > reference.csv
```



# **USEFUL QUERIES**

### BUT FIRST, here are some tips...
- Use `sqlite3 /path/to/pipeline.db` to open the database
- Use `.mode column` and `.headers on` to format tables as seen in this tutorial.

### 1. What is the species composition of this run?
```sql
SELECT taxon, COUNT(taxon) total 
FROM Sample 
GROUP BY taxon 
ORDER BY total DESC;

taxon       total
----------  ----------
MAB         144
MMAS        37
MINT        33
MAV         32
MCHIM       10
NTM         10
MFORT       8
MBOL        3
UNKNOWN     3
MPORC       2
MKUB        1
MTRIP       1
```

### 2. I noticed that some samples identified as NTM. How close were they to being identified as a species?
> ### For **samples** identified as **NTM**, which references had ANI **scores** of at least 0.90? Sort by sample name and then ANI scores.

```sql
SELECT Sample.name, Sample.taxon, ANI.reference_name, ANI.taxon, ANI.score
FROM Sample JOIN ANI ON Sample.number=ANI.sample_number
WHERE Sample.taxon='NTM' AND ANI.score > 0.90
ORDER BY Sample.name, ANI.score DESC;

name           taxon       reference_name   taxon       score
-------------  ----------  ---------------  ----------  -----------------
CF00889-01814  NTM         MSIMI_ATCC25275  MSIMI       0.969390996847914
CF00889-01868  NTM         MSIMI_ATCC25275  MSIMI       0.96989164526960
CF00889-01869  NTM         MSIMI_ATCC25275  MSIMI       0.96954070203116
CF00889-01995  NTM         MSIMI_ATCC25275  MSIMI       0.969360164835168
CF01886-02003  NTM         MMUCO_CSURP2099  MMUCO       0.920472010398614
CF01999-01899  NTM         MMUCO_CSURP2099  MMUCO       0.920706217504332
CF02084-01964  NTM         MMUCO_CSURP2099  MMUCO       0.921347530329292
CF02155-02019  NTM         MCHIM_DSM44623   MCHIM       0.927845315595814
CF02155-02019  NTM         MCHIM_CDC2015-2  MCHIM       0.926925674339787
CF02155-02019  NTM         MCHIM_AH16       MCHIM       0.922397482376643
CF02155-02019  NTM         MCHIM_ZUERICH-2  MCHIM       0.917255948275867
CF02155-02019  NTM         MAB_ATCC19977    MAB         0.915528766455389
CF02155-02019  NTM         MCHIM_SJ42       MCHIM       0.91252123154913
CF02155-02019  NTM         MYONG_05-1390    MYONG       0.902510249264588
CF02155-02019  NTM         MINT_MOTT-64     MINT        0.900007015842228
```

### 3. Show me **samples** that have "a lot" of contigs or genome sizes that seem "too small" or "too big" to be NTM.
> ### Return **samples** that have more than 300 contigs **OR** less than 3M basepairs **OR** greater than 8M.

```sql
SELECT name, taxon, basepairs, contigs 
FROM Sample 
WHERE 
  contigs > 300 
  OR basepairs < 3000000 
  OR basepairs > 8000000 
ORDER BY basepairs DESC;

name           taxon       basepairs   contigs
-------------  ----------  ----------  ----------
CF02155-02019  NTM         10803381    1037
CF02084-01964  NTM         10158440    557
CF00765-02056  MBOL        9655602     70
CF00933-01972  MAB         9630654     235
CF02124-01999  MCHIM       9357967     1229
CF01986-02044  MAB         7187555     917
CF02022-01989  NTM         6240934     384
CF00894-02096  MAB         5645749     464
CF01102-01890  MINT        5137419     854
CF00929-01888  MAV         4756370     1199
```
