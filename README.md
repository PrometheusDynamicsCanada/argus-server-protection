# Argus: Linux Origin Protection Under Connection Floods

*Standalone Linux software benchmark by [Prometheus Dynamics](https://prometheusdynamics.ca/argus) · [Redaction Manifest](REDACTION_MANIFEST.json)*

**Across 71 external flood trials, a 4 USD/month Linux/NGINX VM running Argus kept 90.8% to 97.5% of visitor HTTPS requests under 500 ms with 0 SSH failures - outperforming unmitigated 18 and 48 USD/month VMs.**

## At a Glance

- **What Argus does:** Blocks offending flood sources at the origin, releases occupied sockets in **`193.61 ms` `*(median)*`** (`203.25 ms` `*(mean)*`), and preserves inbound SSH.
- **Infrastructure efficiency:** Kept a **`4 USD/month`** (`1 vCPU, 512 MB`) server at **`90.8%-97.5%`** availability under `350-800`-connection floods that degraded unmitigated `4`, `18`, and `48 USD/month` VMs to `22.5%-85.0%`.
- **Disclosed limitation:** Sub-threshold floods (`150` connections + `24` heavy HTTPS workers, below the tested trigger) did not fire (`50.0%` availability) and require Layer-7 `limit_req` rate limiting.
- **Cost & redaction boundary:** Dollar figures compare **cloud VM infrastructure only** (excluding Argus licensing); internal kernel/config paths are redacted in this v4 release while all `71` external probe logs verify offline.

![Argus Server Availability Across Instance Sizes and Intervention Timing](assets/fig1_argus_instance_comparison.png)
*Visitor HTTPS availability (`< 500 ms`) on a 4 USD/mo VM with Argus versus unmitigated 4, 18, and 48 USD/mo VMs, plus monotonic intervention timing.*

---

## Executive Summary (`4 USD/mo` With Argus vs. `4`, `18` & `48 USD/mo` Without Argus)

| Connection Flood Scenario | `4 USD/mo` (`Ref · Tuned`) `(↑)` | `18 USD/mo` (`Ref · Tuned`) `(↑)` | `48 USD/mo` (`Ref · Tuned`) `(↑)` | **`4 USD/mo` + Argus** `(↑)` | VM Infra Delta `(↓)` *(excl. license)* |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`350` conns + `12` workers** (`120` probes) | `85.0% · 77.5%` | `76.7% · 80.8%` | `81.7% · 82.5%` | **`90.8%` (`109/120`)** | **`-14` to `-44 USD/mo` (`-78%` to `-92%`)** |
| **`800` conns + `12` workers** (`120` probes) | `71.7% · 91.7%` | `65.0% · 70.8%` | `76.7% · 82.5%` | **`92.5%` (`111/120`)** | **`-14` to `-44 USD/mo` (`-78%` to `-92%`)** |
| **`911-958` conns + `16` workers** (`40` probes) | `52.5% · 65.0%` | `70.0% · 60.0%` | `57.5% · 65.0%` | **`92.5%` (`37/40`)** | **`-14` to `-44 USD/mo` (`-78%` to `-92%`)** |
| **`800` conns + `32` heavy workers** (`40` probes) | `25.0% · 50.0%` *(SSH fail)* | `30.0% · 35.0%` | `32.5% · 22.5%` *(SSH fail)* | **`97.5%` (`39/40`, `p50 289.6 ms`)** | Matches `48 USD/mo + Argus` (`97.5%`) |
| **`150` conns + `24` workers** *(sub-threshold)* | `40.0% · 55.0%` | `47.5% · 52.5%` | **`57.5%`** *(Tuned, `0` trig)* | `50.0%` (`0` interventions) | Boundary: pair with NGINX `limit_req` |

- **Zero-dependency standard-library verifier:** `python verify_all_figures.py`
- **Commercial evaluation inquiries:** [william@prometheusdynamics.ca](mailto:william@prometheusdynamics.ca) | [prometheusdynamics.ca/argus](https://prometheusdynamics.ca/argus)

---

## Monotonic Intervention Timings, Shared-IP Behavior & Cold-Reboot Checks

<details>
<summary><strong>Expand 10-Repetition CLOCK_MONOTONIC Breakdown, Shared-IP Tests & Rollback Audit - Click to expand</strong></summary>

### Monotonic Intervention Timing (`10` Repetitions, `CLOCK_MONOTONIC`)
| Stage | Observed / Missing | Min `(↓)` | Median `*(median)*` `(↓)` | Mean `*(mean)*` `(↓)` | Max `(↓)` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Trigger -> Checkpoint A (`t1 -> t2`)** | `10 / 0` | `8.19 ms` | `136.08 ms` | `130.32 ms` | `193.13 ms` |
| **Trigger -> Checkpoint B (`t1 -> t3`)** | `10 / 0` | `37.13 ms` | `164.89 ms` | `162.61 ms` | `256.58 ms` |
| **Trigger -> Socket-release completion (`t1 -> t4`)** | **`10 / 0`** | **`63.27 ms`** | **`193.61 ms`** | **`203.25 ms`** | **`312.64 ms`** |
| **Trigger -> First observed packet block (`t1 -> t5`)** | `9 / 1` *(`Rep 02 null`)* | `161.49 ms` | `191.48 ms` | `231.24 ms` | `353.02 ms` |
| **Trigger -> Full release & block (`max(t4,t5) - t1`)** | `9 / 1` *(`Rep 02 null`)* | `161.49 ms` | `194.54 ms` | `236.43 ms` | `353.02 ms` |

- **Shared-IP & exemption checks (`data/argus-shared-ip-verification-2026-11-07.json`):** `0` false interventions at `50`, `120`, and `175` concurrent shared-IP connections (`260` with trusted exemption); in a `240`-connection unexempted breach, unrelated visitor IPs received `5/5` `HTTP 200`, SSH (`22`/`2222`) stayed up, and HTTPS recovered `9.02 s` after socket closure.
- **Packet, rollback & cold reboot:** `13/13` deterministic packet checks passed (`data/packet_handling_verification.json`, `data/rollback_verification.json`, `data/post_reboot_verification.json`). Website archive `argus-evidence-2026-11-07-v4-redacted.zip` SHA-256: `12c6dc185572ba259eccc7fb83cc7171c167d72914833830a14b3dcb3ecda83a`.

</details>
