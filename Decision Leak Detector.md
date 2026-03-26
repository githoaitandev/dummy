# Decision Leak Detector

## 1. Ý tưởng này giải quyết vấn đề gì

Trong môi trường làm việc dùng nhiều Slack, Jira và Confluence, rất nhiều quyết định quan trọng được chốt trong chat hoặc call nhưng không được cập nhật lại vào nguồn chính thức.

Ví dụ:
- PM chốt trên Slack là deadline dời 3 ngày nhưng Jira vẫn giữ mốc cũ
- Dev lead xác nhận đổi API contract trong chat nhưng Confluence chưa sửa
- QA được báo bỏ test case edge case A nhưng ticket không có note
- BrSE chốt với khách hàng một assumption mới nhưng team nội bộ không thấy ở spec

Hệ quả:
- Team khác đọc nhầm phiên bản thông tin
- Mất thời gian hỏi lại “đã chốt chưa?”
- Dễ phát sinh bug, rework, lệch scope hoặc lệch kỳ vọng
- Khó audit lại vì không biết quyết định chính thức nằm ở đâu

`Decision Leak Detector` là công cụ AI để phát hiện các quyết định đã được nêu ra ở nơi “tạm thời” như Slack nhưng chưa được ghi nhận ở nơi “chính thức” như Jira hoặc Confluence.

## 2. AI thực sự làm gì

AI không làm chatbot chung chung. Nó làm 4 việc rõ ràng:

### 2.1. Phát hiện câu mang tính quyết định

AI rà soát Slack thread, Jira comment hoặc note cuộc họp để nhận diện các câu có tính quyết định, ví dụ:
- “Chốt làm theo flow B”
- “Scope phase này không bao gồm export CSV”
- “QA chỉ cần test happy path cho release này”
- “API response sẽ đổi từ object sang array”
- “Deadline move sang thứ Sáu”

### 2.2. Chuẩn hóa quyết định thành cấu trúc rõ ràng

Từ câu tự nhiên, AI biến thành bản ghi chuẩn:
- loại quyết định: scope / timeline / technical / process / QA / business rule
- nội dung quyết định
- ai là người đưa ra
- ảnh hưởng đến artifact nào
- mức độ cần cập nhật chính thức

### 2.3. Kiểm tra xem quyết định đã được phản ánh vào nguồn chính thức chưa

AI so sánh quyết định vừa phát hiện với:
- Jira issue / epic / comment
- Confluence spec / requirement page / ADR / SOP

Nếu chưa có, hoặc có nhưng mâu thuẫn, AI đánh dấu là `decision leak`.

### 2.4. Gợi ý cách vá “leak”

AI đề xuất hành động cụ thể:
- cập nhật field nào trong Jira
- thêm đoạn nào vào Confluence
- tạo comment summary chính thức
- gắn nhắc việc cho owner phù hợp

## 3. Input là gì

Input cho hệ thống có thể đến từ các nguồn sau:

### 3.1. Từ Slack
- Một channel project
- Một thread cụ thể
- Một đoạn chat được người dùng chọn
- Slash command như `/decision-check PROJ-123`

### 3.2. Từ Jira
- Ticket description
- Comment
- Status change
- Assignee change
- Epic / story / subtask liên quan

### 3.3. Từ Confluence
- Requirement page
- Design note
- SOP
- ADR hoặc decision log page

### 3.4. Metadata bổ sung
- Link giữa Slack thread và ticket Jira
- Link từ Jira sang Confluence
- Danh sách owner hoặc nhóm chịu trách nhiệm cập nhật

## 4. Output là gì

Output cần ngắn, rõ, hành động được ngay.

Ví dụ output:

```text
Decision leak detected: 2 items

1. Timeline decision
- Found in: Slack thread #project-alpha
- Detected statement: "Deadline dời sang Friday vì chờ API từ team B"
- Official source mismatch: Jira issue PROJ-123 still shows original due date
- Suggested action: Update due date and add dependency note in Jira

2. Technical decision
- Found in: Slack thread #backend-discussion
- Detected statement: "Response of endpoint /orders will return array instead of object"
- Official source missing: Confluence API spec has no update
- Suggested action: Append API contract change section to Confluence page API-Orders-v2
```

Các thành phần output nên có:
- `decision_type`
- `decision_summary`
- `source_evidence`
- `official_artifact_checked`
- `status`: synced / missing / conflicting
- `suggested_action`
- `suggested_owner`

## 5. Technical approach nên làm thế nào

Đây là bài khá hợp để làm hackday vì có thể làm theo kiểu `rule + LLM`, không cần xây hệ thống quá lớn.

### 5.1. Các thành phần chính

1. Integration layer
- Slack API để lấy thread/message
- Jira API để lấy issue/comment/metadata
- Confluence API để lấy page content

2. Context builder
- Gom các dữ liệu liên quan đến cùng một ticket hoặc decision flow
- Chuẩn hóa về một format chung cho model xử lý

3. Decision extractor
- Dùng LLM để trích xuất candidate decisions
- Trả về JSON có cấu trúc

4. Consistency checker
- So sánh decision với nội dung Jira/Confluence
- Kiểm tra `missing`, `conflicting`, `already_synced`

5. Action generator
- Sinh suggested update
- Sinh draft comment hoặc draft đoạn Confluence update

6. Delivery layer
- Slack bot
- Hoặc web dashboard nhỏ để demo

### 5.2. Kỹ thuật AI phù hợp

- Structured prompting
- JSON schema output
- RAG nhẹ theo ticket hoặc thread
- Embedding search nếu cần tìm đoạn liên quan trong Confluence
- Rule-based pre-filter để giảm số message phải đưa vào model

