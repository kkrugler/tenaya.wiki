# Notes
## Downloading from the SRA
### Method One

1. Download the `sra-tools` from [here](https://github.com/ncbi/sra-tools/wiki/Downloads).
2. Use the `prefetch` command with the SRA identifier to download the `.sra` file. 
Ex. `$ prefetch SRR000001`
3. Use the `fastq-dump` command with the SRA identifier to convert the downloaded file to a FASTQ file. Note that the FASTQ file is located in the current working directory with a name corresponding to the SRA identifier. 
Ex. `$ fastq-dump SRR000001`

__Note__: step 2 may be omitted in which case the `fastq-dump` command will download the file itself.

### Method Two

Go to this [page](http://www.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=search_seq_name) and input the SRA identifier. This will bring up the runs for that sample and the option to download them as either FASTQ files or FASTA files. This method works fine, although the SRA documentation notes that using the `sra-tools` API is the preferred method in order to ensure the integrity of the files to be downloaded.

### SRA Samples used in this project

1. Green Sea Urchin ([SRX112896](http://www.ncbi.nlm.nih.gov/sra/SRX112896[accn]))

## Inspecting khmer-generated files

Sometimes it is useful to determine the type of a khmer-generated file. This can be done by running the `file` command with the `--magic-file` option pointing to `$(khmer installation)/lib/magic`. 
Ex. `$ file --magic-file khmer/lib/magic countgraph`