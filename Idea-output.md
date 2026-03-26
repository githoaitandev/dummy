# Hackday Ideas 2026

## 1. Jira Risk Radar cho PM và Team Lead

1. Tên ý tưởng  
Jira Risk Radar

2. Vấn đề đang tồn tại  
PM và team lead thường chỉ thấy project có vấn đề khi ticket bị trễ, dependency nghẽn hoặc sprint burndown xấu đi khá rõ. Việc phát hiện sớm risk vẫn đang phụ thuộc nhiều vào kinh nghiệm cá nhân.

3. Người dùng chính  
PM, team lead, manager

4. Giải pháp AI là gì  
AI đọc tín hiệu từ Jira, Slack và lịch sử sprint để phát hiện sớm các pattern như ticket bị block dây chuyền, task mở lâu nhưng ít cập nhật, assignee quá tải, hoặc requirement thay đổi bất thường. Hệ thống tạo cảnh báo kèm lý do và gợi ý hành động.

5. Dữ liệu / hệ thống cần tích hợp  
Jira, Slack, Confluence

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Không chỉ tóm tắt ticket mà tập trung vào early warning cho vận hành dự án, có reasoning dựa trên nhiều tín hiệu liên phòng ban.

7. MVP demo trong hackday sẽ gồm những gì  
- Dashboard liệt kê top risk theo sprint
- Cảnh báo tự động lên Slack cho project mẫu
- Giải thích ngắn vì sao một epic hoặc assignee bị đánh dấu risk

8. Độ khó triển khai  
Medium

9. Tác động kỳ vọng cho tổ chức  
Giảm phát hiện muộn, giúp PM xử lý issue sớm hơn và quản trị delivery tốt hơn.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 5
- Demoability: 4
- Technical feasibility: 4
- Innovation: 4

## 2. Confluence Drift Detector cho Requirement và SOP

1. Tên ý tưởng  
Confluence Drift Detector

2. Vấn đề đang tồn tại  
Tài liệu trên Confluence dễ bị lệch so với thực tế triển khai trong Jira hoặc trao đổi trên Slack. Team mới vào hoặc team phụ thuộc rất khó biết tài liệu nào còn đúng.

3. Người dùng chính  
BA, PM, developer, QA, BrSE

4. Giải pháp AI là gì  
AI so sánh nội dung requirement/SOP với ticket Jira gần đây và các quyết định quan trọng trên Slack để phát hiện đoạn nào có khả năng outdated, thiếu bước, hoặc mâu thuẫn.

5. Dữ liệu / hệ thống cần tích hợp  
Confluence, Jira, Slack

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Không phải hỏi đáp tài liệu, mà là kiểm tra độ lệch giữa tài liệu và vận hành thực tế.

7. MVP demo trong hackday sẽ gồm những gì  
- Chọn một trang Confluence
- AI highlight các đoạn nghi vấn bị outdated
- Gợi ý bản cập nhật ngắn và link tới evidence từ Jira/Slack

8. Độ khó triển khai  
Medium

9. Tác động kỳ vọng cho tổ chức  
Giảm tài liệu lỗi thời, hỗ trợ onboarding và giảm misunderstand giữa các team.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 5
- Demoability: 5
- Technical feasibility: 4
- Innovation: 4

## 3. Spec-to-Test Impact Mapper

1. Tên ý tưởng  
Spec-to-Test Impact Mapper

2. Vấn đề đang tồn tại  
Khi requirement thay đổi, QA và developer mất thời gian xác định test case nào bị ảnh hưởng, chỗ nào cần retest, chỗ nào có nguy cơ sót coverage.

3. Người dùng chính  
QA, developer, PM

4. Giải pháp AI là gì  
AI đọc thay đổi requirement hoặc ticket và map sang test case, module, luồng nghiệp vụ bị ảnh hưởng. Hệ thống đề xuất phạm vi retest ưu tiên thay vì tạo test summary chung chung.

5. Dữ liệu / hệ thống cần tích hợp  
Confluence, Jira, thư mục test case trên Google Drive hoặc test management export

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Tập trung vào impact analysis có thể hành động ngay, không chỉ sinh test case chung chung.

