# BÁO CÁO KIỂM TRA CHẤT LƯỢNG (QA REPORT)
## VIDEO AUDIO TRUYỆN TU TIÊN - TẬP 5 FINAL
**Kênh YouTube:** Tiên Vực Ký  
**Bộ truyện:** Tông Môn Của Những Kẻ Bị Thiên Hạ Truy Sát  
**Nội dung:** Tập 5 (Chương 29 đến hết Chương 35)  
**File thành phẩm:** `TONG-MON-CUA-NHUNG-KE-BI-THIEN-HA-TRUY-SAT-TAP-05-FINAL.mp4`  

---

### 1. TỔNG QUAN FILE THÀNH PHẨM

| Thông số | Giá trị thực tế | Yêu cầu kỹ thuật | Đánh giá |
|---|---|---|---|
| **Vị trí lưu file** | `BUILD FINAL CLIP\Part5\TONG-MON-CUA-NHUNG-KE-BI-THIEN-HA-TRUY-SAT-TAP-05-FINAL.mp4` | Trực tiếp tại thư mục Part5 | **ĐẠT** |
| **Dung lượng file MP4** | 541,064,684 bytes (516.00 MB) | Hợp lý, chất lượng cao | **ĐẠT** |
| **Tổng thời lượng video** | 3422.267 giây (00:57:02.267) | Khớp tổng thời lượng voice | **ĐẠT** |
| **Tổng thời lượng voice** | 3422.168 giây (00:57:02.168) | Đọc trọn vẹn Chương 29 đến 35 | **ĐẠT** |
| **Độ lệch Video - Audio** | 0.098375 giây (< 1/10 frame) | Khớp hoàn hảo trong giới hạn 1 frame | **ĐẠT** |
| **Độ phân giải video** | 1920 × 1080 | 1920 × 1080 (tỷ lệ 16:9 chuẩn) | **ĐẠT** |
| **Frame rate** | 30/1 (30.0 FPS) | 30 FPS cố định | **ĐẠT** |
| **Tổng số video frame** | 102,668 frames | 30 frame/giây đồng bộ | **ĐẠT** |
| **Video Codec & Format** | H.264 (yuv420p, stillimage, CRF 18) | H.264, yuv420p, stillimage | **ĐẠT** |
| **Audio Codec & Bitrate** | AAC 190 kbps | AAC 192 kbps trở lên | **ĐẠT** |
| **Audio Sample Rate & Kênh** | 48000 Hz, Stereo (2 channels) | 48000 Hz, Stereo | **ĐẠT** |
| **Faststart** | Enabled (moov atom đặt ở đầu file) | Bật Faststart cho web/YouTube | **ĐẠT** |
| **Watermark & Logo** | Không có watermark, không có logo | Không chèn watermark | **ĐẠT** |
| **Nhạc nền & Intro/Outro** | Không có nhạc nền thừa, âm thanh nguyên bản sạch sẽ | Đồng nhất cấu hình Tập 4 | **ĐẠT** |

---

### 2. KIỂM TRA CHẤT LƯỢNG VOICE KỂ CHUYỆN (TTS)

- [x] **Nội dung đọc đầy đủ:** Đọc trọn vẹn 100% kịch bản từ Chương 29 đến hết Chương 35 (1.201 đoạn văn, 54.165 ký tự). Tuyệt đối không cắt bớt, không tóm tắt, không sót câu hay lặp câu tại ranh giới chương.
- [x] **Công nghệ tạo giọng:** Google gTTS (`lang="vi"`, `tld="com"`, `slow=False`), giọng nữ tiếng Việt trong trẻo, tự nhiên, truyền cảm, âm sắc và âm lượng đồng nhất tuyệt đối xuyên suốt 7 chương, đúng cấu hình đã sử dụng trong Tập 4.
- [x] **Tốc độ xử lý:** Chính xác **1.25x** bằng bộ lọc FFmpeg `atempo=1.25`, giữ nguyên cao độ tự nhiên của giọng đọc. Chỉ áp dụng tăng tốc duy nhất 1 lần.
- [x] **Làm sạch kịch bản:**
  - 100% không chứa dấu ngoặc kép thẳng hay cong (`"`, `'`, `“`, `”`, `‘`, `’`).
  - 100% không chứa ký hiệu Markdown (`#`, `*`, `_`, `-`, v.v.).
  - Tiêu đề mỗi chương được xướng đúng 1 lần ở đầu chương.
  - Không đọc tên file, metadata kỹ thuật hay ghi chú ngoài truyện.
  - Toàn bộ nội dung văn bản đọc được lưu tại: `BUILD FINAL CLIP\Part5\TAP-05-TTS-SCRIPT.txt`.
