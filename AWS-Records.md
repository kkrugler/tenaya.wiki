# Records
| Group | Downloaded | Extracted | Processed |
| ----- | ---------- | --------- | --------- |
| 1-10  | yes        | yes       | yes        |
| 11-20 | yes        | yes       | yes        |
| 21-40 | in progress| no        | yes        |

### Key
- Group = record numbers
- Downloaded = downloaded `.sra` files
- Extracted = extracted `.fasta` files from the `.sra` files
- Processed = created signatures from the `.fasta` files

### Generation args
`-M 10000000000 -k 20 -c 1 -m partition -b 1048576 -q 10000 -t <threads>`

### Steps
1. `aws configure`
2. `aws s3 cp` necessary files
3. `scp` scripts and JARs
4. Run `scripts/install.sh`
5. Download using `scripts/download.sh`
6. Process using `java -Xmx20g -jar <tenaya.jar location> generate [args]`

Get file list: `cat records.txt | head -n 10 | sed 's/^/\/media\/ephemeral0\/tenaya\/data\//g' | sed 's/$/.fasta/g' | sed ':a;N;$!ba;s/\n/,/g'`