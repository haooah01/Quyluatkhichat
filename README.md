# THH-DMA-001

## THH Dimensional Model of Human Attributes

**Kiến trúc phân tích khí chất và hành vi đa chiều**<br>
Phiên bản `0.1.0` · Khung khái niệm · Ngôn ngữ: Tiếng Việt

> **Trạng thái:** Đây là mô hình đề xuất để tổ chức quan sát và đặt giả thuyết, không phải thang đo tâm lý đã chuẩn hóa, công cụ chẩn đoán hay học thuyết đã được xác nhận. Mức bao phủ ước tính **70–80% cho bản thiết kế khái niệm**; con số này không phải kết quả nghiên cứu hay tỷ lệ chính xác thống kê. Độ tin cậy, giá trị đo lường và khả năng dự báo hiện **chưa được xác lập**.

> **Tài liệu đi kèm:** [THH-DMA-001-PHỤ — Khung vận dụng dựa trên nền quy luật](THH-DMA-001-PHU.md) giữ nguyên bản chính và hướng dẫn dùng các nguyên tắc nền như điểm tựa để nhận định lại từng trường hợp, thay vì áp cứng mô hình.

## 1. Mục tiêu và phạm vi

THH-DMA hướng tới mô tả một người **phản ứng ra sao, điều tiết thế nào, hành vi thay đổi theo tình huống và thời gian ra sao**, thay vì xếp họ vào một kiểu khí chất duy nhất.

Mô hình phân biệt:

- **Đặc điểm nền (trait):** khuynh hướng tương đối ổn định, không đồng nghĩa với bất biến.
- **Trạng thái (state):** điều một người đang trải qua tại một thời điểm cụ thể.
- **Kỹ năng (skill):** năng lực có thể học và luyện tập.
- **Thói quen/chiến lược:** cách hành động thường dùng hoặc được lựa chọn.
- **Kết quả (outcome):** điều quan sát được sau hành động, chịu ảnh hưởng của cả cá nhân lẫn hoàn cảnh.

Mô hình không dùng để chẩn đoán rối loạn, xếp hạng giá trị con người, tuyển dụng tự động hay suy luận chắc chắn về hành vi tương lai. Mọi nhận định cần có điều kiện quan sát và bằng chứng đi kèm.

## 2. Bản đồ kiến trúc

Các lớp L0–L4 tổ chức những khía cạnh cần quan sát. L5–L9 là các lớp phân tích và quy trình kiểm chứng; chúng **không phải các nhóm tính cách bổ sung**.

```mermaid
flowchart TD
    P["Hồ sơ tại thời điểm t, trong bối cảnh c"]
    L0["L0 · Nền tảng<br/>Phản ứng · Điều tiết · Duy trì"]
    L1["L1 · Biểu hiện và vận hành<br/>Biểu hiện · Thích nghi · Ổn định"]
    L2["L2 · Động lực theo thời gian<br/>Kích hoạt · Diễn tiến · Hồi phục"]
    L3["L3 · Bối cảnh<br/>Môi trường · Xã hội · Nhiệm vụ"]
    L4["L4 · Siêu nhận thức và phát triển<br/>Tự nhận biết · Tự điều chỉnh · Tự phát triển"]
    X["L5–L9 · Tương tác · Phát triển · Đo lường<br/>Đối chiếu khoa học · Ứng dụng"]
    P --> L0
    P --> L1
    P --> L2
    P --> L3
    P --> L4
    L0 --> X
    L1 --> X
    L2 --> X
    L3 --> X
    L4 --> X
```

Ký hiệu dấu phẩy (′), hai dấu phẩy (″), ba dấu phẩy (‴) và số mũ (⁽⁴⁾) chỉ là quy ước đặt tên cho các lớp trong tài liệu này. Đây **không phải ký hiệu chuẩn** trong tâm lý học, cũng không hàm ý các chiều có quan hệ đạo hàm hay được suy ra bằng công thức từ XYZ.

## 3. Từ điển chiều đề xuất

