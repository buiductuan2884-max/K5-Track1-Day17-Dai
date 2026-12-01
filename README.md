# Lab ngày 17, Track 1: Product Discovery

## 1. Case đã chọn

Case 5, Ghi chú: Gom việc từ ghi chú. Danh sách thành viên ở [TEAM.md](TEAM.md).

## 2. Problem Hypothesis Brief

### 2.1 Solution

Directive:

> Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để: 1. Tìm những câu có dạng việc cần làm. 2. Đoán hạn chót nếu ghi chú có nhắc ngày giờ. 3. Gom thành danh sách việc cần làm, xếp theo hạn. 4. Đặt nhắc việc cho từng mục.

Cả đoạn đang mô tả một cách triển khai: giao diện (app ghi chú), công nghệ và thời điểm chạy (AI, mỗi tối), hành động (tìm, đoán hạn, gom, nhắc).

Capability trung tính: người dùng có thể hoàn thành đủ những việc mình quyết định làm, không bỏ sót.

### 2.2 Change

Solution → biết còn việc gì cần làm → xét việc còn lại có đáng làm không → làm nốt những việc mình muốn làm → Outcome: hoàn thành được nhiều việc hơn so với cách đang làm, và đỡ mất công.

- Đầu ra nhóm tạo được: danh sách việc có hạn và lời nhắc.
- Kết quả nhóm chỉ tác động được: người dùng có làm xong việc hay không.
- Nếu người dùng xem danh sách mà không đổi hành vi, outcome không xảy ra.

### 2.3 Actor

| Actor | Đang làm gì | Pain hoặc hậu quả có thể có | Lợi ích kỳ vọng |
|---|---|---|---|
| Học viên ghi việc cho chính mình | Ghi nhanh một việc học hoặc việc cá nhân để xử lý sau | Mất công tìm lại hoặc phải tra thêm chi tiết | Có đủ thông tin để bắt đầu đúng lúc |
| Thành viên nhóm ghi phần việc mình nhận | Lưu đầu việc hoặc thời hạn sau khi trao đổi với nhóm | Phải hỏi lại hoặc bắt đầu muộn | Chủ động xử lý và bàn giao phần việc |
| Đồng đội đang chờ bàn giao | Theo dõi tiến độ và chờ phần việc liên quan | Phải nhắc lại hoặc dời phần việc phụ thuộc | Nhận phần bàn giao đúng lúc |

Điều tra trước: học viên ngoài nhóm mà trong bảy ngày gần đây đã ghi lại một việc cần làm bằng ghi chú, ảnh chụp hoặc tin nhắn tự gửi, rồi sau đó cần tìm lại. Họ có thể kể trực tiếp cả lúc ghi lẫn lúc cần dùng thông tin. Tiêu chí này bao gồm việc cá nhân và phần việc của chính họ trong một nhóm.

### 2.4 Situation và Job

Trình tự giả định: học viên đang bận nên ghi nhanh một việc để xử lý sau → đến lúc cần bắt đầu, họ mở lại nơi đã lưu → họ có thể vướng ở bước tìm đúng mục hoặc ở bước lấy đủ thông tin để làm.

Khi cần bắt đầu một việc đã ghi nhanh, học viên cố lấy lại thông tin cần thiết bằng cách mở ghi chú, ảnh chụp hoặc tin nhắn đã lưu.

JTBD Hypothesis: Khi đến lúc xử lý một việc tôi đã ghi nhanh, tôi muốn lấy lại đủ thông tin về việc cần làm và thời điểm cần hoàn thành để có thể bắt đầu đúng lúc.

### 2.5 Pain

Giả thuyết A (khó tìm đúng mục): Khi cần bắt đầu một việc đã ghi nhanh, học viên mất công tìm đúng mục vì nó nằm lẫn trong các ghi chú, ảnh hoặc tin nhắn khác. Việc dò tìm khiến họ bắt đầu muộn hoặc phải dời việc.

Giả thuyết B (tìm được mục nhưng thiếu chi tiết): Khi cần bắt đầu một việc đã ghi nhanh, học viên tìm được đúng mục nhưng phần ghi quá ngắn hoặc thiếu bối cảnh. Họ phải mở lại nguồn thông tin ban đầu hoặc hỏi lại người liên quan, khiến việc bắt đầu bị chậm.

