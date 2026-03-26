# Hackday Ideas 2026 - Batch 3

Batch này thay thế hoàn toàn batch 3 cũ. Hướng đi mới là scope nhỏ hơn, demo rõ hơn, ít nặng về business hơn và phù hợp hơn với prototype hackday.

## 1. Comment-to-Ticket Converter

1. Tên ý tưởng  
Comment-to-Ticket Converter

2. Vấn đề đang tồn tại  
Nhiều issue, request nhỏ hoặc bug thật sự bị chôn trong comment hoặc chat nhưng không được tạo ticket đúng lúc.

3. Người dùng chính  
PM, team lead, developer

4. Giải pháp AI là gì  
AI đọc comment hoặc chat, phát hiện đoạn nào thực chất là bug/request/action item, rồi chuyển thành draft ticket rõ ràng.

5. Dữ liệu / hệ thống cần tích hợp  
Slack hoặc Jira comment

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Không chỉ summary, mà biến trao đổi rời rạc thành artifact có thể xử lý tiếp.

7. MVP demo trong hackday sẽ gồm những gì  
- Input một thread hoặc comment
- AI đề xuất 2-3 ticket draft
- Cho phép chọn ticket nào cần tạo

8. Độ khó triển khai  
Low

9. Tác động kỳ vọng cho tổ chức  
Giảm sót việc và giảm tình trạng “nói rồi để đó”.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 4
- Demoability: 5
- Technical feasibility: 5
- Innovation: 4

## 2. Acceptance Criteria Clarifier

1. Tên ý tưởng  
Acceptance Criteria Clarifier

2. Vấn đề đang tồn tại  
Nhiều ticket có mô tả đủ để hiểu sơ, nhưng acceptance criteria lại mơ hồ khiến dev và QA hiểu khác nhau.

3. Người dùng chính  
PM, BA, QA

4. Giải pháp AI là gì  
AI đọc mô tả ticket và chỉ ra acceptance criteria còn thiếu, mơ hồ hoặc chưa testable, sau đó gợi ý viết lại theo format rõ hơn.

5. Dữ liệu / hệ thống cần tích hợp  
Jira hoặc file ticket mẫu

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Tập trung vào một lỗi rất cụ thể trong delivery: ticket có vẻ đủ nhưng chưa đủ để build/test.

7. MVP demo trong hackday sẽ gồm những gì  
- Input 1 ticket
- AI highlight phần mơ hồ
- Sinh acceptance criteria bản rõ hơn

8. Độ khó triển khai  
Low

9. Tác động kỳ vọng cho tổ chức  
Giảm hiểu sai requirement và giảm rework giữa PM, dev, QA.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 4
- Demoability: 5
- Technical feasibility: 5
- Innovation: 4

## 3. Test Case Gap Finder

1. Tên ý tưởng  
Test Case Gap Finder

2. Vấn đề đang tồn tại  
Khi có spec hoặc ticket thay đổi, QA khó biết test case hiện tại đang thiếu ở đâu.

3. Người dùng chính  
QA

4. Giải pháp AI là gì  
AI so sánh requirement/ticket với bộ test case hiện có để chỉ ra các vùng chưa được cover hoặc cover chưa đủ sâu.

5. Dữ liệu / hệ thống cần tích hợp  
Ticket/spec và file test case

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Không sinh test case từ đầu một cách chung chung, mà tìm đúng chỗ đang thiếu.

7. MVP demo trong hackday sẽ gồm những gì  
- Input 1 spec + 1 bộ test case mẫu
- AI chỉ ra gap
- Gợi ý 3-5 test case bổ sung

8. Độ khó triển khai  
Medium

9. Tác động kỳ vọng cho tổ chức  
Tăng chất lượng test với effort nhỏ.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 4
- Demoability: 4
- Technical feasibility: 4
- Innovation: 4

## 4. Duplicate SOP Detector

1. Tên ý tưởng  
Duplicate SOP Detector

2. Vấn đề đang tồn tại  
Nhiều SOP hoặc guideline nội bộ bị trùng ý, lệch version hoặc mô tả cùng một quy trình theo nhiều cách khác nhau.

3. Người dùng chính  
PQM, communicator, manager

4. Giải pháp AI là gì  
AI so sánh các SOP để phát hiện tài liệu trùng, gần trùng hoặc mâu thuẫn, rồi gợi ý tài liệu nào nên merge hoặc giữ làm nguồn chuẩn.

5. Dữ liệu / hệ thống cần tích hợp  
Confluence hoặc thư mục tài liệu nội bộ

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Không phải hỏi đáp tài liệu mà giúp dọn “rác tri thức” rất cụ thể.

