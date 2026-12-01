# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion XL base 1.0 (`stabilityai/stable-diffusion-xl-base-1.0`), VAE `madebyollin/sdxl-vae-fp16-fix`, thư viện `diffusers`, chạy trên Google Colab. 30 bước, guidance 6.0, sinh ở 1344×768 rồi cắt 16:9 và thu về 960×540 cho cùng cỡ ảnh CARLA. Seed, prompt và lý do loại của từng ảnh nằm trong [ai_manifest.csv](ai_manifest.csv). Notebook đợt 1: [day17_sdxl.ipynb](../notebooks/day17_sdxl.ipynb); đợt 2 chạy thêm với prompt mới (`raw09` trở đi trong manifest).
- Prompt (ghi các prompt đã dùng): nhóm nào có prompt tên `raw09` trở đi là đợt 2, viết lại sau khi xem lỗi đợt 1.

  - **G1**
    - `dashcam photo, Vietnamese residential street, one child stepping out from behind a parked city bus at the curb, daytime, full body visible, realistic` (sinh 4, giữ 2: g1_01.png, g1_02.png)
    - `dashcam view of a Vietnamese street, school child walking out in front of a stopped bus, overcast morning, one parked car, realistic photo` (sinh 4, giữ 1: g1_03.png)
    - `child in school uniform walking out in front of a parked city bus, Vietnamese street, dashcam photo, eye level, sharp focus` (sinh 6, giữ 2: g1_04.png, g1_05.png)
  - **G2**
    - `dashcam photo, Hanoi street at night, heavy rain, one pedestrian with umbrella crossing the road, wet asphalt reflections, cars ahead` (sinh 4, giữ 1: g2_01.png)
    - `dashcam view at night in pouring rain, Vietnamese city, two people in raincoats crossing, a bus and a car with headlights, wet road` (sinh 4, giữ 0)
    - `one pedestrian crossing the road in the center, full body, umbrella, heavy rain at night, Hanoi street, dashcam photo, car headlights, wet asphalt` (sinh 5, giữ 1: g2_05.png)
    - `two adults in raincoats walking across a zebra crossing, night, pouring rain, Vietnamese city, dashcam photo, one car behind them` (sinh 5, giữ 3: g2_02.png, g2_03.png, g2_04.png)
  - **G3**
    - `dashcam photo, narrow Vietnamese alley in daylight, parked cars on one side, several people walking, tall narrow houses, realistic` (sinh 4, giữ 0)
    - `dashcam view inside a tight Hanoi alley, daytime, a parked white van, three pedestrians walking, shop fronts, electric cables` (sinh 4, giữ 3: g3_01.png, g3_02.png, g3_03.png)
    - `three pedestrians walking in a narrow Hanoi alley, one parked car, daylight, dashcam photo, eye level, sharp focus` (sinh 4, giữ 2: g3_04.png, g3_05.png)
  - **G4**
    - `dashcam photo, Vietnamese road in dense fog, bus and car ahead, one person standing at the roadside, low visibility, realistic` (sinh 4, giữ 2: g4_01.png, g4_02.png)
    - `dashcam photo, Vietnamese road, strong low sun backlight, glare, one pedestrian crossing in silhouette, car and bus ahead` (sinh 4, giữ 3: g4_03.png, g4_04.png, g4_05.png)
  - **G5**
    - `dashcam photo, busy Vietnamese city street at rush hour, two buses, several cars, a few pedestrians, clear separate vehicles, realistic` (sinh 4, giữ 1: g5_01.png)
    - `dashcam view of a Ho Chi Minh City avenue in late afternoon traffic, city bus, taxis, people crossing, sharp focus` (sinh 4, giữ 0)
    - `dashcam photo from a car at street level, Vietnamese city rush hour, one bus, three cars, two pedestrians crossing, sharp focus, clear spacing` (sinh 5, giữ 1: g5_03.png)
    - `driver eye level view, Hanoi evening rush hour, city bus on the left, taxis ahead, people on the sidewalk, few vehicles, sharp focus` (sinh 5, giữ 3: g5_02.png, g5_04.png, g5_05.png)
  - Negative prompt đợt 1: `deformed people, extra limbs, distorted cars, fused vehicles, painting, cartoon, text, watermark, aerial view, blurry`
  - Negative prompt đợt 2: `deformed people, extra limbs, distorted cars, fused vehicles, painting, cartoon, text, watermark, aerial view, blurry, elevated view, overpass, crowd, endless traffic jam, car interior`

- Số ảnh sinh ra: 70            Số ảnh giữ lại: 25 (loại 45)

| Nhóm | Kịch bản | Sinh | Giữ | Loại | person | car | bus |
|---|---|---:|---:|---:|---:|---:|---:|
| G1 | Trẻ em xuất hiện cạnh xe buýt | 14 | 5 | 9 | 6 | 6 | 5 |
| G2 | Đêm mưa, người băng qua | 18 | 5 | 13 | 15 | 12 | 0 |
| G3 | Ngõ hẹp ban ngày | 12 | 5 | 7 | 27 | 6 | 0 |
| G4 | Sương mù / ngược sáng | 8 | 5 | 3 | 12 | 8 | 3 |
| G5 | Giờ tan tầm | 18 | 5 | 13 | 35 | 16 | 18 |
| Tổng | | 70 | 25 | 45 | 95 | 48 | 26 |

  Ba cột cuối là số box trong `ai_images/boxes.xml` của các ảnh giữ lại. Một số ảnh bị loại vẫn đạt kịch bản (3 ảnh ghi "dư so với 5 ảnh"), chỉ vì mỗi nhóm lấy 5 ảnh.

