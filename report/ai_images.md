# Ảnh sinh bằng AI

- Model / công cụ:Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`), sử dụng thư viện Diffusers trên Google Colab. Ảnh được sinh ở kích thước 768×432 px.
- Prompt (ghi các prompt đã dùng):

   G1: `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus`

   G2: `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections`

  G3: `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime`

   G4: `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside`

   G5: `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians`
- Số ảnh sinh ra: 25 ảnh, mỗi nhóm 5 ảnh.            Số ảnh giữ lại:25 ảnh.
- Lỗi thường gặp ở ảnh AI:Người có tay chân, tư thế hoặc tỷ lệ thiếu tự nhiên; xe bị méo, pha trộn hình dáng nên khó phân biệt lớp. Nhóm G2 có ảnh nhòe mạnh, ánh đèn và phản chiếu làm khó xác định ranh giới vật thể. Nhiều ảnh G1 có trẻ em nhưng chưa thể hiện rõ trẻ xuất hiện từ sau xe buýt. Nhóm G3 có ảnh thiếu xe đỗ; nhóm G4 có ảnh thiếu bus hoặc người. Cả 5 ảnh G5 có góc nhìn cao, chưa đúng góc dashcam. Một số ảnh không có đối tượng đủ rõ để gán nhãn; việc để trống box không đồng nghĩa ảnh đã bị loại khỏi bộ dữ liệu.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:Ảnh AI bổ sung được hình ảnh đường phố mang đặc trưng Việt Nam, trẻ em, ngõ hẹp, sương mù, đường ướt và giao thông đông đúc. Tuy nhiên, mức độ bám sát từng tình huống chưa đồng đều. So với CARLA, ảnh AI khó kiểm soát vị trí, hình học, góc camera và sự che khuất; có thể tạo vật thể biến dạng hoặc mơ hồ. CARLA có nhãn mô phỏng gồm box, mask và visibility, còn bộ ảnh AI này phải gán box và rà thủ công. Bản nhãn cuối có 273 box: 185 car, 77 person và 11 bus. Các ảnh sai góc nhìn hoặc nhòe nặng cần được thay thế nếu muốn bộ dữ liệu đáp ứng đầy đủ kịch bản.
