# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Cảnh chập tối, không thấy mưa rõ; xe buýt lớn ở phía trước và người đi bộ đứng bên phải trước xe buýt. Xe con không xuất hiện trong khung nhìn.
- Nhận xét nhãn: Xe buýt có box sát vật thể và visibility khoảng 98.6%; người có box 42×128 px và visibility 100%. Cả hai vật thể không bị che đáng kể.
- Cần cải thiện kịch bản: Cần thêm xe con

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Ánh sáng trời chập tối, người đi bộ có 1 đi trước xe bus, xe buýt xuất hiện giữa đường nhưng bị dính với vật thể cây, visibility của cây thấp do bị xe buýt che khuất
- Nhận xét nhãn: Box xe buýt và người đều sát vật thể; xe buýt có visibility khoảng 93.8%, người có visibility 100%. Xe buýt che khuất phần cây nhưng không che người.
- Cần cải thiện kịch bản: Khi thêm những vật thể khác như cây cối cần phải tránh khỏi việc vật thể này xuyên vào vật thể khác

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ánh sáng trời chập tối, người đi bộ đứng trước xe buýt và xe buýt đứng gần trung tâm đường. Mưa và xe con chưa xuất hiện rõ.
- Nhận xét nhãn: Box xe buýt và người đều sát vật thể; xe buýt có visibility khoảng 98.7%, người có visibility khoảng 99.9%.
- Cần cải thiện kịch bản: Kịch bản hiện tại vẫn thiếu hình ảnh xe con 

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Ánh sáng mặt trời chập tối, cảnh có mây mưa, xe buýt, xe con và người đi bộ trước xe buýt. Bố cục bám khá sát kịch bản S-01.
- Nhận xét nhãn: Xe buýt có visibility khoảng 92.6%, người 100% và xe con 100%; tất cả các box đều sát phần vật thể nhìn thấy.
- Cần cải thiện kịch bản: Kịch bản này ko cần phải sửa bất cứ thứ gì.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Ánh sáng mặt trời chập tối, mây mưa, xe bus, và người có
- Nhận xét nhãn: Box xe buýt và người sát vật thể, visibility lần lượt khoảng 98.7% và 99.9%. Xe con box 77×5 px chỉ có visibility khoảng 1.2%, gần như bị che hoàn toàn.
- Cần cải thiện kịch bản: Kịch bản cần cải thiện phần car, cần phải visibility lớn hơn 30%

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Ánh sáng mặt trời chập tối, mây mưa đầy đủ, xe bus và người đều xuất hiện đủ, thiếu xe con 
- Nhận xét nhãn: Box xe buýt và người đều sát vật thể; xe buýt có visibility khoảng 98.5%, người 100%.
- Cần cải thiện kịch bản: Kịch bản cần thêm phần car

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Ánh sáng mặt trời chập tối, mây mưa đầy đủ, xe bus, xe con và người đều xuất hiện đầy đủ, 
- Nhận xét nhãn: Các box đều sát vật thể. Xe buýt có visibility khoảng 98.6% và người 100%; hai xe con lần lượt có visibility khoảng 18.3% và 93.5%.
- Cần cải thiện kịch bản: Kịch bản cần chỉnh phần label xe khi nào đối tượng có phần nhìn lớn hơn 30% thì mới dán nhãn

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Xe đang ở trong hầm cầu, ko có hình ảnh của bầu trời, ko có xuất xe con trong hình
- Nhận xét nhãn: Xe buýt và người có box sát vật thể, visibility lần lượt khoảng 98.6% và 100%. Xe con box 38×9 px chỉ có visibility khoảng 3.1%, không đủ phần nhìn để đánh giá tốt.
- Cần cải thiện kịch bản: Kịch bản cần phải cải thiện vì nếu xuất hiện nhãn dán Car thì cần phải có phần nhìn lớn hơn 30% thì mới dán nhãn

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Cảnh chập tối và có mưa nhẹ, xe buýt đứng gần như ngang khung hình còn người đi bộ xuất hiện bên phải trước xe buýt. Xe con chưa xuất hiện, nên bố cục vẫn chưa đủ ba lớp trong kịch bản S-01.
- Nhận xét nhãn: Box xe buýt và người đều sát vật thể; xe buýt visibility khoảng 98.8%, người visibility 100%, không thấy vật nào bị che nghiêm trọng.
- Cần cải thiện kịch bản: Thêm ít nhất một xe con phía trước hoặc bên mép đường, với phần nhìn thấy lớn hơn 30% để dữ liệu không mất lớp `car`.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Bầu trời tối, mặt đường có đèn phản chiếu và xe buýt chiếm phần lớn khung. Người đi bộ đứng gần xe buýt ở trung tâm, nhưng không có xe con nhìn thấy rõ.
- Nhận xét nhãn: Box xe buýt và người sát phần thấy được; xe buýt visibility khoảng 98%, người visibility 100%, không phát hiện vật thiếu nhãn rõ ràng.
- Cần cải thiện kịch bản: Bổ sung một xe con ở vùng trước xe buýt và điều chỉnh khoảng cách giữa các xe để box `car` có visibility đủ cao.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Cảnh chập tối với xe buýt lớn ở trung tâm và người đi bộ ở bên phải. Mưa không được thể hiện rõ ngoài mặt đường tối; xe con gần như không xuất hiện.
- Nhận xét nhãn: Xe buýt và người đều có box sát vật thể, visibility lần lượt khoảng 98.9% và 100%.
- Cần cải thiện kịch bản: Tăng hiệu ứng mưa trên gương và mặt đường, đồng thời thêm xe con có kích thước nhìn thấy để tạo mật độ giao thông.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt nằm rất gần camera, che phần lớn khung hình; người đi bộ xuất hiện ở phía trước bên trái. Chỉ thấy xe buýt, người, chưa có xe con rõ ràng.
- Nhận xét nhãn: Box xe buýt bao sát phần nhìn thấy; visibility khoảng 97.8%. Box người đầy đủ và visibility 100%.
- Cần cải thiện kịch bản: Giữ góc xe buýt chiếm khung làm ca che khuất, nhưng đặt xe buýt cách xe khoảng 10–12 m thay vì quá gần và thêm xe con phía trước.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Cảnh chập tối có xe buýt ở giữa, người đi bộ ở bên phải và hai xe con ở xa; một xe con gần như bị che khuất bởi xe buýt.
- Nhận xét nhãn: Xe buýt visibility khoảng 98.9% và người visibility 100%; hai xe con có visibility rất thấp, lần lượt khoảng 2.8% và 26.5%, box cũng rất nhỏ.
- Cần cải thiện kịch bản: Đổi vị trí hai xe con sang nơi không bị che hoàn toàn hoặc lọc các vật có visibility dưới 30%; đồng thời giữ thêm frame xe con ló ra rõ.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Xe buýt, xe con và người đi bộ đều xuất hiện trong cảnh chập tối. Người đứng trước xe buýt, còn xe con ở bên phải nên bố cục gần kịch bản S-01.
- Nhận xét nhãn: Ba vật thể đều có box sát vật; xe buýt visibility 98.7%, người 100% và xe con visibility 96.8%.
- Cần cải thiện kịch bản: Ảnh gần đạt kịch bản; chỉ cần tăng hoặc làm rõ hiệu ứng mưa và phản chiếu mặt đường để cảnh sương mù-mưa đồng nhất.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Cảnh tối có xe buýt lớn ở chính giữa và người đi bộ ở bên phải. Xe con không xuất hiện; mặt đường đêm chưa thể hiện mưa mạnh.
- Nhận xét nhãn: Xe buýt visibility khoảng 98.1%, người gần như 100%, box sát phần nhìn thấy của cả hai.
- Cần cải thiện kịch bản: Thêm xe con phía trước và tăng mưa cùng các vệt phản chiếu đèn để bám sát điều kiện đêm mưa.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Xe buýt ở giữa, có hai người đi bộ ở phía trước và bên phải; xe con không xuất hiện rõ. Cảnh phù hợp khi cần kiểm tra mật độ người đi bộ cao hơn.
- Nhận xét nhãn: Xe buýt và cả hai người đều có box sát; visibility của xe buýt khoảng 97.8%, hai người khoảng 99.9–100%.
- Cần cải thiện kịch bản: Thêm một xe con phía trước và giữ một người bị che một phần sau xe buýt để tạo ca che khuất thực tế.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Cảnh tối, xe buýt chiếm gần hết ngang khung và người đi bộ đứng trước bên trái. Không có xe con; thời tiết mưa chưa nổi bật.
- Nhận xét nhãn: Box xe buýt sát vật thể với visibility khoảng 98.4%; box người sát và visibility 100%.
- Cần cải thiện kịch bản: Tăng mật độ xe con nhưng giữ khoảng cách xe buýt 10–12 m; làm rõ mưa và phản chiếu để không gian giống S-01 hơn.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt đứng giữa đường trước người đi bộ ở bên phải; không gian tối và có đèn chiếu. Xe con không xuất hiện trong khung.
- Nhận xét nhãn: Xe buýt có visibility khoảng 98.6%, người có visibility 100%; box đều sát phần nhìn thấy.
- Cần cải thiện kịch bản: Thêm xe con nằm phía trước xe buýt và duy trì người ở vị trí băng ngang thay vì đứng gần mép đường.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Cảnh đêm mưa tương đối rõ, xe buýt ở trung tâm và người đi bộ đứng trước bên phải. Xe con không thấy trong khung chính.
- Nhận xét nhãn: Xe buýt visibility khoảng 98.8%, người visibility 100%; box đều sát vật thể.
- Cần cải thiện kịch bản: Bổ sung xe con phía trước và tạo chuỗi frame người bắt đầu ẩn sau xe buýt rồi ló ra để mô tả chuyển động băng qua đường.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Xe buýt đứng trước, người đi bộ bên phải và không có xe con trong khung. Cảnh ban đêm có tòa nhà và đèn, chưa thấy mưa mạnh.
- Nhận xét nhãn: Xe buýt và người đều có box sát; visibility lần lượt khoảng 98.6% và 100%.
- Cần cải thiện kịch bản: Thêm xe con phía trước và làm nổi bật giọt mưa/đốm phản chiếu trên mặt đường.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Cảnh có xe buýt lớn, người đi bộ và hai xe con ở hai vị trí khác nhau; một xe con gần trung tâm bị che phần lớn, xe còn lại bên trái vẫn thấy rõ hơn.
- Nhận xét nhãn: Người và xe buýt có visibility cao. Một xe con visibility khoảng 0.1%, box 6×2 pixel; xe con còn lại khoảng 58%.
- Cần cải thiện kịch bản: Giữ xe con 58% làm ca che khuất; bỏ hoặc không gán xe con chỉ còn 6×2 pixel vì dưới ngưỡng nhận diện hợp lý.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Xe buýt không chiếm toàn khung mà nhìn thấy rõ phần hông và người đi bộ bên phải. Cảnh tối, không có xe con.
- Nhận xét nhãn: Xe buýt visibility khoảng 86.2%, có thể bị che một phần; người visibility 100% và box sát.
- Cần cải thiện kịch bản: Thêm xe con ở vị trí nhìn thấy rõ, đồng thời giữ vài frame xe buýt che người để đa dạng mức che khuất.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Xe buýt nằm sát phía trước, người đi bộ đứng gần trung tâm bên cạnh xe buýt. Xe con không xuất hiện và không gian chưa phong phú.
- Nhận xét nhãn: Box xe buýt và người đều sát vật thể; visibility lần lượt khoảng 98.4% và 100%.
- Cần cải thiện kịch bản: Thêm xe con chạy phía trước hoặc ở hai làn và tăng mật độ người, nhưng vẫn giữ người chính băng qua trước xe buýt.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cảnh tối trong khu vực có vạch đường và đèn, xe buýt đứng trước và người đi bộ bên trái. Xe buýt bị che khuất tương đối mạnh bởi cấu trúc/cảnh quang.
- Nhận xét nhãn: Xe buýt chỉ có visibility khoảng 66%, box vẫn bao phần nhìn thấy; người visibility 100%.
- Cần cải thiện kịch bản: Thêm frame xe buýt rõ hơn và không che bởi vật thể cứng ngoài kịch bản; chỉ giữ mức che khuất vừa phải ở người đi bộ và vật che dự định.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Xe buýt ở giữa, người đi bộ phía trước bên phải và hai xe con ở hai bên; một xe con gần như bị che hoàn toàn.
- Nhận xét nhãn: Người và xe buýt có visibility cao. Hai xe con có visibility rất khác nhau, khoảng 0.2% và 45.7%; xe gần như khuất box chỉ còn 3×3 pixel.
- Cần cải thiện kịch bản: Điều chỉnh vị trí hai xe con để cả hai có visibility ít nhất 30% khi cần gán nhãn, hoặc loại khỏi tập dữ liệu xe con không nhìn thấy.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Cảnh đêm có xe buýt, người đi bộ và một xe con rất nhỏ ở xa bên trái. Xe con không đóng vai trò rõ trong tình huống giao thông.
- Nhận xét nhãn: Xe buýt và người có box sát, visibility 98.7% và 100%. Xe con 9×4 pixel được gán visibility 100% nhưng kích thước quá nhỏ.
- Cần cải thiện kịch bản: Rút gần camera hoặc đưa xe con vào vùng trung tâm để tạo box đủ lớn thay vì giữ vật thể quá nhỏ dưới 20×20 pixel.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Xe buýt ở phía trước và người đi bộ đứng dưới phần hông xe. Xe con không xuất hiện, mặt đường tối với đèn phản chiếu.
- Nhận xét nhãn: Xe buýt visibility khoảng 79.7%, người visibility 100%; xe buýt có thể bị che hoặc bị cắt hơn các ảnh khác.
- Cần cải thiện kịch bản: Giảm vật che ngoài kịch bản, giữ xe buýt trong khung đầy đủ hơn và thêm xe con ở vùng phía trước.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Cảnh xe buýt lớn ở phía trước và có hai người đứng hai bên/xa nhau; không có xe con nhìn thấy rõ.
- Nhận xét nhãn: Xe buýt và cả hai người đều có box sát, visibility lần lượt khoảng 98%, 100% và 99.9%.
- Cần cải thiện kịch bản: Thêm xe con và một người che khuất bởi xe buýt để mô phỏng tình huống chính của S-01 thay vì chỉ để người ở hai mép khung.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Xe buýt nằm ngang phía trước, người đi bộ ở gần giữa xe buýt; thời tiết tối và có mưa nhẹ. Xe con không xuất hiện rõ.
- Nhận xét nhãn: Xe buýt và người có box sát, visibility lần lượt khoảng 98.2% và 100%.
- Cần cải thiện kịch bản: Thêm xe con phía trước, tăng một số frame người đang băng ngang thay vì đứng gần xe buýt.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Cảnh đêm trong hầm có xe buýt lớn ở chính giữa, người đi bộ bên phải và một xe con rất nhỏ ở xa. Mặt đường sáng hơn các cảnh ngoài trời.
- Nhận xét nhãn: Xe buýt và người có box sát; xe buýt visibility 98.5%, người 100%; xe con box 81×11 pixel với visibility khoảng 9.4%.
- Cần cải thiện kịch bản: Chuyển xe con ra vị trí trước camera để box lớn hơn 20×20 và visibility trên 30%; thêm mưa hoặc phản chiếu nếu vẫn muốn thuộc ca đêm mưa.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) Xe con xuất hiện ít hoặc bị che gần như hoàn toàn nên nhiều ảnh thiếu lớp `car`; (2) Xe buýt chiếm quá lớn phần khung, dễ che người và xe khác; (3) Mưa, mặt nước và phản chiếu chưa đồng đều hoặc chưa rõ trong nhiều cảnh.
- Tình huống còn thiếu: Trẻ em, người liên tục ló ra sau xe buýt, nhiều người đi bộ cùng lúc, xe con có visibility cao và chuyển động băng qua đường rõ ràng.
- Đề xuất kịch bản cho lần chạy sau: Giữ xe buýt cách xe khoảng 10–12 m, duy trì người chính băng trước xe buýt, thêm ít nhất một xe con nhìn thấy rõ và một người che một phần sau xe buýt; tăng đa dạng thời tiết và ánh sáng nhưng vẫn giữ mưa 42, mây 66 và mặt trời −8° làm tham chiếu.
