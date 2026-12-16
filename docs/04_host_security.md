# Phase 4: Host Security and Post Exploitation Concepts

Post exploitation means what happens after an attacker gains access to a machine. Defenders study this phase to remove hiding places, limit privilege, and spot misuse early.

## What attackers generally look for

* Weak or reused passwords
* Unpatched software and old services
* Excessive user privileges
* Sensitive files with loose permissions
* Startup items and scheduled tasks that survive reboot
* Logs that nobody reads
* Backups that are missing, untested, or reachable from the compromised host

You do not need malware to learn these lessons. Audit your own lab VM and fix what you find.

## Host audit checklist

* [ ] Operating system and apps are updated.
* [ ] Only needed services listen on the network.
* [ ] Daily account is not an administrator by default.
* [ ] Strong unique passwords and multifactor authentication are in use.
* [ ] Firewall is on with a default deny mindset for inbound traffic.
* [ ] Disk encryption is enabled on laptops.
* [ ] Backups exist and a restore has been tested.
* [ ] Logs are reviewed for failed logins and new accounts.

## Safe review commands for your Linux VM

```bash
whoami
id
sudo -l
ss -tulpn
ps aux | head
systemctl list-unit-files --state=enabled | head
crontab -l
last
journalctl --since today --no-pager | tail
find ~ -type f -perm -o+w 2>/dev/null | head
```

Interpretation guide:

* `sudo -l` shows what the current user may run with elevated rights.
* `ss -tulpn` shows listening services. Every listener needs a reason.
* `crontab -l` shows scheduled tasks for the current user.
* World writable files deserve review because many users may change them.

## Privilege lesson

Least privilege is the centre of host defense. A web server account should not read private keys. A daily user should not silently install system software. A backup account should not be deletable by the machine it protects.

## Exercise

Create a pretend weak setup in your lab VM: an extra user, a world writable notes file, and an unneeded listening service from a simple local web server. Document each issue, fix it, and verify the fix with commands.

Start and stop a temporary local server only inside the VM:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Stop it with Ctrl plus C when finished. Binding to `127.0.0.1` keeps it local to the VM.

## Defense notes

* Patch fast, especially internet facing services.
* Remove software you do not use. Less code means less risk.
* Separate duties and accounts.
* Monitor new users, new services, and unusual scheduled tasks.
* Test backups. An untested backup is a hope, not a plan.
