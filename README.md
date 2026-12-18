# GeoTool — Hình học không gian lớp 11: Vẽ hình & Chứng minh

Web app một file (`index.html`, không cần cài đặt/build) chuyên cho **hình học không gian lớp 11**:

- **Vẽ hình** khối không gian theo phép chiếu song song (cabinet): cạnh nhìn thấy nét liền, cạnh khuất nét đứt tự động, mặt phẳng được nhắc trong đề tô màu cam, đường cao/hình chiếu nét đứt tím, ký hiệu cạnh bằng nhau và mũi tên song song.
- **Chứng minh bằng định lý/tính chất** — không nhập số đo, không tính toán: lời giải là các lập luận hình học (vuông góc đường–mặt phẳng, đường trung bình, Thales, ba đường vuông góc, dấu hiệu hai mặt phẳng song song…) theo từng khối.
- **Dán nguyên đề bài** (ô cuối trang, Ctrl+Enter): tự nhận dạng khối, trích xuất quan hệ (song song, vuông góc, trung điểm, mặt phẳng (SAD)…), kể cả đề **không dấu tiếng Việt** và đề OCR còn lỗi ký tự.
- **Ảnh đề bài + crop + OCR**: chọn file/kéo-thả/dán Ctrl+V → kéo khung crop ôm phần đề (di chuyển, 4 góc, tạo khung mới, xoay 90°) → tiền xử lý ảnh (phóng to + nhị phân Otsu) → OCR tiếng Việt bằng Tesseract.js điền vào ô dán đề để soát lại rồi phân tích.
- **Trắc nghiệm dạng mệnh đề**: đề có phương án A–D được tách riêng; tool kiểm tra từng phương án bằng tọa độ (song song/vuông góc đường–mặt và mặt–mặt, điểm thuộc mặt phẳng, trung điểm/trọng tâm, giao tuyến hai mặt phẳng, hình chiếu của điểm theo phương đường thẳng, khẳng định đúng/sai) và cho bấm chọn để chấm đúng/sai, kèm nút xem đáp án.
- **Bàn phím ký hiệu**: △ ∠ ⊥ ∥ ° √ π α β… và cụm chèn nhanh (“vuông tại A”, “AB ⊥ AC”…).
- **Xuất hình** PNG/SVG và chép đề + chứng minh.
- Nhật ký phân tích kèm **độ tin cậy** (đã khớp đáp án / vẽ được hình nhưng chưa khớp / thiếu dữ kiện).

## Khối hình được hỗ trợ

| Nhóm | Khối |
|---|---|
| Chóp | Tam giác đều, tứ giác đều, đáy hình bình hành (tâm O), chóp cụt đều |
| Lăng trụ đứng | Đáy tam giác đều, đáy hình vuông, đáy hình bình hành |
| Tứ diện | Vuông tại đỉnh (SA ⊥ đáy), đều, tổng quát 6 cạnh (kể cả đặt tên ABCD) |
| Hộp | Hộp chữ nhật, lập phương |

Đề hình phẳng (2D) không thuộc phạm vi bản này — tool báo rõ thay vì vẽ sai.

## Cách dùng nhanh

1. Chọn khối ở cột trái **hoặc** dán đề/ảnh đề vào khung phân tích ở cuối trang.
2. Xem hình vẽ (mặt phẳng nhắc trong đề tô cam) và chứng minh ở mục “Lời giải”.
3. Với câu trắc nghiệm: bấm một phương án để tự kiểm tra, hoặc “Xem đáp án”.

## Kiến trúc (trong `index.html`)

- Lõi toán thuần: mỗi khối khai báo bộ dựng tọa độ 3D (`build`), các mặt/cạnh, đoạn phụ (đường cao, hình chiếu, trung tuyến), góc đặc trưng, phần chứng minh theo định lý (`theory`) và lời giải mẫu.
- Đo đạc nội bộ chỉ phục vụ kiểm tra quan hệ (bằng nhau/song song/vuông góc/trung điểm) — không hiển thị số đo hay tính toán cho người dùng.
- Phân tích đề: sửa lỗi OCR hình học (`5.ABCD→S.ABCD`, token chữ-số, khoảng trắng trong `( SAD )`) → so khớp từ khóa không dấu → ánh xạ sang khối dựng hình.
- Vẽ 3D bằng chiếu cabinet; cạnh khuất tự động theo quan hệ mặt nhìn thấy/bị che của khối lồi; tô mặt theo độ sáng và thứ tự xa→gần.

## Kiểm chứng

Bộ test Node (require trực tiếp lõi trong file) gồm các nhóm: phân tích đề văn bản (kể cả không dấu, SAS, đề thiếu dữ kiện), OCR rác → dựng đúng khối, trích xuất mặt phẳng, trắc nghiệm mệnh đề (trung điểm, vuông góc đường–mặt, giao tuyến, trọng tâm, thuộc mặt phẳng, hai mặt phẳng song song, hình chiếu tổng quát, khẳng định sai), và hồi quy hình học 3D — tất cả PASS tại thời điểm phát hành bản này.

## Chạy thử

Mở `index.html` bằng trình duyệt, hoặc bản web: https://lechiboo8a6tt-cpu.github.io/geotool/

## Giấy phép / sử dụng

Tự do dùng cho học tập.
