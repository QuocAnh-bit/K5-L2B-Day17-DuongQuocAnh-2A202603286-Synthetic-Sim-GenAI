# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Ánh sáng chập tối đúng góc mặt trời −8°, mặt đường có độ bóng ẩm nhưng hoàn toàn không thấy hạt mưa rơi hay vũng nước rõ rệt dù kịch bản đặt Mưa 42. Xe buýt Mitsubishi Fuso Rosa đặt chắn vuông góc ngang toàn bộ làn đường, chỉ thấy 1 xe buýt và 1 người đi bộ mặc đồ nâu đi phía trước thân xe; không có xe khác trong khung hình (thấp hơn nhiều so với yêu cầu tối đa 40 xe, 20 người của S-01) và không có tình huống người khuất sau xe buýt.
- Nhận xét nhãn: Box và mask của `bus #1` (579×242 px, vis=0.986) và `person #3` (42×128 px, vis=1.000) ôm rất sát đường viền vật thể, kể cả gương chiếu hậu xe buýt. Không có vật thể nào thấy rõ mà bị thiếu nhãn; 14 actor ẩn (`visibility=0`) nằm ngoài tầm nhìn hoặc sau xe buýt không vẽ box là hợp lý.
- Cần cải thiện kịch bản: Xoay góc xe buýt song song hoặc chéo 15–30° theo làn đường thay vì chắn vuông góc 90°; thêm hiệu ứng hạt mưa rơi/vệt nước trên kính và sinh thêm 2–3 phương tiện lưu thông ở làn đối diện.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Cảnh đường hẹp sát tường đá bên phải, ánh đèn đường chiếu sáng khá gắt phía sau nhưng không thấy mưa rơi. Lỗi vật lý nghiêm trọng: phần đuôi xe buýt đâm xuyên qua thân và tán cây trên vỉa hè bên trái, còn đầu xe gần như ép sát tường đá, hoàn toàn phi thực tế so với kịch bản S-01. Người đi bộ đứng gần bánh trước bên phải, mật độ giao thông trống rỗng (chỉ 1 xe buýt, 1 người).
- Nhận xét nhãn: `bus #1` (659×271 px, vis=0.938) bị tán và thân cây che một phần ở góc trên bên trái nhưng box vẫn bao trọn thân xe và mask khoét chính xác phần cây che; `person #3` (48×145 px, vis=1.000) ôm sát, rõ nét. Tuy nhiên vì bản thân cảnh bị lỗi xuyên vật thể (clipping) nên ảnh này không nên giữ nguyên cho tập huấn luyện chuẩn.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm (collision check) và khoảng cách tối thiểu tới vỉa hè/cây cối/tường khi spawn xe buýt; loại bỏ các waypoint quá hẹp không đủ bề rộng quay ngang xe buýt.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Cảnh ngã tư đô thị có đèn tín hiệu phía xa bên phải, ánh sáng chập tối đều, mặt đường hơi ướt nhưng thiếu mưa rơi và sương mù (Sương 12 gần như không nhận ra). Xe buýt vẫn chắn ngang gần 90° giữa ngã tư; người đi bộ (cùng một model trang phục nâu như các frame trước) bước phía trước phần thân sau xe buýt, không bị che khuất. Không có xe con nào hiển thị dù S-01 yêu cầu có xe phía trước và xe chạy tự do.
- Nhận xét nhãn: Box và mask của `bus #1` (569×240 px, vis=0.987) và `person #3` (40×120 px, vis=0.999) chính xác, không bị thừa hay thiếu nhãn. Cả hai đối tượng đều hiển thị gần như 100% nên ít giá trị huấn luyện cho bài toán che khuất (occlusion).
- Cần cải thiện kịch bản: Thêm xe con đang chờ đèn đỏ hoặc rẽ ở ngã tư để đúng mật độ S-01; đặt thêm 1–2 người đi bộ đang ló dần ra từ phía sau đầu/đuôi xe buýt (visibility 0.3–0.7) để tăng độ khó.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cảnh phố tối hơn các frame trước, có thêm một xe con thể thao màu đỏ đậu/chạy phía bên phải đường đúng hướng có xe phụ trong S-01. Tuy nhiên đuôi xe buýt bị đặt chồng sát/lẹm vào gốc cây lớn trên vỉa hè bên trái, còn người đi bộ đứng ngay sát thân cây và bánh sau xe buýt nên khá tối, khó phân biệt với nền. Không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (533×230 px, vis=0.926) bị thân cây che phần đuôi trái, mask tách đúng phần bị che; `person #3` (44×123 px, vis=1.000) và `car #16` (129×39 px, vis=1.000) đều có box và mask sát vật. Ảnh có giá trị tốt cho trường hợp người đi bộ thiếu sáng và xe con ở rìa khung hình, nhưng lỗi xe buýt chạm cây làm giảm tính chân thực.
- Cần cải thiện kịch bản: Dịch vị trí spawn xe buýt ra giữa mặt đường cách vỉa hè ít nhất 1,5 m để tránh thân cây; giữ lại bối cảnh thiếu sáng và có thêm xe con như ảnh này nhưng bổ sung vệt mưa và đèn pha chiếu lên người đi bộ.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt nằm rất gần camera (chiếm tới 713×316 px, gần hơn mức 10–12 m của S-01), chắn gần hết chiều ngang khung hình trên đoạn đường có bồn cây bên phải. Người đi bộ đi phía trước thân xe hoàn toàn không bị che; mặt đường ẩm bóng nhưng không có mưa rơi. Phía xa bên phải sau đuôi/đầu xe có vật thể đỏ mờ nhưng bị khuất gần hết.
- Nhận xét nhãn: `bus #1` (vis=0.987) và `person #3` (46×156 px, vis=0.999) gán nhãn chính xác. Đáng chú ý có `car #4` (77×5 px, vis=0.012, chỉ 55 pixel) là một dải mảnh lấp ló dưới gầm xe buýt — mắt thường gần như không thể nhận diện là ô tô, nên **lọc bỏ** (ngưỡng lọc đề xuất `visibility < 0.05` hoặc chiều cao `< 15 px`) để tránh gây nhiễu khi huấn luyện detector.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt ổn định trong dải 10–15 m (không để quá sát camera); thêm bộ lọc hậu xử lý loại bỏ các nhãn có `visibility < 0.05` hoặc kích thước box quá dẹt (77×5 px).

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn đường tối có hàng rào và cột đèn ở phía xa, ánh sáng chập tối dịu, mặt đường ít phản chiếu và không thấy mưa. Xe buýt tiếp tục chắn ngang vuông góc toàn bộ 2 chiều đường; người đi bộ (vẫn cùng model áo nâu) băng ngang trước phần đầu xe. Khung cảnh rất thưa thớt, chỉ có đúng 2 đối tượng, chưa đạt yêu cầu có xe con phía trước và giao thông tự do của S-01.
- Nhận xét nhãn: `bus #1` (628×255 px, vis=0.985) và `person #3` (44×138 px, vis=1.000) có box và mask sát vật, không sót đối tượng nào nhìn thấy được.
- Cần cải thiện kịch bản: Thay đổi blueprint người đi bộ (thêm người mặc áo sáng/tối, trẻ em, người mang ba lô/ô) để tránh lặp 1 model duy nhất; tăng mật độ xe chạy tự do ở các làn liền kề.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Cảnh ngã tư đô thị có tòa nhà gạch đỏ bên phải, có 1 xe con màu tối đang chạy phía bên trái đường và 1 xe con khác bị khuất phần lớn phía sau gầm xe buýt — gần với yêu cầu có xe phụ của S-01 hơn các ảnh trước. Tuy vậy xe buýt vẫn nằm ngang chắn đường thiếu tự nhiên, mặt đường chỉ hơi bóng chứ không thấy mưa rơi.
- Nhận xét nhãn: `bus #1` (554×228 px, vis=0.986), `person #3` (38×119 px, vis=1.000) và `car #12` (207×71 px, vis=0.935, bị cắt nhẹ ở mép trái ảnh) đều có box và mask rất chuẩn. Riêng `car #7` (82×18 px, vis=0.183, 885 px) chỉ lộ phần bánh và gầm xe dưới thân xe buýt — mức nhìn thấy thấp, có thể giữ làm ca che khuất nặng nếu đánh dấu cờ `occluded`, hoặc lọc nếu chỉ huấn luyện detector cơ bản.
- Cần cải thiện kịch bản: Điều chỉnh góc đặt xe buýt lệch chéo tự nhiên hơn để `car #7` phía sau lộ rõ một phần đầu/đuôi xe thay vì chỉ thấy khe gầm; tăng cường hiệu ứng mưa rơi và vệt phản xạ đèn xe trên đường ướt.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh **bên trong đường hầm ốp gạch trắng** có đèn trần sáng và vũng phản chiếu rõ trên mặt đường (nhìn khá giống nền ướt). Tuy nhiên lỗi kịch bản rất nặng: xe buýt nằm chắn vuông góc bít kín toàn bộ lòng đường hầm từ tường này sang tường kia, đầu xe gần chạm tường phải — tình huống gần như không bao giờ xảy ra ngoài đời và sai bối cảnh phố đêm mưa của S-01. Người đi bộ đứng gần bánh sau xe buýt.
- Nhận xét nhãn: `bus #1` (606×260 px, vis=0.986) và `person #3` (49×138 px, vis=1.000) ôm sát. Có nhãn nhiễu `car #2` (38×9 px, vis=0.031, 185 px) chỉ là một vệt rất nhỏ lấp ló dưới gầm xe buýt ngay sau chân người đi bộ — cần **lọc bỏ** vì mắt người không thể nhận ra đây là ô tô.
- Cần cải thiện kịch bản: Loại bỏ các điểm spawn trong đường hầm (lọc waypoint ngoài trời) cho kịch bản đêm mưa; đồng thời lọc nhãn có `visibility < 0.05` hoặc chiều cao `< 15 px`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đoạn đường cong gần tòa nhà trắng có tường gạch, ánh sáng đèn đường khá sáng nhưng không thấy mưa rơi. Xe buýt nằm ngang đường cong với phần bánh trước hơi nhô cao/chồm lên mép vỉa hè trông thiếu tự nhiên; người đi bộ băng ngang trước trục giữa xe buýt. Đường hoàn toàn vắng, không có xe con nào khác.
- Nhận xét nhãn: `bus #1` (614×275 px, vis=0.988) và `person #3` (43×133 px, vis=1.000) có box và mask chính xác, sát vật, không sót nhãn.
- Cần cải thiện kịch bản: Ràng buộc xe buýt spawn trên đoạn đường thẳng, đúng hướng làn đường và 4 bánh tiếp xúc hoàn toàn với mặt đường nhựa; bổ sung xe đang lưu thông phía sau hoặc làn ngược chiều.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khu dân cư tối, mặt đường cong, không có mưa rơi hay sương mù rõ rệt. Xe buýt chắn ngang đường và phần đầu xe lao thẳng lên bãi cỏ ven đường bên phải — rất phi thực tế. Người đi bộ mặc đồ tối/nâu đứng ngay trước bánh sau xe buýt nên độ tương phản với thân xe thấp. Không có xe con hay người đi bộ phụ.
- Nhận xét nhãn: `bus #1` (604×255 px, vis=0.980) và `person #3` (45×129 px, vis=1.000) có box và mask khớp sát. Dù ánh sáng tối nhưng nhãn mô phỏng vẫn giữ chính xác biên người đi bộ.
- Cần cải thiện kịch bản: Kiểm tra vùng hợp lệ (driving lane mask) để xe buýt không đâm lên bãi cỏ/vỉa hè; bật đèn pha xe ego và đèn xe buýt chiếu sáng vùng người băng qua đường.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường phố chập tối có tường gạch và cây hai bên, mặt đường có độ bóng nhẹ nhưng hoàn toàn không thấy hạt mưa. Xe buýt chắn vuông góc ngang đường, người đi bộ (model quen thuộc) bước ngang trước cửa xe buýt. Chỉ có 2 đối tượng trong toàn khung hình, không thấy xe con hay người khuất sau xe buýt như S-01 mô tả.
- Nhận xét nhãn: `bus #1` (544×239 px, vis=0.989) và `person #3` (38×115 px, vis=1.000) có box và mask sát vật, sạch sẽ, không thiếu hay thừa nhãn.
- Cần cải thiện kịch bản: Tăng số lượng xe và người đi bộ hiển thị trong tầm nhìn camera (đặt spawn cluster gần xe ego thay vì rải ngẫu nhiên khắp Town03 khiến phần lớn actor nằm ngoài khung hình).

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Phố đô thị nhiều tòa nhà cao tầng phía phải, xe buýt nằm rất gần camera (680×302 px) và chắn ngang gần toàn bộ chiều rộng ảnh, hơi lệch sang trái. Người đi bộ đứng ngay trước bánh sau xe buýt, mặt đường hơi ướt nhưng không có mưa rơi; dù có tới 34 actor ẩn trong dữ liệu nhưng trên ảnh hoàn toàn không thấy xe con hay người nào khác.
- Nhận xét nhãn: `bus #1` (vis=0.978) và `person #3` (52×146 px, vis=1.000) có box và mask chuẩn xác. Toàn bộ 34 actor còn lại đều bị che hoàn toàn (`visibility=0`) phía sau thân xe buýt quá lớn.
- Cần cải thiện kịch bản: Không đặt xe buýt quá gần và vuông góc bít kín khung nhìn; tăng khoảng cách camera–xe buýt lên 12–18 m và xoay góc xe buýt để các xe khác phía sau có cơ hội xuất hiện trong khung hình.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đoạn đường dẫn hẹp kẹp giữa tường đá bên phải và tường gạch bên trái; xe buýt nằm chắn ngang toàn bộ lòng đường, đèn pha rọi thẳng vào bức tường đá sát đầu xe — rất thiếu tự nhiên. Có cảm giác mặt đường ướt phản chiếu đèn đường nhưng vẫn không có mưa rơi. Phía sau đuôi xe buýt có xe con lấp ló.
- Nhận xét nhãn: `bus #1` (533×216 px, vis=0.989) và `person #3` (36×113 px, vis=1.000) gán chuẩn. `car #17` (23×29 px, vis=0.265, 410 px) ló một góc nhỏ ở rìa sau đuôi xe buýt — có thể giữ làm mẫu bị che khuất nặng nếu đánh dấu `occluded`. Riêng `car #2` (80×6 px, vis=0.028, 144 px) chỉ là dải rất mảnh dưới gầm xe buýt — cần **lọc bỏ** vì gần như không nhận diện được.
- Cần cải thiện kịch bản: Tránh spawn kịch bản xe buýt quay ngang trên đường dẫn hẹp có tường chắn sát hai bên; áp dụng bộ lọc `visibility >= 0.05` và `min(w, h) >= 12 px` cho nhãn tự động.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Cảnh phố tối khá giống bối cảnh ảnh 04 (cùng mẫu xe con đỏ ở bên phải), mặt đường ẩm nhẹ nhưng thiếu hạt mưa rơi. Đuôi xe buýt trèo lên vỉa hè sát cột đèn bên trái, thân xe chắn ngang toàn bộ làn đường; người đi bộ đi trước khoảng giữa thân xe, hoàn toàn không bị che.
- Nhận xét nhãn: `bus #1` (615×263 px, vis=0.987), `person #3` (48×140 px, vis=1.000) và `car #14` (181×59 px, vis=0.968, bị cắt nhẹ ở mép phải) đều có box và mask rất sát, chính xác, không thiếu nhãn.
- Cần cải thiện kịch bản: Đảm bảo toàn bộ 4 bánh xe buýt nằm trong lòng đường thay vì lấn vỉa hè; thay đổi vị trí người đi bộ sang trạng thái vừa bước ra từ mép đầu xe buýt để tạo ca che khuất thực sự đúng mục tiêu S-01.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Nền cảnh lặp lại gần như y hệt đoạn đường dẫn hẹp kẹp tường ở ảnh 13, ánh sáng chập tối và mặt đường có phản xạ ướt nhưng không thấy mưa rơi. Xe buýt nằm chắn ngang kín đường; người đi bộ đứng rất sát bánh trước bên phải, gần tường đá. Có tới 41 actor ẩn trong dữ liệu nhưng chỉ 2 đối tượng hiện ra trên ảnh.
- Nhận xét nhãn: `bus #1` (564×230 px, vis=0.981) và `person #3` (38×122 px, vis=0.999) được gán box và mask chính xác, không sót vật thể nào nhìn thấy.
- Cần cải thiện kịch bản: Không lấy mẫu lặp lại nhiều frame trên cùng một đoạn đường dẫn hẹp; thay đổi góc camera, hướng chạy và thêm ít nhất 1–2 xe khác chạy phía trước/ngược chiều thay vì để bị thân xe buýt che kín 41 actor phía sau.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đây là một trong số rất ít ảnh có **2 người đi bộ** (thêm một phụ nữ mặc áo xanh đứng trên vỉa hè bên phải) giúp khung cảnh đa dạng và sát yêu cầu nhiều người của S-01 hơn. Tuy nhiên xe buýt vẫn chắn ngang 90° qua đường, phần đầu xe chồm sát vỉa hè; mặt đường gần như khô và không có mưa rơi hay sương mù.
- Nhận xét nhãn: `bus #1` (629×271 px, vis=0.978), `person #3` (48×145 px, vis=0.999) và `person #7` (53×187 px, vis=1.000) đều có box và mask cực kỳ sát, không bị gộp nhầm hai người dù đứng khá gần nhau.
- Cần cải thiện kịch bản: Duy trì việc sinh nhiều người đi bộ đa dạng ngoại hình như `person #7`, nhưng cho thêm người đang bước xuống lòng đường hoặc bị xe buýt che một nửa thay vì chỉ đứng yên trên vỉa hè; thêm hiệu ứng mưa đêm rõ hơn.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường phố cong có hàng rào gạch bên phải và kết cấu cầu phía xa, mặt đường bóng ẩm nhưng không thấy hạt mưa. Xe buýt đặt ngang đường hơi gần camera (656×298 px), người đi bộ bước ngay trước bánh sau bên trái. Không có xe con hay người phụ nào khác xuất hiện.
- Nhận xét nhãn: `bus #1` (vis=0.984) và `person #3` (53×148 px, vis=1.000) có box và mask sát vật, không thiếu nhãn.
- Cần cải thiện kịch bản: Đặt xe buýt theo đúng chiều lưu thông (đang dừng đón khách sát lề phải) và cho người đi bộ băng qua từ phía trước đầu xe buýt; tăng mật độ xe chạy trên đường.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đoạn đường có vạch mũi tên chỉ hướng và hàng rào trắng hai bên, ánh sáng chập tối hơi mờ, mặt đường phản chiếu ánh đèn nhưng vẫn thiếu hạt mưa rơi. Xe buýt ở rất gần (726×292 px — lớn nhất trong cả lô), chắn gần như toàn bộ khung hình; người đi bộ đi giữa thân xe, không bị che khuất. Toàn bộ 26 actor khác đều bị ẩn.
- Nhận xét nhãn: `bus #1` (vis=0.986) và `person #3` (52×163 px, vis=1.000) có box và mask chính xác, sạch sẽ.
- Cần cải thiện kịch bản: Kiểm soát khoảng cách ego–bus để xe buýt không chiếm quá 60–65% bề rộng khung hình (tránh lặp bố cục quá gần làm mất toàn bộ bối cảnh phía sau); bổ sung người đi bộ bị che một phần.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư rộng có đèn giao thông đỏ sáng ở hai góc, nền cảnh khá giống ảnh 03 nhưng trời tối hơn một chút. Xe buýt vẫn nằm chắn ngang vuông góc giữa ngã tư; người đi bộ đứng nghiêng góc hẹp phía trước thân xe. Không thấy hạt mưa và hoàn toàn không có xe con nào tại ngã tư.
- Nhận xét nhãn: `bus #1` (582×237 px, vis=0.988) và `person #3` (27×126 px, vis=1.000, dáng nghiêng hẹp nên box gọn theo chiều ngang) đều khớp sát vật thể, không thiếu hay thừa nhãn.
- Cần cải thiện kịch bản: Tại bối cảnh ngã tư có đèn đỏ, cần thêm dòng xe đang dừng chờ đèn và người đi bộ băng qua đúng vạch kẻ đường thay vì đặt xe buýt nằm ngang bất hợp lý giữa giao lộ trống.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh dưới gầm cầu vượt có các trụ bê tông lớn bên phải, ánh sáng pha trộn giữa đèn gầm cầu và trời tối, không thấy mưa rơi. Xe buýt nằm chắn ngang toàn bộ đường, đầu xe gần như đâm sát vào trụ cầu bê tông bên phải — phi thực tế. Người đi bộ đi gần bánh trước, không có xe con nào hiển thị (14 actor ẩn).
- Nhận xét nhãn: `bus #1` (594×258 px, vis=0.986) và `person #3` (41×128 px, vis=1.000) có box và mask rất sát, không sót vật thể.
- Cần cải thiện kịch bản: Bổ sung kiểm tra khoảng cách an toàn với trụ cầu/kết cấu tĩnh; cho xe buýt chạy dọc theo làn dưới gầm cầu và đặt thêm người đi bộ bước ra từ sau trụ cầu hoặc đầu xe buýt để tạo ca che khuất tự nhiên.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư đô thị có một xe con màu tối đang lộ nửa đầu phía sau đuôi xe buýt bên trái — đây là ca che khuất xe-bởi-xe khá tốt so với phần còn lại của lô. Tuy nhiên xe buýt vẫn nằm ngang chắn đường, người đi bộ (cùng model nâu) đi phía trước bánh sau, và không thấy mưa rơi dù mặt đường hơi bóng.
- Nhận xét nhãn: `bus #1` (687×271 px, vis=0.985), `person #3` (54×154 px, vis=1.000) và `car #4` (129×77 px, vis=0.580, bị đuôi xe buýt che gần một nửa) được gán rất tốt — nên giữ `car #4` làm mẫu che khuất chuẩn. Ngược lại, `car #2` (6×2 px, vis=0.001, chỉ 9 pixel) dưới gầm xe buýt hoàn toàn là nhãn rác, bắt buộc **lọc bỏ**.
- Cần cải thiện kịch bản: Thiết lập ngưỡng lọc tự động trong pipeline xuất nhãn (loại mọi đối tượng có `visible_pixels < 100` hoặc `visibility < 0.05` hoặc kích thước box `< 15×15 px`); giữ kịch bản có xe bị che một nửa như `car #4` và mở rộng tương tự cho lớp `person`.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cảnh **trong đường hầm** (tương tự ảnh 08), đèn trần sáng, mặt đường phản chiếu tốt nhưng không có mưa (trong hầm không mưa — sai bối cảnh S-01). Lỗi hình học nghiêm trọng: phần đuôi xe buýt **đâm xuyên ngập vào bức tường bê tông nghiêng bên trái**, đầu xe gần chạm tường phải. Người đi bộ bước phía trước bánh trước.
- Nhận xét nhãn: `bus #1` (552×249 px, vis=0.862) có mask bị cắt chéo chính xác theo mép tường bê tông che phần đuôi xe, `person #3` (44×137 px, vis=1.000) ôm sát. Dù nhãn đúng với pixel hiển thị, ảnh bị lỗi xuyên tường nặng nên cần loại khỏi tập huấn luyện.
- Cần cải thiện kịch bản: Cấm spawn kịch bản S-01 trong đường hầm và bật kiểm tra va chạm 3D bounding box của xe buýt với hình học bản đồ trước khi chụp frame.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Nền cảnh lặp lại khu vực dưới gầm cầu vượt (gần giống ảnh 20 và 26), có cầu thang/lan can và dải cỏ hai bên. Ánh sáng khá sáng hơn mức "đêm mưa" của S-01, không thấy mưa rơi. Xe buýt nằm ngang chắn đường rất gần camera (683×282 px), người đi bộ bước ở giữa thân xe, không có phương tiện nào khác.
- Nhận xét nhãn: `bus #1` (vis=0.984) và `person #3` (49×153 px, vis=1.000) có box và mask chính xác, không thiếu nhãn.
- Cần cải thiện kịch bản: Hạ góc mặt trời sâu hơn (ví dụ −12° đến −18°) hoặc tắt bớt nguồn sáng môi trường để đạt đúng độ tối ban đêm; tránh chọn nhiều frame trùng cùng khu vực gầm cầu.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lỗi nghiêm trọng nhất trong cả lô: trong đường hầm cong, một **cột bê tông lớn đâm xuyên thẳng qua chính giữa thân xe buýt**, chia đôi thân xe một cách hoàn toàn phi vật lý. Người đi bộ đứng lọt thỏm trong vùng bóng tối rất đậm ngay sát cột bê tông nên cực kỳ khó nhìn bằng mắt thường. Sai hoàn toàn bối cảnh đêm mưa ngoài trời của S-01.
- Nhận xét nhãn: `bus #1` (628×274 px, vis=0.660) có mask tách thành 2 mảng hai bên cột bê tông còn 1 box lớn bao cả phần cột ở giữa; `person #3` (53×150 px, vis=1.000) vẫn gán chuẩn dù bị tối đen. Ảnh này bắt buộc phải **loại bỏ** khỏi bộ dữ liệu do xe buýt xuyên cột bê tông.
- Cần cải thiện kịch bản: Bắt buộc kiểm tra va chạm (collision/overlap check) với mọi vật cản tĩnh (cột, tường, cây) khi spawn xe buýt và lọc bỏ toàn bộ waypoint trong đường hầm.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Đây là ảnh có ánh sáng **tối và nhiều sương mù** gần với tinh thần "đêm mưa, sương 12" của S-01 nhất trong lô, đồng thời có vạch kẻ đường cho người đi bộ (crosswalk) rõ ràng. Tuy nhiên vẫn không thấy hạt mưa rơi, xe buýt vẫn nằm ngang chắn qua vạch kẻ đường, người đi bộ mặc đồ tối rất khó nhìn trước đầu xe, và có xe con ló ra ở phía sau đầu xe buýt bên phải.
- Nhận xét nhãn: `bus #1` (547×248 px, vis=0.987) và `person #3` (33×117 px, vis=1.000) ôm sát, có giá trị cao cho ca người đi bộ thiếu sáng trên vạch kẻ đường. `car #6` (57×36 px, vis=0.457, 1334 px) ló phần đầu/đuôi ở mép phải đầu xe buýt — nên giữ làm ca che khuất. Riêng `car #2` (3×3 px, vis=0.002, chỉ 7 pixel) dưới gầm xe buýt là nhãn nhiễu, cần **lọc bỏ**.
- Cần cải thiện kịch bản: Nhân rộng điều kiện ánh sáng tối + sương mù và bối cảnh có vạch kẻ đường như ảnh này cho cả lô, bổ sung thêm hạt mưa rơi và đèn pha xe ego; thêm bộ lọc xóa các box siêu nhỏ (`< 15×15 px` hoặc `vis < 0.05`).

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Nền cảnh dưới gầm cầu vượt lặp lại gần như y hệt ảnh 20 và 23, ánh sáng khá sáng và đều, không thấy mưa hay sương mù. Xe buýt nằm chắn ngang toàn bộ đường ở khoảng cách gần; người đi bộ (cùng model nâu) bước ngang giữa thân xe. Có một xe con rất xa phía bên trái đường gần như chỉ là một chấm nhỏ.
- Nhận xét nhãn: `bus #1` (654×279 px, vis=0.987) và `person #3` (48×146 px, vis=1.000) chuẩn xác. `car #4` (9×4 px, vis=1.000, chỉ 27 pixel) ở quá xa bên trái, nhỏ hơn nhiều ngưỡng nhận diện thông thường (20×20 px) nên cần **lọc bỏ** (hoặc đánh dấu ignore region) để không phạt oan mô hình phát hiện vật thể.
- Cần cải thiện kịch bản: Đa dạng hóa bản đồ (thêm Town01, Town02, Town05, Town10HD ngoài Town03) để giảm lặp bối cảnh gầm cầu; thêm ngưỡng lọc theo kích thước pixel tối thiểu (`>= 15×15 px` hoặc `>= 100 px` diện tích).

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đường dẫn hẹp giữa hai bức tường cao tối, ánh sáng yếu và mặt đường có vệt bóng ẩm nhưng không có mưa rơi. Lỗi hình học nghiêm trọng: phần đuôi xe buýt **đâm xuyên ngập vào bức tường tối bên trái** (chỉ còn thấy ~80% thân xe), còn người đi bộ đứng sát ngay góc tường tối đen nên gần như hòa lẫn vào bóng tường.
- Nhận xét nhãn: `bus #1` (492×243 px, vis=0.797) có box và mask cắt đúng theo mép tường trái; `person #3` (29×131 px, vis=1.000) bám sát người trong vùng tối. Tuy nhiên do lỗi xe buýt xuyên tường nặng nên ảnh không đạt chuẩn vật lý để đưa vào tập train.
- Cần cải thiện kịch bản: Loại bỏ các đoạn đường dẫn hẹp kẹp tường khỏi danh sách điểm spawn và bắt buộc kiểm tra va chạm trước khi lưu frame.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Phố đô thị nhiều tòa nhà ban đêm, ánh sáng đèn đường tốt, mặt đường hơi bóng nhưng thiếu hạt mưa rơi. Có **2 người đi bộ** khác nhau: người chính mặc đồ nâu đứng sát mũi xe buýt và thêm một người đàn ông mặc áo xanh đứng trên vỉa hè bên phải (tốt hơn mặt bằng chung về độ đa dạng người). Tuy nhiên xe buýt vẫn chắn ngang đường và toàn bộ 35 actor còn lại đều bị ẩn.
- Nhận xét nhãn: `bus #1` (670×274 px, vis=0.980), `person #3` (53×152 px, vis=1.000) và `person #29` (40×92 px, vis=0.999) đều có box và mask ôm rất sát, chính xác, không sót nhãn.
- Cần cải thiện kịch bản: Tiếp tục tăng tỷ lệ khung hình có 2–5 người đi bộ đa dạng trang phục và tư thế, nhưng đặt xe buýt đúng chiều làn đường và tạo thêm ca người đi bộ bị xe buýt che một phần.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư đô thị có đèn tín hiệu ở hai bên (nền cảnh tương tự ảnh 03 và 19), trời chập tối, mặt đường hơi ẩm nhưng không thấy hạt mưa rơi. Xe buýt nằm ngang chắn làn đường, người đi bộ đứng ngay trước bánh sau xe buýt, hoàn toàn không có xe con hay người phụ nào trong khung nhìn.
- Nhận xét nhãn: `bus #1` (598×245 px, vis=0.982) và `person #3` (40×131 px, vis=1.000) có box và mask chính xác, sạch sẽ.
- Cần cải thiện kịch bản: Tránh sinh lặp nhiều frame có bố cục giống hệt nhau tại cùng các ngã tư Town03; thay đổi góc tiếp cận của xe ego, tốc độ/vị trí băng qua của người đi bộ và mật độ xe xung quanh.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lặp lại đúng đoạn đường dẫn kẹp tường đá như ảnh 13 và 15; đèn pha xe buýt chiếu thẳng vào tường đá bên phải ở khoảng cách rất gần, xe buýt chắn ngang kín đường phi thực tế. Mặt đường có độ bóng nhẹ nhưng không thấy mưa rơi; chỉ thấy 1 xe buýt và 1 người đi bộ (34 actor còn lại bị ẩn).
- Nhận xét nhãn: `bus #1` (539×226 px, vis=0.985) và `person #3` (38×117 px, vis=1.000) có box và mask sát vật. Riêng `car #2` (81×11 px, vis=0.094, 428 px) chỉ là dải mảnh gầm xe lấp ló dưới đuôi xe buýt — rất khó nhận biết là ô tô nên cần **lọc bỏ** (hoặc ít nhất không tính vào nhãn dương chuẩn khi train detector).
- Cần cải thiện kịch bản: Loại bỏ đoạn đường dẫn hẹp này khỏi danh sách spawn; bổ sung bước lọc hậu xử lý loại bỏ các box bị che quá nặng (`visibility < 0.1` hoặc chiều cao `< 15 px`) và tăng độ chân thực của thời tiết mưa đêm.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Vị trí xe buýt phi thực tế và lỗi xuyên vật thể (clipping):** Ở cả 30/30 ảnh, xe buýt đều bị đặt chắn vuông góc ~90° ngang đường bất kể bề rộng lòng đường. Điều này dẫn tới nhiều lỗi vật lý nghiêm trọng: xuyên qua cột bê tông giữa đường hầm (ảnh 24), xuyên tường hầm/đường dẫn (ảnh 22, 27), xuyên thân cây trên vỉa hè (ảnh 02, 04), chồm lên bãi cỏ/vỉa hè (ảnh 09, 10, 14) hoặc bịt kín lòng hầm/đường hẹp với đèn pha rọi thẳng vào tường (ảnh 08, 13, 15, 30).
  2. **Thiếu đa dạng nghiêm trọng về người đi bộ, mật độ giao thông và bối cảnh:** Gần như 30/30 ảnh đều dùng đúng **1 model người đi bộ** mặc đồ nâu ở trạng thái hoàn toàn không bị che (`visibility = 0.999–1.000`, chỉ có 2 ảnh là 16 và 28 có thêm 1 người đứng trên vỉa hè). Dù S-01 yêu cầu tối đa 40 xe và 20 người, thực tế 19/30 ảnh chỉ thấy đúng 1 xe buýt + 1 người đi bộ; các bối cảnh Town03 (gầm cầu vượt, đường dẫn tường đá, ngã tư) lặp đi lặp lại nhiều lần.
  3. **Thời tiết mưa đêm không đạt và nhãn nhiễu siêu nhỏ dưới gầm xe:** Dù kịch bản đặt `Mưa 42, Mây 66, Sương 12, Mặt trời −8°`, hầu hết ảnh chỉ có mặt đường hơi bóng ẩm, **hoàn toàn không thấy hạt mưa rơi**, nhiều ảnh khá sáng (đặc biệt trong hầm và dưới gầm cầu). Về nhãn, 7/30 ảnh (ảnh 05, 08, 13, 21, 25, 26, 30) xuất hiện nhãn `car` siêu nhỏ hoặc bị che tới 90–99,9% dưới gầm xe buýt (ví dụ `6×2 px, vis=0.001` ở ảnh 21; `3×3 px, vis=0.002` ở ảnh 25; `9×4 px` ở ảnh 26) dễ gây nhiễu nặng nếu không lọc trước khi huấn luyện.

