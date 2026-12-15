# What was Taken? – Security Breach Lab

Completed **M1 Lab: What was Taken?** from **Introduction to Cybersecurity**, offered by Cisco Networking Academy. The lab asks for real examples of security breaches: what was taken, how the hackers got in, how it could have been prevented, and a source for each.

The completed worksheet is in [`M1 Lab What was Taken - completed.pdf`](M1%20Lab%20What%20was%20Taken%20-%20completed.pdf).

## Summary

| Date | Organisation | What was taken | How the hackers got in | How to prevent it |
|---|---|---|---|---|
| Jun–Jul 2025 | Qantas (Australia) | Data of 5.7 million customers: names, emails, phone numbers, addresses, birthdays, frequent flyer numbers. Later leaked online. | A hacker phoned call centre staff pretending to be IT support. Staff were tricked into giving access to the customer system. | Check who is calling before giving access. Train staff to spot fake calls. Check the security of outside companies. |
| Apr 2025 | Marks & Spencer (UK) | Customer names, emails, addresses and birthdays, plus online order history. Online shopping stopped for weeks. | A hacker called the IT help desk pretending to be a staff member. The help desk reset the password for them. Hackers then launched ransomware. | Confirm identity before resetting passwords. Train help desk staff. Give staff only the access they need. |
| Apr–May 2024 | Ticketmaster (Live Nation), via Snowflake | About 560 million customer records (hackers' claim). Put up for sale online. | Hackers used passwords stolen by malware. Accounts had no MFA. Passwords were never changed. | Turn on MFA for all accounts. Change passwords regularly. Only allow logins from trusted networks. |
| Feb 2024 | Change Healthcare (UnitedHealth, US) | About 4 TB of data (hackers' claim). Health records of millions of Americans. | Hackers used a stolen password. The remote login had no MFA. They spread inside and launched ransomware. | Turn on MFA for remote access. Split the network into separate sections. Keep offline backups. |
| Aug–Oct 2022 | Medibank (Australia) | Data of 9.7 million people, including Medicare numbers and health claims. Posted on the dark web. | Malware stole a contractor's saved password. Hackers used it to log into the VPN, which had no MFA. Security alerts were ignored. | Turn on MFA for the VPN. Don't save work passwords in personal browsers. Act on security alerts quickly. |

## Key finding

Four of the five breaches started with a stolen password or a staff member being tricked, and the login had no MFA or weak identity checks. None of them needed advanced hacking.

## References

**Qantas**
1. Insurance Journal (2025). https://www.insurancejournal.com/news/international/2025/07/10/831030.htm
2. iTnews (2026). https://www.itnews.com.au/news/qantas-escapes-formal-oaic-probe-over-2025-vishing-breach-627414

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
