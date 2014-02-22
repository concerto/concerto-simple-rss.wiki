http://rss.slashdot.org/Slashdot/slashdot

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet version="1.0" 
   xmlns:xsl="http://www.w3.org/1999/XSL/Transform" 
   xmlns:fn="http://schemas.concerto-signage.org/functions" 
   exclude-result-prefixes="fn">
<xsl:output method="html"/>
  <xsl:template match="/">
    <xsl:apply-templates select="//item"/>
  </xsl:template>

  <xsl:template match="item">
    <content-item>
      <h1><xsl:value-of select="title"/></h1>
      <xsl:value-of disable-output-escaping="yes" 
         select="fn:replace(description, '&amp;lt;p&amp;gt;&amp;lt;div class=&quot;share_submission&quot;.+', '&lt;/description&gt;')"/>
    </content-item>
  </xsl:template>
</xsl:stylesheet>
```