7. MVP demo trong hackday sẽ gồm những gì  
- Nhập một requirement change
- AI trả ra danh sách test case bị ảnh hưởng
- Gợi ý mức độ ưu tiên retest và các vùng có nguy cơ thiếu coverage

8. Độ khó triển khai  
Medium

9. Tác động kỳ vọng cho tổ chức  
Rút ngắn thời gian đánh giá ảnh hưởng, giảm sót test khi change request đến sát deadline.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 4
- Demoability: 4
- Technical feasibility: 4
- Innovation: 4

## 4. AI Handoff Guard cho BrSE và Delivery Team

1. Tên ý tưởng  
AI Handoff Guard

2. Vấn đề đang tồn tại  
Nhiều project bị mất thông tin trong quá trình handoff giữa khách hàng, BrSE, PM, dev và QA. Thông tin quan trọng thường nằm rải rác ở chat, ticket và tài liệu.

3. Người dùng chính  
BrSE, PM, developer, QA

4. Giải pháp AI là gì  
AI theo dõi từng handoff event như đổi assignee, chuyển trạng thái, hoặc chốt requirement, rồi kiểm tra xem thông tin cần thiết đã đủ chưa: acceptance criteria, dependency, file thiết kế, link tài liệu, open question.

5. Dữ liệu / hệ thống cần tích hợp  
Jira, Slack, Confluence, Google Drive

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Không làm assistant chung, mà đóng vai quality gate cho handoff liên vai trò.

7. MVP demo trong hackday sẽ gồm những gì  
- Bot check trước khi ticket được chuyển trạng thái
- Danh sách thiếu sót trong handoff
- Nút tạo checklist hoàn chỉnh từ context hiện có

8. Độ khó triển khai  
Medium

9. Tác động kỳ vọng cho tổ chức  
Giảm rework do thiếu thông tin, đặc biệt ở môi trường nhiều vai trò trung gian.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 5
- Demoability: 5
- Technical feasibility: 4
- Innovation: 5

## 5. AI Reviewer cho SOP Nội Bộ

1. Tên ý tưởng  
SOP Reviewer

2. Vấn đề đang tồn tại  
Quy trình nội bộ thường dài, khó đọc và có thể thiếu bước kiểm soát, bước phê duyệt hoặc trách nhiệm rõ ràng. Việc review SOP hiện tại khá thủ công.

3. Người dùng chính  
PQM, manager, communicator, PM

4. Giải pháp AI là gì  
AI đọc SOP và đánh giá theo checklist chất lượng quy trình: bước nào mơ hồ, thiếu owner, thiếu input/output, dễ tạo bottleneck hoặc khó audit.

5. Dữ liệu / hệ thống cần tích hợp  
Confluence, Google Drive

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Tập trung vào process quality chứ không phải knowledge retrieval.

7. MVP demo trong hackday sẽ gồm những gì  
- Upload hoặc chọn 1 SOP
- AI trả ra điểm chất lượng quy trình
- Gợi ý cách viết lại rõ hơn theo format chuẩn

8. Độ khó triển khai  
Low

9. Tác động kỳ vọng cho tổ chức  
Nâng chất lượng quy trình nội bộ và tiết kiệm thời gian review tài liệu.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 4
- Demoability: 5
- Technical feasibility: 5
- Innovation: 3

## 6. Cross-Project Reuse Hunter

1. Tên ý tưởng  
Cross-Project Reuse Hunter

2. Vấn đề đang tồn tại  
Trong tập đoàn có nhiều team làm các bài toán tương tự nhưng ít tận dụng lại component, tài liệu, proposal hay solution pattern đã có.

3. Người dùng chính  
Developer, architect, PM, manager

4. Giải pháp AI là gì  
AI phân tích ticket, tài liệu và mô tả dự án để tìm các asset nội bộ có thể reuse: module tương tự, tài liệu solution cũ, checklist triển khai, template estimation.

5. Dữ liệu / hệ thống cần tích hợp  
Confluence, Google Drive, Jira

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Không chỉ search tài liệu, mà gợi ý reuse theo ngữ cảnh công việc cụ thể đang làm.

