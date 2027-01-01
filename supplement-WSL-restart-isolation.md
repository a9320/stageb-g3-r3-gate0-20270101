# 补件 2 · 新披露：WSL 空闲停止 → 13:44 重启 → §2.2 隔离已重新应用 · 2027-01-01

## 一、事件
- Gate 0 期间 WSL 发行版 `bench-pilot-disposable` 首次启动于 **13:21:43**（Gate 0 ②→③ 完成 SHA→apply isolation→六项复验 PASS；当时 isolation 生效）。
- Gate 0 结束时无 keepalive（③ 实际 = 无 keepalive；宿主重启后预期如此）。
- **Gate 0 完成后、GPT124 到达前（13:22–13:44 间），WSL 因空闲自动停止**（无 keepalive → WSL 空闲终止；具体停止时刻无证据精确记录）。
- **13:44 的补充只读检查命令触发 WSL 再次启动（boot 13:44:12）** → 重启后隔离规则丢失。
- 我方立即按 v1.2 FINAL §2.2 执行：核脚本 SHA → `g1c_apply_isolation.sh` → 六项复验 → **PASS（隔离已恢复）**。

## 二、重启后、apply 前的实测状态（证明隔离丢失）
来自 `04-evidence/wsl_post_gpt124_isolation.txt`：
- `ip rule show`：`0: local / 32766: main / 32767: default`（**无 `100: from all fwmark 0x1 lookup 100`**）
- `ip route show`：`default via 172.18.16.1 dev eth0 proto kernel` + `172.18.16.0/20 …`（**出现默认路由**；隔离期应无默认路由）
- `ip route show table 100`：`Error: ipv4: FIB table does not exist.`

## 三、§2.2 重新应用（13:44:42 起）
- 脚本 SHA 4 个全匹配：`g1c_apply_isolation.sh` `63eac81f…` / `g3_allowlist_proxy.py` `de4e6357…` / `g2` `abfaea7a…` / `g1` `3b9982ed…`
- `bash /root/g2/g1c_apply_isolation.sh` → `isolation_applied GW=172.18.16.1 DEV=eth0` / `apply_rc=0`
- 六项复验 PASS（apply 后）：`ip rule` 含 `100: from all fwmark 0x1 lookup 100`；`ip route` 无默认路由（仅 `172.18.16.0/20 … scope link`）；table 100 `default via 172.18.16.1 dev eth0`；IPv6 仅 `fe80::/64`；rp_filter all/eth0 = 0/0
- Docker 基线不变：is-active inactive×3；is-enabled masked×3；`/etc/systemd/system/docker.service.d` 不存在
- **未启动 Docker Engine；未部署/启动代理；未修改已封存 Gate 0 证据；r2 EV 未动。**

## 四、说明 / 影响
- 该重启由「GPT124 后的补充只读检查命令（`wsl -e bash -c 'ps …'`）」触发，非意图操作；发现后按 §2.2 立即补齐，无其他 WSL 操作在 apply 前执行（补充检查本身仅 `ps`/`uptime` 只读）。
- 该事件属于 Gate 0 完成**之后**的环境事件，不改变已封存 Gate 0 证据（13:21 boot 时的 isolation PASS 记录保持原样）。
- 影响提示：因为无 keepalive，WSL 之后再空闲仍可能停止 → 后续 Gate A 开始前若 WSL 已停止，首条 WSL 操作必须按 §2.2 重新 核 SHA → apply → 复验。
- 证据：`04-evidence/wsl_post_gpt124_check.txt`（13:44:16 只读检查；boot=13:44）、`04-evidence/wsl_post_gpt124_isolation.txt`（before/apply/verify 全文）。