Điều tra A trước. Tiêu chí chọn người phỏng vấn cho phép lần theo một sự kiện cụ thể từ lúc ghi đến lúc mở lại. Thời gian và công sức trước khi tìm thấy mục giúp đánh giá A. Những gì người dùng phải làm thêm sau khi tìm thấy mục giúp đánh giá B.

### 2.6 Evidence

| Cần kiểm tra | Dấu hiệu củng cố A | Dấu hiệu làm A yếu đi hoặc khiến nhóm đổi hướng |
|---|---|---|
| Tình huống có thật | Kể được một lần gần đây, nêu rõ đã ghi việc gì, lưu ở đâu và lúc nào cần tìm lại | Kể được tình huống nhưng mở đúng mục ngay. Nếu thiếu tình huống cụ thể, lượt đó chưa đủ dữ kiện để đánh giá A |
| Pain có ý nghĩa | Kể được đã mở những nơi nào, thử tìm bằng từ khóa gì hoặc phải dò lại bao nhiêu bước | Tìm đúng mục nhanh, rồi mới mất công tra yêu cầu hoặc hạn chót (nghiêng về B) |
| Workaround tồn tại | Đã ghim, chép hoặc tự gửi lại việc để lần sau dễ tìm hơn | Cách lưu hiện tại giúp mở đúng mục ngay, hoặc bước xử lý thêm chủ yếu để xác nhận nội dung |
| Consequence tồn tại | Bắt đầu muộn hoặc dời việc vì chưa tìm thấy mục đã lưu | Vẫn bắt đầu theo dự định, hoặc việc bị chậm vì nguyên nhân khác |
| Pattern có lặp | Kể thêm được một lần khác cũng phải dò tìm theo cách tương tự | Sự cố chỉ gắn với một lần lưu bất thường, còn những lần khác tìm lại thuận lợi |

### 2.7 Chốt

Problem Hypothesis mang sang phỏng vấn: Khi cần bắt đầu một việc đã ghi nhanh, học viên gặp khó khăn trong việc tìm đúng mục vì mục đó nằm lẫn trong các ghi chú, ảnh chụp hoặc tin nhắn khác. Công sức dò tìm khiến họ bắt đầu muộn hoặc phải dời việc.

Điều phải đúng: trong một tình huống cụ thể, rào cản xảy ra ở bước tìm đúng mục và việc dò tìm ảnh hưởng thực tế đến thời điểm bắt đầu hoặc cách họ xử lý công việc.

Điều khiến nhóm sửa hoặc bác bỏ:
- Người dùng tìm đúng mục nhanh nhưng phải tra thêm chi tiết: xem xét B.
- Họ thường tìm dễ dàng và vẫn xử lý đúng lúc: xem lại mức độ đáng kể của pain.
- Khó khăn chỉ xuất hiện với một cách lưu cụ thể: thu hẹp giả thuyết theo cách lưu đó.
- Việc không làm là do họ chủ động bỏ vì thấy không đáng làm.

Solution Parking Lot:

| Hướng giải quyết | AI / Không AI |
|---|---|
| 1. Đọc ghi chú trong ngày, gom việc, đoán hạn và nhắc | AI |
| 2. Chuyển ảnh chụp và tin nhắn thoại thành chữ để tìm lại được | AI |
| 3. Người dùng đánh dấu việc ngay lúc ghi, các mục đánh dấu nằm chung một chỗ | Không AI |
| 4. Một giờ cố định mỗi tối tự rà ghi chú trong 5 phút | Không AI |
| 5. Dùng một sổ duy nhất cho mọi việc, làm xong thì gạch | Không AI |
| 6. Chia sẻ lịch với người liên quan để họ cùng nhắc | Không AI |

## 3. Conversation Guide (bản đã dùng để phỏng vấn)

Tiêu chí tuyển: người ngoài nhóm, trong 7 ngày gần đây đã ghi lại một việc cần làm rồi sau đó phải tìm lại.

Câu xác nhận (không tính là bằng chứng): "Trong 7 ngày qua, có lần nào bạn ghi lại một việc cần làm, bằng ghi chú, ảnh chụp hay tin nhắn tự gửi, rồi sau đó phải tìm lại không?"

### Ba điều cần học

