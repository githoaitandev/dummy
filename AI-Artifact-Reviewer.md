# AI Artifact Reviewer

## 1. Ý tưởng là gì

`AI Artifact Reviewer` là một lớp kiểm tra chất lượng cho các artifact do AI sinh ra trong quá trình làm việc, đặc biệt trong workflow của developer, QA, PM và BA.

Khác với ý tưởng can thiệp trực tiếp vào lúc chat đang diễn ra, hướng này tập trung vào thời điểm:

- AI đã sinh xong output
- output đó đã thành một artifact tương đối rõ ràng
- người dùng chuẩn bị dùng artifact đó tiếp trong công việc

Artifact có thể là:

- patch hoặc diff
- đoạn code
- acceptance criteria
- test case
- bug report
- PR description
- release note
- tài liệu draft ngắn

Hệ thống sẽ đóng vai trò một `reviewer lớp thứ hai`:

- output có bám đúng yêu cầu không
- có thiếu phần quan trọng không
- có mơ hồ không
- có rủi ro gì không
- có thể dùng tiếp luôn chưa

---

## 2. Vì sao idea này thực tế hơn

So với việc “chen” vào chat IDE như Codex, hướng này khả thi hơn nhiều vì:

- không cần hook trực tiếp vào chat runtime
- không phụ thuộc AI tool có mở API/hook hay không
- artifact là thứ cụ thể hơn chat text, nên dễ chấm hơn
- demo được rõ hơn theo kiểu before/after

Nói đơn giản:

`đừng review cuộc trò chuyện, hãy review sản phẩm mà AI tạo ra từ cuộc trò chuyện`

Đây là framing mạnh hơn cho hackday.

---

## 3. 5W của idea

### What

Một công cụ AI dùng để review artifact do AI tạo ra trước khi artifact đó được dùng tiếp trong workflow thật.

### Why

Output của AI thường có vấn đề kiểu:

- đúng 70-80% nhưng thiếu phần quan trọng
- nghe hợp lý nhưng khó dùng tiếp
- đúng format bề ngoài nhưng chưa đủ actionable
- thiếu edge case, testability, risk note, assumption

Nếu không có lớp review thứ hai:

- dev dễ apply patch lỗi
- QA dễ dùng test case thiếu
- PM dễ dùng acceptance criteria mơ hồ
- manager dễ gửi summary chưa đủ rõ

### Who

Người dùng chính:

- developer
- QA
- PM / BA
- team lead

### When

Ngay sau khi AI sinh xong artifact và trước khi người dùng:

- apply patch
- tạo PR
- paste vào Jira / Confluence
- gửi tài liệu
- dùng tiếp cho test hoặc estimate

### Where

Có thể triển khai ở:

- web tool nội bộ
- IDE extension
- side panel trong editor
- bước middleware trong hệ thống AI nội bộ
- command line tool để review artifact

---

## 4. Các biến thể mạnh của AI Artifact Reviewer

### 4.1. AI Patch Reviewer

Review patch/diff do AI sinh:

- thiếu edge case
- thiếu test
- chạm vùng nhạy cảm
- vượt scope
- có assumption chưa rõ

Đây là biến thể mạnh nhất cho dev workflow.

### 4.2. AI Test Case Reviewer

Review test case do AI sinh:

- thiếu negative case
- thiếu boundary case
- trùng lặp
- chưa testable
- thiếu expected result

### 4.3. AI Acceptance Criteria Reviewer

Review acceptance criteria:

- mơ hồ
- thiếu actor / condition / expected result
- chưa đo được / chưa test được
- thiếu exception flow

### 4.4. AI PR Description Reviewer

Review PR description:

- chưa nêu impact
- chưa nói risk
- chưa nói QA cần test gì
- chưa nói scope thay đổi

### 4.5. AI Bug Report Reviewer

Review bug report:

- thiếu steps to reproduce
- thiếu actual / expected
- thiếu môi trường
- severity chưa hợp lý

---

## 5. Pain point cụ thể trong workflow dev

Trong bối cảnh dev dùng AI hằng ngày, lớp reviewer này đặc biệt hữu ích vì:

- dev thường không sợ AI “viết sai hoàn toàn”
- dev sợ AI “viết gần đúng nhưng thiếu chỗ nguy hiểm”

Ví dụ:

- AI patch fix được happy path nhưng quên null case
- AI sửa logic nhưng quên test
- AI nói đúng về file A nhưng bỏ sót ảnh hưởng file B
- AI sinh PR summary nhưng không nói khu vực cần retest

AI Artifact Reviewer giúp phát hiện những lỗ hổng kiểu đó trước khi output được dùng thật.

---

## 6. Technical approach

### 6.1. Mô hình tổng thể

Kiến trúc hợp lý nhất là `rule-based + LLM critic + optional retrieval`.

Ba lớp:

1. Rule validator  
Kiểm tra các lỗi cứng, rõ ràng

2. LLM critic  
Đánh giá ngữ nghĩa, completeness, groundedness

3. Repair generator  
Sinh phiên bản cải thiện nếu cần

### 6.2. Luồng xử lý

