# Snappi Testcase Troubleshooting Guide – Supermicro SSE-T8164 (sonic-supermicro branch)

## Summary

This guide collects the issues found and fixed while bringing the snappi-based SONiC test suite (PFC, PFCWD, ECN, BGP, LACP, reboot, RoCEv2, packet trimming) up on a Supermicro 800G switch running Broadcom Enterprise SONiC, driven by a Spirent STC / Viavi TestCenter traffic generator. Most problems fall into a few themes:

* **Platform differences** – Enterprise SONiC lacks or changes some commands and config tables (`config apply-patch`, `macsec`, Cisco-only `npu voq` counters, `config reload -f`, PFCWD defaults, frrcfgd BGP keys), so tests need guards or fallbacks.
* **Traffic generator behaviour** – at 800G the generator overshoots packet counts, and STC/Viavi TC has its own rules for durations, DSCP lists, RoCEv2 peers and QP numbering.
* **Framework and teardown** – config reload timeouts, closed generator sessions causing link-down on restore, and fixtures shared across many tests.
* **Test bugs** – wrong stat compared (TX vs TX), wrong tolerance scaling, stale config left between runs.

Target testbed: **Supermicro SSE-T8164** (Broadcom Enterprise SONiC 4.5.1, 800G), DUT `sonic-s6100-dut1`, TGEN chassis `snappi-sonic` (Spirent STC / Viavi TC via snappi/OTG gRPC).

How to use: find your **symptom** → read the **root cause** → apply the **fix**.

## Status of each fix in this repo (`example/sonic_snappi`)

Every section below is split into two tables:

* **Available in this repo** – the fix is already present in the `example/sonic_snappi` copy of the tests.
* **Not available in this repo** – the fix exists only on the sonic-mgmt `sonic-supermicro` branch (or is outside `example/sonic_snappi`, e.g. `ansible/`). Use the commit id to fetch it.

Classification was done by searching this repo's source for each fix; rows with a partial or older variant of a fix are listed as not available.

**Getting a missing fix from sonic-mgmt**

```bash
cd <path>/sonic-mgmt
git checkout sonic-supermicro
git show <commit>                          # full diff of one fix
git show <commit> -- <file>                # diff of one file only
# copy the changed files into example/sonic_snappi/<same path under tests/> and review
```

The commit ids refer to the `sonic-supermicro` branch of sonic-mgmt. Several commits touch many files, so apply only the hunks you need.

---

## 1. Testbed / inventory / setup

### Available in this repo

| Symptom | Root cause | Fix / where | sonic-supermicro commit |
|---|---|---|---|
| `snappi-sonic` chassis listed as fanout → `pytest.fail` in `create_or_get_fanout` | `os_type == 'snappi'` not handled | Return `None` for snappi like ixia (`tests/conftest.py`) | `d818d96c6` |
| `SnappiFanoutManager.get_ports()` returns empty list | `ManagementIp` has CIDR (`10.220.50.48/32`), breaks `\|` field split | Strip prefix in `snappi_helpers.py` | `d818d96c6` |
| Peer chassis not discovered | `get_peer_snappi_chassis` filtered only `ixia`/`stc` | Added `snappi` to name filter (`common_helpers.py`) | `d818d96c6` |
| Non-contiguous fanout slot numbers → `IndexError`; `<SonicAsic N>` token in CLI | Used `port_id-1` index; stored ASIC object not namespace | Sequential `enumerate`; store `asic.namespace` | `1b46cfb8c` |
| Link speed unknown (10/25/40/200/800G skipped) | `speed_type` dict incomplete | Added speeds incl. 800G | `1b46cfb8c` |

### Not available in this repo (get from sonic-supermicro)