### 5.3. Rule + AI hybrid là hợp lý nhất

Rule-based:
- tìm message có từ khóa như `chốt`, `decide`, `change`, `update`, `not include`, `deadline`, `scope`, `approved`
- map thread với issue
- kiểm tra artifact link có tồn tại không

LLM-based:
- xác định câu đó có thật sự là decision không
- tóm tắt nội dung quyết định
- xác định quyết định ảnh hưởng đến đâu
- phát hiện mismatch ngữ nghĩa giữa chat và tài liệu chính thức

## 6. Công cụ nền tảng nên dùng

Stack MVP thực dụng:
- Frontend hoặc bot UI: Slack bot hoặc web app nhỏ
- Backend: `Node.js` hoặc `Python`
- LLM: model có structured output tốt
- Storage:
  - PostgreSQL hoặc SQLite cho decision log
  - Có thể thêm vector store nhẹ nếu cần search semantic

Các nền tảng tích hợp chính:
- `Slack`
- `Jira`
- `Confluence`

Tùy scope demo, có thể chưa cần `Google Drive`.

## 7. Một flow demo rất dễ hiểu

### Bối cảnh demo

Ticket `PROJ-123` đang làm tính năng thanh toán.

Trong Slack thread, team chốt:
- release này bỏ qua partial refund
- API response đổi format
- deadline dời vì chờ team khác

Nhưng:
- Jira chưa update acceptance criteria
- Confluence chưa sửa API spec
- due date trong Jira vẫn giữ như cũ

### Flow demo

1. User chạy lệnh `/decision-check PROJ-123`
2. Bot lấy Slack thread, Jira issue, Confluence page liên quan
3. AI trích xuất 3 quyết định quan trọng
4. AI so sánh với Jira và Confluence
5. Bot trả ra 2-3 `decision leak`
6. User bấm `Generate official updates`
7. Hệ thống sinh:
- comment Jira mẫu
- đoạn update Confluence mẫu
- action item cho owner

Đây là demo rất trực quan vì khán giả nhìn thấy:
- có quyết định thật trong chat
- hệ thống phát hiện đúng
- hệ thống chỉ ra thiếu chỗ nào
- hệ thống giúp vá lại rất nhanh

## 8. MVP nên giới hạn ra sao

Để làm kịp hackday, chỉ nên chọn một scope hẹp:

### Scope khuyến nghị
- Chỉ xử lý `Slack thread + Jira + Confluence`
- Chỉ hỗ trợ 3 loại decision:
  - scope decision
  - timeline decision
  - technical decision
- Chỉ áp dụng cho 1 project mẫu

### Những gì MVP cần có
- Nhập ticket ID hoặc Slack thread link
- Trích xuất decision
- So sánh với artifact chính thức
- Hiển thị leak
- Gợi ý câu cập nhật chính thức

### Những gì chưa cần trong MVP
- Realtime monitoring toàn workspace
- Multi-project governance
- Approval workflow phức tạp
- Auto-write vào Jira/Confluence không cần xác nhận

## 9. Input và output ở mức technical

### Input JSON mẫu

```json
{
  "ticket_id": "PROJ-123",
  "slack_thread_messages": [
    {
      "user": "pm_a",
      "text": "Chốt release này chưa làm partial refund",
      "timestamp": "2026-03-26T10:10:00Z"
    },
    {
      "user": "lead_dev",
      "text": "API /orders sẽ đổi response sang array để đồng bộ mobile",
      "timestamp": "2026-03-26T10:12:00Z"
    }
  ],
  "jira_issue": {
    "summary": "Implement payment flow",
    "description": "Current scope includes refund flow",
    "due_date": "2026-03-28"
  },
  "confluence_pages": [
    {
      "title": "Payment API Spec",
      "content": "Response of /orders is an object..."
    }
  ]
}
```

### Output JSON mẫu

```json
{
  "ticket_id": "PROJ-123",
  "decision_leaks": [
    {
      "decision_type": "scope",
      "decision_summary": "Release này chưa làm partial refund",
      "source": "Slack thread",
      "official_artifact": "Jira description",
      "status": "conflicting",
      "suggested_action": "Update Jira scope and acceptance criteria",
      "suggested_owner": "PM"
    },
    {
      "decision_type": "technical",
      "decision_summary": "API /orders đổi response sang array",
      "source": "Slack thread",
      "official_artifact": "Confluence API Spec",
      "status": "missing",
      "suggested_action": "Append API contract update to Confluence page",
      "suggested_owner": "Lead Developer"
    }
  ]
}
```

## 10. Vì sao idea này có sức nặng

- Pain point rất thật trong môi trường nhiều trao đổi không đồng bộ
- Tận dụng đúng các platform công ty đang có
- Dễ làm demo end-to-end
- Có AI rõ ràng nhưng không generic
- Có thể mở rộng thành product nội bộ dùng chung cho delivery, QA, BrSE và manager

## 11. Một số biến thể tốt của idea này

- `Approval Leak Detector`: tập trung vào các approval được nói miệng hoặc chat nhưng chưa được ghi nhận
- `Architecture Decision Tracker`: tập trung vào quyết định kỹ thuật và ADR
- `Client Commitment Tracker`: tập trung vào các cam kết với khách hàng bị thất lạc khỏi plan chính thức
- `Release Decision Guard`: tập trung vào các quyết định ở giai đoạn chuẩn bị release

## 12. Kết luận ngắn

Nếu chọn làm hackday, `Decision Leak Detector` là một ý tưởng rất mạnh vì bài toán dễ hiểu, dễ đồng cảm và demo rất “đã mắt”. Bản MVP chỉ cần làm tốt một flow nhỏ giữa Slack, Jira và Confluence là đã đủ thuyết phục.
