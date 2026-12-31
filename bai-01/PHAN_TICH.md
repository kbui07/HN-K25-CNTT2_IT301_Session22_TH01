# Phân tích và thiết kế: ghép sách dùng hết phiếu quà tặng Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem sách | Không có | Mỗi sách một dòng theo thứ tự kho, cuối cùng `Có n cuốn` | Kho rỗng vẫn in `Có 0 cuốn` |
| Tìm một phiếu | Chuỗi số tiền nguyên, 1.000–5.000.000, có thể có dấu chấm phân cách | In cặp hợp lệ đầu tiên theo thứ tự kho hoặc thông báo không có cặp | Tiền không hợp lệ: `Số tiền phải là số nguyên từ 1000 đến 5000000` |
| Tìm nhiều phiếu | Chuỗi tiền phân cách bằng `;` | Một dòng kết quả cho từng phiếu hợp lệ, theo thứ tự nhập | Chuỗi rỗng/toàn dấu `;`: `Chưa nhập phiếu nào`; phiếu sai: `Phiếu thứ k: <lỗi tiền>` và không trả kết quả một phần |
| Thêm sách | Mã, tên, giá; mã được bỏ khoảng trắng và chuyển hoa, tên được bỏ khoảng trắng hai đầu | Thêm vào cuối kho, cập nhật tập mã và in sách vừa thêm | Mã sai/trùng, tên rỗng/quá 40 ký tự hoặc giá sai đều báo lỗi; kho và tập mã không đổi |
| Thoát | Không có | `Kho có n cuốn. Tạm biệt!` rồi dừng | — |
| Chọn menu | Chuỗi lựa chọn 1–5 | Chạy chức năng tương ứng | Khác 1–5: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hiện lại menu |

Các hàm nghiệp vụ chỉ nhận tham số và trả dữ liệu hoặc ném `ValueError`, không đọc/in trực tiếp. `main` bắt lỗi từng thao tác để vòng lặp menu tiếp tục.

## 2. Luồng chương trình

1. Tạo danh sách sách mẫu và tập mã sách hiện có.
2. Hiện menu, đọc lựa chọn.
3. Với lựa chọn 1, duyệt danh sách và in theo thứ tự; lựa chọn 2, kiểm tra tiền rồi gọi `find_pair`; lựa chọn 3, gọi `find_many` rồi in từng kết quả; lựa chọn 4, kiểm tra và thêm sách qua `add_book`.
4. Bắt `ValueError` ở thao tác hiện tại, in `Lỗi: ...`, rồi quay lại menu. Lựa chọn 5 in số sách và kết thúc.

Mã giả tìm cặp:

```text
seen = từ điển giá -> cuốn đầu tiên có giá đó
cho mỗi book theo thứ tự kho:
    needed = voucher - book.giá
    nếu needed có trong seen: trả (seen[needed], book)
    nếu book.giá chưa có trong seen: lưu book
trả None
```

## 3. Các bước và lưu đồ của find_pair; chạy tay phiếu 200.000đ

| Cuốn đang xét | Giá cần tìm | Đã có trong từ điển? | Từ điển sau bước |
|---|---|---|---|
| FH101, 65.000đ | 135.000đ | Chưa | {65.000: FH101} |
| FH102, 120.000đ | 80.000đ | Chưa | {65.000: FH101, 120.000: FH102} |
| FH103, 85.000đ | 115.000đ | Chưa | {65.000: FH101, 120.000: FH102, 85.000: FH103} |
| FH104, 135.000đ | 65.000đ | Có: FH101 | Trả (FH101, FH104), dừng |

Từ điển lưu giá cần tìm ở dạng `voucher - giá sách đang xét`. Khi nhiều sách có cùng giá, chỉ giữ cuốn xuất hiện đầu tiên; điều này vẫn đủ vì cần tìm bất kỳ cặp hợp lệ và bảo toàn thứ tự kho.

## 4. Tra trước, ghi sau; hai cuốn cùng giá

Nếu ghi giá sách hiện tại vào từ điển trước khi tra, sách FH102 giá 120.000đ có thể tự khớp với phần bù 120.000đ của phiếu 240.000đ. Tra trước rồi mới ghi đảm bảo sách đang xét chưa nằm trong từ điển; duyệt hết kho chỉ trả `None` khi không có hai cuốn khác nhau.

Với phiếu 170.000đ, khi xét FH105 giá 85.000đ, từ điển đã có FH103 giá 85.000đ. Phần bù 85.000đ tìm thấy FH103, nên trả FH103 + FH105. Hai cuốn khác nhau dù giá bằng nhau.

## 5. Số cặp của vét cạn và Big-O

Vét cạn thử mọi cặp chỉ số `i < j`, có `n(n-1)/2` cặp (8 sách là 28 cặp; 200.000 sách là 19.999.900.000 cặp). Thời gian là O(n²), bộ nhớ phụ O(1) nếu chỉ giữ cặp đang xét.

Giải pháp bảng băm duyệt tối đa n sách, mỗi lần tra/lưu có thời gian trung bình O(1), nên thời gian trung bình O(n); trường hợp xấu do va chạm có thể cao hơn. Từ điển giữ tối đa một mục cho mỗi mức giá, bộ nhớ phụ O(n). Danh sách sách không bị sắp xếp hay sửa đổi. Với 200.000 sách, một lượt tuyến tính phù hợp với giới hạn thời gian yêu cầu.
