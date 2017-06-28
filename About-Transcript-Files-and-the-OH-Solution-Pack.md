The Oral History module supports two types of transcript files on ingest, either WebVTT format, or a custom XML format. The Oral History module does not support transcripts with the following

* In-text markup (such as html styling)
* Overlapping tiers

## XML Format

## Overall XML structure of a transcript
<cues>
    <!-- If the entire transcript has one speaker only, use 'solespeaker' element.
         Then skip 'speaker' element in 'cue' element level. But DO NOT use them in both places.
         If 'solespeaker' element presents in the document, following 'speaker' elements will be ignored. -->
    <solespeaker>One Speaker</solespeaker>
    <cue>
        <speaker>Different Speaker</speaker>
        <!-- 'start' and 'end' elements are start time and end time in seconds for the cue. -->
        <start>0.000</start>
        <end>12.124</end>
        <!-- 'transcript' and/or 'translation' are default content tiers of the cue.
              Extra tier(s) can be added as long as they are listed in the configuration page.
             'transcript' element is required if 'Enable captions/subtitles display' is configured to be true. -->
        <transcript>This is the transcript text content.</transcript>
        <translation>This is the annotation content.</translation>
    </cue>

    <!-- add more cues with above structure.-->

</cues>






## Recording speakers in the transcript

* If only one person speaks throughout the interview, you do not have to add the stamp to each time cue. Just indicate the speaker at the beginning. For a sample XML transcript with a single tier and single speaker, [visit our testing repository](https://github.com/digitalutsc/testing/blob/master/OH%20testing%20objects/flyingfarmertranscriptsingletier.xml).

* If multiple people speak throughout the interview, declare a speaker for each time cue. An example is provided, and the issue of speakers described in more detail [in the readme for the module](https://github.com/digitalutsc/islandora_solution_pack_oralhistories#transcript-file-formats). 

## Multi-tiered transcripts

Tiers are additional layers of information that can be added to your transcript that aren’t transcribed information. This can include translations, transliterations, annotations, and so on.

## Software for Producing Transcripts

Note that these instructions may not always be entirely up to date, and edits are welcome. This reflects our experiences of using the following software to produce transcripts. 

### Inqscribe

This software can be purchased with an academic or student discount. [*https://www.inqscribe.com/buy.html*](https://www.inqscribe.com/buy.html). 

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


### Audacity

Audacity is an open audio editing and recording program. Transcribing is possible in this program. You can transcribe the audio files as well as the audio from a video file (MOV/ MP4), but you will not be able to view the video in the process. This is a drawback if you believe there are important actions that need to be expressed in the text. Audacity is mainly a sound editing software, but it is possible to create a transcript in this program using the label feature. You can
transcribe the audio from a video MOV or MP4 file but, you will not be able to watch the video. Audacity is a free program and can be downloaded from [*http://www.audacityteam.org/download/*](http://www.audacityteam.org/download/).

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

### YouTube

YouTube allows transcripts to be created for uploaded videos. The transcripts can be downloaded as .srt, .vtt and sbv files. As YouTube does not export transcripts as delimited files there is an added intermediate step of converting the file in OpenRefine. These can then be processed in openrefine to produce XML files.

### oTranscribe (BETA)

oTranscribe allows for the transcribing of recorded interviews. There is a [*web based*](http://otranscribe.com/) tool and a [*downloadable tool*](https://github.com/oTranscribe/oTranscribe). The downloadable tool takes some setup.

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

## Transforming to the target ingest format


What you need for the Ingest Final Package
==========================================

### In this Section:

-   [*Create MODS metadata*](#create-mods-metadata)

-   [*Ingest into Fedora*](#_r8p0qywqgjwh)

### Create MODS metadata

Create a table containing the metadata using google sheets

Follow the steps below to create MODS metadata pertaining to the video
file to be ingested into Islandora:

1.  Go to the Google Sheet:
    > [*https://docs.google.com/spreadsheets/d/16AyEKRdqaWWj9Yeo9prmvZiKNonDEJg9FI2hLF26ukE/edit?usp=sharing*](https://docs.google.com/spreadsheets/d/16AyEKRdqaWWj9Yeo9prmvZiKNonDEJg9FI2hLF26ukE/edit?usp=sharing).

2.  Make sure to create a copy of the spreadsheet to work on for each
    > metadata record created. To create a copy go to file&gt;create
    > a copy.

3.  Enter the appropriate metadata into the copy starting at line 2
    > overwriting the cells containing descriptions. Delete all metadata
    > in the following rows that do not pertain to your video or
    > audio recording.

4.  Save your file as a tab delimited format by going to File&gt;
    > Download as &gt; Tab-separated Variables (TSV)

### Convert Metadata table in MODS XML

1.  Open OpenRefine

2.  Click browse and select the metadata TSV file you are working with.
    > Click next&gt; Create Project.

3.  To begin the process of exporting the table to XML click
    > Export&gt; Templating. The Templating Export box will appear.

4.  Copy and paste the text below into your the Templating Export box.
    > Ensure that you match the appropropriate text to the input box
    > using the bold headers. Then click the Export button. Give file
    > the appropriate name and place in the appropriate directory.

**Prefix**

```xml
<mods xmlns="http://www.loc.gov/mods/v3" 
xmlns:mods="http://www.loc.gov/mods/v3"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:xlink="http://www.w3.org/1999/xlink">
```

**Row Template (IMPORTANT: replace sound\_recording with videorecording
if your oral history is a video)**

```xml
<titleInfo>
	<title>{{cells["Title"].value}}</title>
	<subTitle>{{cells["Subtitle"].value}}</subTitle>
</titleInfo>
<name type="personal">
	<namePart>{{cells["Name"].value}}</namePart>
	<role>
		<roleTerm authority="marcrelator" type="text">{{cells["Role of Name"].value}}</roleTerm>
	</role>
</name>
<name type="personal">
	<namePart>{{cells["Name2"].value}}</namePart>
	<role>
		<roleTerm authority="marcrelator" type="text">{{cells["Role of Name 2"].value}}</roleTerm>
	</role>
</name>
<typeOfResource></typeOfResource>
<genre/>
<originInfo>
	<dateIssued>{{cells["Date"].value}}</dateIssued>
	<publisher/>
	<place>
		<placeTerm authority="marccountry"/>
	</place>
	<place>
		<placeTerm type="text"/>
	</place>
</originInfo>
<language>
	<languageTerm authority="iso639-2b" type="code">{{cells["Language1"].value}}</languageTerm>
</language>
<language>
	<languageTerm authority="iso639-2b" type="code">{{cells["Language2"].value}}</languageTerm>
</language>
<language>
	<languageTerm authority="iso639-2b" type="code">{{cells["Language3"].value}}</languageTerm>
</language>
<abstract>{{cells["Description"].value}}</abstract>
<identifier/>
<physicalDescription>
	<form authority="marccategory">sound_recording</form>
	<extent/>
</physicalDescription>
<note/>
<subject>
	<topic>{{cells["Topic1"].value}}</topic>
	<topic>{{cells["Topic2"].value}}</topic>
	<topic>{{cells["Topic3"].value}}</topic>
	<topic>{{cells["Topic4"].value}}</topic>
	<geographic/>
	<temporal/>
	<hierarchicalGeographic>
		<continent>{{cells["Continent"].value}}</continent>
		<country>{{cells["Country"].value}}</country>
		<province>{{cells["Province"].value}}</province>
		<region/>
		<county/>
		<city>{{cells["City"].value}}</city>
		<citySection>{{cells["City Section"].value}}</citySection>
	</hierarchicalGeographic>
	<cartographics>
		<coordinates>{{cells["Coordinates"].value}}</coordinates>
	</cartographics>
</subject>undefined</mods>
```

**Row Separator**

none

**For Suffix**

```xml
</mods>
```

**Final Result**

```xml
<mods
	xmlns="http://www.loc.gov/mods/v3"
	xmlns:mods="http://www.loc.gov/mods/v3"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:xlink="http://www.w3.org/1999/xlink">
	<titleInfo>
		<title>Title of Oral History</title>
		<subTitle/>
	</titleInfo>
	<name type="personal">
		<namePart>Kim Day</namePart>
		<role>
			<roleTerm authority="marcrelator" type="text">Speaker</roleTerm>
		</role>
	</name>
	<typeOfResource>moving image</typeOfResource>
	<genre/>
	<originInfo>
		<dateIssued>2001-05-21</dateIssued>
		<publisher/>
		<place>
			<placeTerm authority="marccountry"/>
		</place>
		<place>
			<placeTerm type="text"/>
		</place>
	</originInfo>
	<language>
		<languageTerm authority="iso639-2b" type="code">fre</languageTerm>
	</language>
	<abstract>A description of the video goes here</abstract>
	<identifier/>
	<physicalDescription>
		<form authority="marccategory">sound_recording</form>
		<extent/>
	</physicalDescription>
	<note></note>
	<subject>
		<topic>cold</topic>
		<geographic/>
		<temporal/>
		<hierarchicalGeographic>
			<continent>North America</continent>
			<country>Canada</country>
			<province>Ontario</province>
			<region/>
			<county/>
			<city>Toronto</city>
			<citySection>Scarborough</citySection>
		</hierarchicalGeographic>
		<cartographics>
			<coordinates>43.787098, -79.185808</coordinates>
		</cartographics>
		<topic>winter</topic>
		<topic>city life</topic>
	</subject>
	<language/>
	<name type="personal">
		<namePart>Merle Haggard</namePart>
		<role>
			<roleTerm authority="marcrelator" type="text">Interviewer</roleTerm>
		</role>
	</name>
	<language>
		<languageTerm authority="iso639-2b" type="code">eng</languageTerm>
	</language>
</mods>
```

Ingest into Fedora
------------------

[*https://github.com/digitalutsc/fedora\_video\_ingesting*](https://github.com/digitalutsc/fedora_video_ingesting)

Ingest into Islandora through the interface - recommended file formats
and sizes

  **Document type**                               **Content types**   **Islandora accepted file formats**   **Size restrictions \***
  ----------------------------------------------- ------------------- ------------------------------------- --------------------------
  Oral history, digital storytelling, interview   audio recording     wav, mp3                              less than 200 mb
                                                  video recording     ogg, mp4, mov, qt, m4v, avi, mkv      less than 200 mb


### Converting tab delimited/text files created in Transcription Software into XML

The files created in transcription software must be converted into XML
to make it possible for ingest into Islandora. The resulting file will
be named TRANSCRIPT.xml.

**Parts of this Section:**

-   [***Simple XML Transcript Template***](#simple-transcript-xml-template)

-   [***Converting a Tab Delimited File Created in Inqscribe into XML***](#converting-a-tab-delimited-file-created-in-inqscibe-into-xml)

    -   [***Tools***](#tools)

    -   [***Converting the timestamps to seconds in Excel***](#converting-the-timestamps-to-seconds-in-excel)

    -   [***Steps to create XML from Inqscribe Tab Delimited File Using Open Refine***](#steps-to-create-xml-from-inqscribe-tab-delimited-file-using-open-refine)

-   **Optional: Validating transcripts using Oxygen XML Editor**

-   [***Converting a Tab Delimited File created in Audacity into XML***](#converting-a-tab-delimited-file-created-in-audacity-into-xml)

#### Simple Transcript XML Template

**The elements:**

-   cues

    -   cue

        -   speaker or solespeaker

        -   Start

        -   end

**Tiers (optional):**

-   Transcript

-   Translation

-   Annotation

Tiers are the additional pieces of information that you want to
associate with a start and end time and speaker in a transcript. Your
oral history might have transcriptions only, so you would then add the
&lt;transcript&gt; element into your TRANSCRIPT.xml. They might have
transcriptions and translations in which case you would add both the
&lt;transcript&gt; and &lt;translation&gt; element into your
TRANSCRIPT.xml. If a tier exists in the transcript, they always need to
appear in every cue and they always need to be in the same order.

If an oral history only has one speaker for the entire clip use only
solespeaker. If there are multiple speakers, use the speaker element.
Solespeaker and speaker should never appear together in the same
transcript.

**Example**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<cues>
	<!-- If the entire transcript has one speaker only, use 'solespeaker' element. Then skip 'speaker' element in 'cue' element level. But DO NOT use them in both places. If 'solespeaker' element presents in the document, following 'speaker' elements will be ignored. -->
	<solespeaker>One Speaker</solespeaker>
	<cue>
		<speaker>Different Speaker</speaker>
		<!-- 'start' and 'end' elements are start time and end time in seconds for the cue. -->
		<start>0.000</start>
		<end>12.124</end>
		<!-- 'transcript' and/or 'annotation' are default content tiers of the cue. Extra tier(s) can be added as long as they are listed in the configuration page. 'transcript' element is required if 'Enable captions/subtitles display' is configured to be true. -->
		<transcript>This is the transcript text content.</transcript>
		<annotation>This is the annotation content.</annotation>
	</cue>
	<!-- add more cues with above structure.-->
</cues>
```

### Converting a Tab Delimited File created in Inqscibe into XML

#### Tools

There are two tools needed for this conversion

Excel

OpenRefine [*http://openrefine.org/*](http://openrefine.org/)

[*http://digitalscholarship.utsc.utoronto.ca/projects/content/blogs/converting-spreadsheets-modsxml-using-open-refine*](http://digitalscholarship.utsc.utoronto.ca/projects/content/blogs/converting-spreadsheets-modsxml-using-open-refine)

**Important:** Use UTF-8 Unicode as your text encoding format! You can
make sure you do this when you import the data into Excel.

#### Converting the timestamps to seconds in Excel

**Only use these steps for Inqscribe Transcripts**

The islandora oral histories solution pack reads time as seconds.
Instead of 00:00:23.10 it would need 23.1. To change the timestamp
follow these steps:

1.  Open Excel then go to File&gt; Open and select the transcript file you are working with and click open.

2.  The Text Import Wizard will open. Click the next button until you get to step 3 of 3 then click Finish.

3.  Remove all unicode encoded characters you see within the spreadsheet ex. Ôªø.

4.  Rename the IN column START and the OUT column END.

5.  Insert two new columns one following the IN column and one following the OUT column. Call the two new columns IN and OUT. This step can be seen below.

![Conversion Excel Image 11](https://cloud.githubusercontent.com/assets/2915770/24310879/fac3cbc0-10a7-11e7-948a-ea00703d584c.png)

6.  You will now convert the time in the START and END columns into seconds. To do this insert the formula =A2\*86400 into the new IN Column (B2) and the formula =C2\*86400 into the new OUT column (D2). See Figure (x) for example.

![Conversion Seconds Image 6](https://cloud.githubusercontent.com/assets/2915770/24310896/107a4ec6-10a8-11e7-9019-7af096c1b20d.png)

6.  At this stage you will copy down the formula you just inserted. To do this click the cell where you just entered the formula. Then bring your cursor to the bottom right corner of that cell until it turns into a solid black cross and then double click. The format of the IN and OUT columns should match figure (x) seen below.

![Conversion column Image 3](https://cloud.githubusercontent.com/assets/2915770/24310898/11f6be74-10a8-11e7-9ef3-d46cf972fc44.png)

7.  Save the file as a tab delimited file. Go to File&gt; Save As... Ensure that tab delimited file is selected in the format box and click save.

#### Steps to create XML from Inqscribe Tab Delimited File Using Open Refine

**(Only use these steps for Inqscribe transcripts)**

1.  Open OpenRefine

2.  Click the Browse button and select the file you are working with and click Next&gt;Create Project. Make sure the character encoding is UTF-8 in before creating the project.

3.  **Remove** the START column and the END column with the time format 00:00.0. To do this click the down arrow in the header of the column title then click Edit column&gt;Remove this column. See example below.

![Conversion openrefine Image 8](https://cloud.githubusercontent.com/assets/2915770/24310917/243c7ace-10a8-11e7-93c2-7dad7e4eeb9d.png)

4.  To begin the process of exporting the table to XML click Export&gt; Templating. The Templating Export box will appear.

5.  Copy and paste the text below into your the Templating Export box. Ensure that you match the appropropriate text to the input box using the bold headers as guides.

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

### Converting a Tab Delimited File created in Audacity into XML

**Follow these steps if you created a transcript using Audacity**

1.  Open OpenRefine

2.  Click the Browse button and select the file you are working with and click Next. Find the box labeled “line(s) as column headers” located at the bottom right of the screen and change 1 to 0. Click the Create Project button located at the top right of the screen. See example below.

![Conversion openrefine check Image 9](https://cloud.githubusercontent.com/assets/2915770/24310933/3950b484-10a8-11e7-8553-6c076182544d.png)

1.  We now need to create a new column for speaker name. The speaker name information will be contained in column 3. To create the new column click the down arrow next to the column 3 header then click Edit column&gt; Split into several columns…. A box titled split Column 3 into several columns. Change the Separator to : and click OK. An example can be seen below.

![Conversion openrefine split Image 5](https://cloud.githubusercontent.com/assets/2915770/24310886/01739ce8-10a8-11e7-8c3c-c9ddda424fb3.png)

1.  You now need to change the column headers. To do this click the down arrow beside the column headers then click Edit column&gt; Rename this column. Enter the new name and click OK. Please see example below. You new column headers should be:

    -   IN (Replacing Column 1)

    -   OUT (Replacing Column 2)

    -   SPEAKER (Replacing Column 3 1)

    -   TRANSCRIPT (Replacing Column 3 2)

![Conversion openrefine result Image 12](https://cloud.githubusercontent.com/assets/2915770/24310881/fc9b53e6-10a7-11e7-8522-0c654dc8f89a.png)


4.  To begin the process of exporting the table to XML click Export&gt; Templating. The Templating Export box will appear.

5.  Copy and paste the text below into your the Templating Export box. Ensure that you match the appropropriate text to the input box using the bold headers. Then click the Export button. Give file the appropriate name and place in the appropriate directory.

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

8.  The resulting XML file should have the structure seen below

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








