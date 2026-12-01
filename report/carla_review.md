# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trên đường rộng trước tòa nhà sọc đỏ, xe buýt chắn gần hết hai làn, người đi bộ đã ra giữa đường phía trước thân xe. Trời tối, có ánh phản chiếu yếu trên mặt đường và chưa thấy rõ vệt mưa.
- Nhận xét nhãn: Box người 42×128 px ôm từ đầu đến giày. Mask xe bao thân và bánh, chừa phần người ở phía trước. Hai nhãn đủ rõ để giữ.
- Cần cải thiện kịch bản: Thêm frame tại cùng vị trí trước khi người hiện toàn thân, lúc mới nhô đầu và vai khỏi mép thân xe.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Tán cây chồng lên cửa sổ phía đuôi xe, đầu xe sát tường đá bên phải. Người đi bộ đã hiện trọn phía trước bánh trước. Mảng phản chiếu đèn trên mặt đường gợi bề mặt ướt.
- Nhận xét nhãn: Mask xe bỏ phần tán cây ở góc trên trái, `visibility = 0.938`. Box bao toàn bộ phần xe còn hiện. Box người bao hết giày và thân.
- Cần cải thiện kịch bản: Dịch đường đi bộ 0,5–1 m về phía tán cây hoặc mép xe để lấy thêm ca hai lớp che với người mới ló ra.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ở đường giao có nhiều cột đèn, xe buýt chắn ngang và người đứng lệch trái gần vạch vàng. Mặt đường sáng khá đều, dấu hiệu mưa yếu.
- Nhận xét nhãn: Box người 40×120 px và xe 569×240 px bám sát kích thước nhìn thấy. Mask người tách được quần áo màu nâu khỏi nền sáng tương tự.
- Cần cải thiện kịch bản: Bổ sung một lần chạy cùng giao lộ với mặt trời −12° và giữ nguyên đèn đường, để so độ tương phản người trên nền đường.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cây ở vỉa hè trái che phần đuôi xe buýt. Người đi bộ ở cạnh lề trái và có một ô tô đỏ trên nhánh đường bên phải. Trời tối, có vệt sáng đèn xe trên đường.
- Nhận xét nhãn: Mask xe buýt chừa vùng thân cây, `visibility = 0.926`. Xe đỏ 129×39 px hiện thành một vật thể riêng và được đánh nhãn. Người đi bộ tuy tối nhưng còn thấy đầu và chân.
- Cần cải thiện kịch bản: Giữ ô tô trên nhánh phải, thêm một lượt cho người xuất phát sau thân cây và đi từ lề trái vào làn.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt rất lớn, đuôi sát mép trái, đầu gần vỉa hè lát gạch có chậu cây. Người đi bộ ở gần camera, mặt đường sáng nhiều hơn dấu hiệu mưa.
- Nhận xét nhãn: Box người 46×156 px rõ. Nhãn `car` 77×5 px, `visibility = 0.012`, chỉ là một dải rất mảnh dưới xe buýt nên lọc khỏi tập huấn luyện chính.
- Cần cải thiện kịch bản: Tăng khoảng cách xe buýt lên 14–16 m ở một lượt và đổi vị trí ô tô phía sau để thấy được ít nhất một góc nhận diện được.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Người đi bộ lệch phải, đứng trước phần đầu xe buýt, gần một nhánh cua và dãy nhà mái đỏ. Ánh sáng trên mặt đường khá đều, ít dấu hiệu mưa.
- Nhận xét nhãn: Box người 44×138 px sát dáng đi, mask xe chừa phần người và vùng giữa các bánh. Không thấy ô tô khác đủ rõ ở đường cua.
- Cần cải thiện kịch bản: Đổi hướng băng đường ở khúc cua, lấy người từ phía nhà bên phải đi về trái và lưu frame ngay khi rời lề.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đường có thêm xe con ở bên trái và vệt đỏ phản chiếu dưới xe buýt. Người băng đường gần giữa khung hình, phù hợp bố cục S-01 hơn những ảnh chỉ có một xe.
- Nhận xét nhãn: Xe xanh bên trái có box 207×71 px và mask đủ rõ để giữ. Xe thứ hai chỉ lộ 82×18 px dưới xe buýt, `visibility = 0.183`, phù hợp để rà ca che nặng hơn là làm mẫu ô tô chính.
- Cần cải thiện kịch bản: Đổi khoảng cách giữa hai xe để xe trong nền dần lộ đầu hoặc bánh, lưu một chuỗi thay vì chỉ lấy lát cắt mảnh.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong đoạn hầm có đèn trần sáng và một cột lớn bên trái. Xe buýt chắn ngang, người đã hiện bên trái thân xe. Nền đường có mảng bóng, mái hầm làm cảnh khác với mưa ngoài trời.
- Nhận xét nhãn: Box người 49×138 px rõ dù đứng sát vùng tối. Nhãn ô tô 38×9 px, `visibility = 0.031`, rất khó nhận ra độc lập với phản sáng và nên lọc khỏi tập chính.
- Cần cải thiện kịch bản: Lấy thêm các frame tại cửa hầm, nơi có thể thấy mưa ngoài trời và độ sáng thay đổi rõ từ trong ra ngoài.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Xe buýt chắn trước dãy nhà trắng, người đi bộ gần vạch làn bên phải. Ô cửa sổ xe lồng với hoa văn tòa nhà phía sau. Mặt đường sáng và vệt mưa khó quan sát.
- Nhận xét nhãn: Mask xe vẫn bao thân, kính và bánh. Box người 43×133 px đủ sát, tách được người khỏi dải sẫm trên thân xe.
- Cần cải thiện kịch bản: Chạy đối chứng cùng phông nhà với mưa 65/100 và một lượt tắt bớt đèn đường, để tách ảnh hưởng thời tiết và ánh sáng nền.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Xe buýt nằm ngang đoạn cua có dải cỏ bên phải. Người đi bộ trùng nền bánh sau sẫm màu, nhưng vẫn nhìn được hết dáng. Mặt đường chỉ có mảng sáng nhẹ.
- Nhận xét nhãn: Box người 45×129 px và `visibility = 1.0` hợp với hình người nhìn thấy. Mask người tách được khỏi bánh tối ở vị trí chồng hình.
- Cần cải thiện kịch bản: Dịch điểm băng qua vài mét dọc đường cong và lấy cả hai hướng đi để thay đổi nền phía sau chân người.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Xe buýt chắn ngang đường có tường gạch và hàng cây, người ở phía trước gần trung tâm. Mặt đường loang sáng thành mảng, dù khó thấy mưa đang rơi.
- Nhận xét nhãn: Mask xe dừng đúng theo thân và hai bánh. Box người 38×115 px tách được chân khỏi mảng phản sáng và đủ rõ để giữ.
- Cần cải thiện kịch bản: Giữ nguyên xe và người, chạy thêm ba mức mưa 25, 42 và 65/100 tại cùng khung hình để đối chiếu độ rõ của phản chiếu.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt chiếm phần lớn ảnh trước dãy cửa cuốn. Người đi bộ lệch trái, trùng hình với bánh sau. Đường đêm sáng, chưa thấy rõ hạt mưa.
- Nhận xét nhãn: Box người 52×146 px bao đủ dáng bước và vùng màu chừa phần bánh ngay sau người. Box xe lớn, hợp với phối cảnh của ảnh.
- Cần cải thiện kịch bản: Thêm ca camera cách xe 15 và 20 m để đo ảnh hưởng tỷ lệ vật thể khi người nằm sát bánh xe trong hình.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Tường đá bên phải có một vùng đèn rất sáng, bên trái thấy ánh xe ở phần đuôi xe buýt. Người đi bộ rõ dù tương phản kém hơn vùng tường.
- Nhận xét nhãn: Ô tô #2 chỉ lộ dải 80×6 px, `visibility = 0.028`, nên lọc khỏi tập chính. Ô tô #17 có box 23×29 px và `visibility = 0.265`, có thể giữ riêng để đánh giá che khuất sau khi xác nhận ở ảnh gốc.
- Cần cải thiện kịch bản: Thêm hai vị trí ô tô ở đầu nhánh trái sao cho một ca lộ đầu xe và một ca lộ nửa thân. Giảm điểm sáng trên tường ở một lượt đối chứng.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Xe đỏ xuất hiện bên phải sau xe buýt, gần mép ảnh. Người đi bộ đã ra giữa làn. Đèn ở tường phía sau tạo nền tối–sáng rõ, mưa khó thấy trực tiếp.
- Nhận xét nhãn: Xe đỏ 181×59 px đủ nhận diện, mask tách được vệt đèn. Xe bị giới hạn bởi mép ảnh phải, nên ghi nhận ca sát biên. Nhãn người bám sát đầu và chân.
- Cần cải thiện kịch bản: Cho xe đỏ xuất hiện sớm hơn một vài frame để có đối chiếu giữa lúc sát biên phải và lúc đi trọn vào khung.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Xe buýt gần tường đá bên phải, bánh sau sát vạch giáp vỉa hè trái. Người đi bộ ở sát đầu xe, phản sáng mạnh trên mặt đường bên dưới.
- Nhận xét nhãn: Box người 38×122 px giữ cả chân ở vùng tối sát bánh trước. Mask bus tách khỏi tường và mặt đường phản sáng.
- Cần cải thiện kịch bản: Lấy thêm chuỗi người băng từ góc đầu xe ra đường, rồi đảo hướng đi để thu người có dáng nhìn chính diện thay cho ảnh nghiêng.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có hai người ở nửa phải. Một người đang băng ngang sát đầu xe buýt, người còn lại đứng trên vỉa hè gần ghế. Đường phản chiếu đèn khá rõ.
- Nhận xét nhãn: Hai người có box riêng 48×145 và 53×187 px. Cả hai gần như nhìn thấy toàn thân. Mask xe chừa người đang băng ngay trước bánh.
- Cần cải thiện kịch bản: Cho người ở vỉa hè bước xuống sau người thứ nhất khoảng 1–2 giây để tạo thêm ca hai người che nhau một phần.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Người đi bộ đã qua gần vạch vàng bên trái, xe buýt chắn ngang cạnh tường gạch. Mặt đường có vùng phản sáng bên trái và phần giữa khá trống.
- Nhận xét nhãn: Mask người bám sát chân đang bước, dù thân chồng nền tối ở phần đuôi xe. Box 53×148 px còn đủ khoảng nhìn rõ đầu và giày để giữ.
- Cần cải thiện kịch bản: Đổi điểm bắt đầu người từ phía sau đuôi xe, lấy ba mốc mới ló ra, đến vạch vàng và rời làn trước camera.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt chiếm gần hết chiều ngang, đuôi gần mép trái và người đi bộ ở giữa làn ngay trước thân xe. Vạch rẽ phía phải còn thấy trên mặt đường bóng.
- Nhận xét nhãn: Box bus 726×292 px rất lớn so với khung hình. Box người 52×163 px và mask đủ rõ, nhưng cặp đối tượng đều thuộc cỡ lớn.
- Cần cải thiện kịch bản: Thêm hai điểm camera lùi hơn trong cùng cảnh, giữ vạch rẽ, để có mẫu xe và người cỡ trung bình giữa vùng phản sáng.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ở giao lộ có đèn đỏ, người đi bộ hiện thành dáng nghiêng hẹp phía trước xe buýt. Mặt đường ướt có một vệt phản chiếu ở bên phải, không thấy rõ xe chờ.
- Nhận xét nhãn: Box người 27×126 px hẹp do hướng cơ thể, đầu và chân vẫn rõ. Box hẹp này phù hợp ảnh và nên giữ. Mask xe chừa các phần nền ngoài thân.
- Cần cải thiện kịch bản: Đặt một xe con ở làn chờ đèn đỏ và thử hướng người đi chéo khoảng 30° để bổ sung dáng chính diện hơn.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Xe buýt chắn dưới kết cấu cầu với trụ bên phải, người qua đường gần bánh trước. Đèn phía trên làm nền dưới cầu sáng, mưa ngoài trời khó nhận ra.
- Nhận xét nhãn: Box và mask người tách khỏi bánh tối. Mask bus không phủ trụ nằm ngay cạnh đầu xe. Hai đối tượng chính hiện gần trọn.
- Cần cải thiện kịch bản: Dịch xe theo hướng trụ sao cho trụ che một phần đầu xe và đặt đường đi bộ qua mép bóng trụ.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ở giao lộ trước cầu, đầu ô tô tối ló ở mép trái xe buýt, người đi bộ nằm giữa ô tô và thân xe trong hình. Có phản sáng đèn pha trước camera.
- Nhận xét nhãn: Giữ box `car#4` 129×77 px, `visibility = 0.580`, vì còn thấy đầu xe. Lọc mẩu `car#2` 6×2 px, `visibility = 0.001`. Box người độc lập với hai xe.
- Cần cải thiện kịch bản: Thay vị trí xe con theo ba nấc để tạo độ lộ khác nhau ở cùng mức mưa, thay vì chỉ giữ một góc ló đầu.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cột lớn bên trái che phần đuôi xe buýt trong hầm, đầu xe nằm dưới dải đèn tường sáng. Người đi bộ đã qua vùng sáng bên phải cột.
- Nhận xét nhãn: `visibility` của bus là 0.862. Mask dừng ở biên cột, box bao phần xe còn thấy. Box người 44×137 px đủ sát từ đầu đến giày.
- Cần cải thiện kịch bản: Tạo chuỗi người bước từ bóng cột sang vùng đèn và lấy thêm một lượt ngay ngoài cửa hầm để đối chiếu.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới kết cấu dầm sáng, xe buýt chắn ngang đường cạnh cửa xanh. Người đi bộ rõ ngay giữa làn, mặt đường sáng đều và ít dấu hiệu mưa trực tiếp.
- Nhận xét nhãn: Box người 49×153 px và mask đều rõ, box xe bao đúng thân lớn. Nền có dầm và nhiều chi tiết nhưng không thấy mask chính lem sang các vùng này.
- Cần cải thiện kịch bản: Giữ góc nhìn, thêm lần chạy khi camera nằm ngoài vùng sáng của dầm và giảm cường độ đèn để kiểm tra ca nền tối tương ứng.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cột giữa khung che một mảng lớn thân xe, người đi ngang trước mặt cột rất khó nhận ra trong ảnh tối. Cảnh thể hiện che khuất xe và tương phản thấp của người.
- Nhận xét nhãn: Mask xe tách làm hai mảng, `visibility = 0.660`. Box xe bao cả hai mảng nên có phần nền cột ở giữa. Người có `visibility = 1.0` theo nhãn mô phỏng nhưng tương phản rất thấp, nên giữ riêng cho ca thiếu sáng.
- Cần cải thiện kịch bản: Lấy thêm hai vị trí camera lệch ngang qua cột và thử tăng đèn nền nhẹ để phân biệt ảnh tối với lúc người thực sự bị che.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Xe buýt chắn gần vạch qua đường, người đi bộ là dáng tối ngay phía trước xe. Có phần xe đỏ ló bên phải, mặt đường tại giao lộ phản chiếu đèn.
- Nhận xét nhãn: Giữ `car#6` 57×36 px, `visibility = 0.457`, để rà ca che khuất. `car#2` chỉ 3×3 px nên lọc. Box người 33×117 px bao đúng dáng đứng trên nền tối.
- Cần cải thiện kịch bản: Giữ vạch qua đường làm mốc, lấy thêm frame người ở hai đầu vạch và đặt xe đỏ xa hơn phía đuôi để thay đổi mức che.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Xe buýt chắn giữa đoạn đường sáng dưới dầm. Người đi bộ ở trung tâm vạch làn, nền trái sâu và có phản sáng kéo dài. Mưa không rõ dưới phần có mái.
- Nhận xét nhãn: `car#4` đạt `visibility = 1.0` nhưng chỉ 9×4 px nên khó nhận diện, cần lọc khỏi tập chính. Mask người và xe buýt rõ và đủ lớn.
- Cần cải thiện kịch bản: Đặt thêm một ô tô ở khoảng cách trung bình theo nhánh trái. Giữ xe xa để đo riêng ảnh hưởng kích thước lên khả năng nhận diện.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Phần tường tối bên trái che đuôi xe buýt, người đi bộ nằm ngay đường ranh tối gần vạch vàng. Phía tường phải sáng hơn rõ và đường có ánh phản chiếu.
- Nhận xét nhãn: Bus có `visibility = 0.797`, mask không tô qua phần tường che. Box người 29×131 px khớp dáng tối. `visibility = 1.0` của người phản ánh che khuất theo mô phỏng, còn ảnh gốc có tương phản thấp.
- Cần cải thiện kịch bản: Lấy thêm frame ở hai phía đường ranh sáng, đồng thời dịch đường đi bộ một chút để có cả ca bị tường che và ca chỉ thiếu sáng.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Có một người đang qua đường sát đầu xe buýt và một người nhỏ hơn ở vỉa hè bên phải. Dãy nhà nhiều tầng ở sau xe, nền đường có phản sáng.
- Nhận xét nhãn: Người ở xa vẫn có box 40×92 px và `visibility = 0.999`, đủ nhận diện và nên giữ cùng người gần 53×152 px. Hai box tách biệt.
- Cần cải thiện kịch bản: Cho người ở vỉa hè đi ngược chiều người băng đường và lưu lúc hai dáng bắt đầu chồng nhau trong ảnh.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Xe buýt chắn đường gần cột đèn ở mép đầu xe. Người đi bộ đi qua trước bánh sau, trên nền bánh và dải thân xe tối, trời đêm nhưng đường sáng.
- Nhận xét nhãn: Box người 40×131 px bao toàn thân. Mask người tách được dáng khỏi bánh sẫm, còn box xe gồm đúng thân và gương ở vùng gần cột.
- Cần cải thiện kịch bản: Đổi trang phục người đi bộ giữa màu tối và có phản quang tại cùng vị trí, để đánh giá tác động của nền gần bánh xe.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Xe buýt chắn sát tường đá bên phải có một vệt đèn tròn. Người đi bộ nằm trước đầu xe. Chỉ có một lát ô tô nhỏ dưới bên trái thân xe buýt.
- Nhận xét nhãn: Ô tô 81×11 px, `visibility = 0.094`, khó phân biệt nếu ẩn overlay, nên lọc khỏi tập chính. Box người 38×117 px giữ đủ dáng trên vùng đường sáng.
- Cần cải thiện kịch bản: Dịch ô tô ra xa thân xe buýt theo chiều ngang ở lần chạy sau, để thu ca thấy được cụm đèn và phần thân có thể nhận dạng.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: **Bố cục lặp lại.** Cả 30 ảnh có box người chính #3 và xe buýt #1. Người chính có `visibility ≥ 0.999` theo nhãn mô phỏng ở cả 30 ảnh. Chỉ 02 ảnh có box cho người thứ hai (`8a6f0943.png`, `e04b23dc.png`). **Ô tô xuất hiện ít và khó đọc.** 10/30 ảnh có ít nhất một box `car`. Chỉ 6/30 có box `car` từ 20×20 px trở lên theo cả hai chiều. Các box 3×3 và 6×2 px minh họa trường hợp nhãn có mặt nhưng hình không đủ để nhận diện. **Dấu hiệu mưa chưa nhất quán.** Mặt đường thường có phản sáng, nhưng vệt mưa khó thấy ở nhiều cảnh sáng như `1351ff43.png`. Ở các ảnh trong hầm như `40394169.png` và `aa16401a.png`, nguồn sáng chính đến từ đèn trần.
- Tình huống còn thiếu: Còn thiếu chuỗi người xuất hiện dần sau đầu hoặc đuôi xe buýt, ca nhiều người băng qua ở các hướng khác nhau, ca ô tô rõ trong dòng giao thông và ca mưa ngoài trời đủ dễ quan sát. `ba18d40f.png` và `dc597ecd.png` là các ca tương phản thấp hữu ích. Cần thêm cảnh người thực sự bị che, vì nhãn của người chính trong cả hai ảnh vẫn có `visibility = 1.0`.
- Đề xuất kịch bản cho lần chạy sau: Giữ Town03 và camera gốc cho lượt đối chiếu, rồi chạy thêm ít nhất ba seed với khoảng cách xe buýt khoảng 8, 12 và 18 m. Dùng các cặp thử mức mưa 25, 42 và 65/100 cùng mặt trời −8° và −12°, ưu tiên cảnh ngoài trời và cửa hầm. Đặt lại điểm xuất phát người để thu ba giai đoạn vừa ló ra, che một phần và nhìn thấy đầy đủ. Lưu thêm trường hợp hai người và ô tô ở hai khoảng cách, sau đó kiểm tra phân bố kích thước box, `visibility` và số lớp trên mỗi ảnh.

