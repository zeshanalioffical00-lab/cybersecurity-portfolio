# Zeshan Ali · Cybersecurity portfolio

**Security assessment & threat detection** · Islamabad, Pakistan · [LinkedIn](https://www.linkedin.com/in/zeshan-ali-265aa4403) · [TryHackMe](https://tryhackme.com/p/zeshanaliofficial00) · [Email](mailto:zeshanalioffical00@gmail.com)

## Featured work

| Project | Question | Evidence |
| --- | --- | --- |
| [ShiftDesk](https://github.com/zeshanalioffical00-lab/shiftdesk) | Which alerts belong in one ticket? | [Eight simulated alerts, six cases, one escalation](https://github.com/zeshanalioffical00-lab/shiftdesk/blob/main/handoff.md) |
| [Security assessment labs](https://github.com/zeshanalioffical00-lab/security-assessment-labs) | How do roles, tenants and report states affect access? | [22 tests across four labs](https://github.com/zeshanalioffical00-lab/security-assessment-labs/blob/main/test_labs.py) |
| [Retest tracker](https://github.com/zeshanalioffical00-lab/pentest-retest-tracker) | What happens when a finding disappears from a follow-up report? | [Sample report distinguishing fixed and untested findings](https://github.com/zeshanalioffical00-lab/pentest-retest-tracker/blob/main/report.txt) |

## Reproduce the ShiftDesk example

From the [ShiftDesk](https://github.com/zeshanalioffical00-lab/shiftdesk) repository folder, run these commands with Python 3.12 and its built-in SQLite module.

```sh
python desk.py alerts.csv
python -m unittest -v
```

Compare the output with the [sample handoff](https://github.com/zeshanalioffical00-lab/shiftdesk/blob/main/handoff.md). The [SQL query](https://github.com/zeshanalioffical00-lab/shiftdesk/blob/main/queue.sql) groups endpoint alerts with the most recent sign-in on the same account and host within 15 minutes. In the sample, A2 and A3 follow A1 by 7 and 12 minutes. A4 stays separate because the account differs.

## Experience

**Cybersecurity Technical Intern · SkillMe** · Remote · Started December 2026

I’m building PassGuard, a Python password strength checker. My first milestone covers input validation, feedback and automated tests.

## Investigation projects

| Task | Projects |
| --- | --- |
| Reconstruct an SSH incident | [Linux authentication logs](https://github.com/zeshanalioffical00-lab/soc-log-analysis) · [Sigma rules](https://github.com/zeshanalioffical00-lab/sigma-detection-rules) |
| Review Windows activity | [Event logs](https://github.com/zeshanalioffical00-lab/windows-event-analysis) · [Sysmon](https://github.com/zeshanalioffical00-lab/threat-hunting-sysmon) · [Splunk SPL](https://github.com/zeshanalioffical00-lab/splunk-detection-lab) |
| Investigate suspicious requests and emails | [Web logs](https://github.com/zeshanalioffical00-lab/web-attack-log-analyzer) · [Email headers](https://github.com/zeshanalioffical00-lab/phishing-email-analyzer) · [Indicator checks](https://github.com/zeshanalioffical00-lab/threat-intel-ioc-checker) |
| Plan a response | [SOAR simulation](https://github.com/zeshanalioffical00-lab/soar-automation) · [Incident response playbook](https://github.com/zeshanalioffical00-lab/incident-response-playbook) |

## Training and credentials

- **TryHackMe** · 84+ rooms completed, including the Pre Security path.
  - Advent of Cyber 2026 · 24/24 rooms · Certificate ID `THM-EP42IWFF5G`
  - Advent of Cyber 2026 SideQuest · 10/10 challenges · Certificate ID `THM-KF8JQUDPX3`
- **Hack The Box Academy** · Completed all 28 modules of the [Penetration Tester path](https://github.com/zeshanalioffical00-lab/HTB-CPTS-Portfolio) in preparation for the CPTS exam.
- **Google** · Cybersecurity Professional Certificate, May 2026.
- **DigiSkills** · [Artificial Intelligence Using Python](https://github.com/zeshanalioffical00-lab/zeshanalioffical00-lab/blob/main/Zeshan_Ali_DigiSkills_Artificial_Intelligence_Using_Python.pdf), July 2026.
- **Forage** · Mastercard and Commonwealth Bank cybersecurity job simulations, May 2026.

[GitHub profile](https://github.com/zeshanalioffical00-lab)
