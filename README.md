# HCM-KS26-CNTT1_IT103_Session01_Ex05
# BÀI TẬP IT103 – SESSION 01 – EX05
## SỬA SƠ ĐỒ ĐỔI ĐỊA CHỈ GIAO HÀNG

**Họ và tên:** Phạm Thành Đạo  
**Lớp:** HCM-KS26-CNTT1  
**Môn học:** IT103  
**Bài tập:** Session 01 – Exercise 05

---

# PHẦN 1. PHÂN TÍCH HẠN CHẾ CỦA SƠ ĐỒ CŨ

Sơ đồ cũ tồn tại 3 hạn chế chính:

**1. Không kiểm tra trạng thái đơn hàng**

Ứng dụng cho phép khách hàng đổi địa chỉ bất kể tài xế đã lấy hàng hay chưa. Điều này có thể gây khó khăn cho quá trình giao hàng và ảnh hưởng đến tài xế.

**2. Thiếu nút Hủy hoặc Quay lại**

Tại bước nhập địa chỉ mới, khách hàng không có lựa chọn hủy thao tác nếu đổi ý. Điều này khiến khách hàng không thể chủ động giữ nguyên địa chỉ giao hàng ban đầu.

**3. Nhánh thông báo lỗi bị cụt**

Khi địa chỉ mới vượt quá bán kính 5 km, ứng dụng chỉ hiển thị thông báo "Địa chỉ không hợp lệ" rồi dừng lại. Hệ thống không giải thích nguyên nhân và không cho phép khách hàng nhập lại địa chỉ.

---

# PHẦN 2. THIẾT KẾ USER FLOW MỚI

## 2.1. Mục tiêu thiết kế

Xây dựng lại luồng đổi địa chỉ giao hàng nhằm:

- Chỉ cho phép đổi địa chỉ khi đơn hàng ở trạng thái Chờ quán xác nhận hoặc Quán đang chuẩn bị.
- Khóa chức năng đổi địa chỉ khi tài xế đã lấy hàng.
- Cho phép khách hàng hủy thao tác và giữ nguyên địa chỉ cũ.
- Cho phép nhập lại địa chỉ khi địa chỉ mới vượt quá bán kính giao hàng 5 km.
- Hiển thị thông báo lỗi rõ ràng, dễ hiểu và có hướng xử lý.

## 2.2. Sơ đồ User Flow

```mermaid
flowchart TD
    A([Bắt đầu]) --> B[Xem đơn hàng]
    B --> C[Bấm Đổi địa chỉ]
    C --> D{Tài xế đã lấy hàng chưa?}

    D -->|Rồi| E[Khóa chức năng đổi địa chỉ]
    E --> F[Hướng dẫn liên hệ tài xế hoặc tổng đài]
    F --> Z([Kết thúc])

    D -->|Chưa| G{Đơn có ở trạng thái được phép đổi?}

    G -->|Không| E
    G -->|Có| H[Nhập địa chỉ mới]

    H --> I{Khách muốn hủy thao tác?}
    I -->|Có| J[Giữ nguyên địa chỉ cũ]
    J --> Z

    I -->|Không| K{Khoảng cách ≤ 5 km?}
    K -->|Không| L[Thông báo lỗi vượt bán kính 5 km]
    L --> H

    K -->|Có| M[Cập nhật địa chỉ]
    M --> N([Cập nhật thành công])
```

## 2.3. Quy tắc nghiệp vụ

**Điều kiện được phép đổi địa chỉ:**

- Chờ quán xác nhận.
- Quán đang chuẩn bị.

**Điều kiện không được phép đổi địa chỉ:**

- Tài xế đã lấy hàng.
- Các trạng thái khác không nằm trong hai trạng thái được phép đổi.

**Quy định khoảng cách:**

- Địa chỉ mới phải nằm trong bán kính ≤ 5 km tính từ quán ăn.
- Nếu khoảng cách lớn hơn 5 km, hệ thống thông báo lỗi và cho phép khách hàng nhập lại.
- Nếu khoảng cách ≤ 5 km, hệ thống tiến hành cập nhật địa chỉ.