| Số | Điều cần học | Thấy gì thì tin có pain | Thấy gì thì phải xem lại |
|---|---|---|---|
| 1 | Chuyện gì xảy ra khi họ cần lại việc đã ghi | Tìm lâu, tìm nhiều nơi, không nhớ đã ghi ở đâu | Tìm ra ngay, không thấy khó |
| 2 (câu có thể làm đổi hướng) | Hậu quả có đáng kể không | Lỡ việc, trễ, làm lại, phải xin lỗi ai đó | Không có gì xảy ra, hoặc họ không bận tâm |
| 3 | Họ đã tự xoay xở thế nào | Đã đổi cách ghi, bỏ công duy trì một thói quen | Chưa từng thử gì vì không cần |

### Kịch bản 15 phút

Mở đầu và xin ghi âm (phút 0 đến 1): "Mình đang làm bài lab, muốn tìm hiểu mọi người xử lý những việc cần làm trong ngày ra sao. Không có câu trả lời đúng hay sai, bạn cứ kể đúng chuyện đã xảy ra. Mình xin ghi âm để nghe lại và ghi chép cho bài học, không chia sẻ công khai. Bạn đồng ý không?" Chỉ ghi khi họ đồng ý, rồi hỏi lại một câu để lời đồng ý có trong bản ghi.

Câu mở chuyện (phút 1 đến 5):
- "Kể mình nghe về lần gần nhất bạn ghi lại một việc cần làm rồi sau đó phải tìm lại nó."
- Chỉ hỏi chỗ họ chưa nói: "Lúc ghi, bạn đang ở đâu và đang làm gì?", "Bạn ghi nó vào đâu, ghi thế nào?"

Điều cần học 1 (phút 5 đến 8):
- "Chuyện gì khiến bạn quay lại tìm việc đó?"
- "Kể mình nghe từng bước lúc tìm. Bạn bắt đầu từ chỗ nào?"

Điều cần học 2 (phút 8 đến 10):
- "Việc đó cuối cùng ra sao?"
- "Chuyện đó kéo theo điều gì, với bạn hoặc người khác?"
- "Lần trước đó nữa bạn phải tìm lại một việc đã ghi, chuyện diễn ra thế nào?"

Điều cần học 3 (phút 10 đến 13):
- "Trước giờ bạn đã thử những cách nào để giữ các việc cần làm?"
- "Trong số đó, cách nào bạn còn dùng, cách nào đã thôi? Lúc đó chuyện gì xảy ra?"
- "Trong tuần vừa rồi, bạn đã làm những gì với các việc đã ghi?"

Kết (phút 13 đến 15): "Có chuyện gì liên quan mà mình chưa hỏi tới không?", "Mình có thể liên lạc lại bạn trong vài ngày tới không?", cảm ơn và tắt ghi âm.

### Câu đào sâu dự phòng

"Lúc đó chuyện gì xảy ra tiếp theo?", "Bạn đã làm gì?", "Vì sao bạn chọn cách đó?", "Phần nào khó nhất?", "Bạn đã thử cách nào khác chưa?", "Việc đó kéo theo hậu quả gì?", "Lần gần nhất trước đó là khi nào?"

### Khi câu chuyện lệch

| Họ đưa ra | Cách quay lại |
|---|---|
| Lời khen | Cảm ơn ngắn, hỏi tiếp việc họ đang làm |
| Câu chung chung hoặc lời hứa | "Lần gần nhất chuyện đó xảy ra là khi nào?" |
| Tự nêu ý tưởng | "Điều đó giúp bạn làm được gì? Hiện tại bạn xử lý ra sao?" rồi ghi lại đúng lời họ |

Trong lúc hỏi, không tự nói các từ: AI, tự động, gom việc, nhắc việc, hạn chót.

## 4. Insight Summary

| Thành viên | Người dùng đã nói hoặc làm gì? (nguyên văn) | Nhóm hiểu điều đó nghĩa là gì? | Giả thuyết A |
|---|---|---|---|
| Bùi Đức Tuấn | "mất thời gian đi tìm, đi lục lại" (03:03) | Thông tin phân tán, tìm lại tốn công | Ủng hộ một phần: có công tìm, chưa nghe thấy việc bị bắt đầu muộn |
| Đinh Trần Nguyên | "Nếu mà tìm lại thì sẽ khá là nhanh" [3] | Ghi tiêu đề buổi họp giúp tìm nhanh | Bác bỏ trong lượt này, cần đối chiếu audio |
| Bùi Gia Huy | "Nói chung là vẫn kịp nộp trước giờ deadline" [4] | Có thêm bước dò tìm nhưng vẫn nộp đúng hạn | Chưa rõ |

