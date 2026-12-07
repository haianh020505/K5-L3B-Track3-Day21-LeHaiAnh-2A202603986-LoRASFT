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

Ở row A-0002 (quyết định 3/4), chỉ 37/1194 token (3.1%) mang loss: đúng một `<tool_call>` gọi `assign_vehicle(LX-0260, XL-89)` cùng token dừng `<|im_end|>`, còn system prompt, câu hỏi của user, các quyết định trước và mọi `<tool_response>` chỉ là context. Tool result bị loại khỏi loss vì đó là dữ liệu database trả về, không phải lời của model: lúc inference nó đến từ tool thật, nên nếu tính loss như mode `everything` (1194/1194 token, tool result bị supervise) thì model sẽ học tự bịa observation như danh sách xe hay trạng thái lô hàng. Mode `all-assistant` (106 token) cũng sai, vì các lượt assistant cũ được học sau một prefix không có khối `<think></think>` rỗng, khác với prompt lúc inference, và mỗi quyết định cũ còn bị học lặp vì nó đã có row riêng. Khi render cả trajectory một lần, chỉ 1/4 lượt có prompt inference là prefix của text train, vì template Qwen3 chỉ chèn `<think></think>` rỗng vào lượt assistant cuối (và vào generation prompt) chứ không chèn vào các lượt cũ. Vì vậy pipeline tách mỗi quyết định thành một row riêng, để decision luôn là lượt cuối và prompt train khớp đúng prefix lúc inference.