### Kiểm tra định lượng nhãn

Các số dưới đây tính trên 30 ảnh đã review, từ `labels_carla/objects.json`. Box nhìn thấy là mục có `bbox_xywh`. Ngưỡng 20 px ở đây dùng để kiểm tra độ rõ của nhãn.

| Lớp | Ảnh có box | Số box | Box có ít nhất một chiều dưới 20 px | Visibility trung vị | Visibility thấp nhất |
| --- | ---: | ---: | ---: | ---: | ---: |
| `person` | 30/30 | 32 | 0 | 1.000 | 0.999 |
| `car` | 10/30 | 14 | 8 | 0.224 | 0.001 |
| `bus` | 30/30 | 30 | 0 | 0.985 | 0.660 |

Giữ riêng `ba18d40f.png` để rà mask xe bị cột chia thành hai phần và `dc597ecd.png` để rà người tương phản thấp. Cả hai ảnh có box người chính với `visibility = 1.000`, cho thấy chỉ số này nên đọc cùng ảnh gốc. Trong 14 box ô tô, 8 box có một chiều dưới 20 px. Đề xuất giữ các mẩu này trong danh sách theo dõi ca khó, đồng thời lọc khỏi tập huấn luyện chính nếu ảnh gốc không đủ thông tin nhận diện.

### Các lượt mô phỏng đề xuất

| Lượt thử | Thay đổi so với S-01 | Kiểm tra trên ảnh xuất ra |
| --- | --- | --- |
| Mưa ngoài trời | Giữ camera, xe, vị trí xuất phát và seed. Thử lần lượt mưa 25, 42 và 65/100 ở cùng khung giờ. | So vệt mưa, mặt đường và khả năng nhận diện người. Dùng cùng vị trí để so từng cặp ảnh. |
| Người ló ra sau xe buýt | Giữ ánh sáng và thời tiết. Đặt người sau đuôi xe rồi lấy frame lúc còn bị che, vừa ló ra và đã thấy toàn thân. | Kiểm tra box bám phần nhìn thấy, mask chừa xe buýt và mức `visibility` thay đổi theo tiến trình. |
| Giao thông và tỷ lệ vật thể | Đổi seed hoặc mật độ ở lượt riêng. Lấy thêm khoảng cách xe buýt 8, 12 và 18 m khi giữ các yếu tố còn lại. | Đếm số ảnh có ô tô nhận diện được, số người trong khung và phân bố kích thước box. |
