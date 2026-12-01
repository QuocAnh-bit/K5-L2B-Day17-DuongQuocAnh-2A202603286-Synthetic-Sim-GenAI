# Ảnh sinh bằng AI

- **Model / công cụ:**
  - **Gemini Image Generation (`gemini-3.1-flash-image`):** sinh 9 ảnh (`g1_01`, `g1_02`, `g2_01`, `g2_03`, `g2_04`, `g3_01`, `g3_03`, `g4_01`, `g5_01`, kích thước 768×432 px).
  - **AlbedoBase XL 3.1 (Stable Diffusion XL qua AI Horde):** sinh 16 ảnh còn lại (`768×448 px`, `steps=25`, `cfg_scale=7.0`, `sampler=k_euler_a`).
  - **Gán nhãn:** Hỗ trợ tạo đề xuất box ban đầu bằng `Faster R-CNN ResNet50-FPN v2` (torchvision), sau đó kiểm duyệt trực quan toàn bộ 24 ảnh để xóa box nhiễu (nắp ca-pô/táp-lô xe ego, bóng phản chiếu trên mặt đường ướt, người ngồi trong kính xe, box trùng lặp), sửa lớp nhầm `bus`/`car`, kiểm tra cờ `occluded` và xuất chuẩn CVAT 1.1 vào `ai_images/boxes.xml` (đã kiểm tra mở lại hợp lệ bằng `python scripts/label_ai.py --resume ai_images/boxes.xml`).

- **Prompt (ghi các prompt đã dùng):**
  - **G1 — Trẻ em xuất hiện từ sau xe buýt đang đỗ (`g1_01.png` – `g1_05.png`):**
    - `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus` (biến thể theo xe buýt Hà Nội vàng-đỏ, xe buýt TP.HCM xanh-trắng, xe buýt xanh-trắng khu dân cư, sáng/chiều nhiều mây, kèm xe con đỗ bên đường).
  - **G2 — Đêm mưa, người băng qua đường (`g2_01.png` – `g2_05.png`):**
    - `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections` (biến thể người cầm ô/mặc áo mưa băng qua vạch kẻ đường, giữa taxi trắng và xe buýt đang dừng, phản chiếu đèn pha và đèn phanh trên mặt đường ướt).
  - **G3 — Ngõ hẹp ban ngày, nhiều người và xe đỗ (`g3_01.png` – `g3_05.png`):**
    - `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime` (biến thể ngõ nhà ống có dây điện, xe con/xe van đỗ sát lề trái-phải, người đi bộ trong ngõ hẹp ban ngày).
  - **G4 — Sương mù hoặc ngược sáng (`g4_01.png` – `g4_05.png`):**
    - Sương mù (`g4_01` – `g4_03`): `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside`.
    - Ngược sáng (`g4_04` – `g4_05`): `dashcam photo, Vietnamese road with harsh low-angle afternoon sun directly ahead causing strong backlighting and sun glare, bus and cars ahead, person on roadside`.
  - **G5 — Giờ tan tầm đông đúc (`g5_01.png` – `g5_04.png`):**
    - `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians` (biến thể phố Hà Nội/TP.HCM giờ tan tầm buổi chiều và chập tối, nhiều xe buýt, ô tô nối đuôi, người đi bộ và người đi xe máy).
  - **Negative prompt (dùng cho AlbedoBase XL 3.1):**
    - `cartoon, anime, 3d render, cgi, illustration, painting, blurry, distorted limbs, extra legs, watermark, text overlay, timestamp, fisheye distortion`.

- **Số ảnh sinh ra:** 25 ảnh. **Số ảnh giữ lại:** 24 ảnh (đã loại 1 ảnh ở nhóm G5 là `g5_02` gốc do AI sinh góc chụp từ trên cầu vượt nhìn xuống thay vì góc nhìn dashcam từ kính lái ô tô).
  - Phân bổ theo nhóm: G1 = 5 ảnh, G2 = 5 ảnh, G3 = 5 ảnh, G4 = 5 ảnh, G5 = 4 ảnh (đều đạt ≥ 4 ảnh/nhóm).
  - Thống kê nhãn trong `ai_images/boxes.xml`: tổng cộng **175 box** gồm **77 `person`**, **82 `car`**, **16 `bus`** (trong đó 79 box gắn cờ `occluded="1"` do bị phương tiện hoặc người khác che khuất một phần).

