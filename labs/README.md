# Lab Exercises

Do these in order. Keep every target inside your isolated lab. Write notes for each lab and finish with a defense reflection.

## Lab 01: Build and restore the lab

**Goal:** Prove your sandbox is safe and recoverable.

**Tasks:**

* [ ] Create the learning VM and practice target.
* [ ] Set target networking to host only or internal.
* [ ] Take a clean snapshot.
* [ ] Change a harmless setting, then restore the snapshot.
* [ ] Record machine names, roles, and lab IP addresses.

**Defense reflection:** Why does isolation matter before any tool is installed?

## Lab 02: Linux permissions

**Goal:** Understand owner, group, and others.

**Tasks:**

* [ ] Create `lab_notes` with three text files.
* [ ] Set one file to `600`, one to `640`, and one to `644`.
* [ ] Explain each mode in plain language.
* [ ] Find world writable files in your home folder and review them.

**Defense reflection:** Where would least privilege reduce harm in a real app?

## Lab 03: Map your lab target

**Goal:** Connect open ports to services and defenses.

**Tasks:**

* [ ] Find the target VM address with `ip a` inside the target or your lab notes.
* [ ] Run `nmap` against only that lab address.
* [ ] For each open port, name the service and whether it is needed.
* [ ] Write one hardening step per service.

**Defense reflection:** Which service would you remove first, and why?

## Lab 04: Read a packet capture

**Goal:** See DNS, HTTP, and TLS behaviour with your own traffic.

**Tasks:**

* [ ] Start Wireshark on the lab interface.
* [ ] Visit a local practice page and a public HTTPS site from the learning VM.
* [ ] Filter for `dns`, then `http`, then `tls`.
* [ ] Note what content is readable and what is encrypted.

**Defense reflection:** What can an observer still learn from encrypted traffic metadata?

## Lab 05: Harden your own WiFi

**Goal:** Audit router settings you own.

**Tasks:**

* [ ] Confirm WPA3 or WPA2 AES is active.
* [ ] Disable WPS and remote management.
* [ ] Review connected devices.
* [ ] Enable a guest network for visitors and smart devices.
* [ ] Check firmware version and update if needed.

**Defense reflection:** Why is segmentation useful even with a strong passphrase?

## Lab 06: MITM warning drill

**Goal:** Practise the human response to interception warnings.

**Tasks:**

* [ ] Record your lab gateway IP and MAC baseline with `ip route` and `ip neigh`.
* [ ] Write the steps for a certificate warning on public WiFi.
* [ ] List three things a user must never do after a warning.
* [ ] Draft a support message that collects useful evidence safely.

**Defense reflection:** How does TLS protect identity, not only secrecy?

## Lab 07: Host audit and cleanup

**Goal:** Find and fix common host weaknesses in your VM.

**Tasks:**

* [ ] Review listening services with `ss -tulpn`.
* [ ] Review scheduled tasks with `crontab -l`.
* [ ] Review recent logins with `last`.
* [ ] Create and then remove a pretend weak file permission.
* [ ] Verify every fix with a command.

**Defense reflection:** Which finding would matter most on a laptop used for banking?

## Lab 08: SQL injection defense

**Goal:** Understand data versus code in database queries.

**Tasks:**

* [ ] Complete a SQL injection lesson in a local practice app.
* [ ] Draw the unsafe data flow.
* [ ] Rewrite the query with parameters.
* [ ] Add least privilege and logging notes.

**Defense reflection:** Why is input filtering alone not enough?

## Lab 09: XSS defense

**Goal:** Understand output context and encoding.

**Tasks:**

* [ ] Complete an XSS lesson in a local practice app.
* [ ] Mark the entry point and display point.
* [ ] Write the correct encoding fix.
* [ ] Note cookie flags and Content Security Policy value.

**Defense reflection:** Why must encoding match the exact output context?

## Lab 10: Write the report

**Goal:** Turn a lab finding into an owner ready report.

**Tasks:**

* [ ] Choose one finding from Labs 03 to 09.
* [ ] Complete the report template.
* [ ] Remove secrets and unrelated personal data.
* [ ] Add verification steps a second person can repeat.
* [ ] Ask a friend to read only the summary and fix.

**Defense reflection:** What makes a report trustworthy?
