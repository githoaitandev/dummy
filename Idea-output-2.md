# Hackday Ideas 2026 - Batch 2

## 1. AI Scope Creep Sentinel

1. Tên ý tưởng  
AI Scope Creep Sentinel

2. Vấn đề đang tồn tại  
Trong quá trình delivery, scope thường phình ra dần qua comment, chat và các yêu cầu nhỏ phát sinh nhưng không được ghi nhận rõ trong Jira. Điều này làm estimation lệch và team bị quá tải.

3. Người dùng chính  
PM, team lead, BrSE, manager

4. Giải pháp AI là gì  
AI theo dõi Jira comment, Slack thread và cập nhật Confluence để phát hiện dấu hiệu scope creep: yêu cầu mới chưa tạo ticket, thay đổi logic nhưng chưa chỉnh estimate, hoặc “fix tiện thể” vượt khỏi phạm vi ban đầu.

5. Dữ liệu / hệ thống cần tích hợp  
Jira, Slack, Confluence

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Không chỉ tóm tắt thay đổi mà chỉ ra đâu là phần scope đang nở ra ngoài baseline project.

7. MVP demo trong hackday sẽ gồm những gì  
- Chọn một epic hoặc sprint
- AI highlight các đoạn có khả năng là scope creep
- Gợi ý tạo subtask/change request tương ứng

8. Độ khó triển khai  
Medium

9. Tác động kỳ vọng cho tổ chức  
Giúp quản lý scope tốt hơn, bảo vệ timeline và effort của team.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 5
- Demoability: 4
- Technical feasibility: 4
- Innovation: 4

## 2. Decision Leak Detector

1. Tên ý tưởng  
Decision Leak Detector

2. Vấn đề đang tồn tại  
Nhiều quyết định quan trọng được chốt trong Slack hoặc call nhưng không được phản ánh vào Jira/Confluence. Sau vài ngày, team khác không biết phiên bản quyết định nào là đúng.

3. Người dùng chính  
PM, BrSE, developer, QA, manager

4. Giải pháp AI là gì  
AI phát hiện các “decision statement” trong Slack hoặc comment, sau đó kiểm tra xem chúng đã được cập nhật vào nguồn chính thức chưa. Nếu chưa, hệ thống nhắc người phù hợp xác nhận và ghi nhận lại.

5. Dữ liệu / hệ thống cần tích hợp  
Slack, Jira, Confluence

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Không phải meeting summary mà tập trung vào thất thoát quyết định giữa các hệ thống.

7. MVP demo trong hackday sẽ gồm những gì  
- AI phát hiện 3 quyết định quan trọng từ Slack thread mẫu
- So sánh với Jira/Confluence
- Gợi ý nội dung cập nhật chính thức

8. Độ khó triển khai  
Medium

9. Tác động kỳ vọng cho tổ chức  
Giảm misunderstand, giảm tranh cãi “đã chốt hay chưa”, tăng traceability.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 5
- Demoability: 5
- Technical feasibility: 4
- Innovation: 5

## 3. Estimate Drift Explainer

1. Tên ý tưởng  
Estimate Drift Explainer

2. Vấn đề đang tồn tại  
Nhiều ticket hoặc sprint bị trượt estimate nhưng team chỉ biết kết quả cuối mà không rõ lý do gốc: unclear spec, dependency ngoài team, rework, hay complexity bị đánh giá thấp.

3. Người dùng chính  
PM, team lead, manager

4. Giải pháp AI là gì  
AI phân tích lịch sử ticket, comment, status change và trao đổi liên quan để giải thích vì sao estimate bị drift, rồi gom thành pattern lặp lại theo team hoặc project.

5. Dữ liệu / hệ thống cần tích hợp  
Jira, Slack

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Không chỉ dự báo chậm trễ mà còn giải thích nguyên nhân theo ngữ cảnh delivery thực tế.

7. MVP demo trong hackday sẽ gồm những gì  
- Chọn 1 sprint
- AI liệt kê các ticket bị drift mạnh
- Tạo bảng nguyên nhân top 5 và suggestion cải thiện

