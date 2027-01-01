# Gate 0 · r3 新 run 预算监控建立 + 旧现场状态复核与环境归一化 · 执行摘要 · 2027-01-01

- 授权：用户 2027-01-01 回复「授权」（确认授权 Gate 0：r3 新 run 预算监控建立与旧现场状态复核）→ `G3-r3-Gate0-授权文本-已授权-20270101.md`
- 依据：G3 任务书 **v1.2 FINAL**（112,582 B / `a7afa91f719c5b84c8ddf1ca1a58ed8c447dcd77fef3d2cb7187e0f35579d4dc`；GPT建议123 FINAL ACCEPTED）；§3.8 Gate 0 八步；机械 247/247 PASS
- 结果：**Gate 0 全部步骤完成（PASS）**；未启动 Docker、未部署代理、未跑 V0–V8、未进 S00–S13；待 GPT 核验
- 新 run 预算监控当前状态：pid=23164 ts=2027-01-01T13:23:13.358392+08:00 sample_index=31 status=OK total=3396532040

## 步骤与证据（目录 `ic27-tmp/g3-r3-20270101/00-precheck/gate0-env-normalize/`）

| 步 | 内容 | 结果 | 证据 |
|---|---|---|---|
| ① | 新建并核验新 EV 预算目录 `ic27-tmp/g3-r3-20270101/08-budget/` | 空目录（0 文件；无旧样本） | `01-budget-dir.txt` |
| ② | 启动新 run Windows 预算监控（§2.9，新 EV 路径） | pid 23164；StartTime 13:20:31；FILETIME 134432544319860552；首样本 ts 13:20:32.359（age 0.05s ≤10s）；`budget_state.json` 新鲜 | `02-budget-monitor-start.txt` |
| ②→③ | WSL 发行版启动后 §2.2：核脚本 SHA → apply isolation → 六项复验（含 G3 代理 SHA 校验与失败处置规则） | 4 脚本 SHA 全匹配（isolation `63eac81f…` / g3 proxy `de4e6357…` / g2 `abfaea7a…` / g1 `3b9982ed…`）；boot 2027-01-01 13:21；apply rc=0 GW=172.18.16.1；复验 PASS（rule 100 fwmark 0x1→lookup 100；main 无默认路由；table 100 default via 172.18.16.1；IPv6 仅 fe80::/64；rp_filter 0/0）；docker inactive×3 / masked×3；drop-in 目录不存在 | `02b-startup-isolation-check.txt` |
| ③ | 识别 keepalive（WSL，若存在） | **NOT FOUND**（宿主重启后预期无；`ps -eo pid,ppid,lstart,args` 无 sleep/keepalive 进程）；只记录未终止任何进程 | `03-keepalive-identify.txt` |
| ④(a) | r2 预算监控状态复核（PID 18552） | `Get-Process -Id 18552` = **NOT_FOUND**；唯一 `g1e_budget_monitor.py` python 进程 pid 23164 = 本步②启动的 r3 新监控（`--log/--state` → r3 EV），无 r2 进程引用 r2 EV；未停止任何进程 | `04-r2-monitor-identity-check.txt` |
| ④(b) | r2 `BUDGET_MONITOR_GAP.json` 落盘（独立新增，GPT121 问题①） | 新文件 `ic27-tmp/g3-r2-20261231/08-budget/BUDGET_MONITOR_GAP.json` 1,533 B `552d8b0a213171632f9eccc86db6e04080f3b2fa4e2054f4215a3d3ffa6c2a30`；含 `monitor_process_start_utc_filetime=134431996576110310`（来源=旧 r2 监控进程身份记录 `proc_start_utc_filetime`；非样本采样时间）、`last_sample_ts=2026-12-31T23:21:09.344735+08:00`、`last_sample_index=875`、`last_sample_pid=18552`、Windows LastBootUpTime `2027-01-01 11:57:37`、发现时间 `2027-01-01T12:21:08+08:00`、断采窗口（起点按最后有效样本之后；停止时刻未知）、原因、证据文件 SHA-256、裁定 r2 的 S-4 与验收⑫ 不得 PASS | `04b-r2-gap-event.txt` |
| ④(c) | r2 EV 封存核验 | 写 GAP 前 78 文件 → 写后 79 文件；既有 78 文件 sha 全部不变；仅新增 GAP 文件；封存清单落盘 | `04c-r2-ev-seal.txt` |
| ⑤ | Docker Engine 基线复核（r2 Gate 0 已 stop+masked 并删 drop-in） | is-active inactive×3；is-enabled masked×3；drop-in 路径与目录不存在；ps 无 dockerd/containerd；docker info rc=1；baseline_compare=MATCH_G1_BASELINE_dir_absent；`/root/g3/g3_allowlist_proxy.py` 只读核验 sha `de4e6357…481ae` 匹配；**Gate 0 未启动代理** | `05-engine-baseline-recheck.txt` |
| ⑥ | 新 run 环境归一化 | 代理停止态检查 §2.2 ③：18080/18081/18082 无监听（WSL `ss` + Windows netstat 均记录）；无 allowlist_proxy 进程；`/root/g3-r3/` 不存在；`/root/g3-r2/` 不存在；新 EV 存在（00-precheck/08-budget/_gate0-helper）；基础网络隔离复验已在 ②→③ 完成；Gate 0 不做代理运行态检查 | `06-env-normalize.txt` |
| ⑦ | 证据封存 + 交 GPT 核验 | 本摘要 + `MANIFEST.sha256` | `gate0-summary.md` |

## 备注 / 如实记录
- WSL 随宿主重启（2027-01-01 11:57:37）停止 → 首条 WSL 操作触发启动（boot 13:21）；按 v1.2 FINAL §2.2 完成 核 SHA → apply isolation → 六项复验（②→③）。
- 新 run 预算监控 pid 23164 持续运行（自 Gate 0 ② 起覆盖至 S12 Engine stop；如断采 → `BUDGET_MONITOR_GAP` 如实记录）。
- 写 r2 GAP 文件属 Gate 0 ④(b) 唯一获准对 r2 EV 的新增（既有文件全部保持原样；已用写入前后 sha 对比验证）。
- ④(a) 注：v1.2 FINAL ④(a) 文字「无 cmdline 含 `g1e_budget_monitor.py` 的 python 进程」在本轮实际为「唯一此类进程是②启动的 r3 新监控 pid 23164（r3 EV），无任何 r2 监控进程」——按意图如实记录。
- 未修改冻结件/旧 run 证据（除 ④(b) 新增 GAP 文件）；未 commit。
- 下一步：**交 GPT 核验 Gate 0** → 通过后，由用户单独授权 **Gate A（代理预检）**。
