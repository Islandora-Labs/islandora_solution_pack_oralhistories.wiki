When a WebVTT file is uploaded as the transcript file, an XML datastream is created for Solr indexing purposes.  In order to facilitate basic indexing of the WebVTT content, follow the following steps:

1. Add the following line to `foxmlToSolr.xslt` using your favorite text editor:
```<xsl:include href="/var/lib/tomcat7/webapps/fedoragsearch/WEB-INF/classes/fgsconfigFinal/index/FgsIndex/islandora_transforms/vtt_solr.xslt"/>```
     The path to `foxmlToSolr.xslt` may vary depending on your deployment.  For testing on islandora_vagrant, it will be located in `/var/lib/tomcat7/webapps/fedoragsearch/WEB-INF/classes/fgsconfigFinal/index/FgsIndex`.
2. To tell not to try to index TRANSCRIPT if mimetype is vtt

    ```
    <xsl:when test="@CONTROL_GROUP='M' and @ID='TRANSCRIPT' and foxml:datastreamVersion[last()][@MIMETYPE='text/vtt']">  </xsl:when>     
    ```

3. Copy the XML below into a new file vtt_solr.xslt and place this file in the `islandora_transforms` directory.  The path to this directory on your deployment may vary.   With islandora_vagrant, the path is ``/var/lib/tomcat7/webapps/fedoragsearch/WEB-INF/classes/fgsconfigFinal/index/FgsIndex/islandora_transforms/``.  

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
4. Restart Acpahe Tomcat.
    Depending on your deployment, the method for restarting Tomcat may vary.  When testing this module using isladora_vagrant, the following command will restart Tomcat:
``>sudo service tomcat7 restart``

5. Configure Islandora Solr advanced search as appropriate.