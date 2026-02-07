# Support Vector Machine (SVM) Implementation

## Project Information / Thông tin đồ án

**Institution:** Bach Khoa University - Faculty of Information Technology  
**Trường:** Đại học Bách Khoa - Khoa Công nghệ Thông tin

**Course:** Computational Programming Project (PBL1) - Semester 2  
**Môn học:** Đồ án Lập trình Tính toán (PBL1) - Học kỳ 2

**Instructor / Giảng viên hướng dẫn:** PGS. TS. Nguyễn Tấn Khôi

**Students / Sinh viên thực hiện:**
- Lưu Hoàng Phúc (102230366)
- Nguyễn Duy Hoàng (102230347)
- Group / Nhóm: 20

## Project Description / Mô tả đồ án

This project implements a **Support Vector Machine (SVM)** algorithm for binary classification on 2D data. The SVM uses gradient descent optimization with Hinge Loss to find the optimal hyperplane that separates two classes of data points.

Đồ án này thực hiện thuật toán **Support Vector Machine (SVM)** để phân loại nhị phân dữ liệu 2D. SVM sử dụng phương pháp tối ưu gradient descent với Hinge Loss để tìm siêu phẳng tối ưu phân tách hai lớp dữ liệu.

## Features / Tính năng

- Linear SVM implementation using gradient descent / Triển khai SVM tuyến tính sử dụng gradient descent
- Hinge Loss calculation / Tính toán Hinge Loss
- Support for multiple datasets / Hỗ trợ nhiều tập dữ liệu
- Interactive menu interface / Giao diện menu tương tác
- Output hyperplane equation / Xuất phương trình siêu phẳng
- Random data generation / Tạo dữ liệu ngẫu nhiên

## Project Structure / Cấu trúc dự án

```
PBL1/
├── svm.cpp              # Main SVM implementation / Chương trình SVM chính
├── taocsv.cpp          # CSV file generator / Công cụ tạo file CSV
├── random.cpp          # Random data generator / Công cụ tạo dữ liệu ngẫu nhiên
├── test.cpp            # Testing utilities / Công cụ kiểm tra
├── main.py             # Python script (empty) / Script Python (trống)
├── 18diem.csv          # Dataset with 18 points / Tập dữ liệu 18 điểm
├── 15diem.csv          # Dataset with 15 points / Tập dữ liệu 15 điểm
├── 15diem2.csv         # Alternative 15-point dataset / Tập dữ liệu 15 điểm khác
├── 599diem.csv         # Dataset with 599 points / Tập dữ liệu 599 điểm
├── 1078diem.csv        # Dataset with 1078 points / Tập dữ liệu 1078 điểm
├── input.csv           # Input data file / File dữ liệu đầu vào
├── output.txt          # Output results / Kết quả đầu ra
├── outputt.txt         # Temporary output / File đầu ra tạm thời
└── directories with additional datasets / Thư mục chứa các tập dữ liệu bổ sung
```

## Algorithm / Thuật toán

The SVM algorithm finds the optimal hyperplane using:
Thuật toán SVM tìm siêu phẳng tối ưu sử dụng:

1. **Hinge Loss Function:**
   ```
   loss = max(0, 1 - y * (w1*x1 + w2*x2 + b))
   ```

2. **Gradient Descent Update Rules:**
   ```
   w1 = w1 - learningRate * dw1
   w2 = w2 - learningRate * dw2
   b = b - learningRate * db
   ```

3. **Hyperplane Equation:**
   ```
   w1 * x1 + w2 * x2 + b = 0
   ```

### Parameters / Tham số:
- Learning Rate / Tốc độ học: `0.0005`
- Threshold / Ngưỡng dừng: `0.001`
- Initial weights / Trọng số ban đầu: `w1 = 1, w2 = 1, b = 0`

## How to Compile and Run / Hướng dẫn biên dịch và chạy

### Compile the main program / Biên dịch chương trình chính:
```bash
g++ svm.cpp -o svm
```

### Run the program / Chạy chương trình:
```bash
./svm
```

### Compile other utilities / Biên dịch các công cụ khác:
```bash
# CSV generator
g++ taocsv.cpp -o taocsv
./taocsv

# Random data generator
g++ random.cpp -o random
./random

# Test program
g++ test.cpp -o test
./test
```

## Usage / Cách sử dụng

1. Run the SVM program / Chạy chương trình SVM
2. Select a dataset from the menu (0-5) / Chọn tập dữ liệu từ menu (0-5):
   - `0`: Exit program / Thoát chương trình
   - `1`: 18-point dataset / Tập dữ liệu 18 điểm
   - `2`: 15-point dataset (version 1) / Tập dữ liệu 15 điểm (phiên bản 1)
   - `3`: 15-point dataset (version 2) / Tập dữ liệu 15 điểm (phiên bản 2)
   - `4`: 599-point dataset / Tập dữ liệu 599 điểm
   - `5`: 1078-point dataset / Tập dữ liệu 1078 điểm

3. The program will calculate and display the optimal hyperplane parameters:
   Chương trình sẽ tính toán và hiển thị các tham số của siêu phẳng tối ưu:
   - `w1`, `w2`, `b`
   - Hyperplane equation / Phương trình siêu phẳng

4. Results are saved to `output.txt` / Kết quả được lưu vào file `output.txt`

## Input Data Format / Định dạng dữ liệu đầu vào

CSV files should contain: / File CSV cần chứa:
```
n (number of points / số lượng điểm)
x1_1, x2_1, y_1
x1_2, x2_2, y_2
...
x1_n, x2_n, y_n
```

Where / Trong đó:
- `x1, x2`: Feature coordinates / Tọa độ đặc trưng
- `y`: Class label (-1 or 1) / Nhãn lớp (-1 hoặc 1)

## Output / Kết quả đầu ra

The program outputs: / Chương trình xuất ra:
- Optimal weights: `w1`, `w2` / Trọng số tối ưu: `w1`, `w2`
- Bias term: `b` / Hệ số điều chỉnh: `b`
- Hyperplane equation / Phương trình siêu phẳng: `w1 * x1 ± w2 * x2 ± b = 0`

## Requirements / Yêu cầu

- C++ compiler (g++, MinGW, MSVC, etc.) / Trình biên dịch C++ (g++, MinGW, MSVC, v.v.)
- Standard C++ libraries / Thư viện C++ chuẩn
- Input dataset files in CSV format / File dữ liệu đầu vào định dạng CSV

## Notes / Ghi chú

- The algorithm uses gradient descent for optimization / Thuật toán sử dụng gradient descent để tối ưu hóa
- Convergence depends on learning rate and initial values / Sự hội tụ phụ thuộc vào tốc độ học và giá trị khởi tạo
- The implementation is for linearly separable data / Triển khai này dành cho dữ liệu có thể phân tách tuyến tính
- Adjust learning rate and threshold for different datasets / Điều chỉnh tốc độ học và ngưỡng cho các tập dữ liệu khác nhau

## License / Giấy phép

This is an academic project for educational purposes.
Đây là dự án học thuật phục vụ mục đích giáo dục.

---
**Date / Ngày:** February 2026 / Tháng 2 năm 2026