7. MVP demo trong hackday sẽ gồm những gì  
- Nhập mô tả một project hoặc epic
- AI gợi ý 3-5 tài sản nội bộ nên tái sử dụng
- Hiển thị vì sao chúng liên quan

8. Độ khó triển khai  
Medium

9. Tác động kỳ vọng cho tổ chức  
Giảm làm lại từ đầu, tăng hiệu quả chia sẻ tri thức giữa công ty con và các team.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 5
- Demoability: 4
- Technical feasibility: 4
- Innovation: 4

## 7. Delivery Narrative Generator cho Manager

1. Tên ý tưởng  
Delivery Narrative Generator

2. Vấn đề đang tồn tại  
Manager thường phải ghép thủ công nhiều nguồn để hiểu câu chuyện thực sự của một dự án: đang tốt ở đâu, nghẽn ở đâu, cần hỗ trợ gì. Các dashboard số liệu chưa đủ ngữ cảnh.

3. Người dùng chính  
Manager, PM, director

4. Giải pháp AI là gì  
AI tạo narrative ngắn theo tuần cho từng project: tiến triển, risk, thay đổi chính, dependencies, điểm cần escalation. Narrative dựa trên dữ liệu thật thay vì summary chung.

5. Dữ liệu / hệ thống cần tích hợp  
Jira, Slack, Confluence

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Tập trung vào management insight có cấu trúc quyết định, không phải meeting summary đơn thuần.

7. MVP demo trong hackday sẽ gồm những gì  
- Chọn project
- Sinh weekly narrative theo mẫu chuẩn
- Highlight 3 điểm cần manager can thiệp

8. Độ khó triển khai  
Low

9. Tác động kỳ vọng cho tổ chức  
Giúp quản lý nắm tình hình nhanh và chất lượng hơn khi điều hành nhiều dự án cùng lúc.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 4
- Demoability: 5
- Technical feasibility: 5
- Innovation: 3

## 8. Customer Complaint Pattern Miner cho Domain End-user

1. Tên ý tưởng  
Complaint Pattern Miner

2. Vấn đề đang tồn tại  
Các sản phẩm end-user như shopping, bất động sản, healthcare thường có feedback phân tán ở nhiều nguồn và khó chuyển thành backlog hành động rõ ràng.

3. Người dùng chính  
PM, CS team, product owner, QA

4. Giải pháp AI là gì  
AI gom nhóm complaint theo pattern nghiệp vụ, phát hiện pain point lặp lại, ước lượng mức độ ảnh hưởng, rồi đề xuất ticket backlog có mô tả rõ ràng hơn.

5. Dữ liệu / hệ thống cần tích hợp  
Google Drive, Slack, ticket support export, Jira

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Không chỉ sentiment analysis mà biến phản hồi rời rạc thành candidate backlog có thể ưu tiên.

7. MVP demo trong hackday sẽ gồm những gì  
- Input một tập phản hồi mẫu
- Gom nhóm thành 3-5 vấn đề nổi bật
- Sinh đề xuất ticket Jira với impact và evidence

8. Độ khó triển khai  
Medium

9. Tác động kỳ vọng cho tổ chức  
Giúp nhóm sản phẩm phản ứng nhanh hơn với pain point thật của người dùng cuối.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 5
- Demoability: 4
- Technical feasibility: 4
- Innovation: 4

## 9. AI Onboarding Quest cho Nhân sự Mới

1. Tên ý tưởng  
AI Onboarding Quest

2. Vấn đề đang tồn tại  
Người mới vào thường bị ngợp vì nhiều tool, quy trình, tài liệu và không biết nên học gì trước. Việc onboarding thiếu cá nhân hóa theo vai trò.

3. Người dùng chính  
Developer, QA, designer, BrSE, communicator mới onboard

4. Giải pháp AI là gì  
AI tạo hành trình onboarding theo role, project và level. Hệ thống đưa ra nhiệm vụ theo ngày, kiểm tra đã hiểu tài liệu nào, và gợi ý người hoặc tài liệu cần đọc tiếp.

