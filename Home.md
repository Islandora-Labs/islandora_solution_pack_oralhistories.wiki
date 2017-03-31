## Islandora Oral History Solution Pack Documentation

An overview of the Islandora Oral History Solution Pack can be found in the [readme file of the repository](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/blob/7.x/README.md) including instructions for basic [installation](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/wiki/Installation) of the module. 

### Configure Solr

Configuration of the Oral History Solution Pack includes [updating Solr to index XML transcript content](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/wiki/Configuration:--Basic-Indexing-of-transcript-XML-in-Solr) and/or [updating Solr to index WebVTT transcript content](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/wiki/Configuration:-Indexing-WebVTT-files). If you are having trouble updating your Solr index, you may wish to use the [Test Solr Response Helper Script](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/wiki/Extras:-Test-Solr-Response-script) in the  ``extras/`` directory.

### Adopt non-bootstrap themes for use by the viewer

If you are using non bootstrap theme, then include
        > (in islandora\_oralhistories.info)

    -   stylesheets\[all\]\[\] = bootstrap/css/oh-bootstrap-all.css

    -   scripts\[\] = bootstrap/js/bootstrap.min.js


### Administrator Documentation

[Introduction for Administrators](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/wiki/Introduction-for-Administrators)

[Generating Transcripts](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/wiki/Generating-Transcripts) 

[Converting tab delimited/text files created in Transcription Software into XML](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/wiki/Converting-tab-delimited-text-files-created-in-Transcription-Software-into-XML)

[Final Ingest Package](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/wiki/Final-Ingest-Package)

### Front-End User Documentation

[Introduction for Users](https://github.com/digitalutsc/islandora_solution_pack_oralhistories/wiki/Introduction-for-Users)