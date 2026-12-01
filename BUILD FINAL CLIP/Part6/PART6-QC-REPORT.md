# BÁO CÁO KIỂM TRA CHẤT LƯỢNG (QC REPORT)
## VIDEO AUDIO TRUYỆN TU TIÊN - TẬP 6 FINAL

- **Kênh YouTube:** Tiên Vực Ký
- **Bộ truyện:** Tông Môn Của Những Kẻ Bị Thiên Hạ Truy Sát
- **Tập:** 6 — Những kẻ không được phép chết (Chương 36 đến Chương 42)
- **Thư mục bàn giao:** `C:\Users\Admin\Downloads\Youtube 2\SangTacTruyenTuTien\BUILD FINAL CLIP\Part6`

---

## 1. TỔNG QUAN THÔNG SỐ KỸ THUẬT & BÀN GIAO

| Hạng mục | Giá trị thực tế | Yêu cầu kỹ thuật | Kết quả |
|---|---|---|---|
| **Video FINAL** | `TIEN-VUC-KY-TAP-06-FINAL.mp4` | Container MP4, Faststart | **ĐẠT** |
| **Dung lượng video** | `3,601,340,537 bytes` (`3434.51 MB`) | Xuất hoàn chỉnh, phát trực tiếp YouTube | **ĐẠT** |
| **File voice hoàn chỉnh** | `PART6-VOICE-FINAL.mp3` (`88,278,956 bytes`) | MP3 48kHz Stereo, 192 kbps | **ĐẠT** |
| **Tổng thời lượng voice** | `01:01:18.219` (`3678.219s`, MP4 audio `3678.218s`) | Đọc trọn vẹn Chương 36–42 | **ĐẠT** |
| **Tổng thời lượng video** | `01:01:18.233` (`3678.233s`, `110,347 frames`) | Khớp đồng bộ với voice | **ĐẠT** |
| **Độ lệch Video – Audio** | `0.0153s` (< 0.5 frame) | Đồng bộ đầu và cuối | **ĐẠT** |
| **Số lượng chương** | `7` chương (Chương 36 đến Chương 42) | Đầy đủ, đúng thứ tự, không cắt đoạn kết | **ĐẠT** |
| **Số lượng ảnh đã sử dụng** | `30` ảnh (`1.png` đến `30.png`) | Đúng thứ tự 1–30, mỗi ảnh 1 lần | **ĐẠT** |
| **Cấu hình voice thực tế** | Google `gTTS` (`lang="vi"`, `tld="com"`, `slow=False`) | Giọng nữ tiếng Việt nhất quán Part4–Part5 | **ĐẠT** |
| **Tốc độ voice thực tế** | `1.25x` (FFmpeg `atempo=1.25`, áp dụng 1 lần) | Chính xác 1.25x | **ĐẠT** |
| **Âm lượng (MP4 Audio)** | Integrated `-16.00 LUFS`, True Peak `-1.57 dBTP`, LRA `2.10` | ~`-16 LUFS`, không vượt `-1 dBTP` | **ĐẠT** |
| **Độ phân giải** | `1920 × 1080` (`16:9`) | `1920 × 1080` | **ĐẠT** |
| **FPS** | `30 FPS` (`30/1` cố định) | `30 FPS` | **ĐẠT** |
| **Video Codec & Pixel Format** | H.264 (`High@L4.1`, `yuv420p`, `stillimage`, `CRF 18`) | H.264, `yuv420p`, CRF 18–20 | **ĐẠT** |
| **Audio Codec & Bitrate** | AAC Stereo, `48000 Hz`, `191.3 kbps` (target `192k`) | AAC 192 kbps, 48 kHz | **ĐẠT** |
| **Faststart** | Enabled (`ftyp` → `moov` → `free` → `mdat`) | Bật Faststart | **ĐẠT** |
| **Giải mã toàn luồng (`ffmpeg -xerror`)** | Exit code `0`, `stderr` rỗng (110,347 frames sạch) | Không lỗi giải mã hình/tiếng | **ĐẠT** |

---

## 2. KIỂM TRA NỘI DUNG & GIỌNG ĐỌC

