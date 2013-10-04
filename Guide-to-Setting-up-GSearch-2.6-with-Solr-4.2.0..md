# Install Solr 4.2.0
Download [Solr 4.2.0](http://archive.apache.org/dist/lucene/solr/4.2.0/solr-4.2.0.tgz) to /opt 

Make a symbolic link to the solr directory such that /opt/solr => /opt/solr-4.2.0

```
ln -s /opt/solr/solr-4.2.0 /opt/solr
```

Add the following XML file to $FEDORA_HOME/tomcat/conf/Catalina/localhost/solr.xml

```XML
<?xml version="1.0" encoding="UTF-8"?>
<Context docBase="/opt/solr/dist/solr-4.2.0.war" debug="0" crossContext="true">
  <Environment name="solr/home" type="java.lang.String" value="/usr/local/fedora/solr" override="true"/>
</Context>
```

Copy over the default configuration files for "collection1" from /opt/solr/example/solr/collection1 to $FEDORA_HOME/solr

```
cp -r /opt/solr/example/solr/collection1 $FEDORA_HOME/solr/
```

# Update the solr schema.xml
First backup the existing Schema, for reference incase any problems occur.

```
cp schema.xml schema.xml.bak 
```

# Install GSearch 2.6
Place the GSearch 2.6 [fedoragsearch.war](http://downloads.sourceforge.net/fedora-commons/fedoragsearch-2.6.zip) file in $FEDORA_HOME/tomcat/webapps

Navigate to $FEDORA_HOME/tomcat/webapps/fedoragsearch/FgsConfig.

```
cd $FEDORA_HOME/tomcat/webapps/fedoragsearch/FgsConfig
```

Backup the basic properties file, for reference incase any problems occur.

```bash
cp fgsconfig-basic.properties fgsconfig-basic.properties.bak 
```

Modify the basic properties file as needed be sure that the following properties are set correctly:
__&lt;path to fedora home&gt;__ should be the absolute path to your $FEDORA_HOME directory typically __/usr/local/fedora__.

```
configDisplayName=configDemoOnSolr
local.FEDORA_HOME=<path to fedora home> 
indexEngine=Solr
indexDir=${local.FEDORA_HOME}/solr/collection1/data/index
indexBase=http://localhost:8080/solr 
indexingDocXslt=foxmlToSolr    
```

Run the following commands: 

```bash
ant generateIndexingXslt
ant -f fgsconfig-basic.xml
```


# FAQ

## Couldn't Access http://<sitename>:8080/fedoragsearch/solr

/usr/local/fedora/tomcat/webapps/fedoragsearch/WEB-INF/classes/fgsconfigFinal/index/FgsIndex/foxmlToSolr.xslt was not present and it is the "default" solr xslt now in gsearch 2.6.

Please read over sort out this issue see [Install GSearch](#install-gsearch-26)

```
cd $FEDORA_HOME/tomcat/webapps/fedoragsearch/FgsConfig 
ant generateIndexingXslt
ant -f fgsconfig-basic.xml
```

## When visiting http://<sitename>:8080/fedoragsearch/rest?operation=updateIndex the following error appears.

Thu Oct 03 13:33:09 UTC 2013 IndexReader open error indexName=FgsIndex : ; nested exception is: org.apache.lucene.store.NoSuchDirectoryException: directory '/usr/local/fedora/solr/data/index' does not exist


Check the basic properties file as needed be sure that:

```
indexDir=${local.FEDORA_HOME}/solr/collection1/data/index 
```