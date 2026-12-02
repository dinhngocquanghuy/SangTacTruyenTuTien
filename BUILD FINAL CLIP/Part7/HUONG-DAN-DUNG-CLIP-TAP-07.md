# HƯỚNG DẪN AGENT DỰNG VIDEO FINAL — TẬP 7

**Kênh:** Tiên Vực Ký  
**Truyện:** Tông Môn Của Những Kẻ Bị Thiên Hạ Truy Sát  
**Tập 7:** Con đường trở về — Chương 43–49  
**Nhiệm vụ:** Thực hiện toàn bộ pipeline từ kịch bản FINAL, tạo voice, đồng bộ 35 ảnh, render và kiểm tra video. Không chỉ đưa ra kế hoạch.

## 1. Đường dẫn và đầu vào

- Root: `C:\Users\Admin\Downloads\Youtube 2\SangTacTruyenTuTien`
- Nơi chứa 35 ảnh và nơi xuất toàn bộ sản phẩm cuối: `C:\Users\Admin\Downloads\Youtube 2\SangTacTruyenTuTien\BUILD FINAL CLIP\Part7`
- Nơi chứa kịch bản: `C:\Users\Admin\Downloads\Youtube 2\SangTacTruyenTuTien\03-MANUSCRIPTS\approved`
- File hướng dẫn này đặt tại Part7.

Chỉ đọc đúng bảy file, theo thứ tự:

| File | Tên chương |
|---|---|
| CHUONG-0043-FINAL.md | Tiếng gọi trong đêm |
| CHUONG-0044-FINAL.md | Một mạng người |
| CHUONG-0045-FINAL.md | Cái giá của một lời nói dối |
| CHUONG-0046-FINAL.md | Cha đã trở về |
| CHUONG-0047-FINAL.md | Khách đến Thanh Vân Tông |
| CHUONG-0048-FINAL.md | Nhát đao không cần vung lên |
| CHUONG-0049-FINAL.md | Phương thuốc còn thiếu |

Ảnh nguồn là `1.png` đến `35.png` (nếu tên có số 0 ở đầu, lập mapping tương ứng, không đổi tên nguồn). Sắp xếp theo số nguyên, không theo thứ tự chữ cái. Không lấy thumbnail làm ảnh minh họa. Kiểm tra đủ 35 file, mở được, không trùng nội dung, không phải collage. Kiểm tra đủ 7 bản FINAL; không lấy DRAFT, bản tóm tắt, tập cũ hoặc nội dung context thay thế. Nếu thiếu hoặc sai, báo rõ file/cảnh bị lỗi; không tự lấy ảnh ngoài, nhân bản ảnh khác hoặc viết bù truyện.

## 2. Tạo voice — bắt buộc giữ chuẩn các tập trước

1. Đọc pipeline và nghe mẫu voice thành phẩm Part6 (hoặc Part5/Part3 nếu cần) trong thư mục tương ứng. Giữ giọng nữ tiếng Việt trong trẻo, rõ chữ, truyền cảm, đồng nhất âm sắc. Pipeline tham chiếu: Google gTTS `lang='vi', tld='com', slow=False`; không tự đổi engine, không bịa voice ID hoặc tham số chọn giới tính. Nếu pipeline thực tế khác, xác minh cấu hình đã dùng trước đó và giữ nguyên. Nếu không thể tái tạo giọng, báo blocker thay vì tự chọn giọng khác.
2. Ghép text theo thứ tự 43–49; giữ nguyên nội dung và lời thoại FINAL. Bỏ ký hiệu Markdown, dấu phân cảnh `***`, metadata; đọc tiêu đề chương tự nhiên như các tập trước. Xử lý câu “Hết chương”/“Hết tập” theo đúng pipeline cũ, không thêm lời giới thiệu, bình luận, CTA hoặc lời kết mới. Lưu text sạch vào `TAP-07-TTS-SCRIPT.txt` và đối chiếu với 7 nguồn.
3. Chia theo đoạn/câu hoàn chỉnh, tạo TTS từng phần ở tốc độ gốc 1.0x. Cache theo nội dung và cấu hình; retry lỗi mạng có giới hạn, tiếp tục đoạn thiếu, không tạo lại đoạn đạt chuẩn. Kiểm tra từng phần trước khi nối để tránh thiếu câu, lặp câu, thay đổi âm sắc, đọc quá nhanh/chậm. Nghe kỹ các chỗ nối và tên riêng: Tạ Hành Chu, Vãn Ninh, Diệp Linh Khê, Kỷ Thanh La, A Thạch, Chu Bình, A Nguyệt, Ngô Đại Hải, Từ Hoài, La quản sự, Tam trưởng lão, Minh Trường Sinh, lão Mộc, Hắc Thạch Cốc, Bạch Lộ, Thanh Vân Tông.
4. Tăng tốc **1.25x đúng một lần** bằng FFmpeg `atempo=1.25` để giữ nguyên cao độ. Không tăng sample rate nhằm đổi tốc độ, không tăng thêm 1.25x khi dựng. Master WAV PCM s16le 48 kHz stereo; nghỉ 2 giây giữa các chương ở bản đã tăng tốc. Nếu nguồn đã ở 1.25x, xác minh và không áp dụng lần nữa. Giữ nhịp tự nhiên, âm lượng nhất quán, không clipping; tham chiếu -16 LUFS, true peak không quá -1 dBTP nếu phù hợp với Part6.
5. Hoàn tất voice trước khi lập timeline; lưu `voice.wav` (master) và `voice.mp3` (bản nghe kiểm tra). Khi render dùng master WAV để tránh mã hóa lossy nhiều lần. Đo thời lượng bằng ffprobe. Không ước lượng thời lượng rồi dùng làm timestamp.

