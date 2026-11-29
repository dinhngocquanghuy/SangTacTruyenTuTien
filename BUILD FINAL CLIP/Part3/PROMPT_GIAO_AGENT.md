# NHIỆM VỤ: TẠO VIDEO AUDIO TRUYỆN TU TIÊN TẬP 3 FINAL

- Kênh YouTube: Tiên Vực Ký.
- Tên truyện: Tông Môn Của Những Kẻ Bị Thiên Hạ Truy Sát.
- Nội dung: Tập 3, từ Chương 15 đến hết Chương 21.

Hãy trực tiếp thực hiện toàn bộ quy trình tạo voice, dựng video, kiểm tra chất lượng và xuất video FINAL hoàn chỉnh để đăng YouTube. Không chỉ viết script hoặc hướng dẫn thực hiện.

## 1. VỊ TRÍ KỊCH BẢN FINAL

Truy cập thư mục:

`Downloads\Youtube 2\SangTacTruyenTuTien\03-MANUSCRIPTS\approved`

Tự xác định đường dẫn tuyệt đối tương ứng trên máy tính.

Đọc đầy đủ 7 file theo đúng thứ tự:

- CHUONG-0015-FINAL.md
- CHUONG-0016-FINAL.md
- CHUONG-0017-FINAL.md
- CHUONG-0018-FINAL.md
- CHUONG-0019-FINAL.md
- CHUONG-0020-FINAL.md
- CHUONG-0021-FINAL.md

Đây là toàn bộ kịch bản chính thức đã được tác giả review và chốt FINAL.

Tuyệt đối không sửa đổi, tóm tắt, thêm bớt nội dung hoặc sử dụng kịch bản của các tập trước.

## 2. VỊ TRÍ 10 HÌNH ẢNH MINH HỌA

Truy cập thư mục:

`Downloads\Youtube 2\SangTacTruyenTuTien\BUILD FINAL CLIP\Part3`

Trong thư mục đã có sẵn đúng 10 hình ảnh, từ 1.png đến 10.png.

Sử dụng trực tiếp 10 hình ảnh này. Không cần tạo thêm ảnh, không chỉnh sửa nội dung ảnh, không ghi đè file ảnh gốc.

Sắp xếp theo thứ tự số tự nhiên từ 1 đến 10, không sắp xếp theo thứ tự chuỗi ký tự khiến 10.png xuất hiện trước 2.png.

## 3. TẠO VOICE KỂ CHUYỆN — BẮT BUỘC

Sử dụng đúng công nghệ và cấu hình giọng đọc như Tập 1 và Tập 2.

Cấu hình:

- Công nghệ: Google gTTS.
- Ngôn ngữ: lang="vi".
- Tên miền: tld="com".
- Giọng đọc: nữ tiếng Việt.
- Giọng nữ trong trẻo, rõ ràng, tự nhiên, dễ nghe.
- Tốc độ tạo giọng gTTS: mặc định, slow=False.
- Tốc độ voice thành phẩm: 1.25x.
- Sử dụng bộ lọc FFmpeg atempo=1.25.
- Không thay đổi cao độ giọng đọc.
- WAV PCM s16le, 48000 Hz, stereo.
- Khoảng nghỉ giữa hai chương: đúng 2 giây.

Cấu hình tạo voice:

```python
gTTS(text=text, lang="vi", tld="com", slow=False)
```

Sử dụng FFmpeg để xử lý tốc độ:

```bash
ffmpeg -i input.mp3 -af "atempo=1.25" -ar 48000 -ac 2 -c:a pcm_s16le output.wav
```

Chỉ áp dụng atempo=1.25 một lần. Không được tăng tốc lần thứ hai khi dựng video.

Không tự ý sử dụng Edge TTS, ElevenLabs hoặc bất kỳ engine tạo giọng nào khác.

Phải giữ giọng đọc nhất quán xuyên suốt 7 chương.

Nếu xảy ra lỗi mạng hoặc lỗi giới hạn request của gTTS, thực hiện retry có giới hạn và tiếp tục từ đoạn chưa tạo thành công. Không tạo lại toàn bộ voice nếu các đoạn trước đã đạt yêu cầu.

