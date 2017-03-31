When a WebVTT file is uploaded as the transcript file, an XML datastream is created for Solr indexing purposes.  In order to facilitate basic indexing of the WebVTT content, follow steps below. The example paths are based off of those found in the development VM created by [islandora_vagrant](https://github.com/Islandora-Labs/islandora_vagrant). Paths on your system may vary depending on your Islandora environment. As Islandora setups vary, please seek the assistance of your local system administrator and Solr expert.

1. Edit `foxmlToSolr.xslt`, located in `/var/lib/tomcat7/webapps/fedoragsearch/WEB-INF/classes/fgsconfigFinal/index/FgsIndex/`.  Add the following lines at the end of the other `<xsl:include/>` elements:

```<xsl:include href="/var/lib/tomcat7/webapps/fedoragsearch/WEB-INF/classes/fgsconfigFinal/index/FgsIndex/islandora_transforms/vtt_solr.xslt"/>```
The path to `foxmlToSolr.xslt` may vary depending on your deployment.  For testing on islandora_vagrant, it will be located in `/var/lib/tomcat7/webapps/fedoragsearch/WEB-INF/classes/fgsconfigFinal/index/FgsIndex`.

2. Also edit the following line to ensure that TRANSCRIPT is not edited when the mimetype is vtt

    ```
    <xsl:when test="@CONTROL_GROUP='M' and @ID='TRANSCRIPT' and foxml:datastreamVersion[last()][@MIMETYPE='text/vtt']">  </xsl:when>     
    ```

3. Copy the XML below into a new file vtt_solr.xslt and place this file in the `islandora_transforms` directory located at 

``/var/lib/tomcat7/webapps/fedoragsearch/WEB-INF/classes/fgsconfigFinal/index/FgsIndex/islandora_transforms/``.  
```
<?xml version="1.0" encoding="UTF-8"?>
<!-- ORALHISTORIES TRANSCRIPT -->
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform" xmlns:foxml="info:fedora/fedora-system:def/foxml#" xmlns:dcterms="http://purl.org/dc/terms/">
  <xsl:template match="foxml:datastream[contains(@ID, 'INDEXMEDIATRACK') or contains(@ID, 'INDEXTRANSCRIPT')]/foxml:datastreamVersion[last()]" name="index_VTT">
    <xsl:param name="prefix">vtt_</xsl:param>
    <xsl:param name="content"/>    
    <field>
      <xsl:attribute name="name">
        <xsl:value-of select="concat($prefix, 'content')"/>
      </xsl:attribute>
      <xsl:value-of select="$content"/>
     </field>     
  </xsl:template>
</xsl:stylesheet>
```
4. Restart tomcat

 ```
 > sudo service tomcat7 stop
 > sudo service tomcat7 start
 ```

Note that you will still need to configure the Islandora Solr module to search new indexed fields.