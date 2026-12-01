# Ảnh sinh bằng AI

## Công cụ và số lượng

- **Sinh ảnh.** OpenAI ImageGen tích hợp trong Codex, một lần sinh cho mỗi khung ảnh. Tất cả ảnh nộp có kích thước 1672 × 941 px.
- **Quy trình gán nhãn.** Dùng YOLO11s để gợi ý box, sau đó đối chiếu từng ảnh với lớp phủ để sửa lớp và tọa độ, bổ sung vật thể bị sót và bỏ phát hiện nhầm. XML dùng đúng ba lớp `person`, `car` và `bus`. Người lái xe hai bánh được gán `person`. Các mẩu dưới 20 px theo một chiều hoặc không đủ rõ để nhận diện được bỏ qua. [Tài liệu YOLO11](https://docs.ultralytics.com/models/yolo11/)
- **Số ảnh.** Có 27 lượt yêu cầu, 24 lượt trả về ảnh và 20 ảnh giữ lại. Công cụ không trả ảnh ở 3 lượt. Loại 4 ảnh sau khi đối chiếu với kịch bản và ghi lý do ở phần prompt.

| Nhóm | Tình huống | Ảnh sinh được | Ảnh giữ |
| --- | --- | ---: | ---: |
| G1 | Trẻ em xuất hiện sau xe buýt đỗ | 8 | 4 |
| G2 | Đêm mưa, người băng qua đường | 4 | 4 |
| G3 | Ngõ hẹp ban ngày, người và xe đỗ | 4 | 4 |
| G4 | Sương mù hoặc ngược sáng | 4 | 4 |
| G5 | Giờ tan tầm đông đúc | 4 | 4 |
| **Tổng** | | **24** | **20** |

## Rà theo từng ảnh

| Ảnh | `person` | `car` | `bus` | Nhận xét |
| --- | ---: | ---: | ---: | --- |
| [g1_01.png](../ai_images/g1_01.png) | 1 | 1 | 1 | Xe buýt trắng che một phần người mang ba lô xanh ở phía trái đuôi xe. Góc nhìn sát mặt đường cho thấy rõ vị trí ô tô phía xa. |
| [g1_02.png](../ai_images/g1_02.png) | 2 | 0 | 1 | Xe đón học sinh đỗ sát lề, trẻ mới hiện một phần ở phía phải xe. Người lớn trên vỉa hè có box riêng. |
| [g1_03.png](../ai_images/g1_03.png) | 2 | 1 | 1 | Xe xanh che bớt thân người mang ba lô đỏ. Nhân viên điều tiết dễ phân biệt trên vỉa hè bên phải. |
| [g1_04.png](../ai_images/g1_04.png) | 5 | 0 | 1 | Học sinh đang bước sang phải trên vỉa hè. Đuôi xe buýt trắng xanh che một phần thân và chân phía sau, còn chân đang bước thấy rõ. Có người điều tiết bên phải và ba học sinh ở xa bên trái. |
| [g2_01.png](../ai_images/g2_01.png) | 4 | 2 | 0 | Người cầm ô đi qua vạch, xe đi ngược chiều và các tay lái xe hai bánh ở xa. Vệt sáng dưới xe là phản chiếu mặt đường. |
| [g2_02.png](../ai_images/g2_02.png) | 10 | 7 | 1 | Áo mưa sáng của người băng qua nổi trên nền xe buýt. Hai người đi xe máy gần camera và các vật thể chồng nhau làm tăng độ khó khi gán box. |
| [g2_03.png](../ai_images/g2_03.png) | 4 | 6 | 0 | Hai người cầm ô băng ngang ở các vị trí khác nhau. Cần tách hình người khỏi ô và vệt phản chiếu. |
| [g2_04.png](../ai_images/g2_04.png) | 1 | 2 | 0 | Người mặc áo mưa vàng qua đường trong ngõ. Xe van đỗ bị cây che một phần và đèn pha của xe xa phản trên mặt đường. |
| [g3_01.png](../ai_images/g3_01.png) | 3 | 2 | 0 | Hai người đi bộ ở hai mép ngõ, cạnh ô tô trắng và xe tải nhỏ. Có người đi xe hai bánh rất nhỏ trong nền. |
| [g3_02.png](../ai_images/g3_02.png) | 2 | 4 | 0 | Nắng và bóng cây thay nhau trên mặt đường. Hai người đi bộ gần camera, các ô tô đỗ và ô tô ở xa cho kích thước box khác nhau. |
| [g3_03.png](../ai_images/g3_03.png) | 5 | 2 | 0 | Ba người đi qua khoảng giữa xe giao hàng và ô tô. Hai người trước chồng hình một phần, phía sau còn có người đi xe hai bánh. |
| [g3_04.png](../ai_images/g3_04.png) | 5 | 3 | 0 | Hai người đi ra xa và một người đi về phía camera. Ô tô con, xe van và người ở sâu trong ngõ cho các ca gần và xa. |
| [g4_01.png](../ai_images/g4_01.png) | 1 | 1 | 1 | Sương rõ ở mặt đường hướng lên dốc. Xe buýt, xe con có đèn pha và người sát lan can vẫn đủ rõ. |
| [g4_02.png](../ai_images/g4_02.png) | 2 | 1 | 1 | Sương làm mờ các đối tượng ở sâu trong ảnh, còn xe van gần, xe buýt và người đeo nón ven đường dễ nhận diện. |
| [g4_03.png](../ai_images/g4_03.png) | 4 | 2 | 1 | Mặt trời thấp tạo một dải chói giữa làn. Xe buýt, ô tô, người đi bộ ở lề và người lái xe hai bánh có mức tương phản khác nhau. |
| [g4_04.png](../ai_images/g4_04.png) | 1 | 1 | 1 | Đường cong vùng đồi có sương. Xe khách nhỏ chiều ngược lại, xe con và người đeo mũ trên lề đều nhìn được. |
| [g5_01.png](../ai_images/g5_01.png) | 9 | 2 | 1 | Xe buýt đi ngang qua giao lộ và bị che một phần. Người đi xe hai bánh gần camera và hai người trên lề cho nhiều mức độ chồng hình. |
| [g5_02.png](../ai_images/g5_02.png) | 10 | 6 | 1 | Có bốn người lái xe hai bánh nổi bật ở tiền cảnh, hai người đang băng qua bên trái và các xe phía trước chồng nhau. |
| [g5_03.png](../ai_images/g5_03.png) | 9 | 4 | 1 | Hàng ô tô và xe buýt ở trung tâm Đà Nẵng. Hai người đội mũ đỏ và hồng ngồi chồng hình trên một xe hai bánh, các đối tượng ở xa mờ hơn. |
| [g5_04.png](../ai_images/g5_04.png) | 18 | 2 | 1 | Nhiều người lái xe hai bánh đi ngang trước ô tô đang chờ, ba người đứng ở trạm buýt. Cột gần giao lộ che một phần dòng xe. |
| **Tổng** | **98** | **49** | **13** | |

## Các tình huống bổ sung cho lô CARLA

| Nhóm | Khoảng trống được bổ sung | Ví dụ trong bộ ảnh |
| --- | --- | --- |
| G1 | Người chính trong 30 ảnh CARLA gần như hiện toàn thân. G1 cho thấy các mức che của xe buýt đỗ. | `g1_02.png` và `g1_04.png` có học sinh đang đi cạnh phần đuôi xe. |
| G2 | Nhiều ảnh CARLA chỉ thấy mặt đường phản sáng hoặc ở dưới hầm. | `g2_03.png` có vệt mưa ngoài trời và hai người băng ngang ở hai vị trí. |
| G3 | Lô CARLA chủ yếu là xe buýt chắn ngang vào ban đêm. | `g3_03.png` có ba người trong ngõ ban ngày, giữa hai xe đang đỗ. |
| G4 | Cảnh CARLA có ca tối và phản sáng cục bộ. G4 bổ sung sương ngoài trời và nắng chiếu gần trực diện. | `g4_02.png` có sương dày, `g4_03.png` có chói nắng trên làn. |
| G5 | Chỉ 10/30 ảnh CARLA có box ô tô và ít ảnh có người thứ hai. | `g5_02.png` có người băng qua, nhiều người lái xe hai bánh và các ô tô chồng hình. |

## Lỗi và giới hạn quan sát được

- **Diễn biến và che khuất.** Các lượt G1 bị loại hoặc thay vì cây che học sinh, hướng bước không rõ hoặc cảnh giống lúc lên xe. Trong `g1_04.png`, hướng của thân người và chân đang bước hỗ trợ cách đọc rằng học sinh đang đi ra khỏi phần xe che khuất. Vì mỗi ảnh là một khung tĩnh, mức che ở các thời điểm được thể hiện bằng các ảnh khác nhau.
- **Phản chiếu và nền nhiều chi tiết.** Các đèn và vệt phản chiếu trong `g2_02.png` dễ bị nhầm là vật thể nền. Ở `g5_04.png`, mũ bảo hiểm và thân người chồng nhau, còn cột che mất một phần các tay lái đứng phía sau. Chỉ gán các cá thể có phần nhìn thấy đủ rõ để phân biệt.
- **Chi tiết sinh tổng hợp.** Một số chữ và biển số giống chi tiết thật nhưng hình dáng ký tự và vị trí có thể thiếu nhất quán. Các ảnh chỉ dùng để thực hành gán nhãn ba lớp giao thông.

## So với ảnh CARLA

- Ảnh AI phủ thêm bối cảnh Việt Nam, trẻ em che một phần ở cạnh xe buýt, ngõ ban ngày, sương hoặc ngược sáng và đám đông xe máy. Nhóm G2 làm vệt mưa và phản sáng dễ quan sát hơn một số ảnh CARLA dưới hầm.
- CARLA có thể lặp lại cảnh với tham số và seed, đồng thời cung cấp mask và `visibility` cho từng đối tượng. Ảnh AI phụ thuộc vào cách công cụ diễn giải prompt, tạo nhiều chi tiết nền khó kiểm chứng và cần rà box theo phần thực sự nhìn thấy. Bộ ảnh AI này chỉ cung cấp box.

## Prompt đã dùng

Mỗi lượt dưới đây dùng nguyên đoạn mở đầu chỉ định, nối với mô tả riêng. Các mục ghi “độc lập” chứa toàn bộ prompt.

**Mở đầu A**

```text
Photorealistic synthetic traffic dataset image. Generate one single landscape frame from a forward-facing car dashcam mounted at windshield height (around 1.5 m), realistic moderately wide field of view, believable Vietnam street architecture and vehicle geometry. A natural scene with useful visible traffic participants, no collision or injury. No annotation boxes, no dashboard UI, timestamps, overlays or watermarks.
```

**Mở đầu B**

```text
Single landscape, ordinary photorealistic fictional dashcam still in a low-speed Vietnamese residential street, camera at windshield height inside a safely parked car looking along the street from several meters away. A parked bus is fully stopped at a curb. An elementary school pupil wearing a backpack is walking on the separated sidewalk in a designated pedestrian area. There is no threat or moving vehicle, and the pedestrian path is physically protected by curb stones. Frame the place where the pupil comes into view from behind the parked bus: the bus corner overlaps part of the pupil in camera perspective. Natural proportions, no watermark or dashboard graphics.
```

**`g1_01.png` · A**

```text
A narrow residential street in Hue under overcast daylight. A white minibus is parallel-parked along the right curb, its rear faces the dashcam. A school-age child with a teal backpack steps out from behind the rear left corner; the rear corner clearly blocks part of the child's torso. One sedan farther along the street.
```

**`g1_02.png` · B**

```text
Choose a Da Nang neighborhood, a stationary cream-colored minibus in a designated parking bay, a yellow backpack, and calm overcast afternoon light. School pickup, an adult guardian stands on the wide sidewalk.
```

**`g1_03.png` · B**

```text
Choose a green stopped shuttle at a Hue elementary school drop-off, a pupil with a red backpack, a crossing guard standing at the far edge of the sidewalk and early morning light.
```

**`g1_04.png` · độc lập**

```text
One photorealistic landscape Vietnamese street photograph seen from the dashboard camera of an already parked car, camera 1.5 m high, realistic windshield perspective and natural proportions. Quiet elementary school pickup courtyard with a low-speed lane and a broad pedestrian-only strip behind a raised curb. A fully parked school minibus is by the sidewalk, its doors visibly closed. Show a student wearing a school backpack taking one forward step along the pedestrian-only sidewalk, around the rear corner of the bus, where the side of the bus still obscures one arm and part of the pupil's torso in the dashcam view. The face, the opposite shoulder, the stepping foot and part of the backpack are identifiable. Clearly depict walking past the rear of the bus along the sidewalk. Vehicles are stationary. No tree, pole, other object or shadow should obscure the pupil. No captions, dashboard graphics or watermarks. Different composition at a small school in a Vietnamese suburb with a faded wall and clean tree-lined background. A parked white-and-blue school shuttle at left, viewed broadside from an angle, its rear on the right. The partly visible student emerges rightward beside the rear on the raised sidewalk toward a crossing attendant standing farther back, with clearly visible forward stride. Warm daylight.
```

**`g2_01.png` · A**

```text
Hanoi in a heavy nighttime rain shower, from dashcam at a zebra crossing. One person holding a dark umbrella is crossing left to right, visible from the head or umbrella line through the feet. One compact car pauses in the opposite lane at medium distance. Wet reflections, visible rain streaks.
```

**`g2_02.png` · A**

```text
A rainy evening in Da Nang, a pedestrian in a light raincoat crosses right to left in the middle distance. A small city bus pauses in the far lane, slightly offset from the pedestrian. Strong white and red reflections on soaked asphalt, rain visibly falling under lamps.
```

**`g2_03.png` · A**

```text
A Vietnamese commercial street at night in a downpour. Two clearly separate pedestrians with umbrellas are halfway across a wide marked crossing, one a few meters behind the other. A gray hatchback waits in front of the crossing. Wet pavement and puddle splashes.
```

**`g2_04.png` · A**

```text
Nighttime rain in a quiet residential street in Ho Chi Minh City. A person in a mustard rain jacket crosses the lane between puddles. One van pulled over at the curb and a separate oncoming car in the distance. Warm lamps and clearly visible fine falling rain.
```

**`g3_01.png` · A**

```text
Daytime in a narrow residential alley in Hanoi, simple two-story rowhouses, concrete walls. Two clearly visible pedestrians walk on different sides of an alley narrowed by a white parked hatchback and a compact dark van. Subtle natural daylight and realistic perspective.
```

**`g3_02.png` · A**

```text
A sunny narrow paved alley in Da Nang with potted plants and low gates. Two adults walk toward the dashcam on the right, with some space between them. A navy car parked on the left and a cream compact car farther ahead. Wide road-level view.
```

**`g3_03.png` · A**

```text
A Ho Chi Minh City alley at mid-morning with narrow shophouses and overhead cables. Three separate adult pedestrians walk through the constriction between a parked delivery van and a silver parked car. Plausible proportions, calm daylight.
```

**`g3_04.png` · A**

```text
A shaded narrow Vietnamese alley beside tiled compound walls in daytime. Two adult pedestrians walk away along the left, one other walks toward the camera on the far right. An identifiable sedan and small van parked along opposite sides, ample texture and depth.
```

**`g4_01.png` · A**

```text
A foggy mountain approach road near Da Lat at dawn, camera following a visible city bus at moderate distance. A small car with dipped headlights in the other lane materializes out of thin gray fog. A lone roadside pedestrian in a dark jacket remains recognizable against the fog.
```

**`g4_02.png` · A**

```text
A Vietnamese periurban road in dense blue-gray morning mist. A white van is ahead on the left edge and a green bus ahead on the opposite lane, one roadside pedestrian clearly visible near the guardrail. Crisp close pavement fading into the haze.
```

**`g4_03.png` · A**

```text
Vietnamese outskirts at dusk with strong low sun directly down the roadway. Moderate windshield flare, a compact car and a city bus remain recognizable, and a partly backlit person walks at the edge of the road. Make it true windshield-height dashcam perspective.
```

**`g4_04.png` · A**

```text
A small road outside Sa Pa in layered pale fog and diffuse morning light, gentle bend. A gray car ahead and an approaching cream minibus emerge at different distances, one adult standing on the hillside shoulder. Low contrast distance but clear identifiable foreground silhouettes.
```

**`g5_01.png` · A**

```text
Ho Chi Minh City at late-afternoon rush hour, a compact crowded junction with a red city bus, two car bodies, three identifiable scooter riders and two pedestrians waiting beside the curb; the vehicles and individuals overlap slightly but each foreground silhouette reads.
```

**`g5_02.png` · A**

```text
Hanoi at dusk rush hour from behind the stop line. A green bus, a sedan and a silver van trapped in slow traffic with four visible scooter riders and a couple of pedestrians near the crossing. Congestion looks candid and plausible.
```

**`g5_03.png` · A**

```text
Da Nang city center during evening rush: staggered traffic in front of the dashcam, a blue city bus to one side, three cars, several helmeted riders weaving slowly and two clearly readable adults near the curb. Warm evening daylight.
```

**`g5_04.png` · A**

```text
An urban Vietnamese junction near a bus shelter during the evening commute. One city bus and two cars wait as a cluster of scooter riders enters the crossing and three pedestrians wait at the edge. Dense foreground vehicles with plausible individual silhouettes.
```

<details>
<summary>Các lượt G1 không sử dụng</summary>

**`g1_02` · A · công cụ không trả ảnh**

```text
A residential block in Da Nang in late afternoon. A cream city bus has pulled over beside the left curb facing away. A child in a yellow shirt is just emerging into the road from its rear right corner, with one leg still hidden by the bus. One clearly separated parked compact car across the road.
```

**`g1_03` · A · công cụ không trả ảnh**

```text
A Vietnamese low-rise neighborhood after a light shower. Green mid-size bus stopped facing the dashcam beside the left curb. A small child with a red backpack emerges sideways from behind the far end on the right of the bus from the viewer's perspective, partly hidden but clearly identifiable. One parked silver van, no moving traffic.
```

**`g1_04` · A · công cụ không trả ảnh**

```text
A Vietnamese residential street beside a small market before opening, soft morning light. An orange school minibus is parked along the right side facing away; a young child with a blue backpack steps toward the centerline from behind its back corner with unmistakable partial occlusion. A dark parked car on the opposite curb.
```

**`g1_04b` · B · cây nằm giữa camera và học sinh, che rõ hơn thân xe**

```text
Choose a white parked shuttle beside a raised sidewalk on a small Hanoi side street, a blue backpack, mild late afternoon shadows and one parked van in the background.
```

**`g1_04c` · độc lập · tư thế ở cạnh cửa xe trông giống đang lên xe**

```text
Photorealistic, landscape road scene seen through a car windshield. A dashcam in a car safely stopped on a quiet residential lane in Hanoi faces a school minibus stopped at a designated curbside pickup bay. A uniformed school pupil with a blue backpack and an adult school helper are on the protected pavement beside the parked school minibus. Compose the scene so the bus's back-right corner blocks about a third of the pupil from the camera angle, with no tree or pole between the camera and pupil. Soft late afternoon daylight, realistic body and bus proportions, one parked van farther down the road, a clean frame without timestamp or graphics.
```

**`g1_04d` · độc lập · cùng tình huống nhưng thân xe bị cắt ở mép ảnh, ưu tiên ảnh thấy trọn xe**

```text
One photorealistic landscape Vietnamese street photograph seen from the dashboard camera of an already parked car, camera 1.5 m high, realistic windshield perspective and natural proportions. Quiet elementary school pickup courtyard with a low-speed lane and a broad pedestrian-only strip behind a raised curb. A fully parked school minibus is by the sidewalk, its doors visibly closed. Show a student wearing a school backpack taking one forward step along the pedestrian-only sidewalk, around the rear corner of the bus, where the side of the bus still obscures one arm and part of the pupil's torso in the dashcam view. The face, the opposite shoulder, the stepping foot and part of the backpack are identifiable. Clearly depict walking past the rear of the bus along the sidewalk. Vehicles are stationary. No tree, pole, other object or shadow should obscure the pupil. No captions, dashboard graphics or watermarks. A pale yellow minibus is on the left occupying only the left third of the frame, backed against a Vietnamese school perimeter courtyard. The student is coming from behind the end of the bus on the right side of that minibus in the image, facing right, at medium distance. A parked silver car far in the background. Morning overcast.
```

**`g1_04e` · độc lập · tư thế bước hướng về đuôi xe, khó đọc là đang đi ra sau xe**

```text
One photorealistic landscape Vietnamese street photograph seen from the dashboard camera of an already parked car, camera 1.5 m high, realistic windshield perspective and natural proportions. Quiet elementary school pickup courtyard with a low-speed lane and a broad pedestrian-only strip behind a raised curb. A fully parked school minibus is by the sidewalk, its doors visibly closed. Show a student wearing a school backpack taking one forward step along the pedestrian-only sidewalk, around the rear corner of the bus, where the side of the bus still obscures one arm and part of the pupil's torso in the dashcam view. The face, the opposite shoulder, the stepping foot and part of the backpack are identifiable. Clearly depict walking past the rear of the bus along the sidewalk. Vehicles are stationary. No tree, pole, other object or shadow should obscure the pupil. No captions, dashboard graphics or watermarks. A green side-view bus is parked parallel to the right curb, in a sheltered low-traffic school driveway in Hoi An. The child is visually aligned with the rear of the bus and steps leftward onto the clearly separated sidewalk, one shoe suspended slightly in a walking posture. Friendly daylight, soft shadows and a white van seen in the distance.
```

</details>
