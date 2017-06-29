Transcripts can be produced in any application that can export delimited text files that can be manipulated to describe:

* A legible timecode that can be converted to seconds (for example 00:00:23.10 can be converted to 23.1, which is the required format for ingest)
* One or more speakers (optional)
* Plain text (UTF-8!)

## Software for Producing Transcripts

Note that these instructions may not always be entirely up to date, and edits are welcome. This reflects our experiences of using the following software to produce the XML transcript ingest format used by the Oral History module. In each case, the tool is used, and then a delimited file is exported and manipulated in [OpenRefine](http://openrefine.org/) to create the final ingest format. 

### Inqscribe

This software can be purchased with an academic or student discount. [https://www.inqscribe.com/buy.html](https://www.inqscribe.com/buy.html). 

[Jump to Inqscribe Overview](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/wiki/Using-Third-Party-Applications-to-create-Ingest-Transcripts#inqscribe-overview)

### Audacity

Audacity is an open audio editing and recording program. Transcribing is possible in this program. You can transcribe the audio files as well as the audio from a video file (MOV/ MP4), but you will not be able to view the video in the process. This is a drawback if you believe there are important actions that need to be expressed in the text. Audacity is mainly a sound editing software, but it is possible to create a transcript in this program using the label feature. You can
transcribe the audio from a video MOV or MP4 file but, you will not be able to watch the video. Audacity is a free program and can be downloaded from [http://www.audacityteam.org/download/](http://www.audacityteam.org/download/). 

[Jump to Audacity Overview](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/wiki/Using-Third-Party-Applications-to-create-Ingest-Transcripts#audacity-overview)

### YouTube

YouTube allows transcripts to be created for uploaded videos. The transcripts can be downloaded as .srt, .vtt and sbv files. As YouTube does not export transcripts as delimited files there is an added intermediate step of converting the file in OpenRefine. These can then be processed in openrefine to produce XML files.

### oTranscribe (BETA)

oTranscribe allows for the transcribing of recorded interviews. There is a [web based](http://otranscribe.com/) tool and a [downloadable tool](https://github.com/oTranscribe/oTranscribe). The downloadable tool takes some setup. 

[Jump to oTrascribe (BETA) Overview](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/wiki/Using-Third-Party-Applications-to-create-Ingest-Transcripts#otranscribe-beta-overview)

## Converting tab delimited/text files created in Transcription Software into XML

### Inqscribe 

This section describes the process of taking a tab delimited file and converting it into the XML ingest format, based on an Inqscribe workflow. Following these steps will result in files named TRANSCRIPT.xml. To perform these steps, you will need a spreadsheet software (such as excel) and Open Refine [*http://openrefine.org/*](http://openrefine.org/)

#### Converting timestamps

Inqscribe creates timecodes in a format 00:00:23.10, but the ingest format requires the format 23.1. 

1. Once the file has been imported, create new columns to accept the transformed time codes. The image below shows this step in Excel:

![Conversion Excel Image 11](https://cloud.githubusercontent.com/assets/2915770/24310879/fac3cbc0-10a7-11e7-948a-ea00703d584c.png)

2. Convert the existing timecodes into seconds by using a formula such as `=A2\*86400` in the new "IN" column and `=C2\*86400` in the new "OUT" column. The image below shows this step in Excel.

![Conversion Seconds Image 6](https://cloud.githubusercontent.com/assets/2915770/24310896/107a4ec6-10a8-11e7-9019-7af096c1b20d.png)

3. Copy the formula for the entire column. The format of the IN and OUT columns should match the image below.

![Conversion column Image 3](https://cloud.githubusercontent.com/assets/2915770/24310898/11f6be74-10a8-11e7-9ef3-d46cf972fc44.png)

4. Save this as a tab delimited file. Your second are now in the correct format. 

#### Processing a corrected tab delimited file to produce XML

1. Create a project with your corrected tab delimited file. Make sure the encoding is UTF-8.
2. Delete any extra time columns with the wrong format from the last step. The image below depicts this step.

![Conversion openrefine Image 8](https://cloud.githubusercontent.com/assets/2915770/24310917/243c7ace-10a8-11e7-93c2-7dad7e4eeb9d.png)

3. Export using the "templating" option, and in the export template box, copy and paste something like the following below: 

Ensure that you match the appropriate text to the input box using the bold headers as guides.

**prefix**

prefix

```xml
<?xml version="1.0" encoding="UTF-8"?>
<cues>
```

**row template (IMPORTANT: make sure your headers in your transcript
file match the headers in the row template!)**

```xml
<cue>
<speaker>{{cells["SPEAKER"].value}}</speaker>
<start>{{cells[“START"].value}}</start>
<end>{{cells[“END"].value}}</end>
<transcript>{{cells["TRANSCRIPT"].value}}</transcript>
</cue>
```

**Row template (Use this version If your transcript has tiers only)**

```xml
<cue>
<speaker>{{cells["INTERVIEWER"].value}}</speaker>
<start>{{cells["IN"].value}}</start>
<end>{{cells["OUT"].value}}</end>
<transcript>{{cells["TRANSCRIPT"].value}}</transcript>
<translation>{{cells["TRANSLATION"].value}}</translation>
<annotation>{{cells["ANNOTATION"].value}}</annotation>
</cue>
```

**row separator**

Make this box empty, remove any characters

**suffix**

```xml
</cues>
```

**Final Result**

The resulting file should match this format:

```xml
<cue>
<speaker>Dorjee Lhatoo</speaker>
<start>36.0</start>
<end>45.0</end>
<transcript> Poor company with me. She would pour me a glass, one sip and it goes right through, you see -</transcript>
</cue>

<cue>
<speaker>Interviewer2</speaker>
<start>46.0</start>
<end>49.0</end>
<transcript> [indiscernible] on fire. She sounds like great fun.</transcript>
</cue>

<cue>
<speaker>Dorjee Lhatoo</speaker>
<start>49.0</start>
<end>52.0</end>
<transcript> And then she used to bidi</transcript>
</cue>

<cue>
<speaker>Interviewer2</speaker>
<start>52.0</start>
<end>53.0</end>
<transcript> Oh!</transcript>
</cue>
```

### Audacity

In OpenRefine, you can also create a project based on the tab delimited export of an Audacity file. However, you may need to change the column header line to 0 (instead of 1). Here is an image depicting the creation of a project in Open Refine from an Audacity file:

![Conversion openrefine check Image 9](https://cloud.githubusercontent.com/assets/2915770/24310933/3950b484-10a8-11e7-8553-6c076182544d.png)

The speaker name must be added at column 3 and the appropriate information added by dividing data between columns (using the colon as a separator). See an image below of this process in OpenRefine. 

![Conversion openrefine split Image 5](https://cloud.githubusercontent.com/assets/2915770/24310886/01739ce8-10a8-11e7-8c3c-c9ddda424fb3.png)

Column header names must also be altered to match the export format. For example:

* IN (Replacing Column 1)
* OUT (Replacing Column 2)
* SPEAKER (Replacing Column 3 1)
* TRANSCRIPT (Replacing Column 3 2)

![Conversion openrefine result Image 12](https://cloud.githubusercontent.com/assets/2915770/24310881/fc9b53e6-10a7-11e7-8522-0c654dc8f89a.png)

As above, the data must be templated into XML. Below is an example of a template that can be used to create a transcript.

**prefix**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<cues>
```

**row template **

```xml
<cue>
<speaker>{{cells["SPEAKER"].value}}</speaker>
<start>{{cells[“START"].value}}</start>
<end>{{cells[“END"].value}}</end>
<transcript>{{cells["TRANSCRIPT"].value}}</transcript>
</cue>
```

**Row Template (Use only If your have transcript has tiers, change this
template to match what tiers you are using.)**

```xml
<cue>
<speaker>{{cells["INTERVIEWER"].value}}</speaker>
<start>{{cells["IN"].value}}</start>
<end>{{cells["OUT"].value}}</end>
<transcript>{{cells["TRANSCRIPT"].value}}</transcript>
<translation>{{cells["TRANSLATION"].value}}</translation>
<annotation>{{cells["ANNOTATION"].value}}</annotation>
</cue>
```

**row separator**

none

**suffix**

```xml
</cues>
```

The resulting XML file should have a structure like this:

**Final Result**

```xml
<cue>
<speaker>Dorjee Lhatoo</speaker>
<start>36.0</start>
<end>45.0</end>
<transcript> Poor company with me. She would pour me a glass, one sip and it goes right through, you see -</transcript>
</cue>

<cue>
<speaker>Interviewer2</speaker>
<start>46.0</start>
<end>49.0</end>
<transcript> [indiscernible] on fire. She sounds like great fun.</transcript>
</cue>

<cue>
<speaker>Dorjee Lhatoo</speaker>
<start>49.0</start>
<end>52.0</end>
<transcript> And then she used to bidi</transcript>
</cue>

<cue>
<speaker>Interviewer2</speaker>
<start>52.0</start>
<end>53.0</end>
<transcript> Oh!</transcript>
</cue>
```

Note that this process of taking a spreadsheet and templating a MODS file export can also be used to create MODS metadata from a spreadsheet. See for example [*http://digitalscholarship.utsc.utoronto.ca/projects/content/blogs/converting-spreadsheets-modsxml-using-open-refine*](http://digitalscholarship.utsc.utoronto.ca/projects/content/blogs/converting-spreadsheets-modsxml-using-open-refine) 

### Inqscribe Overview

#### A good transcript created in Inqscribe
```
[00:00:00.00] Daku Sherpa: The transcription text goes here on the
same line. Never start a new line or a new paragraph. Always have a
closing time stamp.[00:06:32.12]
[00:06:32.12] Interviewer: More transcription goes here. [00:09:10.45]
[00:09:10.45] No speaker: (Pause) Daku sips his drink. [00:20:11.15]
[00:20:11.15] Interviewer: So did you ever end up going back there? [00:25:10.45]
[00:27:11.15] Unknown: It's too cold there. [00:30:10.45]
```

#### The Inqscribe Window

![Inqscribe Image 2](https://cloud.githubusercontent.com/assets/2915770/24310655/2cce867e-10a7-11e7-86d7-87d4b7bd39e6.png)


1.  The video play window
2.  The buttons and tools used to start, stop and change the time in videos. You can choose a specific time through the timescale ruler. You are also able to use the slider to change the play rate making the video slower for transcription.
3.  The window where you type the physical transcription. Properly formatted timestamps are blue. If the timestamp is not blue that shows there is an error in formatting.

#### Steps for Creating a Transcript in Inqscribe
1.  Open the Inqscribe program.
2.  Drag and drop the video file that you want to transcribe into the grey box located on the top left of the program that reads “Drag a media file into this window”. For video use only .mov or .mp4 files.
3.  Before you begin to transcribe the video you must insert a timestamp. To do this go to Edit &gt; Insert Time (it will insert a timestamp in the format of \[hh:mm:ss.ss\]). You can also use the hotkey CMD + ; to insert the timestamp.
4.  Type your transcribed text
5.  Insert a timestamp at the end of the line of transcribed text by going to Edit &gt; Insert Time
6.  Repeat on new line to continue transcription.
7.  Optional: When recording the audio of multiple speakers you can create create snippets that insert the timestamp and speaker's name. This will also be useful to for inserted repeating block of text. To do this go to Edit &gt; Insert Snippet and a box titled “snippets” will appear. To add a new snippet to the list click the “edit…” button. To Insert a snippet into the transcript click the “insert…” button. The image of the snippet editor (figure x) can be seen below. Snippets are entered with the formula: {\$TIME} The text you want in the transcript. An example of a snippet that identifies the speaker is: {\$TIME} Speaker 1

![Inqscribe Snippets Image 10](https://cloud.githubusercontent.com/assets/2915770/24310686/4cc1f93e-10a7-11e7-8c5c-0a2ad621875e.png)


**Inqscribe transcription tips:**

* Changing the time in the timestamp is possible. As long as you maintain the correct format (Inqscribe highlights a valid timestamp in blue).
* You can adjust play rate if you need to listen to a speaker carefully

#### Steps for exporting your Inqscribe transcript as a tab delimited file

Export your completed transcript as a **tab delimited file**

1.  Save you work by going to file &gt; Save as. Save the interview transcript with the same filename as the Interview Video format and put it in the appropriate directory and file folder.
2.  Go to File &gt; Export &gt; Tab-delimited text. The Export Settings box will open (see figure below)
3.  Ensure that the “Export Out Points” and the “Export Speaker Names” boxes are checked. In addition ensure that the Speaker Name Delimiter box has a : )See below for example).

![Inqscribe Export Image 4](https://cloud.githubusercontent.com/assets/2915770/24310710/61630234-10a7-11e7-9eb8-35bfdeffaae7.png)

4.  Input the name of your file the Target box. Use the choose… button to select the appropriate file folder directory. Then click Export.

#### Creating Snippets for Shortcuts to Create Transcripts:

In the transcript example below there are multiple speakers. The snippet
feature helps the transciber keep track of all the possible speaker
names.

![Inqscribe Window Image 7](https://cloud.githubusercontent.com/assets/2915770/24310739/73d2cfd0-10a7-11e7-8d3e-57c2a2a8274c.png)

[Back to Software Overview](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/wiki/Using-Third-Party-Applications-to-create-Ingest-Transcripts#software-for-producing-transcripts)

### Audacity Overview

#### The Audacity Window

![Audacity Window Image 0](https://cloud.githubusercontent.com/assets/2915770/24310752/82d03ba8-10a7-11e7-860e-e0ffa2c26c1f.png)

1.  The playback controls to start and stop the audio.
2.  The magnifying glass to zoom in and out of the track. This is a very important feature because you will need to zoom in to fit in all of your labels.
3.  The playback speed control slider. Use this tool to speed up or slow down audio during transcription.
4.  The Track Pane. This pane will show you where you are in the interview. Click and drag to highlight a portion of audio you want to listen to or label.
5.  The Label Pane. This is where you enter the transcription text as labels.

#### Steps for Generating the Transcript In Audacity

1.  Open Audacity on your computer.
2.  Open the file you are transcribing by going to File&gt; Open and select the file from your directory. The track will open in the program.
3.  In Audacity you can select a section of the track to annotate. First zoom in using the magnifying glass (This is an important step as it will allow your labels to fit on the track). Then select part of the tract by clicking the start of where you want to begin your annotation and drag the cursor to the end (see example below).
![Audacity Select Image 13](https://cloud.githubusercontent.com/assets/2915770/24310765/8f61a05a-10a7-11e7-8658-0cd881a71de1.png)
4.  Listen to the selected audio by using the playback controls. If necessary you can slow down the audio using the slider.
5.  Add the label by going to Tracts&gt; Add Label at Selection (or use the hotkey ctrl + b (Windows)/ cmd + b (mac)). Note that the program automatically generates the time stamps.
6.  Input the text into the label. Remember to record the speaker's name using the proper format of Speaker's Name: What they are saying. Please see below for an example.
![Audacity Label Image 1](https://cloud.githubusercontent.com/assets/2915770/24310778/9c2b4962-10a7-11e7-89dc-b440203d6e90.png)
7.  When you have finished transcribing the audio you can read the transcript as a whole by going to Tracts&gt; Edit Labels… Here you can correct text. Note you will not be able to listed to the audio while this window is open. It is good practice to review the labels while listening to the audio once the transcript is complete to ensure it is error free.
8.  When you are finished Make sure you save your work by going to File &gt; Save Project As…
9.  Export the transcript by going to File&gt; Export Labels. Save the file with same name as the original audio/video, but with the extension .txt.


[Back to Software Overview](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/wiki/Using-Third-Party-Applications-to-create-Ingest-Transcripts#software-for-producing-transcripts)

### oTranscribe (BETA) Overview

**Sample text-based output**

0:01 old and in the way

0:24 they'll never care about you

0:31 once I hear tell he was happy

0:38 good time

0:44 looking back to a better day

**Sample oTranscribe (json) format**

```json
{  
   "text":" <p data-l10n-id=\"\"><span class=\"timestamp\" data-timestamp=\"0:01\" contenteditable=\"false\">0:01</span> old and in the way<br></p><p data-l10n-id=\"\"><span class=\"timestamp\" data-timestamp=\"0:24\" contenteditable=\"false\">0:24</span> they'll never care about you <br></p><p data-l10n-id=\"\"><span class=\"timestamp\" data-timestamp=\"0:31\" contenteditable=\"false\">0:31</span> once I hear tell he was happy<br></p><p data-l10n-id=\"\"><span class=\"timestamp\" data-timestamp=\"0:38\" contenteditable=\"false\">0:38</span> good time<br></p><p data-l10n-id=\"\"><span class=\"timestamp\" data-timestamp=\"0:44\" contenteditable=\"false\">0:44</span> looking back to a better day<br></p>\n <p><br></p><p>\n </p>",
   "media-source":""
}
```
[Back to Software Overview](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/wiki/Using-Third-Party-Applications-to-create-Ingest-Transcripts#software-for-producing-transcripts)