## 3. Quy tắc hình ảnh và timeline — tuyệt đối bắt buộc

- **Mỗi ảnh xuất hiện đúng một lần duy nhất trong toàn tập, theo thứ tự 1–35.** Hiển thị liên tục cho đến khi voice kể xong phần nội dung tương ứng rồi mới chuyển sang ảnh kế tiếp. Không chia đều thời lượng, không đặt 10 giây/ảnh, không quay lại ảnh đã dùng, không tự bỏ cảnh.
- Ảnh tĩnh tuyệt đối. Cấm zoom, pan, tilt, Ken Burns, rung, lắc, parallax, AI image-to-video, tua ngược, lật ảnh, thay đổi sáng/màu theo thời gian, hiệu ứng chuyển động tóc/áo/mây. Dùng hard cut mặc định; không tự thêm hiệu ứng chuyển cảnh. Giữ tỷ lệ, scale vừa khung 1920×1080, padding tĩnh nếu cần; không crop mất người/vũ khí, không kéo méo ảnh.
- Không chèn intro/outro, nhạc nền, SFX, logo, subtitle burn-in, thumbnail hoặc tài nguyên ngoài nếu chưa được giao. Chỉ dùng voice kể truyện và 35 ảnh nguồn. Không sửa ảnh nguồn.
- Dùng timestamp TTS đã hiệu chỉnh theo tốc độ cuối, forced alignment hoặc nhận dạng tiếng nói kết hợp đối chiếu thủ công với text FINAL. Mốc dưới đây là **câu neo nội dung**, không phải timestamp cố định. Khi câu neo không khớp nguyên văn, tìm đoạn tương ứng trong FINAL rồi ghi câu thực tế vào timeline. Mỗi ảnh kéo dài đến mốc bắt đầu ảnh sau, bao gồm các đoạn chuyển tiếp liên quan; khoảng nghỉ chương giữ ảnh trước cho đến đầu chương kế. Ảnh 1 bắt đầu 0, ảnh 35 giữ đến hết voice; không có khoảng đen, gap hoặc overlap.
- Ghi `timeline.csv` hoặc `timeline.json` gồm: image, chapter, scene, start_sentence, end_sentence, start_seconds, end_seconds, duration_seconds, start_frame, end_frame (exclusive). Timestamp lấy từ voice thực tế sau 1.25x. Quy đổi mốc sang frame 30 fps trên timeline tích lũy, không làm tròn từng duration độc lập gây trôi đồng bộ.

## 4. Mapping 35 cảnh và câu neo chuyển ảnh

