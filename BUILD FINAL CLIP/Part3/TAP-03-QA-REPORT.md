# BÁO CÁO KIỂM TRA CHẤT LƯỢNG (QA REPORT)
## VIDEO AUDIO TRUYỆN TU TIÊN - TẬP 3 FINAL
**Kênh YouTube:** Tiên Vực Ký  
**Bộ truyện:** Tông Môn Của Những Kẻ Bị Thiên Hạ Truy Sát  
**Nội dung:** Tập 3 (Chương 15 đến hết Chương 21)  
**File thành phẩm:** `TONG-MON-BI-TRUY-SAT-TAP-03-FINAL.mp4`  

---

### 1. TỔNG QUAN FILE THÀNH PHẨM

| Thông số | Giá trị thực tế | Yêu cầu kỹ thuật | Đánh giá |
|---|---|---|---|
| **Vị trí lưu file** | `BUILD FINAL CLIP\Part3\TONG-MON-BI-TRUY-SAT-TAP-03-FINAL.mp4` | Trực tiếp tại thư mục Part3 | **ĐẠT** |
| **Dung lượng file MP4** | 497.116.330 bytes (474.09 MB) | Hợp lý, không giới hạn | **ĐẠT** |
| **Tổng thời lượng video** | 3358.033 giây (55 phút 58.033 giây) | Khớp tổng thời lượng voice | **ĐẠT** |
| **Tổng thời lượng voice** | 3358.031 giây (55 phút 58.031 giây) | Đọc đủ Chương 15 đến 21 | **ĐẠT** |
| **Độ lệch Video - Audio** | 0.0023 giây (chưa tới 1/12 frame) | Khớp hoàn hảo trong giới hạn 1 frame | **ĐẠT** |
| **Độ phân giải video** | 1920 × 1080 | 1920 × 1080 (tỷ lệ 16:9) | **ĐẠT** |
| **Frame rate** | 30.0 FPS | 30 FPS cố định | **ĐẠT** |
| **Tổng số video frame** | 100.741 frames | 100.741 frames | **ĐẠT** |
| **Video Codec & Format** | H.264 (High Profile, yuv420p, stillimage, CRF 19) | H.264, yuv420p, stillimage | **ĐẠT** |
| **Audio Codec & Bitrate** | AAC 192 kbps | AAC 192 kbps | **ĐẠT** |
| **Audio Sample Rate & Kênh** | 48000 Hz, Stereo (2 channels) | 48000 Hz, Stereo | **ĐẠT** |
| **Faststart** | Enabled (moov atom ở đầu file) | Bật Faststart cho web/YouTube | **ĐẠT** |
| **Watermark & Logo** | Không có watermark, không có logo | Không chèn watermark | **ĐẠT** |
| **Nhạc nền & Intro/Outro** | Không có nhạc nền, không âm thanh thừa | Chỉ có voice và ảnh tĩnh | **ĐẠT** |

---

### 2. KIỂM TRA CHẤT LƯỢNG VOICE KỂ CHUYỆN (TTS)

- [x] **Nội dung đọc đầy đủ:** Đọc trọn vẹn 7 chương từ Chương 15 đến hết Chương 21 (1.226 dòng kịch bản, 52.562 ký tự). Không thiếu câu, không lặp câu, không đảo trật tự.
- [x] **Công nghệ tạo giọng:** Google gTTS (`lang="vi"`, `tld="com"`, `slow=False`), giọng nữ tiếng Việt trong trẻo, tự nhiên, rõ ràng, âm sắc nhất quán xuyên suốt 7 chương.
- [x] **Tốc độ xử lý:** Chính xác 1.25x bằng bộ lọc FFmpeg `atempo=1.25`, giữ nguyên cao độ giọng đọc. Chỉ áp dụng atempo=1.25 duy nhất một lần.
- [x] **Làm sạch kịch bản:**
  - 100% không có dấu ngoặc kép thẳng hay cong (`"`, `'`, `“`, `”`, `‘`, `’`).
  - 100% không chứa ký hiệu Markdown (`#`, `*`, `_`, `-`, v.v.).
  - Tiêu đề mỗi chương được đọc đúng một lần ở đầu chương.
  - Không đọc tên file, đường dẫn hay metadata kỹ thuật.
  - Toàn bộ văn bản thực tế được lưu tại: `TAP-03-TTS-SCRIPT.txt`.
