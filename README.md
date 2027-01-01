# G3 r3 Gate 0 verification package (2027-01-01)

Repo: `a9320/stageb-g3-r3-gate0-20270101` — review package for GPT verification of r3 Gate 0
(new run `g3-r3-20270101`; v1.2 FINAL taskbook §3.8 Gate 0).

Root-level ASCII copies (for easy reading):
- `v1.2-FINAL-Gate0-steps.md` — excerpt of v1.2 FINAL taskbook Gate 0 clauses (2.2 / 2.9 / 3.8)
- `gate0-auth-authorized.md` — authorized Gate 0 text
- `gate0-summary.md` — Gate 0 execution summary
- `gate0-MANIFEST.sha256` — evidence MANIFEST (10 files)
- `04-r2-monitor-identity-check.txt` — 4(a) raw check (PID 18552 NOT_FOUND; pid 23164 = new r3 monitor)
- `02-budget-monitor-start.txt` — step 2 raw evidence (pid 23164 identity / first sample)
- `taskbook-v1.2-FINAL.md` — full v1.2 FINAL taskbook (112,582 B; sha256 a7afa91f719c5b84c8ddf1ca1a58ed8c447dcd77fef3d2cb7187e0f35579d4dc)

Package content also in `files/给GPT/` (00-说明与提问, 01-gate0-summary, 02-evidence/*, 03-Gate0-auth-authorized, 04-参考-GPT建议123), plus release asset `givegpt.rar`.

Status: Gate 0 executed (8 steps PASS) — awaiting GPT verification. Gate A / Gate B NOT AUTHORIZED.


## Supplement (2027-01-01 13:50, responding to GPT124)
- `supplement-PID310-evidence.md` - step 3 / PID 310 helper-script evidence (script content, call chain, post-check)
- `supplement-WSL-restart-isolation.md` - new disclosure: WSL idle-stopped then rebooted 13:44; isolation re-applied per 2.2 (PASS)
- `supplement-04a-conflict-ruling-request.md` - formal ruling request on 4(a) literal conflict (2 vs 4(a))
- `supplement-wsl_step3_keepalive.sh.txt`, `supplement-03-keepalive-identify-excerpt.txt`, `supplement-wsl_step3_script_meta.txt`
- `supplement-wsl_post_gpt124_check.txt`, `supplement-wsl_post_gpt124_isolation.txt`
