# Convert Markdown into HTML, preview, and publish

## Get the slidefactory container image

The slides are built with
[slidefactory](https://github.com/csc-training/slidefactory) and its `eurocc`
theme. Pull the container image, e.g. to `$HOME/bin`:

```bash
apptainer pull $HOME/bin/slidefactory.sif docker://ghcr.io/csc-training/slidefactory:3.7.0
```

## Build the slides

Go to the `_slides` directory of your clone of
`https://github.com/csc-training/csc-env-eff` and run:

- Self-contained HTML (images and other resources embedded):

  ```bash
  $HOME/bin/slidefactory.sif slides --theme eurocc --format html-embedded 01_my_lecture.md
  ```

- Regular HTML (needs internet access to display):

  ```bash
  $HOME/bin/slidefactory.sif slides --theme eurocc --format html 01_my_lecture.md
  ```

- PDF:

  ```bash
  $HOME/bin/slidefactory.sif slides --theme eurocc --format pdf 01_my_lecture.md
  ```

To build the whole slide deck, add your page to the top of the Makefile at
`csc-env-eff/_slides/Makefile` and run `make` (PDFs) or `make intoAllas`
(self-contained HTML files, uploaded to Allas). If `slidefactory.sif` is not
in your `PATH`, run e.g. `make SLIDEFACTORY=$HOME/bin/slidefactory.sif`.

The title slide is generated from the front matter of the file:

```yaml
---
title: "My lecture"
license: by-sa
license-note: "All materials (c) 2020-2026 by CSC – IT Center for Science Ltd. This work is licensed under a Creative Commons Attribution-ShareAlike 4.0 Unported License."
lang: en
---
```

> Note, publish just the HTML files.

## Speed up testing how the slides look like directly from Puhti

Start a local HTTP server in Puhti and access slides with your browser:

1. Go to the directory with HTML files and run command:

   ```
   python3 -m http.server 80XX
   ```

   where XX is some random number. If the port is already in use, choose
   another one. Note that this example works with default system python, so
   make sure that you are not using any Tykky or other Python environment.
   **Note, this is an unencrypted link, don't view anything private!**
2. Launch another SSH session with local port forwarding:

   ```
   ssh -L 80XX:localhost:80XX <username>@puhti-login12.csc.fi
   ````

   where XX is the port from step 1 and login node name must also match with
   the command in step 1.
3. Open up the page in your local browser using URL `http://localhost:80XX`.
4. When done, please remember to shut down the server and release the port
   (ctrl-c in the python3 screen)!

## Publish HTML files in Allas

1. [Initialize Allas access](https://docs.csc.fi/data/Allas/using_allas/a_commands/)
   with:

   ```bash
   module load allas
   allas-conf project_2001659
   ```

2. Publish your slides:
   - Note, `a-publish` is recursive, so if you want only some subfolder, `cd`
     there first. Leave the *CSC_training* bucket for the full repository and
     master branch only.

     ```bash
     a-publish -b test-csc-env 0X_cool_chapter.html
     ```

   - `a-publish` will echo the URL, which in this case would be
     `https://a3s.fi/my-csc-env/0X_cool_chapter.html`.

## Link the files in eLena

To nicely link the files in eLena, choose "+Add an activity or resource" >
URL > Write the name "Slides: Topic name" and copy the Allas URL for the
slides. You can add in the Description the link to the GitHub page also.
Then, under "Appearance", choose "display" = embed.
