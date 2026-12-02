# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: ảnh đủ sáng, mặt đường còn ướt, cả 2 vật thể đều thấy được, person đứng bên phải xe bus và không che khuất xe đáng kể, person đi ngang qua đường ngược chiều và song song hướng đầu xe bus, person không ở phía trước xe buýt mà ở phía bên phải của xe bus, xe bus nằm ngang đường.
- Nhận xét nhãn: box và mask sát vật, person visibility 1.0 và xe bus visibility 0.986 nên giữ.
- Cần cải thiện kịch bản: đưa person ra phía trước xe buýt để thể hiện rõ hơn tình huống người chính băng qua đường.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: có ánh sáng đèn đường, ảnh đủ sáng, mặt đường còn ướt, cả 2 vật thể đều thấy được, xe bus bị che một phần bởi cây bên đường, person đi ngang qua đường cùng chiều và song song hướng đầu xe bus, person không ở phía trước xe buýt mà ở phía bên phải của xe bus, xe bus nằm ngang đường.
- Nhận xét nhãn: box và mask đều khớp và sát vật, bus visibility 0.986 và person visibility 1.0. Có thể lọc do vị trí xe bus che lên cây và cảnh trông không hợp lý.
- Cần cải thiện kịch bản: kịch bản cần nói rõ hơn hoặc điều chỉnh thêm về tình huống người chính băng qua đường ngang phía trước xe buýt.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: có ánh sáng đèn đường, ảnh đủ sáng, mặt đường còn ướt, cả 2 vật thể đều thấy được, xe bus bị che một phần bởi cây bên đường, person đi ngang qua đường ngược chiều và song song hướng đầu xe bus, person không ở phía trước xe buýt mà ở phía bên phải của xe bus, xe bus nằm ngang đường.
- Nhận xét nhãn: box và mask đều khớp và sát vật, nên giữ
- Cần cải thiện kịch bản: đặt người chính ra phía trước xe buýt thay vì đứng sát cạnh xe buýt.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: có ánh sáng đèn đường, ảnh đủ sáng, mặt đường còn ướt, cả 3 vật thể đều thấy được, xe bus bị che một phần bởi cây bên đường, person đi ngang qua đường cùng chiều và song song hướng đầu xe bus, person không ở phía trước xe buýt mà ở phía bên phải của xe bus, xe bus nằm ngang đường, xe con cùng chiều với xe bus.
- Nhận xét nhãn: box và mask đều khớp và sát vật, nên giữ
- Cần cải thiện kịch bản: sửa vị trí xe buýt tránh che cây và giữ người chính trong vùng phía trước xe buýt.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: có ánh sáng đèn đường, ảnh đủ sáng, mặt đường còn ướt, cả 3 vật thể đều thấy được, xe bus bị che một phần bởi cây bên đường, person đi ngang qua đường cùng chiều và song song hướng đầu xe bus, person không ở phía trước xe buýt mà ở phía bên phải của xe bus, xe bus nằm ngang đường.
- Nhận xét nhãn: box và mask bus/person khớp phần nhìn thấy, nên giữ; xe con quá nhỏ hoặc bị che gần hết thì cân nhắc lọc.
- Cần cải thiện kịch bản: quy định thêm về kích thước pixel của vật thể.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: đêm tối, mặt đường ướt, xe buýt gần như ngang toàn khung hình, person ở bên phải xe buýt và vẫn rõ. Xe buýt không che person chính, chủ thể chưa thể hiện rõ tình huống người bước ra phía trước xe buýt.
- Nhận xét nhãn: box bus và person đều sát vật, bus visibility 0.985 và person visibility 1.0 nên giữ.
- Cần cải thiện kịch bản: thêm frame person đang đi ngang ngay mép trước xe buýt hoặc bước ra khỏi vùng che khuất.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: đêm, mặt đường ướt, xe buýt chiếm phần lớn khung hình, person đứng ngay trước xe buýt. Có một xe con ở phía trước xe buýt với visibility rất thấp.
- Nhận xét nhãn: box xe buýt và person sát; xe con chỉ nhìn thấy phần nhỏ, nên cân nhắc lọc.
- Cần cải thiện kịch bản: giữ ca che khuất này nhưng tăng khoảng cách xe buýt với xe con để tránh vật quá nhỏ.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: đêm, mặt đường ướt, xe buýt đứng chắn phần lớn khung hình. Person ở bên phải xe buýt, gần chính giữa ảnh; xe con phía dưới bên trái chỉ thấy mép.
- Nhận xét nhãn: box person và bus khớp; xe con visibility 0.031 và box car quá nhỏ nên lọc, person visibility 1.0 nên giữ.
- Cần cải thiện kịch bản: đặt xe con sang vị trí rõ hơn hoặc thu camera lại để xe con không bị che gần hết.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: đêm, cảnh thành thị, xe buýt chiếm gần hết khung hình. Person chính đứng bên phải xe buýt, không có person nào bị che đáng kể.
- Nhận xét nhãn: box bus và person sát vật, person visibility 1.0; các person ẩn hoàn toàn không có box nên không thêm nhãn.
- Cần cải thiện kịch bản: tăng mật độ person ở vùng phía sau xe buýt để có thêm ca che khuất.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: đêm, mặt đường cong và ướt, xe buýt chắn bên trái khung; person chính đứng giữa mép trước xe buýt. Một số person khác bị che hoàn toàn.
- Nhận xét nhãn: bus và person thấy được có box sát vật, person visibility 1.0.
- Cần cải thiện kịch bản: thêm person vừa ló ra sau xe buýt thay vì để hoàn toàn khuất.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: đêm, mặt đường ướt và ít xe. Xe buýt nằm phía trước, person đứng ngay mép bên phải xe buýt.
- Nhận xét nhãn: box bus và person đều khớp, visibility của person là 1.0 nên giữ.
- Cần cải thiện kịch bản: chèn thêm xe con phía trước để đạt mật độ giao thông cao hơn yêu cầu.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: đêm, góc nhìn gần hơn, xe buýt chiếm gần toàn chiều ngang. Person chính đứng bên trái xe buýt, cảnh ít xe con.
- Nhận xét nhãn: box bus và person sát vật, person visibility 1.0.
- Cần cải thiện kịch bản: tăng khoảng cách camera-xe buýt một chút và đưa person ra khỏi mép xe để tạo tư thế băng ngang rõ.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: đêm, xe buýt ở giữa khung và person đứng bên phải. Có xe con ở mép trái, gần như bị che hoàn toàn.
- Nhận xét nhãn: box bus và person sát vật; xe con car visibility 0.028 nên lọc do quá nhỏ.
- Cần cải thiện kịch bản: dịch xe con sang vị trí trung tâm rõ hơn và giảm che khuất.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: đêm, mặt đường ướt, xe buýt rộng, person đứng giữa ảnh sát mép trước xe buýt. Cây bên trái che môi trường ngoài xe.
- Nhận xét nhãn: box bus và person khớp; person visibility 1.0 nên giữ.
- Cần cải thiện kịch bản: hạn chế cây che góc nhìn và cho thêm person/xe ở phía sau xe buýt.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: đêm, xe buýt phía trước, person ở mép phải gần mép khung và chưa bị che bởi xe buýt.
- Nhận xét nhãn: box bus và person sát vật, person gần rõ nhất; visibility 0.999 nên giữ.
- Cần cải thiện kịch bản: giữ person ở tầm nhìn nhưng đưa person ra gần trung tâm để box không sát mép ảnh.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: đêm, xe buýt ở giữa, person chính đứng sát mép phải xe buýt; thêm một person ở mép phải ngoài khung.
- Nhận xét nhãn: box person chính và bus sát vật; person ngoài camera visibility 1.0 và có thể giữ.
- Cần cải thiện kịch bản: tăng khoảng cách camera ra phía sau để cả hai person nằm rõ trong khung.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: đêm, hầm xe, mặt đường ướt, xe buýt chiếm phần lớn khung. Person đứng bên trái xe buýt.
- Nhận xét nhãn: box bus và person sát vật, person visibility 1.0; giữ.
- Cần cải thiện kịch bản: thêm khung có person ở giữa màn hình phía trước xe buýt thay vì bên mép trái.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: đêm, cảnh nội thành, xe buýt ngang đường; person đứng bên phải xe buýt và trông không bị che.
- Nhận xét nhãn: box bus và person khớp, person visibility 1.0 nên giữ.
- Cần cải thiện kịch bản: tăng tính đa dạng bối cảnh và giảm nhịp lặp lại xe buýt ở chính giữa.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: đêm, mặt đường ướt, xe buýt ở giữa, person đứng ngay phía trước xe buýt nhưng box nhỏ hẹp.
- Nhận xét nhãn: box bus sát vật; box person sát nhưng khá mảnh, visibility 1.0.
- Cần cải thiện kịch bản: kéo camera gần hơn để person có kích thước phân biệt tốt hơn.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: đêm, xe buýt trong hầm, mặt đường ướt, person đứng bên phải xe buýt. Ánh đèn tạo vùng sáng mạnh.
- Nhận xét nhãn: box bus và person đều sát vật, person visibility 1.0.
- Cần cải thiện kịch bản: giảm độ sáng điểm đèn và giữ person ở đoạn đường phía trước xe buýt.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: đêm, xe buýt che phần lớn khung; person đứng bên trái xe buýt. Xe con lớn ở bên trái được che gần một nửa.
- Nhận xét nhãn: box xe con bên trái có visibility 0.58 nên giữ nếu sát phần nhìn thấy; box xe con nhỏ ở giữa không đủ nên lọc.
- Cần cải thiện kịch bản: chỉnh xe con sang vị trí không che nhau và tăng khoảng cách với xe buýt.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: đêm, xe buýt trong hầm, ánh sáng mạnh ở hai đầu. Person đứng trước xe buýt, không bị che.
- Nhận xét nhãn: bus visibility 0.862 do che khuất, box vẫn bao phần nhìn thấy; person visibility 1.0.
- Cần cải thiện kịch bản: giữ ca hầm tối nhưng giảm che khuất ở thân xe buýt bằng góc nhìn lệch hơn.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: đêm, cảnh lớn, xe buýt chiếm phần lớn khung. Person đứng trước xe buýt và vẫn rõ.
- Nhận xét nhãn: box bus và person sát vật, person visibility 1.0 nên giữ.
- Cần cải thiện kịch bản: thay đổi pitch nhẹ xuống để nhìn rõ mặt đường và vị trí person băng qua.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: đêm, xe buýt che gần nửa khung phải; person đứng bên trái xe buýt. Bật đèn phía sau tạo bóng.
- Nhận xét nhãn: bus visibility 0.66 do phần lớn của xe bị chèn vào trong bức tường,box person và bus sát vật. Nên lọc
- Cần cải thiện kịch bản: tăng mặt sáng bên person và giảm độ che của xe buýt để chủ thể rõ hơn.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: đêm, mặt đường ướt, xe buýt ở trung tâm, person đứng trước xe buýt. Có xe con ở mép phải và mép trái.
- Nhận xét nhãn: box person và bus sát; xe con phía phải visibility 0.457 nhưng đủ lớn để giữ, các xe con nhỏ nên lọc.
- Cần cải thiện kịch bản: đặt xe con ở vị trí không che person chính và thu gọn mật độ xe.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: đêm, xe buýt rộng gần ngang khung, person đứng trước xe buýt. Thấy một xe con rất nhỏ ở xa.
- Nhận xét nhãn: box bus và person sát; xe con không đáng giữ do nhỏ.
- Cần cải thiện kịch bản: bỏ xe con xa, bổ sung frame person đang băng ngang rõ hơn.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: đêm, xe buýt nằm phía phải, person đứng trước thân xe buýt. Mặt đường đủ sáng, ít xe.
- Nhận xét nhãn: bus visibility 0.797 do bị che ở một phần; box và mask còn bao phần nhìn thấy nên giữ.
- Cần cải thiện kịch bản: dịch xe buýt sang mép trái để person xuất hiện rõ phía trước xe thay vì đè lên thân xe.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: đêm, xe buýt chiếm gần toàn khung, person đứng bên phải gần mép ảnh. Mặt đường ướt và đèn đường rõ.
- Nhận xét nhãn: box bus và person sát vật, person visibility 1.0.
- Cần cải thiện kịch bản: đưa person vào sâu hơn khung hình và đặt ra gần giữa mặt đường.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: đêm, xe buýt đứng bên trước, person đứng giữa xe và mép đường. Có xe con rất nhỏ ở mép trái.
- Nhận xét nhãn: box bus/person sát.
- Cần cải thiện kịch bản: thêm xe con kích thước vừa và đặt person ở phía trước xe buýt rõ hơn.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: đêm, xe buýt gần trung tâm, person đứng trước xe buýt. Xe con ở trước bus  bị che gần hết.
- Nhận xét nhãn: box person/bus sát vật; xe con visibility 0.094 và box quá nhỏ nên lọc.
- Cần cải thiện kịch bản: đổi góc camera hoặc dời xe con sang vị trí không bị che bởi xe buýt.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: xe buýt che phần lớn khung hình; nhiều xe con bị che hoặc nhỏ dưới 20×20 px; person chính phần lớn đứng cạnh xe buýt thay vì ở phía trước và băng ngang mặt đường.
- Tình huống còn thiếu: person xuất hiện từ sau xe buýt, frame che rồi ló ra, nhiều person với đa dạng hướng di chuyển, xe con ở khoảng cách đủ gần.
- Đề xuất kịch bản cho lần chạy sau: giữ xe buýt cách xe 10–12 m; thêm 20–30 frame person đi từ sau xe ra trước, với visibility 0.3–1.0; tăng xe con rõ trong khung; điều chỉnh góc camera để xe buýt không che gần hết khung.
