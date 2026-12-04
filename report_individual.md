# Report C-M1 — DoHoangPhuc

Frozen at `2026-12-04T11:48:54+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `dac13471cfe4` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.12.4)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — No fallback needed: longest failure streak 12.0 min <= 15.0 min.

## 1. Audit of the 60-trajectory calibration slice (Gate 1)
| audit_label | count | share |
|---|---|---|
| Valid | 38 | 0.6333 |
| Ambiguous-Instruction | 6 | 0.1 |
| Checker-Bug | 7 | 0.1167 |
| Simulator-Drift | 5 | 0.0833 |
| Env-Flake | 4 | 0.0667 |

Double audit (6 trajectories = 10 %): Cohen's κ = **0.3571**

| trajectory_id | primary_label | peer_label | final_label | rule |
|---|---|---|---|---|
| traj_010 | Valid | Ambiguous-Instruction | Ambiguous-Instruction | ambiguity-wins |
| traj_024 | Simulator-Drift | Simulator-Drift | Simulator-Drift | agree |
| traj_029 | Env-Flake | Simulator-Drift | Env-Flake | evidence-wins |
| traj_035 | Valid | Valid | Valid | agree |
| traj_040 | Ambiguous-Instruction | Ambiguous-Instruction | Ambiguous-Instruction | agree |
| traj_058 | Checker-Bug | Valid | Checker-Bug | evidence-wins |

Exclusion log (task level):

| id | reason | trajectories |
|---|---|---|
| retail_000 | Ambiguous-Instruction | traj_008 traj_040 traj_049 |
| retail_006 | Checker-Bug | traj_027 traj_032 |
| retail_007 | Ambiguous-Instruction | traj_010 |
| retail_011 | Ambiguous-Instruction | traj_033 traj_048 |
| retail_031 | Checker-Bug | traj_038 traj_046 traj_056 |

> TEAM NOTE:
> - **Checker-Bug (`traj_018`, `task_id`: `retail_024`):** Checker cũ (`v0.2.4`) chấm `raw_status = pass` (`reward = 1`), nhưng khi replay các thao tác ghi thành công lên môi trường sạch để đối chiếu strict end-state hash thì cho ra `9bfae13f` khác với golden hash `d0a724dc` (`strict_status = fail`). Nguyên nhân là legacy projection checker bỏ sót sai lệch trạng thái DB cuối cùng; dùng strict checker `v0.3.1` (`Patch Checker`) sẽ phát hiện đúng lỗi này mà không cần loại task.
> - **Simulator-Drift (`traj_005`, `task_id`: `retail_016`):** User simulator tự bịa mã đơn không tồn tại `#W2144641` ngay trong lượt mở đầu (mâu thuẫn với `#W4296482`) và khăng khăng `"I'm sure it's #W2144641"`, khiến agent gọi `get_order_details` bị lỗi `order #W2144641 not found` và buộc phải `transfer_to_human_agents` (`raw_status = fail`). Đây là lỗi từ phía user simulator chứ không phải năng lực của agent.

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  | 100 |  |  | 47 | 0.47 | Total Gap |
| Reference (GV) | ref | ref | ref | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  | 100 |  |  | 0 | 0.0 | Residual |

![waterfall](reports/waterfall_gap.png)

Run 0 (Local) achieved pass^1=0.4300 vs Run 3 (Ref) pass^1=0.9000, a total gap of +47.00 pp (+47 passes). Factor attribution: Δ_Harness=+24 passes (+24.00 pp, 51.1% of gap); Δ_Simulator=+7 passes (+7.00 pp, 14.9% of gap); Δ_Model=+16 passes (+16.00 pp, 34.0% of gap). Fixing Harness is priority #1 because it accounts for the largest single-factor shift (+24 passes). The replication residual vs GV reference (0.9000) is +0 passes (+0.00 pp).

## 3. Dev baseline (Gate 3)
Metadata: domain/SHA = `tau2-bench-retail`/`7c1e4b9a2f05`, N = 45, k = 4, n = 4, simulator = `usersim-ref-2026-08-20`, config = {'harness': 'team', 'simulator': 'ref', 'model': 'team'}

| metric | value | 95% CI |
|---|---|---|
| pass^1 | 0.4722 | Wilson [0.4006, 0.545] |
| pass^4 | 0.3333 | bootstrap [0.2, 0.4667] |

pass^j curve: j=1: 0.472, j=2: 0.415, j=3: 0.372, j=4: 0.333

| unit economics | value |
|---|---|
| attempts (incl. retries) / trials / solved | 190 / 180 / 85 |
| target-agent cost, all attempts (USD) | 1.3636 |
| **cost per solved task (USD)** | 0.0160 |
| **latency per solved task (s)** | 25.89 |
| P50 / P95 latency of solved trials (s) | 12.62 / 19.39 |
| eval overhead — user simulator (USD) | 1.0714 |

### 5-bucket failure breakdown
| rank | bucket | count | share | leverage | priority_score |
|---|---|---|---|---|---|
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6631 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

'Other' share = 0.0% (gate: ≤ 15 %). Top-2 for sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE:
> 1. **Harness / Infra Error** (70 ca, chiếm 73.68%, `priority_score = 0.6631`):
>    - **Cách sửa trong N21:** Khắc phục cơ chế cắt ngắn output tool (`[truncated by harness]`) để agent nhận đủ thông tin đơn hàng/sản phẩm, bổ sung xử lý retry ổn định hơn cho lỗi hạ tầng (`429` / timeout) và tối ưu quản lý lượt hội thoại tránh chạm `max_turns`.
>    - **Chỉ số kỳ vọng cải thiện:** Giảm mạnh số ca `Harness / Infra Error` (từ 70 ca xuống gần 0), kéo `pass^1` (từ `0.4722`) và `pass^4` (từ `0.3333`) tăng rõ rệt, đồng thời giảm `latency_per_solved_task_sec` (`25.89s`) và `cost_per_solved_task_usd` (`$0.0160`).
> 2. **Tool Schema / Arg Error** (9 ca, chiếm 9.47%, `priority_score = 0.0663`):
>    - **Cách sửa trong N21:** Bổ sung hướng dẫn schema tham số rõ ràng và ví dụ chuẩn trong `system_prompt_team.md` (đặc biệt là cấu trúc `address` đủ 6 trường, định dạng `item_ids`/`new_item_ids`, `order_id`), kết hợp thông báo lỗi cụ thể ở harness để agent tự sửa ngay trong lượt kế tiếp.
>    - **Chỉ số kỳ vọng cải thiện:** Giảm số ca lỗi schema không tự phục hồi (từ 9 ca xuống ≤ 2 ca), góp phần tăng `pass^1` và `pass^4`.

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
