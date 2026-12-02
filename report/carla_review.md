# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Ánh sáng chập tối khớp góc mặt trời -8°, mặt đường hơi ẩm bóng nhưng không thấy hạt mưa rơi hay sương mù (chưa đạt mức mưa 42, sương 12 của S-01). Xe buýt chắn ngang đường cách khoảng 10–12 m và có 1 người đi bộ băng qua phía trước đúng kịch bản, tuy nhiên đường quá vắng, thiếu xe con phía trước và các xe chạy tự do khác (mật độ S-01 yêu cầu tối đa 40 xe).
- Nhận xét nhãn: Khung bao (bounding box) và lớp phủ (mask) của bus và person đều ôm sát viền vật thể, không bị lem hay lệch. Cả hai đối tượng hiển thị trọn vẹn (visibility cao), không sót vật thể nào nên giữ nguyên toàn bộ nhãn này để huấn luyện.
- Cần cải thiện kịch bản: Tăng tham số mưa từ 42 lên khoảng 75–85 kèm vũng nước mặt đường để thể hiện rõ thời tiết đêm mưa; tăng số lượng xe nền lên 30–40 xe và bổ sung xe con phía trước đúng mô tả S-01.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Ánh sáng chập tối và mặt đường tương đối khô; không thấy hạt mưa hay vũng nước rõ. Xe buýt chiếm phần lớn khung, người đi bộ ở bên phải và gần như không có xe con phía trước.
- Nhận xét nhãn: Bus visibility 0.938, box/mask ôm khá sát; person [620,207,48,145] có visibility 1.0. Nhãn rõ ràng, không trộn nền, phần bus bị che nhẹ ở mép trái nên có thể giữ.
- Cần cải thiện kịch bản: Tăng mưa/sương và phản xạ ướt; thêm xe con phía trước và xe chạy tự do ở hai mép khung để tăng mật độ.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Cảnh tối sáng yếu, mặt đường khô. Xe buýt gần như ngang và khá gần, người đi bộ băng qua ở giữa khung; không có xe con hoặc phương tiện nền đáng kể.
- Nhận xét nhãn: Bus visibility 0.987, person visibility 0.999 và box [394,210,40,120]. Hai nhãn bám sát vật thể, không bị lệch đáng kể.
- Cần cải thiện kịch bản: Tăng mưa từ 42, thêm vệt nước/bóng đèn; bổ sung xe con phía trước, xe nền và thay đổi vị trí người sang hai bên đường.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Bầu không khí tối với vài nguồn sáng; người đi bộ ở trung tâm-trái, xe buýt chắn đường và có một xe con nhỏ ở mép phải. Mưa/sương không rõ, nền xe ít.
- Nhận xét nhãn: Bus 0.926, person 1.0, car [774,227,129,39] visibility 1.0. Các box phù hợp; giữ nhãn bus, person và car.
- Cần cải thiện kịch bản: Tăng hiệu ứng mưa, làm ướt mặt đường và thêm xe chạy tự do ở nhiều khoảng cách; xe con không chỉ xuất hiện ở mép rất xa.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Góc xe buýt che rất lớn, gần tràn hai bên khung; người đi bộ ở chính giữa, xe con siêu nhỏ chỉ lộ ở dưới trục giữa. Thời tiết chưa có dấu mưa.
- Nhận xét nhãn: Bus 0.987 và person 0.999; xe [444,295,77,5] visibility 0.012 gần như một sọc. Đây là mẫu che khuất nặng, xe không nên xem là mẫu nhìn rõ.
- Cần cải thiện kịch bản: Giảm che khuất bằng dời bus hoặc giữ khoảng cách 10-12 m; đặt xe con có diện tích ít nhất vài trăm pixel.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Xe buýt chiếm gần nửa khung, người đi bộ ở bên phải đang băng ngang; mặt đường ít bóng phản chiếu, không có dấu hiệu mưa. Xe nền hầu như không xuất hiện.
- Nhận xét nhãn: Bus 0.985 và person 1.0, cả hai box/mask theo sát vật thể. Không thấy nhãn sai lớp; giữ nguyên.
- Cần cải thiện kịch bản: Thêm mưa vừa-nặng, vũng nước và phản xạ đèn; tăng tối thiểu 20-40 xe và giữ xe con rõ trong vùng phía trước.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe buýt che phần lớn tầm nhìn, người đi bộ ở trung tâm và hai xe con rất nhỏ ở giữa/mép trái. Cảnh tối, mật độ xe thấp.
- Nhận xét nhãn: Bus 0.986, person 1.0; hai xe visibility 0.183 và 0.935, box [428,283,82,18] và [0,233,207,71]. Xe ở giữa gần che hoàn toàn; xe bên trái cắt mép.
- Cần cải thiện kịch bản: Tách xe con khỏi vùng che bus, đặt xe ở 20-30 m và ở hai làn để tạo mẫu nhìn rõ.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Người đi bộ ở trung tâm trước xe buýt, có ánh đèn vàng; xe con phía trước hầu như bị che, chỉ còn 38×9 pixel. Mưa/sương không rõ.
- Nhận xét nhãn: Bus 0.986 và person 1.0 chính xác. Xe [240,286,38,9] visibility 0.031 là nhãn che khuất nặng, không nên coi là mẫu xe nhìn rõ.
- Cần cải thiện kịch bản: Thêm xe con không trùng góc che; tăng phản chiếu ướt, hạt mưa và số xe nền.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Cảnh tối, xe buýt chiếm trục chính và người đi bộ sang bên phải. Không nhìn thấy mưa hoặc sương; đường không có vũng nước.
- Nhận xét nhãn: Bus 0.988, box [107,52,614,275] ôm sát; person 1.0, box [506,209,43,133]. Không có lem hoặc lệch.
- Cần cải thiện kịch bản: Tạo hạt mưa/mức mờ nhẹ, giữ mây 66/sương 12 và bổ sung xe con, xe chạy tự do.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Góc khá đối xứng, người đi bộ ở trung tâm-trái và xe buýt nằm ngang trước xe. Mặt đường khô, số xe nền gần bằng không.
- Nhận xét nhãn: Bus và person có visibility 0.980 và 1.0, box không lệch. Hai nhãn ổn định và phù hợp giữ.
- Cần cải thiện kịch bản: Tăng mưa/sương, thay đổi góc đèn; đặt xe con và xe tự do ở khoảng cách/độ lớn khác nhau.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Xe buýt che gần hết tầm nhìn, người đi bộ ở bên phải và hơi xa; chỉ có vài bóng đèn nền. Không có xe con nhìn rõ, mưa không thấy.
- Nhận xét nhãn: Bus 0.989 và person 1.0, hai box đều bám vật thể. Mask bus che khuất xung quanh theo đúng thực tế.
- Cần cải thiện kịch bản: Dời bus sang một bên, thêm xe con phía trước, người ở hướng khác và gia tăng hiệu ứng thời tiết.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt đặt rất gần camera, che phần lớn khung và người đi bộ ở bên trái. Mật độ nền gần bằng không; mặt đường khô.
- Nhận xét nhãn: Bus 0.978 và person 1.0. Box bus [46,32,680,302] ôm phần nhìn thấy; person [242,204,52,146] không bị che.
- Cần cải thiện kịch bản: Giữ bus 10-12 m thay vì quá gần; tăng xe con/xe nền và tạo độ phản chiếu mặt đường.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Xe buýt ở trung tâm, người đi bộ bên phải; hai xe con cực nhỏ/che khuất ở giữa và mép trái. Cảnh tối, không thấy mưa và đường khô.
- Nhận xét nhãn: Bus 0.989 và person 1.0. Xe [256,284,80,6] visibility 0.028 và xe [222,235,23,29] 0.265 là mẫu che khuất mạnh.
- Cần cải thiện kịch bản: Dời xe con ra khỏi vùng che, tăng kích thước; bổ sung mưa, vũng nước và xe nền.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Người đi bộ ở trung tâm và xe con rõ ở mép phải, xe buýt che phần lớn phía trước. Mặt đường khô, ánh sáng nền chưa tạo cảm giác mưa đêm.
- Nhận xét nhãn: Bus 0.987, person 1.0, car [779,227,181,59] visibility 0.968. Xe con gắn nhãn chính xác, chỉ cắt nhẹ ở mép phải.
- Cần cải thiện kịch bản: Canh xe con cách mép 40-60 pixel để box hoàn chỉnh; tăng mưa/sương và xe nền ở khoảng cách trung bình.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Xe buýt che gần như ngang đường, người đi bộ ở mép ngoài bên phải; cảnh tối và ít phản chiếu. Không có xe con trong vùng nhìn rõ.
- Nhận xét nhãn: Bus 0.981, person 0.999, box [650,211,38,122]. Phần người mask đầy đủ, không trộn với bus.
- Cần cải thiện kịch bản: Đưa người lên phía trước bus thay vì đứng xa mép; tăng xe con, xe tự do và hiệu ứng đêm mưa.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Xe buýt che phía trước, có hai người: người chính ở phải bus và người thứ hai ở mép phải khung. Cảnh tối, đường khô, không có xe con/mưa.
- Nhận xét nhãn: Bus 0.978, person chính 0.999 và person phụ 1.0 đều có mask/box riêng, không trộn instance.
- Cần cải thiện kịch bản: Giữ mẫu đa người nhưng thêm người khuất sau bus; tăng mưa/sương và bổ sung xe con cùng xe nền.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Buổi tối, người đi bộ ở trung tâm-trái trước xe buýt, xe buýt gần tràn chiều ngang. Đường không có vũng nước hoặc hạt mưa.
- Nhận xét nhãn: Bus 0.984 và person 1.0; box/mask hai vật thể không bị tách sai hay lem.
- Cần cải thiện kịch bản: Thay đổi vị trí người và camera, tăng mưa/sương và phản chiếu; bổ sung xe con phía trước và xe tự do.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt rất lớn chiếm phần lớn khung, người đi bộ ở giữa-phải; không có xe con nhìn rõ. Cảnh tối, mặt đường không phản quang.
- Nhận xét nhãn: Bus 0.986 và person 1.0, hai box chính xác. Nhãn không có lỗi dù nền bus che phần lớn cảnh.
- Cần cải thiện kịch bản: Tăng khoảng cách bus 10-12 m, thêm xe con rõ và nhiều góc chiều cao/người để tránh lặp khuôn.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Người đi bộ ở trung tâm trước xe buýt, góc nhìn tương đối hẹp. Mặt đường khô, không có xe con, xe nền hoặc mưa.
- Nhận xét nhãn: Bus 0.988 và person 1.0, box [501,210,27,126] nhỏ nhưng mask đầy đủ. Hai đối tượng không bị ghép sai.
- Cần cải thiện kịch bản: Tăng diện tích người bằng quỹ đạo gần hơn, thêm xe con/xe tự do và hiệu ứng rain rõ.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Xe buýt và người đi bộ ở bên phải tạo bố cục lệch trục; mặt đường tối, không phản chiếu mưa. Hầu như không có xe khác.
- Nhận xét nhãn: Bus 0.986, person 1.0; box [583,209,41,128] và bus box khớp vật thể, không trộn instance.
- Cần cải thiện kịch bản: Cân bằng bố cục và đa dạng vị trí người; thêm xe con, xe nền, hạt mưa và vũng nước.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe buýt che phía trên, người đi bộ gần trái bus; có xe con lớn ở mép trái và xe con trước gần che hoàn toàn. Cảnh tối, đường chưa ướt.
- Nhận xét nhãn: Bus 0.985, person 1.0; xe [49,234,129,77] visibility 0.580 là che khuất vừa, xe [307,294,6,2] 0.001 gần không nhìn thấy.
- Cần cải thiện kịch bản: Đưa xe con ra khỏi mép/leeway, loại xe con quá che hoặc đặt xe rõ ở trung tâm; tăng mưa/sương.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Xe buýt gần camera, người đi bộ bên phải tương đối rõ. Bus bị che một phần do bóng tối/cảnh nền; mặt đường không thể hiện rõ mưa.
- Nhận xét nhãn: Bus 0.862 thấp hơn phần còn lại, box [230,74,552,249] bao phần nhìn thấy nhưng mép che có thể thiếu. Person 1.0 chính xác.
- Cần cải thiện kịch bản: Tạo góc/độ che khác cho bus thay vì che ngẫu nhiên bởi tối; tăng rain và phản chiếu, thêm xe con giữa.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Xe buýt lớn, người đi bộ ngay trước mép phải bus. Cảnh tối khô, không có xe con/xe nền, bố cục gần trùng các frame liền kề.
- Nhận xét nhãn: Bus 0.984 và person 1.0; box/mask không chồng instance sai, mask person rõ.
- Cần cải thiện kịch bản: Tăng đa dạng hướng người, điểm xuất hiện, khoảng cách bus và góc camera; thêm mưa và xe con/xe nền.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Xe buýt che nửa khung và bị tối ở mép; người đi bộ ở trung tâm-trái, không có xe con hay xe nền. Mưa/sương gần như không xuất hiện.
- Nhận xét nhãn: Bus 0.660 là visibility thấp nhất trong lô; box vẫn bao phần nhìn thấy nhưng mép/mặt bus tối khó nhận diện. Person [304,207,53,150] 1.0.
- Cần cải thiện kịch bản: Tăng tương phản để bus vẫn rõ dưới chập tối; thêm xe con rõ và xe chạy tự do.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Người đi bộ ở bên phải trước bus, có xe con nhỏ ở mép phải và xe con gần trục hầu như bị che. Cảnh tối nhưng không có mưa rõ.
- Nhận xét nhãn: Bus 0.987 và person 1.0 chính xác. Xe [294,283,3,3] và [664,235,57,36] có visibility 0.002 và 0.457; xe mép phải bị che/vừa độ tương phản.
- Cần cải thiện kịch bản: Đưa xe con ra khỏi mép và vùng sau bus, tăng kích thước/đối tượng nhìn rõ; tạo mưa và vũng nước.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Xe buýt che trung tâm, người đi bộ ở gần trục và có xe con rất nhỏ ở mép trái. Góc tối, mặt đường không phản chiếu mưa; chỉ vài xe nền.
- Nhận xét nhãn: Bus 0.987, person 1.0; xe [113,230,9,4] visibility 1.0 nhưng kích thước chỉ 36 pixel nên gần như thanh nhỏ. Nhãn xe đúng phần nhìn thấy.
- Cần cải thiện kịch bản: Tăng kích thước xe con bằng đặt gần hơn/nâng camera, tạo mật độ xe đến gần 40 và hiệu ứng rain/sương.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Khung tối, bus dời sang phải và che nửa khung; người đi bộ ở trung tâm-trái. Không có xe con/xe nền nhìn rõ.
- Nhận xét nhãn: Bus visibility 0.797 do che khuất/tương phản, person [383,209,29,131] 1.0 và nhãn rõ. Đây là frame bus che mạnh.
- Cần cải thiện kịch bản: Giữ bus 10-12 m nhưng tránh che 50% khung; tăng ánh sáng, mưa/vũng nước và xe con/xe tự do hai bên.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Có hai người: người chính ở bên phải bus và người thứ hai ở mép cực phải. Xe buýt che phần lớn phía trước, không có xe con hay mưa rõ.
- Nhận xét nhãn: Bus 0.980, hai person visibility 1.0 và 0.999; box [665,206,53,152] và [904,207,40,92] tách riêng, không trộn instance.
- Cần cải thiện kịch bản: Bổ sung người khuất sau bus như mô tả thay vì chỉ người ở mép phải; tăng mưa/sương, xe con và xe tự do.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Xe buýt và người đi bộ ở trung tâm, đường phố tối; mặt đường gần khô và không có hạt mưa. Không xuất hiện xe con/xe nền rõ ràng.
- Nhận xét nhãn: Bus 0.982 và person 1.0; box/mask ôm sát hai vật thể. Chất lượng nhãn ổn định.
- Cần cải thiện kịch bản: Tạo phản chiếu mặt đường, hạt mưa mờ nhẹ và xe con ở nhiều vị trí; thay đổi hướng người.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Người đi bộ ở bên phải bus, xe buýt che phía trước và có xe con siêu nhỏ ở giữa. Ánh sáng chập tối nhưng không có mưa/sương rõ.
- Nhận xét nhãn: Bus 0.985, person 1.0 và xe [295,278,81,11] visibility 0.094. Person/bus mask tốt; xe con chỉ thấy một phần.
- Cần cải thiện kịch bản: Dời xe con khỏi vùng dưới bus, tăng kích thước/mật độ xe; tạo rain mạnh hoặc vũng nước để đáp ứng mưa 42/sương 12.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) Hầu hết 30 ảnh có mặt đường khô và không thấy hạt mưa/vết phản chiếu đủ rõ dù tham số yêu cầu là mưa 42/sương 12; (2) Xe con và xe chạy tự do thường không xuất hiện hoặc chỉ còn rất nhỏ/bị che, chưa gần giới hạn 40 xe/20 người; (3) Xe buýt che rất lớn và bố cục bus–person lặp lại, trong khi người khuất sau bus hoặc hướng băng qua khác nhau còn ít.
- Tình huống còn thiếu: Người chính băng qua ở nhiều biến thể che khuất; người nhỏ/trẻ em xuất phát sau xe buýt; xe con nhìn đầy đủ ở khoảng 10-30 m; người ở hai bên làn; mức mưa/sương và phản chiếu rõ; góc bus đa dạng.
- Đề xuất kịch bản cho lần chạy sau: Giữ seed 1729, Town03, camera và khoảng cách bus 10-12 m, nhưng thêm mưa 40-70, sương 10-35, đường ẩm/vũng nước; đặt 1 xe con rõ phía trước và 20-40 xe chạy tự do phân bố hai bên; tạo người chính băng ngang, người khuất sau bus và hướng đi ngược; quay nhiều góc bus/pitch. Với nhãn, giữ bus/person toàn phần và kiểm tra xe con có box đủ lớn thay vì còn 5-10 pixel.