8. Độ khó triển khai  
Medium

9. Tác động kỳ vọng cho tổ chức  
Hỗ trợ retrospective có chiều sâu hơn và cải thiện estimation qua thời gian.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 4
- Demoability: 4
- Technical feasibility: 4
- Innovation: 4

## 4. AI Dependency Negotiator

1. Tên ý tưởng  
AI Dependency Negotiator

2. Vấn đề đang tồn tại  
Khi một team phụ thuộc team khác, các dependency thường được nêu mơ hồ và theo dõi kém. Chậm trễ xảy ra do hai bên hiểu khác nhau về deliverable và thời điểm cần.

3. Người dùng chính  
PM, team lead, manager, BrSE

4. Giải pháp AI là gì  
AI trích xuất dependency từ ticket/chat, chuẩn hóa thành contract ngắn: bên cung cấp gì, deadline, format đầu ra, điều kiện hoàn tất và risk nếu trễ.

5. Dữ liệu / hệ thống cần tích hợp  
Jira, Slack, Confluence

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Giải quyết coordination giữa các team, không phải bài toán knowledge retrieval chung chung.

7. MVP demo trong hackday sẽ gồm những gì  
- Chọn một dependency thread
- AI tạo dependency contract
- Tạo nhắc việc và risk note cho hai bên

8. Độ khó triển khai  
Medium

9. Tác động kỳ vọng cho tổ chức  
Giảm chậm trễ do dependency mơ hồ và tăng trách nhiệm rõ ràng giữa các team.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 5
- Demoability: 4
- Technical feasibility: 4
- Innovation: 5

## 5. QA Escape Predictor

1. Tên ý tưởng  
QA Escape Predictor

2. Vấn đề đang tồn tại  
Một số bug production lặp lại vì pattern rủi ro đã từng xuất hiện nhưng không được nhận diện kịp từ giai đoạn QA hoặc review.

3. Người dùng chính  
QA, developer, team lead

4. Giải pháp AI là gì  
AI học từ lịch sử defect, bug severity, thay đổi requirement và loại module để cảnh báo ticket nào có nguy cơ “escape” cao ra production và nên được test sâu hơn.

5. Dữ liệu / hệ thống cần tích hợp  
Jira, defect history, test case export, Confluence

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Không sinh test case chung mà ưu tiên risk-based testing dựa trên lịch sử thực tế của tổ chức.

7. MVP demo trong hackday sẽ gồm những gì  
- Nhập 1 batch ticket release
- AI chấm risk score từng ticket
- Gợi ý khu vực cần test sâu và loại lỗi cần chú ý

8. Độ khó triển khai  
Medium

9. Tác động kỳ vọng cho tổ chức  
Giảm bug lọt ra production và tối ưu effort test vào đúng chỗ.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 5
- Demoability: 4
- Technical feasibility: 4
- Innovation: 4

## 6. Proposal Consistency Checker cho BrSE

1. Tên ý tưởng  
Proposal Consistency Checker

2. Vấn đề đang tồn tại  
Tài liệu proposal, estimate, scope và timeline gửi khách hàng có thể bị lệch nhau khi được biên soạn từ nhiều nguồn hoặc nhiều người chỉnh sửa.

3. Người dùng chính  
BrSE, PM, manager, sales support

4. Giải pháp AI là gì  
AI đọc proposal deck, estimate sheet và scope note để phát hiện inconsistency: cùng một feature nhưng effort khác nhau, timeline không khớp, assumption bị thiếu, phạm vi trình bày không đồng nhất.

5. Dữ liệu / hệ thống cần tích hợp  
Google Drive, Confluence

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Tập trung vào pre-sales / proposal quality, là góc ít generic hơn và rất thực dụng với công ty outsource/phát triển phần mềm.

7. MVP demo trong hackday sẽ gồm những gì  
- Upload 2-3 tài liệu proposal mẫu
- AI chỉ ra các điểm mâu thuẫn
- Gợi ý wording sửa để thống nhất tài liệu

8. Độ khó triển khai  
Low

