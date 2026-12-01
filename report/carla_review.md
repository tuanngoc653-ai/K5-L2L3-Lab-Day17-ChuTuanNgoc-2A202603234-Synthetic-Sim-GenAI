# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Chập tối, trời xám đều, đèn đường đủ sáng. Mặt đường chỉ ẩm loang lổ ở bên trái, không thấy hạt mưa. Xe buýt chắn ngang gần giữa khung, người đi bộ quay mặt sang trái, đứng trước thân xe, lộ toàn thân. Nền có nhà đỏ nhiều tầng, cây cọ và nhà gạch. Không thấy xe nào khác. Đạt phần xe buýt và người băng qua, không đạt phần mưa và mật độ.
- Nhận xét nhãn: Box bus #1 (579×242) và person #3 (42×128, vis 1.00) sát vật. Cạnh phải box bus kéo ra tới gương chiếu hậu, đúng phần nhìn thấy nhưng rộng hơn thân xe. Có 11 car và 3 person bị che hoàn toàn (box null), phải lọc khỏi tập 2D. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Bật hiệu ứng hạt mưa và tăng `precipitation_deposits`/`wetness` lên khoảng 70–80 để mặt đường phản chiếu rõ. Thêm một xe con nhìn thấy được ở làn bên.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Xe buýt đặt đè lên vỉa hè và cây: tán cây che góc trên bên trái, thân cây lộ dưới gầm sau bánh. Đây là va chạm hình học, trông không thật. Bên phải là tường đá, đường ướt nhẹ ở giữa. Người đi bộ đứng ngay trước bánh trước, nhìn thấy trọn.
- Nhận xét nhãn: Mask bus (vis 0.94) khoét đúng phần tán cây che. Box 659×271 vẫn ôm cả vùng bị lá che. Person #3 box 48×145 sát. Có 29 car và 10 person box null, cần lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Kiểm tra va chạm khi spawn xe buýt (bounding box không giao với cây hoặc vỉa hè). Frame lỗi như thế này nên loại hoặc sinh lại ở waypoint khác.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư thoáng, nhiều cột đèn và đèn tín hiệu, phía sau có nhà trắng và giàn thép. Đường sáng, chỉ có bóng loáng mờ. Người đi bộ quay mặt sang trái, hơi mờ vì sương và nhòe, cạnh bánh sau, tương phản thấp trên thân xe trắng. Không có mưa nhìn thấy được, không có giao thông khác.
- Nhận xét nhãn: Bus (vis 0.99) và person #3 (40×120, vis 1.00) khớp. Mask người vẫn bám tốt dù viền người mờ. 5 car box null cần lọc. Cột đèn không thuộc 3 lớp nên không gán là đúng.
- Cần cải thiện kịch bản: Thêm xe đang chờ đèn đỏ ở ngã tư và vài người trên vỉa hè. Đổi màu áo người đi bộ để có cả ca tương phản cao lẫn thấp, thay vì chỉ một bộ đồ.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Khá tối (độ sáng trung bình 72/255). Cây to bên trái che đuôi xe buýt. Xe buýt lấn lên vỉa hè. Người đi bộ đứng trên mép vỉa hè sát bánh sau, trước vùng thân xe tối nên khó thấy. Có một xe con đỏ sậm chạy ngang phía xa bên phải. Đây là một trong số ít frame có xe thứ hai thấy rõ.
- Nhận xét nhãn: Car #16 (129×39, vis 1.00) có box và mask đúng xe đỏ. Bus vis 0.93, mask chừa thân cây và lá. Person #3 sát. Người chủ yếu đứng trên vỉa hè chứ chưa băng ngang. 23 car và 11 person box null cần lọc.
- Cần cải thiện kịch bản: Giữ làm ca ánh sáng yếu và che một phần. Dời xe buýt ra khỏi vỉa hè, đặt người đã bước xuống lòng đường để đúng hành vi băng qua.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Khu quảng trường có bồn hoa và nhà cao tầng. Xe buýt rất to (713×316 px), đầu xe chồm lên vỉa hè lát gạch cạnh bồn hoa, trông không thật. Người đi bộ quay mặt sang phải, rõ nét. Phía sau bên phải có một vật màu đỏ giống quầy hàng. Mặt đường khô ráo hơn là đang mưa.
- Nhận xét nhãn: Bus và person #3 sát. Car #4 chỉ là dải 77×5 px, 55 pixel (vis 0.01) nhìn qua gầm xe buýt: phải lọc vì không nhận ra được là ô tô. Vật đỏ không có nhãn, phóng to thấy không rõ là xe nên không cần gán. 2 car và 7 person box null.
- Cần cải thiện kịch bản: Lọc nhãn có vis < 0.1 hoặc cạnh < 20 px. Spawn xe buýt hoàn toàn trên lòng đường. Tăng cự ly lên 12–15 m ở một phần frame để xe buýt không chiếm gần hết bề ngang.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đường cong khu dân cư, tường đá bên trái, nhà mái đỏ bên phải, tối vừa (73/255). Mặt đường khô, chỉ loáng nhẹ ở hai mép. Người đi bộ băng ngang trước nửa trước xe buýt, có bóng đổ, nhìn trọn. Không có xe hay người khác. Sai phần mưa.
- Nhận xét nhãn: Bus (vis 0.98) và person #3 (44×138) khớp, box bus gồm cả gương phải. 8 car và 2 person box null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng `precipitation` và độ đọng nước. Thêm người thứ hai ló ra từ đầu hoặc đuôi xe buýt, lộ khoảng 30–60% thân.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Góc phố có nhà đỏ bên phải và đèn tín hiệu xa. Một sedan xanh đen đỗ/chạy ngang bên trái, thấy rõ gần trọn. Người đi bộ băng trước xe buýt. Đường ẩm có vệt đèn đỏ phản chiếu. Về bố cục đây là frame giàu thông tin hơn đa số.
- Nhận xét nhãn: Car #12 (207×71, vis 0.94, bị cắt ở mép trái) sát. Car #7 là dải 82×18 px dưới gầm xe buýt (885 pixel, vis 0.18), chỉ thấy đèn và cản: nên lọc vì cạnh < 20 px. Bus, person #3 đúng. 8 car và 2 person box null.
- Cần cải thiện kịch bản: Giữ frame. Áp ngưỡng lọc kích thước và visibility cho car dưới gầm. Nên có thêm nhiều frame có xe cạnh bên như car #12.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm hoặc gầm cầu, đèn trắng gắt, tường gạch trắng, cột bê tông bên trái. Đường phản chiếu ướt rõ nhất trong nhóm ảnh đầu, nhưng ở trong hầm thì nước đọng do mưa là vô lý. Đuôi xe buýt sát hoặc xuyên vào cột. Người đi bộ đứng trước bánh sau, nổi rõ.
- Nhận xét nhãn: Bus (vis 0.99) và person #3 (49×138) sát. Car #2 chỉ 38×9 px, 185 pixel, vis 0.03: không nhìn ra xe, phải lọc. 13 car và 5 person box null.
- Cần cải thiện kịch bản: Loại waypoint trong hầm khỏi kịch bản đêm mưa, hoặc tách thành nhóm "trong hầm" riêng. Kiểm tra va chạm giữa xe buýt và cột.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Phố có tòa nhà trắng nhiều cục nóng điều hòa, cột gạch bên phải. Sáng đều (103/255). Đường loáng nhẹ bên trái. Nhìn xuyên cửa kính xe buýt thấy nhà phía sau. Người đi bộ quay mặt sang phải, băng ngang, lộ trọn. Không có giao thông khác.
- Nhận xét nhãn: Bus (vis 0.99) và person #3 (43×133) khớp. Mask bus tính cả kính trong suốt, chấp nhận được cho detection nhưng cần ghi vào quy ước nhãn segmentation. 2 car và 4 person box null.
- Cần cải thiện kịch bản: Thêm xe cộ và người trên vỉa hè phải. Tăng mưa để cửa kính và mặt đường có giọt nước, phản chiếu.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong ngoại ô có cỏ và nhà thấp, tối (70/255), gần như chỉ có đèn phía phải. Mặt đường khô, thấy các mảng texture hình thoi lặp. Người đi bộ đứng trước bánh sau, đầu chồng lên chữ CARLA và vùng sơn tối, viền hơi nhòe.
- Nhận xét nhãn: Person #3 (45×129) box đúng. Mask phần đầu khó kiểm bằng mắt do tối. Bus (vis 0.98) sát. 1 car và 2 person box null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ làm ca khó vì tương phản thấp. Thêm đèn pha xe ego để ánh sáng giống thực tế ban đêm và thêm biến thể có mưa.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường rộng, tường gạch và cây lá vàng bên phải, cột đèn. Đường bóng nhẹ ở tiền cảnh nhưng không có mưa rơi. Người đi bộ quay mặt sang trái trước thân xe, kích thước nhỏ trong lô (cao 115 px). Không có xe hay người khác, cảnh trống.
- Nhận xét nhãn: Bus (vis 0.99) và person #3 (38×115) sát. Chỉ 1 car box null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Thay đổi cự ly người (5–30 m) để có người nhỏ 30–60 px. Tăng số xe và người quanh điểm spawn.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Phố chung cư nhiều tầng, đèn đủ sáng (103/255). Xe buýt chiếm lớn (680×302). Người đi bộ quay mặt sang trái, trước bánh sau, đầu che một phần chữ CARLA. Đường chỉ loáng mờ. Mật độ giao thông nhìn thấy bằng 0 dù mô phỏng có nhiều actor ở xa và khuất.
- Nhận xét nhãn: Bus (vis 0.98) và person #3 (52×146) sát. Có 21 car và 13 person box null: cho thấy actor được spawn nhưng bị xe buýt hoặc nhà che hết. Nếu giữ nhãn này khi train sẽ thành nhãn ma.
- Cần cải thiện kịch bản: Spawn NPC ưu tiên trong frustum camera (làn bên, vỉa hè nhìn thấy được) thay vì ngẫu nhiên toàn bản đồ.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đường hẹp có tường đá bên phải với đốm đèn cháy sáng, tối (74/255). Mặt đường ẩm. Bên trái đuôi xe buýt có đầu một xe khác ló ra với đèn pha. Người đi bộ băng trước thân xe, tương phản trung bình. Đây là ca xe bị xe buýt che.
- Nhận xét nhãn: Car #17 (23×29, vis 0.27) đúng phần xe ló ra, sát ngưỡng 20 px: nên giữ và đánh dấu occluded. Car #2 (80×6 px, vis 0.03) dưới gầm phải lọc. Bus, person #3 (36×113) đúng. 13 car, 11 person box null.
- Cần cải thiện kịch bản: Giữ làm ca che khuất. Thêm vài frame xe sau ló ra 30–70% và tiến gần hơn để box đủ lớn. Giảm cường độ đèn tường để tránh cháy sáng.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Giao lộ cạnh tường đá, tối (74/255). Xe thể thao đỏ phía xa bên phải thấy rõ, đèn bật. Người đi bộ đứng trước xe buýt, có bóng, chân như hơi hổng so với bóng đổ. Đường ẩm nhẹ.
- Nhận xét nhãn: Car #14 (181×59, vis 0.97) sát và bị cắt ở mép phải. Bus (vis 0.99), person #3 (48×140) đúng. 20 car và 10 person box null.
- Cần cải thiện kịch bản: Giữ frame. Thêm mưa. Kiểm tra vị trí chân nhân vật so với mặt đường (độ cao spawn).

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Cùng khu tường đá với ảnh 13, 14 và 30, bố cục gần trùng. Đường ẩm. Người đi bộ ở gần đầu xe buýt bên phải, chồng lên bánh trước, vẫn thấy trọn. Không có xe thứ hai nhìn thấy.
- Nhận xét nhãn: Bus (vis 0.98) và person #3 (38×122) sát. 30 car và 11 person box null (số car null nhiều nhất lô). Cần lọc hết.
- Cần cải thiện kịch bản: Giới hạn số frame mỗi địa điểm (ví dụ tối đa 2) để tránh nền lặp. Đặt người thứ hai ló ra sau đầu xe buýt.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Frame tốt về nội dung: ngoài người chính còn một phụ nữ áo xanh đứng trên vỉa hè phải cạnh ghế đá và thùng rác, là mẫu người khác duy nhất ở gần camera trong lô. Có nhà, hàng rào cây. Đường hơi bóng, không có mưa. Người phụ nữ đứng yên, không khuất sau xe buýt.
- Nhận xét nhãn: Person #7 (53×187, vis 1.00) và person #3 (48×145) sát; bus (vis 0.98) đúng, mask bị người che được khoét hợp lý. 2 car, 2 person box null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ frame. Nhân rộng cách đặt người phụ này, đổi thành đang bước xuống đường hoặc ló nửa người từ sau xe buýt.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường rộng cạnh tường gạch và cầu thép, mặt đường có vệt ướt tối khá rõ ở bên trái. Người đi bộ quay mặt sang trái, trước bánh sau, chân và bánh xe chồng nhau nhưng thân tách rõ. Không có giao thông khác.
- Nhận xét nhãn: Bus (vis 0.98, 656×298) và person #3 (53×148) sát. Chỉ 1 car box null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Mức ướt này nên dùng làm tối thiểu cho cả lô, thêm hạt mưa. Bổ sung xe chạy ở làn bên trái đang trống.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Phố có cây xanh, hàng rào trắng, mũi tên rẽ trên đường. Xe buýt lớn nhất lô (726×292), người cũng lớn nhất trong các người chính (cao 163 px). Người đi bộ băng ngang rõ ràng. Đường loáng đèn nhẹ. Đây là ca quá dễ.
- Nhận xét nhãn: Bus (vis 0.99) và person #3 (52×163) rất sát. 14 car và 12 person box null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ số ít frame dễ như thế này. Phần còn lại tăng cự ly và độ che khuất. Spawn người thấy được sau hàng rào hoặc vỉa hè.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn đỏ, nhà phố sáng đèn, camera nhìn gần vuông góc với sườn xe buýt. Đường ẩm có vài vũng. Người đi bộ quay mặt sang trái, nhìn nghiêng nên rất hẹp (27 px). Có hai đốm xanh trong cửa kính giống artefact đèn nhìn xuyên.
- Nhận xét nhãn: Bus (vis 0.99) và person #3 (27×126) sát. 4 car box null. Đèn tín hiệu không thuộc 3 lớp, không gán là đúng.
- Cần cải thiện kịch bản: Giữ vì nền khác biệt và dáng người hẹp. Thêm xe dừng chờ đèn và người trên vạch qua đường.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới giàn cầu sắt, đèn vàng. Đầu xe buýt giao với cột bê tông bên phải, bánh xe chồm gần mép vỉa. Đường bóng ở giữa. Người đi bộ quay mặt sang trái trước bánh trước, rõ.
- Nhận xét nhãn: Bus (vis 0.99) sát, mask cần chừa đúng phần cột chắn đầu xe. Person #3 (41×128) đúng. 9 car và 5 person box null.
- Cần cải thiện kịch bản: Kiểm tra va chạm xe buýt với cột. Nếu muốn có che khuất bằng cột thì cột phải đứng trước xe chứ không xuyên qua xe.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Giao lộ cạnh cầu sắt. Một sedan xanh đen bật đèn bị đuôi xe buýt che một nửa bên trái: ca che khuất ô tô tốt nhất lô. Người đi bộ quay mặt sang phải, đứng trước đuôi xe. Đường loáng, có vệt đèn.
- Nhận xét nhãn: Car #4 (129×77, vis 0.58) sát phần nhìn thấy, nên giữ và đánh dấu occluded. Car #2 chỉ 9 pixel (6×2 px, vis 0.00) phải lọc. Bus (vis 0.98), person #3 (54×154) đúng. 1 car box null.
- Cần cải thiện kịch bản: Giữ frame. Sinh thêm loạt frame cùng bố cục với xe sau ló ra ở các mức 20–80%. Lọc tự động mask dưới 400 pixel.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm, tối (71/255). Khối bê tông lớn bên trái che đuôi xe buýt. Mặt đường tối, hơi ẩm. Người đi bộ trước thân xe, tối nhưng viền còn tách được nhờ nền trắng. Không đúng bối cảnh ngoài trời đêm mưa.
- Nhận xét nhãn: Bus vis 0.86, box bắt đầu đúng ở mép khối che. Person #3 (44×137) sát. 14 car và 5 person box null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ làm ca che khuất nhẹ nếu chấp nhận bối cảnh hầm, nhưng phải gắn tag riêng và không tính vào chỉ tiêu mưa.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Frame sáng nhất lô (114/255), gần như chạng vạng sớm. Nền có giàn thép, nhà gạch, ghế đá, cửa kính. Đường có phản chiếu như ướt. Xe buýt chồm lên vỉa hè phải. Người đi bộ rất rõ, ca dễ.
- Nhận xét nhãn: Bus (vis 0.98) và person #3 (49×153) sát. Chỉ 1 car box null. Ghế đá không thuộc lớp nào. Không thiếu nhãn.
- Cần cải thiện kịch bản: Hạ góc mặt trời hoặc phơi sáng để đồng đều với kịch bản. Dời xe buýt khỏi vỉa hè.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trong hầm, rất tối (51/255). Cột bê tông đứng giữa cắt xe buýt thành hai mảng. Người đi bộ đứng trước chân cột, gần như chìm hoàn toàn vào nền tối; phải tăng sáng khoảng 3 lần mới thấy rõ. Đây là ca khó do ánh sáng, không phải do bị che.
- Nhận xét nhãn: Bus vis 0.66: một box bao cả hai mảng là đúng quy ước phần nhìn thấy, mask chừa đúng cột. Person #3 (53×150, vis 1.00) đúng hình học vì không bị che, nhưng visibility không phản ánh độ khó do tối. Mắt người khó gán được nhãn này nên cần gắn cờ "low-light". 1 car box null.
- Cần cải thiện kịch bản: Không bỏ hẳn nhưng giới hạn tỉ lệ ca cực tối. Thêm đèn pha xe ego để người có đường viền, và lưu thêm chỉ số độ sáng/tương phản trong box.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ngã tư có vạch qua đường rõ, rất tối (40/255), sương mờ, nhìn giống đêm mưa nhất về ánh sáng nhưng vẫn không có hạt mưa. Người đi bộ đi ngay sau vạch, áo tối dần vào bánh xe. Một xe đỏ ló ra sau đầu xe buýt bên phải.
- Nhận xét nhãn: Car #6 (57×36, vis 0.46) đúng phần xe đỏ, nên giữ và đánh dấu occluded. Car #2 chỉ 7 pixel (3×3 px) phải lọc. Bus (vis 0.99), person #3 (33×117) đúng. 12 car và 1 person box null.
- Cần cải thiện kịch bản: Đây là mức ánh sáng nên có nhiều hơn. Thêm hạt mưa, đèn pha và đèn hậu. Đặt người đi đúng trên vạch qua đường ở một số frame.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới cầu sắt có hành lang đèn vàng kéo xa, đường ướt bóng tốt. Xe buýt chồm lên vỉa hè phải. Người đi bộ quay mặt sang trái, rõ. Phía xa bên trái gần như không nhận ra xe nào.
- Nhận xét nhãn: Bus (vis 0.99) và person #3 (48×146) sát. Car #4 chỉ 9×4 px (27 pixel) dù vis 1.00: vis cao không có nghĩa là dùng được, phải lọc theo kích thước. 1 car và 3 person box null.
- Cần cải thiện kịch bản: Lọc đồng thời theo visibility và kích thước (cạnh ≥ 20 px). Nếu muốn có xe xa để train thì đặt ở 30–50 m để đạt trên 20 px.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Tối nhất lô (31/255). Khối tường đen chiếm hơn 1/3 khung bên trái, che đuôi xe buýt. Người đi bộ đứng sát mép tường, gần như vô hình, chỉ có chút sáng dưới chân. Đường ẩm.
- Nhận xét nhãn: Bus vis 0.80, box cắt đúng tại mép tường. Person #3 (29×131) vis 1.00 theo mô phỏng nhưng mắt khó xác định viền. 6 car và 6 person box null.
- Cần cải thiện kịch bản: Gắn tag low-light hoặc lọc khỏi tập chính nếu mục tiêu là che khuất. Tránh vị trí camera bị tường lấp mất tầm nhìn.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Phố chung cư, sáng vừa. Người chính đi trước đầu xe buýt, che một phần đầu xe. Có thêm một người áo caro đứng xa trên vỉa hè phải, một trong hai frame có người thứ hai. Đường loáng nhẹ, không mưa.
- Nhận xét nhãn: Person #29 (40×92, vis 1.00) sát và đúng lớp. Person #3 (53×152), bus (vis 0.98) đúng. Có 22 car và 13 person box null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ frame. Cho người thứ hai di chuyển về phía lòng đường hoặc đứng khuất sau đầu xe buýt đúng như yêu cầu "người khuất sau xe buýt".

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Giao lộ có đèn vàng, tối vừa. Ảnh nhòe/loang sáng quanh mép xe và người (bloom, motion blur). Người đi bộ trước bánh sau, bán trong suốt với nền, chân lơ lửng so với bóng. Đường ẩm nhẹ.
- Nhận xét nhãn: Box person #3 (40×131) và bus (vis 0.98) khớp; viền mask người sắc hơn viền nhìn thấy trong ảnh nhòe. 8 car và 2 person box null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ vài frame nhòe làm ca khó nhưng ghi rõ cấu hình blur. Sửa độ cao nhân vật để chân chạm đường.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Cùng khu tường đá với ảnh 15, bên phải có đốm đèn cháy sáng. Đường khô đến ẩm nhẹ. Người đi bộ quay mặt sang phải trước thân xe, tương phản khá. Không thấy rõ xe nào khác.
- Nhận xét nhãn: Car #2 là dải 81×11 px dưới gầm (428 pixel, vis 0.09): phải lọc. Bus (vis 0.98), person #3 (38×117) đúng. 25 car và 9 person box null.
- Cần cải thiện kịch bản: Giảm số frame trùng địa điểm tường đá. Đổi vị trí xe con để ló ra ở đầu hoặc đuôi xe buýt thay vì chỉ lộ dưới gầm.

