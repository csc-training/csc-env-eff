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

TITLE=Title.pdf

PRESS=csc-env-press.pdf
HANDOUT=csc-env--handout.pdf

# slidefactory container image, https://github.com/csc-training/slidefactory
# Get it with: apptainer pull slidefactory.sif docker://ghcr.io/csc-training/slidefactory:3.7.0
SLIDEFACTORY=slidefactory.sif   # Assumes the image is in PATH; otherwise give the full path
THEME=eurocc

HTMLS:=$(patsubst %.md,%.html,$(LECTURES))
PDFS:=$(patsubst %.md,%.pdf,$(LECTURES))

all: $(PDFS)
	echo -c $(TITLE) -o $(PRESS) -h $(HANDOUT) -- $(PDFS)

# slidefactory names embedded output *.embedded.html; rename it to *.html
%.html:%.md
	$(SLIDEFACTORY) slides --theme $(THEME) --format html-embedded $<
	mv $*.embedded.html $@

%.pdf:%.md
	$(SLIDEFACTORY) slides --theme $(THEME) --format pdf $<

.PHONY: clean

# Note, set up allas-conf first!
intoAllas: $(HTMLS)

	a-put -n --override -b CSC_training $(HTMLS)

clean:
	-/bin/rm -f $(HTMLS) $(PDFS) $(PRESS) $(HANDOUT) *~

.PRECIOUS: %.html