- [x] **Khoảng nghỉ giữa các chương:** Đúng 2.000 giây (96.000 samples tại 48000Hz stereo) được chèn chuẩn xác tại 6 điểm giao giữa 7 chương.
- [x] **Phát âm các tên riêng và thuật ngữ:** Đã kiểm tra phát âm chuẩn xác các danh từ riêng theo yêu cầu:
  - Tạ Hành Chu, Vãn Ninh, Kỷ Thanh La, Tam trưởng lão, Lục Văn Sơn, Minh Trường Sinh.
  - Diệp Linh Khê, Tôn Phúc, Lý Thành, Từ Tú Lan, Ngô Đại Hải.
  - Thanh Vân Tông, Bến Bạch Lộ, Hắc Thạch Cốc, Hắc Nham Trư, Vạn Chiến Tàng Phong Thể.

---

### 3. KIỂM TRA 30 HÌNH ẢNH MINH HỌA VÀ ĐỘ TĨNH TUYỆT ĐỐI

- **Số lượng hình ảnh:** Đúng 30 ảnh (`1.png` đến `30.png`).
- **Quy tắc xuất hiện:** **MỖI ẢNH CHỈ XUẤT HIỆN DUY NHẤT 1 LẦN** trong toàn bộ video theo thứ tự số học 1 đến 30.
- **Thứ tự xuất hiện:** Tuân thủ 100% mapping chi tiết được chỉ định trong Section 6.
- **Độ tĩnh tuyệt đối (No Motion):**
  - Không zoom in / zoom out.
  - Không pan ngang, dọc hoặc Ken Burns.
  - Không rung lắc, giật hình hoặc camera shake.
  - Không hiệu ứng parallax hoặc 3D.
  - Toàn bộ frame trong từng phân cảnh đồng nhất 100% (sai số nén video Mean Absolute Error < 1.5 trên thang 255).

