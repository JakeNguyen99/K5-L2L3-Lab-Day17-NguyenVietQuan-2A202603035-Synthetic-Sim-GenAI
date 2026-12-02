# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`), chạy bằng Diffusers trên CUDA.
- Prompt:
  - G1: `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus`
  - G2: `Sharp, realistic forward-facing dashcam photograph on a Hanoi street at night during steady light rain. A clearly visible pedestrian is crossing a marked zebra crossing, full body in frame, with a city bus and several cars visible nearby. Wet asphalt with subtle streetlight reflections, balanced exposure, clear object boundaries, natural proportions, realistic Vietnamese street, documentary road-safety photo, sharp focus, short exposure.`
  - G3: `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime`
  - G4: `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside`
  - G5: `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians`
- Số ảnh sinh ra: 25. Số ảnh giữ lại: 23. Loại 2 ảnh: `g2_00.png` bị nhòe, không thấy rõ người băng qua đường; `g4_00.png` chỉ thấy cụm đèn phía sau nên không xác định được loại xe.
- Lỗi thường gặp ở ảnh AI: ảnh đêm mưa có thể bị nhòe, phản chiếu và đèn làm vật thể khó nhìn rõ; một số vật thể bị che khuất hoặc cắt ở mép ảnh.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì: ảnh AI có bối cảnh đa dạng, gần đường phố Việt Nam; tuy nhiên chất lượng và độ rõ vật thể không đồng đều. Ảnh CARLA lặp cảnh hơn nhưng có nhãn mô phỏng nhất quán và dễ kiểm soát.

Sau khi loại ảnh, bộ còn 23 ảnh có nhãn: G1 có 5 ảnh, G2 có 4 ảnh, G3 có 5 ảnh, G4 có 4 ảnh và G5 có 5 ảnh.
