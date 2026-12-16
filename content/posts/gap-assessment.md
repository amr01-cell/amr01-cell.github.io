+++
date = '2026-12-15T23:45:00-06:00'
draft = false
title = 'Gap Assessment: A Fictional Tutoring Center Against CIS Controls IG1'
+++

*Maple Ridge Tutoring is a fictional business created for this exercise. No real client, students or data are involved.*

I assessed a small after-school tutoring center against CIS Controls v8.1 Implementation Group 1 (IG1), the baseline set of safeguards for basic cyber hygiene. Of the 15 control areas with IG1 safeguards, **1 was in place, 3 were partial and 11 were missing**.

## The business

- 1 owner, 1 front desk coordinator, 6 part-time tutors and about 80 students
- 3 Windows laptops, 2 student tablets and 1 printer; tutors also use personal phones
- Google Workspace, a scheduling app and an online card processor
- One Wi-Fi network shared by staff and visiting parents
- Student names, ages, parent contacts, progress notes and some learning plans

## Scope and method

I rated each control area as **In place** (done consistently), **Partial** (some of it, or informally) or **Missing** (not done or not documented). The evidence is a written business profile. A real engagement would add interviews and screenshots. Scanning, penetration testing and legal compliance review were out of scope.

## Results

| CIS Control | Rating | Evidence |
| --- | --- | --- |
| 1. Enterprise assets | Missing | No device inventory documented |
| 2. Software assets | Missing | Services in use, but no approved or supported software list |
| 3. Data protection | Missing | No data handling or disposal rules documented |
| 4. Secure configuration | Missing | Default router admin password; screen lock settings not documented |
| 5. Account management | Partial | Front desk uses a shared login; tutor accounts not documented |
| 6. Access control | Partial | Access removed only when remembered; MFA on the owner's account only |
| 7. Vulnerability management | Partial | Windows updates automatically; tablets updated irregularly |
| 8. Audit logs | Missing | No log collection or review documented |
| 9. Email and browser | Missing | No supported browser standard or domain filtering documented |
| 10. Malware defenses | In place | Microsoft Defender on and updating |
| 11. Data recovery | Missing | Files sync to Google Drive; no separate backup or restore test |
| 12. Network infrastructure | Missing | Router firmware updates not documented |
| 14. Security awareness | Missing | No training or written security policy |
| 15. Service providers | Missing | No list of vendors holding student data |
| 17. Incident response | Missing | No incident contact list or reporting process |

## Priorities

I ranked gaps by the harm they could cause to student data and how practical the fix is.

| Priority | Fix | Effort and cost | Owner | Target |
| --- | --- | --- | --- | --- |
| 1 | Individual logins, MFA for everyone, access removed when someone leaves (Controls 5 and 6) | Medium effort, no cost | Owner | 2 weeks |
| 2 | New router admin password, firmware updates, screen lock after 3 minutes (Controls 4 and 12) | Low effort, no cost | Owner | 2 weeks |
| 3 | Scheduled backups to a separate system, with regular restore tests (Control 11) | Medium effort, low to moderate cost | Front desk coordinator | 1 month |
| 4 | Training at hire and yearly on phishing, data handling and reporting (Control 14) | Medium effort, low cost | Front desk coordinator | 3 months |
| 5 | Student data list, access limits and retention period (Control 3) | Medium effort, low cost | Owner | 3 months |

## Summary for the owner

**Biggest risk:** a stolen or shared password could let someone view, change or delete student records, and you may not know who did it.

**Within 1 month:**

- Give everyone their own login, turn on MFA, and remove access when someone leaves.
- Change the router admin password, update the router, and set devices to lock automatically.
- Back up your files to a separate system and test that you can restore them.

**Within 3 months:**

- Train staff on phishing and data handling, and tell them who to contact if something goes wrong.
- List the student data you hold, limit who can see it, and decide how long to keep it.

## What I learned

- **A rating is not a priority.** Access control was only Partial, yet it ranked first because a password alone could expose student data.
- **Partial needs evidence that something exists.** My own list of the center's devices did not count as the center having an inventory.
- **A fix has to be an action.** "Implement access control" tells an owner little. "Give each person their own login" tells them what to do.
