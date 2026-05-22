# **Phân tích mô hình ER sang mô hình quan hệ**  
## **Mô tả** 
Giả sử bạn đã có sơ đồ ER mô tả hệ thống quản lý bệnh viện với các thực thể:  
- Bệnh nhân: Mã bệnh nhân, tên, ngày sinh, địa chỉ, số điện thoại  
- Bác sĩ: Mã bác sĩ, tên, chuyên khoa, số điện thoại, email  
- Khoa: Mã khoa, tên khoa  
- Hồ sơ khám bệnh: Mã hồ sơ, ngày khám  

### **1. Liệt kê các bảng quan hệ tương ứng với mỗi thực thể**  
- Bảng Bệnh nhân  
- Bảng Bác sĩ  
- Bảng Khoa  
- Bảng Hồ sơ khám bệnh  

### **2. Xác định các thuộc tính trong từng bảng**  
**- Bảng Bệnh nhân:** Mã bệnh nhân, tên, ngày sinh, địa chỉ, số điện thoại  
**- Bảng Bác sĩ:** Mã bác sĩ, tên, chuyên khoa, số điện thoại, email  
**- Bảng Khoa:** Mã khoa, tên khoa  
**- Bảng Hồ sơ khám bệnh:** Mã hồ sơ, ngày khám   

### **3. Chỉ ra khóa chính, khóa ngoại, và cách biểu diễn các mối quan hệ 1-N và N-N**  
**- Khóa chính:** Mã bệnh nhân, Mã bác sĩ, Mã khoa, Mã hồ sơ  
**- Khóa ngoại:** Mã bác sĩ, mã bệnh nhân  
**- Các mối quan hệ:**  
- Bệnh nhân - Hồ sơ khám bệnh: 1:N  
- Bác sĩ - Khoa: 1:N  
- Bác sĩ - Hồ sơ khám bệnh: 1:N  