## Tổng kết cả lô

Số liệu lấy từ [objects.json](../labels_carla/objects.json) của 30 ảnh.

- 3 vấn đề lặp lại nhiều nhất:
  1. **Cảnh gần như một khuôn.** 30/30 frame có cùng một xe buýt CARLA nằm ngang giữa khung (box rộng 492–726 px) và cùng một người đi bộ chính (một mẫu nhân vật, một bộ đồ kaki, nhìn nghiêng, tư thế đi, cao 113–163 px). Chỉ nền, hướng đi và ánh sáng thay đổi. Một số địa điểm lặp lại (khu tường đá ở ảnh 13, 14, 15, 30).
  2. **Không đạt "mưa" và "mật độ".** Không ảnh nào thấy hạt mưa hay giọt nước trên kính; mặt đường chỉ ẩm hoặc loáng, vài ảnh gần như khô (5, 6, 10). Mật độ yêu cầu tối đa 40 xe, 20 người nhưng ô tô khác đủ lớn (cạnh ≥ 20 px) chỉ có 6 box ở 6 ảnh (4, 7, 13, 14, 21, 25). Người thứ hai chỉ có ở ảnh 16 và 28. Không frame nào có người ló ra hoặc khuất một phần sau xe buýt: mọi người đi bộ nhìn thấy được đều có visibility 1.00.
  3. **Đặt vật và nhãn thô chưa lọc.** Xe buýt giao với cây, cột hoặc chồm lên vỉa hè (2, 4, 5, 8, 20, 23, 26). Một số cảnh nằm trong hầm (8, 22, 24), không hợp với đêm mưa. Nhãn có rất nhiều đối tượng box null (bị che hoàn toàn) và các mảnh car vài pixel (5, 7, 8, 13, 21, 25, 26, 30). Nếu đưa thẳng vào train sẽ thành nhãn không có bằng chứng trên ảnh.
