# 🌳 MINDMAP SYSTEMATIC: SESSION 11 - TUPLE & DICTIONARY (LÝ THUYẾT)

Hệ thống kiến thức chi tiết dành cho sinh viên, tối ưu hóa cấu trúc cây để dễ dàng import hoặc vẽ trên các công cụ Mindmap như Xmind, GitMind, MindMup,...

---

## 📌 GỐC TRUNG TÂM (CENTRAL TOPIC): SESSION 11 - TUPLE & DICTIONARY

### 🔹 1. LESSON 1: TUPLE
* **1.1. Khái niệm & Định nghĩa**
    * Là một kiểu dữ liệu dùng để lưu trữ một tập hợp các phần tử có thứ tự (Ordered).
    * Đặc tính cốt lõi: **Không thể thay đổi** giá trị sau khi tạo (**Immutable**).
* **1.2. Cú pháp khai báo**
    * Sử dụng dấu ngoặc đơn `()`, các phần tử cách nhau bằng dấu phẩy `,`.
    * *Ví dụ thông thường:* `my_tuple = (1, 2, "Python", True)`
    * *Trường hợp đặc biệt:* Tuple có 1 phần tử bắt buộc phải có dấu phẩy ở cuối.
        * *Ví dụ đúng:* `single_tuple = (5,)`
        * *Ví dụ sai:* `not_a_tuple = (5)` -> Python sẽ hiểu đây là một số nguyên đặt trong dấu ngoặc toán học.
* **1.3. Các thao tác cơ bản**
    * **Truy cập phần tử (Indexing & Slicing):** Hoàn toàn giống với List.
        * Dùng chỉ số dương (từ `0` đến `n-1`) hoặc chỉ số âm (từ `-1` ngược về đầu).
        * Cú pháp cắt chuỗi: `tuple[start:end:step]`
    * **Duyệt Tuple (Iteration):** Dùng vòng lặp `for`.
        * `for item in my_tuple:`
    * **Các hàm và phương thức tích hợp:**
        * `len(tuple)`: Trả về số lượng phần tử trong tuple.
        * `tuple.count(value)`: Đếm số lần xuất hiện của một giá trị cụ thể.
        * `tuple.index(value)`: Trả về chỉ số (index) đầu tiên tìm thấy của giá trị. Ném ra lỗi `ValueError` nếu không tìm thấy.
* **1.4. Ưu điểm & Ứng dụng**
    * **Hiệu năng:** Tốc độ xử lý và truy xuất dữ liệu nhanh hơn List do có kích thước cố định trong bộ nhớ.
    * **An toàn dữ liệu:** Đảm bảo dữ liệu cấu hình, hằng số không bị chỉnh sửa ngoài ý muốn trong suốt vòng đời chương trình.
    * **Tính năng đặc biệt:** Có thể được sử dụng làm Khóa (Key) trong Dictionary (List không làm được điều này vì List là Mutable).

---

### 🔹 2. LESSON 2: DICTIONARY CƠ BẢN (DICT)
* **2.1. Khái niệm & Bản chất**
    * Là kiểu dữ liệu lưu trữ dữ liệu dưới dạng các cặp **Key - Value** (Khóa - Giá trị).
    * Không sắp xếp theo thứ tự index (Unordered - áp dụng cho các phiên bản cũ, từ Python 3.7+ đã duy trì thứ tự chèn, tuy nhiên bản chất tra cứu vẫn dựa trên cơ chế băm - Hashing).
* **2.2. Quy tắc của Key và Value**
    * **Đối với Key (Khóa):**
        * Phải là độc nhất (Unique) trong một Dictionary. Nếu khai báo trùng key, giá trị sau sẽ ghi đè giá trị trước.
        * Phải thuộc kiểu dữ liệu không thể thay đổi (**Immutable** / Hashable) như: `String`, `Number`, `Tuple`. Không được dùng `List` hoặc `Dict` làm key.
    * **Đối với Value (Giá trị):**
        * Có thể là bất kỳ kiểu dữ liệu nào (Mutable hay Immutable đều được).
        * Cho phép trùng lặp giá trị giữa các key khác nhau.
* **2.3. Cú pháp khởi tạo**
    * Sử dụng cặp dấu ngoặc nhọn `{}`.
    * Cú pháp: `tên_dict = {key1: value1, key2: value2, ...}`
    * *Ví dụ:* `student = {"id": "SV001", "name": "Nguyen Van A", "age": 20}`
