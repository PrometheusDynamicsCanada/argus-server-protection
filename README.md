# Argus: Keeping Small Linux Web Servers Responsive Under Connection Floods

*Standalone Linux Infrastructure Study by [Prometheus Dynamics](https://prometheusdynamics.ca/argus/) · [Redaction Manifest](REDACTION_MANIFEST.json)*

Connection-flood traffic can exhaust socket tables and lock administrators out of SSH on small Linux servers, forcing teams to over-provision larger virtual machines. We tested whether lightweight Argus host software could keep a 4 USD/month Linux VM (1 vCPU, 512 MB RAM) responsive under external floods that overwhelm unmitigated 18 and 48 USD/month servers.

Across 71 external flood trials (350 to 958 concurrent flood connections plus 12 to 32 HTTPS workers), the 4 USD/month VM running Argus served 90.8% to 97.5% of visitor HTTPS requests under 500 ms with zero SSH failures and median socket release of 193.61 ms, outperforming both stock and sysctl/NGINX-tuned unmitigated 18 and 48 USD/month VMs (22.5% to 85.0% availability).

Below the configured connection trigger (150 connections + 24 heavy workers), Argus did not intervene (50.0% availability) and should be paired with standard NGINX Layer-7 rate limits (`limit_req`); dollar figures compare cloud VM infrastructure only (excluding Argus licensing), and internal kernel/config paths are redacted.

This repository contains the trial timelines, redacted evidence archive, and zero-dependency offline verification script for all 71 external flood trials.

![Argus Server Availability Across Instance Sizes and Intervention Timing](assets/fig1_argus_instance_comparison.png)
*Summary figure: Visitor HTTPS availability (< 500 ms) across 4, 18, and 48 USD/month VMs under flood load, plus monotonic socket-release timing.*

**[Read the detailed results](#detailed-results) · [Verify the data](#verify-the-data) · [Request an evaluation](https://prometheusdynamics.ca/connect/) · [Product overview](https://prometheusdynamics.ca/argus/)**

---

<a id="detailed-results"></a>
## Executive Summary (`4 USD/mo` With Argus vs. `4`, `18` & `48 USD/mo` Without Argus)

| Connection Flood Scenario | `4 USD/mo` (`Ref · Tuned`) `(↑)` | `18 USD/mo` (`Ref · Tuned`) `(↑)` | `48 USD/mo` (`Ref · Tuned`) `(↑)` | **`4 USD/mo` + Argus** `(↑)` | VM Infra Delta `(↓)` *(excl. license)* |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`350` conns + `12` workers** (`120` probes) | `85.0% · 77.5%` | `76.7% · 80.8%` | `81.7% · 82.5%` | **`90.8%` (`109/120`)** | **`-14` to `-44 USD/mo` (`-78%` to `-92%`)** |
| **`800` conns + `12` workers** (`120` probes) | `71.7% · 91.7%` | `65.0% · 70.8%` | `76.7% · 82.5%` | **`92.5%` (`111/120`)** | **`-14` to `-44 USD/mo` (`-78%` to `-92%`)** |
| **`911-958` conns + `16` workers** (`40` probes) | `52.5% · 65.0%` | `70.0% · 60.0%` | `57.5% · 65.0%` | **`92.5%` (`37/40`)** | **`-14` to `-44 USD/mo` (`-78%` to `-92%`)** |
| **`800` conns + `32` heavy workers** (`40` probes) | `25.0% · 50.0%` *(SSH fail)* | `30.0% · 35.0%` | `32.5% · 22.5%` *(SSH fail)* | **`97.5%` (`39/40`, `p50 289.6 ms`)** | Matches `48 USD/mo + Argus` (`97.5%`) |
| **`150` conns + `24` workers** *(sub-threshold)* | `40.0% · 55.0%` | `47.5% · 52.5%` | **`57.5%`** *(Tuned, `0` trig)* | `50.0%` (`0` interventions) | Boundary: pair with NGINX `limit_req` |

---

<a id="verify-the-data"></a>
## Inspect the Evidence & Reproduce Supported Checks Offline

- **Command:** `python verify_all_figures.py`
- **Dependencies & measured runtime:** Python 3 standard library only (`0` external packages, **`~0.06 s`** measured runtime; verifies all `71` trial timelines and `argus-evidence-2026-11-07-v4-redacted.zip` SHA-256 `12c6dc18..da83a`).
- **Evaluation inquiries:** [william@prometheusdynamics.ca](mailto:william@prometheusdynamics.ca) | [prometheusdynamics.ca/argus](https://prometheusdynamics.ca/argus)

---

## Monotonic Intervention Timings, Shared-IP Behavior & Cold-Reboot Checks

<details>
<summary><strong>Expand 10-Repetition CLOCK_MONOTONIC Breakdown, Shared-IP Tests & Rollback Audit - Click to expand</strong></summary>

| Stage (`CLOCK_MONOTONIC`, `10` Repetitions) | Observed / Missing | Min `(↓)` | Median *(median)* `(↓)` | Mean *(mean)* `(↓)` | Max `(↓)` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Trigger -> Checkpoint A (`t1 -> t2`)** | `10 / 0` | `8.19 ms` | `136.08 ms` | `130.32 ms` | `193.13 ms` |
| **Trigger -> Checkpoint B (`t1 -> t3`)** | `10 / 0` | `37.13 ms` | `164.89 ms` | `162.61 ms` | `256.58 ms` |
| **Trigger -> Socket-release completion (`t1 -> t4`)** | **`10 / 0`** | **`63.27 ms`** | **`193.61 ms`** | **`203.25 ms`** | **`312.64 ms`** |
| **Trigger -> First observed packet block (`t1 -> t5`)** | `9 / 1` *(`Rep 02 null`)* | `161.49 ms` | `191.48 ms` | `231.24 ms` | `353.02 ms` |
| **Trigger -> Full release & block (`max(t4,t5) - t1`)** | `9 / 1` *(`Rep 02 null`)* | `161.49 ms` | `194.54 ms` | `236.43 ms` | `353.02 ms` |

- **Shared-IP & recovery checks:** `0` false interventions at `50-175` concurrent shared-IP connections (`260` with exemption); `13/13` packet-handling, rollback, and cold-reboot checks passed.

</details>
