# SRA DB tables:

## 1.0 Study
    > dbListFields(sra_con,"study")
    "study_ID"    "study_alias"    "study_accession"    "study_title"    "study_type"
    "study_abstract"    "broker_name"    "center_name"    "center_project_name"
    "study_description"    "related_studies"    "primary_study"    "sra_link"
    "study_url_link"    "xref_link"    "study_entrez_link"    "ddbj_link"    "ena_link" 
    
## 2.0 Sample
    > dbListFields(sra_con,"sample")
    "sample_ID"    "sample_alias"    "sample_accession"    "broker_name"
    "center_name"    "taxon_id"    "scientific_name"    "common_name"
    "anonymized_name"    "individual_name"    "description"    "sra_link"
    "sample_url_link"    "xref_link"    "sample_entrez_link"   "ddbj_link"
    "ena_link"    "sample_attribute"    "submission_accession" "sradb_updated"

## 3.0 Experiment
    > dbListFields(sra_con,"experiment")
    "experiment_ID"    "bamFile"    "fastqFTP"    "experiment_alias"
    "experiment_accession"    "broker_name"    "center_name"    "title"
    "study_name"    "study_accession"    "design_description"    "sample_name"
    "sample_accession"    "sample_member"    "library_name"    "library_strategy"
    "library_source"    "library_selection"    "library_layout"    "targeted_loci"
    "library_construction_protocol" "spot_length"    "adapter_spec"    "read_spec"
    "platform"    "instrument_model"    "platform_parameters"    "sequence_space"
    "base_caller"    "quality_scorer"    "number_of_levels"    "multiplier"
    "qtype"    "sra_link"    "experiment_url_link"    "xref_link"    
    "experiment_entrez_link"    "ddbj_link"    "ena_link"    "experiment_attribute"
    "submission_accession"    "sradb_updated"    

## 4.0 Run
    > dbListFields(sra_con,"run")
    "run_ID"    "bamFile"    "run_alias"    "run_accession"    
    "broker_name"    "instrument_name"    "run_date"    "run_file"    
    "run_center"    "total_data_blocks"    "experiment_accession"    "experiment_name"
    "sra_link"    "run_url_link"    "xref_link"    "run_entrez_link"     "ddbj_link"    
    "ena_link"    "run_attribute"    "submission_accession" "sradb_updated"    

## 5.0 Submission
    > dbListFields(sra_con,"submission")
    "submission_ID"    "submission_alias"    "submission_accession"   "submission_comment"
    "files"    "broker_name"    "center_name"    "lab_name"    
    "submission_date"    "sra_link"    "submission_url_link"    "xref_link"
    "submission_entrez_link"   "ddbj_link"    "ena_link"    "submission_attribute"  
    "sradb_updated" 

