<h1 align="center">🔐 5 Proofs Your Cyber Resume Is Missing</h1>

<p align="center">
<img src="https://img.shields.io/badge/level-beginner-ff4f9a?style=for-the-badge" alt="beginner">
<img src="https://img.shields.io/badge/cost-%E2%82%B90_to_start-0b0b0f?style=for-the-badge" alt="free to start">
<img src="https://img.shields.io/badge/plan-30_days-ff4f9a?style=for-the-badge" alt="30 days">
</p>

<p align="center"><b>"I'm passionate about cybersecurity" is a claim. This kit helps you replace it with proof.</b></p>

---

## 🏆 The 5 proofs

| # | Proof | What it shows | First result in |
|---|---|---|---|
| 1 | Learning notes | You can explain | 1 day |
| 2 | CTF | You can solve | 1 week |
| 3 | Security project | You can build | 1–2 weeks |
| 4 | Hall of Fame | Someone else verified you | Months, no guarantee |
| 5 | Home lab | You can practise like the job | 1 weekend |

---

## ⚡ Start here: one weekend, 3 proofs

Attack your own machine, catch the attack with code, then write it up.

```mermaid
flowchart LR
    A[Build 2 VMs] --> B[Guess a password<br/>on your own VM]
    B --> C[Read the logs]
    C --> D[Detect with Python]
    D --> E[Fix and write up]
```

> [!WARNING]
> Run this only between your own two virtual machines. Testing any system without written permission is illegal.

<details>
<summary><b>Step 1: Build the lab</b></summary>

1. Install [VirtualBox](https://www.virtualbox.org).
2. Create an attacker VM with [Kali Linux](https://www.kali.org).
3. Create a target VM with [Ubuntu Server 24.04 LTS](https://ubuntu.com/download/server). Tick *Install OpenSSH server*.
4. Switch both VMs to a **Host-only Adapter**.
5. On the target, create a throwaway user with a password from the Step 2 list:

```bash
sudo adduser labuser
ip a
```
</details>

<details>
<summary><b>Step 2: Simulate password guessing (on Kali)</b></summary>

```bash
printf 'admin\nqwerty\nletmein\nwelcome\niloveyou\nmonkey\ndragon\nsunshine\n' > words.txt
hydra -l labuser -P words.txt -t 4 ssh://TARGET_IP
```
</details>

<details>
<summary><b>Step 3: Detect it with Python (on the target)</b></summary>

Save as `detect_bruteforce.py`:

```python
import re
import sys
from collections import defaultdict

THRESHOLD = 5
# Anchored to the end of the line, so a strange username cannot fake the IP
EVENT = re.compile(
    r"sshd(?:-session)?\[\d+\]: (Failed|Accepted) password for "
    r"(?:invalid user )?(.*) from (\S+) port \d+ ssh2$"
)

failures = defaultdict(int)
breached = []

with open(sys.argv[1], errors="replace") as log:
    for line in log:
        match = EVENT.search(line.rstrip())
        if not match:
            continue
        result, user, ip = match.groups()
        if result == "Failed":
            failures[ip] += 1
        elif failures[ip] >= THRESHOLD:
            breached.append((ip, user, failures[ip]))

for ip, count in failures.items():
    if count >= THRESHOLD:
        print(f"[ALERT] {ip}: {count} failed logins (MITRE ATT&CK T1110)")

for ip, user, count in breached:
    print(f"[CRITICAL] {ip} logged in as '{user}' after {count} failures")
```

Run it:

```bash
sudo grep sshd /var/log/auth.log > attack.log
python3 detect_bruteforce.py attack.log
```
</details>

<details>
<summary><b>Step 4: Defend, then level up</b></summary>

- Install `fail2ban`, or use SSH keys and turn off password login
- Attack again and record what changed
- Make the project yours: add a time window, detect password spraying, or export to CSV
</details>

---

## 1️⃣ Learning notes

> [!IMPORTANT]
> Don't publish TryHackMe walkthroughs for active rooms. Its [Acceptable Use Policy](https://tryhackme.com/legal/acceptable-use-policy) bans sharing flags, answers or step-by-step solutions. Write-ups are allowed only for retired content.

Start on [TryHackMe](https://tryhackme.com), then write general concept notes.

<details>
<summary><b>📄 Notes template</b></summary>

```markdown
# [Topic] learning notes
## What problem does this solve?
## The idea in my own words
## Tools I tried on my own practice machine
## Where I got stuck
## How would a defender detect or prevent it?
```
</details>

## 2️⃣ CTF

| Stage | Where |
|---|---|
| New to Linux | [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) |
| First puzzles | [picoCTF](https://picoctf.org) |
| Live events | [CTFtime](https://ctftime.org) |

Pick one category first. Publish write-ups only after an event ends and if its rules allow it.

## 3️⃣ Security project

Start with the detector above. Other ideas: file integrity checker, phishing URL checker, security header analyser. Add a README with how to run it, sample output and limitations.

## 4️⃣ Hall of Fame

**Learn first:** [PortSwigger Academy](https://portswigger.net/web-security) and [OWASP Top 10:2025](https://top10.owasp.org/2025/)

**Where to look**
- [HackerOne](https://hackerone.com) and [Bugcrowd](https://bugcrowd.com)
- A site's own policy, often at `/.well-known/security.txt`
- 🇮🇳 [CERT-In disclosure program](https://www.cert-in.org.in/RVDCP.jsp), which credits reporters and has a Vulnerability Hall of Fame

> [!CAUTION]
> Test only what a published policy allows. Reporting a bug does not make unauthorised testing legal.

<details>
<summary><b>📄 Bug report template</b></summary>

```markdown
# [Vulnerability type] in [page or feature]
**Scope link:**
**Severity and why:**
## Summary
## Steps to reproduce
## Evidence (hide personal data)
## Realistic impact
## Suggested fix
```
</details>

## 5️⃣ Home lab

Done the weekend path? You have one. Next, add [Metasploitable 2](https://docs.rapid7.com/metasploit/metasploitable-2/) and keep it host-only.

---

## ✍️ Resume lines: before and after

| ❌ Weak | ✅ Strong (only if you did it) |
|---|---|
| Knowledge of Linux and networking | Built a 2-VM lab; simulated SSH password guessing and detected it from logs |
| Python programming | Wrote a Python detector for brute force, mapped to MITRE ATT&CK T1110 |
| Participated in CTFs | Solved [X] [category] challenges in [CTF name] |
| Completed TryHackMe | Completed [X] TryHackMe rooms covering [topics] |

## 🎤 Will you survive the interview?

- Why host-only and not bridged networking?
- Why a threshold of 5? What if it were 2, or 50?
- How could an attacker slip past your script?
- Failed logins, then a success: what do you do first?
- What did you try that failed?

## 📅 30-day tracker

- [ ] Week 1: 10 Bandit levels and 1 concept note
- [ ] Week 2: Lab running and attack found in logs
- [ ] Week 3: Detector improved and pushed to GitHub
- [ ] Week 4: 1 CTF attempted and resume updated

## 🚫 Mistakes that cost you the interview

1. Copying a project you can't explain
2. Listing tools you opened once
3. Publishing flags or answers
4. Testing websites without permission

---

<p align="center">
<b>Made by Shruti, Assistant Professor of Cybersecurity</b><br><br>
<a href="https://instagram.com/cyberwithshruti"><img src="https://img.shields.io/badge/Follow-@cyberwithshruti-ff4f9a?style=for-the-badge&logo=instagram&logoColor=white" alt="Follow on Instagram"></a>
<br><br>
⭐ Star this repo and send it to a friend building their first resume.
</p>
