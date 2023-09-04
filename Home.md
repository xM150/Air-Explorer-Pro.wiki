Hướng dẫn kích hoạt Air Explorer Pro trên nhiều thiết bị chỉ với 1 license code.
Air Explorer Pro license - Multi device activated
• Như tiêu đề, việc đầu tiên là anh em phải có 1 license code hợp lệ để activated được Air Explorer.  TUT này chỉ dành cho ai đã có license hoặc xin được license :))
• Bối cảnh:
- Do nhu cầu sử dụng khá nhiều nên mình có mua 1 key airexplorer (780k năm 2021). Sau khi mua và activated thì thấy trên title của phần mềm nó nhảy ra thêm chữ "pro" sau khoảng 2 - 3 giây bật phần mềm.
- Mình thử tắt mạng đi và mở airexplore lên, sau 3 giây vẫn thấy chữ pro xuất hiện => airexplorer có cơ chế lưu và check license offline.
• Nguyên lý:
- Khi mở airexplorer lên nó sẽ gọi lên server để check license hợp lệ hay không; nếu license đã unlock => airexplorer tự động xóa file license đã active và khôi phục airexplorer về bản thường.
=>Lúc này ta cần tìm những server mà airexplorer gọi đến để check license khi khởi động.
Sau 1 hồi kiểm tra thằng airexplorer này chỉ gọi đến 1 domain duy nhất là [airexplorer.net] => block internet đến dns này là nó tịt check license luôn => pro offline vĩnh cmn viễn.
- Vì nó có lưu license offline nên cần tìm ra file license key => ngăn không cho bất kỳ thằng nào xóa nó để đảm bảo license luôn ở đó (optional).
• Cách làm thủ công:
Bước 1: Cài đặt airexplorer phiên bản mới nhất từ trang chủ và activate license bình thường.
Bước 2: Block check license code của airexplorer:
~Cách 1: Chặn trong localhost.
Mở file host local và thêm dòng sau (cách làm thì google)
127.0.0.1 [airexplorer.net](https://l.facebook.com/l.php?u=http%3A%2F%2Fairexplorer.net%2F%3Ffbclid%3DIwAR3ep8h1YEp8YYlWn3DG0ccjTDSsJnZb-ySMHK8kqxZD8y3QeU08yy3ndM8&h=AT0d7awr9xf4T61n2hLN5PVKpPOmuck7rF6uWVj6NinStMS3voZNiBDnga3-LUfeq65OzGO2OzvBLMkmnaGBvShxX7MAms6b7sPgPNhGW2zcRg5CMFiZiiBIkGMFkij7Ud_V&__tn__=-UK-R&c[0]=AT3jaTOHwVno6rO1rVaKOJYCwMBXp-JvVd7nOtHbYMHDzJ7ms_jn9OK03DyigP2oLBv0TZehIsGrtInU2p8NkhkInzaMi77UIaUgOSgzDl3J67lLJqyCFJ5bNk4n5YwgDZJyEQeIbZWH1S5ZOcttoxT6GUFhHfvI513d6MDdblw53nLfPJP1FYX6WwowYys0dfAnlbOuofdHbcfLUX9I4wg)
Note: Với cách 1 có ưu điểm là nhanh gọn, không sợ airexplorer đổi ip server. Nhưng nhược điểm là mỗi lần update bản mới phải xóa trong localhost đi mới có thể dùng trình duyệt để tải file mới nhất được. Nếu anh em không update thì dùng cách này nhanh và ok nhất.
~Cách 2: Chặn bằng firewall (tường lửa)
Ping địa chỉ [airexplorer.net] để lấy ip mới nhất (vì firewall windows chỉ cho block qua ip, không block domain)
Sử dụng firewall để block app airexplorer.exe kết nối đến địa chỉ vừa tìm thấy (cách chặn 1 ứng dụng đến 1 ip bằng firewall thì google có).
Note: Với cách 2 thì nhược điểm là thực hiện phức tạp, qua nhiều thao tác, nếu airexplorer đổi ip server thì phải làm lại (đã gặp nó đổi 2 lần từ đầu 2021 đến giờ). Ưu điểm là có thể dùng trình duyệt lướt trang chủ của nó và download bản mới để cài. Phù hợp với anh em hay lướt check bản mới như mình. Bản thân mình đang dùng cách này.
Bước 3: Sau 2 bước trên là máy vừa activated sẽ dùng pro vĩnh viễn luôn. Không cần làm gì với máy này nữa. Chỉ cần add account và sử dụng. Update bằng cách tải và cài đè bản mới là ok.
Việc của anh em bây giờ là lên trang unlock license, nhập email + license code để mở khóa. Đem đi máy khác cài tương tự như vậy và sử dụng thoải mái.
• Cách làm tự động (script trên windows).
Bước 1: Cài đặt airexplorer phiên bản mới nhất từ trang chủ và active license bình thường. (Có thể cài silent bằng silent switch "/S" - có thể viết script tự tải & cài đặt mà lười quá em chưa viết)
Bước 2: Tải và chạy script sau: https://github.com/trunghieuth10/air-ex/blob/main/AirExplorer_FirewallBlocker_2021.cmd
Script sẽ tự động tìm địa chỉ ip và block địa chỉ [airexplorer.net] (cơ chế theo bước 2 cách 2 nhưng là tự động + set quyền ngăn không cho xóa file license)
Note. Sau khi chạy xong thì trên màn hình script có thể sẽ có chỗ nhập email + license để unlock license code luôn (nếu máy có sẵn curl).
Anh em chỉ cần nhập và chờ code chạy xong là unlock xong không cần lên web hay check email nữa.
