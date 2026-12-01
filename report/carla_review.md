# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

Ảnh CARLA: CARLA Simulator contributors, gồm Computer Vision Center (CVC), Universitat Autònoma de Barcelona; tài sản CARLA theo giấy phép CC BY. Chi tiết: [ATTRIBUTION.csv](../data/class_pack/ATTRIBUTION.csv), [CARLA.txt](../data/class_pack/LICENSES/CARLA.txt).

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Ngã tư đêm, khối nhà gạch đỏ tròn bên trái, đèn đường vàng làm mặt đường sáng xám. Bus nằm ngang giữa hai làn; một người áo nâu đi sang trái, ở khoảng giữa thân bus, rõ trước nền xe trắng. Đúng S-01 về bus chắn ngang và có người băng qua; sai ở chỗ không thấy vệt mưa, đường chỉ có vài mảng ẩm, không có xe con nào hiện ra.
- Nhận xét nhãn: bus #1 579×242, vis 0.99, box kéo sang phải để ôm gương chiếu hậu nên mép phải có khoảng trống nhưng vẫn đúng. person #3 42×128, vis 1.0, box và mask sát. 11 car và 3 person khác đều `null`; không có xe hay người nào thấy được mà thiếu nhãn. Giữ cả hai box.
- Cần cải thiện kịch bản: Mưa 42 → 80 và tăng độ ướt mặt đường để thấy vũng nước dưới đèn vàng. Dời xe con phía trước ra khỏi vùng bus che (lệch 4–5 m sang trái) vì 11 car đang có mà không car nào lộ ra.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đường cạnh tường đá cao bên phải, có dải phân cách bên trái. Bánh sau bus đè lên dải phân cách, tán cây che nửa trên đuôi xe. Người đi sang phải, đứng trùng bánh trước; phần đầu và tay mờ, nhìn xuyên nền như bóng ma. Có mảng phản chiếu đèn trên đường nhưng không thấy hạt mưa. Bus ngang đường đúng yêu cầu nhưng vị trí leo lề không tự nhiên. So với S-01: đạt bus ngang và người băng trước bus; chưa đạt mưa, không thấy xe con và bus đặt sai chỗ (trên dải phân cách).
- Nhận xét nhãn: bus #1 659×271, vis 0.94: box vẫn ôm cả phần sau tán cây, mask khoét phần lá; gốc cây lộ dưới gầm không bị tính là bus. person #3 48×145, vis 1.0 dù tương phản thấp (độ sáng người 55, nền 60), nên vis cao không có nghĩa là dễ thấy. Giữ cả hai. 29 car và 10 person khác đều `null`.
- Cần cải thiện kịch bản: Kiểm tra va chạm khi đặt bus để bánh không nằm trên dải phân cách; chọn điểm spawn cách gốc cây tối thiểu 3 m. Chờ thêm vài tick sau khi đặt người rồi mới chụp để giảm vệt mờ quanh đầu.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Giao lộ rộng có hai cột đèn và giàn cầu cạn ở xa. Người đi sang trái, thân dưới nhạt màu, vạch vàng của đường lộ qua ống chân nên trông bán trong suốt. Bus sạch, đèn đường đủ sáng, cảnh giống đêm khô hơn đêm mưa; không có xe khác. Đạt bus và người, chưa đạt mưa và xe con. So với S-01: đạt bus ngang và người băng; chưa đạt mưa và xe con, người lỗi render.
- Nhận xét nhãn: bus #1 569×240, vis 0.99; person #3 40×120, vis 0.999, mask là hình người đặc trong khi ảnh RGB bị mờ nên nhãn và ảnh không cùng chất lượng. Vẫn giữ person nhưng gắn cờ ảnh lỗi render. 5 car khác đều `null`. Đèn xanh thấy qua kính là đèn tín hiệu, không phải xe thiếu nhãn.
- Cần cải thiện kịch bản: Sửa lỗi người bán trong suốt trước (tăng số tick khởi động trước khi ghi ảnh, thử tắt khử răng cưa theo thời gian). Thêm xe chờ đèn ở giao lộ này: đảm bảo 2–3 car trong vùng nhìn.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đường cạnh tường đá, trời tối, một đèn đường phía sau. Thân cây và tán lá bên trái che đuôi bus. Người tối, đang ở trên dải phân cách chứ chưa xuống lòng đường, đầu chìm vào mảng chữ CARLA. Bên phải có xe con đỏ bật đèn. Đây là một trong số ít ảnh có xe khác đúng như S-01.
- Nhận xét nhãn: bus #1 533×230, vis 0.93, box bắt đầu ở mép phần thấy được cạnh thân cây. person #3 44×123, vis 1.0 nhưng độ sáng chỉ 25 so với nền 42, nên đánh dấu ca khó. car #16 129×39, vis 1.0, box sát, giữ. 23 car và 11 person còn lại `null`.
- Cần cải thiện kịch bản: Giữ ảnh làm ca khó tương phản thấp. Thêm frame cùng cảnh khi người đã bước qua mép vỉa 1–2 m, và dời bus ra khỏi dải phân cách (bánh sau đang nằm trên đó).

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Cạnh quảng trường lát gạch có chậu hoa, bus lớn nhất lô theo chiều cao và gần chạm mép trái ảnh. Bánh trước bus ở mép vỉa hè bên phải. Người đi sang phải, rõ. Có quầng đỏ mờ dưới gầm do xe phía sau. Không thấy mưa rơi, đường chỉ loang nhẹ. So với S-01: đạt bus ngang và người băng; xe con có nhưng gần như bị bus che hết, chưa đạt mưa.
- Nhận xét nhãn: bus #1 713×316 (x từ 20), vis 0.99, box chưa bị cắt khung. person #3 46×156, vis 0.999, sát. car #4 77×5 px, 55 pixel, vis 0.012, chỉ là khe xe lộ dưới gầm: nên lọc. Khối đỏ cạnh đầu bus trông như đồ vật nền, không đủ căn cứ coi là xe thiếu nhãn. 2 car và 7 person khác `null`.
- Cần cải thiện kịch bản: Lùi bus xa hơn (10–12 → 14–18 m) cho cảnh này để thấy thêm hai bên. Cho xe #4 nhích sang bên để lộ tối thiểu 30%, hoặc áp ngưỡng vis < 0.1 thì không ghi nhãn.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khúc cua có vạch đứt cong, tường rào bên trái và nhà mái đỏ bên phải. Trời tối đều, mặt đường nâu gần như khô. Người đi sang phải ở gần cửa trước bus, có bóng đổ. Không có xe nào khác. Bus xoay ngang giữa khúc cua trông như mất lái. So với S-01: đạt bus ngang và người băng; chưa đạt mưa, mặt đường ướt và xe con.
- Nhận xét nhãn: bus #1 628×255, vis 0.985, gồm cả gương phải. person #3 44×138, vis 1.0, tương phản tốt (50 so với 102). 8 car và 2 person còn lại `null`. Không phát hiện vật thiếu nhãn. Giữ hai box.
- Cần cải thiện kịch bản: Khúc cua hợp với bus đang rẽ hơn là đỗ ngang: xoay bus theo hướng tiếp tuyến làn và cho người ló ra từ đầu xe. Tăng độ ướt mặt đường vì ảnh này gần như không có phản chiếu.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đường cạnh khối nhà gạch đỏ, vỉa hè rộng bên trái, có đèn tín hiệu đỏ. Xe con xanh đậm ở mép trái, thêm một xe lộ dưới gầm bus và vệt đèn hậu đỏ phản chiếu trên đường. Người đi sang phải, rõ. Một trong các ảnh sát S-01 nhất về xe cộ nhưng vẫn không thấy mưa rơi.
- Nhận xét nhãn: bus #1 554×228, vis 0.99. person #3 38×119, vis 1.0. car #12 207×71, vis 0.94, chạm mép trái (x=0): giữ và ghi là bị cắt khung vì vis không cho biết điều đó. car #7 82×18, vis 0.18, chỉ thấy phần dưới qua gầm: nên lọc hoặc chuyển sang vùng bỏ qua. 8 car và 2 person khác `null`.
- Cần cải thiện kịch bản: Dùng cảnh này làm mẫu cho mật độ xe. Dịch car #7 sang trái khoảng 2 m để vis đạt 0.4–0.5, tạo ca xe bị bus che một phần thật sự hữu ích.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Trong hầm: cột bê tông lớn bên trái, tường gạch trắng cháy sáng bên phải. Người đi sang phải cạnh bánh sau, thân trùng mảng tối. Ánh đèn đỏ của xe phía sau hắt lên cột. Đường có mảng phản chiếu và vệt xanh. Vì có trần nên không thể hiện được trời mưa, trái mục đích đêm mưa ngoài trời. So với S-01: đạt người băng và bus ngang; không đạt bối cảnh mưa vì ở trong hầm, xe con phía trước chỉ lộ 3%.
- Nhận xét nhãn: bus #1 606×260, vis 0.99. person #3 49×138, vis 1.0, tương phản thấp (41 so với 51). car #2 38×9 px, vis 0.03: mảnh nhỏ cạnh bánh, không nhận ra là xe, nên lọc. Ánh đỏ trên cột là ánh sáng, không cần nhãn. 13 car và 5 person khác `null`.
- Cần cải thiện kịch bản: Loại điểm spawn trong hầm khỏi kịch bản mưa, hoặc tách thành kịch bản hầm riêng. Nếu giữ, cho car #2 đứng lệch trái khỏi bus để thấy ít nhất nửa xe.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Khu nhà trắng có cục nóng điều hòa, tường sáng gắt bên phải. Bus chéo nhẹ, bánh trước sát mép vỉa. Người đi sang phải, đứng trên vạch trắng, bàn chân hơi mờ. Đường rộng trống, có mảng ướt phía trái. Không có xe con nào. So với S-01: đạt bus và người; chưa đạt mưa và xe khác, mật độ thấp (2 car trong danh sách).
- Nhận xét nhãn: bus #1 614×275, vis 0.99. person #3 43×133, vis 1.0, box sát cả tay vung ra trước. 2 car và 4 person khác `null`. Không thấy vật thiếu nhãn. Giữ hai box.
- Cần cải thiện kịch bản: Cảnh chỉ có 2 car trong danh sách: tăng số xe chạy tự do ở khu này lên 10–15 và cho 1 xe ngược chiều bật đèn pha. Giảm độ sáng đèn chiếu vào tường trắng bên phải.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khu nhà ở có bãi cỏ, đảo giao thông cong bên trái; bus vắt qua mép cỏ, bánh trước ở trên nền cỏ. Người đi sang trái ngay cạnh bánh sau, đầu chìm vào mảng đen của logo. Trời tối, đường có vệt sẫm nhưng không phản chiếu mạnh. Không có xe con. So với S-01: đạt người băng; bus ngang nhưng lấn lên cỏ, chưa đạt mưa và xe con.
- Nhận xét nhãn: bus #1 604×255, vis 0.98. person #3 45×129, vis 1.0 nhưng người 36 so với nền 64, vùng đầu khó tách khỏi bus. Mask vẫn phân đúng hai vật. 1 car và 2 person khác `null`. Giữ hai box, gắn cờ khó.
- Cần cải thiện kịch bản: Dời bus khỏi bãi cỏ về giữa làn. Đổi trang phục hoặc loại người (áo sáng, áo mưa, ô) vì áo nâu trùng vùng tối. Thêm xe đỗ trước nhà.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường ngoại ô, tường gạch và cây lá vàng bên phải, hai cột đèn. Người đi sang trái ở giữa hai bánh, đầu hơi nhạt màu. Bus hơi chéo, đường có vài mảng phản chiếu mờ. Cảnh trống, trái với mục tiêu có xe chạy tự do. So với S-01: đạt bus và người băng; chưa đạt mưa và mật độ (1 car, không có người phụ).
- Nhận xét nhãn: bus #1 544×239, vis 0.99. person #3 38×115, vis 1.0, tương phản tốt (47 so với 108). Danh sách chỉ có 3 đối tượng, 1 car `null`. Không có vật thiếu nhãn. Giữ hai box.
- Cần cải thiện kịch bản: Chỉ có 1 car và không có người phụ: đặt mức tối thiểu cho mỗi frame (ít nhất 5 car, 3 person trong phạm vi 40 m) thay vì chỉ giới hạn tối đa 40/20.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Phố chung cư có cửa cuốn bên phải; bus gần và nghiêng phối cảnh mạnh, đuôi xe to ở bên trái. Người đi sang trái, trùng bánh sau, đầu trùng logo. Đường xám sáng, ẩm nhẹ. Không có xe con nào lộ dù danh sách có nhiều. So với S-01: đạt bus ngang và người băng; chưa đạt mưa, mật độ chỉ có trên danh sách (21 car, thấy 0).
- Nhận xét nhãn: bus #1 680×302, vis 0.98, box sát. person #3 52×146, vis 1.0; độ sáng người 55 gần bằng nền 60 nên dễ lẫn với bánh xe. 21 car và 13 person khác đều `null`. Giữ hai box, không thiếu nhãn.
- Cần cải thiện kịch bản: Có 21 car mà thấy 0: đổi hướng bus từ ngang 90° sang chéo 20–45° hoặc lùi xa để hở hai bên. Dời vị trí người ra khỏi bánh sau khoảng 1 m ở các frame kế tiếp.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Tường đá cao bên phải có đốm đèn pha trắng cháy sáng, bus sát tường. Người đi sang trái, tối, đứng giữa hai vạch trắng. Bên trái có xe bật đèn thò ra sau đuôi bus và ánh đỏ dưới gầm. Có sương quanh đèn, đường phản chiếu nhẹ. Khớp S-01 khá tốt.
- Nhận xét nhãn: bus #1 533×216, vis 0.99, thấp nhất lô theo chiều cao box. person #3 36×113, vis 1.0 (33 so với nền 58). car #17 23×29, vis 0.27: ca ranh giới, vừa qua mức 20 px, nên giữ và đánh dấu bị che nhiều. car #2 80×6, vis 0.03: nên lọc. 13 car và 11 person khác `null`.
- Cần cải thiện kịch bản: Giữ bối cảnh, dịch car #17 sang trái để vis đạt 0.5. Cho bus cách tường tối thiểu 1 m (bánh trước đang ở mép vỉa) và giảm cường độ đốm đèn trên tường.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đường cạnh tường đá, cột đèn trái, xe con đỏ rõ ở mép phải. Người đi sang trái, hai bàn chân tách khỏi bóng đổ nên trông như lơ lửng. Đường xám tối, không có vũng nước. Có xe con và bus đúng yêu cầu, mưa chưa đạt. So với S-01: đạt bus, người băng và có một xe con; chưa đạt mưa, chân người chưa chạm đất.
- Nhận xét nhãn: bus #1 615×263, vis 0.99. person #3 48×140, vis 1.0, đáy box ở mũi giày chứ không ở bóng: đúng. car #14 181×59, vis 0.97 và chạm mép phải (x=960): giữ, ghi là bị cắt khung. 20 car và 10 person khác `null`.
- Cần cải thiện kịch bản: Hạ người xuống mặt đường (chỉnh cao độ theo nền rồi chờ vật lý ổn định). Giữ xe đỏ nhưng lệch vào trong 1–2 m để có đủ thân xe.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Dải phân cách rộng bên trái, tường đá bên phải. Bánh sau bus lún một phần vào dải phân cách, đáy lốp phẳng. Người đi sang trái, ngay bánh trước gần đầu bus. Đường tối, loang nhẹ. Danh sách đối tượng đông nhất lô nhưng mắt chỉ thấy một bus và một người. So với S-01: đạt bus và người; chưa đạt mưa, mật độ 30 car nhưng thấy 0, bus lún vào dải phân cách.
- Nhận xét nhãn: bus #1 564×230, vis 0.98. person #3 38×122, vis 0.999 (41 so với nền 55), box sát. Trong 43 đối tượng có 41 cái vis 0: 30 car và 11 person khác `null`. Không thấy vật thiếu nhãn. Giữ hai box.
- Cần cải thiện kịch bản: Ví dụ rõ nhất về mật độ chỉ có trên danh sách: phải đo theo số đối tượng có vis > 0.25 thay vì số đã sinh. Yêu cầu ít nhất 3 car đạt mức đó. Sửa vị trí bánh sau.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Phố có hàng rào cây, ghế đá, thùng rác bên phải, ánh sáng mạnh. Người chính đi sang phải trước bánh trước; một người áo xanh lá đứng trên vỉa hè, không mặc đồ đi mưa. Đường gần như khô. Người thứ hai thấy toàn thân chứ không khuất sau bus như kịch bản nói. So với S-01: đạt bus, người băng và có người thứ hai; chưa đạt mưa, người thứ hai không khuất sau bus, không thấy xe con.
- Nhận xét nhãn: bus #1 629×271, vis 0.98. person #3 48×145, vis 0.999. person #7 53×187, vis 1.0, rõ và sát; box cao hơn vì đứng gần máy ảnh. Box #7 chồng lên vùng gương trong box bus nhưng mask không lẫn. Giữ cả ba. 2 car và 2 person khác `null`.
- Cần cải thiện kịch bản: Đây là 1 trong 2 ảnh có hơn một người: dời người #7 ra sau đầu bus để vis khoảng 0.3–0.6 đúng ý kịch bản. Cho mang ô hoặc áo mưa, giảm đèn để giống đêm.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường rộng cạnh tường gạch, cầu cạn mờ bên trái. Bus chéo rõ, đuôi gần máy ảnh. Người đi sang trái, gần đuôi bus, bàn chân sau hơi mờ. Đường bên trái tối và ướt hơn bên phải. Không có xe nào khác. So với S-01: đạt người băng; bus chéo hơn mức gần như ngang đường, chưa đạt mưa và xe con.
- Nhận xét nhãn: bus #1 656×298, vis 0.98, góc chéo làm box có nhiều nền ở góc trên phải (mask chiếm 75% box). person #3 53×148, vis 1.0. Danh sách chỉ 3 đối tượng, 1 car `null`. Giữ hai box, không thiếu nhãn.
- Cần cải thiện kịch bản: Góc bus ở đây tự nhiên hơn, nên mở rộng dải góc quay. Bổ sung xe: cảnh chỉ có 1 car và bị che hết. Thêm frame người đi vượt qua đuôi bus và lộ dần.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường có hàng rào trắng và cây bên phải, vỉa hè thấp bên trái, mũi tên rẽ trên mặt đường. Bus rộng nhất lô, bánh sau ở mép vỉa. Người đi sang trái, rất rõ, phía trước có mảng đường phản chiếu đèn. Không thấy hạt mưa, không có xe. So với S-01: đạt bus ngang và người băng rõ; chưa đạt mưa, không thấy xe con dù danh sách có 14.
- Nhận xét nhãn: bus #1 726×292, vis 0.99, gần 76% bề ngang ảnh. person #3 52×163, vis 1.0, cao nhất trong các box người chính, tương phản mạnh nhất lô (52 so với 134). 14 car và 12 person khác `null`. Giữ hai box.
- Cần cải thiện kịch bản: Người ở đây quá dễ: giữ một ít, thêm biến thể bị bus che nửa người. Dời bus khỏi mép vỉa và tăng khoảng cách để lộ một phần trong 14 car.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Giao lộ có đèn đỏ hai bên, dãy nhà gạch sáng đèn. Bus đứng ngay vạch ngang, người đi sang trái, dáng khép chân nên rất hẹp. Đường có vài mảng sáng, sương mỏng. Cảnh giao lộ tốt nhưng không có xe nào chờ đèn. So với S-01: đạt bus ngang và người băng; chưa đạt mưa, không có xe chờ đèn ở giao lộ.
- Nhận xét nhãn: bus #1 582×237, vis 0.99. person #3 27×126, vis 1.0, box sát (mask chiếm 68% box vì dáng đứng khép). Đèn xanh nhìn qua kính bus là đèn tín hiệu, không gán. 4 car khác `null`. Giữ hai box.
- Cần cải thiện kịch bản: Đặt 3–5 xe chờ đèn ở hai làn, trong vùng không bị bus che. Cho người băng đúng chỗ vạch ngang của giao lộ này, vào pha đèn phù hợp.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới giàn cầu cạn bằng thép, trụ bê tông và tường gạch bên phải. Người đi sang trái, gần bánh trước. Mặt đường xám có vài mảng ướt. Giàn cầu che trời nên khó thể hiện mưa. Bus ngang, hơi chéo. Không có xe khác. So với S-01: đạt bus và người; chưa đạt mưa vì ở dưới giàn cầu, không thấy xe con.
- Nhận xét nhãn: bus #1 594×258, vis 0.99; trụ ở sau đầu xe không bị tính vào mask. person #3 41×128, vis 1.0. 9 car và 5 person khác `null`. Không có vật thiếu nhãn. Giữ hai box.
- Cần cải thiện kịch bản: Chuyển điểm spawn ra khỏi gầm cầu khoảng 20 m cho ca mưa. Ảnh này gần trùng bối cảnh với ảnh 26, nên giới hạn mỗi địa điểm một ảnh.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Giao lộ gần cầu cạn, có đèn đỏ. Xe con xanh đậm bật đèn pha thò ra ở đuôi bus bên trái, đèn rọi sáng mặt đường. Người đi sang phải, rõ, ở bên trái khung. Có mảng đường sẫm bên phải. Bus, người và xe con đều có mặt: gần đúng S-01.
- Nhận xét nhãn: bus #1 687×271, vis 0.985. person #3 54×154, vis 1.0. car #4 129×77, vis 0.58: box chỉ ôm phần lộ ra, đúng định nghĩa, nên giữ và đánh dấu bị che. car #2 6×2 px, 9 pixel, vis 0.001: nhiễu, lọc. 1 car khác `null`.
- Cần cải thiện kịch bản: Dùng làm mẫu cho xe bị che một phần. Thêm chuỗi frame xe #4 tiến dần (vis 0.2 → 0.8) trong khi người đang băng để tạo xung đột thật.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm, cột bê tông lớn che đuôi bus, tường gạch trắng bên phải sáng gắt, nửa trái rất tối. Người đi sang phải, lưng gần như đen, trước thân bus trắng nên vẫn thấy. Đường gần như khô. Sai bối cảnh mưa ngoài trời. So với S-01: đạt bus ngang và người băng; không đạt thời tiết vì ở trong hầm, không thấy xe con.
- Nhận xét nhãn: bus #1 552×249, vis 0.86: box bắt đầu ở mép cột, chỉ ôm phần thấy, sát. person #3 44×137, vis 1.0 (35 so với nền 95). 14 car và 5 person khác `null`; chấm đỏ cạnh bánh sau chỉ là ánh sáng. Giữ cả hai.
- Cần cải thiện kịch bản: Bỏ điểm spawn trong hầm khỏi S-01 hoặc ghi là kịch bản hầm với mưa 0. Kiểm tra bus có cắt vào cột không, dời cách cột 2 m.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Cạnh cầu cạn, nhà gạch đỏ cửa kính xanh, có ghế và hàng cây. Sáng nhất lô nên không giống chập tối. Bánh trước bus lún vào vỉa hè, đáy lốp bị cắt phẳng. Người đi sang phải, rất rõ. Có mảng nước bên trái. So với S-01: đạt bus và người băng; chưa đạt ánh sáng chập tối (quá sáng), mưa và xe con, bus lún vào vỉa hè.
- Nhận xét nhãn: bus #1 683×282, vis 0.98; phần bánh lún vào vỉa không có trong mask, đúng theo phần thấy. person #3 49×153, vis 1.0, tương phản cao (68 so với 130). Danh sách chỉ 3 đối tượng, 1 car `null`. Giữ hai box.
- Cần cải thiện kịch bản: Giảm đèn cảnh cho khớp mặt trời −8°. Đặt lại bus trên làn. Cảnh có 1 car và không có người phụ nên cần mật độ tối thiểu.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trong hầm rất tối, cột bê tông chắn giữa bus. Người đứng trước mặt cột, cùng tông tối nên mắt gần như không thấy. Phần phải sau cột có ánh sáng hầm. Bus sát cột, có thể đang cắt vào cột. Không có mưa, không có xe khác. Lệch S-01 nhiều nhất.
- Nhận xét nhãn: bus #1 628×274, vis 0.66: một box trùm cả hai mảnh hai bên cột (mask chỉ 52% box), đúng định nghĩa nhưng lẫn nhiều nền. person #3 53×150, vis 1.0 trong khi độ sáng 5 so với nền 14: người không bị che, chỉ bị chìm tối. 1 car khác `null`. Giữ bus; person tách thành ca cực khó hoặc loại khỏi tập huấn luyện thường.
- Cần cải thiện kịch bản: Thêm kiểm tra độ sáng: gắn cờ khi độ sáng trung bình của người < 15 (thang 0–255). Bỏ vị trí cạnh cột, hoặc bật đèn pha xe ego chiếu vào người.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Giao lộ có vạch qua đường ở tiền cảnh, trời tối thật, đèn yếu. Người đứng sau vạch, gần bánh trước, áo chìm vào bus. Xe đỏ bật đèn bên phải và ánh đỏ phản chiếu bên trái. Không khí đêm ẩm khớp S-01 hơn đa số ảnh, dù hạt mưa vẫn không rõ.
- Nhận xét nhãn: bus #1 547×248, vis 0.99. person #3 33×117, vis 1.0 nhưng sáng 10 so với nền 39: ca khó, giữ. car #6 57×36, vis 0.46: giữ, đánh dấu bị che. car #2 3×3 px, 7 pixel, vis 0.002: lọc. 12 car và 1 person khác `null`.
- Cần cải thiện kịch bản: Cho người đi đúng trên vạch qua đường này. Giữ mức tối nhưng bật đèn pha ego để có phản chiếu trên đường ướt; tăng mưa lên 80.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới giàn cầu thép, mặt đường loang ướt, trụ cầu bên trái nhìn sâu. Người đi sang trái cạnh bánh sau. Gần giống ảnh 20. Có một chấm đỏ là xe ở rất xa bên trái. Đường ướt thấy được nhưng không có mưa rơi. So với S-01: đạt bus, người băng và mặt đường ướt; chưa đạt mưa rơi, xe con chỉ còn 9×4 px.
- Nhận xét nhãn: bus #1 654×279, vis 0.99. person #3 48×146, vis 1.0. car #4 9×4 px (27 pixel) nhưng vis 1.0: phải lọc theo kích thước, lọc theo visibility sẽ lọt. 1 car và 3 person khác `null`. Giữ bus và person.
- Cần cải thiện kịch bản: Áp ngưỡng 20×20 px trước ngưỡng vis. Cho xe #4 chạy lại gần còn 20–30 m để thành mẫu dùng được. Không chọn lại địa điểm của ảnh 20.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Ảnh tối nhất lô. Tường lớn bên trái cắt ngang đuôi bus, bus trông như chui ra từ tường. Người sát tường, trước bánh sau, gần như đen, chỉ lộ nhờ mảng phản chiếu dưới chân. Có vệt ướt thật trên đường. Không thấy xe khác. So với S-01: đạt trời tối và mặt đường ướt; người băng gần như không thấy được, bus cắt vào tường, không thấy xe con.
- Nhận xét nhãn: bus #1 492×243, vis 0.80, mép trái box trùng mép tường. person #3 29×131, vis 1.0 nhưng sáng 7 so với nền 22: nhãn đúng hình nhưng mắt khó xác nhận; giữ làm ca khó, tách riêng khi đánh giá. 6 car và 6 person khác `null`.
- Cần cải thiện kịch bản: Dời bus cách tường 2–3 m để không cắt nhau. Bật đèn pha xe ego hoặc tăng đèn đường ở điểm này; chỉ giữ khoảng 5–10% ảnh tối cỡ này.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Phố nhà cao tầng, bus ngang. Người chính ở sát đầu bus, đi sang phải và gần ra khỏi thân xe, gần ý "bước ra trước bus" nhất. Một người áo kẻ đứng xa ở mép phải. Quầy vàng bên trái là đồ vật nền. Không thấy mưa rõ. So với S-01: đạt bus và người băng gần đầu bus, có người phụ; chưa đạt mưa, người phụ không khuất sau bus, 22 car nhưng thấy 0.
- Nhận xét nhãn: bus #1 670×274, vis 0.98. person #3 53×152, vis 1.0. person #29 40×92, vis 0.999, sát mép phải nhưng không bị cắt (x kết thúc 944): giữ. Quầy vàng không phải xe nên không thiếu nhãn. 22 car và 13 person khác `null`.
- Cần cải thiện kịch bản: Lấy chuỗi quanh frame này: người từ khuất sau đầu bus (vis 0.1) đến lộ hết. Dời người #29 lại gần mép bus để có nhóm hai người. Có 22 car mà thấy 0, cần để hở làn bên trái.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Giao lộ có đèn đỏ và đèn vàng, đảo giao thông. Người đi sang phải trước bánh sau, thân bán trong suốt, thấy được bánh xe phía sau. Mặt đường có vết ẩm và mảng phản chiếu; có ánh đỏ dưới đuôi bus. Không thấy xe nào dù có ánh đèn. So với S-01: đạt bus ngang và người băng; chưa đạt mưa và xe con, người lỗi render.
- Nhận xét nhãn: bus #1 598×245, vis 0.98. person #3 40×131, vis 1.0, mask đặc trong khi RGB trong suốt, cần gắn cờ lỗi render. Ánh đỏ dưới gầm không lộ thân xe nên không có nhãn là hợp lý. 8 car và 2 person khác `null`. Giữ bus, person giữ có cờ.
- Cần cải thiện kịch bản: Sửa lỗi trong suốt rồi chụp lại cảnh này. Đưa xe có đèn hậu đỏ ra khỏi sau bus (lệch trái khoảng 3 m) để nguồn sáng và nhãn đi cùng nhau.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tường đá bên phải có đốm đèn trắng, cùng kiểu bối cảnh ảnh 13. Bus trông xa hơn phần lớn lô. Người đi sang phải, rõ, gần vạch trắng. Bánh trước ở mép vỉa. Dưới đuôi bus lộ bánh xe con và vệt đỏ. Đường xám sáng, ít ướt. So với S-01: đạt bus ngang và người băng; chưa đạt mưa, xe con phía trước chỉ lộ 9%.
- Nhận xét nhãn: bus #1 539×226, vis 0.985. person #3 38×117, vis 1.0 (38 so với nền 68). car #2 81×11, vis 0.09: chỉ thấy phần bánh và gầm, nên lọc hoặc chuyển vùng bỏ qua. 25 car và 9 person khác `null`. Không thấy thiếu nhãn.
- Cần cải thiện kịch bản: Hạn chế lặp với ảnh 13: giãn khoảng cách các điểm spawn ít nhất 80 m. Cho car #2 tiến ra 2–3 m để vis 0.3–0.5; giảm đốm đèn trên tường.

