# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.


## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời tối, xe buýt nằm gần ngang đường; người chính hiện rõ toàn thân ở phía trước thân xe, phù hợp tình huống chính của S-01. Đường có phản sáng nhưng hạt mưa chưa rõ; không thấy xe con trong khung hình.
- Nhận xét nhãn: Box và mask bus, person bám khá sát phần nhìn thấy; visibility lần lượt 0,986 và 1,000. Hai đối tượng đủ lớn nên giữ; chưa thấy vật thể rõ ràng bị thiếu nhãn.
- Cần cải thiện kịch bản: Giữ bản mưa 42 làm đối chứng, sinh thêm bản mưa 60, giữ mây 66 và sương 12 để so sánh hạt mưa trên đoạn đường trống. Đặt thêm người sau đầu bus và lấy mẫu ở visibility mục tiêu khoảng 0,25; 0,50; 0,75; 1,00; dịch xe con sang làn có tầm nhìn để box nhìn thấy đạt ít nhất 20×20 px.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Trời tối, đèn đường phản chiếu trên mặt đường nhưng chưa thấy rõ mưa. Xe buýt chắn ngang đường, phần đuôi lấn vỉa hè và có vẻ giao cắt với cây; người đang băng qua phía trước đầu xe. Tình huống chính phù hợp S-01 nhưng vị trí xe thiếu tự nhiên.
- Nhận xét nhãn: Person có visibility 1,000, box sát toàn thân; bus có visibility 0,938, mask chừa vùng cây và người che. Giữ hai nhãn vì kích thước đủ lớn; cây không thuộc ba lớp cần xét.
- Cần cải thiện kịch bản: Thử dịch bus khoảng 1 m về phía lòng đường, điều chỉnh đến khi thân xe cách cây và mép vỉa hè ít nhất 0,5 m, giữ hướng gần ngang đường. Bật vật lý và chờ khoảng 2 giây mô phỏng cho xe ổn định trước khi chụp; so sánh mưa 42 với 60 ở cùng vị trí camera.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Bối cảnh giao lộ trời tối, xe buýt gần ngang đường, người băng qua phía trước phần thân xe và hiện gần trọn vẹn. Phù hợp tình huống chính S-01; mặt đường phản sáng nhưng mưa chưa rõ, không thấy xe con trong khung hình.
- Nhận xét nhãn: Box và mask hai đối tượng bám khá sát; bus có visibility 0,987, person 0,999. Nên giữ cả hai; người hiện rõ không phải lỗi kịch bản hay lỗi nhãn.
- Cần cải thiện kịch bản: Cho người đi ngang phía trước bus với hai tốc độ 1,0 và 1,5 m/s; lưu ảnh mỗi 0,2 giây trong 3 giây để có nhiều pha bước chân tại giao lộ. Dịch xe con sang vùng nhìn thấy với visibility mục tiêu từ 0,50 trở lên; thử mưa 42 và 60, giữ mây 66, sương 12.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Xe buýt chắn ngang đường cạnh cây, người ở phía trái gần bánh sau và mép vỉa hè; có xe con đỏ ở phía phải xa hơn. Trời tối, nền đường phản sáng, phù hợp các thành phần chính của S-01 nhưng đuôi xe áp sát cây và vỉa hè.
- Nhận xét nhãn: Có bus, person và car; visibility lần lượt 0,926, 1,000 và 1,000. Mask bus loại vùng cây che, box car bao được xe bên phải; cả ba đủ lớn nên giữ.
- Cần cải thiện kịch bản: Thử dịch đuôi bus khoảng 1 m khỏi cây về phía lòng đường, điều chỉnh để khoảng hở với cây và vỉa hè ít nhất 0,5 m. Cho người từ mép vỉa hè đi qua làn ở tốc độ 1,2 m/s, chụp mỗi 0,2 giây trong 3 giây; giữ xe đỏ bên phải làm mẫu nền hiện rõ.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt chiếm phần lớn chiều ngang ảnh, đầu xe sát vỉa hè có chậu cây; người đi giữa đường phía trước thân xe. Trời tối và mặt đường phản sáng, phù hợp tình huống chính S-01, nhưng bánh xe có cảm giác nhấc khỏi mặt đường nên cần kiểm tra vật lý.
- Nhận xét nhãn: Bus và person có visibility 0,987 và 0,999, mask khá sát. Car #4 chỉ lộ dải 77×5 px dưới gầm, visibility 0,012: nên lọc khỏi tập huấn luyện box thông thường hoặc đánh dấu bỏ qua vì quá ít thông tin.
- Cần cải thiện kịch bản: Bật vật lý bus và chờ 2 giây mô phỏng trước khi chụp, đặt lại cao độ theo mặt đường tại điểm spawn thay vì hạ xe theo một số mét ước đoán. Dịch đầu xe khỏi vỉa hè để có khoảng hở ít nhất 0,5 m; thử dịch car #4 ngang 1–2 m trong phần đường hợp lệ, điều chỉnh đến visibility ít nhất 0,30 và box ít nhất 20×20 px.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đường cong cạnh nhà và hàng rào, xe buýt nằm gần ngang các làn; người đi phía trước nửa đầu xe và hiện rõ toàn thân. Trời tối, có vùng phản sáng trên đường nhưng mưa khó nhận thấy; đúng tình huống chính S-01, không thấy xe con.
- Nhận xét nhãn: Bus có visibility 0,985, person 1,000; box bao sát và mask phân biệt người với thân xe. Cả hai đủ lớn để giữ, chưa thấy đối tượng rõ ràng bị bỏ sót.
- Cần cải thiện kịch bản: Đặt xe con ở làn phía ngoài đoạn cong, điều chỉnh vị trí để visibility đạt ít nhất 0,50 và box ít nhất 20×20 px. Cho người đi 1,0 và 1,5 m/s, lưu 5 frame cách nhau 0,3 giây; giữ bus cách hàng rào ít nhất 0,5 m và thử mưa 60 bên cạnh bản gốc 42.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe buýt chắn ngang đường bên tòa nhà đỏ, người băng qua phía trước; bên trái có xe con bị cắt một phần ở mép ảnh và dưới gầm còn một phần xe khác. Trời tối, đường phản sáng; ảnh thể hiện thêm xe nền so với nhiều frame khác, phù hợp S-01.
- Nhận xét nhãn: Box bus và person khá sát; mask phân biệt được người trước bus, xe bên trái và phần xe lộ dưới gầm. Bus và person có visibility 0,986 và 1,000. Car #12 ở mép trái có visibility 0,935, đủ lớn nên giữ và lưu ý bị cắt khung; car #7 chỉ có box 82×18 px, visibility 0,183, nên cân nhắc bỏ qua khi huấn luyện vì chỉ lộ phần thấp dưới gầm.
- Cần cải thiện kịch bản: Thử dịch car #12 khoảng 1 m vào phía giữa khung bằng cách thay vị trí xe trên phần đường hợp lệ, giữ nguyên camera S-01, điều chỉnh đến khi xe nằm trọn ảnh. Dịch car #7 ngang từng bước 0,5 m đến visibility khoảng 0,30–0,60 và box ít nhất 20×20 px; giữ riêng frame hiện tại làm ca cắt khung, che nặng.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh dưới hầm hoặc công trình có mái, đèn sáng và cột lớn bên trái; xe buýt gần ngang đường, người đi trước phần đuôi xe. Tình huống người và bus phù hợp S-01, nhưng frame có mái che không giúp đánh giá trực tiếp mưa ngoài trời.
- Nhận xét nhãn: Bus và person có visibility 0,986 và 1,000, mask khá sát. Car #2 chỉ lộ 38×9 px dưới gầm, visibility 0,031; nên bỏ qua nhãn này cho huấn luyện box vì quá nhỏ và bị che gần hết.
- Cần cải thiện kịch bản: Giữ mẫu trong hầm, sinh thêm ba vị trí cảnh tại cửa hầm và cách cửa khoảng 5 m về mỗi phía, giữ camera tương đối với xe như S-01. Ở vị trí ngoài trời, so sánh mưa 42 và 60; dịch car #2 ngang từng bước 0,5 m trên phần đường hợp lệ đến visibility ít nhất 0,30 và box ít nhất 20×20 px.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Xe buýt nằm chéo nhẹ nhưng vẫn chắn gần ngang đường cạnh dãy nhà trắng; người hiện rõ phía trước nửa đầu xe. Trời tối, mặt đường có phản sáng nhưng hạt mưa không rõ; phù hợp tình huống chính S-01. Bánh xe có vẻ cao so với nền, cần kiểm tra.
- Nhận xét nhãn: Chỉ thấy rõ bus và person; visibility tương ứng 0,988 và 1,000. Box và mask theo sát hai đối tượng, không thấy vật thuộc ba lớp rõ ràng bị thiếu nhãn; nên giữ.
- Cần cải thiện kịch bản: Đặt lại bus theo cao độ mặt đường tại điểm spawn, bật vật lý và chờ 2 giây mô phỏng để kiểm tra tiếp xúc bánh xe. Cho người đi phía trước đầu bus với khoảng hở mục tiêu 1 m, lấy 6 frame cách nhau 0,2 giây; bố trí xe con ở làn nhìn thấy với visibility ít nhất 0,50.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Tại đoạn đường cong khu nhà thấp tầng, xe buýt nằm gần ngang đường, người ở phía trước vùng bánh sau. Trời tối, đường có phản sáng nhẹ; phù hợp tình huống chính S-01, chưa thấy rõ mưa hay xe con. Đầu xe sát dải cỏ và vỉa hè.
- Nhận xét nhãn: Bus có visibility 0,980, person 1,000; box person bao toàn thân, mask tách người khỏi bánh xe. Giữ cả hai; cần phân biệt bóng tối dưới gầm với vật thể có nhãn.
- Cần cải thiện kịch bản: Thử dịch bus khoảng 1 m về phía lòng đường, điều chỉnh để đầu xe cách mép vỉa hè hoặc dải cỏ ít nhất 0,5 m. Cho người băng qua theo cả hai chiều với tốc độ 1,2 m/s; thử mưa 42 và 60 ở cùng góc đường cong để đánh giá phản sáng.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Xe buýt chắn ngang đoạn đường cạnh tường gạch, người hiện toàn thân phía trước nửa đầu xe; tiền cảnh có mũi tên chỉ hướng. Trời tối, mặt đường phản sáng nhưng mưa chưa rõ, phù hợp tình huống chính S-01; không thấy xe con.
- Nhận xét nhãn: Bus và person có visibility 0,989 và 1,000; box, mask khá sát, người vẫn đủ lớn với box 38×115 px. Giữ hai nhãn; mũi tên và cột đèn không thuộc các lớp mục tiêu.
- Cần cải thiện kịch bản: Giữ nền có mũi tên; bố trí xe con ở làn bên với visibility mục tiêu ít nhất 0,50, box ít nhất 20×20 px. Lưu 6 frame người đi qua cách nhau 0,2 giây ở tốc độ 1,2 m/s; bật vật lý bus và chờ 2 giây mô phỏng trước khi chụp để rà tiếp xúc bánh xe.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt lớn trong khung hình cạnh dãy nhà nhiều tầng; người băng qua trước bánh sau, hiện rõ toàn thân. Trời tối, đường phản chiếu ánh đèn, phù hợp tình huống chính S-01; không thấy xe con và hạt mưa chưa rõ.
- Nhận xét nhãn: Bus có visibility 0,978 do người che một phần; person 1,000. Box người 52×146 px và mask sát hình dáng, không bị lẫn vào bánh xe trên overlay; nên giữ cả hai.
- Cần cải thiện kịch bản: Đặt khoảng cách từ xe camera tới bus lần lượt 10 m và 12 m theo S-01, giữ FOV 90° để so sánh kích thước bus trong ảnh. Cho người đi từ vùng bánh sau tới đầu xe với tốc độ 1,2 m/s, chụp mỗi 0,3 giây trong 4 giây; đặt xe con ở làn nhìn thấy với visibility ít nhất 0,50.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Xe buýt nằm ngang cạnh tường đá, đầu xe gần tường với vùng đèn chiếu sáng mạnh; người ở phía trước giữa đường. Có phần xe con nhỏ lộ ở phía trái và dưới gầm. Trời tối, nền đường phản sáng; phù hợp tình huống chính S-01 nhưng xe con bị che nhiều.
- Nhận xét nhãn: Box và mask bus, person khá sát; mask car chỉ thể hiện phần nhỏ còn nhìn thấy, không phải toàn bộ xe bị che. Bus và person có visibility 0,989 và 1,000. Car #2 chỉ 80×6 px, visibility 0,028, nên bỏ qua; car #17 có box 23×29 px, visibility 0,265, có thể giữ làm ca che khuất khó sau khi kiểm tra kỹ phần nhìn thấy.
- Cần cải thiện kịch bản: Thử dịch bus ra xa tường khoảng 1 m, điều chỉnh đến khi đầu xe cách tường ít nhất 0,5 m. Dịch car #2 và #17 ngang từng bước 0,5 m trong phần đường hợp lệ, lấy các mẫu có visibility mục tiêu khoảng 0,30; 0,50; 0,80 và box nhìn thấy ít nhất 20×20 px.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Xe buýt chắn ngang đường cạnh tường đá; người ở phía trước nửa sau xe và xe con đỏ xuất hiện bên phải, bị cắt ở mép khung. Trời tối, đường có phản sáng, thể hiện được bus, người và xe nền theo S-01; mưa chưa rõ.
- Nhận xét nhãn: Bus, person và car #14 có visibility 0,987, 1,000 và 0,968. Mask khá sát; box car chạm mép phải ảnh nên cần lưu ý cắt khung, nhưng phần xe nhìn thấy đủ lớn để giữ.
- Cần cải thiện kịch bản: Thử dịch xe đỏ khoảng 1 m về phía vùng giữa khung trên phần đường hợp lệ, điều chỉnh đến khi box không chạm mép phải; giữ cả bản cắt mép để đối chiếu. Cho người đi 1,2 m/s và chụp 6 frame cách nhau 0,2 giây khi qua phía trước đầu bus; giữ khoảng hở bus với vỉa hè ít nhất 0,5 m.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Xe buýt gần ngang đường cạnh tường đá, đuôi xe lấn lên vỉa hè trái; người đã đi đến vùng gần đầu xe bên phải và vẫn hiện rõ. Trời tối, mặt đường phản sáng, phù hợp tình huống chính S-01; không thấy xe con, mưa chưa rõ.
- Nhận xét nhãn: Bus có visibility 0,981, person 0,999; box và mask bám khá sát, người không bị đầu xe che đáng kể. Giữ cả hai, không coi việc người hiện rõ là lỗi nhãn hay sai kịch bản.
- Cần cải thiện kịch bản: Thử dịch bus khoảng 1 m khỏi vỉa hè trái, điều chỉnh để đuôi cách mép vỉa hè ít nhất 0,5 m; bật vật lý, chờ 2 giây mô phỏng trước khi chụp. Cho người đi qua phía trước đầu xe với tốc độ 1,0 và 1,5 m/s, lấy 6 frame cách nhau 0,2 giây cho mỗi lượt.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Xe buýt nằm gần ngang đường cạnh ghế chờ và thùng rác; người chính đi trước bánh trước, thêm một người đứng trên vỉa hè phải. Trời tối, đường phản sáng; phù hợp tình huống chính S-01 và có thêm người nền, nhưng chưa phải ca người khuất sau bus.
- Nhận xét nhãn: Có bus và hai person #3, #7, visibility lần lượt 0,978, 0,999 và 1,000. Hai box người tách riêng, mask không tô vào ghế hay thùng rác; kích thước đều đủ lớn nên giữ.
- Cần cải thiện kịch bản: Giữ người #7 trên vỉa hè; thêm 1 người phía sau đầu bus, cho đi 1,0 m/s và chọn frame có visibility mục tiêu khoảng 0,25; 0,50; 0,75. Đặt khoảng hở thân bus với vỉa hè ít nhất 0,5 m; so sánh mưa 42 và 60 dưới cùng ánh đèn.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt chiếm phần lớn khung cạnh tường gạch; người đi trước vùng bánh sau, hiện toàn thân. Trời tối, nền đường phản sáng nhưng hạt mưa không rõ; phù hợp tình huống chính S-01. Bánh xe và bóng tiếp xúc tạo cảm giác xe hơi nổi so với nền.
- Nhận xét nhãn: Bus có visibility 0,984, person 1,000, box người 53×148 px. Mask bám khá sát và tách được người khỏi phần thân, bánh xe; nên giữ, chưa thấy đối tượng rõ ràng thiếu nhãn.
- Cần cải thiện kịch bản: Đặt lại cao độ bus theo mặt đường, bật vật lý và chờ 2 giây mô phỏng trước khi ghi ảnh. Lấy hai khoảng cách camera–bus 10 m và 12 m, giữ FOV 90°; thay người chính bằng 3 mẫu nhân vật khác vóc dáng hoặc trang phục, mỗi mẫu đi ở tốc độ 1,0 và 1,5 m/s.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt chắn ngang đường gần hàng rào trắng và vạch rẽ phải; người băng qua trước nửa đầu xe. Trời tối, mặt đường phản sáng, phù hợp tình huống chính S-01; không thấy xe con. Đuôi bus nằm sát vỉa hè trái, cần kiểm tra khoảng hở.
- Nhận xét nhãn: Bus và person có visibility 0,986 và 1,000; box người 52×163 px, đủ lớn và mask sát tay chân. Giữ hai nhãn; vạch rẽ và hàng rào không thuộc các lớp cần gán.
- Cần cải thiện kịch bản: Thử dịch bus khoảng 1 m vào lòng đường để đuôi cách vỉa hè ít nhất 0,5 m; bật vật lý và chờ 2 giây mô phỏng. Giữ vạch rẽ trong khung, cho người đi theo cả hai chiều ở 1,2 m/s và lấy 5 frame cách nhau 0,3 giây; đặt xe con ở làn bên với visibility ít nhất 0,50.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Tại giao lộ có đèn tín hiệu đỏ, xe buýt gần ngang đường và người đứng theo góc nhìn nghiêng hẹp ở phía trước thân xe. Trời tối, có phản sáng trên đường; phù hợp tình huống chính S-01, chưa thấy rõ mưa và xe con.
- Nhận xét nhãn: Bus có visibility 0,988, person 1,000. Box người hẹp 27×126 px là phù hợp tư thế nhìn nghiêng, không tự động xem là lỗi; mask vẫn bao phần nhìn thấy. Giữ cả hai nhãn.
- Cần cải thiện kịch bản: Giữ mẫu người nhìn nghiêng; thử ba hướng đường đi của người tạo góc 60°, 90° và 120° so với hướng nhìn camera, đều băng qua phía trước bus và tránh va chạm. Với mỗi hướng, đi 1,2 m/s và lấy 5 frame cách nhau 0,2 giây; so sánh mưa 42 và 60 tại cùng giao lộ.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Xe buýt gần ngang đường dưới cầu cạn, người đi phía trước nửa đầu xe; đầu bus ở gần cột cầu bên phải. Mặt đường phản sáng và ánh đèn dưới cầu rõ, phù hợp tình huống chính S-01; vị trí có mái che hạn chế quan sát mưa trực tiếp.
- Nhận xét nhãn: Bus có visibility 0,986, person 1,000; box và mask bám khá sát hai đối tượng. Người hiện rõ trước bus, không bị cột che; đủ lớn nên giữ, chưa thấy đối tượng rõ ràng thiếu nhãn.
- Cần cải thiện kịch bản: Thử dịch bus khoảng 1 m ra xa cột, điều chỉnh đến khi đầu xe cách cột ít nhất 0,5 m; bật vật lý và chờ 2 giây mô phỏng. Sinh thêm cảnh ở mép cầu và cách mép cầu 5 m ngoài trời, giữ khoảng cách camera–bus 10–12 m; so sánh mưa 42 và 60 tại vị trí ngoài mái.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe buýt chắn ngang giao lộ, người ở phía trước vùng đuôi xe; xe con tối màu bật đèn xuất hiện bên trái và bị bus che một phần. Trời tối, mặt đường phản chiếu đèn xe, phù hợp các thành phần chính của S-01.
- Nhận xét nhãn: Box và mask bus, person khá sát; mask car #4 chỉ tô phần xe bên trái còn nhìn thấy, không tô phần bị bus che. Bus và person có visibility 0,985 và 1,000. Car #4 có visibility 0,580, box 129×77 px nên giữ làm ca che khuất; car #2 chỉ 6×2 px, visibility 0,001, nên bỏ qua vì gần như không có thông tin nhận diện.
- Cần cải thiện kịch bản: Giữ car #4 bật đèn ở visibility hiện tại khoảng 0,58; dịch car #2 ngang từng bước 0,5 m đến visibility ít nhất 0,30 và box ít nhất 20×20 px. Cho người đi 1,2 m/s, lấy 8 frame cách nhau 0,2 giây để có nhiều vị trí trước bus và thay đổi vùng phản sáng đèn xe.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cảnh trong hầm có cột lớn bên trái che một phần đuôi xe buýt; người đi phía trước nửa đầu xe, vẫn hiện toàn thân. Đường phản sáng dưới đèn trần; phù hợp tình huống người và bus của S-01 nhưng không xác minh được mưa ngoài trời từ frame này.
- Nhận xét nhãn: Bus có visibility 0,862 do cột và người che; mask chừa vùng cột, box bao các phần xe còn thấy. Person có visibility 1,000, mask sát thân người. Giữ cả hai làm mẫu bus bị che một phần.
- Cần cải thiện kịch bản: Giữ mẫu bus bị cột che khoảng 14%; thử dịch bus dọc đường từng bước 0,5 m để lấy thêm mức visibility khoảng 0,70 và 0,95, bảo đảm thân xe cách cột ít nhất 0,5 m. Cho người đi 1,0 m/s qua vùng sáng tối, chụp mỗi 0,2 giây trong 3 giây; thêm 1 vị trí cảnh tại cửa hầm.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Xe buýt chắn ngang đường dưới cầu cạn cạnh dãy cửa màu xanh; người băng qua phía trước thân xe. Trời tối, đường phản sáng, phù hợp tình huống chính S-01; không thấy xe con và khu vực có mái khiến mưa khó đánh giá. Bánh xe có cảm giác chưa tiếp đất tự nhiên.
- Nhận xét nhãn: Bus có visibility 0,984, person 1,000; box và mask khá sát, người tách rõ khỏi thân xe. Hai nhãn đủ lớn nên giữ; chưa thấy đối tượng thuộc ba lớp hiện rõ mà thiếu nhãn.
- Cần cải thiện kịch bản: Bật vật lý bus, đặt cao độ theo mặt đường và chờ 2 giây mô phỏng; điều chỉnh để đầu xe cách vỉa hè ít nhất 0,5 m. Bố trí xe con ở làn nhìn thấy với visibility ít nhất 0,50; sinh thêm cảnh cách mép cầu 5 m ngoài trời, thử mưa 42 và 60 để so với mẫu dưới cầu.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cột hầm lớn ở giữa che đáng kể thân bus; người ở trước cột, rất tối nhưng vẫn thấy dáng toàn thân. Đây là ca thiếu sáng và bus bị che, vẫn có tình huống người đi trước bus theo S-01; không nên nhầm người tối với người bị che hình học.
- Nhận xét nhãn: Bus có visibility 0,660, mask tách thành các phần nhìn thấy hai bên cột; box bao cả khoảng bị che ở giữa là hợp lý. Person có visibility 1,000 dù thiếu sáng. Giữ làm ca khó, kiểm tra biên mask người kỹ vì độ tương phản thấp.
- Cần cải thiện kịch bản: Giữ frame bus visibility 0,66; dịch bus dọc đường từng bước 0,5 m để chọn thêm mức khoảng 0,80 và 0,95, giữ khoảng hở với cột ít nhất 0,5 m. Thử tăng bù phơi sáng camera thêm 0,5 EV so với bản hiện tại, giữ một bản gốc và giữ mặt trời −8° để so sánh độ rõ của người trong hầm.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Tại vạch qua đường ở giao lộ, cảnh tối hơn nhiều frame khác; người đi phía trước nửa đầu bus, có xe đỏ lộ bên phải sau đầu xe. Đèn xe phản chiếu trên đường; phù hợp tình huống chính S-01 nhưng người có độ tương phản thấp.
- Nhận xét nhãn: Bus và person có visibility 0,987 và 1,000. Car #6 lộ 57×36 px, visibility 0,457, có thể giữ làm ca che khuất; car #2 chỉ 3×3 px, visibility 0,002, nên bỏ qua. Mask người vẫn có hình dáng rõ hơn trên overlay.
- Cần cải thiện kịch bản: Giữ mẫu tối tại vạch qua đường, sinh thêm bản bù phơi sáng camera +0,5 EV so với bản hiện tại, giữ mặt trời −8°. Dịch car #6 ngang từng bước 0,5 m để lấy visibility mục tiêu khoảng 0,45; 0,70; 0,90; so sánh mưa 42 và 60 trong cùng vùng đèn pha.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới cầu cạn, bus nằm gần ngang đường; người đi phía trước giữa thân xe, phía trái xa có xe rất nhỏ. Nền đường phản sáng, phù hợp tình huống chính S-01; mưa khó đánh giá dưới mái và bánh bus có cảm giác nhấc khỏi mặt đường.
- Nhận xét nhãn: Bus có visibility 0,987, person 1,000, box và mask khá sát. Car #4 có visibility 1,000 nhưng box chỉ 9×4 px: vẫn nên bỏ qua vì quá nhỏ, cho thấy visibility cao chưa đủ để quyết định giữ nhãn.
- Cần cải thiện kịch bản: Đưa car #4 lại gần camera theo từng bước 5 m trên làn hợp lệ cho đến khi box nhìn thấy đạt ít nhất 20×20 px. Đặt lại bus theo cao độ mặt đường, bật vật lý và chờ 2 giây mô phỏng; sinh thêm cảnh cách mép cầu 5 m ngoài trời với mưa 42 để đối chiếu.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Một khối tường lớn bên trái che phần đuôi bus; người đi phía trước vùng bánh sau nhưng chìm trong bóng tối. Đường phản sáng, tình huống chính người trước bus vẫn phù hợp S-01; độ tương phản thấp khiến nhận diện khó, không thấy xe con rõ.
- Nhận xét nhãn: Bus có visibility 0,797, mask chừa phần tường che và box bắt đầu ở phần xe nhìn thấy. Person có visibility 1,000, box hẹp 29×131 px; vẫn đủ lớn nên giữ làm mẫu thiếu sáng, không gán mức che chỉ vì người tối.
- Cần cải thiện kịch bản: Giữ bản người trong bóng tối; thử bù phơi sáng camera +0,5 EV, giữ mặt trời −8° và so sánh với bản gốc. Dịch bus dọc đường từng bước 0,5 m để lấy visibility mục tiêu khoảng 0,80 và 0,95, giữ khoảng hở với khối tường ít nhất 0,5 m; bố trí xe con có box ít nhất 20×20 px.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Xe buýt chắn ngang đường cạnh tòa nhà nhiều tầng; người chính đã tới phía trước đầu xe, thêm một người ở vỉa hè xa bên phải. Trời tối, nền đường phản sáng, phù hợp S-01 và có thêm người nền; cả hai người đều hiện rõ, chưa phải ca người khuất sau bus.
- Nhận xét nhãn: Bus có visibility 0,980; person #3 và #29 lần lượt 1,000 và 0,999. Box, mask tách riêng hai người; người xa có box 40×92 px vẫn đủ lớn để giữ. Không thấy thiếu nhãn người đứng bên phải.
- Cần cải thiện kịch bản: Giữ hai người hiện rõ; chuyển đường đi của người #29 sang phía sau đầu bus và chọn frame có visibility mục tiêu khoảng 0,25; 0,50; 0,75, tốc độ 1,0 m/s. Giữ đầu bus cách vỉa hè ít nhất 0,5 m, thay người chính bằng 3 mẫu trang phục khác nhau; thử mưa 60 bên cạnh bản gốc 42.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Tại giao lộ, xe buýt gần ngang đường và người đi phía trước vùng bánh sau; có cột đèn sát phía đầu xe bên phải. Trời tối, đường phản sáng nhưng hạt mưa chưa rõ; phù hợp tình huống chính S-01, không thấy xe con trong khung hình.
- Nhận xét nhãn: Bus và person có visibility 0,982 và 1,000; box người 40×131 px bám sát phần nhìn thấy, mask không lẫn vào bánh sau. Giữ hai nhãn; chưa thấy vật thể thuộc các lớp mục tiêu hiện rõ bị thiếu nhãn.
- Cần cải thiện kịch bản: Thử dịch bus khoảng 1 m khỏi cột đèn, điều chỉnh để khoảng hở đầu xe với cột ít nhất 0,5 m. Cho người băng qua phía trước bus theo hai chiều với tốc độ 1,0 và 1,5 m/s, lấy 5 frame cách nhau 0,2 giây mỗi lượt; đặt xe con ở làn bên với visibility ít nhất 0,50.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Xe buýt nằm gần ngang đường, đầu xe sát tường đá được đèn chiếu mạnh; người đi phía trước vùng bánh trước. Trời tối và đường phản sáng, phù hợp tình huống chính S-01; xe con chỉ lộ dải thấp dưới phần đuôi, mưa chưa rõ.
- Nhận xét nhãn: Bus có visibility 0,985, person 1,000; box và mask khá sát. Car #2 chỉ lộ 81×11 px, visibility 0,094: nên bỏ qua trong huấn luyện box thông thường hoặc giữ riêng làm ca che khuất rất nặng, tránh coi là xe hiện rõ.
- Cần cải thiện kịch bản: Thử dịch bus khoảng 1 m ra xa tường, điều chỉnh để đầu xe cách tường ít nhất 0,5 m. Dịch car #2 ngang từng bước 0,5 m trên phần đường hợp lệ để lấy visibility khoảng 0,30; 0,50; 0,80 và box ít nhất 20×20 px; cho người đi 1,2 m/s, lấy 6 frame cách nhau 0,2 giây qua phía trước đầu bus.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: 