* **2.4. Các cách truy cập dữ liệu**
    * **Cách 1: Sử dụng ngoặc vuông `dict[key]`**
        * *Ưu điểm:* Ngắn gọn, trực quan.
        * *Nhược điểm:* Nếu `key` không tồn tại trong dict, chương trình sẽ lập tức báo lỗi và dừng hoạt động (`KeyError`).
    * **Cách 2: Sử dụng phương thức `.get()`**
        * *Cú pháp:* `dict.get(key, default_value)`
        * *Ưu điểm:* An toàn tuyệt đối. Nếu `key` không tồn tại, phương thức trả về `None` (hoặc trả về `default_value` nếu bạn có cấu hình) chứ không gây sập ứng dụng.

---

### 🔹 3. LESSON 3: CRUD DICTIONARY
* **3.1. Create (C - Thêm mới)**
    * *Cách gán trực tiếp:* `dict[new_key] = new_value` (Nếu `new_key` chưa tồn tại, Python tự động tạo mới).
    * *Cách dùng `.update()`:* `dict.update({new_key: new_value})`
* **3.2. Read (R - Đọc và duyệt dữ liệu)**
    * Phương thức lấy toàn bộ khóa: `dict.keys()` -> Trả về một đối tượng chứa tất cả các keys.
    * Phương thức lấy toàn bộ giá trị: `dict.values()` -> Trả về một đối tượng chứa tất cả các values.
    * Phương thức lấy cặp key-value: `dict.items()` -> Trả về danh sách các tuple `(key, value)`.
    * *Ứng dụng duyệt vòng lặp phổ biến nhất:*
        ```python
        for key, value in dict.items():
            print(f"Khóa: {key} - Giá trị: {value}")
        ```
* **3.3. Update (U - Cập nhật dữ liệu)**
    * *Cập nhật đơn lẻ bằng cách gán:* `dict[existing_key] = new_value` (Nếu `existing_key` đã tồn tại, giá trị cũ sẽ bị ghi đè hoàn toàn).
    * *Cập nhật hàng loạt bằng `.update()`:*
        ```python
        dict.update({"age": 21, "address": "Hà Nội"})
        ```
* **3.4. Delete (D - Xóa dữ liệu)**
    * *Xóa bằng từ khóa `del`:* `del dict[key]` (Xóa phần tử theo key, báo lỗi nếu key không tồn tại).
    * *Xóa bằng phương thức `.pop()`:* `value = dict.pop(key)` (Xóa phần tử và đồng thời trả về giá trị của phần tử đó để tái sử dụng).
    * *Xóa phần tử cuối cùng bằng `.popitem()`:* Lấy ra và xóa cặp `(key, value)` cuối cùng được thêm vào dict.
    * *Xóa sạch hoàn toàn bằng `.clear()`:* Xóa mọi phần tử bên trong, biến dict thành một dictionary rỗng `{}` nhưng không xóa bản thân biến đó khỏi bộ nhớ.

---

### 🔹 4. LESSON 4: KHI NÀO DÙNG DICTIONARY?
* **4.1. Bối cảnh nên sử dụng Dictionary**
    * Khi dữ liệu cần quản lý có các thuộc tính, nhãn dán (Label) rõ ràng thay vì chỉ quản lý bằng chỉ số index vô tri.
    * Khi bài toán yêu cầu tìm kiếm, tra cứu thông tin với tốc độ tối đa. Độ phức tạp thuật toán để tìm kiếm một key trong dict gần như là cố định $O(1)$ bất kể kích thước dữ liệu lớn thế nào.
    * Khi làm việc với các định dạng dữ liệu có cấu trúc lồng nhau (Nested Structure) giống như chuỗi dữ liệu JSON nhận về từ API hoặc cấu hình hệ thống.
* **4.2. Tư duy lựa chọn cấu trúc dữ liệu thích hợp (List vs Tuple vs Dict)**
    * **Chọn LIST khi:** Dữ liệu là một danh sách phẳng, các phần tử có cùng tính chất, cần duy trì đúng thứ tự trước sau, thường xuyên cần thêm/bớt/sắp xếp phần tử (Ví dụ: Danh sách các số điện thoại, danh sách điểm thi).
    * **Chọn TUPLE khi:** Dữ liệu là một bộ thông tin cố định, đi liền với nhau, không được phép thay đổi trong suốt chương trình (Ví dụ: Tọa độ địa lý `(latitude, longitude)`, cấu hình màu sắc RGB `(255, 255, 255)`).
    * **Chọn DICTIONARY khi:** Dữ liệu mô tả một đối tượng cụ thể sở hữu nhiều thuộc tính đa dạng, phức tạp hoặc cần ánh xạ 1-1 giữa các đại lượng (Ví dụ: Thông tin tài khoản người dùng, từ điển dịch thuật Anh - Việt).