7. MVP demo trong hackday sẽ gồm những gì  
- Chọn 5-10 tài liệu mẫu
- AI nhóm tài liệu trùng/gần trùng
- Gợi ý tài liệu nguồn nên giữ

8. Độ khó triển khai  
Low

9. Tác động kỳ vọng cho tổ chức  
Giảm confusion khi tra cứu quy trình nội bộ.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 3
- Demoability: 5
- Technical feasibility: 5
- Innovation: 4

## 5. Bug Reproduction Note Writer

1. Tên ý tưởng  
Bug Reproduction Note Writer

2. Vấn đề đang tồn tại  
Bug report thường thiếu bước tái hiện rõ ràng, thiếu expected/actual result hoặc thiếu điều kiện môi trường.

3. Người dùng chính  
QA, support team

4. Giải pháp AI là gì  
AI đọc mô tả bug thô và biến nó thành bug note chuẩn hơn: steps to reproduce, expected result, actual result, condition, severity guess.

5. Dữ liệu / hệ thống cần tích hợp  
Bug report text hoặc ticket input

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Tập trung vào chất lượng bug report đầu vào, là điểm rất thực tế và dễ demo.

7. MVP demo trong hackday sẽ gồm những gì  
- Input bug report thô
- AI viết lại bản chuẩn hơn
- Highlight chỗ còn thiếu cần người nhập bổ sung

8. Độ khó triển khai  
Low

9. Tác động kỳ vọng cho tổ chức  
Giúp dev hiểu bug nhanh hơn và giảm vòng hỏi lại.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 4
- Demoability: 5
- Technical feasibility: 5
- Innovation: 3

## 6. Screenshot-to-Test Hint

1. Tên ý tưởng  
Screenshot-to-Test Hint

2. Vấn đề đang tồn tại  
QA hoặc dev đôi khi chỉ có screenshot lỗi hoặc UI bất thường nhưng chưa biết nên kiểm tra luồng nào tiếp theo.

3. Người dùng chính  
QA, developer

4. Giải pháp AI là gì  
AI nhìn screenshot, nhận diện màn hình và các dấu hiệu bất thường, rồi gợi ý các khu vực cần test tiếp hoặc loại lỗi có thể liên quan.

5. Dữ liệu / hệ thống cần tích hợp  
Screenshot và mô tả ngắn

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Input rất trực quan, demo nhanh, dễ gây ấn tượng trong hackday.

7. MVP demo trong hackday sẽ gồm những gì  
- Upload screenshot lỗi
- AI mô tả vấn đề nhìn thấy
- Gợi ý hướng test/debug tiếp theo

8. Độ khó triển khai  
Medium

9. Tác động kỳ vọng cho tổ chức  
Hỗ trợ điều tra issue nhanh hơn ở bước đầu.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 3
- Demoability: 5
- Technical feasibility: 4
- Innovation: 5

## 7. Requirement Question Generator

1. Tên ý tưởng  
Requirement Question Generator

2. Vấn đề đang tồn tại  
Khi nhận requirement mới, team thường chưa biết nên hỏi lại những gì để làm rõ ngay từ đầu.

3. Người dùng chính  
Developer, QA, BrSE, PM

4. Giải pháp AI là gì  
AI đọc requirement và sinh ra danh sách câu hỏi làm rõ theo nhóm: business rule, edge case, validation, exception flow, dependency.

5. Dữ liệu / hệ thống cần tích hợp  
Spec, ticket hoặc tài liệu requirement

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Không trả lời requirement, mà giúp team đặt câu hỏi tốt hơn trước khi làm.

7. MVP demo trong hackday sẽ gồm những gì  
- Input 1 requirement
- AI sinh bộ câu hỏi clarify
- Nhóm câu hỏi theo mức độ ưu tiên

8. Độ khó triển khai  
Low

9. Tác động kỳ vọng cho tổ chức  
Tăng chất lượng kickoff và giảm hiểu sai từ sớm.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 4
- Demoability: 5
- Technical feasibility: 5
- Innovation: 4

## 8. Change Log Humanizer

1. Tên ý tưởng  
Change Log Humanizer

2. Vấn đề đang tồn tại  
Nhiều thay đổi kỹ thuật được ghi trong commit hoặc changelog nhưng người không kỹ thuật khó hiểu tác động thật sự là gì.

3. Người dùng chính  
PM, QA, manager

4. Giải pháp AI là gì  
AI đọc commit message hoặc changelog kỹ thuật rồi viết lại theo ngôn ngữ dễ hiểu: thay đổi gì, ảnh hưởng màn nào, cần retest gì.

5. Dữ liệu / hệ thống cần tích hợp  
Git log, changelog hoặc release note thô

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Biến technical change thành operational insight ngắn gọn, dễ dùng ngay.

