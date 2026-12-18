# GeoTool — Tool giải toán hình, ký hiệu toán học & vẽ hình theo đề

Web app (một file `index.html`, không cần cài đặt / build) giúp:

0. **Dán nguyên đề bài → tự vẽ hình** — dán văn bản đề (ô “Dán đề bài & vẽ hình tự động” ở cuối trang, hoặc Ctrl+Enter): tool nhận dạng loại hình, đọc các đoạn thẳng/góc (kể cả số thập phân `3,5`, phân số `3/2`, căn `2√3`, `căn 3`), tự chọn form, điền số và vẽ. Nhật ký phân tích hiện rõ: hình nào, đọc được đoạn nào, thiếu dữ kiện nào (thiếu thì dùng mặc định của form và cảnh báo đúng tên trường cần sửa). Bài lớp 11 **mặc định ở chế độ hình cấu hình** (chứng minh bằng định lý/tính chất, không tính số) — chỉ chuyển sang tính số khi đề vừa yêu cầu tính thể tích/diện tích/độ dài/khoảng cách vừa có số đo cụ thể. Ở chế độ này: ẩn nhãn độ dài/thể tích tự chế, bảng số đo và đề tự sinh số; lời giải là chứng minh định lý theo từng khối (vuông góc đường–mặt, đường trung bình, Thales, ba đường vuông góc…). Bật/tắt thủ công bằng ô “Chế độ hình cấu hình” ở cột trái (chọn một khối 3D từ dropdown cũng tự bật).
1. **Vẽ hình theo đề bằng form** — chọn hình, nhập số đo vào form, tool dựng hình đúng tỉ lệ.
2. **Ký hiệu toán học chuẩn** — tự động vẽ vạch cạnh bằng nhau, ô vuông góc vuông, mũi tên song song, cung góc kèm số đo.
3. **Giải toán + lời giải từng bước** — chu vi, diện tích, độ dài cạnh, số đo góc, đường cao/trung tuyến/bán kính (tam giác), đường chéo (tứ giác).
4. **Bàn phím ký hiệu** — △ ∠ ⊥ ∥ ° √ π α β … và cụm chèn nhanh ("vuông tại A", "AB ⊥ AC"…), bấm để chèn vào ô soạn đề.
5. **Kéo điểm trực tiếp** trên hình — số đo cập nhật tức thì.
6. **Xuất hình** PNG / SVG, chép đề + lời giải.
7. **Ảnh đề bài + crop + OCR** — nhập ảnh chụp đề bằng chọn file / kéo-thả / dán Ctrl+V; khung crop kéo-thả (di chuyển, 4 góc, tạo khung mới từ vùng tối, xoay 90° cho ảnh chụp lệch); áp dụng crop ra ảnh riêng rồi đọc chữ tiếng Việt bằng Tesseract.js (tải lần đầu khi có mạng) — chữ điền vào ô dán đề để soát lại rồi phân tích như dán văn bản. Không có mạng/OCR lỗi: ảnh đã crop vẫn hiện để gõ lại đề thủ công. Trước khi OCR có bước tiền xử lý ảnh (phóng to + xám + nhị phân Otsu) và lớp sửa lỗi ký tự OCR hình học (`48CD→ABCD`, `S8→SB`, `Ø→O`…) kèm nhận dạng chóp theo mẫu điểm `S.ABCD` kể cả khi chữ “chóp” bị đọc sai — đề rác OCR vẫn dựng đúng hình thay vì rơi về hình phẳng mặc định.
8. **Tự luận + trắc nghiệm** — dán đề có phương án A–D (nhiều dòng hoặc liền nhau): tool tách thân đề/phương án, vẽ hình từ thân đề, tự khớp đáp án đúng (đối chiếu trị số tính được với từng phương án kể cả biểu thức căn/phân số/biến số, hoặc kiểm tra mệnh đề song song/vuông góc/trung điểm bằng toạ độ), hiện khung trắc nghiệm bấm chọn để chấm đúng/sai và nút xem đáp án. Đề không có phương án là tự luận (vẽ hình + lời giải/chứng minh như cũ). Nút **Sinh câu trắc nghiệm** tạo câu hỏi tính (thể tích/diện tích/góc…) với các phương án nhiễu từ chính hình đang vẽ để tự luyện. Ký hiệu mặt phẳng `(SAD)`/`( SBC )` được chuẩn hóa khoảng trắng, hiểu là mặt phẳng qua các điểm đó: dùng để kiểm tra mệnh đề ⊥/∥ với mặt phẳng và được tô cam trên hình 3D.
9. **Nâng cấp xử lý toàn diện** — đọc đề không dấu tiếng Việt; sửa lỗi OCR hình học chuyên biệt (`5.ABCD→S.ABCD`, token chữ-số); nhận diện chóp theo mẫu điểm `S.ABCD` kể cả khi mất chữ “chóp”; điểm phụ do đề đặt (trung điểm/trọng tâm, kể cả định nghĩa ngay trong phương án); máy kiểm tra mệnh đề: giao tuyến hai mặt phẳng, điểm thuộc mặt phẳng, trọng tâm/trung điểm cần tìm, song song–vuông góc giữa hai mặt phẳng, câu hỏi “khẳng định sai”, và hình chiếu song song tổng quát của một điểm lên mặt phẳng theo phương đường thẳng (tính tọa độ hình chiếu rồi đối chiếu phương án); tứ diện đặt tên ABCD được ánh xạ sang đỉnh S; dòng độ tin cậy phân tích trong nhật ký. Bộ kiểm thử “huấn luyện” gồm các đề biến thể (không dấu, giao tuyến, thuộc mặt phẳng, trọng tâm, hai mặt phẳng, hình chiếu tổng quát).

