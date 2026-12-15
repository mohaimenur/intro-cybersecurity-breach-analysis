# What was Taken? – Security Breach Lab

Completed **M1 Lab: What was Taken?** from **Introduction to Cybersecurity**, offered by Cisco Networking Academy. The lab asks for examples of real security breaches, with what was taken, which exploits were used, how each breach could have been prevented, and a source for each.

The completed worksheet is in [`M1 Lab What was Taken - completed.pdf`](M1%20Lab%20What%20was%20Taken%20-%20completed.pdf).

## Summary

| Date | Organisation | What was taken | Exploits used | Prevention |
|---|---|---|---|---|
| Jun–Jul 2025 | Qantas (Australia) | Personal data of 5.7M customers (names, emails, phones, addresses, birth dates, frequent flyer numbers); leaked on the dark web | Vishing of third-party call centre staff; access to a Salesforce-based customer service platform | Vendor risk management; phishing-resistant MFA; caller verification and vishing training |
| Apr 2025 | Marks & Spencer (UK) | Customer contact details, birth dates and order history; online orders halted for weeks | Help desk social engineering (attacker posed as staff and got a password reset); ransomware (Scattered Spider) | Out-of-band checks for password/MFA resets; help desk training; least privilege |
| Apr–May 2024 | Ticketmaster (Live Nation), via Snowflake | ~560M customer records (attacker claim); offered for sale on a dark web forum | Credential stuffing with infostealer-stolen logins; no MFA or IP allow lists; passwords never rotated | Enforce MFA on cloud accounts; rotate credentials; IP allow lists and leak monitoring |
| Feb 2024 | Change Healthcare (UnitedHealth, US) | ~4 TB of sensitive data (attacker claim); health records of millions of Americans | Stolen credentials on a Citrix portal with no MFA; lateral movement; BlackCat ransomware | MFA on all remote access; network segmentation; offline backups |
| Aug–Oct 2022 | Medibank (Australia) | Personal data of 9.7M people, including Medicare numbers and health claims; posted on the dark web | Infostealer stole a contractor's saved admin login; VPN had no MFA; EDR alerts ignored | Enforce MFA on VPN; no work passwords in personal browsers; triage alerts |

## Key finding

Four of the five breaches started with stolen or socially engineered credentials combined with missing MFA or weak identity checks. None of them needed a zero-day exploit.

## Notes on the figures

- **Qantas (5.7M)** and **Medibank (9.7M)** come from the company and the Australian regulator (OAIC).
- **Ticketmaster (560M)** and **Change Healthcare (4 TB)** are figures claimed by the attackers and were not confirmed by the companies.

## References

**Qantas**
1. Insurance Journal (2025). https://www.insurancejournal.com/news/international/2025/07/10/831030.htm
2. Cybersecurity News (2025). https://cybersecuritynews.com/qantas-data-breach-exposes-millions-of-records/

**Marks & Spencer**
1. BleepingComputer (2025). https://www.bleepingcomputer.com/news/security/mands-confirms-social-engineering-led-to-massive-ransomware-attack/
2. Infosecurity Magazine (2025). https://infosecurity-magazine.com/news/ms-customer-data-stolen-attack

**Ticketmaster / Snowflake**
1. SecurityWeek (2024). https://www.securityweek.com/snowflake-hack-impacts-ticketmaster-other-organizations/
2. Dark Reading (2024). https://darkreading.com/threat-intelligence/snowflake-account-attacks-driven-by-exposed-legitimate-credentials

**Change Healthcare**
1. TechTarget (2024). https://www.techtarget.com/searchsecurity/news/366582824/Change-Healthcare-breached-via-Citrix-portal-with-no-MFA
2. TechRadar (2024). https://techradar.com/pro/security/change-helathcare-hackers-took-advantage-of-citrix-vulnerability-to-break-in-ceo-says

**Medibank**
1. OAIC, AIC v Medibank Private Limited concise statement (2024). https://www.oaic.gov.au/__data/assets/pdf_file/0025/221974/AIC-v-Medibank-Private-Limited-concise-statement.pdf
2. Help Net Security (2024). https://www.helpnetsecurity.com/2024/06/18/medibank-breach-security-failures/