## Tổng kết cả lô

Số liệu tính từ `labels_carla/objects.json` của 30 ảnh. "Thấy được" là có box; "dùng được" là vis ≥ 0.25 và box từ 20×20 px.

| Lớp | Có trong danh sách | Thấy được | Dùng được |
|---|---:|---:|---:|
| bus | 30 | 30 | 30 |
| car | 322 | 14 | 6 |
| person (tất cả) | 181 | 32 | 32 |
| – người chính #3 | 30 | 30 | 30 |
| – người khác | 151 | 2 | 2 |

- 3 vấn đề lặp lại nhiều nhất:
  1. **Cảnh rập khuôn, thiếu đúng ca cần học (30/30 ảnh).** Ảnh nào cũng là một mẫu bus Rosa trắng nằm gần ngang, đầu quay phải, và cùng một người áo nâu đi ngang giữa máy ảnh và thân bus. Người chính luôn có vis ≥ 0.999, tức là bus chưa che người lần nào, trong khi mục đích S-01 là xe buýt chắn tầm nhìn. Người phụ chỉ thấy ở ảnh 16 và 28, cả hai đứng lộ hoàn toàn trên vỉa hè. Nền cũng lặp: ảnh 20 và 26 dưới cùng kiểu giàn cầu, ảnh 13 và 30 cạnh cùng kiểu tường đá.
  2. **Mật độ chỉ có trên danh sách.** 322 car nhưng chỉ 14 car có box ở 10 ảnh, và 6 car dùng được (ảnh 4, 7, 13, 14, 21, 25). Xe con phía trước (#2) lộ ở 5/30 ảnh, lần nào cũng dưới 10%. 8/14 box car nên lọc: 7 box vis < 0.2 dưới gầm hoặc sát bánh bus (ảnh 5, 7, 8, 13, 21, 25, 30) và 1 box 9×4 px vis 1.0 ở ảnh 26. Nguyên nhân chính là bus nằm ngang che gần hết vùng nhìn phía sau. Giá trị "tối đa 40/20" không bảo đảm mức tối thiểu: ảnh 11 và 17 chỉ có 1 car, 7 ảnh không có người phụ nào.
  3. **Thời tiết và vị trí đặt vật chưa đạt.** Không ảnh nào thấy rõ vệt mưa dù yêu cầu mưa 42; mặt đường chỉ loang từng mảng. 5 ảnh nằm trong hầm hoặc dưới cầu (8, 20, 22, 24, 26) nên không thể hiện được mưa. Bánh bus nằm trên dải phân cách, vỉa hè hoặc cỏ ở ảnh 2, 4, 10, 15, 23. Có lỗi render ở người: bán trong suốt (3, 29), mờ (2), chân rời khỏi bóng (14). Ảnh 24, 25, 27 có người vis 1.0 nhưng độ sáng chỉ 5–10/255, nên visibility không phản ánh được độ dễ thấy.

  Điểm đạt: cả 30 ảnh có bus và người băng qua, phần lớn ra cảnh đêm (trừ vài ảnh quá sáng như 23), box/mask/lớp khớp nhau từng pixel ở mọi ảnh. Không phát hiện vật thấy rõ mà thiếu nhãn.

- Tình huống còn thiếu:
  - Người bị bus che một phần (vis 0.1–0.75) và chuỗi ló ra từ đầu hoặc đuôi xe; hiện có 0 ảnh.
  - Trẻ em, người già, nhóm 2–4 người, người mang ô hoặc áo mưa, người dắt xe hoặc đi xe hai bánh.
  - Bus đỗ sát lề, đang vào trạm, đang rẽ; bus mẫu khác và màu khác; bus quay đầu sang trái.
  - Xe con ngược chiều bật đèn pha gây chói, xe bám sau bus, xe chờ đèn.
  - Mưa lớn có vệt mưa và vũng nước; sương dày; ban ngày, hoàng hôn, ngược sáng.
  - Khoảng cách xa 20–40 m: người chính hiện đều cao 113–163 px nên chưa có mẫu nhỏ.
  - Bối cảnh Việt Nam: ngõ hẹp, nhiều xe máy, hàng quán sát đường. Phần ảnh AI (G1–G5) bù một phần nhóm này.
  - Ảnh âm: có bus nhưng không có người băng, để mô hình không học luật "thấy bus là có người".

- Đề xuất kịch bản cho lần chạy sau:

| Tham số | Lần này | Lần sau | Lý do |
|---|---|---|---|
| Mưa | 42 | 70–100, chia 3 mức; thêm nước đọng 60–90 và độ ướt 80–100 | Không ảnh nào thấy vệt mưa |
| Sương | 12 | 10 / 30 / 60 | Có thêm ca tầm nhìn kém |
| Mặt trời | −8° cố định | −8° 60%, 0–5° 20%, ban ngày 20% | Đa dạng ánh sáng |
| Đèn pha xe ego | Không ghi trong kịch bản | Bật ở ảnh đêm | Ảnh 24, 25, 27 người sáng 5–10/255 |
| Góc bus so với làn | Gần như 90° | 0–20° 50%, 20–60° 30%, 60–90° 20% | Bus che hết nền, vị trí không tự nhiên |
| Khoảng cách bus | 10–12 m | 8–30 m, chia đều theo bậc | Vật chỉ có một cỡ |
| Mẫu bus | 1 (Rosa) | Mọi mẫu bus có sẵn, đổi màu và hướng | Tránh học theo một mẫu |
| Người băng | 1 mẫu, vis ≥ 0.999 | ≥ 8 mẫu gồm trẻ em; mỗi sự kiện 5 frame vis 0 → 0.25 → 0.5 → 0.75 → 1 | Đúng mục đích bị che khuất |
| Mật độ | Tối đa 40 xe, 20 người | Thêm mức tối thiểu đo trên ảnh: ≥ 3 car và ≥ 2 person phụ có vis ≥ 0.25 ở 70% frame | 322 car nhưng 6 dùng được |
| Vị trí spawn | Có hầm, gầm cầu, vỉa hè | Loại điểm có mái che; kiểm tra va chạm; bánh phải ở trên lòng đường | 5 ảnh không thể có mưa; bus leo lề |
| Bản đồ, seed | Town03, 1729 | ≥ 3 bản đồ, ≥ 5 seed; điểm chụp cách nhau ≥ 80 m | Nền lặp |
| Ổn định trước khi ghi | Không rõ | Chờ thêm 20–30 tick sau khi đặt vật, thử tắt khử răng cưa theo thời gian | Người trong suốt, lơ lửng (nguyên nhân cần kiểm chứng) |
| Lọc nhãn | Giữ mọi box | Bỏ nếu cạnh < 20 px, rồi bỏ nếu vis < 0.1; rà tay vis 0.1–0.3; gắn cờ khi độ sáng người < 15 | 8/14 box car là nhiễu hoặc không nhận ra được |
| Ảnh âm | 0 | 10–15% | Giảm báo nhầm |

Nghiệm thu lô sau: ≥ 30% người băng có vis trong 0.1–0.75; ≥ 80% frame ngoài trời thấy được mưa khi xem tay; 0 ảnh bus lún hoặc cắt vào vật; không địa điểm nào chiếm quá 5% số ảnh. Các giá trị đề xuất là điểm khởi đầu, cần chạy thử 10–20 frame rồi chỉnh.
