# LAB 21 · Báo cáo (1 trang)

Nhóm: Phạm Thanh Tùng · Máy: Colab Tesla T4 · Adapter: live, đã train trong Colab nhưng chưa sao lưu khỏi runtime
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L34-Track3-Day21-PhamThanhTung-2A202603695-LoRA-SFT-Lab-Student · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: chưa có (không bịa link) · Công cụ AI đã dùng: Codex để đọc repo, chạy kiểm tra và hỗ trợ điền báo cáo

## 1 · Mask audit
Ở mode `decision`, chỉ tool call quyết định cuối cùng và `<|im_end|>` được tính loss: 37/1194 token (3,1%). System/user prompt, tool calls trước đó và tool result đều bị loại. Tool result là quan sát từ môi trường nên nếu học nó model sẽ có xu hướng bịa quan sát thay vì học hành động đúng.

## 2 · Train
Config: r=16, α=32, all-linear, lr=2e-4, 1 epoch · rows: 1040 · thời gian: 11,3 phút. Dữ liệu được lọc verdict và khử trùng lặp; tập dev được tách theo task ID. Tỷ lệ token supervised là 3,08%, với 10.092.544 tham số được train.
Loss train trung bình là 0,05705, nhưng chỉ đo mức khớp token trên train và không đủ để kết luận model giải đúng task held-out. Adapter đã được lưu tại `/content/lab21/adapters/n21-lora`; chưa xác nhận còn truy cập được sau khi runtime bị ngắt.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | chưa chạy | chưa có | chưa có |
| adapted | zero | chưa chạy xong | chưa có |
| regression: contract còn lại | chưa chạy | chưa có → chưa có | |

Kết luận: Chưa thể kết luận vì CP3 chưa chạy xong. Lượt đánh giá batch 16 đã hết VRAM ở few-shot; cần chạy lại với batch nhỏ hơn trên cùng dev IDs khi truy cập được adapter.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | chưa có |
| chưa export | — | chưa có |

Chưa export vì phiên Colab bị ngắt trước khi hoàn thành so sánh. Cần chạy lại cùng dev slice trên HF và GGUF; chat template cần được đóng gói trong GGUF để so sánh có ý nghĩa.

## 5 · Điều chúng tôi chưa chắc
Kết quả hiện mới xác nhận đúng mask ở CP1, chưa phải bằng chứng hiệu năng. Khi hoàn tất CP3/CP4, phép đo vẫn bị giới hạn bởi số dev task, k=3, seed/sampling, phần cứng và phiên bản runtime.