- Lỗi thường gặp ở ảnh AI:
  1. **Thiếu đối tượng chính của prompt.** 4 ảnh G1 không có trẻ em và 5 ảnh G2 không có người băng qua. Ảnh giữ lại cũng còn: `g4_02` và `g4_05` không có người dù prompt yêu cầu. Viết lại prompt ngắn, đặt người lên đầu (đợt 2) giúp G1 và G2 tốt hơn rõ.
  2. **Sai góc máy.** 7 ảnh G5 nhìn từ trên cao, không phải dashcam. Thêm "eye level", "street level" và cấm "elevated view, overpass" giúp giảm nhưng không hết. Vài ảnh giữ lại giống ảnh chụp người đi bộ hơn camera trên xe (`g1_04`, `g3_05`).
  3. **Đám đông và xe dính nhau.** Nhiều ảnh G5 kẹt xe không tách được từng vật. Ở ảnh giữ lại, `g2_01` có xe dính nhau bên trái, vỉa hè phải của `g5_01` lẫn người với xe máy.
  4. **Hình dạng sai.** `g1_raw10` có balo và bàn chân rời bên cạnh trẻ em; `g2_raw01` có người bị xe nuốt. Ảnh giữ lại: `g5_03` có khối xanh lạ trên nóc xe, `g4_04` có gương chiếu hậu không phản chiếu đúng cảnh.
  5. **Chữ và bối cảnh không đúng Việt Nam.** Biển số, biển hiệu, bảng tên tuyến là chữ vô nghĩa hoặc giống chữ Hán (`g1_05`, `g2_05`, `g5_02`). `g1_05` là xe buýt trường học kiểu Mỹ, `g4_01` là xe buýt hai tầng.
  6. **Ảnh tối và sương làm ranh giới mờ**, nên box xe xa ở `g2_01`, `g4_04` khó đặt chính xác.

- So với ảnh CARLA, ảnh AI hơn gì và kém gì:

| Tiêu chí | Ảnh AI (25 ảnh) | Lô CARLA (30 ảnh) |
|---|---|---|
| Mưa, phản chiếu | Hơn: G2 thấy rõ vệt mưa và đường ướt | Không ảnh nào thấy rõ vệt mưa dù đặt mưa 42 |
| Đa dạng người | Hơn: trẻ em, áo mưa, ô, người đi xe máy; 95 box person | Cùng một người áo nâu ở 30 ảnh; 2 người phụ thấy được |
| Đa dạng xe buýt, hướng | Hơn: nhiều mẫu, nhiều màu, đi dọc đường hoặc đỗ lề | Một mẫu Rosa trắng, gần như luôn nằm ngang |
| Bối cảnh Việt Nam | Hơn: ngõ, dây điện, xe máy (nhưng chữ và kiểu xe chưa đúng) | Town03, không phải Việt Nam |
| Che khuất | Hơn về số lượng: 76/169 box bị che, nhưng không điều khiển được mức che | Người chính vis ≥ 0.999 ở mọi ảnh |
| Nhãn | Kém: không có ground truth, mask, visibility; box phụ thuộc người rà và khó ở vật mờ | Box, mask, lớp khớp từng pixel; có visibility |
| Hình học, vật lý | Kém: vật dính nhau, sai tỉ lệ, gương và bóng sai | Đúng hình học camera; lỗi chủ yếu là người trong suốt và vị trí đặt |
| Điều khiển, tái lập | Kém: 45/70 ảnh bị loại, thiếu vật theo prompt; không có chuỗi frame liên tục | Tham số rõ (vị trí, thời tiết, seed), làm được chuỗi frame |

  Kết luận: ảnh AI hợp để tăng đa dạng ngoại hình, thời tiết, bối cảnh; CARLA hợp cho ca cần nhãn chính xác và kiểm soát mức che khuất. Không nên dùng ảnh AI để đánh giá, và cần kiểm tra trên ảnh thật trước khi kết luận nó giúp mô hình.

- Cách gán nhãn:
  - Box được gợi ý bằng YOLO11x, chỉnh lại với trợ lý AI (xóa phát hiện sai như taplo xe, áo treo, xe ba bánh; thu box người lái; thêm vật sót), sau đó người làm bài rà lại 25 ảnh và không sửa thêm. Vì vậy thuộc tính `source` trong XML là `auto`.
  - Quy ước: người lái xe hai bánh là `person`, box ôm người là chính; không gán xe máy, xe đạp, xe ba bánh; không gán người ngồi trong xe; bỏ vật dưới 400 px² (20×20); box xe buýt gồm gương. 76 box `occluded`, 18 box `truncated`.
  - Chỗ chưa chắc: xe dính nhau ở `g2_01`, xe vàng thứ ba bên trái `g5_05`, người ở mép phải `g4_03`, đám đông vỉa hè `g5_01` (chỉ gán người tách được).
- Giấy phép: SDXL base 1.0 theo CreativeML Open RAIL++-M. Không có ảnh trong `data/class_pack/genai/fallback` được dùng.
- Ghi công: ảnh CARLA dùng để so sánh là của CARLA Simulator (CC BY), xem [ATTRIBUTION.csv](../data/class_pack/ATTRIBUTION.csv).
