1. Thêm dữ liệu từ Koha: 
* Trong Koha: <br>
Đặt đường dẫn cho PERL5LIB và đặt biến trỏ đến tệp cấu hình Koha: <br>
`export PERL5LIB=/usr/share/koha/lib:$PERL5LIB` <br>
`export KOHA_CONF=/etc/koha/sites/library/koha-conf.xml  `<br>
Xuất dữ liệu Koha thành file dạng XML: <br>
`/usr/share/koha/bin/export_records.pl --format=xml  --filename="koha.xml"`<br>
* Trên máy chủ:<br>
Copy file koha.xml sang máy chủ.<br>
`sudo docker cp koha:<đường dẫn>/koha.xml <đường dẫn tới vị trí cần đặt file ở máy chủ>`<br>
Đưa file koha.xml vào Docker Vufind.<br>
`sudo docker cp <đường dẫn>/koha.xml vufind:/usr/local/vufind/import/koha.xml`<br>
* Trong Vufind:<br>
Sao chép file marc_local.properties từ $VUFIND_HOME/import sang $VUFIND_LOCAL_DIR/import: <br>
`cp $VUFIND_HOME/import/marc_local.properties $VUFIND_LOCAL_DIR/import/`<br>
Chỉnh sửa file với các trường: <br>
`vi $VUFIND_LOCAL_DIR/import/marc_local.properties `<br>
_#collection = "collection"<br>_
_institution = "My University"<br>_
_#building = "Library A"<br>_
_id = 999c, first<br>_
Nhập dữ liệu vào Vufind  bằng import-marc.sh + đường dẫn tới file XML hoặc MARC: <br>
`./import-marc.sh $VUFIND_HOME/import/koha.xml `<br>
Chọn Koha ILS Driver trong $VUFIND_LOCAL_DIR/config/vufind/config.ini: <br>
`vi $VUFIND_LOCAL_DIR/config/vufind/config.ini`<br>
_[Catalog]<br>_
_driver = "Koha"<br>_
Đổi cấu hình Koha.ini dẫn tới Koha:<br>
`vi $VUFIND_LOCAL_DIR/config/vufind/Koha.ini`<br>
_[Catalog]<br>_
_host        = 172.120.0.31<br>_
_port        = 3306<br>_
_username    = koha_library<br>_
_password    = PQfnM4zwJvMjg3p8<br>_
_database    = koha_library<br>_
_url         = http://172.120.0.31<br>_
2. Thêm dữ liệu từ Dspace<br>
* Trong Dspace<br>
Kiểm tra http://yourdspacehostname:8080/oai/ có chạy hay không? Nếu không bật OAI-PMH trong DSpace. Cấp quyền thư mục Dspace và tiến hành đưa dữ liệu lên OAI:<br>
`chmod +x /dspace/bin/dspace`<br>
`/dspace/bin/dspace oai import`<br>
* Trong Vufind<br>
Mở OAI-PMH trong Vufind yourvufindhostname/vufind/oai<br>
Cấu hình oai.ini dẫn tới Dspace:<br>
`vi $VUFIND_LOCAL_DIR/harvest/oai.ini`<br>
_[DSpace]<br>_
_url=http://172.120.0.33:8080/oai/request<br>_
_metadataPrefix=oai_dc<br>_
_idSearch[]="/^oai:172.120.0.33:8080:/"<br>_
_idReplace[]="ir-"<br>_
_idSearch[]="/\\//"<br>_
_idReplace[]="-"<br>_
_injectDate="datestamp"<br>_
_injectId="identifier"<br>_
_dateGranularity=auto<br>_
_harvestedIdLog=harvest.log<br>_
Vào thư mục harvest tiến hành kết nối cổng OAI Dspace và cập nhật dữ liệu vào Vufind:<br>
``cd $VUFIND_HOME/harvest``<br>
``php harvest_oai.php``<br>
``./batch-import-xsl.sh DSpace dspace.properties``<br>