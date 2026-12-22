<p align="center">
  <img src=".github/assets/banner.svg" alt="Support Vector Machine: a linear SVM written from scratch" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Course-PBL1-4F46E5?style=flat-square" alt="Course PBL1">
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,py" alt="Built with cpp, py">
</p>

## 🎓 Project Information / Thông tin đồ án

**Institution:** Bach Khoa University - Faculty of Information Technology  
**Trường:** Đại học Bách Khoa - Khoa Công nghệ Thông tin

**Course:** Computational Programming Project (PBL1) - Semester 2  
**Môn học:** Đồ án Lập trình Tính toán (PBL1) - Học kỳ 2

**Instructor / Giảng viên hướng dẫn:** PGS. TS. Nguyễn Tấn Khôi

**Students / Sinh viên thực hiện:**
- Lưu Hoàng Phúc (102230366)
- Nguyễn Duy Hoàng (102230347)
- Group / Nhóm: 20

## 📝 Project Description / Mô tả đồ án

This project implements a **Support Vector Machine (SVM)** algorithm for binary classification on 2D data. The SVM uses gradient descent optimization with Hinge Loss to find the optimal hyperplane that separates two classes of data points.

Đồ án này thực hiện thuật toán **Support Vector Machine (SVM)** để phân loại nhị phân dữ liệu 2D. SVM sử dụng phương pháp tối ưu gradient descent với Hinge Loss để tìm siêu phẳng tối ưu phân tách hai lớp dữ liệu.

<p align="center">
  <img src="pythonProject/Linear-Data-With-Noise/dulieu3/Untitled.png" width="48%" alt="Two classes separated by a line with its margins">
  <img src="pythonProject/Linear-Data-With-Noise/dulieu4/Untitled.png" width="48%" alt="A second dataset separated by a line with its margins">
</p>

## ✨ Features / Tính năng

- Linear SVM implementation using gradient descent / Triển khai SVM tuyến tính sử dụng gradient descent
- Hinge Loss calculation / Tính toán Hinge Loss
- Support for multiple datasets / Hỗ trợ nhiều tập dữ liệu
- Interactive menu interface / Giao diện menu tương tác
- Output hyperplane equation / Xuất phương trình siêu phẳng
- Random data generation / Tạo dữ liệu ngẫu nhiên

## 📁 Project Structure / Cấu trúc dự án

```text
├── PBL1/
│   ├── svm.cpp            # Main SVM program / Chương trình SVM chính
│   ├── 15diem.csv, 15diem2.csv, 18diem.csv, 599diem.csv, 1078diem.csv   # Datasets / Dữ liệu
│   └── output.txt         # Output results / Kết quả đầu ra
└── pythonProject/
    ├── Linear-Data-Without-Noise/    # Linear data / Dữ liệu tuyến tính
    ├── Linear-Data-With-Noise/       # Linear data with noise / Dữ liệu tuyến tính có nhiễu
    ├── Non-Linear-Data/              # Non-linear data, grid search / Dữ liệu phi tuyến
    └── utils.py
```

## 🧮 Algorithm / Thuật toán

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

## 🚀 How to Compile and Run / Hướng dẫn biên dịch và chạy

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

## 🕹️ Usage / Cách sử dụng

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

## 📥 Input Data Format / Định dạng dữ liệu đầu vào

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

## 📤 Output / Kết quả đầu ra

The program outputs: / Chương trình xuất ra:
- Optimal weights: `w1`, `w2` / Trọng số tối ưu: `w1`, `w2`
- Bias term: `b` / Hệ số điều chỉnh: `b`
- Hyperplane equation / Phương trình siêu phẳng: `w1 * x1 ± w2 * x2 ± b = 0`

## 📋 Requirements / Yêu cầu

- C++ compiler (g++, MinGW, MSVC, etc.) / Trình biên dịch C++ (g++, MinGW, MSVC, v.v.)
- Standard C++ libraries / Thư viện C++ chuẩn
- Input dataset files in CSV format / File dữ liệu đầu vào định dạng CSV

## 💡 Notes / Ghi chú

- The algorithm uses gradient descent for optimization / Thuật toán sử dụng gradient descent để tối ưu hóa
- Convergence depends on learning rate and initial values / Sự hội tụ phụ thuộc vào tốc độ học và giá trị khởi tạo
- The implementation is for linearly separable data / Triển khai này dành cho dữ liệu có thể phân tách tuyến tính
- Adjust learning rate and threshold for different datasets / Điều chỉnh tốc độ học và ngưỡng cho các tập dữ liệu khác nhau

## 📄 License / Giấy phép

This is an academic project for educational purposes.
Đây là dự án học thuật phục vụ mục đích giáo dục.

---
**Date / Ngày:** February 2026 / Tháng 2 năm 2026