## Chạy thử

Mở trực tiếp `index.html` bằng trình duyệt (hoặc xem bản nhúng trong chat). Không cần server, không cần internet.

## Các hình đã hỗ trợ (MVP)

### Tam giác
| Hình | Dữ kiện nhập | Ghi chú |
|---|---|---|
| Tam giác thường | 3 cạnh AB, AC, BC | Kiểm tra bất đẳng thức tam giác, diện tích bằng Heron |
| Tam giác vuông tại A | 2 cạnh góc vuông | BC suy ra bằng Pythagore |
| Tam giác vuông tại A | Cạnh huyền BC + 1 cạnh | AC = √(BC² − AB²) |
| Tam giác cân tại A | Cạnh bên AB = AC + đáy BC | Đường cao = trung tuyến |
| Tam giác đều | Cạnh a | S = a²√3/4 |

### Tứ giác
| Hình | Dữ kiện nhập |
|---|---|
| Hình chữ nhật | AB, AD |
| Hình vuông | Cạnh a |
| Hình bình hành | Đáy AB, cạnh AD, ∠A |
| Hình thoi | 2 đường chéo AC, BD (hoặc cạnh + ∠A) |
| Hình thang cân | Đáy lớn DC, đáy nhỏ AB, cạnh bên AD |
| Tứ giác lồi | 4 cạnh AB, BC, CD, DA + đường chéo AC |

Mỗi hình có sẵn vài **bài mẫu** trong dropdown "Bài mẫu".

### Lớp 11 · Hình học không gian (vẽ chiếu cabinet, nét khuất đứt, kèm chứng minh)

| Khối | Dữ kiện nhập | Tâm tính / chứng minh mẫu |
|---|---|---|
| Chóp tam giác đều S.ABC | Cạnh đáy a, chiều cao SO | SO ⊥ đáy, SA=SB=SC; góc nhị diện (SBC)/(ABC) = ∠SMO |
| Chóp tứ giác đều S.ABCD | Cạnh đáy a, chiều cao SO | ∠SMO là góc hai mặt bên–đáy |
| Chóp S.ABCD đáy bình hành (tâm O) | AB, AD, ∠BAD, SO (đề không số đo vẫn vẽ được) | Chiếu O lên (SAD) theo phương SB = trung điểm SD (đường trung bình △SBD); OM vẽ sẵn trên hình |
| Chóp cụt đều | a, a′, h | (A′B′C′) ∥ (ABC) qua Thales; thể tích qua hiệu hai chóp |
| Lăng trụ đứng đáy tam giác đều | a, AA′ | Mặt bên ⊥ đáy; góc A′B với đáy = ∠A′BA |
| Lăng trụ đứng đáy vuông | a, AA′ | Thể tích, xung quanh, góc A′B |
| Lăng trụ đứng đáy bình hành | AB, AD, ∠BAD, AA′ | Đáy bình hành lớp 11 (dạng hộp đứng) |
| Tứ diện SA⊥(ABC), △ABC vuông tại A | AB, AC, SA | AB⊥(SAC); khoảng cách A→(SBC) với 1/d² = Σ1/cạnh² |
| Tứ diện đều | Cạnh a | V = a³√2/12; góc SA với đáy = atan√2 |
| Tứ diện tổng quát | 6 cạnh | Dựng S giao 3 mặt cầu; V = ⅓·S·SH, d = 3V/S |
| Hình hộp chữ nhật | AB, AD, AA′ | Đường chéo khối 2 lần Pythagore; góc A′C với đáy |
| Hình lập phương | Cạnh a | BD ⊥ (ACC′A′) ⇒ BD ⊥ A′C |