| Symptom | Root cause | Fix / where | sonic-supermicro commit |
|---|---|---|---|
| `prio_dscp_map` is None / tests error | Guard required exactly 1 DSCP→TC profile | Use first profile; tests now `pytest_require` and skip cleanly | `d818d96c6` |
| `ImportError: ConfigDBConnector` in `sonic_basic_facts.py` | Newer SONiC doesn't export it from `swsscommon` | Fallback to `sonic-cfggen` subprocess | `d818d96c6` |
| `get_platform_info` AttributeError | Old `sonic_py_common` | Fallback to `get_platform_and_hwsku()` + `get_num_npus()` | `d818d96c6` |
| YANG validation error: `No such command apply-patch` | Vendor build lacks `config apply-patch` | Skip gracefully (rc=2) in `yang_utils.py` / `yang_validate()` | `d818d96c6`, `354664ab0` |
| `Did not find port for 'Ethernet1'` in `conn_graph_facts` | `port_utils.py` had no mapping for hwsku `Supermicro_sse_t8164` (fallback = every 4th port) | Added 64 ports × 8 lanes sequential mapping (`ansible/module_utils/port_utils.py`) | `de11d62eb`, `3c1ad48b1` |
| `--skip_yang_validation` rejected | Arg deprecated | Use `--skip-yang` in `testbed.yaml` | `d818d96c6` |
| `Need Minimum of 2 ports … got:2` misleading skip | Hardcoded "2" | Message now shows computed required count | `76682e678` |
| Fixture `is_pfc_enabled not found` on 30+ snappi test files | Dead fixture param on `snappi_testbed_config` | Removed the param (fix at source, no per-file imports) | `c470ae7fe` |
| `KeyError 'port_id'` in `__l3_intf_config`; long API calls time out | `snappi_ports` dicts lack `port_id`; 300 s timeout | Track `(index, port)` pairs; `request_timeout` 300→1200 | `87e552fec` |
| Mixed 100G/800G fanout fails "all same speed" assert | Shared fixture assumes uniform speed | New `snappi_testbed_config_multi_speed` fixture (one Layer1 per speed group); used only by asymmetric trimming | `de11d62eb` |

## 2. Config reload / teardown (framework level)

### Available in this repo

| Symptom | Root cause | Fix | sonic-supermicro commit |
|---|---|---|---|
| Teardown ERROR: ports never come up (480 s wait) | On TGEN testbeds, module-scoped `snappi_api` closes the Spirent session first → DUT ports link-down; custom buffer profiles also fail YANG | `restore_config_db_and_config_reload(tbinfo=…)`: detect TGEN via `ptf_image_name` (`docker-stc-api-server`/`docker-keysight-api-server`) and pass `check_intf_up_ports=False, yang_validate=False` | `76682e678` |
| Teardown fails on `syseepromd/thermalctld/sensord` bounce | Auto-restart daemons flap after reload | `exclude_processes` param for `wait_critical_processes` | `354664ab0` |
| `config reload -f` rc=2 | Enterprise SONiC 4.5.x rejects `-f` | Drop `-f` (or `module_ignore_errors=True`) | `1b46cfb8c`, `d479e3b5d` |
| `AttributeError: 'GrpcApi' has no '_ixnetwork'` (CRC check) | IxNetwork-only stat view | `hasattr(api,'_ixnetwork')` early return | `0b85506cb` |

### Not available in this repo (get from sonic-supermicro)

| Symptom | Root cause | Fix | sonic-supermicro commit |
|---|---|---|---|
| Warning "redistribute connected failed" after every reload | FRR needs >60 s to start on physical DUT; single shot | `wait_until` poll 10 s up to 120 s (`config_reload.py`) | `0b85506cb` |
| `Yang validation failed after config_reload` during restore | Hardcoded 120 s timeout | `yang_validate_timeout` (default 300, conftest restore 600) | `0b85506cb` |
| `db_migrator FileNotFoundError config_db_version_registry.json` on reboot tests | File absent on this platform | Create minimal registry before reboot/reload (`snappi_tests/files/helper.py`) | `8796dfd8d` |
| `RunAnsibleModuleFail: No such command macsec` in non-MACsec tests | `clear_macsec_counters` called unconditionally | Guard with `if ptype`; `module_ignore_errors=True` | `0b85506cb` |

## 3. PFC tests

### Available in this repo

| Symptom | Root cause | Fix | sonic-supermicro commit |
|---|---|---|---|
| m2o fluctuating lossless: traffic hits lossy TC, bypasses PFC | Used TC number as DSCP | Use `prio_dscp_map[...]` DSCP(s) | `f5e4d268e` |
| m2o drop% assertion (~8 %) fails | Hardcoded expectation | Derived from offered load: `0 < drop ≤ theoretical_max+2` | `f5e4d268e` |

### Not available in this repo (get from sonic-supermicro)

