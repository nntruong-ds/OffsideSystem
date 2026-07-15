#  Hệ Thống Phát Hiện Lỗi Việt Vị Bằng Thị Giác Máy Tính

Kho lưu trữ này chứa mã nguồn để phát hiện các cầu thủ ở vị trí việt vị trên sân bóng đá từ góc nhìn của camera truyền hình (broadcast view). Hệ thống có khả năng chạy trên một khung hình đơn lẻ hoặc trên toàn bộ một đoạn video clip.

---

##  Các Tính Năng Chính

* **Phát hiện đối tượng (Detections):** Tự động phát hiện quả bóng, các cầu thủ và trọng tài trên sân bằng YOLOv8.
* **Phân loại đội bóng (Team Classification):** Nhận diện các đội dựa trên màu sắc áo đấu và xác định hướng tấn công bằng cách tính vị trí trung bình của đội hình.
* **Xác định hướng tấn công (Direction of Play):** Tự động xác định hướng di chuyển/tấn công của mỗi đội dựa trên phân tích dữ liệu vị trí.
* **Phân loại đội của Thủ môn (Classify Goalkeeper Team):** Xếp thủ môn vào đúng đội của họ bằng cách kết hợp tọa độ trục X cùng với kết quả phân loại đội hình.
* **Phát hiện việt vị (Offside Detection):** Chuyển đổi vị trí của các cầu thủ sang mặt phẳng 2D và xác định vị trí việt vị dựa trên tọa độ trục X của họ.
---
##  Công Nghệ Sử Dụng (Tech Stack)
* **Ngôn ngữ:** `Python`
* **Mô hình AI:** `YOLOv8` (Ultralytics)
* **Thư viện:** `OpenCV`, `PyTorch`
---
##  Các Hạn Chế Hiện Tại

1. **Nhận diện trong không gian hẹp:** Hệ thống gặp khó khăn trong việc phát hiện tất cả các cầu thủ nếu có nhiều cầu thủ đứng quá sát nhau thành một nhóm. Vấn đề này cần đến dữ liệu từ nhiều góc quay camera khác nhau (multi-camera) mới có thể cải thiện triệt để.
2. **Trùng màu áo với sân đấu:** Việc phân loại đội bóng dễ bị lỗi đối với các đội mặc áo màu xanh lá cây hoặc trắng do bị lẫn vào màu cỏ và vạch kẻ sân. Giải pháp tạm thời là giới hạn vùng trích xuất màu sắc chỉ nằm ở nửa trên cơ thể của cầu thủ.
3. **Mất cân bằng quân số:** Khi bỏ lỡ cầu thủ không detect được, hệ thống sẽ bị lệch số lượng người ở hai đội, làm ảnh hưởng đến thuật toán tính hướng tấn công (vốn dùng để xác định bên nào đang tấn công/phòng ngự). Việc cắt bớt cầu thủ ở đội đông hơn giúp cải thiện phần nào nhưng vẫn có nguy cơ báo lỗi sai (false positives).
