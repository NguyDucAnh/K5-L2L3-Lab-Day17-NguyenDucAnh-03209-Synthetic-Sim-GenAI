# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh có đủ ba nhận xét bên dưới.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần lớn khung hình; có một người đi bộ chính còn thấy rõ. Khung này không ghi nhận xe con nào ở trạng thái nhìn thấy. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [224, 73, 579, 242] (visibility 0.99), person [528, 208, 42, 128] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [528, 208, 42, 128] giữ hình người khá rõ. Các box còn nhìn thấy rộng và sát đối tượng. Có thêm 3 person và 11 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt 10–12 m và camera ở chiều cao 1,6 m, sau đó bổ sung thêm frame người lộ ra từng giai đoạn sau xe buýt.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần rất lớn chiều ngang khung hình; có một người đi bộ chính còn thấy rõ. Khung này không ghi nhận xe con nào ở trạng thái nhìn thấy. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [96, 52, 659, 271] (visibility 0.94), person [620, 207, 48, 145] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [620, 207, 48, 145] giữ hình người khá rõ. Các box còn nhìn thấy rộng và sát đối tượng. Có thêm 10 person và 29 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt 10–12 m và camera ở chiều cao 1,6 m, sau đó bổ sung thêm frame người lộ ra từng giai đoạn sau xe buýt.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần lớn khung hình; có một người đi bộ chính còn thấy rõ. Khung này không ghi nhận xe con nào ở trạng thái nhìn thấy. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [133, 75, 569, 240] (visibility 0.99), person [394, 210, 40, 120] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [394, 210, 40, 120] giữ hình người khá rõ. Các box còn nhìn thấy rộng và sát đối tượng. Có thêm 0 person và 5 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt 10–12 m và camera ở chiều cao 1,6 m, sau đó bổ sung thêm frame người lộ ra từng giai đoạn sau xe buýt.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm một vùng lớn nhưng còn rộng hơn ở hai bên; có một người đi bộ chính còn thấy rõ. Có 1 xe con được ghi nhận, trong đó xe xa hoặc xe che khuất cần xem riêng. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [175, 86, 533, 230] (visibility 0.93), person [264, 200, 44, 123] (visibility 1.00), car [774, 227, 129, 39] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [264, 200, 44, 123] giữ hình người khá rõ. Các box còn nhìn thấy rộng và sát đối tượng. Có thêm 11 person và 23 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Thêm xe con trên hai làn và các độ khoảng cách khác nhau; đồng thời giữ người chính băng ngang ngoài vùng che của xe buýt.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần rất lớn chiều ngang khung hình; có một người đi bộ chính còn thấy rõ. Có 1 xe con được ghi nhận, trong đó xe xa hoặc xe che khuất cần xem riêng. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [20, 25, 713, 316] (visibility 0.99), person [409, 205, 46, 156] (visibility 1.00), car [444, 295, 77, 5] (visibility 0.01). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [409, 205, 46, 156] giữ hình người khá rõ. Có đối tượng che nhiều: car visibility 0.01. Nên giữ làm ca che khuất khó, không lọc theo visibility chỉ riêng khi bộ dữ liệu quá lớn. Có thêm 7 person và 2 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Bổ sung frame trung gian từ mức che khuất cao tới mức che ít hơn; giữ được xe buýt 10–12 m và tránh chỉ gắn nhãn cho các xe con còn dưới 20×20 px.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần lớn khung hình; có một người đi bộ chính còn thấy rõ. Khung này không ghi nhận xe con nào ở trạng thái nhìn thấy. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [180, 69, 628, 255] (visibility 0.98), person [560, 208, 44, 138] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [560, 208, 44, 138] giữ hình người khá rõ. Các box còn nhìn thấy rộng và sát đối tượng. Có thêm 2 person và 8 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt 10–12 m và camera ở chiều cao 1,6 m, sau đó bổ sung thêm frame người lộ ra từng giai đoạn sau xe buýt.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần lớn khung hình; có một người đi bộ chính còn thấy rõ. Có 2 xe con được ghi nhận, trong đó xe xa hoặc xe che khuất cần xem riêng. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [265, 88, 554, 228] (visibility 0.99), person [500, 211, 38, 119] (visibility 1.00), car [428, 283, 82, 18] (visibility 0.18), car [0, 233, 207, 71] (visibility 0.94). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [500, 211, 38, 119] giữ hình người khá rõ. Có đối tượng che nhiều: car visibility 0.18. Nên giữ làm ca che khuất khó, không lọc theo visibility chỉ riêng khi bộ dữ liệu quá lớn. Có thêm 2 person và 8 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Bổ sung frame trung gian từ mức che khuất cao tới mức che ít hơn; giữ được xe buýt 10–12 m và tránh chỉ gắn nhãn cho các xe con còn dưới 20×20 px.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần lớn khung hình; có một người đi bộ chính còn thấy rõ. Có 1 xe con được ghi nhận, trong đó xe xa hoặc xe che khuất cần xem riêng. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [190, 68, 606, 260] (visibility 0.99), car [240, 286, 38, 9] (visibility 0.03), person [272, 208, 49, 138] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [272, 208, 49, 138] giữ hình người khá rõ. Có đối tượng che nhiều: car visibility 0.03. Nên giữ làm ca che khuất khó, không lọc theo visibility chỉ riêng khi bộ dữ liệu quá lớn. Có thêm 5 person và 13 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Bổ sung frame trung gian từ mức che khuất cao tới mức che ít hơn; giữ được xe buýt 10–12 m và tránh chỉ gắn nhãn cho các xe con còn dưới 20×20 px.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần lớn khung hình; có một người đi bộ chính còn thấy rõ. Khung này không ghi nhận xe con nào ở trạng thái nhìn thấy. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [107, 52, 614, 275] (visibility 0.99), person [506, 209, 43, 133] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [506, 209, 43, 133] giữ hình người khá rõ. Các box còn nhìn thấy rộng và sát đối tượng. Có thêm 4 person và 2 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt 10–12 m và camera ở chiều cao 1,6 m, sau đó bổ sung thêm frame người lộ ra từng giai đoạn sau xe buýt.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần lớn khung hình; có một người đi bộ chính còn thấy rõ. Khung này không ghi nhận xe con nào ở trạng thái nhìn thấy. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [122, 67, 604, 255] (visibility 0.98), person [318, 210, 45, 129] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [318, 210, 45, 129] giữ hình người khá rõ. Các box còn nhìn thấy rộng và sát đối tượng. Có thêm 2 person và 1 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt 10–12 m và camera ở chiều cao 1,6 m, sau đó bổ sung thêm frame người lộ ra từng giai đoạn sau xe buýt.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm một vùng lớn nhưng còn rộng hơn ở hai bên; có một người đi bộ chính còn thấy rõ. Khung này không ghi nhận xe con nào ở trạng thái nhìn thấy. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [157, 78, 544, 239] (visibility 0.99), person [479, 212, 38, 115] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [479, 212, 38, 115] giữ hình người khá rõ. Các box còn nhìn thấy rộng và sát đối tượng. Có thêm 0 person và 1 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt 10–12 m và camera ở chiều cao 1,6 m, sau đó bổ sung thêm frame người lộ ra từng giai đoạn sau xe buýt.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần rất lớn chiều ngang khung hình; có một người đi bộ chính còn thấy rõ. Khung này không ghi nhận xe con nào ở trạng thái nhìn thấy. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [46, 32, 680, 302] (visibility 0.98), person [242, 204, 52, 146] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [242, 204, 52, 146] giữ hình người khá rõ. Các box còn nhìn thấy rộng và sát đối tượng. Có thêm 13 person và 21 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt 10–12 m và camera ở chiều cao 1,6 m, sau đó bổ sung thêm frame người lộ ra từng giai đoạn sau xe buýt.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm một vùng lớn nhưng còn rộng hơn ở hai bên; có một người đi bộ chính còn thấy rõ. Có 2 xe con được ghi nhận, trong đó xe xa hoặc xe che khuất cần xem riêng. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [242, 94, 533, 216] (visibility 0.99), car [256, 284, 80, 6] (visibility 0.03), person [513, 221, 36, 113] (visibility 1.00), car [222, 235, 23, 29] (visibility 0.27). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [513, 221, 36, 113] giữ hình người khá rõ. Có đối tượng che nhiều: car visibility 0.03, car visibility 0.27. Nên giữ làm ca che khuất khó, không lọc theo visibility chỉ riêng khi bộ dữ liệu quá lớn. Có thêm 11 person và 13 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Bổ sung frame trung gian từ mức che khuất cao tới mức che ít hơn; giữ được xe buýt 10–12 m và tránh chỉ gắn nhãn cho các xe con còn dưới 20×20 px.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần lớn khung hình; có một người đi bộ chính còn thấy rõ. Có 1 xe con được ghi nhận, trong đó xe xa hoặc xe che khuất cần xem riêng. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [130, 66, 615, 263] (visibility 0.99), person [354, 208, 48, 140] (visibility 1.00), car [779, 227, 181, 59] (visibility 0.97). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [354, 208, 48, 140] giữ hình người khá rõ. Các box còn nhìn thấy rộng và sát đối tượng. Có thêm 10 person và 20 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Thêm xe con trên hai làn và các độ khoảng cách khác nhau; đồng thời giữ người chính băng ngang ngoài vùng che của xe buýt.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần lớn khung hình; có một người đi bộ chính còn thấy rõ. Khung này không ghi nhận xe con nào ở trạng thái nhìn thấy. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [175, 86, 564, 230] (visibility 0.98), person [650, 211, 38, 122] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [650, 211, 38, 122] giữ hình người khá rõ. Các box còn nhìn thấy rộng và sát đối tượng. Có thêm 11 person và 30 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt 10–12 m và camera ở chiều cao 1,6 m, sau đó bổ sung thêm frame người lộ ra từng giai đoạn sau xe buýt.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần lớn khung hình; có 2 người đi bộ còn thấy rõ. Khung này không ghi nhận xe con nào ở trạng thái nhìn thấy. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [142, 61, 629, 271] (visibility 0.98), person [604, 207, 48, 145] (visibility 1.00), person [759, 187, 53, 187] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [604, 207, 48, 145] giữ hình người khá rõ. Box người đi bộ [759, 187, 53, 187] giữ hình người khá rõ. Các box còn nhìn thấy rộng và sát đối tượng. Có thêm 2 person và 2 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Tạo thêm ca có hai người băng qua với vị trí khác nhau, đảm bảo mỗi người còn phần thân nên box không bị cắt rời.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần rất lớn chiều ngang khung hình; có một người đi bộ chính còn thấy rõ. Khung này không ghi nhận xe con nào ở trạng thái nhìn thấy. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [139, 39, 656, 298] (visibility 0.98), person [278, 206, 53, 148] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [278, 206, 53, 148] giữ hình người khá rõ. Các box còn nhìn thấy rộng và sát đối tượng. Có thêm 0 person và 1 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt 10–12 m và camera ở chiều cao 1,6 m, sau đó bổ sung thêm frame người lộ ra từng giai đoạn sau xe buýt.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần rất lớn chiều ngang khung hình; có một người đi bộ chính còn thấy rõ. Khung này không ghi nhận xe con nào ở trạng thái nhìn thấy. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [102, 46, 726, 292] (visibility 0.99), person [530, 205, 52, 163] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [530, 205, 52, 163] giữ hình người khá rõ. Các box còn nhìn thấy rộng và sát đối tượng. Có thêm 12 person và 14 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt 10–12 m và camera ở chiều cao 1,6 m, sau đó bổ sung thêm frame người lộ ra từng giai đoạn sau xe buýt.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần lớn khung hình; có một người đi bộ chính còn thấy rõ. Khung này không ghi nhận xe con nào ở trạng thái nhìn thấy. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [215, 80, 582, 237] (visibility 0.99), person [501, 210, 27, 126] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [501, 210, 27, 126] giữ hình người khá rõ. Các box còn nhìn thấy rộng và sát đối tượng. Có thêm 0 person và 4 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt 10–12 m và camera ở chiều cao 1,6 m, sau đó bổ sung thêm frame người lộ ra từng giai đoạn sau xe buýt.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần lớn khung hình; có một người đi bộ chính còn thấy rõ. Khung này không ghi nhận xe con nào ở trạng thái nhìn thấy. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [150, 63, 594, 258] (visibility 0.99), person [583, 209, 41, 128] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [583, 209, 41, 128] giữ hình người khá rõ. Các box còn nhìn thấy rộng và sát đối tượng. Có thêm 5 person và 9 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt 10–12 m và camera ở chiều cao 1,6 m, sau đó bổ sung thêm frame người lộ ra từng giai đoạn sau xe buýt.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần rất lớn chiều ngang khung hình; có một người đi bộ chính còn thấy rõ. Có 2 xe con được ghi nhận, trong đó xe xa hoặc xe che khuất cần xem riêng. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [161, 60, 687, 271] (visibility 0.98), car [307, 294, 6, 2] (visibility 0.00), person [255, 206, 54, 154] (visibility 1.00), car [49, 234, 129, 77] (visibility 0.58). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [255, 206, 54, 154] giữ hình người khá rõ. Có đối tượng che nhiều: car visibility 0.00. Nên giữ làm ca che khuất khó, không lọc theo visibility chỉ riêng khi bộ dữ liệu quá lớn. Có thêm 0 person và 1 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Bổ sung frame trung gian từ mức che khuất cao tới mức che ít hơn; giữ được xe buýt 10–12 m và tránh chỉ gắn nhãn cho các xe con còn dưới 20×20 px.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần lớn khung hình; có một người đi bộ chính còn thấy rõ. Khung này không ghi nhận xe con nào ở trạng thái nhìn thấy. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [230, 74, 552, 249] (visibility 0.86), person [574, 208, 44, 137] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [574, 208, 44, 137] giữ hình người khá rõ. Các box còn nhìn thấy rộng và sát đối tượng. Có thêm 5 person và 14 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt 10–12 m và camera ở chiều cao 1,6 m, sau đó bổ sung thêm frame người lộ ra từng giai đoạn sau xe buýt.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần rất lớn chiều ngang khung hình; có một người đi bộ chính còn thấy rõ. Khung này không ghi nhận xe con nào ở trạng thái nhìn thấy. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [159, 51, 683, 282] (visibility 0.98), person [485, 206, 49, 153] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [485, 206, 49, 153] giữ hình người khá rõ. Các box còn nhìn thấy rộng và sát đối tượng. Có thêm 0 person và 1 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt 10–12 m và camera ở chiều cao 1,6 m, sau đó bổ sung thêm frame người lộ ra từng giai đoạn sau xe buýt.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần lớn khung hình; có một người đi bộ chính còn thấy rõ. Khung này không ghi nhận xe con nào ở trạng thái nhìn thấy. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [109, 59, 628, 274] (visibility 0.66), person [304, 207, 53, 150] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [304, 207, 53, 150] giữ hình người khá rõ. Các box còn nhìn thấy rộng và sát đối tượng. Có thêm 0 person và 1 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt 10–12 m và camera ở chiều cao 1,6 m, sau đó bổ sung thêm frame người lộ ra từng giai đoạn sau xe buýt.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm một vùng lớn nhưng còn rộng hơn ở hai bên; có một người đi bộ chính còn thấy rõ. Có 2 xe con được ghi nhận, trong đó xe xa hoặc xe che khuất cần xem riêng. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [145, 69, 547, 248] (visibility 0.99), car [294, 283, 3, 3] (visibility 0.00), person [538, 211, 33, 117] (visibility 1.00), car [664, 235, 57, 36] (visibility 0.46). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [538, 211, 33, 117] giữ hình người khá rõ. Có đối tượng che nhiều: car visibility 0.00, car visibility 0.46. Nên giữ làm ca che khuất khó, không lọc theo visibility chỉ riêng khi bộ dữ liệu quá lớn. Có thêm 1 person và 12 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Bổ sung frame trung gian từ mức che khuất cao tới mức che ít hơn; giữ được xe buýt 10–12 m và tránh chỉ gắn nhãn cho các xe con còn dưới 20×20 px.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần rất lớn chiều ngang khung hình; có một người đi bộ chính còn thấy rõ. Có 1 xe con được ghi nhận, trong đó xe xa hoặc xe che khuất cần xem riêng. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [211, 52, 654, 279] (visibility 0.99), person [482, 209, 48, 146] (visibility 1.00), car [113, 230, 9, 4] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [482, 209, 48, 146] giữ hình người khá rõ. Các box còn nhìn thấy rộng và sát đối tượng. Có thêm 3 person và 1 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Thêm xe con trên hai làn và các độ khoảng cách khác nhau; đồng thời giữ người chính băng ngang ngoài vùng che của xe buýt.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm một vùng lớn nhưng còn rộng hơn ở hai bên; có một người đi bộ chính còn thấy rõ. Khung này không ghi nhận xe con nào ở trạng thái nhìn thấy. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [342, 78, 492, 243] (visibility 0.80), person [383, 209, 29, 131] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [383, 209, 29, 131] giữ hình người khá rõ. Các box còn nhìn thấy rộng và sát đối tượng. Có thêm 6 person và 6 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt 10–12 m và camera ở chiều cao 1,6 m, sau đó bổ sung thêm frame người lộ ra từng giai đoạn sau xe buýt.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần rất lớn chiều ngang khung hình; có 2 người đi bộ còn thấy rõ. Khung này không ghi nhận xe con nào ở trạng thái nhìn thấy. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [97, 61, 670, 274] (visibility 0.98), person [665, 206, 53, 152] (visibility 1.00), person [904, 207, 40, 92] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [665, 206, 53, 152] giữ hình người khá rõ. Box người đi bộ [904, 207, 40, 92] giữ hình người khá rõ. Các box còn nhìn thấy rộng và sát đối tượng. Có thêm 13 person và 22 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Tạo thêm ca có hai người băng qua với vị trí khác nhau, đảm bảo mỗi người còn phần thân nên box không bị cắt rời.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm phần lớn khung hình; có một người đi bộ chính còn thấy rõ. Khung này không ghi nhận xe con nào ở trạng thái nhìn thấy. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [227, 75, 598, 245] (visibility 0.98), person [404, 209, 40, 131] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [404, 209, 40, 131] giữ hình người khá rõ. Các box còn nhìn thấy rộng và sát đối tượng. Có thêm 2 person và 8 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt 10–12 m và camera ở chiều cao 1,6 m, sau đó bổ sung thêm frame người lộ ra từng giai đoạn sau xe buýt.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Cảnh lấy theo hướng dashcam ban đêm mưa, xe buýt chiếm một vùng lớn nhưng còn rộng hơn ở hai bên; có một người đi bộ chính còn thấy rõ. Có 1 xe con được ghi nhận, trong đó xe xa hoặc xe che khuất cần xem riêng. Bố cục vị trí xe buýt ngang trước và người băng qua phía trước nhìn đúng hướng S-01; mức mưa, phản chiếu trên mặt đường và màu ánh sáng cần được xem trực tiếp trong ảnh gốc.
- Nhận xét nhãn: Nhãn ghi bus [275, 89, 539, 226] (visibility 0.98), car [295, 278, 81, 11] (visibility 0.09), person [599, 211, 38, 117] (visibility 1.00). Bounding box xe buýt bao phần nhìn thấy và gần sát. Box người đi bộ [599, 211, 38, 117] giữ hình người khá rõ. Có đối tượng che nhiều: car visibility 0.09. Nên giữ làm ca che khuất khó, không lọc theo visibility chỉ riêng khi bộ dữ liệu quá lớn. Có thêm 9 person và 25 car không còn bbox vì bị che hoàn toàn; các instance này phải giữ visibility 0, không coi là nhãn sai.
- Cần cải thiện kịch bản: Bổ sung frame trung gian từ mức che khuất cao tới mức che ít hơn; giữ được xe buýt 10–12 m và tránh chỉ gắn nhãn cho các xe con còn dưới 20×20 px.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. Xe buýt chiếm diện tích lớn và che khuất phần trung tâm khung hình, nên người/xe con phía sau thường có visibility thấp.
  2. Người đi bộ chủ yếu chỉ ở một vị trí nhỏ bên cạnh buýt, thiếu nhiều hướng bước, kích thước và mức che khác nhau.
  3. Xe con xa hoặc bị che thường còn box rất nhỏ hoặc visibility gần 0, nên dễ gây mất cân bằng nhãn.
- Tình huống còn thiếu: trẻ em xuất hiện từ sau buýt, nhiều người băng qua cùng lúc, xe con chạy hai làn, người mặc quần áo đa dạng, mưa nặng hơn và góc camera thay đổi.
- Đề xuất kịch bản lần sau: giữ bus cách camera 10–12 m nhưng thêm nhiều trục đường và mức mưa/sương; bổ sung 20–30 frame trung gian khi người lộ ra sau buýt; tăng độ che có kiểm soát; giữ các xe con nhìn thấy rõ trên hai làn; lọc box dưới 20×20 px nếu không có thông tin che khuất bổ sung.