| Symptom | Root cause | Fix | sonic-supermicro commit |
|---|---|---|---|
| Packet-count check fails by ~6–7 % with zero real loss at 800G | TGEN ramp-down delivers extra frames; fixed 5 % tolerance too tight | `speed_adjusted_tolerance()` scales above 400G (cap 10 %); used in `run_pfc_test` | `8796dfd8d`, `f5e4d268e` |
| STC `TableModifier` creation failure | Passed list of DSCPs | Use first DSCP only for test/background flows (`traffic_generation.py`) | `8796dfd8d` |
| Traffic lost right after pfcwd stop | Stale PFC counters / queues still paused | `pfcstat -c` + 1 s sleep after stopping pfcwd (`qos_fixtures.py`) | `8796dfd8d` |
| `ValueError` on `bg_prio_list.remove(lossy_prio)` | Prio not in list | Filtering list-comprehension | `f5e4d268e` |
| Warm-reboot lossless test skipped | skip tied to sonic-utilities#3969 | Skip removed (fix merged) | `d8b3c9285` |

## 4. PFCWD tests

### Available in this repo

| Symptom | Root cause | Fix | sonic-supermicro commit |
|---|---|---|---|
| m2o/a2a: PFCWD sometimes never triggers | Storm duration had zero margin | `+0.1 s` margin | `c97b5db0b` |
| Data Flow 2 shows spurious loss in basic test | Egress backlog still draining after RESTORED | Margin scaled by `len(prio_list)` | `354664ab0` |

### Not available in this repo (get from sonic-supermicro)

| Symptom | Root cause | Fix | sonic-supermicro commit |
|---|---|---|---|
| `TypeError: NoneType / float` | `pfcwd start_default` doesn't write poll/detect/restore to config_db on Enterprise SONiC 4.5.1 | Default to **200 ms** + warning (`pfcwd_basic_helper.py`) | `2715e61d5` |
| m2o: false failures with zero loss (tx==rx) | TGEN overshoot up to +16.6 % bg / +12.8 % test flow on ~2 s flows; `int()` truncation of rates | Keep floats; `pfcwd_m2o_speed_adjusted_tolerance()` (20 % @800G, local to m2o helper) | `c97b5db0b` |
| Runtime-traffic expected rate too low | Subtracted warm-up % wrongly | `data_flow_rate_percent = 100/len(rows)` | `76682e678` |
| **a2a on Spirent STC / Viavi TC hangs or storm too short** | Viavi TC needs one duration mode per port and ignores `fixed_packets` for storm | New `pfcwd_a2a_stc_helper.py`: fixed_packets/pps, software-timed storm (storm+2 s), `__call_with_timeout` (60/30/600 s) and `finally` stop-all-flows | `13c97aed2` |

## 5. ECN tests

### Available in this repo

| Symptom | Root cause | Fix | sonic-supermicro commit |
|---|---|---|---|
| `RunAnsibleModuleFail` on `show platform npu voq queue_counters` | Cisco-8000-only CLI | Non-Cisco path reads `COUNTERS_DB` via `sonic-db-cli … COUNTERS_QUEUE_NAME_MAP`; baseline dict emulates `clear=True` | `76682e678` |
| `KeyError` in `verify_ecn_counters*` | Only ECN-marked stat fetched | Read all four SAI queue stats (PACKETS, DROPPED, WRED_DROPPED, WRED_ECN_MARKED) | `5a77a3769` |
| Skip "single-asic" from `get_fabric_mapping` | Called unconditionally | Gate on `is_bp_fabric_ecn_check_required` | `5a77a3769` |
| `ImportError get_npu_voq_queue_counters` | Function moved to `ecn/files/helper.py`; generic one in `files/helper.py` always runs Cisco CLI | Import from `ecn.files.helper` | `5a77a3769`, `3c1ad48b1`, `735929773` |

### Not available in this repo (get from sonic-supermicro)

| Symptom | Root cause | Fix | sonic-supermicro commit |
|---|---|---|---|
| ECN marking tests skipped on Supermicro | Mark condition `asic_type not in [cisco-8000]` | Changed to `asic_type in [vs]` (`tests_mark_conditions.yaml`) | `76682e678` |
| `test_ecn_multi_lossless_prio` skipped | `is_cisco_device()` skip | Removed | `5a77a3769` |

