---
chapter: 21
title: "volatile và Memory-Mapped I/O"
part: 5
code: code/chapter-21
---

# Chương 21. `volatile` và Memory-Mapped I/O

## Mục tiêu
- Hiểu chính xác `volatile` báo điều gì cho trình biên dịch, và vì sao thiếu nó là lỗi im lặng.
- Mô hình hoá khối thanh ghi ngoại vi (GPIO, UART...) bằng struct `volatile` thay vì địa chỉ rời rạc.
- Phân biệt `volatile` với `std::atomic`: cái nào giải quyết vấn đề gì, và khi nào cần cả hai.

## Câu chuyện: vòng lặp chờ cờ không bao giờ dừng
```cpp
bool ready = false;
while (!ready) { /* cho ngat bao "xong" */ }
```
Trên bàn debug, biến này được ISR đặt `true`. Nhưng ở bản release (`-O2`), chương trình treo mãi. Trình biên dịch thấy `ready` không hề bị gán bên trong vòng lặp (theo góc nhìn của nó — nó không biết ISR chạy "song song"), nên tối ưu hoá thành `if (!ready) while(true);` — chỉ đọc `ready` **một lần**. Thêm `volatile bool ready` báo: "giá trị này có thể đổi bởi thứ nằm ngoài luồng thực thi bình thường — đọc lại thật mỗi lần, đừng cache trong thanh ghi CPU."

## Kiến thức