Các chiều dưới đây là **nhãn làm việc**. Mỗi chiều cần được định nghĩa thao tác và kiểm tra xem có đo khác với các chiều còn lại hay không. “Cao” không mặc định là tốt; “thấp” không mặc định là xấu.

### L0 — Nền tảng: XYZ

| Ký hiệu | Chiều | Câu hỏi chính | Biến quan sát gợi ý |
|---|---|---|---|
| **X** | **Phản ứng (Reactivity)** | Hệ thống phản ứng thế nào trước kích thích? | Ngưỡng và độ nhạy; cường độ; độ trễ; tốc độ xuất hiện; mức phân biệt giữa các cường độ kích thích. |
| **Y** | **Điều tiết (Regulation)** | Phản ứng được kiểm soát hoặc điều chỉnh ra sao? | Kiểm soát xung động; điều tiết cảm xúc; duy trì/chuyển hướng chú ý; trì hoãn phản ứng; chuyển trạng thái. |
| **Z** | **Duy trì (Persistence)** | Hoạt động hoặc mục tiêu được duy trì ra sao? | Độ bền hoạt động; kiên trì; duy trì tập trung; thời lượng phản ứng; tiếp tục hoặc quay lại sau gián đoạn. |

**Lưu ý:** Các thành phần trong một chiều cũng có thể không đồng nhất. Ví dụ, duy trì tập trung không tự động đồng nghĩa với kiên trì mục tiêu. Chưa gộp các chỉ báo thành một điểm tổng nếu chưa có bằng chứng cho thấy chúng cùng đo một cấu trúc.

### L1 — Biểu hiện và vận hành: X′Y′Z′

| Ký hiệu | Chiều | Câu hỏi chính | Biến quan sát gợi ý |
|---|---|---|---|
| **X′** | **Biểu hiện (Expression)** | Trải nghiệm được biểu hiện hoặc truyền đạt thế nào? | Mức biểu hiện ra ngoài; độ phù hợp giữa cảm xúc tự báo cáo và biểu hiện; diễn đạt bằng lời; chuyển ý định thành hành động. Trải nghiệm bên trong cần được hỏi trực tiếp, không suy ra chỉ từ vẻ ngoài. |
| **Y′** | **Thích nghi (Adaptability)** | Cách làm thay đổi thế nào khi điều kiện thay đổi? | Điều chỉnh chiến lược; tiếp nhận phản hồi; đổi cách giao tiếp; chuyển phương pháp giải quyết vấn đề; thích nghi với môi trường mới. |
| **Z′** | **Ổn định (Stability)** | Mức nhất quán và duy trì cân bằng thể hiện thế nào? | Nhất quán hành vi trong điều kiện tương tự; chống xao nhãng; phục hồi sau áp lực; duy trì hiệu suất. Phân biệt với Z: Z mô tả khả năng duy trì, Z′ mô tả tính ổn định của biểu hiện qua điều kiện/thời điểm. |

X′Y′Z′ không phải công thức được suy ra trực tiếp từ XYZ. Chúng là các chiều bổ sung cần kiểm tra tương quan, chồng lấn và giá trị riêng.

### L2 — Động lực theo thời gian: X″Y″Z″

| Ký hiệu | Chiều | Câu hỏi chính | Biến quan sát gợi ý |
|---|---|---|---|
| **X″** | **Kích hoạt (Activation)** | Phản ứng bắt đầu khi nào và bằng cách nào? | Độ trễ; tốc độ kích hoạt; ngưỡng chuyển trạng thái; nhiều phản ứng đồng thời. |
| **Y″** | **Diễn tiến (Trajectory)** | Cường độ và hướng phản ứng thay đổi thế nào? | Tốc độ tăng/giảm; thời gian duy trì; đổi hướng phản ứng; chuyển từ phản ứng tự động sang suy nghĩ có chủ đích. |
| **Z″** | **Hồi phục (Recovery)** | Sau phản ứng hoặc gián đoạn, trạng thái và hoạt động trở lại ra sao? | Thời gian và mức hồi phục; mức gần với nền ban đầu; tiếp tục nhiệm vụ; thay đổi qua những lần áp lực lặp lại. |