## 4. LÀM SẠCH KỊCH BẢN TRƯỚC KHI TẠO VOICE

Đây là yêu cầu đặc biệt quan trọng vì các tập trước từng xảy ra lỗi voice đọc thành tiếng những dấu ký tự trong kịch bản.

Trước khi đưa văn bản vào gTTS:

- Loại bỏ toàn bộ dấu ngoặc kép thẳng và ngoặc kép cong.
- Loại bỏ ký hiệu Markdown.
- Loại bỏ dấu thăng, dấu sao định dạng và dấu phân cách kỹ thuật.
- Loại bỏ metadata, ghi chú kỹ thuật, trạng thái FINAL nếu có.
- Không đọc tên file.
- Không đọc đường dẫn thư mục.
- Không đọc các dòng đánh dấu kết thúc chương mang tính kỹ thuật.
- Không đọc thành tiếng những ký hiệu đặc biệt.

Chỉ giữ tiêu đề chương và toàn bộ nội dung truyện.

Giữ nguyên dấu câu phục vụ ngắt nghỉ tự nhiên và nội dung lời thoại.

Không được viết lại câu văn, sửa cốt truyện hoặc lược bỏ bất kỳ câu thoại nào.

Đọc tiêu đề mỗi chương đúng một lần.

Sau khi làm sạch, lưu lại toàn bộ văn bản thực tế được sử dụng để tạo voice vào:

`TAP-03-TTS-SCRIPT.txt`

Kiểm tra ranh giới giữa các đoạn voice và giữa các chương, tuyệt đối không đọc lặp câu hoặc mất chữ.

## 5. CRITICAL — QUY TẮC SỬ DỤNG 10 HÌNH ẢNH

**Trong toàn bộ video Tập 3, mỗi hình ảnh chỉ được xuất hiện đúng một lần.**

Thứ tự hiển thị bắt buộc:

1.png → 2.png → 3.png → 4.png → 5.png → 6.png → 7.png → 8.png → 9.png → 10.png.

Không được quay lại bất kỳ hình ảnh nào đã hiển thị trước đó.

Không được chia đều thời lượng voice cho 10 ảnh.

Không được giới hạn mỗi ảnh trong 10 giây.

Không được tạo vòng lặp slideshow.

Không được chuyển ảnh chỉ vì ảnh đã hiển thị quá lâu.

Mỗi hình ảnh phải được giữ nguyên trên màn hình trong suốt đoạn voice có nội dung liên quan đến hình ảnh đó, cho đến khi câu chuyện chuyển sang nội dung phù hợp với hình ảnh kế tiếp.

Một hình ảnh có thể hiển thị liên tục trong vài phút, mười phút hoặc lâu hơn tùy theo diễn biến câu chuyện.

Toàn bộ video chỉ có đúng 10 đoạn hiển thị ảnh và đúng 9 lần chuyển cảnh giữa các ảnh.

## 6. NỘI DUNG VÀ MỐC CHUYỂN CẢNH CỦA TỪNG ẢNH

Dưới đây là hướng dẫn đồng bộ hình ảnh với nội dung truyện.

Các câu neo bên dưới là mốc tham chiếu để tìm trong kịch bản FINAL. Agent phải đối chiếu nguyên văn file thực tế và xác định timestamp chính xác trong voice thành phẩm.

| Ảnh | Nội dung | Mốc bắt đầu đề xuất |
|---|---|---|
| 1.png | Toàn cảnh Thanh Vân Tông và các nhân vật | Bắt đầu đọc Chương 15 |
| 2.png | Lục Văn Sơn, hộp đồng và mảnh ngọc bí ẩn | Chương 15, đoạn Lục Văn Sơn lấy chiếc hộp đồng ra |
| 3.png | Tam trưởng lão hướng dẫn Hành Chu luyện đao | Bắt đầu Chương 16 |
| 4.png | Hành trình tới Bạch Khê | Chương 17, sau khi nhóm quyết định xuống núi |
| 5.png | Nhóm Hành Chu theo dõi những kẻ tìm cửa đá | Cuối Chương 17, khi phát hiện người lạ làm việc trong đêm |
| 6.png | Khám phá hang đá, dấu đao và ghi chép luyện thể | Chương 18, khi cả nhóm phát hiện hang đá bí mật |
| 7.png | Hành Chu chiến đấu bảo vệ đồng môn | Bắt đầu Chương 19 |
| 8.png | Bí mật dưới cầu đá và Vãn Ninh phát bệnh | Bắt đầu Chương 20 |
| 9.png | Hành Chu quan tâm, mang canh nóng cho Vãn Ninh | Chương 21, cảnh Hành Chu mang canh tới phòng Vãn Ninh |
| 10.png | Thiếu phụ cầu cứu, mở ra bí ẩn mới | Cuối Chương 21, khi thiếu phụ xuất hiện tại sơn môn |

