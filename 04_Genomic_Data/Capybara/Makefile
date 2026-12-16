# Make sure we run in bash.
SHELL = bash
.SHELLFLAGS = -eu -o pipefail -c

# Special rule that causes Make to delete files whose creation was interrupted
.DELETE_ON_ERROR:


base_URL ?= http://ftp.ebi.ac.uk/pub/ensemblorganisms/GCA/015/741/225/1/ensembl/2023_07

# "?=" cause the Makefile to simply use a predefined environment variable of the
# same name, if it exists. Otherwise, it uses the indicated default.
fasta_URL ?= $(base_URL)/genome/unmasked.fa.bgz
gtf_URL ?= $(base_URL)/geneset/genes.gtf.gz

# Store just final filename (everything after last /) as own variable
fasta_GZ := $(notdir $(fasta_URL))
gtf_GZ := $(notdir $(gtf_URL))

# By default, if `make` sees a missing prequisite (prereq), it will (re)create
# it and then (re)create its corresponding target.
# `make` creates .SECONDARY and .INTERMEDIATE prereqs only if their target(s)
# is(are) missing, but doesn't recreate targets for missing/newer prereqs.
# `make` also deletes .INTERMEDIATE preqs when their targets exist.
.SECONDARY: $(fasta_GZ) $(gtf_GZ)

# Strip off trailing .bgz or .gz to create filenames
fasta := $(fasta_GZ:.bgz=)
gtf := $(gtf_GZ:.gz=)

genes_summary := $(gtf:.gtf=)_annotation_summary.txt

genome_summary := $(fasta:.fa=)_genome_summary.txt

# indicate rules that are just rules, not filenames to be created (otherwise
# a file named "all" in your directory would preempt running the "all" rule)
.PHONY: all

all: $(genes_summary) $(genome_summary)

# Download the compressed file ($@ means target of rule)
$(gtf_GZ):
	curl --silent --show-error --location --output $@ $(gtf_URL)

# Download the compressed file ($@ means target of rule)
$(fasta_GZ):
	curl --silent --show-error --location --output $@ $(fasta_URL)

# Decompress, but don't throw away the .gz file so make doesn't try to remake it
# later.  ($< means first prerequisite of rule)
$(gtf): $(gtf_GZ)
	pigz --decompress --to-stdout $< > $@

# Decompress, but don't throw away the .gz file so make doesn't try to remake it
# later.  ($< means first prerequisite of rule)
$(fasta): $(fasta_GZ)
	pbgzip -d -c $< > $@

$(genes_summary): $(gtf)
	agat_sp_statistics.pl --gff $< --output $@

$(genome_summary): $(fasta)
	seqkit stats $< > $@
