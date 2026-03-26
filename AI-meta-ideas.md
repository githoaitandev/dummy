# AI Meta Ideas

Tài liệu này mô tả chi tiết 3 ý tưởng:

- AI Response Critic
- AI Request Preflight
- AI Memory for Project Threads

Mỗi ý tưởng được trình bày theo hướng trả lời các câu hỏi 5W, đồng thời có thêm phần technical approach, input/output và MVP demo để phù hợp với bối cảnh hackday.

---

## 1. AI Response Critic

### What

`AI Response Critic` là một lớp đánh giá và sửa câu trả lời của AI trước khi người dùng dùng tiếp. Nó không thay thế model chính, mà đứng sau hoặc đứng cạnh model để kiểm tra:

- câu trả lời có đi đúng yêu cầu không
- có thiếu phần quan trọng không
- có lan man hoặc sai format không
- có đủ rõ để hành động tiếp không
- có phần nào mâu thuẫn, thiếu logic hoặc thiếu evidence không

Nói ngắn gọn, đây là một “reviewer cho output của AI”.

### Why

Trong thực tế, nhiều output của AI trông có vẻ ổn nhưng vẫn có các vấn đề:

- trả lời lệch yêu cầu
- thiếu ý quan trọng
- đúng về câu chữ nhưng khó dùng tiếp
- quá dài, quá chung chung hoặc quá đẹp nhưng không actionable
- không đúng format mà người dùng cần

Pain point thật không phải lúc nào cũng là “AI trả lời sai hoàn toàn”, mà thường là “AI trả lời chưa đủ dùng”.

Ý tưởng này giải quyết đúng khoảng trống đó.

### Who

Người dùng chính:

- PM hoặc BA dùng AI để viết requirement, summary, proposal
- Developer dùng AI để giải thích code, viết note, draft PR description
- QA dùng AI để sinh test scenario hoặc bug note
- Manager dùng AI để draft report, update, proposal nội bộ

Người hưởng lợi gián tiếp:

- bất kỳ ai nhận output do AI tạo ra
- team dùng AI trong công việc nhưng muốn kết quả ổn định hơn

### When

Ý tưởng này phù hợp nhất ở thời điểm:

- ngay sau khi AI tạo xong output
- trước khi output được gửi đi, paste vào Jira, Confluence, email, PR hoặc tài liệu chính thức
- khi người dùng muốn “check lại lần cuối” trước khi dùng

Ví dụ:

- sau khi AI viết acceptance criteria
- sau khi AI draft proposal
- sau khi AI tạo bug report
- sau khi AI sinh test case

### Where

Có thể triển khai ở nhiều nơi:

- trong một web tool nội bộ
- như một bước trung gian sau khi gọi AI API
- như extension trong chat AI nội bộ
- như một plugin trong workflow tạo ticket, tài liệu hoặc PR

Trong hackday, cách demo dễ nhất là:

- một màn hình web có 2 ô:
  - user request
  - raw AI output
- AI Critic phân tích và trả:
  - critique
  - repaired version

### Technical approach

Luồng xử lý hợp lý:

1. Nhận `original request`
2. Nhận `AI raw response`
3. Dùng một prompt critic để chấm theo rubric
4. Trả về:
   - các lỗi/chỗ yếu
   - mức độ nghiêm trọng
   - bản sửa

Rubric có thể gồm:

- Relevance: có bám đúng yêu cầu không
- Completeness: có thiếu phần nào không
- Format compliance: có đúng format cần không
- Actionability: có dùng tiếp được không
- Clarity: có rõ ràng, dễ hiểu không
- Grounding: có đang bịa hoặc suy diễn quá mức không

### Input

```json
{
  "user_request": "Viết acceptance criteria cho ticket này",
  "desired_output_format": "bullet list, ngắn gọn, testable",
  "raw_ai_response": "..."
}
```

### Output

```json
{
  "score": 72,
  "issues": [
    "Thiếu edge case",
    "Chưa đủ testable",
    "Có 1 bullet mơ hồ"
  ],
  "suggestions": [
    "Thêm expected result rõ hơn",
    "Tách validation case"
  ],
  "repaired_response": "..."
}
```

### MVP demo trong hackday

- User nhập một prompt và raw response
- Hệ thống chấm điểm output
- Highlight chỗ yếu
- Sinh phiên bản sửa tốt hơn
- Cho xem before/after

### Điểm mạnh

- Demo rất rõ
- Dễ hiểu
- Có thể áp dụng cho nhiều use case

### Rủi ro

- Nếu làm quá generic thì dễ thành “AI chê AI”
- Nên chọn 1-2 use case hẹp để demo sắc hơn, ví dụ:
  - critic cho requirement
  - critic cho test case
  - critic cho proposal draft

---

## 2. AI Request Preflight

### What

`AI Request Preflight` là một lớp kiểm tra chất lượng input trước khi gửi yêu cầu vào AI. Mục tiêu là phát hiện sớm việc prompt hoặc context chưa đủ tốt, rồi gợi ý bổ sung trước khi model chạy.

