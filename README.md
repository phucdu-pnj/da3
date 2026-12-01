# Student Score Regression (Voilà + Render)

Ứng dụng dự đoán điểm thi sinh viên sử dụng mô hình Hồi quy Tuyến tính (Scikit-learn Pipeline), giao diện tương tác `ipywidgets` và triển khai qua `Voilà` trên Render.

## Quy trình chạy cục bộ
1. Cài đặt phụ thuộc: `pip install -r requirements.txt`
2. Sinh dữ liệu mẫu: `python -m training.generate_data`
3. Huấn luyện và lưu artifact: `python -m training.train_model`
4. Chạy ứng dụng: `voila app.ipynb --no-browser --port=8866`