# Lab ngày 17 — Chặng 1: Đặt giả thuyết

> **Bản nháp cá nhân.** Các nội dung do mình suy luận dưới đây là hypothesis, chưa phải fact, evidence hay kết luận validation. Hoàn thành phần suy luận cá nhân trước khi đối chiếu với nhóm.

## Thông tin

- **Tên:** Đinh Trần Nguyên
- **Case:** Case 5 — Ghi chú: Gom việc từ ghi chú
- **Ngày:**

## 1. Solution — Gỡ solution khỏi hình thức cụ thể

**Solution directive (đề bài):** Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để tìm câu có dạng việc cần làm, đoán hạn chót nếu ghi chú có nhắc ngày giờ, gom thành danh sách việc cần làm xếp theo hạn và đặt nhắc việc cho từng mục. Người dùng có thể sửa, xoá hoặc bỏ nhắc từng mục.

**Capability trung tính (không dùng tên feature/công nghệ):**

> Giúp người dùng nhận diện và theo dõi những việc cần làm cùng thời hạn được ghi rải rác trong ghi chú.

## 2. Change — Chuỗi thay đổi được kỳ vọng

**Solution → thay đổi ở người dùng → thay đổi ở hành vi/kết quả → outcome**

1. **Người dùng biết/làm được khác đi:** Có thể nhìn lại các việc cần làm và thời hạn đã ghi rải rác ở một chỗ.
2. **Hành vi thay đổi:** Người dùng xem lại danh sách, điều chỉnh mục hoặc hạn chưa đúng, rồi dựa vào đó để theo dõi và xử lý việc cần làm.
3. **Outcome kỳ vọng:** Ít bỏ sót việc hơn và có cơ hội hoàn thành đúng hạn hơn.

## 3. Actor — Các nhóm người có liên quan

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ có thể hưởng lợi thế nào? |
|---|---|---|---|
| Người ghi việc cần làm vào ghi chú *(actor chính)* | Ghi việc bằng chữ, ảnh hoặc tin nhắn tự gửi; sau đó tìm lại | Có thể mất thời gian tìm, quên việc hoặc quên hạn | Có thể tìm và theo dõi việc cần làm dễ hơn |
| Người liên quan đến việc được ghi *(nếu có)* | Chờ actor chính hoàn thành hoặc phối hợp một việc | Có thể bị ảnh hưởng nếu việc trễ hoặc bị bỏ sót | Có thể nhận kết quả đúng hạn hơn |
| Nhà cung cấp app ghi chú *(stakeholder)* | Cung cấp nơi ghi và lưu ghi chú | Có thể khó biết người dùng có tìm lại và sử dụng ghi chú không | Có thể tăng mức độ hữu ích và sử dụng app |

**Actor chọn để điều tra trước:** Người dùng ghi nhanh việc cần làm vào app ghi chú, rồi có lúc phải tìm lại.

**Vì sao chọn nhánh này thay vì actor khác?** Đề bài chọn người phỏng vấn theo hành vi gần đây: trong bảy ngày qua đã ghi một việc cần làm rồi phải tìm lại. Nhóm này gắn trực tiếp với hành vi cần tìm hiểu; chưa giả định nghề hay độ tuổi.

## 4. Situation & Job — Tình huống và việc cần hoàn thành

- **Tình huống/trigger bắt đầu:** Người dùng cần xử lý một việc mà trước đó họ đã ghi vào app ghi chú.
- **Actor muốn hoàn thành việc gì:** Tìm lại nội dung việc cần làm và thông tin liên quan, chẳng hạn hạn chót nếu có.
- **Cách họ đang làm hiện tại:** Tìm lại ghi chú bằng cách họ đang dùng hiện nay; chưa giả định là họ cuộn, tìm kiếm hay mở từng ghi chú.
- **Điểm có thể bắt đầu vướng mắc (chưa kết luận pain):** Chưa xác định — cần hỏi về lần gần nhất, tránh đoán trước pain.

