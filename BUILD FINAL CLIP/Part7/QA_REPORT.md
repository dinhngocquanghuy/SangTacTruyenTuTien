# BÁO CÁO KIỂM TRA CHẤT LƯỢNG (QA REPORT)
## VIDEO AUDIO TRUYỆN TU TIÊN — TẬP 7 FINAL

- **Kênh:** Tiên Vực Ký
- **Truyện:** Tông Môn Của Những Kẻ Bị Thiên Hạ Truy Sát
- **Tập:** 7 — Con đường trở về (Chương 43–49)
- **Thư mục bàn giao:** `C:\Users\Admin\Downloads\Youtube 2\SangTacTruyenTuTien\BUILD FINAL CLIP\Part7`

---

## 1. Tổng quan thông số kỹ thuật & bàn giao

| Hạng mục | Giá trị thực tế | Yêu cầu kỹ thuật | Kết quả |
|---|---|---|---|
| **Video FINAL** | `TONG-MON-CUA-NHUNG-KE-BI-THIEN-HA-TRUY-SAT-TAP-07-FINAL.mp4` | MP4 H.264, Faststart | **ĐẠT** |
| **Dung lượng video** | `3,029,706,406 bytes` (`2,889.35 MB` / `2.82 GiB`) | Xuất hoàn chỉnh | **ĐẠT** |
| **Thời lượng video** | `01:10:14.633` (`4214.633333s`, `126,439 frames`) | 30 fps CFR | **ĐẠT** |
| **Thời lượng audio (MP4 / `voice.wav`)** | `01:10:14.615` (`4214.615s`) | Đọc trọn vẹn Chương 43–49 | **ĐẠT** |
| **Độ lệch Video – Audio** | `0.0183s` (~`0.55 frame`) | Không cắt âm cuối, sai số ≤ ~1 frame | **ĐẠT** |
| **Video Codec & Pixel Format** | H.264 (`libx264`, CRF 19, `-tune stillimage`), `1920×1080`, `yuv420p`, `30/1` CFR | 1920×1080, 30 fps CFR, yuv420p | **ĐẠT** |
| **Audio Codec & Bitrate** | AAC Stereo, `48000 Hz`, `191,852 bps` (target `192k`) | AAC Stereo 48 kHz 192 kbps | **ĐẠT** |
| **Voice Master & MP3** | `voice.wav` (`809,206,234 bytes`, PCM s16le 48 kHz stereo) & `voice.mp3` | Master WAV + MP3 kiểm tra | **ĐẠT** |
| **Engine & Tốc độ voice** | Google `gTTS` (`lang='vi'`, `tld='com'`, `slow=False`), `atempo=1.25` áp dụng **1 lần** | Giọng nữ đồng nhất Part 4–6, 1.25x | **ĐẠT** |
| **Âm lượng (`voice.wav` / `ebur128`)** | Loudness target `-16.0 LUFS` (`loudnorm`), `LRA: 2.1 LU`, True Peak `-1.6 dBFS` | ~`-16 LUFS`, True Peak ≤ `-1 dBTP` | **ĐẠT** |
| **Số lượng chương** | `7` chương (`CHUONG-0043-FINAL.md` đến `CHUONG-0049-FINAL.md`) | Đầy đủ, đúng thứ tự, nghỉ `2.000s` giữa chương | **ĐẠT** |
| **Số lượng ảnh đã sử dụng** | `35` ảnh (`1.png`–`35.png`, gốc `1672×941` RGB, không trùng hash) | Mỗi ảnh đúng 1 lần, theo thứ tự 1–35 | **ĐẠT** |
| **Giải mã toàn luồng (`ffmpeg -xerror`)** | Exit code `0`, `stderr` rỗng (toàn bộ `126,439 frames`) | Không lỗi giải mã hình/tiếng | **ĐẠT** |

---

## 2. Kiểm tra nội dung, kịch bản và voice

- **Kịch bản sạch (`TAP-07-TTS-SCRIPT.txt`):** Tổng hợp nguyên vẹn từ 7 file FINAL (`1,400` đoạn, `64,483` ký tự), giữ nguyên toàn bộ lời thoại và cốt truyện; chỉ loại bỏ ký hiệu Markdown (`#`, `*`, `***`), dấu gạch đầu dòng thoại `—` và ghi chú kết chương/tập (`**Hết chương XX.**`, `**Hết tập 7.**`) đúng chuẩn Part 5–6.
- **Tạo voice & tốc độ:** Chia thành `140` đoạn TTS không vượt qua ranh giới cảnh/chương, cache theo SHA-256 trong `_cache/tts_chunks`, tổng hợp bằng `gTTS(lang='vi', tld='com', slow=False)` ở tốc độ gốc 1.0x, sau đó tăng tốc `atempo=1.25` đúng 1 lần cho từng phân cảnh và chèn đúng `2.000s` khoảng lặng tại 6 điểm chuyển chương.

---

## 3. Kiểm tra hình ảnh, timeline và độ tĩnh

- **Timeline (`timeline.csv`, `timeline.json`):** Đủ 35 dòng tương ứng `1.png`–`35.png`, quy đổi tích lũy sang 30 fps (`start_frame = 0`, không gap/overlap, `end_frame = 126439`). Khoảng nghỉ 2 giây giữa các chương giữ ảnh cuối chương trước cho đến khi sang tiêu đề chương kế tiếp.
- **Đo trực tiếp trên MP4 đầu ra:**
  - **Độ tĩnh (35/35 cảnh):** `max_static_mae = 2.0348` (tĩnh tuyệt đối, không zoom, pan, rung, lắc).
  - **Độ sáng tối thiểu:** `min_luma = 42.5` (không có khung hình đen).
  - **Điểm chuyển cảnh (34/34 điểm hard cut):** `min_cut_diff = 33.65` (chuyển cảnh rõ ràng, đúng mốc).
- **Lưu ý continuity hình ảnh nguồn:** Toàn bộ 35 ảnh do user cung cấp (`1.png`–`35.png`) đều mở được, đúng kích thước `1672×941` RGB, không trùng lặp và không dùng `thumbnail.png`.

---

## 4. Danh sách file bàn giao tại Part7

1. `TONG-MON-CUA-NHUNG-KE-BI-THIEN-HA-TRUY-SAT-TAP-07-FINAL.mp4`
2. `voice.wav`
3. `voice.mp3`
4. `TAP-07-TTS-SCRIPT.txt`
5. `timeline.csv`
6. `timeline.json`
7. `QA_REPORT.md`
8. Thư mục script & log tái tạo: `_work/` (`chapters.json`, `build_voice.py`, `build_timeline.py`, `render_video.py`, `run_qa.py`, `check_frames.py`, `contact_sheet.jpg`).