- Tình huống còn thiếu:
  - **Ca che khuất thực sự của người đi bộ (`person` bị che một phần):** Toàn bộ 30 ảnh đều có `person #3` đứng lộ thiên 100% *phía trước* thân xe buýt, hoàn toàn thiếu các frame quan trọng nhất của kịch bản ADAS: người đi bộ (đặc biệt là trẻ em) mới ló đầu/nửa thân (`visibility` 0.2–0.7) từ phía sau xe buýt đang đỗ sát lề.
  - **Đa dạng đối tượng và bối cảnh Việt Nam:** Thiếu trẻ em, người cao tuổi, người mặc áo mưa/cầm ô, người đi xe máy/xe đạp (rất phổ biến ở Việt Nam), các loại xe khác (xe tải, xe van, xe buýt kích thước/màu sắc khác ngoài 1 mẫu Mitsubishi Fuso Rosa trắng duy nhất).
  - **Điều kiện tầm nhìn khó thực thụ:** Thiếu mưa lớn có vệt nước/nhòe kính chắn gió, đèn pha chói ngược sáng ban đêm, sương mù dày, ngõ hẹp đông đúc và giờ tan tầm nhiều phương tiện chen chúc.

- Đề xuất kịch bản cho lần chạy sau:
  1. **Sửa hình học & vật lý spawn:** Chỉ spawn xe buýt dọc theo làn đường (lệch góc tối đa 0–25° khi đang tấp lề hoặc rẽ), kiểm tra va chạm 3D với cây/tường/cột và **loại bỏ waypoint trong đường hầm hoặc đường dẫn hẹp**. Đặt khoảng cách ego–bus linh hoạt trong dải 10–25 m.
  2. **Tạo đúng ca che khuất & tăng đa dạng actor:** Cho người đi bộ băng qua từ *phía trước đầu hoặc sau đuôi* xe buýt đang đỗ sát lề và ghi chuỗi frame liên tiếp (khi người bị che 70% → 50% → 20% → lộ hoàn toàn). Ngẫu nhiên hóa blueprint người đi bộ (trẻ em, người lớn, màu áo sáng/tối) và spawn cụm 5–10 xe + 5–10 người ngay trong bán kính 60 m quanh xe ego trên nhiều bản đồ (`Town01`, `Town02`, `Town05`, `Town10HD`, không chỉ `Town03`).
  3. **Cải thiện thời tiết đêm mưa & hậu xử lý nhãn:** Tăng `precipitation` lên 70–90, `precipitation_deposits` 60–80, `fog_density` 25–40, hạ `sun_altitude_angle` xuống −15° đến −20° (hoặc bật đèn pha xe ego và thêm hiệu ứng giọt nước/nhòe trên ống kính ở bước hậu kỳ). Trong pipeline xuất nhãn `objects.json`, tự động lọc bỏ các đối tượng có `visibility < 0.08` hoặc kích thước box `< 16×16 px` (hoặc `< 150 visible_pixels`) để loại sạch nhãn rác dưới gầm xe.