### Đối chiếu với giả thuyết

- Lặp lại ở 2 người trở lên: người tham gia ghi bằng công cụ có sẵn; lượt của Tuấn và Huy phải tìm ở hơn một nơi và phải hỏi lại người khác.
- Giả thuyết A: có công dò tìm, chưa có bằng chứng việc dò tìm làm bắt đầu muộn hoặc dời việc. Giả thuyết B: được ủng hộ trong lượt của Huy. Cách giải thích "chủ động bỏ việc": các ghi chép không nhắc tới.
- Bất ngờ: người tham gia của Tuấn hỏi lại AI agent để biết đã làm gì và tốn thêm token. Người tham gia của Nguyên nêu khó khăn lúc ghi không kịp.
- Còn là giả định, cần hỏi hoặc thử ở ngày 19: thời gian dò tìm, ảnh hưởng đến lúc bắt đầu, khó khăn lúc ghi.

### Insight của nhóm

1. Nơi tìm đầu tiên chưa chắc có thứ cần tìm: "Lướt một hồi thì chỉ thấy tin nhắn chia làm slide thôi chứ không thấy mấy ảnh kia đâu" (Huy).
2. Tìm được mục ghi vẫn có thể thiếu chi tiết: "nên mình lại nhắn hỏi lại các bạn" (Huy).
3. Có thói quen ghi tiêu đề thì việc tìm lại có thể nhanh: "Nếu mà tìm lại thì sẽ khá là nhanh" (Nguyên).

Giả thuyết của nhóm (A): **chưa đủ bằng chứng**, vì mới thấy công dò tìm, chưa thấy hậu quả mà giả thuyết dự đoán.

Ẩn số còn lại: việc dò tìm mất bao lâu, có làm lùi việc không, và khó khăn chính nằm ở lúc tìm hay lúc ghi.

### Đóng góp của Bùi Gia Huy (2A202603525)

| Thành viên | Người dùng đã nói hoặc làm gì? | Diễn giải từ lượt phỏng vấn | Đối chiếu giả thuyết |
|---|---|---|---|
| Bùi Gia Huy | Người tham gia lướt nhóm chat rồi tìm thấy ảnh trong thư viện. Họ nói “Nói chung là vẫn kịp nộp trước giờ deadline” [4]. | Có thêm bước dò tìm, nhưng chưa rõ bước đó có làm họ bắt đầu muộn hoặc phải dời việc. | **A: Chưa rõ.** Có công sức dò tìm, chưa rõ hậu quả mà giả thuyết dự đoán. |
| Bùi Gia Huy | “Mình không nhớ rõ nguồn đấy là lấy số liệu nào hay bài báo nào cả, nên mình lại nhắn hỏi lại các bạn” [3]. | Sau khi tìm thấy ảnh, họ vẫn cần xác nhận loại nguồn. Trong lúc chờ, họ chỉnh bố cục slide. | **B: Có bằng chứng ủng hộ trong lượt này.** Họ phải hỏi lại trước khi chọn nguồn. |

**Insight từ lượt của Huy.** Tìm thấy ảnh chưa đủ để chọn nguồn tham khảo vì phần phân công chỉ ghi vắn tắt, nên người tham gia phải nhắn hỏi nhóm. [Lời kể và trích dẫn trong transcript](interview/2A202603525-transcript.md)

**Ẩn số còn lại.** Việc dò ảnh và việc chờ phản hồi đã ảnh hưởng thế nào đến thời điểm bắt đầu tìm nguồn so với dự định?

## 5. Practice Reflection

