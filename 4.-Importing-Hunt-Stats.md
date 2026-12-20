# Importing Hunt Stats

The **Import Park / Reference hunts** screen lets you load the hunt counts you
already have on POTA, WWFF, SOTA, or WWBOTA into HunterLog. The imported counts
are shown beside references in the main spot grid. This import is for hunt
counts; it does not import your ADIF log.

## Open the import screen

Open the **STATS** menu and choose **Import Park / Reference hunts**. The modal
contains:

- A program dropdown for **POTA**, **WWFF**, **SOTA**, and **WWBOTA**.
- A step-by-step guide for downloading that program's hunter CSV. Use the
  back/next arrow buttons to move through the guide; some steps include example
  screenshots.
- A file area where you can drag and drop the downloaded CSV, or choose
  **browse** to select it.
- **Import** and **Close** buttons, a progress bar, and an import-success
  message when the import completes.

## Download and upload a CSV

1. Select the program in the dropdown and follow the steps shown in the modal
   to download your hunter CSV from that program's website.
2. Drag the CSV into the file area, or click **browse** and select it. You can
   also drop a file directly into the modal.
3. Check that the selected filename is the intended CSV, then click **Import**.
   To remove the selected file and choose another, click the trash button next
   to its name.
4. Wait for the progress bar and **Import Successful** message. Click **Close**
   when finished, or add another file to start another import.

The modal can identify the program from the CSV filename when it is dropped or
selected. It recognizes POTA files beginning with `hunter_parks`, WWFF files
beginning with `logsearch`, SOTA filenames containing `_chaser_`, and WWBOTA
files beginning with `WWBOTA_Hunter_Log`. If the filename does not match, select
the program manually before importing. Import one CSV at a time.

## What the import does

HunterLog reads the selected CSV and updates the hunt count for each reference
in the local database. Reference-hunt imports do not download park data. The
POTA `hunter_parks.csv` file comes from the **Export CSV** button on your POTA
My Stats page; importing it updates the POTA park hunt counts to those in the
file. Re-import a newly exported CSV to refresh those counts.

The CSV needs to be the hunter export for the selected program. If an import
does not complete successfully, verify that you downloaded the right file and
try again. POTA park stats and hunt counts are conveniences in HunterLog; the
authoritative stats remain on the program's website.
