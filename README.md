![Stuart Henderson’s SOC analysis portfolio, featuring Zolt, the original blue lightning storm hound.](https://github.com/Hendo-7/Hendo-7/blob/main/tsukuyomi-zolt-banner.png?raw=true)

**CompTIA Security+ certified · U.S. Army veteran · Open to junior SOC and cyber defense roles**

[Featured work](#featured-work) · [How I investigate](#how-i-investigate) · [Training](#training)

## Featured work

| Project | What it demonstrates |
| --- | --- |
| [Tsukuyomi + Sharingan workstation](https://github.com/Hendo-7/soc-analysis-labs/blob/main/terminal-workstation.md) | Hands-on build: Ubuntu Kitty sizing and window recovery, Fastfetch and btop startup, and a separate Kali VM. |
| [Windows sign-in investigation](https://github.com/Hendo-7/soc-analysis-labs/blob/main/account-incident.md) | Synthetic case: correlate Windows Security, endpoint and flow evidence and write an escalation handoff. |
| [Vulnerability remediation queue](https://github.com/Hendo-7/soc-analysis-labs/blob/main/remediation-queue.md) | Synthetic case: prioritize by exposure and confirmed evidence, then require a clean retest before closure. |


### 01 / SSH authentication triage

**[Read the field note →](https://github.com/Hendo-7/Hendo-7/blob/main/ssh-triage-field-note.md)**

A worked example of separating a rejected SSH attempt from an expected login, identifying what still needs verification, and deciding whether to escalate. Uses synthetic events. The separate Ubuntu home-lab investigation is in progress.

### 02 / UTC evidence timeline

**[Run the timeline lab →](https://github.com/Hendo-7/soc-analysis-labs#01--build-a-utc-evidence-timeline)**

Put mixed-offset SSH and identity events into a stable UTC timeline. The CLI rejects timestamps without a time zone instead of silently guessing. The sample data includes out-of-order events and a timestamp tie.

### 03 / Identity alert triage

**[Run the sign-in lab →](https://github.com/Hendo-7/soc-analysis-labs#02--explain-a-sign-in-disposition)**

Compare an expected VPN sign-in with a new device followed by privileged activity. The lab explains each recommended disposition and shows why a familiar VPN is not enough to dismiss the second case.

Both runnable labs use Python’s standard library, ship with synthetic data and CLI tests, and make no network calls. These are guided practice projects, not production SOC work.

## How I investigate

| Step | What I look for |
| :--- | :--- |
| **01 / Triage** | Establish what was affected, what was expected, and what evidence is missing. |
| **02 / Investigate** | Compare related events and test a benign explanation before drawing a conclusion. |
| **03 / Document** | Separate observed facts from assessment, then specify the next check or escalation. |

My Army and police dispatch experience taught me to document what’s known, communicate clearly under pressure, and leave a clean handoff. I bring that same approach to security operations in the lab.

## Training

- **Earned:** CompTIA Security+
- **Preparing for:** CompTIA CySA+
- **Hands-on focus:** Ubuntu, OpenSSH, Linux authentication logs, alert triage, and incident documentation