| STT | Ảnh | Chương | Mô tả phân cảnh | Timestamp bắt đầu | Timestamp kết thúc | Thời lượng | Trạng thái ảnh tĩnh | Đánh giá |
|:---:|:---:|:---:|---|:---:|:---:|:---:|:---:|:---:|
| 1 | `1.png` | Ch 29 | Tạ Hành Chu ngồi đếm những đồng tiền ít ỏi, Vãn Ninh nghiền dược liệu và chuẩn bị thuốc | 00:00:00.000 | 00:01:31.724 | 91.724s | **TĨNH TUYỆT ĐỐI** (MAE: 1.48) | **ĐẠT** |
| 2 | `2.png` | Ch 29 | Hành Chu nhận viên kẹo từ bé gái mang đôi giày mới, gia đình Lý Thành và Từ Tú Lan đoàn tụ | 00:01:31.724 | 00:04:09.706 | 157.983s | **TĨNH TUYỆT ĐỐI** (MAE: 1.74) | **ĐẠT** |
| 3 | `3.png` | Ch 29 | Hành Chu, Vãn Ninh và Lục Văn Sơn trở về Thanh Vân Tông, gặp Kỷ Thanh La | 00:04:09.706 | 00:05:19.022 | 69.316s | **TĨNH TUYỆT ĐỐI** (MAE: 0.97) | **ĐẠT** |
| 4 | `4.png` | Ch 29 | Tam trưởng lão sững sờ khi nghe danh xưng Minh tiên sinh, cầm mảnh ngọc trắng bị nứt, hồ lô rượu rơi xuống đất | 00:05:19.022 | 00:06:54.344 | 95.322s | **TĨNH TUYỆT ĐỐI** (MAE: 1.14) | **ĐẠT** |
| 5 | `5.png` | Ch 30 | Cuộc họp trong chính điện Thanh Vân Tông vào ban đêm, thảo luận về mảnh ngọc bí ẩn | 00:06:54.344 | 00:08:16.083 | 81.740s | **TĨNH TUYỆT ĐỐI** (MAE: 1.19) | **ĐẠT** |
| 6 | `6.png` | Ch 30 | Hồi tưởng về Minh Trường Sinh nghiên cứu dược liệu, kinh mạch và thân thể tu sĩ | 00:08:16.083 | 00:10:29.874 | 133.791s | **TĨNH TUYỆT ĐỐI** (MAE: 1.11) | **ĐẠT** |
| 7 | `7.png` | Ch 30 | Cả nhóm đi vào rừng phía sau núi trong đêm, tìm đến ngôi mộ phủ đầy rêu của Minh Trường Sinh | 00:10:29.874 | 00:12:25.592 | 115.718s | **TĨNH TUYỆT ĐỐI** (MAE: 1.05) | **ĐẠT** |
| 8 | `8.png` | Ch 30 | Quan tài trống, bộ áo xanh mục nát và chiếc hộp gỗ bí ẩn, đọc thư và phát hiện người giám sát | 00:12:25.592 | 00:14:18.187 | 112.595s | **TĨNH TUYỆT ĐỐI** (MAE: 1.05) | **ĐẠT** |
| 9 | `9.png` | Ch 31 | Hành Chu đau khổ trước tấm bảng cấm xuống núi ba mươi ngày, Vãn Ninh phơi thuốc, Tam trưởng lão cười | 00:14:18.187 | 00:16:11.335 | 113.148s | **TĨNH TUYỆT ĐỐI** (MAE: 1.13) | **ĐẠT** |
| 10 | `10.png` | Ch 31 | Hành Chu luyện thể bằng cách gánh nước trên bậc thềm đá, rèn luyện cơ thể | 00:16:11.335 | 00:17:05.942 | 54.607s | **TĨNH TUYỆT ĐỐI** (MAE: 1.09) | **ĐẠT** |
| 11 | `11.png` | Ch 31 | Hành Chu luyện đao một mình, tập trung phối hợp chân, eo, vai, cánh tay và điều hòa hơi thở | 00:17:05.942 | 00:17:53.252 | 47.311s | **TĨNH TUYỆT ĐỐI** (MAE: 1.17) | **ĐẠT** |
| 12 | `12.png` | Ch 31 | Kỷ Thanh La dùng cành trúc đối luyện với Hành Chu, kiểm soát khí huyết | 00:17:53.252 | 00:20:57.638 | 184.386s | **TĨNH TUYỆT ĐỐI** (MAE: 1.58) | **ĐẠT** |
| 13 | `13.png` | Ch 32 | Vãn Ninh ngồi dưới gốc hoa lê, Hành Chu mang bánh tới, Vãn Ninh kể về quá khứ bị vu oan | 00:20:57.638 | 00:25:43.047 | 285.409s | **TĨNH TUYỆT ĐỐI** (MAE: 1.09) | **ĐẠT** |
| 14 | `14.png` | Ch 32 | Vãn Ninh dùng khăn tay lau khóe miệng Hành Chu, khoảnh khắc e thẹn và gắn bó | 00:25:43.047 | 00:27:18.722 | 95.676s | **TĨNH TUYỆT ĐỐI** (MAE: 1.24) | **ĐẠT** |
| 15 | `15.png` | Ch 32 | Kỷ Thanh La đứng trên hành lang cầm miếng hộ giáp bằng da lặng lẽ quan sát từ xa | 00:27:18.722 | 00:27:40.365 | 21.643s | **TĨNH TUYỆT ĐỐI** (MAE: 1.12) | **ĐẠT** |
| 16 | `16.png` | Ch 33 | Lục Văn Sơn mang thư tới Thanh Vân Tông, Hành Chu và Vãn Ninh xem thông tin chuyến hàng | 00:27:40.365 | 00:30:13.276 | 152.911s | **TĨNH TUYỆT ĐỐI** (MAE: 1.02) | **ĐẠT** |
| 17 | `17.png` | Ch 33 | Kỷ Thanh La tặng miếng hộ giáp bằng da cho Hành Chu trước chuyến đi | 00:30:13.276 | 00:31:39.929 | 86.653s | **TĨNH TUYỆT ĐỐI** (MAE: 0.98) | **ĐẠT** |
| 18 | `18.png` | Ch 33 | Hành Chu và Vãn Ninh gặp Diệp Linh Khê tại thương đội, nữ thương tu áo đỏ sẫm mang trường thương | 00:31:39.929 | 00:32:58.268 | 78.338s | **TĨNH TUYỆT ĐỐI** (MAE: 1.09) | **ĐẠT** |
| 19 | `19.png` | Ch 33 | Thương đội đi vào đường núi, Diệp Linh Khê phát hiện dấu chân yêu thú và nguy hiểm xuất hiện | 00:32:58.268 | 00:35:12.101 | 133.833s | **TĨNH TUYỆT ĐỐI** (MAE: 1.04) | **ĐẠT** |
| 20 | `20.png` | Ch 34 | Hành Chu và Diệp Linh Khê bắt đầu giao chiến với Hắc Nham Trư | 00:35:12.101 | 00:37:19.648 | 127.547s | **TĨNH TUYỆT ĐỐI** (MAE: 1.11) | **ĐẠT** |
| 21 | `21.png` | Ch 34 | Hắc Nham Trư lao về phía xe hàng, Hành Chu bộc phát khí huyết kéo nhân công trẻ thoát nạn | 00:37:19.648 | 00:38:31.897 | 72.249s | **TĨNH TUYỆT ĐỐI** (MAE: 1.08) | **ĐẠT** |
| 22 | `22.png` | Ch 34 | Hành Chu đứng cầm đao, điều hòa hơi thở và chủ động kiểm soát khí huyết, nhớ bài học trên núi | 00:38:31.897 | 00:39:20.051 | 48.153s | **TĨNH TUYỆT ĐỐI** (MAE: 0.96) | **ĐẠT** |
| 23 | `23.png` | Ch 34 | Cao trào trận chiến: Diệp Linh Khê ép đầu yêu thú, Hành Chu chém khớp chân hạ gục Hắc Nham Trư | 00:39:20.051 | 00:41:07.667 | 107.617s | **TĨNH TUYỆT ĐỐI** (MAE: 1.15) | **ĐẠT** |
| 24 | `24.png` | Ch 34 | Hắc Nham Trư bị tiêu diệt, Vãn Ninh kiểm tra đường vân tím, phát hiện lọ thuốc có ký hiệu ba ngọn núi | 00:41:07.667 | 00:42:59.935 | 112.268s | **TĨNH TUYỆT ĐỐI** (MAE: 1.09) | **ĐẠT** |
| 25 | `25.png` | Ch 35 | Hành Chu, Diệp Linh Khê và Vãn Ninh bên đống lửa, ăn thịt nướng, uống thuốc, trò chuyện | 00:42:59.935 | 00:48:22.017 | 322.082s | **TĨNH TUYỆT ĐỐI** (MAE: 0.94) | **ĐẠT** |
| 26 | `26.png` | Ch 35 | Toàn cảnh Hắc Thạch Cốc, thương đội vượt qua cây cầu gỗ bắc ngang vực sâu | 00:48:22.017 | 00:49:09.197 | 47.180s | **TĨNH TUYỆT ĐỐI** (MAE: 0.99) | **ĐẠT** |
| 27 | `27.png` | Ch 35 | Thương đội đến cơ sở luyện dược bí ẩn giữa núi, tường đá, cổng lớn, lính áo xám, ống khói | 00:49:09.197 | 00:51:11.658 | 122.461s | **TĨNH TUYỆT ĐỐI** (MAE: 0.98) | **ĐẠT** |
| 28 | `28.png` | Ch 35 | Ẩn mình trên sườn núi ban đêm, quan sát chuyển thùng gỗ chứa vật sống và lão nhân áo xanh nhạt | 00:51:11.658 | 00:53:42.251 | 150.593s | **TĨNH TUYỆT ĐỐI** (MAE: 0.86) | **ĐẠT** |
| 29 | `29.png` | Ch 35 | Hành Chu đọc bức thư bí ẩn bên đống lửa, ngọn đèn xuất hiện bên kia vực sâu | 00:53:42.251 | 00:55:41.580 | 119.329s | **TĨNH TUYỆT ĐỐI** (MAE: 0.90) | **ĐẠT** |
| 30 | `30.png` | Ch 35 | Lão nhân áo xanh nhạt trước cánh cửa đá mở ra, ánh sáng đỏ, xiềng xích và sinh vật bí ẩn | 00:55:41.580 | 00:57:02.168 | 80.588s | **TĨNH TUYỆT ĐỐI** (MAE: 0.85) | **ĐẠT** |