### Bùi Gia Huy, 2A202603525
1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc giả thuyết?** Người tham gia tìm trong nhóm chat rồi mới thấy ảnh trong thư viện. Sau khi thấy ảnh, họ vẫn phải hỏi nhóm về loại nguồn tham khảo và tranh thủ chỉnh bố cục slide trong lúc chờ. Họ nộp đúng hạn. Lần này có thêm công dò tìm, còn ảnh hưởng của việc dò tìm đến lúc bắt đầu vẫn chưa rõ. Việc phải hỏi thêm sau khi mở ảnh là bằng chứng cụ thể hơn cho giả thuyết B.
2. **Câu hỏi nào giúp người tham gia kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?** Câu hỏi về lúc chụp phần phân công giúp người tham gia kể lại buổi họp trên lớp. Câu “Vào group chat xong bạn tìm kiểu gì?” giúp họ kể từng bước, từ lướt tin nhắn đến mở thư viện ảnh. Khi họ nói “Lướt một hồi”, mình chuyển sang hỏi việc xảy ra sau khi mở được ảnh. Mình bỏ lỡ cơ hội hỏi họ đã dò khoảng bao lâu và việc dò tìm có ảnh hưởng thế nào đến thời điểm họ bắt đầu làm.
3. **Nếu phỏng vấn lại, mình sẽ đổi gì về người được hỏi hoặc câu hỏi?** Mình sẽ xác nhận ngay từ đầu lần đó diễn ra hôm nào. Khi nghe “lướt một hồi”, mình sẽ hỏi “Từ lúc mở nhóm chat đến lúc thấy ảnh, bạn nhớ khoảng bao lâu không?” Sau đó mình sẽ hỏi riêng việc họ làm ngay khi tìm được ảnh và lúc họ bắt đầu tìm nguồn. Mình sẽ chờ họ trả lời từng câu để phân biệt thời gian tìm ảnh với thời gian chờ làm rõ yêu cầu.

### Bùi Đức Tuấn, 2A202603902

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc giả thuyết?** Người dùng vẫn đang dùng những công cụ có sẵn, hoặc không dùng công cụ. Khả năng họ làm nốt các việc đang dở có vẻ cao hơn khả năng bỏ đi. Điều này còn tuỳ tình huống: lần này là mentor duty, cần nắm rõ nếu không muốn bị miss bài.
2. **Câu hỏi nào giúp kể tình huống cụ thể? Chỗ nào mình dẫn dắt hoặc bỏ lỡ tín hiệu?** Câu đã dùng: "Kể mình nghe về lần gần nhất bạn ghi lại một việc cần làm rồi sau đó phải tìm lại nó." Mình cần chuẩn bị câu hỏi tốt hơn: lỡ miệng nhắc tới "ghi note" trong khi không được nói về solution, và thêm "không?" nên câu thành có hoặc không. Người được phỏng vấn đáp "Có" rồi kể chung chung, tới khi được hỏi lại về lần gần nhất (03:29) mới kể buổi báo cáo mentor thứ Ba.
3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?** Mình muốn hỏi những người dùng ghi chú cho việc cá nhân, việc thường ngày. Câu mở chuyện đổi thành: "Lần gần nhất bạn phải tìm lại một việc cần làm đã ghi là hôm nào? Kể mình nghe hôm đó chuyện bắt đầu ra sao."

### Đinh Trần Nguyên, 2A202603517

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc giả thuyết?** Theo bản trích xuất hiện có, người tham gia nói việc tìm lại ghi chú khá nhanh nhờ ghi tiêu đề buổi họp, mất khoảng 2–3 phút để xem lại thông tin. Khó khăn được kể rõ hơn là ghi không kịp khi vừa nghe vừa ghi, khiến đôi lúc sót thông tin. Điều này làm mình nghi ngờ Pain A có thể không phải trở ngại chính trong tình huống này; cần đối chiếu lại audio và không khái quát từ một người.
2. **Câu hỏi nào giúp kể tình huống cụ thể? Chỗ nào mình dẫn dắt hoặc bỏ lỡ tín hiệu?** Câu hỏi về “lần gần nhất” mở được chủ đề tìm lại ghi chú, nhưng theo bản trích xuất, câu chuyện vẫn chủ yếu là thói quen chung, chưa neo rõ ngày diễn ra và trình tự của một lần cụ thể. Mình đã bỏ lỡ cơ hội hỏi tiếp thời điểm, nơi ghi và từng bước tìm lại.
3. **Nếu phỏng vấn lại, mình sẽ đổi gì?** Mình sẽ yêu cầu neo vào một lần cụ thể trước khi hỏi sâu: “Bạn nhớ lần cụ thể gần nhất tìm lại một việc đã ghi không? Lần đó là hôm nào? Kể mình nghe từ lúc bạn ghi đến lúc tìm lại nhé.” Sau đó mình sẽ hỏi riêng điều gì xảy ra sau khi đã tìm thấy ghi chú, để phân biệt khó khăn tìm kiếm với khó khăn lúc ghi chép.

