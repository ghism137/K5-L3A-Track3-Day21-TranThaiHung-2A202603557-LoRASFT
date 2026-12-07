# Mask audit · A-0002 · decision 3/4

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

- Chỉ có 37 / 1194 token (3.1%) được tính loss, đó là quyết định ở lượt cuối: tool call `assign_vehicle` và `<|im_end|>`.
- Tool result không được tính loss vì nó do môi trường (tool) trả về, không phải do model sinh ra. Nếu train lên nó, model sẽ học cách bịa kết quả tool thay vì dừng lại để gọi tool và chờ dữ liệu thật.
- Với mode `everything`, cả 1194 token bị tính loss, gồm system prompt, câu người dùng và tool result. Phần cần học (37 token) bị chìm trong phần còn lại, model tốn công học thuộc chỉ dẫn và dữ liệu, dễ tự bịa tool output hoặc đóng vai user.
- Khi render cả trajectory, chỉ 1/4 lượt có prompt lúc inference là prefix, vì chat template bỏ khối `<think>` rỗng ở các lượt cũ. Nếu chỉ dùng một dòng và tính loss ở lượt cuối thì ba quyết định trước cũng không được học. Vì vậy mỗi quyết định được tách thành một dòng train riêng: lịch sử đến trước lượt đó, cộng quyết định của assistant.