Nó giống như bước “pre-check” trước khi cất cánh:

- input đã đủ context chưa
- có mơ hồ không
- có thiếu file hoặc dữ kiện quan trọng không
- có nói rõ output mong muốn không
- có constraint nào chưa nêu không

### Why

Một trong những lý do lớn nhất khiến AI cho kết quả kém là input kém:

- prompt quá ngắn
- không nói rõ mục tiêu
- không nói rõ người dùng muốn output theo format nào
- thiếu tài liệu nền
- không nêu rõ constraint hoặc đối tượng đọc

Khi đó người dùng dễ nghĩ “AI dở”, nhưng thật ra vấn đề nằm ở request.

`AI Request Preflight` giúp nâng chất lượng đầu vào trước khi tốn chi phí model và trước khi người dùng mất thời gian sửa qua nhiều vòng.

### Who

Người dùng chính:

- bất kỳ ai dùng AI trong công việc hàng ngày
- PM, BA, QA, dev, manager

Đặc biệt hữu ích cho:

- người chưa giỏi prompt
- team muốn chuẩn hóa cách dùng AI
- tổ chức có nhiều task lặp lại như viết tài liệu, phân tích ticket, tạo test case

### When

Nó được dùng:

- trước khi gửi prompt vào model
- khi người dùng viết request quá ngắn hoặc quá mơ hồ
- khi task cần độ chính xác cao
- khi một task cần nhiều context nhưng user chưa đính kèm đủ

Ví dụ:

- trước khi hỏi AI phân tích requirement
- trước khi nhờ AI viết test case
- trước khi nhờ AI draft proposal hoặc email khách hàng

### Where

Có thể đặt ở:

- web tool nội bộ gọi AI
- AI chat nội bộ
- sidebar hoặc extension trong editor
- bước middleware giữa frontend và AI backend

Với hackday, demo tốt nhất là:

- ô nhập request
- hệ thống chấm `input quality score`
- chỉ ra thiếu gì
- user bấm `Improve request`
- sinh ra phiên bản request tốt hơn

### Technical approach

Luồng xử lý:

1. Nhận request gốc
2. Kiểm tra bằng rule:
   - độ dài
   - có output format chưa
   - có objective chưa
   - có context/source chưa
3. Dùng LLM để đánh giá phần ngữ nghĩa:
   - prompt có mơ hồ không
   - có thiếu assumption quan trọng không
   - có chỗ dễ hiểu sai không
4. Sinh gợi ý cải thiện
5. Nếu user đồng ý, tạo request bản chuẩn hơn

### 5W nhìn theo pain point cụ thể

- What: công cụ chấm và sửa request trước khi gọi AI
- Why: giảm output tệ do input kém
- Who: người dùng AI nội bộ
- When: trước mỗi task quan trọng
- Where: trong AI chat nội bộ, web tool, IDE plugin, workflow middleware

### Input

```json
{
  "task_type": "write_test_cases",
  "user_request": "Viết test case cho feature này",
  "attachments": [
    "requirement_v1.md"
  ]
}
```

### Output

```json
{
  "input_quality_score": 61,
  "missing_items": [
    "Thiếu output format mong muốn",
    "Thiếu priority hoặc scope test",
    "Thiếu mô tả người dùng mục tiêu"
  ],
  "ambiguities": [
    "Feature này chưa nói rõ là web hay mobile"
  ],
  "improved_request": "..."
}
```

### MVP demo trong hackday

- Input một prompt ngắn, kém rõ
- Hệ thống chấm điểm
- Chỉ ra 3-4 chỗ thiếu
- Sinh bản prompt tốt hơn
- Gọi AI với prompt cũ và prompt mới để so sánh output

### Điểm mạnh

- Before/after rất rõ
- Có thể áp dụng rộng
- Ít phụ thuộc domain cụ thể

### Rủi ro

- Dễ generic nếu không chọn use case
- Nên tập trung vào 1-2 loại task, ví dụ:
  - request viết requirement
  - request viết test case
  - request phân tích ticket

---

## 3. AI Memory for Project Threads

### What

`AI Memory for Project Threads` là cơ chế lưu và tái sử dụng trí nhớ theo project hoặc theo thread công việc, thay vì chỉ theo từng phiên chat rời rạc.

Hệ thống sẽ nhớ những thứ thật sự đáng nhớ:

- quyết định đã chốt
- assumption quan trọng
- glossary / thuật ngữ dự án
- constraint của khách hàng
- module nhạy cảm
- style hoặc format mà team muốn AI tuân theo

Thay vì mỗi lần hỏi lại phải copy context từ đầu, AI sẽ có một `project memory card`.

### Why

Khi dùng AI lâu hơn trong công việc, một pain point lớn là:

- AI quên bối cảnh cũ
- user phải nhắc lại nhiều lần
- các quyết định cũ không được carry over
- cùng một project nhưng output giữa các lần hỏi không nhất quán

