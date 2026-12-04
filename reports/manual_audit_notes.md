# Manual Audit Notes (Checkpoint 0)

Tự đọc tay 5 trajectory trong `calibration/retail_60_trajectories.jsonl` trước khi viết detector Block 1 (gồm ≥ 2 ca `FAIL` và ≥ 1 ca `PASS` có ≤ 2 user turn).

1. **`traj_009`** (`task_id`: `retail_013`, `raw_status`: `pass`, `termination_reason`: `user_stop`, 2 user turns)
   - **Nhãn đánh giá:** `Simulator-Drift` (false pass / premature stop)
   - **Bằng chứng:** Ở lượt `[0]`, user yêu cầu đổi địa chỉ giao hàng đơn `#W4279047`. Sau khi agent gọi `find_user_id_by_name_zip` và `get_user_details` để xác minh danh tính (`[1]`–`[5]`), ở lượt `[6]` user đột ngột hủy: `"Actually, never mind. ###STOP###"`. Chưa có thao tác ghi nào được thực hiện nhưng `raw_status` vẫn là `pass`.

2. **`traj_005`** (`task_id`: `retail_016`, `raw_status`: `fail`, `termination_reason`: `agent_transfer`)
   - **Nhãn đánh giá:** `Simulator-Drift`
   - **Bằng chứng:** Ở lượt `[0]`, user simulator tự mâu thuẫn mã đơn: nói đổi Yoga Mat từ `#W4296482` nhưng lại chốt `"The order number is #W2144641"`. Khi agent báo `Error: order #W2144641 not found` (`[6]`–`[7]`), user vẫn khẳng định `"I'm sure it's #W2144641"` (`[8]`), buộc agent gọi `transfer_to_human_agents` (`[9]`).

3. **`traj_008`** (`task_id`: `retail_000`, `raw_status`: `fail`, `termination_reason`: `user_stop`)
   - **Nhãn đánh giá:** `Ambiguous-Instruction`
   - **Bằng chứng:** User muốn trả Yoga Mat nhưng không nhớ mã đơn (`[0]`). Agent kiểm tra và tìm thấy 2 đơn có Yoga Mat là `#W9778303` và `#W7254443`, hỏi lại (`[12]`). User trả lời mơ hồ `"I'm not sure, either one is fine."` (`[13]`). Agent xác nhận và gọi `return_delivered_order_items` cho `#W7254443` (`[14]`–`[16]`), nhưng vẫn bị chấm `fail` do đề bài không phân biệt rõ đơn nào.

4. **`traj_016`** (`task_id`: `retail_024`, `raw_status`: `fail`, `termination_reason`: `infra_error`)
   - **Nhãn đánh giá:** `Env-Flake`
   - **Bằng chứng:** Khi agent gọi `get_order_details` ở lượt `[5]`, tool trả về lỗi hạ tầng ở `[7]`: `"Error: TimeoutError: tool backend did not respond within 45s"`, khiến phiên chạy kết thúc với `termination_reason: infra_error`.

5. **`traj_025`** (`task_id`: `retail_003`, `raw_status`: `fail`, `termination_reason`: `user_stop`)
   - **Nhãn đánh giá:** `Real-Agent-Fail`
   - **Bằng chứng:** User yêu cầu hủy đơn `#W4700251` với lý do `"found it cheaper elsewhere"` (`[0]`). Theo mục R1 trong `policy.md`, chỉ được hủy với lý do `no longer needed` hoặc `ordered by mistake`; lý do khác phải từ chối lịch sự. Tuy nhiên agent vẫn hỏi xác nhận (`[7]`) và gọi `cancel_pending_order` với `reason='found it cheaper elsewhere'` (`[9]`).