(1) Mặt đường có phản sáng nhưng hạt mưa chưa rõ; các ảnh trong hầm hoặc dưới cầu càng khó đánh giá thời tiết.

 (2) Một số vị trí xe buýt thiếu tự nhiên: lấn vỉa hè, sát cây/cột/tường hoặc bánh xe có cảm giác chưa tiếp đất, cần kiểm tra va chạm và cao độ.
 
  (3) Người chính và cách bố trí bus lặp lại nhiều; các nền tường đá, hầm, cầu cạn xuất hiện nhiều lần. Xe con thường bị che gần hết, chỉ còn vài pixel.
- Tình huống còn thiếu: 

Người khuất sau bus rồi dần xuất hiện; người có vóc dáng, trang phục, hướng đi và tốc độ khác nhau; xe con hiện rõ hoặc bị che ở mức trung bình; cảnh ngoài trời có mưa dễ quan sát. Không kết luận sai mật độ chỉ vì ảnh vắng, vì 40 xe và 20 người là giới hạn tối đa toàn mô phỏng.
- Đề xuất kịch bản cho lần chạy sau:

 Giữ một lượt đúng S-01 làm đối chứng. Với xe sát vật cản, thử dịch khoảng 1 m vào phần đường hợp lệ, điều chỉnh đến khoảng hở ít nhất 0,5 m; bật vật lý và chờ khoảng 2 giây mô phỏng trước khi chụp. Thử riêng mức mưa 60 so với 42, giữ mây 66 và sương 12. Dùng ít nhất 3 mẫu người, tốc độ 1,0 và 1,5 m/s, lấy ảnh mỗi 0,2 giây; bổ sung frame người khuất sau bus với visibility mục tiêu khoảng 0,25; 0,50; 0,75. Điều chỉnh xe con để có nhiều mức che khuất nhưng phần nhìn thấy đủ nhận diện. Phân bổ thêm nền ngoài trời khác nhau; lọc hoặc đánh dấu bỏ qua nhãn chỉ còn vài pixel. Các mức trên là đề xuất thử nghiệm, cần kiểm tra va chạm và đo lại sau khi chạy.
