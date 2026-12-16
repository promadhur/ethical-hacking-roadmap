# Phase 1: Lab Setup and Linux Basics

Your lab is a safe sandbox. Build it once, snapshot it often, and keep it separate from daily work.

## Lab design

A simple beginner lab has three parts:

1. **Host computer:** Your normal system. Keep it updated.
2. **Attacker learning VM:** A Linux virtual machine for study tools. Kali Linux is common, but any modern Linux works for the basics.
3. **Target practice VM or app:** An intentionally vulnerable system or web app that runs only inside the lab.

Use host only or internal networking for practice targets. Avoid bridged mode until you fully understand the risk. Never expose a vulnerable practice app to the public internet.

## Setup checklist

* [ ] Install a hypervisor such as VirtualBox or VMware Workstation Player.
* [ ] Create one Linux learning VM with enough RAM for smooth use.
* [ ] Create or install one practice target inside the lab network.
* [ ] Set target networking to host only or internal.
* [ ] Take a clean snapshot before experiments.
* [ ] Test that you can restore the snapshot.
* [ ] Write down lab IP addresses and machine roles.
* [ ] Keep shared folders and clipboard sharing off unless needed.

## Linux survival commands

Run these inside your learning VM. Read the output and note what each command proves.

```bash
pwd
whoami
hostname
ls -la
cd ~
mkdir -p lab_notes
touch lab_notes/day1.txt
cat lab_notes/day1.txt
cp lab_notes/day1.txt lab_notes/day1_backup.txt
mv lab_notes/day1_backup.txt lab_notes/day1_copy.txt
rm lab_notes/day1_copy.txt
```

Find files and text:

```bash
find ~ -maxdepth 2 -type f | head
grep -R "lab" ~/lab_notes
history | tail
man ls
```

Check the system:

```bash
uname -a
df -h
free -h
ps aux | head
ss -tulpn
ip a
ip route
```

Update packages on Debian based systems:

```bash
sudo apt update
sudo apt upgrade
```

## Permissions in plain language

Every file has an owner, a group, and others. Each group can read, write, or execute.

```bash
ls -l
chmod 640 lab_notes/day1.txt
ls -l lab_notes/day1.txt
```

`640` means the owner can read and write, the group can read, and others get no access. Least privilege means giving only the access a task truly needs.

## Users and services checklist

* [ ] List local users and spot accounts you do not recognise.
* [ ] Check which services listen on the network with `ss -tulpn`.
* [ ] Confirm SSH is off or protected if you do not need it.
* [ ] Use a strong unique password for the VM account.
* [ ] Keep a snapshot before installing new tools.

Useful review commands:

```bash
id
groups
last
systemctl --failed
journalctl -p warning --no-pager | tail
```

## Exercise

Create a folder named `security_lab`. Inside it, create `notes.txt`, `targets.txt`, and `defenses.txt`. Set `notes.txt` to owner read and write only. Then write one line in each file explaining your lab rules, your lab machines, and one defense you learned.

## Defense notes

* Snapshots turn mistakes into lessons instead of disasters.
* Isolated networking protects your home network from practice targets.
* Least privilege limits damage if an account is misused.
* Updates close known holes. Patch your learning VM like a real system.