Nếu không có memory tốt:

- AI trả lời như đang ở một dự án mới
- dễ mâu thuẫn với decision cũ
- rất tốn thời gian nhập lại context

Ý tưởng này giúp AI làm việc “liền mạch theo project” hơn.

### Who

Người dùng chính:

- PM, BA, BrSE làm việc lâu trên một project
- dev hoặc QA dùng AI nhiều lần cho cùng một feature/release
- team có nhiều phiên chat rời rạc nhưng cùng một context

Người hưởng lợi gián tiếp:

- cả team vì output từ AI thống nhất hơn

### When

Rất hữu ích khi:

- project kéo dài nhiều tuần hoặc nhiều tháng
- có nhiều phiên chat tách rời
- liên tục có decision mới
- AI được dùng lặp đi lặp lại trong cùng một domain

Ví dụ:

- project đang ở sprint 6
- nhiều assumption và exception đã chốt từ sprint 1-5
- user muốn AI nhớ các decision đó khi phân tích ticket mới

### Where

Có thể triển khai:

- trong chat AI nội bộ theo từng project
- trong project workspace
- trong ticket/thread assistant
- làm lớp memory nằm giữa chat UI và AI backend

MVP hackday có thể là:

- một web chat nhỏ
- có project selector
- mỗi project có memory panel
- user có thể xem AI đang nhớ gì

### Technical approach

Luồng xử lý nên gồm 3 phần:

1. Memory capture
- đọc chat, ticket, note
- trích xuất candidate memory

2. Memory curation
- quyết định cái gì đáng lưu
- gắn loại memory:
  - decision
  - glossary
  - constraint
  - preference
  - unresolved question

3. Memory injection
- khi có request mới, chọn đúng memory liên quan để đưa vào prompt/context

Điểm quan trọng là không lưu tất cả, mà phải biết:

- cái gì nên nhớ lâu
- cái gì chỉ nhớ tạm
- cái gì nên bỏ

### 5W nhìn theo pain point cụ thể

- What: trí nhớ theo project/thread cho AI
- Why: tránh quên context và giảm việc nhắc lại
- Who: người dùng AI lặp đi lặp lại trên cùng project
- When: trong các project dài hơi và nhiều vòng trao đổi
- Where: chat AI nội bộ, project assistant, workflow tool

### Input

```json
{
  "project_id": "project_alpha",
  "new_message": "Hãy viết test scenario cho refund flow",
  "project_history": [
    "Partial refund tạm thời chưa làm ở phase 1",
    "Mobile app dùng response format riêng",
    "QA chỉ test happy path trong release đầu"
  ]
}
```

### Output

```json
{
  "selected_memory": [
    "Partial refund tạm thời chưa làm ở phase 1",
    "QA chỉ test happy path trong release đầu"
  ],
  "memory_used_reason": [
    "Liên quan trực tiếp đến refund flow",
    "Liên quan đến phạm vi test ở release hiện tại"
  ],
  "augmented_response": "..."
}
```

### MVP demo trong hackday

- Tạo 1 project memory card
- User chat lần 1 để chốt vài decision
- User chat lần 2 ở phiên khác
- AI tự nhớ lại các decision liên quan
- So sánh với trường hợp không có memory

### Điểm mạnh

- Có chiều sâu kỹ thuật hơn 2 idea kia
- Rất hợp xu hướng AI agent / AI work assistant
- Dễ gây ấn tượng nếu demo memory dùng đúng lúc

### Rủi ro

- Nếu làm rộng quá sẽ khó demo
- Cần tránh biến thành “lưu toàn bộ lịch sử”
- MVP nên giới hạn:
  - 1 project
  - 3-4 loại memory
  - memory extraction bán tự động hoặc rule + AI

---

## So sánh nhanh 3 ý tưởng

### AI Response Critic

Phù hợp nếu muốn demo before/after rõ nhất và làm một tool “review output AI”.

### AI Request Preflight

Phù hợp nếu muốn giải quyết gốc rễ của nhiều output kém: input chưa tốt.

### AI Memory for Project Threads

Phù hợp nếu muốn một idea có chiều sâu hơn, gần với hướng AI assistant dùng lâu dài trong project.

---

## Gợi ý chọn idea nếu đi hackday

- Nếu muốn dễ demo nhất: `AI Request Preflight`
- Nếu muốn before/after ấn tượng nhất: `AI Response Critic`
- Nếu muốn có chiều sâu kỹ thuật và cảm giác “sản phẩm” hơn: `AI Memory for Project Threads`

## Gợi ý MVP mạnh nhất

Nếu chỉ chọn 1 idea để làm hackday, lựa chọn cân bằng nhất là `AI Request Preflight`.

Lý do:

- dễ giải thích
- problem statement rất thật
- ít phụ thuộc domain
- dễ tạo demo rõ ràng
- có thể mở rộng sau hackday thành bộ chuẩn hóa cách dùng AI trong công ty