## 6. BGP / convergence / LACP / reboot

### Available in this repo

| Symptom | Root cause | Fix | sonic-supermicro commit |
|---|---|---|---|
| Session Established but routes dropped | FRR `ebgp-requires-policy` default | `ebgp_requires_policy = "false"` | `d8b3c9285` |
| False "not converged" at ~95 M fps | Fixed 500 fps tolerance < sampling skew | 0.1 % of tx rate (floor 5000 fps); settle 40→90 s | `d8b3c9285`, `085cbc8fd` |
| Link-flap tests always pass despite outage (up to ~90 s) | `rx_frate` appended `frames_tx_rate` (TX vs TX) in both LACP helpers | Use `frames_rx_rate`; 1 % tolerance; reset lists per iteration; copy `port_names` list; report `max_rate_diff_percent` | `c8b365b5f`, `0bf5fe9ed` |
| `NameError ipaddress` | Missing import | Added in `common_helpers.py` | `d8b3c9285` |

### Not available in this repo (get from sonic-supermicro)

| Symptom | Root cause | Fix | sonic-supermicro commit |
|---|---|---|---|
| No `router bgp` on DUT / bgpd not started (frrcfgd) | Missing `BGP_GLOBALS.default.local_asn`; `DEVICE_METADATA.localhost.bgp_asn` = factory ASN | Set both to `DUT_AS_NUM` | `1b46cfb8c`, `d8b3c9285` |
| Neighbors ignored | frrcfgd needs VRF-qualified keys `default\|<ip>`, string ASN, `BGP_NEIGHBOR_AF` rows | Populate accordingly | `1b46cfb8c` |
| `PortChannel already exists` on consecutive runs | Stale PCs; cleanup built after creation | Idempotent cleanup before create | `1b46cfb8c`, `d8b3c9285` |
| Neighbor sessions blocked | Configured on ports without PortChannel | Only `tgen_ports[:port_count]` | `d8b3c9285` |
| intfmgrd stalls, bgpd won't start | Loopback0 IP entries on this platform | Clear `LOOPBACK_INTERFACE` | `1b46cfb8c` |
| Loopback IP add fails (reboot test) | Loopback0 not created | `config loopback add Loopback0` first; PC1 IPv6 /64→/126; v6 routes 3000→200 | `d479e3b5d` |
| Loss threshold 100× too small | `is_traffic_converged` divided fraction by 100 again | Fixed in `snappi_helpers.py` | `d8b3c9285` |
| Partial config leaks into next test | Cleanup skipped on exception | `try/finally cleanup_config()`; guard `multipath==1` divide | `085cbc8fd` |
| Link-flap behaves oddly | `location_preemption=True` | Commented out (LACP, BGP) | `c8b365b5f`, `d8b3c9285` |
| xfail masking BGP tests | Stale xfail entries | Removed after fixes | `d8b3c9285` |

## 7. RoCEv2 (Spirent STC backend)

### Available in this repo

