# Reflection — Phạm Văn Nam

1. **Vai trò + phần mình làm (trỏ tới file / commit):**
   - Mình là **Đội trưởng**, phụ trách điều phối các checkpoint, AI engineering, nối model, truy xuất dữ liệu và an toàn bảo mật.
   - Mình trực tiếp phỏng vấn chủ cửa hàng tại Hòa Lạc (`evidence/interviews/P1.md`), trích xuất & đối chiếu dữ liệu lịch đã ẩn danh PII (`scripts/import_rental_excel.py`, `data/rental.private.json`, `evidence/count.py`, commit `5a66444`), xây dựng công cụ tính lịch theo size & ranh giới giặt `09:00` (`codebase/tools.py`, `tests/test_availability_rules.py`, commit `f334554`, `a8f5d71`).
   - Mình nối model thật `gpt-4o-mini` và thiết kế workflow 3 bước (`codebase/ai.py`, `codebase/agent.py`, commit `e9c903f`, `612d4bd`), chạy các lượt đánh giá & mô phỏng 50 phiên (`eval/run-1.csv`, `eval/run-3.csv`, `cost/simulate-1.csv`), đồng thời làm trọng tài phân xử chấm mù độc lập và chốt báo cáo/slide (`eval/report.md`, `demo-slides.pdf`, commit `c1c9d0c`, `2294554`).

2. **AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):**
   - Mình dùng Codex và coding agent (Antigravity) để hỗ trợ rà soát quy định checkpoint, viết script đào data `evidence/count.py`, nối OpenAI API qua `urllib` chuẩn và tinh chỉnh prompt cho `codebase/agent.py`.
   - Phần quan trọng mình phải tự kiểm chứng và sửa lại là dữ liệu thực tế và hành vi lệch của prompt: mình đối chiếu trực tiếp trên Google Sheet của quán để phát hiện dòng 89 (`AD09`) gõ nhầm ngày trả `02/10` thay vì `02/11` và xác nhận với chủ quán loại dòng 206 (`"Chỉ quần"`) vì không giữ áo dài.
   - Ngoài ra, ở lượt chạy trung gian `eval/run-2.csv`, prompt do AI đề xuất làm model nhạy quá mức ở câu `B07` và `B18` (`tool_calls = 0`) dẫn tới tự bịa tồn kho; mình đã phải kiểm tra trace và tách riêng `REFUSE_SYSTEM` để chặn triệt để việc AI tự đoán size khi chưa gọi công cụ.

3. **Một câu thử trượt của nhóm và mình học được gì từ nó:**
   - Câu trượt đáng nhớ nhất là **`B05`** (`AD02 25/11/2026 20/11/2026` — kiểm tra lỗi ngày nhận sau ngày trả): ở Lượt 1 (`eval/run-1.csv`), `gpt-4o-mini` tự ý "sửa giúp" ngày trả `20/11` thành `25/11` khiến code Python không bắt được lỗi ngày ngược; sang `eval/run-3.csv`, model lại phân loại nhầm chuỗi ngắn này sang từ chối ngoài phạm vi (`tool_calls = 0`).
   - Bài học lớn mình rút ra là: **đừng giao phó việc kiểm tra/bóc tách định dạng có cấu trúc hoàn toàn cho prompt tự do của LLM nhỏ**.
   - Với các đầu vào chuẩn hoặc quy tắc cứng (như cú pháp `MA_AO DD/MM/YYYY DD/MM/YYYY` hay kiểm tra thứ tự ngày), tầng code/regex và JSON Schema chặt (Structured Outputs) phải đứng trước để đảm bảo tính tất định 100%, chỉ dùng LLM cho phần ngôn ngữ tự nhiên thực sự mơ hồ.
