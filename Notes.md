# Notes

## Downloading FASTA/FASTQ Data from the SRA

Go to this [page](http://www.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=search_seq_name) and input the SRA identifier. This will bring up the runs for that sample and the option to download them as either FASTQ files or FASTA files. This method works fine, although the SRA documentation notes that using the `sra-tools` API is the preferred method in order to ensure the integrity of the files to be downloaded.

## Downloading `.sra` files with Aspera

1. Install Aspera Connect
2. Run `"C:/Program Files (x86)/Aspera/Aspera Connect/bin/ascp.exe" -i "C:/Program Files (x86)/Aspera/Aspera Connect/etc/asperaweb_id_dsa.openssh" -k1 -Tr -l400m anonftp@ftp.ncbi.nlm.nih.gov:/sra/sra-instant/reads/ByRun/sra/SRR/SRR292/SRR292240/SRR292240.sra .` or comparable command to download the file per <http://www.ncbi.nlm.nih.gov/books/NBK242625/#Aspera_Transfer_Guide_BK.Using_ascp_to_D>

## SRA Samples used in this project

1. Green Sea Urchin ([SRX112896](http://www.ncbi.nlm.nih.gov/sra/SRX112896[accn]))