Nên mô tả một chu kỳ bằng các mốc **trước kích thích → khởi phát → đỉnh phản ứng → giảm cường độ → hồi phục**, thay vì chỉ gán một điểm chung. Đường cong phản ứng chỉ là mô hình hóa khi chưa có dữ liệu đo thực tế.

### L3 — Bối cảnh: X‴Y‴Z‴

| Ký hiệu | Chiều | Câu hỏi chính | Biến quan sát gợi ý |
|---|---|---|---|
| **X‴** | **Độ nhạy với môi trường** | Những đặc điểm môi trường nào làm thay đổi phản ứng? | Thay đổi không gian; tiếng ồn/kích thích; áp lực xã hội; bất định; thay đổi quy tắc. |
| **Y‴** | **Tương tác xã hội** | Người đó vận hành thế nào trong tương tác? | Chủ động tiếp cận; hợp tác; dẫn dắt; lắng nghe; xử lý bất đồng. |
| **Z‴** | **Môi trường nhiệm vụ** | Yêu cầu công việc ảnh hưởng đến hành vi ra sao? | Deadline; độ khó; làm độc lập/nhóm; đa nhiệm; mức rõ ràng của mục tiêu. |

**Ma trận bối cảnh tối thiểu:** cá nhân, gia đình/quan hệ gần, xã hội/người lạ, học tập, công việc, xung đột, bất định và thay đổi. Không suy rộng từ một môi trường sang mọi môi trường.

### L4 — Siêu nhận thức và phát triển: X⁽⁴⁾Y⁽⁴⁾Z⁽⁴⁾

| Ký hiệu | Chiều | Câu hỏi chính | Biến quan sát gợi ý |
|---|---|---|---|
| **X⁽⁴⁾** | **Tự nhận biết (Self-awareness)** | Người đó nhận ra gì về trải nghiệm và khuôn mẫu của mình? | Nhận diện cảm xúc/tác nhân; nhận diện điểm mạnh và giới hạn; nhận diện khuôn mẫu; phân biệt cảm nhận với dữ kiện. |
| **Y⁽⁴⁾** | **Tự điều chỉnh (Self-regulation)** | Người đó chủ động điều chỉnh và kiểm tra hành động ra sao? | Chủ động chọn cách điều chỉnh; đặt nguyên tắc; kiểm tra quyết định; sửa sai; đổi chiến lược khi cần. |
| **Z⁽⁴⁾** | **Tự phát triển (Self-development)** | Người đó học và duy trì thay đổi thế nào? | Học từ trải nghiệm; xây dựng thói quen; phát triển kỹ năng; duy trì thay đổi; chuyển kỹ năng sang tình huống mới. |

Tự nhận biết và tự điều chỉnh không thể được xác nhận chỉ qua một lời tự nhận xét. Cần xem xét hành vi theo thời gian, ngữ cảnh và nguồn bằng chứng khác.

## 4. Các yếu tố bổ sung — chỉ dùng khi cần

Không nên ép mọi thuộc tính vào XYZ hoặc mở rộng thành hàng chục chiều trước khi chứng minh chúng cần thiết. Khi một câu hỏi nghiên cứu đòi hỏi, có thể ghi riêng các **yếu tố bổ trợ**:

| Yếu tố | Phạm vi gợi ý | Ranh giới cần kiểm tra |
|---|---|---|
| Động lực/mục tiêu | Nhu cầu, lý do hành động, ưu tiên mục tiêu | Phân biệt với khả năng duy trì mục tiêu (Z). |
| Nhận thức/chức năng điều hành | Xử lý thông tin, lập kế hoạch, ức chế, chuyển đổi | Không đồng nhất với điều tiết cảm xúc (Y). |
| Chú ý | Phân bổ và duy trì chú ý trong nhiệm vụ | Có thể giao với Y và Z; cần định nghĩa rõ. |
| Quan hệ xã hội | Khuynh hướng và kỹ năng tương tác | Phân biệt đặc điểm cá nhân với yêu cầu tình huống (Y‴). |
| Thời gian | Nhận thức deadline, trình tự và nhịp độ | Phân biệt khuynh hướng với kỹ năng tổ chức. |
| Tính mới/bất định | Phản ứng trước điều chưa biết | Có thể là thuộc tính phản ứng hoặc đặc điểm của bối cảnh. |

