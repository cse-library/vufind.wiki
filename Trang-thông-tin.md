1. Import index from Koha: 
* In Koha: <br>
`export PERL5LIB=/usr/share/koha/lib:$PERL5LIB` <br>
`export KOHA_CONF=/etc/koha/sites/library/koha-conf.xml  `<br>
`/usr/share/koha/bin/export_records.pl --format=xml  --filename="koha.xml"`<br>
* In Vufind:<br>
`cp $VUFIND_HOME/import/marc_local.properties $VUFIND_LOCAL_DIR/import/`<br>
`vi $VUFIND_LOCAL_DIR/import/marc_local.properties `<br>
_#collection = "collection"<br>_
_institution = "My University"<br>_
_#building = "Library A"<br>_
_id = 999c, first<br>_
`./import-marc.sh $VUFIND_HOME/import/koha.xml `<br>
Select Koha ILS Driver in $VUFIND_LOCAL_DIR/config/vufind/config.ini<br>
`vi $VUFIND_LOCAL_DIR/config/vufind/config.ini`<br>
_[Catalog]<br>_
_driver = "Koha"<br>_
Change your Koha.ini file to reflect your Koha.<br>
`vi $VUFIND_LOCAL_DIR/config/vufind/Koha.ini`<br>
_[Catalog]<br>_
_host        = 172.120.0.31<br>_
_port        = 3306<br>_
_username    = koha_library<br>_
_password    = PQfnM4zwJvMjg3p8<br>_
_database    = koha_library<br>_
_url         = http://172.120.0.31<br>_
2. Import index from Dspace<br>
* In Dspace<br>
Turn on OAI-PMH in DSpace. Test http://yourdspacehostname:8080/oai/ is running?<br>
`chmod +x /dspace/bin/dspace`<br>
`/dspace/bin/dspace oai import`<br>
* In Vufind<br>
Turn on OAI-PMH in Vufind<br>
Modify oai.ini<br>
`vi $VUFIND_LOCAL_DIR/harvest/oai.ini`<br>
_[DSpace]<br>_
_url=http://172.120.0.33:8080/oai/request<br>_
_metadataPrefix=oai_dc<br>_
_idSearch[]="/^oai:172.120.0.33:8080:/"<br>_
_idReplace[]="ir-"<br>_
_idSearch[]="/\//"<br>_
_idReplace[]="-"<br>_
_injectDate="datestamp"<br>_
_injectId="identifier"<br>_
_dateGranularity=auto<br>_
_harvestedIdLog=harvest.log<br>_
Run these commands:<br>
``cd $VUFIND_HOME/harvest``<br>
``php harvest_oai.php``<br>
``./batch-import-xsl.sh DSpace dspace.properties``<br>