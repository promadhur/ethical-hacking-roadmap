# Ethical Hacking Roadmap

Learn security by building a safe lab, understanding how attacks work at a concept level, and practising the defenses that stop them.

This repository is an original, beginner friendly roadmap. It is not a copy of any course. Every phase pairs a concept with a checklist, safe commands for your own lab, a small exercise, and defense notes you can apply on systems you own or administer.

> Golden rule: test only systems you own, systems built for practice, or systems where you have clear written permission. If permission is unclear, stop.

## Who this is for

* Complete beginners who want a clear order of study
* Students who learn better with checklists and small labs
* Developers who want to understand common web and network weaknesses
* Future security analysts who want defense skills from day one

No prior hacking knowledge is assumed. Basic computer use is enough to start. Linux and networking are taught inside the roadmap.

## The roadmap at a glance

| Phase | Focus | You will be able to | Guide |
|---|---|---|---|
| 0 | Safety and mindset | Explain permission, scope, and responsible reporting | [Safety and legal basics](docs/00_safety_and_legal.md) |
| 1 | Lab and Linux | Build an isolated lab and use core Linux commands | [Lab and Linux](docs/01_lab_and_linux.md) |
| 2 | Networking and WiFi | Read traffic, map your own lab, and secure a wireless network | [Network and WiFi](docs/02_network_and_wifi.md) |
| 3 | MITM concepts and detection | Explain interception risks and spot warning signs | [MITM and detection](docs/03_mitm_and_detection.md) |
| 4 | Hosts and post exploitation concepts | Harden a host and understand what attackers look for after access | [Host security](docs/04_host_security.md) |
| 5 | Web security | Test a practice app for SQL injection and XSS safely | [Web security](docs/05_web_security.md) |
| 6 | Defense playbook | Turn findings into fixes, logs, and reports | [Defense playbook](docs/06_defense_playbook.md) |
| 7 | Resources | Keep learning from trusted primary sources | [Resources](docs/07_resources.md) |

## A practical 12 week plan

Study about 5 to 7 hours a week. Repeat a week if the checklist feels shaky. Speed matters less than clear notes.

| Weeks | Work | Finish line |
|---|---|---|
| 1 | Safety, lab setup, snapshots | You can start, stop, snapshot, and restore your lab |
| 2 to 3 | Linux basics and permissions | You can navigate, search, edit, and explain file permissions |
| 4 to 5 | Networking basics and packet capture | You can explain IP, ports, DNS, HTTP, HTTPS, and read a capture |
| 6 | WiFi security | You can audit and harden your own router settings |
| 7 | MITM concepts and detection | You can explain ARP, TLS warnings, and safe network habits |
| 8 | Host hardening | You can update, limit services, review users, and read logs |
| 9 to 10 | Web basics with a practice app | You can explain SQL injection and XSS and show the fix |
| 11 | Reporting | You can write a clear finding with impact and remediation |
| 12 | Review and mini project | You repeat the labs and publish your notes |

## How to use each guide

1. Read the concept in plain language.
2. Complete the checklist in your lab.
3. Run the safe commands and write what each output means.
4. Do the exercise without copying a solution first.
5. Write the defense in your own words.
6. Save notes with the [lab notes template](templates/lab_notes_template.md).

## Lab exercises

The [labs index](labs/README.md) collects small exercises with a goal, setup, tasks, expected learning, and a defense reflection. Start with Lab 01 and move in order.

## Templates

* [Lab notes template](templates/lab_notes_template.md)
* [Security finding report template](templates/report_template.md)
* [Weekly review template](templates/weekly_review_template.md)

## What good progress looks like

* You can explain a weakness, its impact, and its fix without hype.
* Your notes show the target, permission basis, steps, evidence, and cleanup.
* You prefer official documentation over random downloads.
* You keep the lab isolated and restore snapshots after risky tests.
* You treat defense as the main skill, not a side topic.

## Safety promise for contributors

Contributions must be original, defensive in spirit, and safe for a home lab. Do not add pirated course material, credential lists, malware, exploit code for real targets, or instructions aimed at systems without permission. Link to official sources where possible.

## Contributing

Fix a typo, improve a checklist, add a defense note, or propose a new lab exercise. Keep language simple. Test every command in a lab before suggesting it. Explain what the command does and how to undo its effect where relevant.

## License

MIT. See [LICENSE](LICENSE).

## Start here

Begin with [Safety and legal basics](docs/00_safety_and_legal.md), then build your lab in [Lab and Linux](docs/01_lab_and_linux.md).