Không gán thêm ký hiệu chữ cái cố định cho các yếu tố này ở phiên bản đầu: các nhãn như C, S, T hoặc P dễ trùng nghĩa với những chiều khác và chưa tạo thêm độ chính xác.

## 5. Tương tác giữa các chiều

Mục tiêu là mô tả **chuỗi giả thuyết có điều kiện**, không tự khẳng định quan hệ nhân quả.

```text
Tình huống / tác nhân
        ↓
Phản ứng ban đầu (X, X″)
        ↓                    ↘
Điều tiết (Y)  ←→  Diễn tiến phản ứng (Y″)
        ↓
Đánh giá thông tin / chiến lược thích nghi (Y′; yếu tố nhận thức nếu cần)
        ↓
Biểu hiện và hành động (X′)
        ↓
Duy trì hoặc hồi phục (Z, Z″; ổn định biểu hiện Z′)
        ↓
Kết quả quan sát được — có ảnh hưởng của bối cảnh và nguồn lực
```

**Ví dụ — nhận phản hồi tiêu cực về một nhiệm vụ**

1. Ghi rõ nội dung phản hồi và bối cảnh (Z‴).
2. Quan sát hoặc hỏi về phản ứng ban đầu và thời điểm khởi phát (X, X″).
3. Ghi nhận cách người đó đánh giá phản hồi và điều tiết phản ứng (Y; nhận thức nếu cần).
4. Quan sát việc thay đổi cách làm sau phản hồi (Y′), hành động biểu hiện ra ngoài (X′) và việc tiếp tục cải thiện (Z).
5. Ghi kết quả thực tế cùng các yếu tố khác như thời hạn, nguồn lực và mức độ rõ ràng của yêu cầu.

Chuỗi này là **khung đặt câu hỏi**. Một kết quả đơn lẻ không chứng minh chiều nào gây ra kết quả đó.

## 6. Mô hình hồ sơ theo thời gian và bối cảnh

Hồ sơ được hiểu là một tập hợp quan sát có điều kiện:

\[
P(t,c)=\{D_i,\,V_i,\,E_i,\,Q_i\}
\]

Trong đó:

- \(t\): thời điểm hoặc khoảng thời gian quan sát.
- \(c\): bối cảnh và điều kiện quan sát.
- \(D_i\): chiều đang xem xét.
- \(V_i\): giá trị/nhận định theo quy tắc đã định.
- \(E_i\): bằng chứng hỗ trợ.
- \(Q_i\): chất lượng hoặc độ tin cậy của bằng chứng.

Không nên tạo một “điểm con người” duy nhất bằng cách cộng tất cả chiều. Hồ sơ cần giữ riêng **trait, state, skill, chiến lược và outcome**; điểm thiếu dữ liệu phải được ghi là “chưa biết”, không tự đổi thành 0.

## 7. Quy trình ghi nhận và thang mô tả

### Phiếu ghi nhận cho từng chiều

| Trường | Nội dung |
|---|---|
| Mã và tên chiều | Ví dụ: `X — Phản ứng`. |
| Định nghĩa thao tác | Hành vi/trải nghiệm cụ thể nào được tính là bằng chứng? |
| Điều kiện | Tình huống, tác nhân, nhiệm vụ, người liên quan và nguồn lực. |
| Quan sát | Mô tả hành vi cụ thể, tránh nhãn phán xét. |
| Nguồn | Tự báo cáo, quan sát viên, hồ sơ hành vi hoặc nhiều nguồn. |
| Thời điểm | Ngày/giờ hoặc khoảng thời gian; phân biệt trạng thái tức thời và khuynh hướng. |
| Giá trị và độ tin cậy | Điểm mô tả kèm mức chắc chắn và lý do. |
| Bằng chứng đối lập | Trường hợp không phù hợp với giả thuyết ban đầu. |