## 2.4. Chú giải 4 ký hiệu chuẩn

| Ký hiệu | Ý nghĩa | Công dụng |
|---|---|---|
| Oval | Bắt đầu / Kết thúc | Xác định điểm đầu và điểm cuối của luồng |
| Hình chữ nhật | Quy trình / Thao tác | Biểu diễn hành động hoặc màn hình |
| Hình thoi | Quyết định | Kiểm tra điều kiện và phân nhánh |
| Mũi tên | Hướng luồng | Thể hiện trình tự và hướng di chuyển |

---

# PHẦN 3. ÁP DỤNG HEURISTIC

## 3.1. Heuristic #3 – User Control and Freedom

**Lối thoát khẩn cấp / Quyền kiểm soát và tự do của người dùng**

- Bổ sung lựa chọn Hủy thao tác tại bước nhập địa chỉ mới.
- Khi khách hàng chọn Hủy, hệ thống giữ nguyên địa chỉ giao hàng cũ.
- Giúp khách hàng chủ động kiểm soát thao tác và dễ dàng thoát khỏi quy trình khi cần thiết.

## 3.2. Heuristic #5 – Error Prevention

**Phòng ngừa lỗi từ sớm**

- Kiểm tra trạng thái đơn hàng trước khi cho phép đổi địa chỉ.
- Chỉ cho phép đổi khi đơn hàng đang Chờ quán xác nhận hoặc Quán đang chuẩn bị.
- Khóa chức năng đổi địa chỉ khi tài xế đã lấy hàng.
- Kiểm tra khoảng cách địa chỉ mới trước khi cập nhật để tránh phát sinh lỗi giao hàng.

## 3.3. Heuristic #9 – Help Users Recognize, Diagnose, and Recover from Errors

**Thông báo lỗi rõ ràng và có hướng xử lý**

- Hiển thị khoảng cách thực tế của địa chỉ mới.
- Giải thích rõ giới hạn phục vụ của quán là 5 km.
- Hướng dẫn khách hàng chọn địa chỉ khác.
- Cho phép khách hàng quay lại bước nhập địa chỉ thay vì kết thúc quy trình.

---

# PHẦN 4. THIẾT KẾ THÔNG BÁO LỖI

## 4.1. Tình huống

Khách hàng nhập địa chỉ mới có khoảng cách 7,2 km tính từ quán ăn.

- Khoảng cách thực tế: 7,2 km.
- Bán kính phục vụ tối đa: 5 km.
- Khoảng cách vượt giới hạn: 2,2 km.

## 4.2. Nội dung thông báo

> Địa chỉ cách 7,2 km, vượt bán kính 5 km. Vui lòng chọn địa chỉ gần quán hơn.

**Số ký tự:** 76/80 ký tự (bao gồm khoảng trắng và dấu câu).

## 4.3. Giải thích

Thông báo trên đáp ứng Heuristic #9 vì:

- Nêu rõ khoảng cách thực tế là 7,2 km.
- Giải thích địa chỉ vượt quá bán kính phục vụ 5 km.
- Đưa ra hướng xử lý cụ thể là chọn địa chỉ gần quán hơn.
- Giúp khách hàng hiểu lỗi và có thể khắc phục ngay lập tức.

---

# PHẦN 5. TỔNG KẾT

Sau khi cải tiến, User Flow đổi địa chỉ giao hàng đã khắc phục được 3 hạn chế của sơ đồ cũ.

1. Bổ sung kiểm tra trạng thái đơn hàng để ngăn khách hàng đổi địa chỉ khi tài xế đã lấy hàng.
2. Bổ sung chức năng Hủy thao tác để khách hàng có thể giữ nguyên địa chỉ cũ.
3. Cải thiện thông báo lỗi khi địa chỉ vượt bán kính 5 km, đồng thời cho phép nhập lại địa chỉ.

Việc áp dụng 3 Heuristic #3, #5 và #9 giúp quy trình đổi địa chỉ trở nên rõ ràng, an toàn, linh hoạt và thân thiện hơn với người dùng.

---

**KẾT THÚC BÀI TẬP – IT103 SESSION 01 EX05**
