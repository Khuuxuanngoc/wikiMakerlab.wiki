==Giới thiệu==

[[File:DSC02254.jpg|alt=Vietduino Board|none|thumb|700x700px|Vietduino Board]]
'''''Vietduino''''' là dự án tạo ra các mạch vi điều khiển tương thích quy chuẩn phần cứng của Arduino với nhiều cải tiến và ưu điểm vượt trội, có thể kể đến như:
#Sử dụng mạch nguồn xung giảm áp với ưu điểm là hiệu suất chuyển đổi cao, toả nhiệt thấp, tiết kiệm năng lượng, dải điện áp đầu vào cấp cho mạch rộng từ 6~24VDC với dòng đầu ra lớn: 5VDC/Max 1500mA, 3.3VDC / Max 700mA.
#Bổ sung thêm các chân cấp nguồn POWER+ 5VDC giúp dễ dàng cấp nguồn cho nhiều thiết bị khác nhau.
#Sử dụng IC chuyển đổi USB-UART chuyên dụng được nhập khẩu chính hãng cho độ ổn định và độ bền cao.
#Chức năng cách ly nguồn cổng USB tự động khi cấp nguồn ngoài từ chân Vin hoặc giắc DC giúp bảo vệ cổng USB máy tính của bạn an toàn hơn.
==Hướng dẫn sử dụng nhanh==

=== Cài đặt Driver: ===

* Với các mạch Vietduino sử dụng IC chuyển USB-UART CH340 (Vietduino Uno, Vietduino ESP32,...) xin tham khảo [[Hướng dẫn cài đặt Driver cho các mạch sử dụng IC giao tiếp USB-UART CH34x|Hướng dẫn cài đặt Driver cho các mạch sử dụng IC giao tiếp USB-UART CH34x - MakerLab Wiki]].
* Với các mạch Vietduino sử dụng IC chuyển USB-UART CH340 (Vietduino Mega 2560) xin tham khảo [[Hướng dẫn cài đặt Driver cho các mạch sử dụng IC giao tiếp USB-UART CP210x|Hướng dẫn cài đặt Driver cho các mạch sử dụng IC giao tiếp USB-UART CP210x - MakerLab Wiki]].

=== Cấu hình mạch với phần mềm Arduino: ===
Sau khi đã cài đặt Driver cho mạch thành công xin tham khảo hướng dẫn cấu hình mạch và nạp chương trình mẫu tại đây:

* [[Mạch Vietduino Uno (Arduino Uno Compatible)|Mạch Vietduino Uno (Arduino Uno Compatible) - MakerLab Wiki]]
* [[Mạch Vietduino Mega 2560 (Arduino Mega2560 Compatible)|Mạch Vietduino Mega 2560 (Arduino Mega2560 Compatible) - MakerLab Wiki]]
* [[Mạch Vietduino Wifi BLE ESP32 (Arduino Compatible)|Mạch Vietduino Wifi BLE ESP32 (Arduino Compatible) - MakerLab Wiki]]

== Kết nối với hệ sinh thái phần cứng Robotics MakerEdu ==
Để kết nối các mạch Vietduino với hệ sinh Thái phần cứng Robotics MakerEdu các bạn cần thử dụng thêm [[Mạch MakerEdu Shield for Vietduino]] giúp bạn dễ dàng kết nối với các mạch Module Chức Năng ([[Template:MakerEdu Module|MakerEdu Module]]) và mạch Cảm Biến ([[Template:MakerEdu Sensor|MakerEdu Sensor)]] qua cổng kết nối chuẩn XH2.54 thông dụng.
[[File:Vietduino with MakerEdu robotics hardware.jpg|alt=Mô phỏng hệ thống giám sát môi trường với Vietduino Uno và các phần cứng MakerEdu kết nối qua MakerEdu Shield for Vietduino.|none|thumb|900x900px|[[Bài 10: Mô phỏng hệ thống giám sát môi trường trong nông nghiệp thông minh (Tổng hợp) - MakerEdu Starter Kit for Arduino|Mô phỏng hệ thống giám sát môi trường]] với Vietduino Uno và các phần cứng MakerEdu kết nối qua MakerEdu Shield for Vietduino.]]

== Liên hệ ==
'''Mọi thắc mắc xin liên hệ:'''Facebook [https://www.facebook.com/makerlabvn "MakerLab.vn - Không Gian Sáng Chế"] hoặc Nhóm [https://www.facebook.com/groups/makervn/ "Cộng đồng Maker Vietnam"].

'''Email:''' [mailto:contact.makerlabvn@gmail.com contact.makerlabvn@gmail.com]
