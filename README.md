# Lab ngày 17, Track 1: Product Discovery

## 1. Case đã chọn

Case 5, Ghi chú: Gom việc từ ghi chú. Danh sách thành viên ở [TEAM.md](TEAM.md).

## 2. Problem Hypothesis Brief

**Bản ghép nháp để nhóm rà soát.** Các nhận định về hành vi, rào cản và hậu quả đều là hypothesis, chưa phải fact/evidence hay validation. Nhánh Pain A được đề xuất để điều tra trước; nhóm cần xác nhận lựa chọn.

**Nguồn ghép:** [Bản nháp cá nhân của Huy](drafts/2A202603525-chang-1.md), bản Problem Hypothesis Brief có sẵn trong README, và [bản cá nhân của Nguyên](Reports/individuals/03517_DinhTranNguyen.md).

### 2.1 Solution

**Solution directive:**

> Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để tìm những câu có dạng việc cần làm, đoán hạn chót nếu ghi chú có nhắc ngày giờ, gom thành danh sách việc cần làm xếp theo hạn và đặt nhắc việc cho từng mục. Người dùng có thể sửa, xoá hoặc bỏ nhắc từng mục.

**Capability trung tính:** Giúp người dùng lấy lại và theo dõi các việc cần làm đã ghi nhanh cùng thông tin liên quan, để biết việc nào cần xử lý tiếp theo.

### 2.2 Change

**Solution → thay đổi ở người dùng → thay đổi hành vi → outcome kỳ vọng**

Danh sách việc/hạn và lời nhắc được tạo từ ghi chú → người dùng nhìn lại việc đã ghi và kiểm tra thông tin → họ quyết định việc nào cần xử lý, chỉnh thông tin hoặc lên lịch → có thể giảm công dò tìm và giảm số việc bị bắt đầu muộn hoặc bỏ sót.

1. **Đầu ra:** Danh sách việc được nhận diện, thời hạn được suy ra khi ghi chú có thông tin ngày giờ, và lời nhắc.
2. **Thay đổi hành vi kỳ vọng:** Người dùng xem lại mục được đưa ra, sửa hoặc bỏ mục/hạn chưa đúng và dùng danh sách để quyết định khi nào xử lý.
3. **Outcome kỳ vọng:** Người dùng tốn ít công tìm lại thông tin và ít bắt đầu muộn hoặc bỏ sót việc hơn. Outcome phụ thuộc vào việc họ xem và hành động theo thông tin; đây là giả thuyết cần kiểm tra.

### 2.3 Actor

| Actor | Đang làm gì | Pain hoặc hậu quả có thể có | Được lợi gì |
|---|---|---|---|
| Người ghi việc cho bản thân | Ghi nhanh một việc để xử lý sau, rồi tìm lại khi cần | Có thể mất công dò tìm hoặc phải tra thêm chi tiết | Có thể lấy lại đủ thông tin để bắt đầu |
| Thành viên nhóm ghi phần việc mình nhận | Ghi đầu việc hoặc thông tin sau khi trao đổi với nhóm | Có thể phải dò lại nguồn hoặc hỏi lại người liên quan | Có thể chủ động xử lý và bàn giao phần việc |
| Người đang chờ một việc liên quan được hoàn thành | Chờ actor chính làm xong hoặc phối hợp | Có thể bị ảnh hưởng nếu phần việc trễ hoặc bị bỏ sót | Có thể nhận phần việc đúng lúc hơn |

**Actor đề xuất điều tra trước:** Người ngoài nhóm đã ghi một việc cần làm bằng ghi chú, ảnh chụp hoặc tin nhắn tự gửi trong bảy ngày gần đây, rồi sau đó cần tìm lại. Chưa giới hạn theo nghề hoặc độ tuổi.

**Lý do chọn:** Tiêu chí tuyển người trong đề tập trung vào hành vi ghi việc rồi tìm lại. Actor này trực tiếp thực hiện job và có thể kể lại cả lúc ghi lẫn lúc cần dùng thông tin; các actor khác có thể chịu ảnh hưởng gián tiếp.

### 2.4 Situation và Job

**Situation & Job:** Khi cần bắt đầu một việc đã ghi nhanh trước đó, người dùng cố lấy lại nội dung và thông tin cần thiết từ ghi chú, ảnh chụp hoặc tin nhắn đã lưu bằng cách họ đang dùng hiện nay. Cách tìm cụ thể và điểm bắt đầu vướng mắc cần được hỏi qua một sự kiện gần đây.

