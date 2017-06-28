
File structure and naming conventions for batch ingest
------------------------------------------------------

The Islandora Oral Histories solution pack only permits batch ingest of
video files (not audio files) In order for files to be batch ingested,
they must follow a strict directory structure and naming conventions as
follows:

**Through the interface:**

**For Video Files**

I. Video file (Allowed file types: mp4, mpv, m4v, avi, mkv)

Ii. TRANSCRIPT.xml

Iii. MODS.xml

Iv. Thumbnail (Optional. Allowed file types: png, jpg)

**For Audio Files**

I. Audio file (Allowed file types: **wav mp3)**

Ii. TRANSCRIPT.xml

Iii. MODS.xml

Iv. Thumbnail (Optional. Allowed file types: png, jpg)

**Using the Fedora Video Ingesting Script:**

**For Video Files**

i. MOV video stitched original file

ii. MP4 (derivative of the original file)

iii. TRANSCRIPT.xml (optional)

iv. MODS.xml (metadata)

vi. TN.jpg (thumbnail)

**For Audio Files**

I. MP3, AIFF, WAV original file (it cannot be larger 1GB)

ii. TRANSCRIPT.xml (optional)

iii. MODS.xml

iv. TN.jpg (thumbnail)


Dimensions of thumbnail 640 × 360


### File Naming Conventions

All video and audio files should have the same name as the original video or audio file. Otherwise the files should be named:

-   TN.jpg - For the Thumbnail

-   TRANSCRIPT.xml - For the transcript

-   MODS.xml - For the Metadata

### Directory structure for batch ingest

> Create folders for each interview

**For video files only**

FOLDER\_FOR\_INGEST/

> Interview\_01/
>
> Interview\_01.mov
>
> Interview\_01.mp4
>
> TN.jpg
>
> MODS.xml
>
> Interview\_02/
>
> Interview\_02.mov
>
> Interview\_02.mp4
>
> TN.jpg
>
> MODS.xml
>
> Interview\_03/
>
> Interview\_03.mov
>
> Interview\_03.mp4
>
> TN.jpg
>
> MODS.xml

