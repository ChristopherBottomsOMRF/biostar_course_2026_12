# STEPS

1. I went to https://www.ensembl.org
2. I clicked on the "Genome Selector" button
3. I typed "Capybara" in the box under "Find a Genome" and clicked on the adjacent "Find" button
4. I clicked on the "FTP" link for assembly accession GCA_015741225.1
5. Under the genome directory, I copied the URL for the FASTA file: http://ftp.ebi.ac.uk/pub/ensemblorganisms/GCA/015/741/225/1/ensembl/2023_07/genome/unmasked.fa.bgz
6. Under the geneset directory, I copied the URL for the GTF file: http://ftp.ebi.ac.uk/pub/ensemblorganisms/GCA/015/741/225/1/ensembl/2023_07/geneset/genes.gtf.gz
7. I copied my Makefile from the week1 directory and updated it to what you can see in the current directory


# IGV Screenshots

## GAPDH shown in Capybara GFF3 file
![GAPDH shown in GFF3 file](images/Capybara_gff3_GAPDH.png)

## Zoom in on GAPDH transcript, showing reading frames on coding strand
![Zoom in on GAPDH transcript, showing reading frames on coding strand](images/Capybara_codons_coding_strand.png)

## Zoom in on GAPDH transcript, showing reading frames on noncoding strand
![Zoom in on GAPDH transcript, showing reading frames on noncoding strand](images/Capybara_codons_noncoding_strand.png)

## Slight zoom out from GAPDH transcript to show gene density
![Slight zoom out from GAPDH transcript to show gene density](images/zoom_out_from_GAPDH.png)