### Thang nội bộ 0–5

Chỉ dùng sau khi đã xác định hành vi, khoảng quan sát và quy tắc chấm. Đây là **thang mô tả nội bộ**, chưa được chuẩn hóa:

| Điểm | Mô tả gợi ý |
|---:|---|
| 0 | Chưa ghi nhận trong khoảng quan sát đã định; không có nghĩa là người đó không có đặc điểm này. |
| 1 | Hiếm khi thể hiện trong các điều kiện đã quan sát. |
| 2 | Thỉnh thoảng; biểu hiện còn không ổn định. |
| 3 | Biểu hiện ở mức trung bình trong các điều kiện đã quan sát. |
| 4 | Thường xuyên thể hiện trong các điều kiện đã quan sát. |
| 5 | Biểu hiện nổi bật và nhất quán trong các điều kiện đã quan sát. |

Nếu không đủ dữ liệu, ghi **N/A — chưa đánh giá**, không chấm 0. Không so sánh điểm giữa người với nhau cho đến khi có quy trình đo và bằng chứng về tính phù hợp.

### Nguyên tắc quan sát

1. Xác định câu hỏi và chiều cần quan sát trước khi thu thập dữ liệu.
2. Ghi hành vi cụ thể, tình huống và thời điểm; không suy ra đặc điểm từ một sự kiện.
3. Phân biệt cảm xúc, suy nghĩ, hành động và kết quả.
4. Dùng nhiều thời điểm, nhiều bối cảnh và — khi phù hợp — nhiều nguồn thông tin.
5. Ghi cả bằng chứng ủng hộ lẫn bằng chứng không ủng hộ nhận định.
6. Cập nhật hoặc rút lại kết luận khi dữ liệu mới không phù hợp.
7. Tôn trọng sự đồng thuận, quyền riêng tư và mục đích sử dụng dữ liệu.

## 8. Kiểm chứng khoa học — những gì còn thiếu

Tên gọi hay cấu trúc gọn không tạo ra tính khoa học. Trước khi dùng như một công cụ đánh giá, cần:

1. **Rà soát nội dung:** chuyên gia và người tham gia mục tiêu đánh giá định nghĩa, tính rõ ràng và phần bị bỏ sót.
2. **Thử nghiệm cách hiểu:** kiểm tra người trả lời hiểu câu hỏi và thang điểm như dự kiến.
3. **Độ tin cậy:** xem xét độ nhất quán giữa người chấm, giữa các lần đo và trong các nhóm chỉ báo.
4. **Cấu trúc đo lường:** kiểm tra các chỉ báo có thực sự gom thành chiều dự kiến hay không.
5. **Tính phân biệt/hội tụ:** xác định chiều nào trùng lặp, liên hệ hợp lý hoặc không phân biệt được.
6. **Giá trị theo bối cảnh:** kiểm tra kết quả có thay đổi theo tuổi, văn hóa, môi trường và điều kiện quan sát hay không.
7. **Khả năng dự báo:** định trước kết quả cần dự báo và kiểm tra trên dữ liệu độc lập; không dùng tương quan để tuyên bố nhân quả.
8. **Tính công bằng và an toàn:** đánh giá nguy cơ thiên lệch, gắn nhãn, kỳ thị hoặc dùng điểm ngoài mục đích.

Việc đối chiếu có thể tham khảo các khung đã nghiên cứu như lý thuyết khí chất của **Rothbart**, các mô hình đặc điểm rộng như **Big Five/HEXACO**, nghiên cứu về **điều tiết cảm xúc** và **chức năng điều hành**. Đây là các hệ quy chiếu để so sánh khái niệm, không phải bằng chứng rằng THH-DMA đã được xác nhận. Không dùng các phân loại lịch sử như dịch thể Hippocrates hoặc hình thể Kretschmer để suy ra đặc điểm cá nhân.