**Situation & Job:** Khi cần xử lý một việc đã ghi trước đó, người dùng cố tìm lại nội dung và thông tin liên quan trong app ghi chú bằng cách họ đang dùng hiện nay.

**JTBD Hypothesis:** Khi cần xử lý một việc đã ghi lại, tôi muốn tìm lại nội dung và thông tin liên quan, để biết mình cần làm gì tiếp theo.

## 5. Pain — Các cách giải thích cạnh tranh

### Pain Hypothesis A — Khó tìm lại ghi chú

Khi cần xử lý một việc đã ghi, người dùng gặp khó khăn tìm lại đúng nội dung giữa các ghi chú vì thông tin được ghi nhanh và có thể nằm rải rác ở nhiều ghi chú hoặc định dạng, dẫn đến mất thời gian hoặc bỏ sót việc.

### Pain Hypothesis B — Tìm thấy nhưng khó chuyển thành hành động

Khi đã tìm được ghi chú, người dùng vẫn gặp khó khăn xác định việc cần làm tiếp theo hoặc thời hạn vì nội dung ghi nhanh có thể thiếu rõ ràng, dẫn đến trì hoãn hoặc quên thực hiện.

**Giả thuyết cá nhân chọn để điều tra trước:** A

**Lý do chọn:** Tiêu chí người phỏng vấn trong đề tập trung vào người đã ghi một việc rồi phải tìm lại trong bảy ngày gần đây, nên Hypothesis A là nhánh trực tiếp để điều tra trước. Đây là lý do chọn hướng hỏi, không phải bằng chứng rằng pain A tồn tại.

## 6. Evidence — Điều cần tìm để kiểm tra giả thuyết

> Chỉ ghi evidence sau khi có sự kiện/hành vi thực tế. Ở bản nháp trước phỏng vấn, ghi rõ đây là điều cần tìm, không coi như evidence đã có.

| Cần kiểm tra | Evidence làm mình tin hơn | Evidence làm mình nghi ngờ hoặc bác bỏ |
|---|---|---|
| Tình huống có thật, gần đây | Kể được lần gần nhất cần tìm lại một việc đã ghi, thời điểm và trình tự cụ thể | Không nhớ lần nào gần đây; việc được ghi không cần tìm lại hoặc tình huống không xảy ra |
| Pain có ý nghĩa với actor | Mô tả được trở ngại cụ thể và vì sao việc tìm lại quan trọng lúc đó | Tìm lại dễ dàng, không gây bận tâm hoặc không ảnh hưởng việc cần làm |
| Workaround đã dùng | Đã cuộn/tìm kiếm/mở nhiều ghi chú, ghi lại ở nơi khác, hỏi người khác hoặc dùng cách khác; mô tả được công sức | Không cần workaround; cách hiện tại nhanh và đủ tin cậy |
| Consequence đã xảy ra | Có ví dụ thực tế về mất thời gian, trễ việc, bỏ sót hoặc ảnh hưởng cụ thể | Không có hậu quả đáng kể; việc vẫn được xử lý đúng lúc bằng cách hiện tại |
| Pattern có lặp lại | Kể được nhiều lần riêng biệt hoặc một cách xử lý lặp lại | Chỉ là sự kiện đơn lẻ, hiếm gặp hoặc không có dấu hiệu lặp |
| Phân biệt Hypothesis A với B | Người dùng khó tìm đúng ghi chú/nội dung, dù đã có ý định tìm | Người dùng tìm được ghi chú dễ dàng; khó khăn chính là không rõ bước tiếp theo/hạn chót, phù hợp Hypothesis B hơn |

## Problem Hypothesis mang sang Chặng 2

> **Bản nháp cá nhân theo Pain Hypothesis A:** Khi cần xử lý một việc đã ghi trước đó, người dùng có thể gặp khó khăn tìm lại đúng nội dung trong app ghi chú vì thông tin được ghi nhanh và nằm rải rác, dẫn đến mất thời gian hoặc có nguy cơ bỏ sót việc.