**JTBD Hypothesis:** Khi đến lúc xử lý một việc tôi đã ghi nhanh, tôi muốn lấy lại đủ thông tin về việc cần làm và thời điểm cần hoàn thành, để có thể bắt đầu đúng lúc.

### 2.5 Pain

| Giả thuyết | Rào cản và hậu quả có thể xảy ra |
|---|---|
| **A. Khó tìm đúng mục** | Khi cần bắt đầu một việc đã ghi nhanh, người dùng có thể mất công tìm đúng mục vì mục đó nằm lẫn trong các ghi chú, ảnh hoặc tin nhắn khác. Việc dò tìm có thể khiến họ bắt đầu muộn hoặc phải dời việc. |
| **B. Tìm được mục nhưng thiếu chi tiết** | Khi cần bắt đầu một việc đã ghi nhanh, người dùng có thể tìm được đúng mục nhưng phần ghi quá ngắn hoặc thiếu bối cảnh. Họ có thể phải mở lại nguồn ban đầu hoặc hỏi người liên quan, khiến việc bắt đầu bị chậm. |

**Đề xuất điều tra A trước; chờ nhóm xác nhận.** Tiêu chí tuyển người cho phép lần theo một sự kiện cụ thể từ lúc ghi đến lúc mở lại. Công sức trước khi tìm thấy mục giúp xem xét A; việc phải làm thêm sau khi tìm thấy mục giúp phân biệt với B.

### 2.6 Evidence

> Các ô dưới đây là tiêu chí tìm evidence, không phải dữ liệu phỏng vấn đã thu thập.

| Cần kiểm tra | Dấu hiệu củng cố A | Dấu hiệu làm A yếu đi hoặc khiến nhóm đổi hướng |
|---|---|---|
| **Situation có thật, gần đây** | Kể được lần gần đây, việc đã ghi là gì, lưu ở đâu, khi nào cần tìm lại và trình tự đã làm | Không có tình huống gần đây cụ thể; hoặc mở đúng mục ngay mà không gặp trở ngại (trường hợp sau chưa đủ củng cố A) |
| **Pain có ý nghĩa** | Kể được đã mở những nơi nào, thử từ khoá gì hoặc phải dò bao nhiêu bước; giải thích vì sao việc đó quan trọng lúc ấy | Tìm đúng mục nhanh và việc tìm không gây bận tâm hay ảnh hưởng xử lý |
| **Workaround tồn tại** | Đã ghim, chép, tự gửi lại việc, đổi cách lưu hoặc dùng cách khác để tìm lại; mô tả được công sức | Cách lưu hiện tại giúp mở đúng mục nhanh; thao tác thêm chủ yếu để xác nhận nội dung sau khi đã tìm thấy |
| **Consequence đã xảy ra** | Có ví dụ cụ thể về bắt đầu muộn, dời việc hoặc tốn thời gian vì chưa tìm thấy mục | Vẫn bắt đầu theo dự định; việc chậm do nguyên nhân khác; không có hậu quả đáng kể |
| **Pattern có lặp** | Kể thêm được lần khác phải dò tìm theo cách tương tự | Chỉ xảy ra với một lần lưu bất thường; những lần khác tìm lại thuận lợi |
| **Phân biệt A và B** | Trở ngại xảy ra trước khi tìm thấy đúng mục | Tìm thấy đúng mục nhanh nhưng phải tra thêm chi tiết hoặc hỏi lại; cân nhắc B |

### 2.7 Chốt

**Problem Hypothesis đề xuất mang sang Chặng 2:** Khi cần bắt đầu một việc đã ghi nhanh, người dùng gặp khó khăn tìm đúng mục vì mục đó nằm lẫn trong các ghi chú, ảnh chụp hoặc tin nhắn khác. Công sức dò tìm có thể khiến họ bắt đầu muộn hoặc phải dời việc.

**Điều phải đúng để giả thuyết đứng vững:**

