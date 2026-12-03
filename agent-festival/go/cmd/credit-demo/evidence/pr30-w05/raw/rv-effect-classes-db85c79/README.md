# PR #70 修复前对照：撤权拒绝、落账失败、授权成功三组（2026-12-03，`db85c79`）

要求（[xingchao 11-30，#27](https://github.com/chaosxingxc-orion/agent-hub-alpha/issues/27#issuecomment-7280606519)）：在同一正式入口分别注入撤权拒绝、落账失败，并保留授权成功对照。检查即时响应、重启后状态、审计原因和外部发送数。
- 明确拒绝时为零发送；
- 写入失败时保留技术错误、按持久事实恢复；
- 已有远端发送而结果未知时只查询原请求。

回填修复 SHA、三组结果和接收环境后再接收 #70。

本目录是**修复前**在 `db85c79` 上的三组结果，修复提交后用同一脚本复跑。

## 环境

| 项目 | 内容 |
|---|---|
| 代码 | PR #70 头 `db85c79fb96a51304ca3d423565852a0bcd849bf` |
| 镜像 | credit `f251268d29188c0e`（`db85c79` 原样构建）；撤权组用 credit `b4ab52b1d6119fe7`（同源，只删 `credit.apply/execute`）；orchestrator `a22cf20c3fdf`、professional `d382af7d0050`（`bc03eb2`） |
| 部署 | WSL2 Ubuntu 24.04 + Docker Desktop，独立项目 `agent-hub-db85`（credit 127.0.0.1:5394），真实 RDC/Gateway 和三个专业 Agent |
| 数据与模型 | 合成授信案例 C006；glm-5-2-260617 |
| 负责人与时段 | W05 xierongqiag2015，脚本驱动；2026-12-03 15:12:04—15:20:21（+08:00） |
| 入口 | 三组都经编排器调用 `/exec/effect`（`submit` 节点，credit-submitter，`run_if` judge 含 `DECISION=GRANT`），规划、批准、恢复与插件同入口 |
| 场景 | `scripts/w05_rd_extra.py rv-effect-classes` |

## 注入方法

- **A 授权成功**：保有授权，跑到模拟银行回执。
- **C 落账失败**：judge 已采纳、report 在远端 writer 执行时停止编排器。把该任务的 `runs/R4/adopt.jsonl` 移到旁边，原位置放一个同名目录：内存中的采纳状态机保持不变，只是派发时追加账本读文件失败。手法与仓库存储故障脚本用 `state.json` 同名目录占位相同。恢复编排器，`submit` 调 `/exec/effect`。随后删除占位目录、放回原文件，重启 credit。
- **B 撤权拒绝**：同样停在派发前，credit 换成不含 `credit.apply` 的镜像后恢复，与 `rv-effect-revoke` 相同。

## 结果

| 项 | A 授权成功（R3） | C 落账失败（R4） | B 撤权拒绝（R5） |
|---|---|---|---|
| `/exec/effect` 即时响应 | 200 | **400 INVALID_REQUEST** “dispatch rejected: ledger append failed: read /data/runs/R4/adopt.jsonl: is a directory” | 400 INVALID_REQUEST “dispatch rejected: live grant set no longer covers the grants pinned at decision time (revocation check, 14-A4)” |
| `submit` 节点（状态记录与 `/api/graph`） | done | **failed /“派发被拒”** | failed /“派发被拒” |
| 任务 | done | failed | failed |
| 采纳账本 | adopted → effect/dispatched → effect/completed | 只有 adopted（派发事件没写进去） | adopted → control/rejected（14-A4） |
| 状态中的 replay 步骤 | adopt、dispatch、mark_completed | **adopt、dispatch**（账本里没有对应事件） | adopt、dispatch |
| 银行回执 | approved（br-c006-r3，50000） | 无 | 无 |
| 外部发送（代理 / Gateway 审计 SendMessage） | 5 / 5（任务全程） | 注入后 **0 / 0**；report 只按原远端任务查询 1 次 | 撤权后 **0 / 0**；同样只查询 1 次 |
| 重启 credit 后 | done，不变 | failed /“派发被拒”，且启动对账标记 `RECONCILIATION_REQUIRED / LEDGER_SNAPSHOT_MISMATCH / FLAGGED`（`disposition-0dd9a558.json`） | failed /“派发被拒”，无对账标记 |
| 之后 `/api/resume` | — | **409**（任务已不在等待状态） | 409 |

## 结论（修复前）

1. **证实 xingchao 的问题**：落账失败与撤权拒绝，在即时响应（都是 400 INVALID_REQUEST、“dispatch rejected”）、节点状态和文案（都是 failed /“派发被拒”）上完全相同。只有最终输出的原文和账本内容能区分。
2. **落账失败没有按持久事实恢复的路径**：账本只有 adopted，实际一次都没派发，但任务已 failed，`/api/resume` 返回 409。
3. **状态与账本分叉**：`Effect()` 在判断 `Dispatch` 结果之前，就把 `dispatch` 写进状态的 replay 步骤。落账失败时账本没有派发事件，重启后启动对账判为“采纳账本与快照操作序列不一致”。撤权组账本有 control/rejected，与状态一致，所以没有标记。
4. 两组的外部发送都是 0，没有银行申请。

“已有远端发送而结果未知只查询原请求”这一条，本次三组没有覆盖：模拟银行的结果未知情形在 credit 进程内，与 Agent Bus 无关。远端 Agent 调用的同类情形见 `../rq-accepted-no-final-bc03eb2`。

## 文件

- `rv-effect-classes-1796282006.json`：三组各阶段的状态、`/api/graph` 投影、账本、即时响应、重启前后、窗口计数、检查结果。
- `R3-adopt.jsonl`、`R4-adopt.jsonl`（已放回的原文件）、`R5-adopt.jsonl`：三组采纳账本原文。
- `disposition-0dd9a558.json`：重启后对 R4 的启动对账处置记录。
- `fault-events.jsonl`、`gateway.log`（主体标识已脱敏）、`credit.log`、`orchestrator.log`（含两条 400 原文）、`run.log`、`scenario.out`。
- `run/`：构建、运行脚本与镜像覆盖配置。
