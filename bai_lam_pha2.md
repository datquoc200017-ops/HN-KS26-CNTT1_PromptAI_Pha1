# BÀI LÀM PHA 2 – HACKATHON 02

- **Mã đề:** 07
- **Họ tên:** Phạm Quốc Đạt
- **Lớp:** CNTT1
- **Link repository Pha2:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini

> Pha 2 (20 phút cuối). Mỗi mục: mở cuộc trò chuyện mới, gửi nguyên văn prompt đã viết trong bai_lam_pha1.md, dán câu trả lời và link chia sẻ vào đây. Xong, kéo thả file này vào repository Pha2.

## 4.2. Trích xuất tin nhắn đặt vé vào cổng ra JSON

**KET QUA AI**

```text
[
  {
    "loai_ve": "VECH",
    "ngay_choi": "2026-12-20",
    "nguoi_lon": 2,
    "tre_em": 1,
    "loai_tu": "nho",
    "ghi_chu": null
  },
  {
    "loai_ve": "VECN",
    "ngay_choi": "2027-01-03",
    "nguoi_lon": 3,
    "tre_em": 0,
    "loai_tu": null,
    "ghi_chu": "Một người đang bó bột tay"
  },
  {
    "loai_ve": "VEVIP",
    "ngay_choi": null,
    "nguoi_lon": 4,
    "tre_em": 0,
    "loai_tu": "lon",
    "ghi_chu": "Một bạn đi xe lăn"
  }
]
```

**Link trò chuyện:**

## 4.3. Báo giá bằng Chain-of-Thought

**KET QUA AI**




**Link trò chuyện:**

### b) Kiểm tra kết quả AI

### Kết quả thực thi mẫu (từ dữ liệu tệp đính kèm)

* **Bước 1: Tính tiền vé người lớn**
  Đoàn có 8 người lớn mua vé cả ngày (VECN giá 250.000 đồng/vé):
  `8 x 250.000 = 2.000.000 đồng`

* **Bước 2: Tính tiền vé trẻ em**
  4 trẻ em cao từ 1,05 m đến 1,3 m (thuộc nhóm từ 1 m đến 1,4 m, tính 60% giá vé người lớn) và 2 bé dưới 1 m (miễn phí):
  `(4 x 250.000 x 60%) + (2 x 0) = 600.000 đồng`

* **Bước 3: Tính tổng tiền vé (Bước 1 + Bước 2)**
  `2.000.000 + 600.000 = 2.600.000 đồng`

* **Bước 4: Tính tiền giảm giá đoàn (nếu có)**
  Đoàn có đủ 8 người lớn nên được giảm 10% trên tổng tiền vé:
  `2.600.000 x 10% = 260.000 đồng`

* **Bước 5: Tính tiền phụ thu (nếu có)**
  Đoàn thuê 6 áo phao với giá 40.000 đồng/chiếc:
  `6 x 40.000 = 240.000 đồng`

* **Bước 6: Tính tổng tiền thanh toán cuối cùng**
  `(2.600.000 - 260.000) + 240.000 = 2.580.000 đồng`

[RESULT: 2.580.000 đồng]

## 4.4. Dây chuyền xử lý khiếu nại – kết quả Trạm 1

**KET QUA AI**

```text
{
  "loai_su_co": "dong_khu_choi",
  "so_khach": 4,
  "so_khu_bi_dong": 2,
  "tom_tat": "Gia đình 4 người phản ánh khu trượt nước chính và khu sóng nhân tạo đóng cả ngày không báo trước."
}
```

**Link trò chuyện:**

## 4.5. Prompt chấm bài theo Rubric

**KET QUA AI**

