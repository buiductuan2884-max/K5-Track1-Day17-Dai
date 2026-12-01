# Lab ngày 17, Track 1: Product Discovery

## 1. Case đã chọn

Case 5, Ghi chú: Gom việc từ ghi chú. Danh sách thành viên ở [TEAM.md](TEAM.md).

## 2. Problem Hypothesis Brief

- [Bản nháp Chặng 1 của Bùi Gia Huy (2A202603525)](drafts/2A202603525-chang-1.md) để nhóm góp ý trước khi chốt.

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

| Actor | Đang làm gì | Pain hoặc hậu quả có thể có | Được lợi gì |
|---|---|---|---|
| Sinh viên ghi chú việc cần làm | Ghi việc, xem lại, tự làm | Sót việc, phải tìm lại | Làm được nhiều việc hơn, đỡ mất công |
| Đối phương (người được mua hộ, chở đi, thăm viếng) | Chờ việc được làm | Việc liên quan tới họ bị lỡ hoặc trễ | Việc được làm đúng hẹn |

Điều tra trước: sinh viên thường phải làm nhiều việc cùng lúc và có ghi lại việc cần làm. Chọn họ trước đối phương vì họ là người trực tiếp dùng, phải đổi hành vi và chịu hậu quả khi sót việc.

### 2.4 Situation và Job

Khi đang phải làm nhiều việc cùng lúc và phát sinh thêm việc cần làm, sinh viên đang cố hoàn thành đủ việc bằng cách ghi nhanh một todo list rồi xem lại.

JTBD Hypothesis: Khi đang phải làm nhiều việc cùng lúc, tôi muốn biết còn việc nào đáng làm, để làm nốt mà không bỏ sót và đỡ mất công.

### 2.5 Pain

Giả thuyết A: Khi làm nhiều việc cùng lúc, sinh viên khó nắm đủ các việc còn lại vì chỉ ghi vội một todo list cho đỡ tốn công, dẫn đến sót 1 đến 2 việc.

Giả thuyết B: Khi làm nhiều việc cùng lúc, sinh viên biết còn việc gì nhưng không bắt tay vào làm vì thấy việc chưa đáng làm hoặc trì hoãn, dẫn đến việc bị dời hoặc bỏ.

Điều tra A trước, vì có thể kiểm tra qua lần gần nhất họ phải tìm lại một việc đã ghi. Nếu họ vẫn nhớ và thấy việc đó mà không làm, chuyển sang B.

### 2.6 Evidence

| Cần kiểm tra | Làm nhóm tin hơn | Làm nhóm nghi ngờ hoặc bác bỏ |
|---|---|---|
| Tình huống có thật | Kể được một lần trong 7 ngày qua, có trình tự | Chỉ nói chung chung, không nhớ lần nào |
| Pain đáng kể | Việc bị lỡ hoặc trễ, họ bận tâm | Sót cũng không ảnh hưởng gì |
| Có workaround | Đã đổi cách ghi, đặt giờ xem lại, nhờ người nhắc | Chưa từng thử gì vì không cần |
| Có hậu quả | Phải làm lại, xin lỗi, mất tiền hoặc thời gian | Không kể được hậu quả nào |
| Lặp lại | Kể được lần trước đó nữa | Chỉ xảy ra một lần |

### 2.7 Chốt

Problem Hypothesis mang sang phỏng vấn: giả thuyết A.

Điều phải đúng: sinh viên có ghi việc, có lúc không thấy lại hoặc không xem lại việc đã ghi, và việc bị sót gây hậu quả họ quan tâm.

Điều khiến nhóm sửa hoặc bác bỏ: họ tìm và xem lại việc dễ dàng; việc không làm là do họ chủ động bỏ; hoặc sót việc không gây hậu quả.

Solution Parking Lot:

| Hướng giải quyết | AI / Không AI |
|---|---|
| 1. Đọc ghi chú trong ngày, gom việc, đoán hạn và nhắc | AI |
| 2. Chuyển ảnh chụp và tin nhắn thoại thành chữ để tìm lại được | AI |
| 3. Người dùng đánh dấu việc ngay lúc ghi, các mục đánh dấu nằm chung một chỗ | Không AI |
| 4. Một giờ cố định mỗi tối tự rà ghi chú trong 5 phút | Không AI |
| 5. Dùng một sổ duy nhất cho mọi việc, làm xong thì gạch | Không AI |
| 6. Chia sẻ lịch với người liên quan để họ cùng nhắc | Không AI |

## 3. Conversation Guide (bản cuối)

## 4. Practice Reflection

### Bùi Đức Tuấn, 2A202603902

## 5. AI Support Log

| Người dùng AI | AI | Việc AI đã giúp |
|---|---|---|
| Bùi Đức Tuấn | Claude | Đọc và tóm tắt đề trên LMS, dựng khung repo |
| Bùi Đức Tuấn | Claude | Soạn kịch bản phỏng vấn và đề xuất ba điều cần học; mình giữ nguyên ba điều này |
| Bùi Đức Tuấn | Claude | Hỏi từng câu và viết lại theo cách diễn đạt mạch lạc hơn| 
| Bùi Gia Huy (2A202603525) | Codex | Gợi ý cách diễn đạt và cấu trúc bản nháp giả thuyết Chặng 1 cho Case 5 |

Điểm AI làm sai hoặc hời hợt và cách nhóm sửa:
