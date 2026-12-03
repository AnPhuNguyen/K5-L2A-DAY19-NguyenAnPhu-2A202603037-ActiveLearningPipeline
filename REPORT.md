# Báo cáo Day 19 · Active learning

Giữ các đề mục và điền nội dung vào từng chỗ trống. Nếu chưa có dữ liệu, điền `N/A` và lý do. Giữ thông tin cá nhân ngoài báo cáo.

## 1. Dữ liệu

- **Weight khởi tạo** yolo26n.pt
- **Số ảnh test và số box theo từng lớp** (`car`, `truck`, `pedestrian`) 

30 ảnh test; số box theo từng lớp:
|Lớp |	Số box|
|:---|:---|
|car |	82 |
|truck|	5 |
|pedestrian |	10 |

- **Cách tôi chọn 20 ảnh vòng 0 và lý do** N/A. Dùng ảnh mặc định có sẵn.
- **Quy ước tôi tự thêm khi gán nhãn** (kèm ID ảnh nếu có) vật có thể gán nhãn nhưng bị cắt ở rìa ảnh: nếu vẫn nhận diện được mà có thể gán box không thấp hơn 16px thì vẫn giữ nhãn lại


## 2. Kết quả từng phase

Dán bảng từ `results/summary.md` sau khi chạy `python3 tools/al.py summary`.

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test. Dấu `–` nghĩa là chỉ số chưa xác định, chẳng hạn AP50 của một lớp không có nhãn test.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.661 | 0.796 | 0.804 | 0.800 | 0.858 | 0.305 | 0.819 |
| round0 | 20 | 0.802 | 0.848 | 0.804 | 0.825 | 0.909 | 0.742 | 0.755 |
| round1 | 35 | 0.830 | 0.843 | 0.887 | 0.864 | 0.907 | 0.639 | 0.944 |
| round2 | 50 | 0.852 | 0.869 | 0.887 | 0.878 | 0.950 | 0.791 | 0.815 |


## 3. Từng vòng active learning

Dùng số ảnh trong `selections/roundN.txt` làm mẫu số. Lấy số box từ `labels/roundN.edits.json`. Nếu còn ảnh chưa duyệt, ghi lý do.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 48 / 8 / 2 / 9 / 8 | `d19_085.jpg` (0.9578), `d19_243.jpg` (0.9504), `d19_030.jpg` (0.9109): có điểm bất định cao nhất trong danh sách được chọn từ round0. |
| round2 | 15 / 15 | 41 / 0 / 1 / 2 / 1 | `d19_153.jpg` (0.8013), `d19_237.jpg` (0.7339), `d19_051.jpg` (0.7025): có điểm bất định cao nhất trong danh sách được chọn từ round1. |

Nếu đã hoàn thành vòng 3, thêm một dòng vào bảng.

## 4. Phân tích

- **So sánh model sau train với baseline COCO** (dùng AP50 theo từng lớp nếu có): trên cùng 30 ảnh test, mAP50 tăng từ 0.661 ở baseline lên 0.852 ở round2. AP50 car tăng 0.858 → 0.950; truck 0.305 → 0.791; pedestrian 0.819 → 0.815.
- Lớp cải thiện nhiều nhất là truck (AP50 tăng 0.486). Pedestrian là lớp kém nhất khi so round2 với baseline (giảm 0.004), dù AP50 từng tăng lên 0.944 ở round1. Bộ test chỉ có 5 box truck và 10 pedestrian nên chỉ số các lớp này có thể dao động mạnh; chưa đủ căn cứ để kết luận nguyên nhân thay đổi.
- **Lỗi theo ID ảnh**:
  - Bỏ sót: ở `d19_042.jpg`, model round2 không dự đoán pedestrian có trong nhãn test (box chỉ rộng 11 px). Một khả năng là người quá nhỏ hoặc khó thấy trong ảnh.
  - Nhận nhầm: ở `d19_253.jpg`, model dự đoán thêm car (conf 0.6927) chồng lên vị trí truck trong nhãn test, đồng thời cũng dự đoán truck tại đó. Đây có thể là nhầm lẫn giữa hai lớp.
- Ở round0 dùng danh sách mặc định gồm 20 ảnh; model chọn 15 ảnh mỗi vòng cho round1 và round2 dựa trên độ bất định. Hai danh sách model chọn không trùng ID với round0. Vì round0 dùng danh sách mặc định, đây là so sánh cách chọn ảnh, không phải đánh giá có kiểm soát giữa hai chiến lược.

Tìm dự đoán theo ID trong `results/roundN/test_predictions.csv`. Trong `preview.jpg`, box xanh là nhãn test và box đỏ là dự đoán. CSV và preview chỉ hiện dự đoán có độ tin cậy từ 0,25. AP50 còn tính dự đoán dưới ngưỡng này.

Nếu `fn = 0` (bỏ sót) hoặc `fp = 0` (nhận nhầm) trong `metrics.json`, ghi `N/A` cho loại lỗi tương ứng, ví dụ `N/A (FP = 0)`.

## 5. Giới hạn

- Bộ test chỉ có 30 ảnh từ ba đoạn ghi, nên kết quả mô tả hiệu năng trên các cảnh này, không đảm bảo khái quát cho điều kiện đường sá khác. Các ảnh cùng đoạn ghi có thể tương tự nhau; số box cũng lệch lớp (82 car, 5 truck, 10 pedestrian), khiến kết quả truck và pedestrian nhạy với một vài dự đoán.
- Tôi dừng sau round2; lý do dừng cụ thể: N/A (chưa có thông tin). Nếu có thêm hai giờ, tôi sẽ gán 15 ảnh trong `selections/round3.txt`, chạy round3 với cùng cấu hình và weight, rồi so sánh trên bộ test đã chốt, đặc biệt xem lại lỗi pedestrian và nhầm truck/car.
