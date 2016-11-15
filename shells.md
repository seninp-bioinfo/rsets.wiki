### Total number of unique samples
HMP/fastq$ ll | awk '{print $9}' | tail -n +2 | sed 's/_[12].fastq.gz//' | sort | uniq | wc -l

**1665**

about 8 unpaired...