## 6. AI Support Log

| Người dùng AI | AI | Việc AI đã giúp |
|---|---|---|
| Bùi Đức Tuấn | Claude | Đọc và tóm tắt đề trên LMS, dựng khung repo |
| Bùi Đức Tuấn | Claude | Soạn kịch bản phỏng vấn và đề xuất ba điều cần học; mình giữ nguyên ba điều này |
| Bùi Đức Tuấn | Claude | Hỏi từng câu và viết lại theo cách diễn đạt mạch lạc hơn| 
| Bùi Gia Huy (2A202603525) | Codex | Gợi ý cách diễn đạt và cấu trúc bản nháp giả thuyết Chặng 1 cho Case 5 |
| Bùi Gia Huy (2A202603525) | Codex | Sắp xếp Interview Record Chặng 3 từ transcript do Huy cung cấp và đánh dấu chi tiết cần đối chiếu với bản ghi |
| Bùi Gia Huy (2A202603525) | Codex | Đưa nguyên văn transcript do Huy cung cấp vào repo và gợi ý cách diễn đạt phần đối chiếu giả thuyết từ lượt phỏng vấn của Huy |
| Bùi Gia Huy (2A202603525) | Codex | Gợi ý bản nháp Reflection dựa trên transcript, gồm câu hỏi đã mở được câu chuyện và chỗ có thể hỏi sâu hơn |
| Bùi Đức Tuấn | Claude | Review bản Chặng 1 của ba thành viên, đề xuất lấy actor và pain của Huy, ghép mục 2.3 đến 2.7 từ bản đó và thêm điều kiện bác bỏ về việc chủ động bỏ |
| Bùi Đức Tuấn | Claude | Chuyển bản ghi phỏng vấn thành chữ ngay trên máy để đối chiếu khi ghi chép |
| Bùi Đức Tuấn | Claude | Rút ý từ bản chữ và điền bảng ghi chép phỏng vấn; mình đối chiếu và xác nhận từng ý |
| Bùi Đức Tuấn | Claude | Chỉnh câu chữ reflection từ ý của mình và đối chiếu câu đã hỏi với kịch bản |
| Bùi Đức Tuấn | Claude | Đề xuất câu mở chuyện mới và lý do sửa, mình duyệt; chép Conversation Guide vào README |
| Đinh Trần Nguyên (03517) | Codex | Đối chiếu các bản Chặng 1 trong repo, đề xuất cách ghép; soạn bản nháp tổng hợp Solution → Evidence và Problem Hypothesis |
| Đinh Trần Nguyên (03517) | Codex | Hỏi gợi mở và cấu trúc Big 3 cho Checkpoint 2 từ các lựa chọn của người dùng |
| Đinh Trần Nguyên (03517) | Codex | Soạn sườn Conversation Guide theo Big 3 đã chốt; không thêm dữ liệu phỏng vấn |
| Bùi Đức Tuấn | Claude | Gộp bản README của nhóm trên main, giữ mục 2 đến 4 theo bản đã chốt và giữ phần khai AI của Nguyên |
| Đinh Trần Nguyên (03517) | NotebookLM | Trích xuất nội dung ghi âm thành Interview Record; các chi tiết và exact quote cần đối chiếu lại với audio gốc |
| Bùi Đức Tuấn | Claude | Soạn Insight Summary của nhóm từ ghi chép của ba người, đưa bản chuyển lời của Tuấn vào repo và diễn đạt reflection từ ý của Tuấn |

Điểm AI làm sai hoặc hời hợt và cách nhóm sửa:

Pain A bản đầu do Claude soạn bị lệch với kịch bản phỏng vấn, nhóm thay bằng pain A của Huy. Bản chữ do máy nhận dạng sai nhiều từ, mình đối chiếu và xác nhận từng ý trước khi ghi. Claude cũng soạn lại capability và 6 hướng giải quyết.