- Người được phỏng vấn đã ghi một việc cần làm rồi phải tìm lại trong một tình huống gần đây.
- Trở ngại xảy ra ở bước tìm đúng mục và khiến họ tốn công hoặc ảnh hưởng thời điểm/cách xử lý việc.
- Sự kiện, workaround hoặc pattern cho thấy đây là khó khăn có ý nghĩa với actor; một cuộc phỏng vấn chưa đủ để khẳng định pattern.

**Điều có thể khiến nhóm sửa hoặc bác bỏ:** Người dùng thường tìm đúng mục nhanh; việc tìm lại hiếm hoặc không gây hậu quả đáng kể; khó khăn chính chỉ xuất hiện sau khi tìm thấy mục (nghiêng về B); hoặc trở ngại chỉ gắn với một cách lưu cụ thể.

**Solution Parking Lot:**

| Hướng giải quyết có thể có | AI / Không AI |
|---|---|
| Người dùng đánh dấu một đoạn ghi chú là việc cần làm và gom các mục đã đánh dấu vào một danh sách | Không AI |
| Tạo mục ghi việc nhanh có ô nhập hạn và nhắc việc tùy chọn | Không AI |
| Lọc ghi chú theo ngày, loại nội dung hoặc thẻ | Không AI |
| Tìm ghi chú bằng mô tả tự nhiên khi người dùng chỉ nhớ một phần nội dung | AI |
| Gợi ý việc và hạn từ ghi chú để người dùng xác nhận trước khi lưu | AI |
| Tổng hợp việc và đặt nhắc từ ghi chú mới vào cuối ngày theo directive | AI |

## 3. Checkpoint 2 — Chuẩn bị phỏng vấn

### 3.1 Big 3

| # | Điều cần học | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết? |
|---|---|---|---|
| 1 | Người được phỏng vấn có trải qua một tình huống gần đây phải tìm lại việc đã ghi không? | Một lần cụ thể trong bảy ngày gần đây: việc đã ghi là gì, ghi ở đâu và khi nào cần tìm lại. | Không có tình huống gần đây cụ thể thì người đó không đạt tiêu chí tuyển; nếu có tình huống nhưng mở đúng mục ngay, điều đó chưa ủng hộ Pain A. |
| 2 | Họ đã tìm lại bằng cách nào, vướng ở bước nào và có workaround gì? | Trình tự họ đã làm, nơi/từ khoá đã thử, công sức bỏ ra và cách khác họ dùng để tìm. | Nếu tìm đúng mục nhanh và không cần workaround, Pain A yếu đi; nếu khó khăn chỉ xuất hiện sau khi tìm thấy mục, cân nhắc Pain B. |
| 3 | Việc tìm lại gây tốn công hoặc ảnh hưởng cụ thể không, hay họ tìm nhanh và không bị ảnh hưởng? | Hậu quả đã xảy ra như tốn thời gian, bắt đầu muộn hoặc dời việc; mức độ quan trọng với người đó. | Không có hậu quả đáng kể hoặc vấn đề không khiến họ bận tâm thì nhóm cần xem lại mức độ đáng giải của Pain A. |

### 3.2 Conversation Guide (sườn phỏng vấn)

**Tiêu chí tuyển người:** Trong bảy ngày gần đây, người đó đã ghi một việc cần làm bằng ghi chú, ảnh chụp hoặc tin nhắn tự gửi, rồi sau đó phải tìm lại.

**Recruitment check — dùng để xác nhận tiêu chí, không tính là evidence chính:**

> Trong bảy ngày qua, bạn có ghi một việc cần làm vào ghi chú, ảnh chụp hoặc tin nhắn tự gửi rồi sau đó tìm lại không?

**Lời mở đầu:**

> Cảm ơn bạn đã dành thời gian. Mình đang tìm hiểu cách mọi người ghi lại và tìm lại việc cần làm. Mình muốn nghe về một lần cụ thể gần đây và cách bạn đã xử lý. Không có câu trả lời đúng hay sai. Nếu bạn đồng ý, mình xin ghi âm để không bỏ sót chi tiết.

**Story opener:**

> Kể mình nghe về lần gần nhất bạn tìm lại một việc đã ghi. Bắt đầu từ lúc bạn ghi việc đó nhé.

**Big 3 Questions:**

