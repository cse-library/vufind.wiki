1. Import index from Koha: 
* In Koha:
export PERL5LIB=/usr/share/koha/lib:$PERL5LIB
export KOHA_CONF=/etc/koha/sites/library/koha-conf.xml  
/usr/share/koha/bin/export_records.pl --format=xml  --filename="koha.xml"
* In Vufind:
cp $VUFIND_HOME/import/marc_local.properties $VUFIND_LOCAL_DIR/import/
vi $VUFIND_LOCAL_DIR/import/marc_local.properties 
----#collection = "collection"
----institution = "My University"
----#building = "Library A"
----id = 999c, first
./import-marc.sh $VUFIND_HOME/import/koha.xml 
Select Koha ILS Driver in $VUFIND_LOCAL_DIR/config/vufind/config.ini
vi $VUFIND_LOCAL_DIR/config/vufind/config.ini
----[Catalog]
----driver = "Koha"
Change your Koha.ini file to reflect your Koha.
vi $VUFIND_LOCAL_DIR/config/vufind/Koha.ini
----[Catalog]
----host        = 172.120.0.31
----port        = 3306
----username    = koha_library
----password    = PQfnM4zwJvMjg3p8
----database    = koha_library
----url         = http://172.120.0.31
2. Import index from Dspace
* In Dspace
Turn on OAI-PMH in DSpace. Test http://yourdspacehostname:8080/oai/ is running?
chmod +x /dspace/bin/dspace
/dspace/bin/dspace oai import
* In Vufind
Turn on OAI-PMH in Vufind
Modify oai.ini
vi $VUFIND_LOCAL_DIR/harvest/oai.ini
----[DSpace]
----url=http://172.120.0.33:8080/oai/request
----metadataPrefix=oai_dc
----idSearch[]="/^oai:172.120.0.33:8080:/"
----idReplace[]="ir-"
----idSearch[]="/\//"
----idReplace[]="-"
----injectDate="datestamp"
----injectId="identifier"
----dateGranularity=auto
----harvestedIdLog=harvest.log
Run these commands:
cd $VUFIND_HOME/harvest
php harvest_oai.php
./batch-import-xsl.sh DSpace dspace.properties