# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo** `yolo26n.pt` (pretrained COCO). Baseline là chính weight này chạy trên bộ test, chưa fine-tune.
- **Số ảnh test và số box theo từng lớp** 30 ảnh test (đóng băng từ đầu, SHA-256 trong `labels/test.sha256`): `car` 79, `truck` 9, `pedestrian` 9.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do** Dùng chọn ngẫu nhiên có điều kiện với seed 28 trên các ảnh trong pool, rải đều trên 7 đoạn ghi và giữ khoảng cách tối thiểu 3 giây giữa hai ảnh cùng đoạn để tránh các khung gần như trùng nhau. Mục tiêu là có nhiều bối cảnh khác nhau (đường rộng, giao lộ, bóng cây, ngược sáng) thay vì 20 khung giống nhau. Kết quả vòng 0: 20 ảnh, `car` 43, `truck` 5, `pedestrian` 1. Hệ quả là `pedestrian` và `truck` rất ít ở vòng 0, đúng lý do vòng active learning tiếp theo cần bổ sung.
- **Quy ước tôi tự thêm khi gán nhãn**
  - Xe có giá/thùng cao đặc biệt hoặc thùng lắp thêm thì gán `truck` (ví dụ d19_025, d19_051), theo đúng ranh giới pickup thùng thấp = `car` trong `docs/GUIDELINE.md`.
  - Van thân kín chở hàng thì gán `truck`, van có cửa kính hoặc kiểu gia đình thì gán `car`.
  - Bỏ qua xe buýt, xe đạp, xe máy và người đang lái chúng; chỉ gán box có chiều cao từ 16 px trở lên.
  - Các ca khó, tôi ghi nhận là chưa chắc: d19_017, d19_259, d19_240, d19_129 và một số box sát ngưỡng 16 px.
  - Về hỗ trợ AI: nhãn khởi đầu của bộ test (được giáo viên cho phép) và nhãn vòng 0 được AI gợi ý trước, sau đó tôi tự xem lại và sửa từng ảnh. Từ vòng 1, tôi chỉnh các pre-label do model sinh ra, số liệu chỉnh nằm ở mục 3.

## 2. Kết quả từng phase

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.733 | 0.816 | 0.825 | 0.821 | 0.909 | 0.380 | 0.910 |
| round0 | 20 | 0.780 | 0.917 | 0.794 | 0.851 | 0.960 | 0.701 | 0.680 |
| round1 | 35 | 0.785 | 0.884 | 0.866 | 0.875 | 0.969 | 0.503 | 0.882 |
| round2 | 50 | 0.851 | 0.880 | 0.907 | 0.893 | 0.981 | 0.667 | 0.904 |

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test. Dấu `–` nghĩa là chỉ số chưa xác định, chẳng hạn AP50 của một lớp không có nhãn test.

Số đếm theo lớp trên bộ test (tp / fp / fn):

| Model | car (79 box) | truck (9 box) | pedestrian (9 box) |
|---|---|---|---|
| round0 | 72 / 7 / 7 | 2 / 0 / 7 | 3 / 0 / 6 |
| round1 | 76 / 10 / 3 | 3 / 0 / 6 | 5 / 1 / 4 |
| round2 | 77 / 10 / 2 | 6 / 1 / 3 | 5 / 1 / 4 |

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 54 / 10 / 3 / 10 / 9 | d19_243 (0,97), d19_012 (0,89), d19_089 (0,88). Các ảnh này có 5 đến 8 box ở ngưỡng tin cậy 0,05, tức model đưa ra nhiều dự đoán yếu cho cùng một khu vực (xe đỗ sát nhau, xe xa nhỏ), nên điểm bất định cao. |
| round2 | 15 / 15 | 31 / 12 / 1 / 12 / 5 | d19_046 (0,73), d19_043 (0,60), d19_008 (0,55). Ba ảnh trên vẫn có 4 đến 8 dự đoán yếu. Ngoài ra d19_048 và d19_061 có 0 box ở ngưỡng 0,05 (điểm 0,50): model không thấy gì, nên đây là ảnh có thể chứa vật thể mà model hoàn toàn bỏ sót. |

Tôi dừng ở vòng 2

## 4. Phân tích