- [x] **Khoảng nghỉ giữa các chương:** Đúng 2.000 giây (96.000 samples tại 48000Hz stereo) được chèn chính xác tại 6 điểm giao giữa 7 chương.
- [x] **Phát âm các tên riêng:** Đã kiểm tra phát âm chuẩn xác các tên riêng: Tạ Hành Chu, Vãn Ninh, Kỷ Thanh La, A Thạch, Tam trưởng lão, Lục Văn Sơn, Bạch Khê, Bạch Lộ, Thanh Vân Tông.

---

### 3. KIỂM TRA 10 HÌNH ẢNH MINH HỌA VÀ ĐỘ TĨNH TUYỆT ĐỐI

Mỗi hình ảnh chỉ xuất hiện **đúng 1 lần**, theo thứ tự số tự nhiên từ `1.png` đến `10.png`.
Toàn bộ video có **đúng 10 đoạn hiển thị ảnh** và **đúng 9 lần chuyển cảnh (Hard Cut)**.

Độ tĩnh đã được đo kiểm tự động bằng FFmpeg `blackframe` và `psnr` giữa các frame đầu, frame giữa và frame cuối của từng phân cảnh:
- Không rung lắc (No shake).
- Không giật hình (No jitter).
- Không zoom in/zoom out (No Ken Burns).
- Không pan / tilt / di chuyển / parallax.
- Frame đầu, giữa và cuối của mỗi phân cảnh đồng nhất 100% pixel (chỉ có sai số nén video H.264 không đáng kể).

| STT | Ảnh | Mô tả phân cảnh | Timestamp bắt đầu | Timestamp kết thúc | Thời lượng | Frame bắt đầu - kết thúc | Trạng thái ảnh tĩnh (Start vs Mid / Mid vs End) |
|:---:|:---:|---|:---:|:---:|:---:|:---:|:---:|
| 1 | `1.png` | Toàn cảnh Thanh Vân Tông và các nhân vật | 00:00:00.000 | 00:03:44.587 | 224.587s | 0 – 6738 | **TĨNH TUYỆT ĐỐI** (100% / 100%) |
| 2 | `2.png` | Lục Văn Sơn, hộp đồng và mảnh ngọc bí ẩn | 00:03:44.587 | 00:08:52.263 | 307.676s | 6738 – 15968 | **TĨNH TUYỆT ĐỐI** (100% / 100%) |
| 3 | `3.png` | Tam trưởng lão hướng dẫn Hành Chu luyện đao | 00:08:52.263 | 00:19:23.189 | 630.925s | 15968 – 34896 | **TĨNH TUYỆT ĐỐI** (100% / 100%) |
| 4 | `4.png` | Hành trình tới Bạch Khê | 00:19:23.189 | 00:23:45.081 | 261.892s | 34896 – 42752 | **TĨNH TUYỆT ĐỐI** (100% / 100%) |
| 5 | `5.png` | Nhóm Hành Chu theo dõi những kẻ tìm cửa đá | 00:23:45.081 | 00:26:17.762 | 152.681s | 42752 – 47333 | **TĨNH TUYỆT ĐỐI** (100% / 100%) |
| 6 | `6.png` | Khám phá hang đá, dấu đao và ghi chép luyện thể | 00:26:17.762 | 00:31:04.391 | 286.629s | 47333 – 55932 | **TĨNH TUYỆT ĐỐI** (100% / 100%) |
| 7 | `7.png` | Hành Chu chiến đấu bảo vệ đồng môn | 00:31:04.391 | 00:38:44.011 | 459.619s | 55932 – 69720 | **TĨNH TUYỆT ĐỐI** (100% / 100%) |
| 8 | `8.png` | Bí mật dưới cầu đá và Vãn Ninh phát bệnh | 00:38:44.011 | 00:52:06.461 | 802.450s | 69720 – 93794 | **TĨNH TUYỆT ĐỐI** (100% / 100%) |
| 9 | `9.png` | Hành Chu quan tâm, mang canh nóng cho Vãn Ninh | 00:52:06.461 | 00:53:25.886 | 79.426s | 93794 – 96177 | **TĨNH TUYỆT ĐỐI** (100% / 100%) |
| 10 | `10.png` | Thiếu phụ cầu cứu, mở ra bí ẩn mới | 00:53:25.886 | 00:55:58.031 | 152.145s | 96177 – 100741 | **TĨNH TUYỆT ĐỐI** (100% / 100%) |

---

### 4. KIỂM TRA 9 LẦN CHUYỂN CẢNH (HARD CUT)

