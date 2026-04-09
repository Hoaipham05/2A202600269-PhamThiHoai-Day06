# Báo Cáo Cá Nhân - Phạm Thị Hoài - 2A202600269
**Dự án:** V-Triage AI - Trợ lý phân tuyến chuyên khoa Vinmec  
**Nhóm:** 11 | **Ngày:** 09/04/2026

---

## 1. Role cụ thể trong nhóm

**Test Designer & SPEC Integrator**

Tôi phụ trách xây dựng bộ test cases cho sản phẩm V-Triage AI và tổng hợp SPEC Final từ các phần do từng thành viên hoàn thành. Vai trò của tôi tập trung vào việc biến các ý tưởng trong spec thành các tình huống kiểm thử cụ thể, sau đó chuẩn hóa nội dung thành một bản SPEC cuối cùng có cấu trúc thống nhất, dễ đọc, dễ demo và dễ bảo vệ.

---

## 2. Phần phụ trách cụ thể (output rõ ràng)

**a) Xây dựng test cases cho 4 luồng chính của hệ thống:**  
Tôi thiết kế bộ test cases bao phủ 4 paths của sản phẩm gồm Happy Path, Uncertain Path, Error Path và Safety/Exit Path. Mỗi test case đều có input triệu chứng, kết quả mong đợi, điều kiện đạt/không đạt và mục tiêu kiểm tra rõ ràng.

**b) Kiểm thử luồng hệ thống ở mức độ người dùng cuối:**  
Tôi trực tiếp chạy thử các tình huống nhập triệu chứng khác nhau để xác nhận hệ thống đi đúng luồng, hiện đúng kiểu phản hồi và không bỏ qua các bước hỏi thêm khi AI chưa đủ tự tin. Phần việc của tôi là nhìn từ góc độ vận hành toàn luồng, không đi sâu vào sửa logic prompt hay sửa code runtime.

**c) Tổng hợp và chỉnh sửa SPEC Final:**  
Sau khi các thành viên hoàn thành từng mục riêng, tôi là người tổng hợp lại thành một file SPEC cuối cùng có văn phong thống nhất, sắp xếp lại tiêu đề, chuẩn hóa cách đặt vấn đề, cách trình bày bảng biểu và liên kết logic giữa các mục. Mục tiêu là biến bản draft thành tài liệu có thể nộp và dùng để thuyết trình.

---

## 3. SPEC phần nào mạnh nhất, yếu nhất?

**Mạnh nhất - User Stories + Eval Metrics:**  
Theo tôi, đây là phần mạnh nhất vì nó tạo cầu nối rất rõ giữa ý tưởng sản phẩm và cách kiểm chứng sản phẩm có hoạt động đúng hay không. 4 paths được viết rõ, dễ chuyển thành test cases, còn Eval Metrics giúp nhóm có tiêu chí cụ thể để đánh giá chất lượng thay vì chỉ cảm tính.

**Yếu nhất - Mini AI Spec (Mục 6):**  
Phần này mới dừng ở mức cấu hình sơ bộ, chưa mô tả sâu về input-output contract, quy tắc fallback và cách xử lý khi JSON trả về thiếu trường hoặc sai định dạng. Nếu làm lại, tôi sẽ bổ sung thêm acceptance criteria kỹ thuật để dev và tester có cùng một chuẩn đối chiếu.

---

## 4. Đóng góp cụ thể khác (test, debug, support)

- **Chuyển hóa user stories thành bộ test có thể chạy được:** Tôi tách mỗi path thành nhiều tình huống cụ thể, gồm cả trường hợp triệu chứng rõ ràng, mơ hồ, thay đổi thông tin giữa chừng và trường hợp cảnh báo khẩn cấp.
- **Kiểm tra tính nhất quán giữa SPEC và prototype:** Khi đối chiếu spec với demo, tôi tập trung xem màn hình và kết quả trả về đã đúng với logic mô tả trong spec chưa, nhất là ở chỗ AI hỏi thêm câu hỏi, cho phép sửa triệu chứng và chuyển sang cảnh báo an toàn.
- **Tổng hợp nội dung cuối để nhóm dễ bảo vệ:** Tôi chỉnh lại câu chữ, loại bỏ phần trùng lặp giữa các mục, cân đối độ dài từng phần và đảm bảo bản SPEC cuối đọc liền mạch hơn bản draft ban đầu.

---

## 5. Một điều học được trong hackathon mà trước đó chưa biết

**Viết test cho sản phẩm AI không chỉ là kiểm tra đúng/sai, mà là kiểm tra hành vi theo mức độ tin cậy.**

Trước đây tôi thường nghĩ test chủ yếu là xem output có đúng đáp án mong đợi hay không. Với bài toán AI triage, điều quan trọng hơn là hệ thống có biết lúc nào cần tự tin đưa ra gợi ý, lúc nào phải hỏi thêm, và lúc nào phải dừng lại để ưu tiên an toàn. Nghĩa là testing cho AI cần gắn với luồng ra quyết định, không thể chỉ test theo kiểu input-output cố định như phần mềm thông thường.

---

## 6. Nếu làm lại, đổi gì?

**Tôi sẽ lập bộ test cases song song ngay từ lúc viết draft SPEC**, thay vì chờ đến khi nội dung gần xong mới bắt đầu đối chiếu. Lý do là khi test cases được viết sớm, nhóm sẽ nhìn ra ngay chỗ nào user story còn mơ hồ, metric chưa đo được, hoặc acceptance criteria chưa đủ cụ thể.

Cụ thể hơn: tôi sẽ tạo sẵn một bảng gồm `ID test`, `input`, `expected behavior`, `path`, `mức độ ưu tiên` ngay trong buổi làm spec đầu tiên. Các mục trong SPEC sau đó sẽ được viết theo hướng có thể kiểm thử, giúp giảm việc sửa câu chữ và chỉnh logic ở cuối giờ.

---

## 7. AI giúp gì và AI sai/mislead ở đâu?

**AI giúp:**
- AI hỗ trợ viết nháp nhanh các tình huống test ban đầu từ 4 user paths, giúp tôi mở rộng bộ case nhanh hơn so với việc tự nghĩ thủ công từng trường hợp.
- AI giúp rút gọn và diễn đạt lại nội dung SPEC theo văn phong ngắn gọn, để tổng hợp bản cuối nhanh hơn.

**AI sai/mislead:**
- AI có xu hướng đề xuất test case quá "đẹp", nghĩa là input rõ ràng và kết quả quá lý tưởng, trong khi thực tế người dùng nhập triệu chứng rất ngắn, thiếu ý và nhiều cách nói mơ hồ. Nếu tin hoàn toàn vào AI, bộ test sẽ thiếu edge cases.
- AI cũng dễ hợp nhất nội dung theo cách nghe hợp lý bề ngoài, nhưng nếu không đối chiếu kỹ thì dễ làm mất một số chi tiết quan trọng giữa các phần của SPEC. Vì vậy, AI phù hợp để hỗ trợ tổng hợp, nhưng vẫn cần người kiểm tra tính logic cuối cùng.
