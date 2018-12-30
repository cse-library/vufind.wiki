<b>1. Cài đặt Docker trên CentOS 7:</b><br>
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
<b>2. Cài đặt 7z (Nếu chưa có):</b> <br>
Cài đặt repository.<br>
`wget http://packages.sw.be/rpmforge-release/rpmforge-release-0.5.2-2.el6.rf.i686.rpm`<br>
`rpm -ivh rpmforge-release-0.5.2-2.el6.rf.i686.rpm`<br>
Cài đặt 7zip.<br>
`yum install p7zip`<br>
Để giải nén file.<br>
`7za x <File cần giải nén>`<br>
Để nén file.<br>
`7za a -mx=9 <File cần nén>.7z <đường dẫn đến file hoặc thư mục cần nén>`<br>
<b>3. Chạy Docker Vufind, Koha, Dspace:</b> <br>
Giải nén các File Docker (Vufind, Koha, Dspace) dạng .7z thành file .tar. Sau đó tiến hành load các file đã giải nén được lên Docker. <br>
`sudo docker load -i <Đường dẫn tới file image_vufind_5_0_1v1_3.tar> `<br>
`sudo docker load -i <Đường dẫn tới file images_dspace_6_0v1_2.tar> ` <br>
`sudo docker load -i <Đường dẫn tới file image_koha_18.05v1.1.tar> ` <br>
Sau khi load thành công dùng lệnh `sudo docker images` để kiểm tra images đã load thành công.<br>
Tạo subnet ảo bằng lệnh.<br>
`sudo docker network create --subnet=172.120.0.0/16 libnet`<br>
Chạy các docker đã load images thành công.<br>
`sudo docker run -itd -p 3306:3306 -p 8000:8000 -p 9001:9001 -p 2222:22 -p 8088:8088 --restart=always --name vufind --hostname vufind --net libnet --ip 172.120.0.32 vufind:5.0.1v1.3` <br>
`sudo docker run -d --cap-add=SYS_NICE --cap-add=DAC_READ_SEARCH -p 2221:22 -p 80:80 -p 8888:8080 --name koha --hostname koha --net libnet --ip 172.120.0.31 koha:18.05v1.1`<br>
`sudo docker run -itd -p 2223:22 -p 8080:8080 --name dspace --hostname dspace --net libnet --ip 172.120.0.33 dspace:6.0v1.1`<br>
Sau khi chạy thành công dùng lệnh `sudo docker ps` để kiểm tra các images đã chạy thành công. <br>
Lệnh vào Docker đã chạy thành công. <br>
`sudo docker exec -it vufind bash`(có thể thay vufind bằng các tên của docker khác như koha, dspace.)<br>
Tắt 1 Docker đang chạy.<br>
`sudo docker stop koha<hoặc dspace, vufind>`<br>
Chạy 1 Docker đang chạy.<br>
`sudo docker start koha<hoặc dspace, vufind>`<br>
Copy 1 file từ Docker sang máy chủ.<br>
`sudo docker cp koha:<đường dẫn tới file cần lấy ra trong Docker> <đường dẫn tới vị trí cần đặt file ở máy chủ>`<br>
Tương tự với copy 1 file từ máy chủ vào Docker.<br>
`sudo docker cp <đường dẫn tới vị trí file ở máy chủ> vufind:<đường dẫn tới file cần đưa vào trong Docker>`<br>