9. Tác động kỳ vọng cho tổ chức  
Giảm sai sót khi gửi proposal và nâng độ tin cậy với khách hàng.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 4
- Demoability: 5
- Technical feasibility: 5
- Innovation: 4

## 7. Internal Policy Exception Miner

1. Tên ý tưởng  
Internal Policy Exception Miner

2. Vấn đề đang tồn tại  
Trong vận hành nội bộ, nhiều ngoại lệ quy trình được chấp nhận qua chat hoặc kinh nghiệm ngầm, nhưng không được cập nhật vào SOP hoặc policy chính thức.

3. Người dùng chính  
PQM, manager, communicator, HR/operation team

4. Giải pháp AI là gì  
AI rà soát Slack, Confluence và các biểu mẫu để tìm các “ngoại lệ lặp lại”, từ đó gợi ý quy trình nào đang không còn phù hợp hoặc cần cập nhật policy.

5. Dữ liệu / hệ thống cần tích hợp  
Slack, Confluence, Google Drive

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Không hỏi đáp policy mà tìm ra chỗ policy đang bị bypass trong thực tế.

7. MVP demo trong hackday sẽ gồm những gì  
- Chạy trên một nhóm quy trình nội bộ
- Phát hiện 3 dạng ngoại lệ lặp nhiều lần
- Gợi ý cập nhật SOP hoặc tạo exception rule rõ ràng

8. Độ khó triển khai  
Medium

9. Tác động kỳ vọng cho tổ chức  
Giúp quy trình nội bộ bớt hình thức và sát thực tế vận hành hơn.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 4
- Demoability: 4
- Technical feasibility: 4
- Innovation: 5

## 8. Real Estate Listing Quality Auditor

1. Tên ý tưởng  
Real Estate Listing Quality Auditor

2. Vấn đề đang tồn tại  
Trong domain bất động sản, dữ liệu listing thường thiếu, không nhất quán hoặc mô tả kém chất lượng, ảnh hưởng đến trải nghiệm người dùng và hiệu quả vận hành nội dung.

3. Người dùng chính  
Operation team, content team, product owner

4. Giải pháp AI là gì  
AI kiểm tra listing mới đăng để phát hiện mô tả thiếu thông tin, ảnh không phù hợp, giá/diện tích bất thường hoặc nội dung có dấu hiệu spam.

5. Dữ liệu / hệ thống cần tích hợp  
Google Drive, CMS export, Jira cho luồng xử lý issue

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Đi thẳng vào bài toán chất lượng dữ liệu của sản phẩm end-user, không phải assistant nội bộ.

7. MVP demo trong hackday sẽ gồm những gì  
- Nhập 10 listing mẫu
- AI chấm điểm chất lượng từng listing
- Tạo queue các listing cần review thủ công

8. Độ khó triển khai  
Medium

9. Tác động kỳ vọng cho tổ chức  
Tăng chất lượng dữ liệu đầu vào và cải thiện trải nghiệm sản phẩm.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 4
- Demoability: 5
- Technical feasibility: 4
- Innovation: 4

## 9. Healthcare Form Error Preventer

1. Tên ý tưởng  
Healthcare Form Error Preventer

2. Vấn đề đang tồn tại  
Trong các luồng healthcare, sai sót nhập liệu hoặc thiếu thông tin ở form có thể gây ảnh hưởng lớn đến downstream processing và trải nghiệm người dùng.

3. Người dùng chính  
Operation team, QA, product owner, support team

4. Giải pháp AI là gì  
AI kiểm tra dữ liệu form theo ngữ cảnh thay vì chỉ validate rule cứng, phát hiện tổ hợp thông tin bất thường, mô tả mâu thuẫn hoặc trường hợp cần xác minh thêm.

5. Dữ liệu / hệ thống cần tích hợp  
Form export, Google Drive, Jira

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Là lớp semantic validation cho dữ liệu nghiệp vụ, có thể dùng cho nhiều domain ngoài healthcare.

7. MVP demo trong hackday sẽ gồm những gì  
- Input tập form mẫu
- AI gắn cờ các record đáng nghi
- Giải thích ngắn gọn vì sao cần review

