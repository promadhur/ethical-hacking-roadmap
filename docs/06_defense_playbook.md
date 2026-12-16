# Phase 6: Defense Playbook

Finding a weakness is only half the job. Defense turns a finding into a safer system.

## The defense loop

1. **Identify:** Know your assets, owners, and data.
2. **Protect:** Patch, configure, encrypt, and limit access.
3. **Detect:** Log important events and review alerts.
4. **Respond:** Contain harm, preserve evidence, and communicate clearly.
5. **Recover:** Restore from clean backups and fix the root cause.
6. **Learn:** Update checklists so the same issue is caught earlier.

## Priority fixes that help almost everywhere

* [ ] Turn on automatic updates where suitable.
* [ ] Use multifactor authentication for mail, cloud, banking, and admin accounts.
* [ ] Use a password manager with unique passwords.
* [ ] Keep offline or immutable backups for important data.
* [ ] Remove unused accounts, apps, and services.
* [ ] Encrypt laptops and phones.
* [ ] Review sharing links and public storage settings.
* [ ] Keep a simple asset list with owner and update status.

## Logging basics

Log events that help answer who did what, when, and from where:

* Successful and failed logins
* New user or privilege changes
* Firewall denies and unusual outbound connections
* Web application errors and repeated input failures
* Backup success and failure

Protect logs from casual editing. Review them on a schedule. A log nobody reads is only storage cost.

## Incident first steps for a home or small team

1. Stay calm and note the time.
2. Disconnect the affected device from the network if harm is active.
3. Do not delete evidence in a panic.
4. Change important passwords from a clean device.
5. Revoke sessions and API keys that may be exposed.
6. Restore from a known clean backup after the entry point is fixed.
7. Write a short timeline and lessons learned.

For serious incidents involving money, health, or other people data, get professional and legal help early.

## Reporting checklist

* [ ] Title states the weakness and affected asset.
* [ ] Summary is readable by a non specialist.
* [ ] Impact explains realistic harm without exaggeration.
* [ ] Reproduction steps are safe and scoped.
* [ ] Evidence is included with secrets removed.
* [ ] Fix is specific and testable.
* [ ] Verification steps show how to confirm the repair.
* [ ] Residual risk is stated honestly.

## Exercise

Take one earlier lab finding and improve it until a busy owner could act on it in ten minutes. Remove hype. Add the fix, the verification command or check, and the risk if ignored.

## Defense notes

Security is a habit system. Small fixes done every week beat a heroic cleanup once a year.