**Điều gì phải đúng để giả thuyết đứng vững?**

- Người được phỏng vấn thực sự đã ghi một việc cần làm và phải tìm lại trong một tình huống gần đây.
- Họ gặp trở ngại cụ thể khi tìm đúng ghi chú/nội dung, không chỉ kể một bất tiện chung chung.
- Trở ngại khiến họ tốn công hoặc tạo ra hậu quả có ý nghĩa với họ.
- Hành vi/workaround hoặc tình huống tương tự có dấu hiệu lặp lại; chưa thể kết luận điều này chỉ từ một cuộc phỏng vấn.

**Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết?**

- Người dùng tìm lại nhanh, không gặp trở ngại đáng kể và không cần workaround.
- Việc tìm lại hiếm xảy ra hoặc không tạo hậu quả quan trọng với họ.
- Bằng chứng cho thấy trở ngại chính xuất hiện sau khi đã tìm thấy ghi chú, phù hợp Hypothesis B hơn.
- Người dùng không ghi việc cần làm trong app ghi chú hoặc tình huống không khớp actor/situation đang giả định.

## Solution Parking Lot — Ít nhất 5 hướng

| # | Hướng giải quyết có thể có | AI / Không sử dụng AI |
|---|---|---|
| 1 | Người dùng tự tạo checklist hoặc mẫu ghi việc cần làm trong ghi chú | Không sử dụng AI |
| 2 | Gắn nhãn/tag cho ghi chú có việc cần làm để người dùng lọc lại | Không sử dụng AI |
| 3 | Cho phép tạo nhắc việc hoặc liên kết ghi chú với lịch/ứng dụng việc cần làm | Không sử dụng AI |
| 4 | Tìm kiếm/lọc ghi chú theo từ khoá hoặc thông tin ngày tháng | Không sử dụng AI |
| 5 | Đề xuất trích việc và hạn từ ghi chú để người dùng xem lại, xác nhận trước khi theo dõi | Có thể sử dụng AI |

## AI Log

| Phần việc | Tự mình suy luận/viết | AI hỗ trợ | Ghi chú |
|---|---|---|---|
| Capability trung tính | Người dùng đưa ý ban đầu về danh sách việc/hạn và mong muốn không bỏ quên | AI đề xuất cách diễn đạt trung tính; người dùng đồng ý | Cần rà lại nếu người dùng muốn đổi câu chữ |
| Change | Người dùng đồng ý bản nháp về việc nhìn lại, theo dõi và giảm bỏ sót | AI soạn ba mắt xích dựa trên ý người dùng và directive | Hypothesis, chưa phải evidence |
| Actor | Người dùng đồng ý đề xuất actor chính và các stakeholder | AI đề xuất nhóm actor trung tính, bảng khả năng pain/lợi ích và lý do chọn | Tất cả pain/lợi ích trong bảng là giả thuyết |
| Situation & Job | Người dùng đồng ý bản nháp | AI đề xuất tình huống, job và JTBD | Cách hiện tại và điểm vướng mắc vẫn cần hỏi người dùng thật |
| Pain A/B và nhánh điều tra trước | Người dùng chọn Pain A để điều tra trước | AI đề xuất hai pain hypothesis cạnh tranh và lý do ưu tiên A | Đây là lựa chọn hypothesis cá nhân, chưa phải evidence hay validation |
| Evidence, Problem Hypothesis, Parking Lot | Chưa được người dùng xem/chốt | AI soạn tiêu chí evidence, problem hypothesis và các hướng giải quyết | Các mục này vẫn là bản nháp, chưa được validation hoặc chốt cuối |
| 15 phút suy luận cá nhân ban đầu | Chưa được ghi nhận trong cuộc trao đổi | — | Không tự kết luận người dùng đã hoàn thành phần này |