Nguyên tắc xác định thời điểm chuyển ảnh:

- Đọc và hiểu toàn bộ nội dung 7 chương.
- Tạo voice hoàn chỉnh trước khi dựng video.
- Xác định timestamp thực tế của các câu neo chuyển cảnh.
- Chỉ chuyển sang hình tiếp theo khi lời kể bắt đầu phù hợp với nội dung hình đó.
- Những đoạn trung gian không có ảnh riêng thì tiếp tục giữ ảnh hiện tại.
- Không chuyển sang ảnh kế tiếp quá sớm làm lộ tình tiết chưa được kể.
- Trong khoảng nghỉ 2 giây giữa các chương, giữ nguyên ảnh hiện tại cho đến khi bắt đầu nội dung tiếp theo.
- Ảnh 10.png phải được giữ đến khi voice kết thúc hoàn toàn.

Lưu ý: Một số ảnh mang tính minh họa tổng quát và có thể chứa nhân vật phụ không xuất hiện chính xác trong cảnh truyện. Không được sửa nội dung voice để khớp với những chi tiết thừa trong ảnh.

Không tự ý thay đổi thứ tự 10 ảnh.

## 7. CRITICAL — ẢNH TĨNH TUYỆT ĐỐI

ĐÂY LÀ YÊU CẦU NGHIÊM NGẶT, KHÔNG ĐƯỢC VI PHẠM TRONG BẤT KỲ TRƯỜNG HỢP NÀO.

Mỗi hình ảnh phải đứng yên tuyệt đối trong toàn bộ thời gian hiển thị, giống như đang mở một file PNG trên màn hình máy tính.

Các tập trước đã từng gặp lỗi hình ảnh rung lắc và giật nhẹ khiến người xem rất khó chịu. Tuyệt đối không được lặp lại lỗi này.

Nghiêm cấm:

- Rung lắc hình ảnh.
- Giật hình.
- Camera shake.
- Jitter.
- Zoom in.
- Zoom out.
- Ken Burns.
- Pan hoặc tilt.
- Di chuyển hình ảnh.
- Xoay hoặc nghiêng hình.
- Hiệu ứng parallax.
- Hiệu ứng 2.5D.
- Chuyển động tóc, quần áo hoặc nhân vật.
- Hiệu ứng ánh sáng nhấp nháy.
- Thay đổi độ sáng theo thời gian.
- Hiệu ứng biến dạng hình ảnh.
- Sử dụng AI image-to-video.
- Sử dụng keyframe làm hình ảnh chuyển động.
- Sử dụng bộ lọc zoompan của FFmpeg.

Không được tự sáng tạo hiệu ứng để video trông sinh động hơn.

Chỉ sử dụng các frame tĩnh được tạo từ ảnh PNG gốc.

Có thể sử dụng FFmpeg với -loop 1 để duy trì một hình ảnh tĩnh trong thời lượng cần thiết.

Frame đầu tiên, frame giữa và frame cuối cùng của mỗi đoạn ảnh phải có cùng bố cục, vị trí, kích thước và độ sáng, ngoại trừ sai số nén video không đáng kể.

## 8. QUY TẮC CHUYỂN CẢNH

Chỉ sử dụng HARD CUT.

Tại timestamp đã xác định, chuyển trực tiếp từ hình ảnh hiện tại sang hình ảnh tiếp theo.

Không sử dụng:

- Fade in hoặc fade out.
- Crossfade.
- Dissolve.
- Slide transition.
- Zoom transition.
- Flash transition.
- Shake transition.
- Màn hình đen giữa các ảnh.

Voice phải phát liên tục, không bị ngắt hoặc giật khi chuyển ảnh.

Không thêm hiệu ứng âm thanh vào thời điểm chuyển cảnh.

## 9. QUY TRÌNH DỰNG VIDEO

Thực hiện theo đúng thứ tự:

Bước 1: Kiểm tra đủ 7 file kịch bản FINAL và 10 file PNG.

Bước 2: Đọc toàn bộ kịch bản, làm sạch văn bản dành cho TTS.

Bước 3: Chia văn bản thành các đoạn phù hợp để tạo voice bằng Google gTTS.

Bước 4: Tạo đầy đủ voice của 7 chương.

Bước 5: Áp dụng atempo=1.25, giữ nguyên cao độ giọng đọc.

Bước 6: Ghép voice theo đúng thứ tự chương, chèn khoảng nghỉ 2 giây giữa các chương.

Bước 7: Kiểm tra voice, đảm bảo không thiếu chữ, không lặp câu, không đọc ký hiệu đặc biệt.

Bước 8: Xác định timestamp thực tế của 10 mốc hình ảnh dựa trên nội dung voice.

Bước 9: Tạo timeline gồm đúng 10 đoạn hình ảnh với thời lượng tương ứng.

Bước 10: Dựng video từ 10 đoạn ảnh tĩnh bằng FFmpeg.

Bước 11: Ghép master voice vào video.

Bước 12: Kiểm tra chất lượng và xuất video FINAL.

Không xác định timestamp bằng cách chia đều tổng thời lượng audio.

Ưu tiên xác định mốc thời gian bằng vị trí đoạn văn đã tạo TTS, số mẫu PCM hoặc forced alignment.

Timestamp phải được tính dựa trên voice sau khi đã áp dụng tốc độ 1.25x.

## 10. THÔNG SỐ KỸ THUẬT VIDEO FINAL

- Định dạng: MP4.
- Độ phân giải: 1920 × 1080.
- Tỷ lệ khung hình: 16:9.
- Frame rate: 30 FPS.
- Video codec: H.264.
- Pixel format: yuv420p.
- CRF: 18–20.
- Tune: stillimage.
- Audio codec: AAC.
- Audio bitrate: 192 kbps.
- Audio sample rate: 48000 Hz.
- Audio channels: Stereo.
- Faststart: Bật.
- Không watermark.

Giữ nguyên tỷ lệ gốc của hình ảnh.

Nếu ảnh không đúng hoàn toàn tỷ lệ 16:9, sử dụng resize và padding cố định. Không kéo giãn, không cắt mất nhân vật và không thay đổi kích thước hình ảnh trong thời gian phát.

Tổng thời lượng video phải khớp với tổng thời lượng master voice, trong giới hạn làm tròn frame.

Không ép video phải đạt một thời lượng định trước.

## 11. CÁC NỘI DUNG KHÔNG ĐƯỢC TỰ Ý THÊM

- Không thêm nhạc nền.
- Không thêm hiệu ứng âm thanh.
- Không thêm intro.
- Không thêm outro.
- Không thêm lời kêu gọi đăng ký kênh.
- Không thêm quảng cáo.
- Không chèn chữ lên hình ảnh.
- Không chèn logo hoặc watermark.
- Không gắn cứng phụ đề vào video.
- Không thêm bất kỳ hình ảnh nào ngoài 10 ảnh đã cung cấp.

Chỉ có voice kể chuyện và 10 hình ảnh minh họa tĩnh.

## 12. VỊ TRÍ LƯU VIDEO FINAL

Bắt buộc lưu video FINAL trực tiếp trong thư mục đang chứa 10 hình ảnh:

`Downloads\Youtube 2\SangTacTruyenTuTien\BUILD FINAL CLIP\Part3`

Tên video:

`TONG-MON-BI-TRUY-SAT-TAP-03-FINAL.mp4`

Các file thành phẩm và tài liệu kiểm tra cũng lưu tại thư mục Part3:

- TONG-MON-BI-TRUY-SAT-TAP-03-FINAL.mp4
- TAP-03-VOICE-FULL.wav
- TAP-03-TTS-SCRIPT.txt
- TAP-03-TIMELINE.csv
- TAP-03-QA-REPORT.md
- TONG-MON-BI-TRUY-SAT-TAP-03-FINAL.srt
- TONG-MON-BI-TRUY-SAT-TAP-03-FINAL.vtt

