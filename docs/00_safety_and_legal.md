# Phase 0: Safety and Legal Basics

Security skill without permission is not ethical hacking. This phase comes first for a reason.

## Core ideas

* **Permission:** You need clear approval from the owner before testing a system that is not yours.
* **Scope:** Permission has limits. It names the systems, time window, methods, and data you may touch.
* **Impact:** Even a simple scan can slow a weak service. Plan for safety.
* **Evidence:** Keep notes that prove what you did, when you did it, and what you found.
* **Disclosure:** Report findings privately to the owner first and give time for a fix.

## Before any test checklist

* [ ] I own the target, or I have written permission.
* [ ] I know the exact systems in scope.
* [ ] I know which methods are allowed and which are banned.
* [ ] I have a stop condition if something breaks.
* [ ] I have a backup or snapshot where relevant.
* [ ] I know who receives the report.
* [ ] I will avoid personal data and stop if I encounter it unexpectedly.

## Safe places to practise

* Virtual machines on your own computer with host only or isolated networking
* Intentionally vulnerable practice apps running locally, such as OWASP Juice Shop, OWASP WebGoat, or DVWA
* Capture the flag events and labs designed for learning
* Your own router settings pages, for configuration review only
* Bug bounty programs, only inside their published scope and rules

## Red flags: stop and rethink

* A tutorial tells you to attack a live site you do not own.
* A download asks you to disable antivirus or run an unknown executable.
* A course copy is shared from a private drive with no clear licence.
* A tool promises free WiFi passwords, account access, or undetectable attacks.
* You cannot explain how to undo what a command will do.

## Responsible report basics

A useful finding answers five questions:

1. What is the weakness?
2. Where did you see it?
3. Why does it matter?
4. How can the owner reproduce it safely?
5. What fix do you recommend?

Use the [report template](../templates/report_template.md) for every serious finding, even in practice labs. Reporting is a core security skill.

## Exercise

Write a one page permission note for your home lab. Name the machines, the network mode, allowed activities, banned activities, and your cleanup steps. Keep it with your lab notes.

## Defense note

Owners reduce risk by publishing a security contact, keeping an asset list, backing up data, and giving testers a clear scope. Clear rules protect both sides.
