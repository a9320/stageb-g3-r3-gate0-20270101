# 补件 1 · Gate 0 ③ keepalive — PID 310 的身份、脚本内容与调用关系 · 2027-01-01

## 一、原始 ps 输出中的 PID 310（原样摘录自已封存 `03-keepalive-identify.txt`；未改原件）

```
    308       2 Fri Jan  1 13:21:45 2027 /init
    309     308 Fri Jan  1 13:21:45 2027 /init
    310     309 Fri Jan  1 13:21:45 2027 bash /mnt/d/desk-top/NVIDIA DGX Spark黑客松/ic27-tmp/g3-r3-20270101/_gate0-helper/wsl_step3_keepalive.sh
    311       2 Fri Jan  1 13:21:45 2027 /bin/login -f
    364     311 Fri Jan  1 13:21:45 2027 -bash
    387     310 Fri Jan  1 13:21:45 2027 ps -eo pid,ppid,lstart,args
-- grep sleep/keepalive --
    310     309 Fri Jan  1 13:21:45 2027 bash /mnt/d/desk-top/NVIDIA DGX Spark黑客松/ic27-tmp/g3-r3-20270101/_gate0-helper/wsl_step3_keepalive.sh
```
（完整原文见 `04-evidence/03-keepalive-identify-excerpt.txt`。）

## 二、PID 310 的脚本内容（`wsl_step3_keepalive.sh`）
- 路径：`ic27-tmp/g3-r3-20270101/_gate0-helper/wsl_step3_keepalive.sh`（ZCode 执行用 helper，位于 `_gate0-helper/`，**不在**已封存证据目录 `00-precheck/gate0-env-normalize/` 内）
- 字节数：**425 B**；sha256：`4a19fe301024ee09d373d073e707d8a876799060043577edf7512e1f328b09f0`；mtime：`2027-01-01 13:21:34.015947 +08:00`
- 全文：
```bash
#!/bin/bash
echo "== Gate 0 step 3: identify keepalive (WSL) =="
date '+%Y-%m-%dT%H:%M:%S%z'
echo "-- ps -eo pid,ppid,lstart,args --"
ps -eo pid,ppid,lstart,args
echo "-- grep sleep/keepalive --"
ps -eo pid,ppid,lstart,args | grep -Ei 'sleep|keepalive' | grep -v grep || echo none
echo "-- systemd running timers/services hint --"
systemctl list-timers --all --no-pager 2>/dev/null | head -5 || true
echo "== step 3 done =="
```
- 行为：**只读**（date / ps / grep / `systemctl list-timers` / head）。不写文件、不 kill 进程、不启动或停止任何服务、不接触 docker/containerd 或任何代理。执行完毕立即退出。

## 三、调用关系（ZCode 执行 Gate 0 ③ 的命令）
- ZCode 在 Windows Git Bash 中执行（2027-01-01 13:21:4x）：
  `MSYS_NO_PATHCONV=1 wsl -d bench-pilot-disposable -e bash "/mnt/d/desk-top/NVIDIA DGX Spark黑客松/ic27-tmp/g3-r3-20270101/_gate0-helper/wsl_step3_keepalive.sh" > ".../00-precheck/gate0-env-normalize/03-keepalive-identify.txt" 2>&1`
- 进程链（来自原始 ps 输出）：`/init 308 (ppid 2)` → `/init 309 (ppid 308)` → `bash 脚本 310 (ppid 309)` → `ps 387 (ppid 310)`。这是 `wsl -d <distro> -e bash <script>` 的标准 interop 启动链；310 即该次命令的脚本进程自身，随脚本结束而退出。
- 为什么 grep 命中 310：grep 模式 `sleep|keepalive` 匹配脚本文件路径名中的 `keepalive` 子串（`wsl_step3_keepalive.sh`）；命中对象是 grep 的父 bash 进程（即脚本本身），不是常驻进程。
- 是否会自动重启 Docker：**否**。它是 ZCode 为执行步骤③临时启动的只读辅助脚本；非服务、非定时任务、非看门狗；不拉起/重启 docker/containerd；瞬时存在（同分钟 13:21:46 下一条命令的 ps 已无 310）。

## 四、事后只读复核（2027-01-01 13:44，补充核查）
- 见 `04-evidence/wsl_post_gpt124_check.txt`：`ps -eo pid,ppid,lstart,args | grep -Ei "sleep|keepalive" | grep -v grep` → **none**；`ps -p 310 …` → 无该进程（已退出）。
- 结论：当前无任何 sleep/keepalive 常驻进程。

## 五、结论（供 GPT 裁定）
- PID 310 = Gate 0 ③ 的只读 helper 脚本（瞬态、已退出），**不是** keepalive，也不涉及 Docker。
- 排除 310 后，步骤③「识别 keepalive（若存在）」的实际发现：**无任何 keepalive**（与宿主重启后预期一致）。
- 请 GPT 裁定：是否接受 ③ = 通过（keepalive 实际 NOT FOUND；PID 310 已识别为 helper 脚本）。
