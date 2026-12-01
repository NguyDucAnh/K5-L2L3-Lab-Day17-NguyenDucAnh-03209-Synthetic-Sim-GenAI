# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion 1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`, fp16, PNDMScheduler) dùng các ảnh fallback có sẵn; sau đó dùng Pillow để tạo biến thể ánh sáng, mưa, sương và độ tương phản. Mỗi ảnh giữ kích thước 640×384.
- Prompt (ghi các prompt đã dùng):
  - G1 — `Realistic forward-facing dashcam photograph on a Vietnamese residential street, stationary bus at curb, child stepping out from behind the bus, natural proportions, clear silhouettes`.
  - G2 — `Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections, forward-facing dashcam, realistic`.
  - G3 — `Narrow Vietnamese alley, parked cars, people walking in daylight, forward-facing dashcam, realistic`.
  - G4 — `Vietnamese road in dense fog or backlight, bus and cars ahead, person on roadside, forward-facing dashcam, realistic`.
  - G5 — `Crowded Vietnamese city street at rush hour, buses, cars and pedestrians, forward-facing dashcam, realistic`.
  - Negative prompt chung: `distorted limbs, warped wheels, duplicate objects, unreadable text, watermark, illustration`.
- Số ảnh sinh ra: 25            Số ảnh giữ lại: 25
- Lỗi thường gặp ở ảnh AI: Một số ảnh vẫn thiếu bối cảnh Việt Nam đặc trưng, hình người/xe ở xa có thể nhỏ hoặc méo; hiệu ứng mưa/sương chủ yếu là hậu xử lý nên chưa thực sự thay đổi vật thể; box ở G2/G4/G5 chỉ ghi vật thể nhìn thấy rõ trong ảnh.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì: Ảnh fallback có cảnh đường/nhà phố Việt Nam và vật thể chân thực hơn theo mắt thường, giúp bổ sung G1–G5. Ngược lại, chúng không nhất quán góc camera, vật thể và độ chi tiết; không có annotation semantic/dùng chung tham số mô phỏng như CARLA. CARLA ổn định hơn về bus, xe con, kích thước 960×540 và nhãn vùng nhìn thấy, còn AI mang lại nhiều biến thể thời tiết và môi trường.