1. Nhận artifact
2. Nhận task context:
- user prompt gốc
- loại artifact
- scope công việc
- file hoặc spec liên quan
3. Rule validator chạy trước
4. LLM critic đánh giá theo rubric
5. Trả về:
- score
- issues
- risk level
- suggested fixes
- repaired artifact

---

## 7. Kỹ thuật / thuật toán có thể dùng

### 7.1. Rule-based validation

Áp dụng cho các điều kiện dễ kiểm:

- có đủ section bắt buộc không
- có expected result không
- có bước verify không
- có test đi kèm không
- patch có sửa quá nhiều file không

Đây là lớp nhanh, rẻ và rất thực dụng.

### 7.2. LLM-as-a-judge

Dùng model đánh giá artifact theo rubric có cấu trúc.

Ví dụ rubric:

- Relevance
- Completeness
- Clarity
- Testability
- Risk awareness
- Groundedness

### 7.3. Structured critique

Buộc model trả JSON thay vì văn xuôi dài:

- `score`
- `issues`
- `severity`
- `fix_suggestions`
- `repaired_artifact`

### 7.4. Groundedness check

Nếu artifact liên quan code/spec, có thể kiểm tra:

- có bám context thật không
- có nhắc đến symbol/file không tồn tại không
- có mâu thuẫn với context hiện có không

Kỹ thuật có thể dùng:

- keyword/symbol extraction
- lightweight AST parse
- semantic retrieval
- file diff analysis

### 7.5. Risk scoring

Tạo điểm rủi ro đơn giản:

- artifact càng thiếu phần quan trọng thì score càng thấp
- issue càng nghiêm trọng thì risk càng cao

Ví dụ:

`final_score = weighted(rule_score, critic_score, groundedness_score)`

---

## 8. Input và output

### Input mẫu cho patch reviewer

```json
{
  "artifact_type": "patch",
  "user_request": "Fix login timeout bug",
  "artifact_content": "diff --git ...",
  "related_context": {
    "files": ["authService.ts", "loginController.ts"],
    "notes": "Bug xảy ra khi refresh token null"
  }
}
```

### Output mẫu

```json
{
  "artifact_type": "patch",
  "score": 71,
  "risk_level": "medium",
  "issues": [
    {
      "type": "missing_edge_case",
      "message": "Chưa xử lý trường hợp refresh token bị null"
    },
    {
      "type": "missing_verification",
      "message": "Patch chưa gợi ý test hoặc verify"
    }
  ],
  "suggested_fixes": [
    "Add null guard before retry",
    "Add regression test for expired session"
  ],
  "repaired_artifact": "..."
}
```

---

## 9. Độ khả thi thật sự

### Rất khả thi trong hackday

- web app review artifact
- side panel review text/diff
- CLI tool review patch hoặc test case
- extension có command kiểu `Review AI Artifact`

### Khả thi vừa phải

- IDE extension có đọc file context + selected text
- workflow tự động review artifact sau khi AI generate

### Không nên làm trong hackday

- cố chèn vào mọi AI chat tool như một interceptor thực sự
- cố tích hợp sâu vào Codex hoặc tool đóng nếu không có hook chính thức

Tóm lại:

`review artifact sau khi generate xong` là điểm ngọt nhất giữa giá trị và độ khả thi.

---

## 10. MVP nên chọn biến thể nào

Nếu chỉ chọn 1 biến thể để làm hackday, nên ưu tiên:

### Phương án 1. AI Patch Reviewer

Lý do:

- artifact rõ ràng
- pain point thật
- dễ demo
- dễ thấy before/after

Demo:

1. AI sinh patch fix bug
2. Reviewer chạy
3. Báo thiếu edge case / test / risk
4. Sinh patch tốt hơn

### Phương án 2. AI Acceptance Criteria Reviewer

Lý do:

- cực dễ demo
- ít phụ thuộc codebase
- dễ hiểu với nhiều vai trò

### Phương án 3. AI Test Case Reviewer

Lý do:

- rất hợp QA
- output review rõ ràng
- dễ thấy giá trị thực tế

---

## 11. Vì sao idea này đủ lớn nhưng không quá lớn

Idea này không quá nhỏ vì:

- không chỉ là một prompt
- là một lớp review dùng được cho nhiều artifact
- có thể mở rộng thành internal quality layer cho AI workflow

Idea này cũng không quá lớn vì:

- MVP chỉ cần chọn 1 loại artifact
- không cần tích hợp quá sâu
- không cần build full AI platform

Đây là kích thước khá đẹp cho hackday.

---

## 12. Kết luận

`AI Artifact Reviewer` là phiên bản thực tế hơn của `AI Response Critic`.

Thay vì cố kiểm tra luồng chat trong lúc nó đang diễn ra, idea này tập trung vào thứ có giá trị hơn và dễ chấm hơn: artifact mà AI đã tạo ra.

Nếu làm hackday, hướng tốt nhất là:

- chọn 1 loại artifact
- review thật sắc
- show before/after rõ
- giữ flow demo ngắn

Trong các biến thể, `AI Patch Reviewer` là hướng mạnh nhất cho developer workflow, còn `AI Acceptance Criteria Reviewer` là hướng dễ demo nhất nếu muốn làm gọn.