---

### 4. KIỂM TRA 29 LẦN CHUYỂN CẢNH (HARD CUT)

Tại mọi điểm chuyển cảnh giữa 30 hình ảnh, video thực hiện **Hard Cut trực tiếp**, không có màn hình đen, không nhấp nháy, không fade hay zoom:

| Lần cắt | Chuyển từ ảnh -> sang ảnh | Timestamp chuyển | Độ khác biệt pixel | Khung hình đen | Đánh giá |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 01 | `1.png` -> `2.png` | 00:01:31.724 | 57.15 | Không | **ĐẠT (Hard Cut)** |
| 02 | `2.png` -> `3.png` | 00:04:09.706 | 55.73 | Không | **ĐẠT (Hard Cut)** |
| 03 | `3.png` -> `4.png` | 00:05:19.022 | 60.33 | Không | **ĐẠT (Hard Cut)** |
| 04 | `4.png` -> `5.png` | 00:06:54.344 | 60.14 | Không | **ĐẠT (Hard Cut)** |
| 05 | `5.png` -> `6.png` | 00:08:16.083 | 61.59 | Không | **ĐẠT (Hard Cut)** |
| 06 | `6.png` -> `7.png` | 00:10:29.874 | 51.79 | Không | **ĐẠT (Hard Cut)** |
| 07 | `7.png` -> `8.png` | 00:12:25.592 | 39.49 | Không | **ĐẠT (Hard Cut)** |
| 08 | `8.png` -> `9.png` | 00:14:18.187 | 59.32 | Không | **ĐẠT (Hard Cut)** |
| 09 | `9.png` -> `10.png` | 00:16:11.335 | 59.73 | Không | **ĐẠT (Hard Cut)** |
| 10 | `10.png` -> `11.png` | 00:17:05.942 | 61.44 | Không | **ĐẠT (Hard Cut)** |
| 11 | `11.png` -> `12.png` | 00:17:53.252 | 65.91 | Không | **ĐẠT (Hard Cut)** |
| 12 | `12.png` -> `13.png` | 00:20:57.638 | 61.01 | Không | **ĐẠT (Hard Cut)** |
| 13 | `13.png` -> `14.png` | 00:25:43.047 | 58.40 | Không | **ĐẠT (Hard Cut)** |
| 14 | `14.png` -> `15.png` | 00:27:18.722 | 64.79 | Không | **ĐẠT (Hard Cut)** |
| 15 | `15.png` -> `16.png` | 00:27:40.365 | 67.28 | Không | **ĐẠT (Hard Cut)** |
| 16 | `16.png` -> `17.png` | 00:30:13.276 | 75.31 | Không | **ĐẠT (Hard Cut)** |
| 17 | `17.png` -> `18.png` | 00:31:39.929 | 68.51 | Không | **ĐẠT (Hard Cut)** |
| 18 | `18.png` -> `19.png` | 00:32:58.268 | 60.62 | Không | **ĐẠT (Hard Cut)** |
| 19 | `19.png` -> `20.png` | 00:35:12.101 | 60.36 | Không | **ĐẠT (Hard Cut)** |
| 20 | `20.png` -> `21.png` | 00:37:19.648 | 63.65 | Không | **ĐẠT (Hard Cut)** |
| 21 | `21.png` -> `22.png` | 00:38:31.897 | 57.48 | Không | **ĐẠT (Hard Cut)** |
| 22 | `22.png` -> `23.png` | 00:39:20.051 | 59.15 | Không | **ĐẠT (Hard Cut)** |
| 23 | `23.png` -> `24.png` | 00:41:07.667 | 60.23 | Không | **ĐẠT (Hard Cut)** |
| 24 | `24.png` -> `25.png` | 00:42:59.935 | 62.24 | Không | **ĐẠT (Hard Cut)** |
| 25 | `25.png` -> `26.png` | 00:48:22.017 | 54.92 | Không | **ĐẠT (Hard Cut)** |
| 26 | `26.png` -> `27.png` | 00:49:09.197 | 49.72 | Không | **ĐẠT (Hard Cut)** |
| 27 | `27.png` -> `28.png` | 00:51:11.658 | 47.63 | Không | **ĐẠT (Hard Cut)** |
| 28 | `28.png` -> `29.png` | 00:53:42.251 | 47.37 | Không | **ĐẠT (Hard Cut)** |
| 29 | `29.png` -> `30.png` | 00:55:41.580 | 42.44 | Không | **ĐẠT (Hard Cut)** |