| Điều cần học | Câu hỏi sẽ dùng |
|---|---|
| 1. Tình huống gần đây có thật | Bạn ghi việc đó ở đâu và lúc nào cần tìm lại? Khi ấy chuyện gì đang xảy ra? |
| 2. Cách tìm, trở ngại và workaround | Lúc cần tìm, bạn đã làm gì từng bước? Bạn thử cách nào, có phải làm lại hoặc đổi cách không? |
| 3. Hậu quả và mức độ quan trọng | Sau đó chuyện gì xảy ra? Việc tìm lại có ảnh hưởng đến lúc bạn bắt đầu hoặc xử lý việc không? Nếu không ảnh hưởng, cũng kể mình nghe nhé. |

**Probe bank — chỉ dùng khi cần đào sâu:**

- Lúc đó chuyện gì xảy ra tiếp theo?
- Bạn đã làm gì trước tiên?
- Bạn đã tìm ở đâu hoặc thử từ khoá nào?
- Có bước nào bạn phải thử lại không? Mất khoảng bao lâu?
- Bạn đã dùng cách nào khác để tìm hoặc ghi nhớ việc đó?
- Việc đó ảnh hưởng gì đến việc bạn đang cố làm lúc ấy?
- Lần gần nhất trước đó có tình huống tương tự là khi nào?

**Ba phản xạ khi data bắt đầu lệch:**

| User đưa ra | Phản xạ | Cách quay lại evidence |
|---|---|---|
| Lời khen | **Deflect** — cảm ơn ngắn, không hỏi thêm về solution | “Cảm ơn bạn. Quay lại lần gần nhất bạn tự tìm việc đã ghi thì lúc đó bạn đã làm gì?” |
| Câu chung chung hoặc lời hứa tương lai | **Anchor** — kéo về sự kiện đã xảy ra | “Lần gần nhất chuyện đó xảy ra là khi nào? Kể mình nghe lần cụ thể đó nhé.” |
| Ý tưởng hoặc feature request | **Dig** — hỏi về tình huống và cách xử lý hiện tại | “Lúc đó bạn đang cố làm gì? Bạn đã xử lý việc đó ra sao?” |

### 3.3 Tự rà soát và phân công

- [ ] Không câu nào giới thiệu solution hoặc xin feedback về tính năng.
- [ ] Không hỏi ý kiến chung hoặc dự đoán hành vi tương lai.
- [ ] Story opener neo vào một lần gần nhất đã xảy ra.
- [ ] Ba câu hỏi chính lần lượt nối với ba điều cần học trong Big 3.
- [ ] Có thể nghe được hành vi, workaround và hậu quả thực tế.
- [ ] Có câu trả lời có thể làm Pain A yếu đi.
- [ ] Interviewee đáp ứng tiêu chí tuyển; recruitment check không tính là evidence chính.

| Người phỏng vấn | Interviewee ngoài nhóm | Tên/liên hệ | Trạng thái |
|---|---|---|---|
| Thành viên 1 | | | Chưa phân công |
| Thành viên 2 | | | Chưa phân công |
| Thành viên 3 | | | Chưa phân công |

## 4. Practice Reflection

### Bùi Đức Tuấn, 2A202603902

## 5. AI Support Log

| Người dùng AI | AI | Việc AI đã giúp |
|---|---|---|
| Bùi Đức Tuấn | Claude | Đọc và tóm tắt đề trên LMS, dựng khung repo |
| Bùi Đức Tuấn | Claude | Soạn kịch bản phỏng vấn và đề xuất ba điều cần học; mình giữ nguyên ba điều này |
| Bùi Đức Tuấn | Claude | Hỏi từng câu và viết lại theo cách diễn đạt mạch lạc hơn| 
| Bùi Gia Huy (2A202603525) | Codex | Gợi ý cách diễn đạt và cấu trúc bản nháp giả thuyết Chặng 1 cho Case 5 |
| Đinh Trần Nguyên (03517) | Codex | Đối chiếu các bản Chặng 1 trong repo, đề xuất cách ghép; soạn bản nháp tổng hợp Solution → Evidence và Problem Hypothesis |
| Đinh Trần Nguyên (03517) | Codex | Hỏi gợi mở và cấu trúc Big 3 cho Checkpoint 2 từ các lựa chọn của người dùng |
| Đinh Trần Nguyên (03517) | Codex | Soạn sườn Conversation Guide theo Big 3 đã chốt; không thêm dữ liệu phỏng vấn |

Điểm AI làm sai hoặc hời hợt và cách nhóm sửa:
