## Islandora Oral History Solution Pack Documentation Table of Contents - Release 7.x-1.10

* [Overview](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/blob/7.x/README.md)
* [Installation](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/blob/7.x/README.md#installation)

### Configuring Solr

After installing the required modules, Solr must be modified so that transcripts can be indexed. 

* [Indexing transcript content in Solr](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/wiki/Configuration:--Basic-Indexing-of-transcripts-in-Solr)
* If you are having trouble indexing Oral Histories in Solr, you may wish to use the Test Solr Response Helper Script in the  ``extras/`` directory. [There are instructions for using this script](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/wiki/Extras:-Test-Solr-Response-script) 
* Note: If you are editing files via the Transcripts UI editor, it will take a few seconds for Solr to index that content and for it to appear.

### Module Administration

* [Administrative Settings](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/wiki/Administrative-Settings)


### Content and Ingesting

* [Supported Audio and Video File Formats](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/wiki/Supported-Audio-and-Video-File-Formats)
* [About Transcript Files and the OH Solution Pack](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/wiki/About-Transcript-Files-and-the-OH-Solution-Pack)
* [Using Third Party Applications to Create Transcripts](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/wiki/Using-Third-Party-Applications-to-create-Ingest-Transcripts)


### Theming the Player

* The module includes bootstrap files in ``islandora_oralhistories.info`` so that the Transcript UI viewer will work for non-bootstrap themes out of the box. However, if you are using a vanilla bootstrap theme (or a theme based off of a vanilla bootstrap theme) and are experiencing trouble relating to version conflicts or some as of yet unforeseen issue, you can likely delete ``bootstrap/css/oh-bootstrap-all.css`` and ``bootstrap/js/bootstrap.min.js`` from the ``oralhistories.info`` file.

#### Ingest behaviour for XML vs WEBVTT transcripts

The following diagram depicts the two possible ingest workflows of transcripts, using either xml or vtt format and the resulting functionality.
[![ingest workflows](https://user-images.githubusercontent.com/2915770/26939917-d924ba26-4c46-11e7-8191-2074a0907841.png)](https://user-images.githubusercontent.com/2915770/26939917-d924ba26-4c46-11e7-8191-2074a0907841.png)

[Sample MEDIATRACK datastreams](https://github.com/Islandora-Labs/islandora_solution_pack_oralhistories/wiki/MEDIATRACK)

### Using the Oral Histories SP within the Islandora Ecosystem

- TRANSCRIPT DSID
- Workarounds if you use vtt only. xml option

### Resources

These pages may be useful for some. 

* [How is this module tested?](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/wiki/How-is-this-module-tested%3F)
* [WebVTT Validator](https://github.com/annevk/webvtt) - Useful tool to validate your mediatrack files.  A [demo](https://quuz.org/webvtt/) is also available. Note: Validator may or may not be up to date with current WebVTT specification.
* [Code4Lib Article](http://journal.code4lib.org/articles/12176)
* [IslandoraCon Presentation](https://tspace.library.utoronto.ca/handle/1807/76733)
* [Sample, single-tier XML transcript with a sole speaker](https://github.com/digitalutsc/testing/blob/master/OH%20testing%20objects/flyingfarmertranscriptsingletier.xml)
* [Sample, multi-tier XML transcript with multiple speakers](https://github.com/digitalutsc/testing/blob/master/OH%20testing%20objects/flyingfarmertranscriptsmultispeakermultitier.xml)