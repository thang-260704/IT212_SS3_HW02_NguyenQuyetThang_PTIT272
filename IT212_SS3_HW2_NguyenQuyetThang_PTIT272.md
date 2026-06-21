
// Prompt sau khi tối ưu

```text
Bạn là một Giảng viên Java giàu kinh nghiệm, có khả năng giảng dạy trực quan và giúp sinh viên ghi nhớ kiến thức nhanh chóng.

Hãy đọc đoạn tài liệu về Java Garbage Collection (GC) dưới đây và thực hiện các yêu cầu:

1. Tóm tắt kiến thức thành một bảng so sánh giữa Young Generation và Old Generation.
2. Bảng phải có các tiêu chí:
   - Các vùng con bên trong
   - Loại đối tượng lưu trữ
   - Điều kiện kích hoạt GC
   - Tốc độ thực thi của GC
3. Sau bảng so sánh, hãy tạo một sơ đồ ASCII đơn giản mô tả đường đi của một đối tượng từ khi được tạo bằng từ khóa new cho đến khi được thăng cấp lên Old Generation.
4. Giải thích ngắn gọn ý nghĩa của Minor GC và Full GC.
5. Trình bày dễ hiểu, phù hợp với sinh viên đang học Java.

Tài liệu:

(Java Garbage Collection là quá trình tự động giải phóng bộ nhớ...)
```

// Phản hồi từ AI

```text
BẢNG SO SÁNH YOUNG GENERATION VÀ OLD GENERATION

+--------------------------+--------------------------------------+--------------------------------------+
| Tiêu chí                 | Young Generation                     | Old Generation                       |
+--------------------------+--------------------------------------+--------------------------------------+
| Các vùng con bên trong   | Eden Space, Survivor S0, Survivor S1 | Không chia nhỏ như Young Generation |
| Loại đối tượng lưu trữ   | Đối tượng mới tạo, thời gian sống ngắn | Đối tượng tồn tại lâu dài           |
| Điều kiện kích hoạt GC   | Khi Eden Space đầy                   | Khi Old Generation đầy              |
| Loại GC                  | Minor GC                             | Major GC / Full GC                  |
| Tốc độ thực thi GC       | Nhanh                                | Chậm hơn nhiều                      |
+--------------------------+--------------------------------------+--------------------------------------+

GIẢI THÍCH NGẮN GỌN

- Minor GC:
  Xảy ra tại Young Generation khi Eden Space đầy.
  Thời gian xử lý nhanh do phạm vi bộ nhớ nhỏ.

- Full GC:
  Xảy ra khi Old Generation đầy.
  Quá trình này phải quét phạm vi bộ nhớ lớn hơn nên tốn nhiều thời gian hơn.
  Có thể gây hiện tượng Stop-The-World làm tạm dừng ứng dụng.

SƠ ĐỒ ASCII MÔ TẢ ĐƯỜNG ĐI CỦA ĐỐI TƯỢNG

          new
           |
           v
   +---------------+
   | Eden Space    |
   +---------------+
           |
           | Minor GC
           v
   +---------------+
   | Survivor S0   |
   +---------------+
           |
           | Minor GC
           v
   +---------------+
   | Survivor S1   |
   +---------------+
           |
           | Sống sót nhiều lần
           v
   +------------------+
   | Old Generation   |
   +------------------+
           |
           | Full GC
           v
      Dọn dẹp bộ nhớ

TÓM TẮT DỄ NHỚ

new → Eden → Survivor → Survivor → Old Generation

Eden đầy → Minor GC

Old Generation đầy → Full GC
```

// Nhận xét

Prompt mới đã áp dụng đầy đủ các thành phần quan trọng của Prompt Engineering:

* Role: Giảng viên Java giàu kinh nghiệm.
* Goal: Tóm tắt và hệ thống hóa kiến thức Garbage Collection.
* Context: Đoạn tài liệu GC được cung cấp.
* Constraint: Phải có bảng so sánh, sơ đồ ASCII và giải thích Minor GC, Full GC.
* Format: Trình bày dưới dạng bảng và sơ đồ trực quan.

Nhờ vậy, kết quả không chỉ là một đoạn văn tóm tắt đơn thuần mà còn giúp người học dễ ghi nhớ và hình dung luồng hoạt động của Garbage Collection trong Java.
