# Security review of the job app setup

**Five problems, ranked by what to fix first.**
Based on the app's current setup for the insiderOne work sample, November 2026. The setup is fictional.

## Bottom line

Two problems need no password at all: the database service key is handed to every visitor, and every CV is public at a guessable address. Fix the key today. Make the CV bucket private this week. The other three are serious but need a stolen credential or log access first.

## The five issues at a glance

| Rank | Problem | Severity | Why it ranks here |
| --- | --- | --- | --- |
| 1 | Full database service key in front-end code | High | Already exposed to every visitor; gives access to every table |
| 2 | Public CV bucket with email-based links | High | Open to anyone; bulk personal data |
| 3 | Unlimited 6-digit sign-in attempts | High | Cheap remote path to account takeover |
| 4 | Full card numbers written to logs for a year | High | Regulated card data at rest in a weakly controlled place |
| 5 | One shared, password-only admin login | Medium | High impact, but needs a stolen password first |

---

## 1. Database service key shipped to the browser

**What is wrong.** The database service key, which can read and change every table, is included in the front-end file `config.js`, and row security is switched off.

**Risk.** Anyone who opens the site can read the key from the page source or browser developer tools. With it they can call the database directly, without signing in, and read, change or delete every record: student profiles, CV links, applications, employer accounts and payment data. They could export the data, wipe tables, or hold the data for ransom. The company would face a full breach, an outage, legal and notification costs, and likely fines. Every student and employer would need to be told.

**How bad.** High. It needs no account and no skill, the key is served to every visitor, and the blast radius is the entire database.

**The fix.**
- Rotate the key today and treat the old one as leaked. Check database logs for unusual reads or exports since launch.
- Remove database access from the browser. The page calls your API, and the API holds the key in a server-side secret store (environment variable or secrets manager). The key never goes into git or a front-end bundle.
- Turn on row-level security on every table, default deny, with policies for a user's own rows. Normal requests should use the public key plus the signed-in user's token, not the service key.
- Keep the service key for trusted server jobs only, and add secret scanning (for example gitleaks) to CI.
- Remove the key from git history as well as from the live file, then redeploy. If it was ever public, changing the file is not enough.

---

## 2. Public CV bucket with email-based links

**What is wrong.** The `cvs` storage bucket is public, and CV links are built from the student's email address, so anyone with a link or a guess can download a CV without signing in.

**Risk.** Because the file name is the email, an attacker can feed in a list of student emails from a college directory or social media and collect CVs in bulk. A CV often includes a phone number, home address, date of birth, education and work history, which is enough for identity theft, scams or harassment. For the company this is a personal-data breach, with notification duties and fines under GDPR or India's DPDP Act depending on where users are, plus serious damage to trust with students and employers.

**How bad.** High. The data is sensitive, the bucket is open to the internet, and email-based names make bulk collection easy.

**The fix.**
- Make the bucket private and turn off public listing.
- Serve CVs through the app after a permission check: the student who owns the CV, or an employer the student applied to.
- If links must be shareable, use signed URLs that expire in minutes and are tied to one file. Do not use permanent public URLs.
- Store objects under random identifiers (UUIDs), never under an email address or name.
- Validate uploads: allowed file types, a size cap, metadata stripping and a malware scan. Log downloads.
- Delete CVs when the account or application is removed, and set a retention period.

---

## 3. Unlimited 6-digit sign-in attempts

**What is wrong.** A 6-digit email code is the only sign-in step, and the note puts no limit on how many codes someone can try.

**Risk.** A 6-digit code has one million possible values. With unlimited attempts, an attacker can script guesses against a known student or employer email until one works, and can spread the attempts across many IP addresses to get past a simple block. Once inside, the attacker can read applications and CVs, change the account, or act as the student or employer. The cost is account takeovers, fake applications, exposed personal data and support time.

**How bad.** High. It is remote, scriptable and cheap, and the reward is a working account. The note already says there is no limit, so the fix is small.