- **So sánh model sau train với baseline COCO** mAP50 tăng từ 0,733 lên 0,851 (+0,118) sau 50 ảnh. AP50 car 0,909 → 0,981, truck 0,380 → 0,667, pedestrian 0,910 → 0,904 (gần như không đổi so với baseline). Recall tăng từ 0,825 lên 0,907 trong khi precision gần như giữ nguyên (0,816 → 0,880).
- **Lớp nào cải thiện nhiều nhất, lớp nào kém nhất và vì sao?** `truck` cải thiện nhiều nhất so với baseline (+0,287), vì baseline COCO không biết quy ước truck/car của bài này (pickup thùng thấp là car, van thân kín là truck), còn model fine-tune học theo nhãn của tôi. Số truck tìm đúng tăng từ 2 (vòng 0) lên 6 trên 9. `truck` cũng là lớp kém nhất và biến động mạnh: tụt từ 0,701 (vòng 0) xuống 0,503 (vòng 1) rồi lên 0,667 (vòng 2). Tôi cho rằng nguyên nhân chính là bộ test chỉ có 9 box truck nên chỉ vài box đổi kết quả cũng làm AP50 dao động lớn, cộng với việc số truck trong dữ liệu train còn ít (vòng 1 chỉ thêm 4 box, vòng 2 thêm 6 box). `pedestrian` ở vòng 0 chỉ có 1 box người trong dữ liệu train nên AP50 xuống 0,680, sau đó phục hồi lên 0,904 khi vòng 1 và 2 bổ sung người đi bộ (2 và 10 box). Ở vòng 2 pedestrian vẫn chưa vượt baseline COCO (0,904 so với 0,910), nghĩa là fine-tune chưa mang lại lợi ích rõ cho lớp này.
- **Lỗi theo ID ảnh**
  - *Bỏ sót (FN):* d19_042, người đi bộ ở sát mép phải (x 369–379, cao 32 px, rộng chỉ 10 px), đứng dưới bóng cây tối, mặc đồ tối nên gần như hòa vào nền. Giả thuyết: tương phản thấp và hình dạng rất hẹp khiến độ tin cậy dưới ngưỡng 0,25. Lỗi này có ở cả vòng 1 và vòng 2.
  - *Nhận nhầm (FP):* d19_253, model dự đoán `pedestrian` với độ tin cậy 0,67 tại x 440–466 (bên phải), đúng chỗ người đang đạp xe đạp. Theo quy ước tôi bỏ qua người đi xe đạp nên không có nhãn test ở đây. Giả thuyết: người ngồi trên xe đạp có dáng người, model chưa học được rằng đây là rider cần bỏ qua, vì dữ liệu train không có ví dụ phủ định đủ nhiều.
  - *Nhầm lớp (cả FN truck lẫn FP car):* d19_024, xe van trắng thân kín ở x 40–82 được tôi gán `truck` theo quy ước van chở hàng, nhưng model dự đoán `car` (0,70, IoU 0,90). Giả thuyết: van thân kín có dáng gần giống minivan nên model nghiêng về lớp `car` đông mẫu hơn (car chiếm 79/97 box test).
- **Ảnh model chọn khác gì so với ảnh tôi tự chọn ở vòng 0?** Ảnh tôi chọn ở vòng 0 nhằm rải đều bối cảnh nên phần lớn là cảnh có xe `car`, rất ít người và truck. Ảnh model chọn là ảnh nhiều dự đoán yếu chồng lên nhau (5 đến 9 box ở ngưỡng 0,05, điểm bất định 0,55 đến 0,97) hoặc ảnh model không phát hiện được gì. Vì vậy các ảnh này chứa nhiều `pedestrian` và `truck` hơn (ví dụ vòng 2 có 10 pedestrian và 6 truck), đúng chỗ model đang yếu.

## 5. Giới hạn

- Bộ test 30 ảnh từ ba đoạn ghi chỉ có 9 box `truck` và 9 box `pedestrian`, nên AP50 của hai lớp này dao động mạnh khi chỉ vài box đổi kết quả (ví dụ truck 0,701 → 0,503 → 0,667). Các ảnh test cùng đoạn ghi nên giống nhau về bối cảnh, vì vậy kết quả có thể không phản ánh đúng ở đoạn đường khác. Tôi coi xu hướng mAP50 tăng (0,780 → 0,851) là tín hiệu tốt nhưng chưa phải bằng chứng chắc chắn.
- Tôi dừng ở vòng 2 (50 ảnh train) vì giới hạn thời gian nộp bài. Nếu có thêm hai giờ, tôi sẽ gán vòng 3 (`selections/round3.txt` đã có sẵn), ưu tiên ảnh có `truck` và thêm ví dụ người đi xe đạp để model học bỏ qua, rồi kiểm tra lại truck và pedestrian, hai lớp còn yếu nhất.