Có thể tạo thư mục WORK bên trong Part3 để lưu các file tạm, script Python, voice từng đoạn và dữ liệu trung gian.

Tuy nhiên, file MP4 FINAL bắt buộc nằm trực tiếp trong Part3, cùng cấp với 1.png đến 10.png.

Không xóa hoặc ghi đè 10 hình ảnh gốc.

Không chỉnh sửa file kịch bản trong thư mục approved.

Không tự ý commit hoặc push GitHub.

## 13. KIỂM TRA CHẤT LƯỢNG TRƯỚC KHI BÀN GIAO

Bắt buộc kiểm tra toàn bộ các điều kiện sau:

### Kiểm tra voice

- [ ] Đọc đầy đủ Chương 15 đến Chương 21.
- [ ] Sử dụng đúng Google gTTS tiếng Việt.
- [ ] Tốc độ chính xác 1.25x.
- [ ] Giọng nữ nhất quán.
- [ ] Không đọc dấu ngoặc kép.
- [ ] Không đọc ký hiệu Markdown.
- [ ] Không thiếu câu hoặc lặp câu.
- [ ] Không đọc lặp tiêu đề chương.
- [ ] Khoảng nghỉ giữa chương đúng 2 giây.
- [ ] Kiểm tra phát âm các tên riêng Tạ Hành Chu, Vãn Ninh, Kỷ Thanh La, A Thạch, Tam trưởng lão, Lục Văn Sơn, Bạch Khê, Bạch Lộ và Thanh Vân Tông.

### Kiểm tra hình ảnh

- [ ] Sử dụng đủ đúng 10 ảnh.
- [ ] Đúng thứ tự từ 1.png đến 10.png.
- [ ] Mỗi ảnh xuất hiện đúng một lần.
- [ ] Không có vòng lặp ảnh.
- [ ] Chỉ có 9 lần chuyển cảnh.
- [ ] Thời điểm chuyển ảnh phù hợp với nội dung voice.
- [ ] Không chia đều thời lượng ảnh.
- [ ] Không rung lắc dù chỉ một chút.
- [ ] Không giật hình.
- [ ] Không zoom.
- [ ] Không chuyển động nhân vật.
- [ ] Không có màn hình đen.
- [ ] Chỉ sử dụng Hard Cut.

### Kiểm tra video FINAL

- [ ] Độ phân giải 1920 × 1080.
- [ ] Frame rate 30 FPS.
- [ ] Video và voice kết thúc đồng thời.
- [ ] Không có nhạc nền.
- [ ] Không có watermark.
- [ ] File MP4 phát được bình thường.
- [ ] Phụ đề SRT/VTT khớp với voice.
- [ ] File FINAL nằm trực tiếp trong thư mục Part3.

Trước khi render toàn bộ video, hãy tạo một đoạn test ngắn sử dụng các ảnh có sẵn để xác nhận hình ảnh đứng yên tuyệt đối và chuyển cảnh không bị giật.

Sau khi render FINAL, kiểm tra frame đầu, giữa và cuối của từng đoạn ảnh để phát hiện bất kỳ chuyển động ngoài ý muốn nào.

Nếu phát hiện lỗi, phải sửa và kiểm tra lại trước khi báo hoàn thành.

## 14. BÁO CÁO KẾT QUẢ

Sau khi hoàn thành, báo cáo:

- Đường dẫn tuyệt đối của video FINAL.
- Tổng thời lượng video.
- Dung lượng file MP4.
- Tổng thời lượng voice.
- Công nghệ và tốc độ voice đã sử dụng.
- Timestamp bắt đầu và kết thúc của từng ảnh trong 10 ảnh.
- Tổng số lần chuyển cảnh.
- Kết quả kiểm tra chất lượng voice.
- Kết quả kiểm tra ảnh tĩnh.
- Các lỗi đã phát hiện và cách xử lý.

Không báo hoàn thành nếu chưa có file video MP4 thực tế.

**Mục tiêu cuối cùng: Một video audiobook Tập 3 hoàn