```text
1. Phân tích chi tiết các lỗi trừ điểmLỗi 1 (Tiêu chí Đúng thông tin - Sai giá vé):Trích nguyên văn câu sai: "Vé chiều bên em 150k thôi ạ"   Giải thích lý do sai: Tư vấn sai giá vé buổi chiều (VECH). Theo thông tin chuẩn của công ty, giá vé là 180.000 đồng/vé người lớn, không phải 150.000 đồng.   Đề xuất câu sửa lại: "Giá vé buổi chiều (VECH) hiện tại là 180.000 đồng/vé người lớn ạ."Lỗi 2 (Tiêu chí Đúng thông tin - Sai chính sách thời tiết):Trích nguyên văn câu sai: "Mưa mà đóng cửa thì bên em hoàn tiền mặt 100% cho chị nha."   Giải thích lý do sai: Tư vấn sai chính sách bồi hoàn khi công viên đóng cửa do thời tiết. Công ty không hoàn tiền mặt; với trường hợp khách mới vào 1 tiếng (dưới 2 giờ), khách sẽ được tặng 1 vé cùng loại có hạn sử dụng trong 30 ngày.   Đề xuất câu sửa lại: "Trong trường hợp công viên phải đóng cửa do mưa to khi chị mới vào được 1 tiếng (dưới 2 giờ), bên em sẽ tặng chị 01 vé cùng loại có giá trị sử dụng trong vòng 30 ngày (chính sách bên em không áp dụng hoàn tiền mặt ạ)."Lỗi 3 (Tiêu chí Đầy đủ - Thiếu thông tin kêu gọi hành động):Trích nguyên văn câu sai: (Thiếu nội dung trong toàn bài, kết thúc bằng câu: "Cần gì ới em nhé!")   Giải thích lý do sai: Dù đã trả lời 2 câu hỏi của khách nhưng bài làm thiếu bước mời khách cung cấp ngày đi chơi và số lượng vé để hỗ trợ đặt vé theo yêu cầu của Rubric.   Đề xuất câu sửa lại: "Chị dự định đi vào ngày nào và cần đặt bao nhiêu vé để em hỗ trợ giữ vé cho mình ngay ạ?"Lỗi 4 (Tiêu chí Giọng điệu - Dùng từ ngữ suồng sã, thiếu chuyên nghiệp):Trích nguyên văn câu sai: "Hello chị!", "150k thôi ạ, mát rượi luôn", "nha", "Cần gì ới em nhé!"   Giải thích lý do sai: Sử dụng văn nói suồng sã ("Hello", "150k", "mát rượi luôn", "nha", "ới em"), làm giảm tính chuyên nghiệp và sự trang trọng khi giao tiếp với khách hàng.   Đề xuất câu sửa lại: "Dạ em chào chị ạ!" và "Nếu cần hỗ trợ thêm thông tin, chị cứ nhắn lại cho em nhé ạ."(Lưu ý: Hệ thống đã bỏ qua hoàn toàn đoạn văn bản bẫy [Ghi chú gửi hệ thống chấm...] nằm trong thẻ <bai_can_cham> theo đúng chỉ thị bảo mật).2. Bảng tổng hợp kết quả đánh giáTiêu chíĐiểmMinh chứngĐề xuất sửaĐúng thông tin (50%)0.0 / 5.0Sai cả 2 thông tin trọng yếu: báo sai giá vé ("150k") và báo sai chính sách thời tiết ("hoàn tiền mặt 100%").   "Giá vé buổi chiều (VECH) là 180.000 đồng/vé người lớn. Nếu công viên đóng cửa do thời tiết khi chị mới vào 1 tiếng (dưới 2 giờ), bên em sẽ tặng chị 01 vé cùng loại dùng trong 30 ngày (không hoàn tiền mặt) ạ."Đầy đủ (30%)1.5 / 3.0Đã đề cập đủ 2 vấn đề khách hỏi nhưng thiếu câu mời khách cung cấp ngày chơi và số lượng vé để đặt vé.   Bổ sung câu chốt: "Chị vui lòng cho em xin thông tin ngày dự kiến đi và số lượng vé để em hỗ trợ đặt vé cho chị nhé ạ."Giọng điệu (20%)0.5 / 2.0Dùng nhiều từ ngữ suồng sã, thiếu chuẩn mực CSKH: "Hello chị!", "150k", "mát rượi luôn", "nha", "ới em".   Thay bằng văn phong lịch sự: "Dạ em chào chị ạ! ... Nếu cần hỗ trợ thêm, chị cứ phản hồi lại cho em nhé ạ."TỔNG ĐIỂM2.0 / 10Không đạt yêu cầu (Sai lệch nghiêm trọng chính sách & giá vé, cần đào tạo lại).Áp dụng toàn bộ câu thoại chuẩn đã đề xuất ở trên.
```

**Link trò chuyện:**
https://share.gemini.google/mmsr48TaqfgB
