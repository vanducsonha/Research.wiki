# HƯỚNG DẪN: QUY TRÌNH XÂY DỰNG MÔ HÌNH NGHIÊN CỨU SEM

Xây dựng một mô hình nghiên cứu chuẩn chỉnh cho **Mô hình cấu trúc tuyến tính (SEM)** đòi hỏi sự kết hợp chặt chẽ giữa tư duy logic, lý thuyết nền tảng và bằng chứng thực nghiệm. SEM không chỉ đơn thuần là nối các mũi tên giữa các biến, mà là câu chuyện logic giải thích **bản chất tâm lý hoặc hành vi** của con người.

---

## GIAI ĐOẠN 1: ĐỊNH HÌNH BỐI CẢNH VÀ SĂN BÀI BÁO GỐC (SEED PAPERS)

Mọi nghiên cứu xuất sắc đều bắt đầu từ một bối cảnh thực tế rõ ràng và một vài bài báo nền tảng chất lượng cao.

* **Bước 1: Thu hẹp phạm vi công nghệ và hành vi.** Thay vì chọn "AI trong TMĐT" (quá rộng), hãy chọn một bối cảnh cụ thể của năm 2026. Ví dụ: *Hành vi chấp nhận rủi ro tài chính khi sử dụng AI Autonomous Agents (Đại lý AI tự trị) để tự động săn deal và thanh toán trên sàn TMĐT*.
* **Bước 2: Tìm 3–5 bài báo gốc (Seed papers).** Lên Google Scholar hoặc Dimensions.ai quét các bài báo thuộc danh mục Q1 (tạp chí *CHB, IJIM, JRCS*) trong vòng 3 năm trở lại đây bằng cú pháp nâng cao:
  > `("Autonomous AI" OR "AI agent") AND "Trust" AND "E-commerce" AND "SEM"`
* **Bước 3: Sàng lọc bài gốc.** Chọn những bài có sơ đồ mô hình thực nghiệm rõ ràng, có bảng câu hỏi (Measurement items) để chuẩn bị cho việc kế thừa thang đo sau này.

---

## GIAI ĐOẠN 2: LẬP BẢN ĐỒ TRI THỨC VÀ TÌM KHOẢNG TRỐNG (RESEARCH GAPS)

Mục tiêu của giai đoạn này là tìm ra "vùng đất trống" mà các nghiên cứu trước bỏ quên để tạo tính mới (Novelty).

* **Sử dụng Connected Papers:** Nhập DOI của bài báo gốc tâm đắc nhất. Nhìn vào sơ đồ để phát hiện ra các cụm nghiên cứu chính và các bài báo nằm ở vùng biên (những hướng đi mới manh nha).
* **Sử dụng ResearchRabbit:** Tạo một Collection, bỏ các bài tìm được vào. Công cụ này sẽ tự động gợi ý các bài báo mới nhất (đến năm 2026) và các tác giả đầu ngành (Key Authors).
* **Xác định Gap:** Tìm xem các nghiên cứu trước đang bị giới hạn ở điều gì (mẫu nghiên cứu chỉ ở phương Tây? Chỉ nghiên cứu AI dạng tĩnh? Chưa xem xét đến yếu tố cảm xúc?).

---

## GIAI ĐOẠN 3: LỰA CHỌN LÝ THUYẾT NỀN TẢNG (THEORETICAL FRAMEWORK)

Mô hình SEM bắt buộc phải có một hoặc vài lý thuyết nền tảng làm "bệ đỡ". Bạn không thể tự chế ra các mối quan hệ nếu không có lý thuyết chứng minh.

* **Các lý thuyết kinh định cho hành vi/công nghệ:**
  * **TAM (Technology Acceptance Model):** Tập trung vào *Sự hữu ích cảm nhận* và *Tính dễ sử dụng cảm nhận*. (Khá cũ, nên kết hợp thêm biến mới).
  * **UTAUT2 (Unified Theory of Acceptance and Use of Technology):** Rất mạnh cho TMĐT vì có thêm các biến về *Động lực cảm xúc (Hedonic Motivation)*, *Giá trị giá cả (Price Value)* và *Thói quen*.
  * **Privacy Calculus Theory (Lý thuyết toán tích quyền riêng tư):** Người dùng luôn cân nhắc giữa **Lợi ích nhận được** và **Rủi ro mất thông tin** khi tin tưởng AI.
* **Mẹo tạo tính mới:** Kết hợp 2 lý thuyết (ví dụ: UTAUT2 kết hợp với Privacy Calculus) để giải thích một hiện tượng phức tạp.

---

## GIAI ĐOẠN 4: TRÍCH XUẤT TRANH BIỆN VÀ PHÁT TRIỂN BIẾN (VARIABLES)

Đây là lúc bạn dùng **Elicit.org** và **Scite.ai** để trích xuất dữ liệu, tìm ra các điểm mâu thuẫn học thuật nhằm thiết lập cấu trúc biến cho SEM. Một mô hình SEM tiêu chuẩn cần xác định rõ 4 loại biến sau:

1. **Biến độc lập (Independent Variables - IV):** Các tiền tố tác động (Ví dụ: *Tính nhân cách hóa của AI, Tính minh bạch của thuật toán*).
2. **Biến phụ thuộc (Dependent Variable - DV):** Đích đến cuối cùng của mô hình (Ví dụ: *Niềm tin vững chắc, Ý định tiếp tục sử dụng*).
3. **Biến trung gian (Mediator - MV):** Giải thích *Cơ chế tâm lý* (Tại sao IV lại tác động đến DV).
4. **Biến điều tiết (Moderator - MoV):** Giải thích *Điều kiện biên* (Mối quan hệ IV -> DV đúng khi nào, sai khi nào).

---

## GIAI ĐOẠN 5: VẼ MÔ HÌNH LÝ THUYẾT VÀ PHÁT BIỂU GIẢ THUYẾT (HYPOTHESES)

Từ các biến đã chọn ở Giai đoạn 4, bạn tiến hành nối các mũi tên để tạo thành **Mô hình cấu trúc (Structural Model)** và phát biểu các giả thuyết nghiên cứu ($H_1, H_2, H_3...$).

> **Nguyên tắc phát biểu giả thuyết:** Phải rõ ràng, mang tính đơn hướng (tăng/giảm, tích cực/tiêu cực) và có trích dẫn khoa học hỗ trợ phía sau.

### Ví dụ về một cụm giả thuyết chuẩn chỉnh cho SEM:

* **Tác động trực tiếp:**
  * $H_1$: *Tính minh bạch của thuật toán AI* có tác động tích cực đến *Niềm tin của người dùng*.
* **Tác động trung gian:**
  * $H_2$: *Sự kiểm soát cảm nhận* đóng vai trò trung gian trong mối quan hệ giữa *Tính minh bạch của thuật toán AI* và *Niềm tin của người dùng*.
* **Tác động điều tiết:**
  * $H_3$: *Sự am hiểu về AI (AI Literacy)* của người dùng điều tiết mối quan hệ trực tiếp giữa *Tính minh bạch của thuật toán AI* và *Niềm tin*. (Cụ thể, người có am hiểu cao thì mối quan hệ này càng mạnh).

---

## GIAI ĐOẠN 6: HOÀN THIỆN MÔ HÌNH ĐO LƯỜNG (MEASUREMENT MODEL)

SEM là phương pháp phân tích các biến tiềm ẩn (Latent variables - biến không đo lường trực tiếp được mà phải đo qua các câu hỏi khảo sát). Do đó, bạn cần xây dựng bảng câu hỏi dựa trên các nghiên cứu trước.

* **Quy tắc:** Tuyệt đối không tự nghĩ ra câu hỏi. Hãy dịch và điều chỉnh (adapt) từ các thang đo đã được kiểm định của các tác giả uy tín quốc tế.
* **Thiết kế thang đo:** Mỗi biến tiềm ẩn trong mô hình SEM nên được đo lường bằng ít nhất **3 đến 5 câu hỏi (items)** trên thang đo Likert 5 hoặc 7 điểm.

---

## TỔNG KẾT: CHECKLIST QUY TRÌNH XÂY DỰNG MÔ HÌNH SEM

| Thứ tự | Bước thực hiện | Công cụ hỗ trợ | Sản phẩm đầu ra |
| :--- | :--- | :--- | :--- |
| **Bước 1** | Tìm bài báo nền tảng | Google Scholar, Dimensions | 3-5 bài báo gốc Q1 chất lượng cao. |
| **Bước 2** | Quét sơ đồ hệ sinh thái | ResearchRabbit, Connected Papers | Danh sách 20 bài báo liên quan nhất + Gaps. |
| **Bước 3** | Chọn trục lý thuyết | SciSpace, Sách giáo trình | Khung lý thuyết vững chắc (ví dụ: UTAUT2). |
| **Bước 4** | Lập bảng tìm mâu thuẫn | Elicit.org, Scite.ai | Danh sách các biến Độc lập, Phụ thuộc, Trung gian, Điều tiết. |
| **Bước 5** | Vẽ mô hình & Viết giả thuyết| Claude 3.5 / ChatGPT | Sơ đồ khung nghiên cứu sơ bộ + Hệ thống các $H_x$. |
| **Bước 6** | Thu thập thang đo gốc | Phần Appendices của bài báo | Bảng câu hỏi khảo sát (Measurement Items) hoàn chỉnh. |

Sau khi hoàn thành 6 giai đoạn này, bạn đã có một mô hình lý thuyết "sạch sẽ" và cực kỳ vững chắc để sẵn sàng làm khảo sát sơ bộ (Pilot test) trước khi chạy phần mềm SEM (như AMOS, SmartPLS hoặc R).
