# LAB 21 · Báo cáo (1 trang)

Nhóm: Lê Hải Anh (cá nhân) · Máy: Colab T4 (train + eval HF); GGUF chạy bằng llama-server trên CPU của Colab · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-LeHaiAnh-2A202603986-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1sSOT0vi73eC2K_W1AA2MxpmKcmqsXAk5 · Công cụ AI đã dùng: Claude Code (đọc code, hướng dẫn chạy trên Colab, đối chiếu số liệu với `results/`)

## 1 · Mask audit
Chỉ quyết định cuối của assistant được tính loss: ở row A-0002 (quyết định 3/4) là 37/1194 token, gồm đúng một `<tool_call>` `assign_vehicle` và `<|im_end|>`; system prompt, câu của user, các quyết định trước và mọi `<tool_response>` chỉ là context. Tool result bị loại vì lúc inference nó do tool thật trả về, không phải do model sinh; nếu tính loss, model sẽ học tự bịa observation. Mỗi quyết định được tách thành một row riêng để nó luôn là lượt cuối, nhờ đó prompt train khớp đúng prefix lúc inference (render cả trajectory một lần thì chỉ 1/4 lượt khớp).

## 2 · Train
Config: r=16, α=32, all-linear, lr 2e-4, 1 epoch, batch 1 × grad-accum 8 = 8 (batch 2 bị cảnh báo OOM trên T4), fp16 · rows: 1040 (1058 → 782 PASS → 727 sau khử trùng → 1040 row quyết định; supervised 3.08% token) · thời gian: 10.6 phút (130 bước, loss 0.645 → 0.004).
Loss giảm từ 0.645 xuống 0.0125 ngay ở bước 30 (chưa tới ¼ epoch) rồi dao động trong khoảng 0.0014–0.032 đến hết, vì phần mang loss chỉ là một khối JSON `<tool_call>` ngắn, có khuôn cố định nên model thuộc rất nhanh. Loss chỉ đo model chép lại token của các row train tốt đến đâu, không cho biết model có chọn đúng tool và tham số trên task dev chưa thấy hay không, nên kết luận chỉ dựa vào pass^k ở §3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 task dev mỗi contract, eval batch 8 (batch 16 OOM với prompt few-shot). Base zero: pass^k 0.07.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.25 (15/60) | 14207 |
| adapted | zero | 0.93 (56/60) | 3453 |
| regression: contract còn lại (SQL) | base → adapted | 0.17 → 0.15 (10 → 9 / 60) | 1816 → 1696 |

Theo nhóm task (pass^k, base few → adapted): lookup 4/11 → 11/11 · notify 6/7 → 7/7 · ticket 5/9 → 8/9 · cancel 0/11 → 11/11 · reassign 0/9 → 7/9 · reassign_notify 0/13 → 12/13.
SQL: adapter làm mất 4 task (B-0056, B-0345, B-0368, B-0440) và thêm 3 task (B-0341, B-0398, B-0470); format SQL 0.67 → 0.91.

Kết luận: trên contract tool, adapter zero-shot thắng prompt mạnh nhất của base (few-shot): pass^k 0.93 so với 0.25 (56 so với 15/60 task), và mỗi task giải được tốn 3453 token thay vì 14207 (ít hơn khoảng 4 lần), nhờ prompt không còn ví dụ few-shot (1917 → 1053 prompt token mỗi lượt gọi) và giải được nhiều task hơn. Phần thắng đến chủ yếu từ các task nhiều bước: base few giải 0/33 task cancel/reassign/reassign_notify, adapted giải 30/33; ở lookup/notify/ticket base đã giải 15/27, adapted 26/27. Đổi lại, trên SQL (không được train) pass^k giảm 0.17 → 0.15 (10 → 9/60), nhưng 7 task đổi kết quả theo cả hai chiều (mất 4, thêm 3) ở temperature 0.7, nên chênh lệch 1 task chưa phải regression đáng kể; với 60 task và k = 3 thì cũng chưa chứng minh được là không có regression.

## 4 · Export
30 task dev đầu tiên, k = 3, cùng task IDs (`same_task_ids: true`), chat template nằm trong GGUF (4168 ký tự).

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.97 (29/30) |
| n21-f16.gguf | 1198.2 | 1.00 (30/30) |
| n21-Q8_0.gguf | 639.4 | 1.00 (30/30) |
| n21-Q4_K_M.gguf | 396.7 | 0.87 (26/30) |

Q4_K_M hỏng ở A-0044 (reassign), A-0075 (notify, 0/3 lượt), A-0084 (reassign_notify), A-0154 (ticket).

f16 và Q8_0 không mất điểm: cả hai đạt 30/30 so với 29/30 của HF; task chênh duy nhất là A-0044, ở HF đúng 2/3 lượt, nên đây là nhiễu sampling chứ không phải GGUF tốt hơn. Q4_K_M mất điểm thật: 26/30, hỏng thêm 3 task mà HF giải được (A-0075 sai cả 3 lượt), cộng A-0044 vốn đã chập chờn, nên Q8_0 (639 MB) là bản nhỏ nhất chưa thấy mất điểm. Chat template nằm trong GGUF (`template_in_gguf: true`, 4168 ký tự), nên llama-server render prompt bằng đúng template Qwen3 đã dùng lúc train.

## 5 · Điều chúng tôi chưa chắc
- Chỉ train một seed (21), chấm k = 3 ở temperature 0.7, mỗi contract 60 task dev và export chỉ 30 task, nên chênh lệch 1–2 task (SQL 10 → 9, HF 29/30 so với GGUF 30/30) chưa tách được khỏi nhiễu.
- Task dev được sinh từ cùng bộ câu mẫu với train, chỉ khác `task_id`, nên 0.93 là điểm in-distribution, chưa nói được gì về câu hỏi viết theo kiểu khác. Regression SQL cũng chỉ đo với prompt few.
- Eval HF dùng batch 8 vì batch 16 OOM; GGUF chạy trên CPU vì backend CUDA của llama-server không nạp được. Hai điều này chỉ làm chậm, không đổi task, k hay cách chấm, dù sai số tính toán khác nhau giữa GPU và CPU có thể làm vài lượt sampling ra kết quả khác.