- **Kịch bản đầy đủ:** Đọc nguyên vẹn 100% nội dung Chương 36 đến hết Chương 42 (`1,242` đoạn văn, `55,973` ký tự sạch đã làm sạch ký hiệu Markdown `#`, `*`, `***`, dấu gạch đầu dòng thoại `—` và ghi chú kết tập). Bản text TTS lưu tại `WORK\PART6-TTS-SCRIPT.txt`.
- **Tiêu đề chương & khoảng nghỉ:** Xướng tiêu đề chương một lần ở đầu mỗi chương; chèn đúng `2.000s` (`96,000 samples` ở 48kHz stereo) tại 6 điểm chuyển giữa 7 chương.
- **Đoạn mở đầu & đoạn kết:** Kiểm tra nghe trực tiếp phần mở đầu Chương 36, ranh giới chuyển chương (Ch 37, Ch 40) và đoạn kết Chương 42 (Từ Hoài đốt giấy, chiếc chén vỡ, tiếng gọi dưới lòng đất) — đầy đủ, không thiếu chữ, không lặp câu, không bị cắt âm cuối.
- **Phát âm & nhất quán giọng:** Giọng nữ tiếng Việt `gTTS` đồng nhất xuyên suốt 7 chương, phát âm rõ ràng các tên riêng và thuật ngữ (`Tạ Hành Chu`, `Vãn Ninh`, `Diệp Linh Khê`, `La quản sự`, `Từ Hoài`, `Chu Bình`, `Minh Trường Sinh`, `Thanh Vân Tông`, `Hắc Thạch Cốc`, `Hắc Nham Trư`).
- **Nhạc nền:** Không chèn nhạc nền (nhất quán 100% với Part4 và Part5).

---

## 3. KIỂM TRA 30 HÌNH ẢNH & CHUYỂN CẢNH CROSSFADE

- **Đối chiếu ảnh gốc:** Toàn bộ 30 ảnh `1.png`–`30.png` (kích thước gốc `1672 × 941`, tỷ lệ `16:9`) không bị lỗi hay hỏng, khớp đúng mô tả phân cảnh Mục 6 (bao gồm `20.png` đã đồng nhất tạo hình La quản sự với `19.png`). Không sử dụng `thumbnail.png` trong luồng video.
- **Quy tắc xuất hiện:** Mỗi ảnh xuất hiện đúng **1 lần**, theo thứ tự số học `1` → `30`, bám sát câu chuyển cảnh thực tế trong audio (chi tiết trong [PART6-IMAGE-TIMELINE.md](file:///C:/Users/Admin/Downloads/Youtube%202/SangTacTruyenTuTien/BUILD%20FINAL%20CLIP/Part6/PART6-IMAGE-TIMELINE.md)).
- **Hiệu ứng & độ tĩnh:**
  - Chuyển cảnh bằng `xfade` dissolve/crossfade `0.500s` (`15 frames`) tại 29 điểm nối, tính bù chồng lấn chính xác để giữ đồng bộ timeline tuyệt đối.
  - Không có hiệu ứng rung lắc, zoom in/out, pan hay biến dạng nhân vật.
  - Kết quả đo trực tiếp trên file MP4 đầu ra ở tất cả 30 phân cảnh:
    - Độ ổn định tĩnh (`static_mae` giữa 2 frame cách nhau 1s trong cảnh): tối đa **`1.281`** (tĩnh tuyệt đối).
    - Độ khớp với ảnh gốc (`src_mae`): tối đa **`2.718`** (khớp chính xác 30/30 ảnh theo đúng thứ tự).
    - Độ sáng trung bình (`mean_luma`): `42.7` – `90.6` (không có khung hình đen ngoài ý muốn).

---

## 4. CÁC VẤN ĐỀ CÒN TỒN TẠI / GHI CHÚ

- **Không phát hiện lỗi kỹ thuật hay sai lệch nội dung nào.**
- **Ghi chú dung lượng:** File `TIEN-VUC-KY-TAP-06-FINAL.mp4` có dung lượng `3434.51 MB` (~`3.35 GiB`) do sử dụng `CRF 18` với khoảng keyframe ngắn (`-g 30` mỗi giây). Thông số này giúp tua mượt và giữ chất lượng hình ảnh rất cao, hoàn toàn tương thích để upload trực tiếp lên YouTube.

---

## 5. DANH SÁCH FILE BÀN GIAO

1. `TIEN-VUC-KY-TAP-06-FINAL.mp4`
2. `PART6-VOICE-FINAL.mp3`
3. `PART6-IMAGE-TIMELINE.md`
4. `PART6-QC-REPORT.md`