8. Độ khó triển khai  
Medium

9. Tác động kỳ vọng cho tổ chức  
Giảm lỗi vận hành do dữ liệu đầu vào sai mà rule-based validation chưa bắt được.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 4
- Demoability: 4
- Technical feasibility: 4
- Innovation: 5

## 10. Communicator Content Reuse Planner

1. Tên ý tưởng  
Communicator Content Reuse Planner

2. Vấn đề đang tồn tại  
Team communicator hoặc nội bộ thường mất thời gian tìm lại bài viết, campaign, template cũ có thể tái sử dụng cho truyền thông nội bộ hoặc truyền thông dự án.

3. Người dùng chính  
Communicator, marketing nội bộ, manager

4. Giải pháp AI là gì  
AI phân tích mục tiêu truyền thông mới rồi gợi ý các nội dung, hình thức, template, timeline và tài liệu cũ có thể tái sử dụng hoặc chỉnh nhẹ để triển khai nhanh hơn.

5. Dữ liệu / hệ thống cần tích hợp  
Google Drive, Confluence, Slack

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Không chỉ tìm tài liệu tương tự mà gợi ý reuse plan theo mục tiêu chiến dịch cụ thể.

7. MVP demo trong hackday sẽ gồm những gì  
- Nhập brief chiến dịch nội bộ
- AI đề xuất 3 asset cũ nên reuse
- Tạo outline triển khai ngắn trong 1 tuần

8. Độ khó triển khai  
Low

9. Tác động kỳ vọng cho tổ chức  
Tiết kiệm thời gian làm nội dung và tận dụng tốt tri thức đã có.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 3
- Demoability: 5
- Technical feasibility: 5
- Innovation: 4

## Top 3 ý tưởng tốt nhất

### 1. Decision Leak Detector

Ý tưởng này rất hợp với môi trường làm việc phụ thuộc Slack, Jira, Confluence. Pain point rõ, dễ demo và khác biệt hơn các bài toán summary thông thường.

### 2. AI Scope Creep Sentinel

Bài toán scope creep là nỗi đau kinh điển nhưng hiếm khi được đóng gói thành một công cụ AI cụ thể. Nó có giá trị thật cho delivery và manager.

### 3. AI Dependency Negotiator

Ý tưởng này mạnh vì đánh trúng vấn đề phối hợp liên team, vốn rất phổ biến trong tập đoàn nhiều đơn vị và nhiều project song song.

## Ý tưởng có xác suất thắng hackday cao nhất

### Decision Leak Detector

Lý do:

- Rất dễ đồng cảm vì ai cũng từng gặp cảnh quyết định nằm trong chat nhưng không vào tài liệu chính thức
- Dễ demo end-to-end trên Slack + Jira + Confluence
- Có điểm mới rõ hơn so với chatbot tài liệu hay ticket summarizer
- Có thể mở rộng thành lớp governance tri thức chung cho toàn tổ chức

## Một số biến thể đáng cân nhắc từ các idea mạnh

### Biến thể của AI Handoff Guard

- `QA Gate Guard`: chỉ tập trung vào handoff Dev -> QA
- `BrSE Requirement Guard`: chỉ tập trung vào handoff khách hàng -> nội bộ
- `Release Readiness Guard`: kiểm tra trước khi ticket được đưa vào release

### Biến thể của Decision Leak Detector

- `Approval Leak Detector`: phát hiện các approval đã nói trong chat nhưng chưa được ghi nhận
- `Architecture Decision Tracker`: theo dõi các quyết định kỹ thuật chưa được cập nhật vào tài liệu
- `Client Commitment Tracker`: bắt các cam kết với khách hàng xuất hiện trong chat nhưng chưa vào plan

### Biến thể của AI Scope Creep Sentinel

- `Sprint Drift Detector`: chỉ tập trung vào thay đổi xảy ra trong 1 sprint
- `Estimate Creep Detector`: bám vào effort tăng bất thường
- `Hidden Requirement Finder`: phát hiện yêu cầu ngầm chưa thành ticket