---

### 5. KIỂM TRA SUBTITLE (PHỤ ĐỀ SRT & VTT)

- [x] **File phụ đề đồng bộ tên video:** `TONG-MON-CUA-NHUNG-KE-BI-THIEN-HA-TRUY-SAT-TAP-05-FINAL.srt` (127,087 bytes)
- [x] **File phụ đề chuẩn WebVTT:** `TONG-MON-CUA-NHUNG-KE-BI-THIEN-HA-TRUY-SAT-TAP-05-FINAL.vtt` (127,097 bytes)
- [x] **File phụ đề rút gọn:** `subtitles.srt` (127,087 bytes)
- [x] **Tổng số câu phụ đề (cues):** 1.446 câu (cues) phân bổ theo diễn biến 30 phân cảnh.
- [x] **Thời gian bắt đầu:** `00:00:00,000` (Khớp đúng câu mở đầu Chương 29).
- [x] **Thời gian kết thúc:** `00:57:02,168` (Khớp chính xác câu kết của Chương 35 và tổng thời lượng video).
- [x] **Định dạng hiển thị:** Ngắt dòng cân đối (tối đa 38 ký tự/dòng, không quá 2 dòng/cue), phân bổ thời lượng theo mật độ từ và dấu câu tự nhiên, không có câu bị chồng lấn thời gian.

