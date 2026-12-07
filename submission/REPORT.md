# LAB 21 · Báo cáo (1 trang)

Nhóm: Phạm Thanh Tùng · Máy: CPU Windows · Adapter: chưa train / chưa có adapter recorded
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L34-Track3-Day21-PhamThanhTung-2A202603695-LoRA-SFT-Lab-Student · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: chưa có (không bịa link) · Công cụ AI đã dùng: Codex để đọc repo, chạy kiểm tra và hỗ trợ điền báo cáo

## 1 · Mask audit
Ở mode `decision`, chỉ tool call quyết định cuối cùng và `<|im_end|>` được tính loss: 37/1194 token (3,1%). System/user prompt, tool calls trước đó và tool result đều bị loại. Tool result là quan sát từ môi trường nên nếu học nó model sẽ có xu hướng bịa quan sát thay vì học hành động đúng.

## 2 · Train
Config dự kiến: r=16, α=32, all-linear, lr=2e-4, 1 epoch · rows: chưa chạy · thời gian: chưa chạy.
Chưa thực hiện train vì máy hiện không có GPU và repo không kèm adapter recorded. Loss train, nếu có, chỉ đo mức khớp token trên train; không đủ để kết luận model giải đúng task held-out.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | chưa chạy | chưa có | chưa có |
| adapted | zero | chưa có adapter | chưa có |
| regression: contract còn lại | chưa chạy | chưa có → chưa có | |

Kết luận: Chưa thể kết luận vì CP3 chưa chạy. Cần train LoRA trên GPU hoặc nhận adapter recorded, sau đó chạy `steps/3_compare.py` để tạo số liệu công bằng trên cùng dev IDs.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | chưa có |
| chưa export | — | chưa có |

Chưa export vì chưa có adapter. Sau khi có adapter, cần chạy lại cùng dev slice trên HF và GGUF; chat template cần được đóng gói trong GGUF để so sánh có ý nghĩa.

## 5 · Điều chúng tôi chưa chắc
Kết quả hiện mới xác nhận đúng mask ở CP1, chưa phải bằng chứng hiệu năng. Khi hoàn tất CP3/CP4, phép đo vẫn bị giới hạn bởi số dev task, k=3, seed/sampling, phần cứng và phiên bản runtime.
