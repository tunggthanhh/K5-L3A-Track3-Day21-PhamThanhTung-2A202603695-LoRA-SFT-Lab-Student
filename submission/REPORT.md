# LAB 21 · Báo cáo (1 trang)

Nhóm: Phạm Thanh Tùng · Máy: Colab T4 GPU · Adapter: `adapters/n21-lora` (live)
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L34-Track3-Day21-PhamThanhTung-2A202603695-LoRA-SFT-Lab-Student · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: lưu local trong phiên Colab (`adapters/n21-lora`, `n21-f16.gguf`, `n21-Q8_0.gguf`, `n21-Q4_K_M.gguf`) · Công cụ AI đã dùng: Codex/Antigravity hỗ trợ kiểm tra và tổng hợp báo cáo

## 1 · Mask audit
Ở mode `decision`, chỉ tool call quyết định cuối cùng và `<|im_end|>` được tính loss: 37/1194 token (3,1%). System/user prompt, tool calls trước đó và tool result đều bị loại. Tool result là quan sát từ môi trường nên nếu học nó model sẽ có xu hướng bịa quan sát thay vì học hành động đúng.

## 2 · Train
Config: r=16, α=32, all-linear, lr=2e-4, 1 epoch · rows: 727 (sau lọc verdict 782 và khử trùng từ 1058 dòng).
Loss train chỉ đo mức khớp token trên tập train; không đủ để kết luận model giải đúng task held-out nên cần bước 3 để đánh giá trên dev.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.25 | 13025 |
| adapted | zero | 0.9833 | 3406 |
| regression: contract B (sql) | few | 0.1833 → 0.2833 (+0.10) | 1746 → 1398 |

Kết luận: LoRA SFT thắng rõ rệt baseline mạnh nhất của base (`pass^k` tăng từ 0.25 lên 0.9833, đồng thời giảm tokens/solved từ 13025 xuống 3406), và không làm hỏng contract B (text-to-SQL tăng từ 0.1833 lên 0.2833).

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF · cùng slice) | — | 0.9667 |
| `n21-f16.gguf` | 1198.2 | 1.0 |
| `n21-Q8_0.gguf` | 639.4 | 1.0 |
| `n21-Q4_K_M.gguf` | 396.7 | 0.9 |

Chat template được đóng gói trực tiếp trong GGUF (`template_in_gguf: true`) và chạy lại trên cùng dev slice (`same_task_ids: true`). Bản `Q8_0` giữ nguyên hiệu năng so với `f16` (1.0) với dung lượng giảm gần một nửa, còn `Q4_K_M` giảm nhẹ xuống 0.9.

## 5 · Điều chúng tôi chưa chắc
Phép đo vẫn bị giới hạn bởi số lượng dev task (60 task cho compare, slice 30 task cho export), k=3, seed/sampling, và sự khác biệt nhỏ giữa HF runtime và `llama.cpp` server.
