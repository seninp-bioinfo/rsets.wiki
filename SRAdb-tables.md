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

## 6.0 The data example