### 1. `volatile` nói gì và không nói gì
`volatile` yêu cầu trình biên dịch giữ các truy cập quan sát được theo quy tắc của triển khai. Ví dụ, hai lần đọc thanh ghi ở hai câu lệnh không được coi là chỉ một lần đọc thông thường. Nó **không** làm truy cập qua MMIO tự động bỏ qua cache phần cứng, cũng không biến mọi biểu thức thành một chuỗi đọc/ghi tuần tự. Loại vùng nhớ, độ rộng và thứ tự giao dịch phụ thuộc MCU, compiler và ngữ cảnh biểu thức. Xem [tài liệu volatile của GCC](https://gcc.gnu.org/onlinedocs/gcc/Volatiles.html).

`volatile` không mang lại tính nguyên tử, không tạo quan hệ đồng bộ giữa các thread C++ và không thay thế rào chắn phần cứng. Với dữ liệu chia sẻ giữa các thread chuẩn, dùng `std::atomic` hoặc khóa phù hợp. Với ISR, kiểm tra quy ước toolchain và IRQ của đích: chỉ cân nhắc phép toán atomic thực sự lock-free và được SDK hỗ trợ ở ngữ cảnh ngắt, hoặc dùng vùng tới hạn ngắn phù hợp. Không giả định mọi `std::atomic<T>` đều gọi được an toàn từ ISR.

### 2. Memory-Mapped I/O (MMIO): thanh ghi phần cứng là địa chỉ bộ nhớ

{{code:chapter-21/mmio_register.cpp}}

{{out:chapter-21/mmio_register}}

Trên hầu hết MCU, thanh ghi ngoại vi **không phải RAM thật** — đọc/ghi một địa chỉ cố định (ví dụ `0x48000014`) sẽ được bus định tuyến tới mạch điều khiển GPIO thay vì ô nhớ. Với C++, cách sạch nhất là một **struct có các trường `volatile`**, đặt đúng thứ tự và kiểu khớp với datasheet (nhắc lại chương 11: không có đệm bất ngờ), rồi ép một con trỏ hằng tới địa chỉ cơ sở:

```cpp
GpioRegs* const GPIOA = reinterpret_cast<GpioRegs*>(0x48000000);
```

So với cách viết `#define`/con trỏ rời rạc cho từng thanh ghi (chương 1), struct nhóm các thanh ghi liên quan lại, cho phép truyền `GpioRegs*` như một "handle" tới hàm dùng chung cho nhiều cổng GPIO (`gpio_set_output(GpioRegs*, unsigned pin)` dùng được cho GPIOA, GPIOB, ...) — vẫn không có chi phí runtime nào so với thao tác con trỏ tay.

**Vì sao mỗi trường phải là `volatile`, không phải cả con trỏ?** `volatile std::uint32_t moder` nghĩa là *giá trị tại địa chỉ đó* có thể đổi bất ngờ (đúng bản chất phần cứng); con trỏ `GpioRegs*` bản thân nó không cần `volatile` vì địa chỉ cơ sở không đổi.

### 3. `volatile` so với `std::atomic`

{{code:chapter-21/volatile_vs_atomic.cpp}}

{{out:chapter-21/volatile_vs_atomic}}

| | `volatile` | `std::atomic` |
|---|---|---|
| Mục đích | Nói "đừng tối ưu, đọc/ghi thật" (dùng cho MMIO, cờ đơn giản) | Đảm bảo nguyên tử + thứ tự bộ nhớ giữa các luồng/lõi |
| Đọc-sửa-ghi an toàn? | Không | Có (`fetch_add`, `compare_exchange`...) |
| Chi phí | Không thêm lệnh (chỉ ảnh hưởng tối ưu hoá) | Có thể thêm lệnh rào chắn/khoá tuỳ kiến trúc |
| Dùng cho thanh ghi phần cứng | **Đúng** — bản chất MMIO là "đọc/ghi thật, không cache" | Không cần thiết, đôi khi không hợp lệ với vùng MMIO |
| Chia sẻ ISR ↔ main | Không có bảo đảm di động; chỉ dùng theo quy ước SDK đã kiểm chứng | Chỉ dùng trong ISR nếu phép toán là lock-free và SDK/kiến trúc cho phép |
| Biến chia sẻ giữa các thread chuẩn | Không phải cơ chế đồng bộ | Dùng atomic hoặc dùng khóa nếu cần bảo vệ bất biến nhiều biến |

Đừng đặt `std::atomic<T>` trực tiếp lên thanh ghi MMIO. Truy cập thanh ghi qua định nghĩa của hãng, bảo toàn kiểu truy cập và giao thức thiết bị. Chẳng hạn, ưu tiên thanh ghi set/clear riêng nếu phần cứng có, thay vì giả định phép đọc-sửa-ghi luôn hợp lệ.

## Góc nhúng
- Đọc-sửa-ghi thanh ghi (`gpio->moder |= ...`) không phải phép toán nguyên tử: nếu cả main loop lẫn ISR cùng sửa **cùng một thanh ghi**, cần tắt ngắt tạm thời (critical section) quanh thao tác đó — chương về ngắt (Phần 6) đi sâu hơn.
- Trên Cortex-M, một số thanh ghi hỗ trợ **bit-banding** hoặc thanh ghi `BSRR` (set/reset riêng) để set/clear từng bit bằng **một lệnh ghi nguyên tử phần cứng**, tránh hẳn nhu cầu đọc-sửa-ghi cho thao tác đơn giản — kiểm tra datasheet MCU của bạn.
- `-O2` có thể sắp xếp lại các truy cập không phải `volatile`; luôn kiểm tra assembly (Compiler Explorer/`objdump -d`) khi nghi ngờ trình tự đọc/ghi thanh ghi không đúng như ý.

## Lỗi thường gặp
- Quên `volatile` trên thanh ghi phần cứng hoặc cờ chia sẻ với ISR — lỗi chỉ lộ ra ở bản tối ưu hoá, không lộ ở `-O0` (nên phải test cả build release).
- Dùng `volatile` cho biến được **nhiều luồng** cùng đọc-sửa-ghi, tưởng vậy là "an toàn luồng" — vẫn có race condition.
- Định nghĩa struct MMIO mà không kiểm tra đệm/thứ tự trường khớp datasheet (chương 11).
- Đọc `IDR` (chỉ đọc theo phần cứng) rồi lỡ tay ghi vào nó trong code — biên dịch không báo lỗi trừ khi bạn khai báo `const volatile`.

## Bài tập
1. Thêm thanh ghi `pupdr` (pull-up/pull-down) vào `GpioRegs` đúng vị trí offset của STM32 thật (tra datasheet) và viết hàm cấu hình pull-up cho một chân.
2. Đánh dấu `idr` là `const volatile std::uint32_t` (chỉ đọc) và thử ghi vào nó — đọc thông báo lỗi biên dịch.
3. Viết một cờ `volatile bool` được ISR giả lập đặt và vòng lặp chính xoá; đo bằng Compiler Explorer xem `-O0` và `-O2` có sinh assembly khác nhau cho vòng lặp chờ hay không nếu **bỏ** `volatile`.
4. So sánh phép tăng bộ đếm của hai thread C++ với phép tăng từ ISR. Khi chuyển sang ISR, kiểm tra `is_always_lock_free` trên toolchain đích và tra tài liệu SDK; nếu không thỏa điều kiện, đề xuất vòng đệm phân quyền hoặc vùng tới hạn phù hợp.

## Tóm tắt
- `volatile` giữ truy cập quan sát được theo quy tắc của triển khai; nó không đảm bảo tính nguyên tử hay đồng bộ đa luồng.
- Mô hình hoá thanh ghi ngoại vi bằng struct có trường `volatile`, ép kiểu một lần từ địa chỉ cơ sở — sạch và tái dùng được hơn định nghĩa rời rạc.
- Thanh ghi phần cứng dùng định nghĩa và giao thức của nhà sản xuất. Đồng bộ giữa thread và bảo vệ ISR là hai bài toán khác nhau.
