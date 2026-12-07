# LAB 21 · Báo cáo (1 trang)

Nhóm: Lê Hải Anh (cá nhân) · Máy: Colab T4 (train + eval HF); GGUF chạy bằng llama-server trên CPU của Colab · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-LeHaiAnh-2A202603986-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1sSOT0vi73eC2K_W1AA2MxpmKcmqsXAk5 · Công cụ AI đã dùng: Claude Code (đọc code, hướng dẫn chạy trên Colab, đối chiếu số liệu với `results/`, trau chuốt câu chữ)

## 1 · Mask audit
[viết 2–3 câu: phần nào được tính loss, phần nào bị loại, vì sao]

## 2 · Train
Config: r=16, α=32, all-linear, lr 2e-4, 1 epoch, batch 1 × grad-accum 8 = 8 (batch 2 bị cảnh báo OOM trên T4), fp16 · rows: 1040 (1058 → 782 PASS → 727 sau khử trùng → 1040 row quyết định; supervised 3.08% token) · thời gian: 10.6 phút (130 bước, loss 0.645 → 0.004).
[viết 1–2 câu: loss nói gì, và vì sao không dùng nó để kết luận]

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 task dev mỗi contract, eval batch 8 (batch 16 OOM với prompt few-shot). Base zero: pass^k 0.07.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.25 (15/60) | 14207 |
| adapted | zero | 0.93 (56/60) | 3453 |
| regression: contract còn lại (SQL) | base → adapted | 0.17 → 0.15 (10 → 9 / 60) | 1816 → 1696 |

Theo nhóm task (pass^k, base few → adapted): lookup 4/11 → 11/11 · notify 6/7 → 7/7 · ticket 5/9 → 8/9 · cancel 0/11 → 11/11 · reassign 0/9 → 7/9 · reassign_notify 0/13 → 12/13.
SQL: adapter làm mất 4 task (B-0056, B-0345, B-0368, B-0440) và thêm 3 task (B-0341, B-0398, B-0470); format SQL 0.67 → 0.91.

Kết luận: [viết: train có thắng prompt mạnh nhất không, trên contract nào, đổi lại cái gì]

## 4 · Export
30 task dev đầu tiên, k = 3, cùng task IDs (`same_task_ids: true`), chat template nằm trong GGUF (4168 ký tự).

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.97 (29/30) |
| n21-f16.gguf | 1198.2 | 1.00 (30/30) |
| n21-Q8_0.gguf | 639.4 | 1.00 (30/30) |
| n21-Q4_K_M.gguf | 396.7 | 0.87 (26/30) |

Q4_K_M hỏng ở A-0044 (reassign), A-0075 (notify, 0/3 lượt), A-0084 (reassign_notify), A-0154 (ticket).

[viết 1–2 câu: export có làm mất gì không? template có nằm trong GGUF không?]

## 5 · Điều chúng tôi chưa chắc
[viết: giới hạn của phép đo: số task, k, một seed, máy khác nhau …]
