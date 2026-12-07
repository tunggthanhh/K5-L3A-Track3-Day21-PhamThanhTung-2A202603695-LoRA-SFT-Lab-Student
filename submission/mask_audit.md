# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Ở mode `decision`, chỉ tool call cuối cùng cùng token kết thúc `<|im_end|>` được tính loss: 37/1194 token, tương đương 3,1%. Toàn bộ system prompt, user request, các lượt gọi tool trước đó và phản hồi từ tool bị loại khỏi loss. Tool result là quan sát do môi trường/SQLite trả về, không phải nội dung model nên không nên dạy model tái tạo dữ liệu này. Nếu dùng mode `everything`, cả 1194 token sẽ bị tính loss và model có thể học thuộc hoặc bịa tool result thay vì học quyết định gọi tool đúng. Prompt inference là prefix của text training ở lượt quyết định cuối, nên định dạng train và inference khớp nhau.