| Ảnh | Chương | Cảnh phải khớp hình | Mốc nội dung bắt đầu (đối chiếu FINAL) |
|---|---:|---|---|
| 1.png | 43 | Từ Hoài trong phòng đá, mảnh sứ vỡ, đèn dầu | Mở đầu chương: Từ Hoài không cúi xuống nhặt những mảnh sứ dưới chân. |
| 2.png | 43 | Từ Hoài đối diện hai người áo xám trước cửa đá | Hai người áo xám đang đứng trước một cánh cửa đá. |
| 3.png | 43 | Bốn người xuống núi ban đêm | Cách khu nhà đá nhiều sườn núi, bốn bóng người đang chậm rãi đi xuống một con đường đất. |
| 4.png | 43 | Vãn Ninh kiểm tra vai phải Hành Chu trong quán trà | Sau khi vào phòng, Vãn Ninh gọi Hành Chu cởi áo để xem thương thế. |
| 5.png | 43 | Chu Bình phát tác, co quắp trên giường | Đúng lúc ấy, phía sau bất ngờ vang lên tiếng rên đau đớn. |
| 6.png | 44 | Cả nhóm cứu chữa Chu Bình, Vãn Ninh lựa thuốc | Mở đầu chương 44, Hành Chu bước nhanh tới bên giường. |
| 7.png | 44 | Hành Chu đắp chăn cho Vãn Ninh ngủ gục; Chu Bình nằm phía xa | Gần sáng, Hành Chu tỉnh giấc vì đau vai. |
| 8.png | 44 | Diệp Linh Khê mang thức ăn sáng, Chu Bình tỉnh | Cửa phòng khẽ mở. Diệp Linh Khê bước vào, mang theo một ít thức ăn. |
| 9.png | 44 | Hai tu sĩ áo xám xuất hiện tại thôn | Diệp Linh Khê quay lại báo có hai tu sĩ vừa vào thôn. |
| 10.png | 45 | Đoàn xe dược liệu rời thôn buổi sáng | Mở đầu chương 45: quan sát, chuẩn bị và rời thôn cùng đoàn xe. Giữ ảnh 9 qua khoảng nghỉ chương nếu cần, nhưng ảnh 10 vẫn phải theo sau và chỉ dùng một lần. |
| 11.png | 45 | Hai áo xám chặn đoàn xe | Những người phía trước, dừng lại! |
| 12.png | 45 | Hành Chu đứng chắn xe đối đáp | Hành Chu đứng chắn trước bánh xe. |
| 13.png | 45 | Hành Chu và Diệp Linh Khê trò chuyện, hẹn uống rượu | Khi đoàn người tiếp tục lên đường, Diệp Linh Khê mới đến bên Hành Chu. |
| 14.png | 45 | Hai áo xám bí mật theo dõi | Nhưng phía sau, trên một sườn núi khuất bóng cây... |
| 15.png | 46 | Chu Bình ngồi xe nhìn quê nhà, đồng lúa vàng | Mở chương 46: hành trình rời vùng núi, tiến về quê nhà. |
| 16.png | 46 | Dân làng nhận ra Chu Bình | Chiếc xe tiến vào thôn. |
| 17.png | 46 | Chu Bình ôm hai con | Chu Bình chỉ đường đến một căn nhà nhỏ nằm gần cuối thôn. |
| 18.png | 46 | Vợ chồng và hai con đoàn tụ, nhóm Hành Chu đứng xa | Từ trong nhà, một phụ nhân nghe tiếng gọi vội vàng chạy ra. |
| 19.png | 46 | A Nguyệt tặng đồng tiền, Hành Chu nhận bằng tay trái | Sau bữa cơm, bé gái A Nguyệt chạy vào phòng, lấy ra một túi vải nhỏ. |
| 20.png | 46 | Hành Chu và Diệp Linh Khê trò chuyện bên hàng rào dưới trăng | Ánh trăng chiếu xuống khoảng sân nhỏ. |
| 21.png | 47 | Gặp Ngô Đại Hải tại Bạch Lộ | Mở chương 47: sắp xếp gia đình Chu Bình, sau đó đến Bạch Lộ gặp Ngô Đại Hải. |
| 22.png | 47 | Bốn người trở về Thanh Vân Tông cũ kỹ | Hành trình trở về chậm hơn rất nhiều so với lúc xuống núi. |
| 23.png | 47 | A Thạch bỏ bó củi chạy ra đón | Đúng lúc ấy, một bóng dáng nhỏ bé xuất hiện trên con đường phía trước. |
| 24.png | 47 | Kỷ Thanh La áo đen gặp Diệp Linh Khê áo đỏ | Không lâu sau, một bóng dáng quen thuộc xuất hiện. Kỷ Thanh La từ phía trên bước xuống. |
| 25.png | 47 | Tam trưởng lão nghiên cứu hai mẫu thuốc và ghi chép | Chu Bình được đưa vào một gian phòng yên tĩnh; sau đó mọi người chuyển phòng bàn chuyện mẫu thuốc. |
| 26.png | 48 | Hành Chu vẽ động tác đao pháp bằng tay trái, A Thạch quan sát | Mở chương 48: dưỡng thương, sau đó nghiên cứu đao pháp dưới mái hiên. |
| 27.png | 48 | Diệp Linh Khê dùng cành trúc, Hành Chu tập né bằng bộ pháp | Một bóng người bất ngờ che khuất ánh sáng trên mặt giấy; Diệp Linh Khê đến trao đổi về đòn đánh. |
| 28.png | 48 | Hành Chu viết thư giúp Chu Bình | Đến ngày thứ bảy kể từ khi trở về Thanh Vân Tông... sau đó Hành Chu đến thăm Chu Bình. |
| 29.png | 48 | Tam trưởng lão mở khóa căn nhà cũ, Hành Chu và Vãn Ninh đi theo | Rời khỏi phòng, Hành Chu bắt gặp Tam trưởng lão đang đứng dưới một gốc cây. |
| 30.png | 49 | Ba người khám phá phòng nghiên cứu Minh Trường Sinh | Mở chương 49: Tam trưởng lão mở hai cánh cửa sổ. |
| 31.png | 49 | Vãn Ninh xem sách thiếu trang, Tam trưởng lão cầm mảnh tre | Vãn Ninh nhờ Hành Chu lấy cuốn sách ở phía trên; phát hiện mảnh tre và phương thuốc thiếu trang. |
| 32.png | 49 | Diệp Linh Khê uống rượu dưới gốc cây, Hành Chu ngồi cạnh | Hành Chu đi tìm Diệp Linh Khê. |
| 33.png | 49 | Hành Chu tĩnh tâm điều hòa khí huyết; đao và đồng tiền cạnh bên | Đêm hôm ấy, Tạ Hành Chu trở về phòng. |
| 34.png | 49 | Nam nhân áo đen đối diện Từ Hoài, La quản sự đứng cạnh | Cùng lúc ấy, tại Hắc Thạch Cốc. |
| 35.png | 49 | Bóng người bị xiềng xích trong phòng tối; Từ Hoài cầm đèn, La quản sự và nam nhân áo đen | Cánh cửa đá nặng nề được mở ra. Giữ tới hết voice, không chèn hình kết khác. |