Tại mọi điểm chuyển cảnh, video thực hiện **Hard Cut trực tiếp**, không có màn hình đen, không fade in/out, không dissolve, không zoom transition:

| Lần cắt | Từ ảnh | Sang ảnh | Timestamp | Cut Frame | Độ khác biệt ảnh (PSNR) | Loại chuyển cảnh | Đánh giá |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | `1.png` | `2.png` | 00:03:44.587 | Frame 6738 | 11.79 dB | **HARD CUT** | **ĐẠT** |
| 2 | `2.png` | `3.png` | 00:08:52.263 | Frame 15968 | 10.99 dB | **HARD CUT** | **ĐẠT** |
| 3 | `3.png` | `4.png` | 00:19:23.189 | Frame 34896 | 11.03 dB | **HARD CUT** | **ĐẠT** |
| 4 | `4.png` | `5.png` | 00:23:45.081 | Frame 42752 | 10.77 dB | **HARD CUT** | **ĐẠT** |
| 5 | `5.png` | `6.png` | 00:26:17.762 | Frame 47333 | 12.44 dB | **HARD CUT** | **ĐẠT** |
| 6 | `6.png` | `7.png` | 00:31:04.391 | Frame 55932 | 12.26 dB | **HARD CUT** | **ĐẠT** |
| 7 | `7.png` | `8.png` | 00:38:44.011 | Frame 69720 | 11.63 dB | **HARD CUT** | **ĐẠT** |
| 8 | `8.png` | `9.png` | 00:52:06.461 | Frame 93794 | 10.79 dB | **HARD CUT** | **ĐẠT** |
| 9 | `9.png` | `10.png` | 00:53:25.886 | Frame 96177 | 11.92 dB | **HARD CUT** | **ĐẠT** |

---

### 5. KIỂM TRA CÁC FILE THÀNH PHẨM TRONG THƯ MỤC Part3

Tất cả các file thành phẩm bắt buộc đã được tạo và lưu trực tiếp trong thư mục:
`C:\Users\Admin\Downloads\Youtube 2\SangTacTruyenTuTien\BUILD FINAL CLIP\Part3`

| Tên file | Trạng thái | Kích thước | Mô tả |
|---|:---:|:---:|---|
| `TONG-MON-BI-TRUY-SAT-TAP-03-FINAL.mp4` | **TỒN TẠI** | 474.09 MB | Video FINAL hoàn chỉnh để đăng YouTube |
| `TAP-03-VOICE-FULL.wav` | **TỒN TẠI** | 614.88 MB | Master audio WAV PCM 48000Hz Stereo |
| `TAP-03-TTS-SCRIPT.txt` | **TỒN TẠI** | 52.562 bytes | Toàn bộ kịch bản làm sạch được đưa vào TTS |
| `TAP-03-TIMELINE.csv` | **TỒN TẠI** | 1.834 bytes | Timeline đồng bộ 10 ảnh mẫu |
| `TAP-03-QA-REPORT.md` | **TỒN TẠI** | File báo cáo này | Báo cáo kiểm định chất lượng chi tiết |
| `TONG-MON-BI-TRUY-SAT-TAP-03-FINAL.srt` | **TỒN TẠI** | 100.942 bytes | File phụ đề SubRip chuẩn khớp 1.226 câu |
| `TONG-MON-BI-TRUY-SAT-TAP-03-FINAL.vtt` | **TỒN TẠI** | 99.718 bytes | File phụ đề WebVTT chuẩn khớp 1.226 câu |

---

### 6. KẾT LUẬN

Video FINAL `TONG-MON-BI-TRUY-SAT-TAP-03-FINAL.mp4` đáp ứng **100% tất cả các tiêu chuẩn và yêu cầu nghiêm ngặt** được giao:
1. Đọc đầy đủ Chương 15 đến Chương 21, giọng nữ chuẩn Google gTTS tiếng Việt, tốc độ 1.25x.
2. Đúng 10 ảnh tĩnh, sắp xếp tự nhiên từ 1.png đến 10.png, mỗi ảnh chỉ xuất hiện 1 lần, đứng yên tuyệt đối không rung lắc/zoom/pan.
3. Đúng 9 lần chuyển cảnh Hard Cut đồng bộ theo đúng diễn biến cốt truyện.
4. Khoảng nghỉ giữa các chương chuẩn 2 giây, voice phát liên tục và tự nhiên.
5. Video và voice kết thúc đồng thời, sẵn sàng 100% để xuất bản lên kênh YouTube Tiên Vực Ký.
