When using transcript XML for transcripts, you must set up Solr appropriately.  The following discussion provides steps for basic indexing of the transcripts in Solr and is meant as a guide. The example paths are based off of those found in the development VM created by [islandora_vagrant](https://github.com/Islandora-Labs/islandora_vagrant). Paths on your system may vary depending on your Islandora environment. As Islandora setups vary, please seek the assistance of your local system administrator and Solr expert.


1. Copy the XSLT file `xsl/or_transcript_solr.xslt` provided with Islandora Solution Pack Oral Histories into the proper location:

 ```
  > cd /var/lib/tomcat7/webapps/fedoragsearch/WEB-INF/classes/fgsconfigFinal/index/FgsIndex/islandora_transforms
  > cp  /var/www/drupal/sites/all/modules/islandora_solution_pack_oralhistories/xsl/or_transcript_solr.xslt ./
 ```
2. Edit `foxmlToSolr.xslt`, located in `/var/lib/tomcat7/webapps/fedoragsearch/WEB-INF/classes/fgsconfigFinal/index/FgsIndex/`.  Add the following lines at the end of the other `<xsl:include/>` elements:

 ```
 <!-- begin: islandora_solution_pack_oralhistories setup -->
 <xsl:include href="/var/lib/tomcat7/webapps/fedoragsearch/WEB-INF/classes/fgsconfigFinal/index/FgsIndex/islandora_transforms/or_transcript_solr.xslt"/>
<xsl:include href="/var/lib/tomcat7/webapps/fedoragsearch/WEB-INF/classes/fgsconfigFinal/index/FgsIndex/islandora_transforms/vtt_solr.xslt"/>
 <!-- end: islandora_solution_pack_oralhistories setup -->
 ```
3. Edit `/usr/local/solr/collection1/conf/schema.xml` and add the following dynamicField at the end of the other dynamicField elements:

 ```
 <!-- begin: islandora_solution_pack_oralhistories setup -->
 <dynamicField name="or_*" type="text" indexed="true" stored="true" multiValued="true"/>
 <!-- end: islandora_solution_pack_oralhistories setup -->
 ```
4. Restart tomcat

 ```
 > sudo service tomcat7 stop
 > sudo service tomcat7 start
 ```