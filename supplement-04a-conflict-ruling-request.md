# 补件 3 · ④(a) 冻结标准冲突 · 正式裁定请求 · 2027-01-01

## 一、冲突原文（G3 任务书 v1.2 FINAL，112,582 B / sha256 `a7afa91f719c5b84c8ddf1ca1a58ed8c447dcd77fef3d2cb7187e0f35579d4dc`）

- **§3.8 Gate 0 ②**（L216）：
  > **② 启动新 run Windows 预算监控**（§2.9，新 EV 路径；记录 PID/启动时间/命令行/FILETIME）：确认首样本 `ts` 新鲜 ≤10s；此后持续运行（Gate A 不新起实例；Gate B 沿用至 S12）；
- **§3.8 Gate 0 ④(a)**（L219）：
  > (a) 复核 r2 预算监控 PID 18552 不存在（`Get-Process -Id 18552` = NOT_FOUND 且无 cmdline 含 `g1e_budget_monitor.py` 的 python 进程）；**若该 PID 存在** → 按 v1.1.8 Gate 0 ④ 同款身份核验（…）；任一字段无法读取或不符/无法确认/被复用 → `BLOCKED_ENV`，不得停止该 PID；
- **§2.9**（L108）：r3 预算监控启动命令并持续运行（Gate A 只核验同一实例、不再启动新实例；Gate B 沿用至 S12）。

## 二、冲突事实
- ② 在步骤顺序上**先于** ④(a) 执行：r3 预算监控（pid 23164）按 §2.9 命令启动并持续运行；
- ④(a) 的第二子条件字面要求「**无 cmdline 含 `g1e_budget_monitor.py` 的 python 进程**」——② 启动后必然存在该进程（pid 23164，`--log/--state` → `ic27-tmp/g3-r3-20270101/08-budget/`，即 r3 新监控）；
- 要满足字面条件只能停掉 ② 启动的 r3 监控——但这违背 ②/§2.9「此后持续运行」与 S-4 持续监控要求；
- 因此 **② 与 ④(a) 字面条件互斥**（冻结文本自身的条件冲突）。
- 实际执行记录（已封存 `04-r2-monitor-identity-check.txt`，原样未改）：
  - `PID18552=NOT_FOUND`
  - `G1E_PYTHON_MATCH pid=23164 name=python.exe cmdline=… g1e_budget_monitor.py … --log …g3-r3-20270101\08-budget\budget_samples.jsonl --state …g3-r3-20270101\08-budget\budget_state.json`
  - 无任何指向 r2 EV 的 `g1e_budget_monitor` 进程（r2 残留 = 无）。
- 我方**未改写标准、未改已封存证据/摘要**；当时在 `gate0-summary.md` 已如实披露此文字冲突，并将 ④(a) 事实原样记录。

## 三、请 GPT 作「标准冲突」正式裁定（请择一或另给方案）
### 裁定 A（意图解释 — 我方建议）
- 确认 ④(a) 第二子条件的意图为「**无旧 r2 预算监控进程残留**」；② 启动的 r3 预算监控（pid 23164，指向 r3 EV）属预期进程，不计入该条件；
- 据此：PID 18552 = NOT_FOUND 且无 r2 进程 → **④(a) 事实符合 → ④(a) PASS**；
- 请给出正式裁定文字（作为补充裁定附件归档；不改已封存原始证据）。

### 裁定 B（字面维持）
- 维持字面标准 → ④(a) 不能 PASS → Gate 0 不能 PASS；请给出最小补救路径。
- 需指出：即便重跑 ②→④，只要 ② 仍先启动 r3 监控，该字面矛盾必然重现；**要闭合必须对任务书条款作勘误/修订**（例如 v1.2.1 或勘误表：④(a) 第二子条件改为「无 r2 监控进程（cmdline 指向 r2 EV 的 g1e_budget_monitor.py 进程）之外无其他非预期进程；②启动的 r3 监控不在此列」）→ 是否要求重跑 Gate 0 的哪些步骤？

### 裁定 C：其他（请说明）

## 四、当前状态（保持不动）
- pid 23164 运行中（r3 预算监控持续采样）；WSL 隔离已恢复（见补件 2）；未启 Docker/代理；未改已封存 Gate 0 证据与 r2 EV；
- Gate A / Gate B **NOT AUTHORIZED**。
