# LAB 21 · Báo cáo (1 trang)

Họ tên: Trần Thái Hưng · MSSV: 2A202603557 · Máy: Kaggle GPU T4 · Adapter: live do tôi train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-TranThaiHung-2A202603557-LoRASFT
Link adapter / GGUF: (https://drive.google.com/drive/folders/1ywDbIdiJ0xdB8IFAeknB2csXSZAgxfe6?usp=drive_link) · Công cụ AI đã dùng: Claude Code (hướng dẫn chạy lab, soạn nháp report, góp ý và sửa nhận xét mask audit)

## 1 · Mask audit
Ở dòng mẫu (task A-0002, quyết định 3/4), loss chỉ tính trên 37 / 1194 token (3.1%): tool call `assign_vehicle` và `<|im_end|>`. System prompt, câu người dùng, các lượt trước và mọi tool result chỉ là ngữ cảnh. Tool result bị loại vì đó là dữ liệu môi trường trả về; train lên nó là dạy model tự bịa kết quả tool.

## 2 · Train
Config: r=16, α=32, all-linear, lr 2e-4, 1 epoch · rows: 1040 · thời gian: 11.3 phút.
Loss ở các step cuối chỉ còn khoảng 0.001–0.005 (trung bình cả run 0.058), nghĩa là model khớp tốt các dòng train. Con số này không cho biết model có làm đúng task trên dev hay không, nên kết luận dựa vào pass^k ở §3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13283 |
| adapted | zero | 0.95 | 3445 |
| regression: contract còn lại (SQL) | base → adapted (few) | 0.17 → 0.25 | 1816 → 1642 |

Kết luận: trên contract A (tool-call, 60 task dev), model đã train thắng prompt mạnh nhất của base: pass^3 0.95 so với 0.27 (base zero: 0.07), và token cho mỗi lượt giải được còn khoảng 1/4. Có 41 task chỉ adapted qua đủ 3 lượt, không có task nào chỉ base qua được. Trên SQL không thấy regression: pass^3 tăng 0.17 → 0.25, tỉ lệ đúng format tăng 0.68 → 0.97; mức đúng vẫn thấp nên không coi adapter là đã học SQL. Cái giá phải trả là 11.3 phút train và phải quản lý thêm một adapter. Chạy với `--batch 4` vì batch mặc định 16 bị hết bộ nhớ trên T4.

## 4 · Export
30 task dev đầu, k = 3.

| file | MB | pass^k |
|---|---|---|
| trước export (HF, cùng 30 task) | — | 0.97 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.93 |

Chat template có nằm trong GGUF. f16 và Q8_0 không mất điểm; Q4_K_M thấp hơn (0.93, trượt A-0084 và A-0186, chủ yếu do tin nhắn thông báo sai), đổi lại file nhỏ hơn khoảng 3 lần so với f16.

## 5 · Điều tôi chưa chắc
- Chỉ một lần train, một seed, k = 3. Phần export chỉ có 30 task, mỗi task là khoảng 0.03 điểm, nên các chênh lệch 0.97 / 1.00 / 0.93 có thể là nhiễu do sampling (temperature 0.7) và khác backend (HF so với llama.cpp).
- Dev task cùng thế giới LogiX synthetic và cùng kiểu câu hỏi với train (tách theo `task_id`), nên 0.95 chưa nói được gì về yêu cầu thật hoặc tool mới.
- Base chỉ được thử zero và few, chưa thử many-shot; baseline mạnh nhất thật sự có thể cao hơn 0.27.
- Adapted vẫn trượt 3 / 60 task (A-0036, A-0293, A-0346), ví dụ không tạo ticket hoặc không đổi trạng thái khi cần.
