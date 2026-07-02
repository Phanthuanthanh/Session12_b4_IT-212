# DANH SÁCH TEST CASES - API ĐĂNG KÝ TÀI KHOẢN (eKYC)

| ID | Case Name | Input Data | Expected Result | Type |
| :--- | :--- | :--- | :--- | :--- |
| **TC01** | Đăng ký thành công | Tên: "Nguyễn Văn A", SĐT: "0901234567", Email: "vana@gmail.com", CCCD: "123456789012" | Status: PENDING/ACTIVE | Positive |
| **TC02** | Thiếu Họ tên | Tên: "", SĐT: "0901234567", Email: "vana@gmail.com", CCCD: "123456789012" | Lỗi: Validation Failed | Negative |
| **TC03** | Email sai định dạng | Tên: "Nguyễn Văn A", SĐT: "0901234567", Email: "abc_email.com", CCCD: "123456789012" | Lỗi: Validation Failed | Negative |
| **TC04** | CCCD < 12 số | Tên: "Nguyễn Văn A", SĐT: "0901234567", Email: "vana@gmail.com", CCCD: "12345" | Lỗi: Validation Failed | Boundary |
| **TC05** | CCCD chứa ký tự chữ | Tên: "Nguyễn Văn A", SĐT: "0901234567", Email: "vana@gmail.com", CCCD: "1234567890AB" | Lỗi: Validation Failed | Negative |
| **TC06** | SĐT để trống | Tên: "Nguyễn Văn A", SĐT: "", Email: "vana@gmail.com", CCCD: "123456789012" | Lỗi: Validation Failed | Negative |
| **TC07** | CCCD để trống | Tên: "Nguyễn Văn A", SĐT: "0901234567", Email: "vana@gmail.com", CCCD: "" | Lỗi: Validation Failed | Negative |
| **TC08** | Định dạng SĐT không đúng | Tên: "Nguyễn Văn A", SĐT: "123", Email: "vana@gmail.com", CCCD: "123456789012" | Lỗi: Validation Failed | Negative |