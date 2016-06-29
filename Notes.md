# Notes

## Downloading FASTA/FASTQ Data from the SRA

Go to this [page](http://www.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=search_seq_name) and input the SRA identifier. This will bring up the runs for that sample and the option to download them as either FASTQ files or FASTA files. This method works fine, although the SRA documentation notes that using the `sra-tools` API is the preferred method in order to ensure the integrity of the files to be downloaded.

## Downloading `.sra` files with Aspera

1. Install Aspera Connect
2. Run `"C:/Program Files (x86)/Aspera/Aspera Connect/bin/ascp.exe" -i "C:/Program Files (x86)/Aspera/Aspera Connect/etc/asperaweb_id_dsa.openssh" -k1 -Tr -l400m anonftp@ftp.ncbi.nlm.nih.gov:/sra/sra-instant/reads/ByRun/sra/SRR/SRR292/SRR292240/SRR292240.sra .` or comparable command to download the file per <http://www.ncbi.nlm.nih.gov/books/NBK242625/#Aspera_Transfer_Guide_BK.Using_ascp_to_D>

## Programmatically download all runs from a given experiment

1. Pick an experiment; SRX112896 will be used as an example.
2. Get the internal experiment ID from <http://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=sra&term=SRX112896> 
3. Pass this ID in another request (<http://eutils.ncbi.nlm.nih.gov/entrez/eutils/esummary.fcgi?db=sra&id=130432>)
4. Use the Aspera Connect command line tool, `aspc` to download the `.sra` file for each run listed in the previous command. The command looks something like `ascp -L $TEMP -i "C:/Program Files (x86)/Aspera/Aspera Connect/etc/asperaweb_id_dsa.openssh" -k1 -Tr -l400m anonftp@ftp.ncbi.nlm.nih.gov:/sra/sra-instant/reads/ByRun/sra/SRR/SRR392/SRR392229/SRR392229.sra .`
5. Finally, use the `fastq-dump` command from the SRA toolkit to extract the data as a FASTQ file

## SRA Samples used in this project

1. Green Sea Urchin ([SRX112896](http://www.ncbi.nlm.nih.gov/sra/SRX112896[accn]))

## Weird Behavior

### SRA phantom runs

I've found experiments whose metadata say that there are more runs than there actually are. For example [ERP015026](http://trace.ncbi.nlm.nih.gov/Traces/sra/?study=ERP015026) claims to have 8 runs (look on the right); however, when you click to access the [run selector](http://trace.ncbi.nlm.nih.gov/Traces/study/?acc=ERP015026), it says there is only one.