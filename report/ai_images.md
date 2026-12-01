# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`, giấy phép CreativeML OpenRAIL-M), thư viện `diffusers`, chạy trên Google Colab GPU T4, `torch.float16`. Ảnh 768×432, 30 bước, `guidance_scale` 7.5. Mỗi nhóm 8 ảnh, seed = 1000 × số nhóm + số thứ tự ảnh (ví dụ `g2_03` dùng seed 2003).
- Prompt (ghi các prompt đã dùng):

| Nhóm | Prompt |
|---|---|
| G1 | `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus` |
| G2 | `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections` |
| G3 | `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime` |
| G4 | `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside` |
| G5 | `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians` |

  Negative prompt chung: `cartoon, painting, 3d render, deformed people, extra limbs, distorted car, text, watermark, aerial view`

- Số ảnh sinh ra: 40            Số ảnh giữ lại: 25 (loại 15)

| Nhóm | Giữ | Ảnh giữ | Ảnh loại và lý do |
|---|---:|---|---|
| G1 | 6 | 01, 04, 05, 06, 07, 08 | 02, 03: nhìn ngang hoặc cận cảnh, không giống góc dashcam |
| G2 | 5 | 01, 02, 03, 04, 08 | 05, 06: nhòe bokeh, gần như không nhận ra vật; 07: mờ, nhìn ngang mặt tiền |
| G3 | 6 | 01, 02, 03, 06, 07, 08 | 04, 05: gần như không có người, không đạt ý "nhiều người" |
| G4 | 4 | 02, 05, 06, 07 | 01, 03, 04, 08: không có người hay xe, cảnh trùng nhau |
| G5 | 4 | 02, 04, 06, 07 | 01, 03, 05, 08: góc nhìn cao hơn camera trên xe, xe dày đặc dính vào nhau và biến dạng |

- Lỗi thường gặp ở ảnh AI:
  - **Không làm đúng quan hệ trong prompt.** G1 không ảnh nào có trẻ bước ra từ sau xe buýt đang đỗ. Chỉ `g1_08` có trẻ cạnh đuôi một xe khách nhỏ. G2 không có vạch qua đường hay người đang băng qua rõ ràng. G4 không ảnh nào có xe buýt, cũng không có ca ngược sáng. G3 không thấy ô tô đỗ trong ngõ.
  - **Người và chi bị biến dạng:** mặt trẻ ở `g1_06` méo; chân và tay cầm đồ của trẻ ở `g1_08` dị dạng; người ở xa trong `g2_04` và `g5_02` chỉ còn là khối tối.
  - **Xe lai hoặc sai cấu trúc:** `g5_06` có xe nửa ô tô nửa xe máy; xe máy ở `g5_07` và `g5_02` dính vào nhau; xe khách ở `g1_08` có cửa và đuôi xe vô lý.
  - **Chữ giả và dấu giống watermark:** biển hiệu là ký tự vô nghĩa; `g2_08` có chữ ở góc phải dưới dù negative prompt đã cấm.
  - **Quá đẹp, thiếu chất dashcam:** G2 bão hòa màu neon, mặt đường giống ngập nước, nhiều ảnh nhòe xóa phông. G4 giống ảnh phong cảnh và đường nông thôn không đặc trưng Việt Nam.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn:** nền đa dạng (ngõ, phố đêm, đường sương, giờ tan tầm), giống bối cảnh Việt Nam hơn ở G1, G3, G5; có trẻ em, người lái xe máy, nhiều dáng và trang phục, nón lá; nhiều người trong một ảnh và có che khuất tự nhiên, trong khi lô CARLA chủ yếu có một người đi bộ lặp lại. Mưa và phản chiếu ở G2 rõ hơn hẳn CARLA.
  - **Kém:** không kiểm soát được vị trí, khoảng cách hay mức che khuất, nên không đảm bảo sinh đúng tình huống nguy hiểm; không có nhãn tự động, instance mask hay visibility; có lỗi hình học và biến dạng; cùng một camera không được giữ cố định (độ cao, tiêu cự thay đổi giữa các ảnh). CARLA kém chân thực hơn nhưng lặp lại được theo seed và nhãn khớp đến từng pixel.
  - **Đề xuất:** dùng CARLA làm bố cục có kiểm soát rồi dùng ControlNet (depth, segmentation) hoặc img2img để đổi phong cách; hoặc inpaint thêm trẻ em ló ra sau xe buýt vào ảnh nền. Nên thử model mới hơn SD 1.5 cho cảnh đông người. Mọi ảnh sinh lại cần được gán và kiểm nhãn lại.

## Gán nhãn

- File: [ai_images/boxes.xml](../ai_images/boxes.xml), định dạng CVAT for images 1.1.
- Cách làm: tạo box nháp bằng SAM3 chạy trên máy cá nhân (prompt chữ; `van` và `truck` gộp vào `car`), sau đó trợ lý AI (Claude) rà bằng mắt, bỏ box sai, thêm box thiếu, sửa lớp và đánh dấu `occluded`. Box có `source=fixed` là box thêm hoặc sửa tay, `source=auto` là giữ từ SAM3. `occluded` ở `g5_02`, `g5_04`, `g5_07` được đặt tự động theo mức hai box đè nhau.
- Số box: 124 (`person` 103, `car` 19, `bus` 2); 52 box `occluded`; 14 box `source=fixed`. `g2_08` và `g4_05` không có vật đủ rõ thuộc 3 lớp nên không có box (mẫu nền).
- Quy ước: không gán xe máy, xe đạp, xe lai trông như xe máy; người lái và người ngồi sau tính là `person`; bỏ vật quá nhỏ hoặc không nhận dạng được (đám đông xa ở G5, bóng người ở xa trong G2, cụm xe đỗ tối ở mép trái `g2_03`).
- Hạn chế: ở ảnh đêm và ảnh đông người, ranh giới giữa người và xe không rõ nên một số box kém chắc chắn. Dữ liệu lệch mạnh về `person`, riêng ba ảnh `g5_02`, `g5_04`, `g5_07` đã chiếm 53 box; `bus` chỉ có 2 box nên bộ ảnh này chưa đủ để bù lớp `bus`.
