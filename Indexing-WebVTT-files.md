### DRAFT

When a WebVTT is uploaded as the transcript, an XML datastream is created for Solr indexing purposes.  In order to facilitate indexing, follow the following steps:

1. 
**foxmlToSolr.xslt**

<xsl:include href="/var/lib/tomcat7/webapps/fedoragsearch/WEB-INF/classes/fgsconfigFinal/index/FgsIndex/islandora_transforms/vtt_solr.xslt"/>`

To tell not to try to index TRANSCRIPT if mimetype is vtt      

```
    <xsl:when test="@CONTROL_GROUP='M' and @ID='TRANSCRIPT' and foxml:datastreamVersion[last()][@MIMETYPE='text/vtt']">
          </xsl:when>     

```

**Vtt_solr.xslt**
(Currently we are just putting into a single variable.  It is xml, we can parse it as required.)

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