Hình 3D dùng phép chiếu song song (cabinet): cạnh khuất vẽ nét đứt tự động theo quan hệ mặt nhìn thấy/bị che của khối lồi; chiều cao/hình chiếu/trung tuyến vẽ thêm đoạn tím/xanh để học sinh nhìn ra yếu tố vuông góc.

## Kiến trúc code (trong `index.html`)

- **Lõi toán thuần** (`SHAPE_DEFS`, `measure`, `classify`, `pointFromDistances`…): mỗi hình = khai báo form (`fields`) + bộ dựng toạ độ (`build`) + sinh đề (`statement`) + lời giải (`steps`). Thêm hình mới = thêm một mục vào bảng này, giao diện tự sinh form.
- **Đo đạc dùng chung**: cạnh, góc, chu vi, diện tích (shoelace) tính từ toạ độ đỉnh — kể cả khi kéo điểm.
- **Vẽ SVG**: đổi toạ độ toán học (y hướng lên) sang SVG (y hướng xuống) với phép co giãn đồng dạng giữ tỉ lệ thật.
- Kiểm tra hợp lệ bằng tiếng Việt: số ≤ 0, vi phạm bất đẳng thức tam giác, cạnh huyền ≤ cạnh góc vuông, đáy nhỏ ≥ đáy lớn…

## Kiểm chứng

- Cú pháp JS: `node --check` ✔
- Test logic (Node, require trực tiếp lõi trong file): **38/38 PASS** (2D) + **57/57 PASS** (lớp 11 & hình thang thường) — gồm 3–4–5, Heron, tam giác đều/cân, hình thoi 6–8 (cạnh 5, S=24), hình thang cân (S=8√21), bình hành sin 60°, thể tích chóp/lăng trụ/tứ diện/hộp, góc SAO, góc A′CA của lập phương (atan 1/√2), khoảng cách A→(SBC) của tứ diện vuông, và các trường hợp nhập liệu sai phải báo lỗi đúng.
- Quét sinh chữ cho cả 24 hình × (mặc định + mọi bài mẫu): 296 lượt gọi đề/lời giải/chứng minh/thông tin thêm — **0 lỗi, 0 NaN/undefined**.
- Test phân tích đề văn bản (`parseProblem`): 19 đề mẫu PASS — vuông tại A/B, cân `AB = AC = 5` viết liền, SAS suy cạnh thứ ba bằng định lý cos, chóp đều “cạnh đáy bằng 6”, tứ diện vuông, lăng trụ/hộp/chóp cụt/lập phương, số thập phân phẩy, `2√3`, `căn 3`, phân số; đề thiếu dữ kiện phải báo đúng trường thiếu. Kể cả đề **không có số đo** dạng cấu hình (“hình chóp S.ABCD đáy bình hành tâm O, hình chiếu song song của O lên (SAD) theo phương SB”) — nhận dạng đúng khối đáy bình hành, vẽ sẵn trung điểm của SD và OM ∥ SB lên hình.
- Đối chiếu mọi `id` mà JS tham chiếu đều tồn tại trong HTML; mọi khóa bài mẫu đều nằm trong trường của form.

## Lộ trình tiếp theo (đề xuất)

1. **Nhập đề bằng văn bản tự do tiếng Việt** — ✅ đã xong (mục 0 ở trên): parse từ "Cho △ABC vuông tại A, AB=3, AC=4" tới đề chóp/lăng trụ/tứ diện đầy đủ.
2. **Nhận dạng ảnh đề bài (OCR)** — chụp/upload ảnh, trích xuất số đo và hình vẽ sẵn có.
3. **Hình tròn** — đường tròn, tiếp tuyến, góc nội tiếp/tâm, cung và dây cung.
4. **Công thức kiểu sách giáo khoa** — render bằng KaTeX (phân số, căn bậc hai, diện tích S△…).
5. **Phép biến hình phẳng lớp 11** — tịnh tiến, quay, đối xứng trục/tâm, vị tự; và **mặt cầu / hình trụ / hình nón** (lớp 12).
6. **Xuất phiếu bài tập PDF** — đề + hình + lời giải để in/chia sẻ.

## Giấy phép / sử dụng

Tự do dùng cho học tập. Số đo trong một bài phải cùng đơn vị (cm, m…).