| Symptom | Root cause | Fix | sonic-supermicro commit |
|---|---|---|---|
| STC rejects config (can't resolve destination QP) | Needs exact device/peer/QP | Mirror each sender's QPs onto its receive peer | `4e06bb414` |
| Opcode errors | STC supports only `write` for RC | `rocev2_verb="write"`; separate `ib_mtu` | `4e06bb414` |
| Crash on IxNetwork-only stat views/SaveConfig | Not on STC | `hasattr(api,"_ixnetwork")` guards | `4e06bb414` |
| `show queue counters --json` unsupported | Image lacks flag | Parse plain text | `4e06bb414` |
| Shared DUT left with WRED half-disabled | Partial failure | Roll back already-disabled queues | `4e06bb414` |
| `message_fail` NaN → check removed, later restored | Older STC leaves NaN; newer OTG populates | Re-enabled | `4e06bb414`, `de0e78645` |
| Lossless sender ignores PFC pause on DSCP 3 | STC behaviour | Pin DSCP Q3→26, Q4→34 and verify TC on DUT | `7662873fb` |
| 3 senders per Rx unsupported (older build) → 2:1 workaround | STC mirrored-peer cap | Newer STC/OTG build: restored 3:1 (≥4 ports) | `36584672a`, `7e6c4b6c2` |
| No ACK / ECN-CE / CNP for some return QPs | Non-consecutive Rx QP numbers (213/233/240/241) outside QpStart/QpCount range | Consecutive numbering from `(rx+1)*100+13` | `8d6ed221f` |
| New tests | DCQCN 3:1 incast at 100 % line rate checks ACK/CNP vs DUT Q6/Q5 counters | `test_rocev2_dcqcn_congestion_ai.py` | `a9f89b920` |

### Not available in this repo (get from sonic-supermicro)

| Symptom | Root cause | Fix | sonic-supermicro commit |
|---|---|---|---|
| Stopped traffic falsely reported | Empty per-QP stats | Not "stopped" when stats empty | `4e06bb414` |

## 8. Packet trimming

### Not available in this repo (get from sonic-supermicro)

* `packet_capture.IP_V6_CAPTURE` AttributeError → use `IP_CAPTURE` (commit `de11d62eb`). The packet-trimming tests and helper are not in `example/sonic_snappi`.
* **Known platform limitation:** Enterprise SONiC 4.5.1 has no switch-trimming CLI/feature, so asymmetric trimming still fails after setup is fixed. Not fixable in test code.


## 9. Common fixes across platforms (quick reference)

**Quick triage**

1. Setup errors (fixture / port / inventory) → §1: check the hwsku port map and the chassis inventory.
2. Teardown ERROR after green tests → §2: TGEN detection, YANG and interface-up checks.
3. Loss at 400G+ with tx == rx → tolerance helpers (§3, §4).
4. BGP session up but no routes → ASN, `local_asn`, VRF keys, `ebgp_requires_policy` (§6).
5. STC / Viavi TC API errors → §7: mirrored peers, QP numbering, DSCP pinning, `write` verb.
6. CLI "No such command" → the platform lacks the feature; add a guard or fallback.

**Fixes that apply to any platform**

| Area | Common fix |
|---|---|
| Missing CLI / feature (`config apply-patch`, `macsec`, Cisco `npu voq`, switch trimming, `config reload -f`) | Detect the failure (rc=2 / "No such command"), skip or fall back instead of failing; use `module_ignore_errors=True` where the command is optional |
| Config reload / restore | Poll with `wait_until` instead of single-shot or fixed sleeps; make YANG timeout configurable (300 s, 600 s for restore); skip interface-up and YANG checks on TGEN testbeds; exempt auto-restart daemons from critical-process checks |
| Config values not in config_db (PFCWD poll / detect / restore) | Fall back to SONiC defaults (200 ms) and log a warning |
| Packet-count tolerance at high speed | Scale tolerance with link speed (cap per test); never use a fixed small threshold; use rate-percent tolerance (0.1 %, floor 5000 fps) for convergence checks |
| Traffic generator behaviour | Use one DSCP per flow, not a list; keep rates as floats; add small timing margins (+0.1 s) to storm durations; wrap generator calls in timeouts and always stop flows in `finally` |
| Generator API differences | Guard IxNetwork-only calls with `hasattr(api, '_ixnetwork')`; raise snappi `request_timeout`; keep separate helpers for STC / Viavi TC when behaviour differs |
| BGP on frrcfgd-based SONiC | Set `local_asn` and `DEVICE_METADATA.bgp_asn`; use `default\|<ip>` neighbor keys, string ASN and `BGP_NEIGHBOR_AF`; disable `ebgp_requires_policy`; clean stale PortChannels before creating; clear Loopback0 entries that stall intfmgrd |
| Test cleanup | Use `try/finally` so cleanup always runs; reset per-iteration lists; copy lists instead of aliasing; clear stale PFC counters after stopping pfcwd |
| Wrong stat compared | Verify TX vs RX fields are not the same variable (LACP link-flap bug made the loss check always pass) |
| Fixtures and port discovery | Remove unused fixture parameters; map hwsku port names explicitly; strip CIDR from management IPs; compute required port count for skip messages |
| Platform data | Make `sonic_basic_facts` and `sonic_py_common` calls tolerant of older / newer builds; create `config_db_version_registry.json` when absent |
| Cross-vendor counters (ECN) | Read queue stats from `COUNTERS_DB` when the vendor CLI is unavailable, and emulate counter clear with a baseline |
| Mixed-speed fanout | Use the multi-speed config fixture (one Layer1 per speed group) |