**The fix.**
- Allow at most 5 wrong attempts per code, then invalidate it. Limit attempts per account and per IP, with exponential backoff.
- Limit how often a new code can be requested (for example 3 per 15 minutes per email), so an attacker cannot reset the attempt count.
- Expire codes after 5 to 10 minutes. Allow one active code at a time and mark a code dead after it is used.
- Generate codes with a cryptographically secure random generator and compare them in constant time.
- Add a CAPTCHA or a short lockout after repeated failures, and alert on spikes.
- Return the same response whether or not the email exists, so the form cannot be used to discover accounts.
- Longer term, offer passkeys or magic links.

---

## 4. Full card numbers written to logs for a year

**What is wrong.** Every payment request is logged with the full card number and expiry date, and the logs are kept for a year.

**Risk.** Card numbers in logs are readable by anyone who can open the logs: support staff, engineers, a logging vendor, or an attacker who takes over a support account. One export can expose thousands of cards and lead to fraudulent charges. Keeping full card numbers also breaks PCI DSS, which can mean fines from the card networks, higher processing fees, or losing the ability to accept cards at all. Logs are copied into backups and monitoring tools, so the exposure is wider than the main log file.

**How bad.** High. This is regulated financial data kept for a long time in a place with weaker controls than the payment system. It needs log access first, but that is a low bar inside most companies.

**The fix.**
- Stop writing card data today. Log only a payment id, amount, status and the last 4 digits.
- Use hosted card fields or tokenisation from the payment provider, so the card number never reaches your server.
- Purge existing logs and their backups, and confirm the deletion.
- Restrict log access to the few people who need it, keep logs for 30 to 90 days, and alert on card-like patterns.
- Never log the CVV. Complete a PCI self-assessment (SAQ A or A-EP) before taking more payments.

---

## 5. One shared, password-only admin login

**What is wrong.** One admin account is shared by four people and protected by a password only, with no second step.

**Risk.** A shared password cannot show who did what, so an insider action or a mistake is hard to trace. If one of the four is phished or reuses the password on another site, the attacker gets the whole admin area, and there is no second factor to stop them. When someone leaves, the password has to change for everyone, and there is no clean way to remove one person's access. Admin access can mean editing jobs, seeing user data and changing payments.

**How bad.** Medium. The impact is high, but an attacker needs a stolen or guessed password first, and the note does not say the password is weak. It ranks fifth because the other four need no credential at all.

**The fix.**
- Create one named account per admin and delete the shared account after the migration.
- Require MFA (an authenticator app or passkey) on every admin login.
- Apply least privilege: support staff do not need billing or database access.
- Add an audit log with user id, action, time and IP. Alert on new devices and bulk actions.
- Use short idle sessions, and restrict `/admin` to the office IP or a VPN as an extra layer.
- Remove access in one step when someone leaves, and review admin access every quarter.

---

## Which to fix first this week

1. **Database service key (today).** It gives everything, and it is already in every visitor's browser.
2. **Public CV bucket (this week).** Unauthenticated personal data that is easy to collect in bulk. The legal clock starts as soon as it is found.
3. **Sign-in code limit (this week).** A small change that closes a practical account-takeover path.
4. **Card data in logs (this week).** Stop the logging and purge the old data. The compliance risk is large even without a breach.
5. **Shared admin login (start this week, finish next).** Important, but it needs a stolen password first.

The first two require no account at all, so they come before anything that needs a stolen password. Issues 3 and 4 are both small fixes. I put the code limit ahead of the logs because it leads directly to account takeover. The admin issue is last on urgency, not on importance.

## Other problems I noticed

These are real but did not make the top five, because their impact is lower or they need another failure first.

- **CORS is set to `*`.** Any website can call the API from a browser. If the API ever relies on cookies, this can enable cross-site requests. Even without cookies it allows scraping and removes an origin check. Allowlist partner domains, and do not treat CORS as authorisation.
- **Backups are never tested.** A bad delete or ransomware event could become permanent. Do a restore drill, keep an encrypted copy off-site, and write down the recovery time.
- **Packages are updated only when something breaks.** Known vulnerabilities stay open for months. Add automated dependency updates and a monthly patch window.

## Scope and method

This review is based only on the written description. No systems were tested, so there may be further issues in the code and infrastructure. Severity reflects how easy the issue is to exploit and how much damage it can do.