Các đoạn chuyển tiếp chưa có ảnh riêng (chẳng hạn Tam trưởng lão khám bệnh, cuộc nói chuyện về Minh Trường Sinh trước khi gặp Diệp Linh Khê) được giữ bằng ảnh gần nhất có liên quan, không tạo thêm ảnh hoặc cắt bỏ voice. Agent có thể điều chỉnh câu neo trong phạm vi cảnh tương ứng để khớp hình hơn, nhưng phải giữ thứ tự, đủ 35 ảnh và ghi rõ mốc thực tế.

## 5. Kiểm tra continuity hình ảnh trước render

- Tạ Hành Chu trẻ, không râu, áo xanh đen, đao; tay phải bị thương, không đảo tay hay cho vận đao khi chưa hồi phục. Vãn Ninh xinh đẹp, áo tím nhạt. Diệp Linh Khê là nữ, áo đỏ, trường thương. Kỷ Thanh La áo đen, lạnh lùng, kiếm tu. A Thạch là bé trai nhỏ, không phải thanh niên.
- Chu Bình ngoài ba mươi, gầy yếu, không phải ông lão hoặc nam nhân khỏe mạnh. Tam trưởng lão áo xám cũ giản dị; Từ Hoài áo xanh da trời tiên phong đạo cốt. Không nhầm hai người. Thanh Vân Tông nghèo, cũ kỹ, không nguy nga.
- Từ Hoài chỉ xuất hiện tại Hắc Thạch Cốc (1, 2, 34, 35); không xuất hiện trong đoàn xe hoặc Thanh Vân Tông. Ảnh 22 đúng bốn người; ảnh 23 thêm A Thạch; ảnh 24 đúng Kỷ Thanh La và Diệp Linh Khê; 25 không có Chu Bình vì đang nghỉ phòng khác. 26 là vẽ động tác chứ không nhìn chằm chằm thanh đao. 27 chỉ luyện bộ pháp bằng cành trúc. 29–31 đúng ba người. 34–35 đồng nhất ba nhân vật; 35 không lộ danh tính bóng người bị giam.
- Những lỗi đã từng xuất hiện trong quá trình tạo ảnh cần kiểm tra lại trên file thật do user lưu. Nếu còn lỗi, báo chính xác số ảnh và nội dung sai để user quyết định; không tự sinh ảnh mới, tự sửa hoặc bỏ qua cảnh. Có thể tiếp tục chuẩn bị voice/timeline trong khi ghi nhận lỗi, nhưng không gắn nhãn FINAL đạt QA nếu còn blocker ảnh nghiêm trọng.