- **Lỗi thường gặp ở ảnh AI:**
  1. **Sai góc máy (camera viewpoint drift):** Dù prompt ghi rõ `dashcam photo from car windshield`, model SDXL đôi khi vẫn tạo góc nhìn từ cầu vượt trên cao (như ảnh `g5_02` gốc phải loại bỏ) hoặc góc đứng ngang đường phố không thấy kính lái.
  2. **Bỏ sót đối tượng phụ nhỏ khi prompt phức tạp:** Ở nhóm G1 và G4 sinh bằng SDXL (`g1_03`–`g1_05`, `g4_02`–`g4_03`), model vẽ tốt xe buýt, ô tô và sương mù nhưng thường bỏ sót nhân vật nhỏ như trẻ em đang bước ra sau xe buýt hoặc người đứng ven đường, đòi hỏi phải sinh nhiều lượt hoặc dùng model hiểu bố cục mạnh hơn (như Gemini).
  3. **Biến dạng chi tiết nhỏ và chữ viết:** Biển số xe, biển hiệu cửa hàng tiếng Việt trên ảnh SDXL thường bị méo ký tự hoặc sai chính tả; một số người đi bộ ở xa trong cảnh giờ tan tầm đông đúc có dáng tay/chân hơi mờ hoặc dính nhẹ vào nền.
  4. **Ánh sáng và phản chiếu mạnh gây khó cho gán nhãn:** Ở ảnh đêm mưa (`g2_05`), bóng xe màu đỏ in rất rõ xuống mặt đường ướt dễ khiến detector tự động nhận nhầm thành một chiếc xe thứ hai nếu không rà soát kỹ bằng mắt.

- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Ảnh AI hơn CARLA:**
    - **Độ chân thực và sát bối cảnh Việt Nam:** Tái hiện rất tự nhiên nhà ống, dây điện chằng chịt, biển hiệu tiếng Việt, xe buýt Hà Nội/TP.HCM, ngõ hẹp và dòng xe máy/ô tô hỗn hợp — điều mà bản đồ Town03 kiểu châu Âu/Mỹ trong CARLA không có.
    - **Hiệu ứng thời tiết và ánh sáng vượt trội:** Mưa rơi có vệt hạt rõ trong luồng đèn pha, kính chắn gió có cần gạt nước, sương mù dày và lóa nắng ngược sáng chân thực hơn hẳn lô ảnh CARLA (vốn gần như không thấy mưa rơi).
    - **Đa dạng đối tượng:** Người đi bộ đa dạng độ tuổi (có cả trẻ em đeo ba lô, người mặc áo mưa, cầm ô, người đi xe máy), xe buýt và ô tô nhiều kiểu dáng/màu sắc thay vì lặp 1 model người và 1 xe buýt duy nhất như lô CARLA.
  - **Ảnh AI kém CARLA:**
    - **Không có nhãn tự động chính xác tuyệt đối (ground truth):** CARLA tự xuất được 2D box, instance mask, semantic mask và chỉ số `visibility` chính xác tới từng pixel ngay cả trong vùng tối đen; ảnh AI bắt buộc phải gán nhãn lại từ đầu và dễ sai sót ở các vật nhỏ/bị che khuất.
    - **Khó kiểm soát chính xác hình học 3D và chuỗi thời gian:** Không thể chỉnh tham số định lượng như khoảng cách đúng 10–12 m, FOV 90°, pitch −5° hay sinh chuỗi frame liên tiếp (tracking) khi một người bước dần ra khỏi sau xe buýt như trong mô phỏng CARLA.
    - **Rủi ro lỗi chi tiết vi mô (hallucination):** Biển số giả, chi tiết xe/người ở xa bị biến dạng và khó đảm bảo tỷ lệ phân bố kịch bản đồng đều nếu không kiểm duyệt kỹ từng ảnh.