## 6.0 The database schema
![DB Schema!](https://raw.githubusercontent.com/seninp-bioinfo/rsets/master/data/sradb_schema.png)

## 7.0 The data retrieval example

### Project anterior_nares_SRR060400 from EDGEd128:

The project description indicates:
    
    site:anterior_nares, 
    sample:SRS011263, 
    experiment:SRX025210, 
    run:SRR060400

### Sample data:

    > rs <- dbGetQuery(sra_con, paste( 
       "select * from SAMPLE where sample_accession = ",
        shQuote("SRS011263", type = "sh"), sep = "" ))
    > str(rs)
     $ sample_ID           : num 605538
     $ sample_alias        : chr "700015235"
     $ sample_accession    : chr "SRS011263"
     $ broker_name         : chr NA
     $ center_name         : chr "phs000228"
     $ taxon_id            : int 646099
     $ scientific_name     : chr "human metagenome"
     $ common_name         : chr NA
     $ anonymized_name     : chr NA
     $ individual_name     : chr NA
     $ description         : chr NA
     $ sra_link            : chr NA
     $ sample_url_link     : chr NA
     $ xref_link           : chr NA
     $ sample_entrez_link  : chr NA
     $ ddbj_link           : chr NA
     $ ena_link            : chr NA
     $ sample_attribute    : chr gap_accession: phs000228 || 
       submitter handle: EMMES_HMP || 
       biospecimen repository: EMMES_HMP || 
       study name: HMP Core Microbiome Sampling Protocol A (HMP-A) || 
       study design: Case-Control || 
       biospecimen repository sample id: 700015235 || 
       submitted sample id: 700015235 || submitted subject id: 158742018 || 
       gap_sample_id: 192132 || 
       gap_subject_id: 241719 || sex: female || body site: G_DNA_Anterior nares || 
       analyte type: G_DNA_Anterior nares || gap_consent_code: 1 || 
       gap_consent_short_name: HMP
     $ submission_accession: chr "SRA012041"
     $ sradb_updated       : car "2016-07-02 10:21:04"

### Experiment data:

    > rs <- dbGetQuery(sra_con, paste( 
          "select * from EXPERIMENT where experiment_accession = ",
          shQuote("SRX025210", type = "sh"), sep = "" ))
    > str(rs)
     $ experiment_ID                : num 819030
     $ bamFile                      : chr NA
     $ fastqFTP                     : chr NA
     $ experiment_alias             : chr "64482"
     $ experiment_accession         : chr "SRX025210"
     $ broker_name                  : chr NA
     $ center_name                  : chr "WUGSC"
     $ title                        : chr NA
     $ study_name                   : chr "hmp_wgs"
     $ study_accession              : chr "SRP002163"
     $ design_description           : car "LS454 sequencing of Human Microbiome Project
       Metagenomes Production Phase HMPZ-764042746-700024024 fragment RANDOM library"
     $ sample_name                  : chr "700024024"
     $ sample_accession             : chr "SRS015369"
     $ sample_member                : chr NA
     $ library_name                 : chr "2858071505"
     $ library_strategy             : chr "WGS"
     $ library_source               : chr "GENOMIC"
     $ library_selection            : chr "RANDOM"
     $ library_layout               : chr "SINGLE - "
     $ targeted_loci                : chr NA
     $ library_construction_protocol: chr NA
     $ spot_length                  : int NA
     $ adapter_spec                 : chr NA
     $ read_spec                    : chr "READ_INDEX: 0; READ_CLASS: Technical Read; 
        READ_TYPE: 
        Adapter; EXPECTED_BASECALL_TABLE: \n              \n             || 
        READ_INDEX: 1; READ_CLASS: Application Read; READ_TYPE: Forward; BASE_COORD: 5"
     $ platform                     : chr "LS454"
     $ instrument_model             : chr "454 GS FLX Titanium"
     $ platform_parameters          : chr "INSTRUMENT_MODEL: 454 GS FLX Titanium"
     $ sequence_space               : chr NA
     $ base_caller                  : chr NA
     $ quality_scorer               : chr NA
     $ number_of_levels             : int NA
     $ multiplier                   : chr NA
     $ qtype                        : chr NA
     $ sra_link                     : chr NA
     $ experiment_url_link          : chr NA
     $ xref_link                    : chr NA
     $ experiment_entrez_link       : chr NA
     $ ddbj_link                    : chr NA
     $ ena_link                     : chr NA
     $ experiment_attribute         : chr NA
     $ submission_accession         : chr "SRA023371"
     $ sradb_updated                : car "2016-07-01 17:39:00"

### Run data:

    > rs <- dbGetQuery(sra_con, paste( "select * from RUN where run_accession = ",
                                  shQuote("SRR060400", type = "sh"), sep = "" ))
    > str(rs)
     $ run_ID              : num 886463
     $ bamFile             : chr NA
     $ run_alias           : chr "BI.PE.100510_SL-XBB_0005_FC61JCUAAXX.3"
     $ run_accession       : chr "SRR060400"
     $ broker_name         : chr NA
     $ instrument_name     : chr NA
     $ run_date            : chr NA
     $ run_file            : chr NA
     $ run_center          : chr "BI"
     $ total_data_blocks   : int NA
     $ experiment_accession: chr "SRX023595"
     $ experiment_name     : chr NA
     $ sra_link            : chr NA
     $ run_url_link        : chr NA
     $ xref_link           : chr NA
     $ run_entrez_link     : chr NA
     $ ddbj_link           : chr NA
     $ ena_link            : chr NA
     $ run_attribute       : chr "flowcell_barcode: 61JCUAAXX || gssr_id: 41753.3 || 
        instrument_name: SL-XBB || lane: 3 || lsid: BROAD:SEQUENCING_SAMPLE:41753.3 || 
        project: G4211 || run_barcode: 61JCUAAXX100510 || 
        run_name: 100510_SL-XBB_0005_FC61JCUAAXX || 
        work_request: 21990"
     $ submission_accession: chr "SRA020838"
     $ sradb_updated       : car "2016-07-02 02:59:38"

### Submission data:

    > rs <- dbGetQuery(sra_con, paste( 
            "select * from SUBMISSION where submission_accession = ",
            shQuote("SRA020838", type = "sh"), sep = "" ))
    > str(rs)
     $ submission_ID         : num 290145
     $ submission_alias      : chr "BI.hmp_wgs"
     $ submission_accession  : chr "SRA020838"
     $ submission_comment    : chr "Produced by user prodinfo on 
                                         Wed Jun 30 09:24:58 EDT 2010"
     $ files                 : chr NA
     $ broker_name           : chr NA
     $ center_name           : chr "BI"
     $ lab_name              : chr "Genome Sequencing"
     $ submission_date       : chr NA
     $ sra_link              : chr NA
     $ submission_url_link   : chr NA
     $ xref_link             : chr NA
     $ submission_entrez_link: chr NA
     $ ddbj_link             : chr NA
     $ ena_link              : chr NA
     $ submission_attribute  : chr NA
     $ sradb_updated         : car "2016-06-30 17:41:22"

### Study data:
    > rs <- dbGetQuery(sra_con, paste( "select * from STUDY where study_accession = ",
                shQuote("SRP002163", type = "sh"), sep = "" ))
    > str(rs)
     $ study_ID            : num 16849
     $ study_alias         : chr "PRJNA48479"
     $ study_accession     : chr "SRP002163"
     $ study_title         : chr "Human Microbiome Project (HMP) 
        Metagenomic WGS Projects, 
        deeper sequencing of the human microbiome samples: Production Phase"
     $ study_type          : chr "Metagenomics"
     $ study_abstract      : chr "The HMP metagenomes production phase represents the 
        shotgun sequencing of metagenomic DNA extracted from samples taken from mul...
     $ broker_name         : chr NA
     $ center_name         : chr NA
     $ center_project_name : chr "Human Microbiome Project Metagenomes 
                                                           Production Phase"
     $ study_description   : chr NA
     $ related_studies     : chr NA
     $ primary_study       : chr NA
     $ sra_link            : chr NA
     $ study_url_link      : chr "NIH Roadmap Project: 
         http://nihroadmap.nih.gov/hmp/ || 
         NIH HMP DACC: http://www.hmpdacc.org/"
     $ xref_link           : chr NA
     $ study_entrez_link   : chr NA
     $ ddbj_link           : chr NA
     $ ena_link            : chr NA
     $ study_attribute     : chr NA
     $ submission_accession: chr "SRA026060"
     $ sradb_updated       : chr "2016-06-30 14:35:39"