## 6. Render kỹ thuật

- MP4 H.264 (libx264), 1920×1080, 16:9, 30 fps CFR, yuv420p, CRF 18–20 (đề xuất 19), preset medium hoặc phù hợp phần cứng, `-movflags +faststart`.
- AAC stereo 48 kHz 192 kbps; dùng voice master đã hoàn thiện. Không thay đổi tốc độ audio ở bước mux.
- Có thể render từng đoạn ảnh tĩnh bằng FFmpeg theo số frame đã tính, cùng codec/thông số, sau đó concat video và mux audio một lần. Không dùng zoompan. Kiểm tra duration cuối, không dùng `-shortest` để che lỗi thiếu voice. Nếu cần, làm tròn tổng video lên frame gần nhất để không cắt âm cuối; sai số audio/video tối đa khoảng một frame (có tính tới AAC padding).
- Dùng đường dẫn Windows có dấu cách đúng cách (PowerShell quote hoặc subprocess argument list). File tạm vào `_work` hoặc `_cache` trong Part7; không ghi đè nguồn, không xóa file của user. Kiểm tra dung lượng trống và log lỗi trước render. Không tự commit/push Git hoặc upload YouTube.

## 7. File cần bàn giao tại Part7

- `TONG-MON-CUA-NHUNG-KE-BI-THIEN-HA-TRUY-SAT-TAP-07-FINAL.mp4`
- `voice.wav` và `voice.mp3`
- `TAP-07-TTS-SCRIPT.txt`
- `timeline.csv` hoặc `timeline.json` (đủ 35 dòng/cảnh)
- `QA_REPORT.md` (kết quả kiểm tra thực tế, thông số, lỗi đã sửa và tồn đọng)
- Khuyến nghị giữ script dựng và log trong `_work` để tái tạo video khi cần.

## 8. QA bắt buộc trước bàn giao

- [ ] Đủ bảy chương FINAL đúng thứ tự; đối chiếu text sạch, không mất hoặc lặp lời, không sửa cốt truyện.
- [ ] Voice giống tập trước, rõ tên riêng; kiểm các đoạn nối, đầu/cuối mỗi chương; 1.25x đúng một lần, 2 giây nghỉ giữa chương; không clipping, không lặng bất thường.
- [ ] Đủ 35 ảnh nguồn, không dùng thumbnail/ảnh ngoài, không dùng ảnh trùng; đúng nội dung và continuity, mỗi ảnh một lần.
- [ ] Timeline khớp lời kể thực tế, start=0, không gap/overlap, đúng thứ tự, kết thúc đủ câu cuối chương 49.
- [ ] Kiểm khung đầu/giữa/cuối từng cảnh và ngay trước/sau mỗi điểm cắt: ảnh tĩnh, không zoom/rung/méo/đen, không nhảy ảnh sớm/muộn.
- [ ] ffprobe kiểm video H.264 1920×1080 30 fps CFR yuv420p, AAC 48 kHz stereo, duration và kích thước file; kiểm lỗi giải mã bằng FFmpeg (`-v error -i <file> -f null -`), nghe/xem lại phần cuối.
- [ ] Sửa lỗi phát hiện và kiểm lại trước khi gọi sản phẩm là FINAL; không đánh dấu PASS nếu chưa thực hiện kiểm tra.

Báo cáo cuối cho user phải ghi đường dẫn tuyệt đối video, thời lượng thực (hh:mm:ss), dung lượng, engine/giọng và cách áp dụng 1.25x, số chương, số ảnh, đường dẫn timeline, trạng thái QA từng mục và các lỗi chưa xử lý. Không báo thành công chỉ vì FFmpeg render xong. Không tự đăng video hoặc commit Git.