7. MVP demo trong hackday sẽ gồm những gì  
- Input commit log hoặc changelog
- AI viết lại bản dễ hiểu
- Gợi ý phần cần QA chú ý

8. Độ khó triển khai  
Low

9. Tác động kỳ vọng cho tổ chức  
Giúp giao tiếp giữa technical và non-technical mượt hơn.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 4
- Demoability: 5
- Technical feasibility: 5
- Innovation: 4

## 9. Form Field Confusion Finder

1. Tên ý tưởng  
Form Field Confusion Finder

2. Vấn đề đang tồn tại  
Nhiều form nội bộ hoặc end-user có field label khó hiểu, khiến người dùng nhập sai hoặc bỏ qua.

3. Người dùng chính  
Designer, QA, product owner

4. Giải pháp AI là gì  
AI đọc label, helper text, validation message và sample input để dự đoán field nào dễ gây hiểu nhầm, rồi gợi ý wording rõ hơn.

5. Dữ liệu / hệ thống cần tích hợp  
Form spec, screenshot hoặc export nội dung UI

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Rất nhỏ gọn, tập trung đúng một micro pain point nhưng có giá trị thực tế.

7. MVP demo trong hackday sẽ gồm những gì  
- Input nội dung form
- AI chấm mức độ dễ hiểu từng field
- Gợi ý wording thay thế

8. Độ khó triển khai  
Low

9. Tác động kỳ vọng cho tổ chức  
Cải thiện chất lượng form nhanh mà không cần nghiên cứu dài.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 3
- Demoability: 5
- Technical feasibility: 5
- Innovation: 4

## 10. Meeting Action Leak Checker

1. Tên ý tưởng  
Meeting Action Leak Checker

2. Vấn đề đang tồn tại  
Sau họp, action item thường bị quên hoặc không ai rõ owner và deadline.

3. Người dùng chính  
PM, team lead, manager

4. Giải pháp AI là gì  
AI đọc note cuộc họp hoặc transcript ngắn, trích xuất action item, owner, deadline, rồi đánh dấu action nào còn mơ hồ hoặc thiếu người chịu trách nhiệm.

5. Dữ liệu / hệ thống cần tích hợp  
Meeting note hoặc transcript

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Không chỉ summary cuộc họp, mà tập trung vào phần “rò rỉ hành động” sau cuộc họp.

7. MVP demo trong hackday sẽ gồm những gì  
- Input note cuộc họp
- AI trích xuất action list
- Highlight action item thiếu owner hoặc deadline

8. Độ khó triển khai  
Low

9. Tác động kỳ vọng cho tổ chức  
Giảm việc bị quên sau họp và tăng trách nhiệm rõ ràng.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 4
- Demoability: 5
- Technical feasibility: 5
- Innovation: 3

## Top 3 ý tưởng tốt nhất

### 1. Acceptance Criteria Clarifier

Ý tưởng này rất gọn, pain point quá rõ, gần như team delivery nào cũng từng gặp. Demo cũng rất nhanh và thuyết phục.

### 2. Comment-to-Ticket Converter

Idea nhỏ nhưng thực dụng, rất dễ hiểu và rất hackday-friendly vì before/after rõ ràng.

### 3. Requirement Question Generator

Ý tưởng này hay ở chỗ nó hỗ trợ team suy nghĩ tốt hơn ngay từ đầu, scope vừa phải và dễ làm bản prototype đẹp.

## Ý tưởng có xác suất thắng hackday cao nhất

### Acceptance Criteria Clarifier

Lý do:

- Scope nhỏ, rất dễ làm prototype tốt
- Giá trị thực tế rõ ngay với PM, dev, QA
- Không generic kiểu chatbot hay summarizer
- Demo flow cực rõ: nhập ticket mơ hồ -> AI highlight vấn đề -> AI viết lại acceptance criteria tốt hơn

## Một số biến thể đáng cân nhắc

### Biến thể của Acceptance Criteria Clarifier

- `Definition of Done Checker`: kiểm tra ticket đã đủ điều kiện để bắt đầu làm chưa
- `Testability Checker`: chỉ tập trung vào việc acceptance criteria đã testable chưa
- `Edge Case Prompter`: chỉ tập trung vào phần edge case bị thiếu

### Biến thể của Comment-to-Ticket Converter

- `Slack Action Extractor`: chỉ tạo action item từ chat
- `Feedback-to-Bug Draft`: chuyển phản hồi người dùng thành bug draft
- `Issue-to-Subtask Splitter`: tách yêu cầu dài thành subtask draft

### Biến thể của Requirement Question Generator

- `Kickoff Question Pack`: sinh bộ câu hỏi cho buổi kickoff
- `QA Clarification Pack`: sinh câu hỏi theo góc nhìn QA
- `BrSE Follow-up Generator`: sinh câu hỏi follow-up với khách hàng
