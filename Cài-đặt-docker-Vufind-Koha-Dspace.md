1. Cài đặt Docker:<br>
Tiến hành cài đặt một số chương trình hỗ trợ cho Docker và kích hoạt repo extras của CentOS-Base. <br>
`yum-config-manager --enable extras `<br>
`yum install -y yum-utils device-mapper-persistent-data lvm2 `<br>
thêm thông tin repository của Docker CE.<br>
`yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo`<br>
Tiến hành cài đặt Docker CE<br>
`yum install docker-ce -y`<br>
Khởi động Docker và cấu hình startup cho Docker. <br>
`systemctl start docker`<br>
`systemctl enable docker`<br>
2. Chạy Docker Vufind, Koha, Dspace: <br>
Giải nén File 7z thành file .tar <br>
`sudo docker load -i <Đường dẫn tới file image_vufind_5_0_1v1_3.tar> `<br>
Sau khi load thành công dùng lệnh `sudo docker images` để kiểm tra images đã load thành công.<br>
Tạo subnet ảo.<br>
`sudo docker network create --subnet=172.120.0.0/16 libnet`<br>
Chạy docker Vufind đã load image_vufind_5_0_1v1_3.tar thành công.<br>
`sudo docker run -itd -p 3306:3306 -p 8000:8000 -p 9001:9001 -p 2222:22 -p 8088:8088 --restart=always --name vufind --hostname vufind --net libnet --ip 172.120.0.32 vufind:5.0.1v1.3` <br>
Sau khi chạy thành công dùng lệnh `sudo docker ps` để kiểm tra các images đã chạy thành công. <br>