- Tình huống còn thiếu:
  - Người ló ra từ sau đầu hoặc đuôi xe buýt (lộ 20–70%), tức đúng tình huống nguy hiểm mà S-01 cần.
  - Trẻ em, người lớn tuổi, người cầm ô hoặc mặc áo mưa, nhóm nhiều người, người chạy, người đi chéo hoặc đi về phía camera.
  - Mưa to thật: hạt mưa, giọt trên ống kính, vũng nước, đèn pha và đèn hậu phản chiếu.
  - Xe buýt đỗ sát lề hoặc đang chuyển động, nhìn từ đuôi hoặc chéo; nhiều mẫu và màu xe buýt, xe khách.
  - Giao thông đông, xe ngược chiều rọi đèn pha, người ở xa 30–50 m (box cao 30–60 px).
  - Bối cảnh Việt Nam: ngõ hẹp, nhiều xe máy, biển hiệu, giờ tan tầm.
- Đề xuất kịch bản cho lần chạy sau:

| Tham số | Hiện tại | Đề xuất |
|---|---|---|
| Mưa `precipitation` | 42 | Chia 3 mức 50 / 70 / 90; bật hạt mưa và hiệu ứng trên camera |
| `precipitation_deposits`, `wetness` | không ghi trong bảng yêu cầu | 60–90, có vũng nước |
| Mặt trời | cố định −8° | Lấy mẫu −3° đến −20°, bật đèn đường và đèn pha ego; giới hạn tỉ lệ frame quá tối |
| Người chính | 1 mẫu, 1 tư thế | ≥ 8 blueprint (có trẻ em), tốc độ 0,8–3 m/s, đi hai hướng và đi chéo |
| Người khuất sau buýt | không thấy ở 30 ảnh | Bắt buộc ≥ 40% frame, visibility mục tiêu 0,2–0,7 |
| Xe buýt | 1 vị trí tương đối, quay ngang | Cự ly 8–25 m, yaw 0–90°, trên lòng đường, nhiều mẫu xe |
| Giao thông | 40 xe, 20 người rải toàn bản đồ | Spawn trong bán kính 50 m và trong frustum; đảm bảo ≥ 3 xe và ≥ 3 người nhìn thấy |
| Địa điểm | lặp, có hầm | Tối đa 2 frame mỗi waypoint, loại hầm, thử thêm Town10HD |
| Kiểm tra spawn | chưa có | Loại frame khi bounding box 3D của buýt giao với cây, cột, tường, vỉa hè |
| Hậu xử lý nhãn | xuất mọi actor | Bỏ box null; bỏ vật có cạnh < 20 px hoặc visibility < 0,1; đánh dấu `occluded` khi visibility < 0,9; gắn tag low-light theo độ sáng trong box |