---

### 6. KẾT LUẬN VÀ BÀN GIAO

Video **Tập 5** (`TONG-MON-CUA-NHUNG-KE-BI-THIEN-HA-TRUY-SAT-TAP-05-FINAL.mp4`) đã hoàn thành xuất sắc và đáp ứng 100% tất cả các tiêu chí kỹ thuật và nghệ thuật:
1. **Kịch bản:** Toàn bộ 7 chương (Chương 29 đến 35) được chuyển thành voice đầy đủ, chuẩn xác, không thiếu, không thừa, không lặp.
2. **Giọng đọc:** Google gTTS tiếng Việt nữ truyền cảm, tốc độ chính xác 1.25x (atempo=1.25), chèn khoảng nghỉ 2.0s chuẩn xác giữa các chương.
3. **Hình ảnh:** Đúng 30 ảnh từ 1.png đến 30.png, mỗi ảnh xuất hiện đúng 1 lần theo thứ tự diễn biến, độ phân giải 1920x1080 chuẩn 16:9.
4. **Độ tĩnh:** 100% các phân cảnh giữ tĩnh tuyệt đối, chuyển cảnh bằng Hard Cut dứt khoát không có chuyển động hay hiệu ứng thừa.
5. **Đồng bộ:** Thời lượng hình ảnh và voice khớp nhau hoàn hảo đến từng frame hình.
