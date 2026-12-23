LECTURES= \
00_study_tips.md \
00_account_and_project.md \
01_logging_in.md \
02_environment.md \
03_disk_areas.md \
04_modules.md \
05_batch_jobs.md \
06_understanding_usage.md \
07_allas.md \
08_datamigration_io.md \
09_installing.md \
10_singularity.md \
11_speed_up_jobs.md \
csc-env.md
# csc-env.md creates the index for allas

# slidefactory container image, https://github.com/csc-training/slidefactory
# Get it with: apptainer pull slidefactory.sif docker://ghcr.io/csc-training/slidefactory:3.7.0
SLIDEFACTORY=slidefactory.sif   # Assumes the image is in PATH; otherwise give the full path
THEME=eurocc

HTMLS:=$(patsubst %.md,%.html,$(LECTURES))
# Every .md file in this directory, including ones not in LECTURES
ALL_HTMLS:=$(patsubst %.md,%.html,$(wildcard *.md))
PDFS:=$(patsubst %.md,%.pdf,$(LECTURES))

# Default: build HTML from every .md file (add -j4 to run in parallel)
html: $(ALL_HTMLS)

# Build a PDF of each lecture
pdf: $(PDFS)

# slidefactory names embedded output *.embedded.html; rename it to *.html
%.html:%.md
	$(SLIDEFACTORY) slides --theme $(THEME) --format html-embedded $<
	mv $*.embedded.html $@

%.pdf:%.md
	$(SLIDEFACTORY) slides --theme $(THEME) --format pdf $<

.PHONY: html pdf intoAllas clean

# Note, set up allas-conf first!
intoAllas: $(HTMLS)

	a-put -n --override -b CSC_training $(HTMLS)

clean:
	-/bin/rm -f $(ALL_HTMLS) $(PDFS) *.embedded.html *~