5. Dữ liệu / hệ thống cần tích hợp  
Confluence, Google Drive, Slack

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Không chỉ làm chatbot hỏi đáp mà xây thành learning flow có milestone cụ thể.

7. MVP demo trong hackday sẽ gồm những gì  
- Chọn role người mới
- Sinh onboarding plan 7 ngày
- Theo dõi tiến độ và checkpoint kiến thức cơ bản

8. Độ khó triển khai  
Low

9. Tác động kỳ vọng cho tổ chức  
Rút ngắn thời gian hòa nhập và giảm gánh nặng kèm cặp thủ công cho team lead.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 4
- Demoability: 5
- Technical feasibility: 5
- Innovation: 3

## 10. IT Ops Incident Playbook Composer

1. Tên ý tưởng  
IT Ops Incident Playbook Composer

2. Vấn đề đang tồn tại  
Khi xảy ra incident, team IT operation phải ghép nhanh log mô tả, lịch sử xử lý cũ, owner liên quan và runbook. Thời gian phản ứng bị kéo dài nếu tri thức nằm rời rạc.

3. Người dùng chính  
IT operation, SRE, support engineer, manager

4. Giải pháp AI là gì  
AI nhận một mô tả incident hoặc alert, rồi đề xuất playbook xử lý ban đầu: bước kiểm tra, người cần ping, tài liệu cần mở, incident tương tự trước đây và checklist postmortem.

5. Dữ liệu / hệ thống cần tích hợp  
Slack, Confluence, Google Drive, ticket incident export

6. Điểm khác biệt so với các ý tưởng AI thông thường  
Không chỉ tóm tắt incident mà tạo luồng phản ứng nhanh có thể thực thi, phù hợp môi trường vận hành nội bộ.

7. MVP demo trong hackday sẽ gồm những gì  
- Nhập một incident mẫu
- AI sinh playbook phản ứng 15 phút đầu
- Link các tài liệu/runbook liên quan

8. Độ khó triển khai  
Medium

9. Tác động kỳ vọng cho tổ chức  
Tăng tốc phản ứng sự cố và chuẩn hóa cách xử lý giữa các ca trực hoặc team khác nhau.

10. Điểm số theo 4 tiêu chí (1-5)  
- Business impact: 5
- Demoability: 5
- Technical feasibility: 4
- Innovation: 4

## Top 3 ý tưởng tốt nhất

### 1. AI Handoff Guard

Phù hợp vì bối cảnh công ty có nhiều vai trò như BrSE, PM, dev, QA và thông tin rất dễ rơi rụng khi chuyển giao. Đây là pain point thật, dễ giải thích với ban giám khảo và demo cũng rất trực quan.

### 2. Confluence Drift Detector

Phù hợp vì công ty đã có Confluence, Jira, Slack nên tận dụng được integration sẵn có. Đây là bài toán thực tế, ít generic hơn chatbot nội bộ và có thể mở rộng thành sản phẩm dùng chung trong tập đoàn.

### 3. Jira Risk Radar

Phù hợp vì gần như team delivery nào cũng có nhu cầu nhìn thấy risk sớm. Ý tưởng này tạo giá trị rõ cho quản trị dự án và có thể scale lên dashboard cho manager hoặc PMO.

## Ý tưởng có xác suất thắng hackday cao nhất

### AI Handoff Guard

Lý do:

- Pain point rất thực tế và dễ được nhiều vai trò trong công ty đồng cảm
- Có tính AI rõ ràng nhưng không bị generic kiểu chatbot
- Demo flow dễ làm: tạo ticket, thiếu thông tin, AI phát hiện lỗ hổng, gợi ý bổ sung, sau đó handoff thành công
- Có tiềm năng phát triển tiếp thành một lớp quality gate chung cho nhiều quy trình nội bộ

Nếu muốn tăng khả năng thắng hơn nữa, nên demo trên một flow rất cụ thể như: khách hàng đổi requirement -> BrSE cập nhật chưa đủ -> ticket chuyển QA bị thiếu acceptance criteria -> AI chặn và chỉ rõ phần còn thiếu.