## 9. Ứng dụng phù hợp và giới hạn

**Có thể dùng ở giai đoạn khái niệm để:**

- tổ chức nhật ký tự quan sát;
- thảo luận về phản ứng, môi trường và chiến lược cá nhân;
- hình thành giả thuyết cần kiểm tra;
- thiết kế nghiên cứu thử nghiệm và bộ câu hỏi ban đầu.

**Chưa nên dùng để:**

- chẩn đoán, điều trị hoặc thay thế đánh giá chuyên môn;
- tuyển dụng, cho điểm năng lực hoặc quyết định quyền lợi;
- dự đoán hành vi cá nhân một cách chắc chắn;
- gán nhãn “tốt/xấu”, “bình thường/bất thường”;
- công bố các điểm số như kết quả khoa học đã chuẩn hóa.

Hồ sơ cá nhân chứa dữ liệu nhạy cảm về hành vi và cảm xúc. Chỉ thu thập dữ liệu cần thiết, có sự đồng thuận rõ ràng, giới hạn người truy cập và thời gian lưu giữ; không chia sẻ hồ sơ cá nhân khi chưa được phép.

## 10. Tiêu chí hoàn thiện phiên bản

| Tiêu chí | Điều kiện cần để đạt |
|---|---|
| Bao phủ | Mỗi chiều gắn với câu hỏi và hiện tượng cụ thể. |
| Phân biệt | Có lý do và dữ liệu cho thấy chiều không chỉ đổi tên một chiều khác. |
| Đo được | Có chỉ báo, điều kiện, nguồn và quy tắc chấm rõ ràng. |
| Theo thời gian | Phân biệt trait, state, skill, chiến lược và outcome. |
| Theo bối cảnh | Không khái quát quá mức từ một môi trường. |
| Lặp lại | Người khác có thể áp dụng quy trình tương tự và so sánh kết quả. |
| Có giá trị | Độ tin cậy, cấu trúc, công bằng và khả năng dự báo được kiểm tra. |
| Có ích | Mục đích sử dụng rõ, lợi ích phù hợp với rủi ro và giới hạn. |

**Nguyên tắc tối giản:** chỉ giữ một chiều khi nó bổ sung thông tin cần thiết và đo được; nếu hai chiều trùng lặp, cần gộp, tách lại định nghĩa hoặc loại bỏ.

## 11. Lộ trình phát triển

| Giai đoạn | Đầu ra |
|---|---|
| **A · Khung khái niệm** | Chốt từ điển chiều, ranh giới khái niệm, phạm vi và cảnh báo sử dụng. |
| **B · Định nghĩa thao tác** | Mỗi chiều có chỉ báo, câu hỏi, điều kiện quan sát và ví dụ/bằng chứng đối lập. |
| **C · Thử nghiệm nhỏ** | Thử cách hiểu và quy trình ghi nhận; sửa mục mơ hồ hoặc trùng lặp. |
| **D · Kiểm chứng** | Thiết kế nghiên cứu phù hợp để đánh giá độ tin cậy, cấu trúc, tính phân biệt và công bằng. |
| **E · Ứng dụng có giới hạn** | Chỉ triển khai cho mục đích đã kiểm tra; công bố giới hạn và theo dõi tác động. |

Bản `0.1.0` chủ yếu hoàn thành **Giai đoạn A** và phác thảo một phần Giai đoạn B. Phần chưa hoàn thành quan trọng nhất là bộ công cụ đo lường, dữ liệu thử nghiệm, kiểm chứng độc lập và quy tắc ứng dụng.

## Kết luận

THH-DMA chuyển câu hỏi từ **“người này thuộc loại khí chất nào?”** sang **“phản ứng nào xuất hiện, trong điều kiện nào, được điều tiết và duy trì ra sao, rồi thay đổi thế nào theo thời gian?”**. Giá trị hiện tại của tài liệu là một bản đồ khái niệm có cấu trúc để hướng dẫn quan sát và nghiên cứu tiếp theo — không phải một phép đo hoàn chỉnh về con người.
