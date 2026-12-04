# "?=" indicates that we should use $URL as defined before running this file.
# However, if that doesn't exist, use the indicated default
URL ?= https://ftp.ensemblgenomes.ebi.ac.uk/pub/release-63/bacteria/gtf/bacteria_14_collection/acidithiobacillus_ferrivorans_gca_001685225/Acidithiobacillus_ferrivorans_gca_001685225.ASM168522v1.63.gtf.gz

# Store just final filename (everything after last /) as own variable
GZ := $(notdir $(URL))

# Strip off trailing .gz to create GTF filename
GTF := $(GZ:.gz=)

SUMMARY := $(GTF:.gtf=)_summary.txt

# indicate rules that are just rules, not filenames to be created (otherwise
# a file named "all" in your directory would preempt running the "all" rule)
.PHONY: all clean distclean

all: $(SUMMARY)

# Download the compressed file ($@ means target of rule)
$(GZ):
	curl --silent --show-error --location --output $@ $(URL)

# Decompress, but don't throw away the .gz file so make doesn't try to remake it
# later.  ($< means first prerequisite of rule)
$(GTF): $(GZ)
	pigz --decompress --to-stdout $< > $@

$(SUMMARY): $(GTF)
	agat_sp_statistics.pl --gff $< --output $@
