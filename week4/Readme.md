
# 🏥 Mediroza General Hospital — Black-box Penetration Test

**Type:** Web Application Penetration Test (Black-box)
**Format:** Gamified training lab — Networkwalks Academy
**Milestones covered:** M1 (Initial Access) → M3 (Pivot / Secondary Exposure)
**Status:** In progress (one of three target files still unsolved — see [Open Items](#-open-items))

---

## ⚠️ Disclaimer

This assessment was carried out against a **closed, purpose-built training environment** created by Networkwalks Academy for its cybersecurity students. `medirozahospital.com` is a fictional hospital with synthetic data — no real patients, employees, or organizations are involved.

All screenshots and data referenced in this README have been **redacted**: patient names are replaced with placeholders, national ID numbers / dates of birth / lab results are omitted, and no real PDFs or SQL dumps are included in this repository. This write-up documents *methodology*, not a ready-to-run exploit against a live system — it should not be reused against any target you are not explicitly authorized to test.

---

## 🎯 Objective & Scope

| Item | Detail |
|---|---|
| **Target** | `https://medirozahospital.com` |
| **Engagement type** | Black-box (no credentials, no internal knowledge provided) |
| **Rules of engagement** | Target domain only — no social engineering, no DoS, no out-of-scope actions |
| **Goal (M1)** | Gain unauthorized access to the patient portal |
| **Goal (M2)** | Extract and decrypt protected patient lab reports |
| **Goal (M3)** | Identify any further exposure reachable from the data already obtained |

---

## 🧰 Tools Used

| Tool | Purpose |
|---|---|
| `curl` | Fetching `robots.txt` and raw HTTP responses from the command line |
| Firefox + DevTools | Manual browsing, inspecting requests/forms |
| Networkwalks **Hash Calculator** (web tool) | Extracts a crackable hash from a password-protected PDF (pdf2john/hashcat-compatible format) |
| Networkwalks **Password Cracker** (web tool) | Simulates a dictionary attack against a PDF hash |
| `pdfcrack` | CLI tool that attacks a PDF's encryption directly (bypasses hash-format issues) |
| `rockyou.txt` | Classic large wordlist used for dictionary attacks |
| `qpdf` | Validates PDF structure / decrypts a PDF once the password is known |

---

## 📖 Glossary — Key Concepts

A few terms explained in detail, since this README doubles as my own revision notes.

- **Black-box pentest**: a test performed with *zero* prior knowledge of the target (no source code, no credentials, no architecture diagrams) — mimics what a real external attacker would see.
- **`robots.txt`**: a file meant to tell search-engine crawlers which paths *not* to index. It is **not** an access-control mechanism — ironically, it often reveals the exact paths an attacker should check first (here it listed `/patient/`, `/staff/`, `/old/`).
- **Directory listing**: when a web server has no `index.html`/`index.php` in a folder and is misconfigured to show the raw file list instead of a 403/404. It leaks file names, folder structure, and sometimes sensitive files (here, an exposed `error_log`).
- **User enumeration**: when an application returns *different* messages for "account doesn't exist" vs "wrong password." This lets an attacker build a list of valid usernames before even trying to log in.
- **SQL Injection (SQLi)**: when user input is concatenated directly into a SQL query instead of being parameterized. A crafted input can alter the query's logic.
- **Authentication bypass via SQLi**: a classic payload like `' OR '1'='1' -- ` turns the login query's `WHERE username='...' AND password='...'` condition into something that is always true, logging the attacker in without knowing any real password.
- **PDF encryption (RC4 / AES, Revision 3)**: PDFs can be protected with a *user password* (to open) and/or an *owner password* (to restrict printing/editing). The strength depends on the algorithm (RC4-128 is weak by modern standards) and, critically, on the password's complexity — strong encryption with a weak password is still weak.
- **Hash extraction (`pdf2john` equivalent)**: a protected PDF's password isn't stored anywhere — only values derived from it. Tools extract these values into a standardized hash string that cracking tools can test guesses against, without needing to open the PDF each time.
- **Dictionary attack**: instead of trying every possible character combination (brute-force), the attacker tests a list of likely passwords (common words, leaked passwords, etc.) — much faster when the password is weak or reused.
- **`hashcat` / John the Ripper**: industry-standard, GPU/CPU-accelerated password-cracking tools. They expect hashes in very specific formats; a malformed or non-standard hash (as happened for one file here) can make them fail even though the file is crackable.
- **`pdfcrack`**: unlike hashcat/John, it attacks the PDF file *directly* rather than a pre-extracted hash — useful as a fallback when hash extraction produces an incompatible format.
- **Metadata / document properties**: hidden fields inside a file (author, comments, software used, timestamps) that are not shown when reading the document normally but can leak clues (e.g., a filename or path referenced in a PDF's "Comments" field).
- **Pivoting**: using information or access gained from one vulnerability to reach a *different* part of the system that wasn't directly reachable before.
- **CMS fingerprinting**: identifying which Content Management System (and version) generated a file or page — often leaked through metadata, comments, or default headers — which then lets an attacker look up version-specific known vulnerabilities (CVEs).
- **Exposed backup file**: a database dump or archive left in a publicly reachable location (often "temporarily" during a migration or cleanup, then forgotten). Since it bypasses the application layer entirely, it usually exposes *raw* data with none of the access controls the live app would normally enforce.
- **Attack chain**: the full sequence linking multiple individual findings together into one narrative — showing how a low-effort first step (reading `robots.txt`) can snowball into a critical, unauthenticated breach of HR and financial data.

---

## 🗺️ Methodology & Walkthrough

### M1 — Initial Access

**Step 1 — Passive reconnaissance**
Checked `robots.txt` via `curl`. It disclosed three disallowed (but still publicly reachable) paths: `/patient/`, `/staff/`, `/old/`, plus a `sitemap.xml`.

> 💡 *Note to self: always check `robots.txt` and `sitemap.xml` first — site owners use them to hide paths from search engines, not from attackers.*

**Step 2 — Directory listing discovered**
Navigating to `/patient/` directly returned a full directory index: a `reports/` folder, `login.php`, `logout.php`, `portal.php`, `download.php`, and a 262 KB `error_log` file.

> 💡 *A `error_log` of that size, left public, is itself a finding — it can leak stack traces, file paths, or query fragments useful for further attacks.*

**Step 3 — Testing the login form / user enumeration**
Tried invalid credentials (`bob`/`test123`) → **"Username not found."**
Tried a different username (`admin`/`test123`) → **"Incorrect password."**
→ The two distinct messages confirm the app is vulnerable to **username enumeration**.

**Step 4 — SQL Injection payload**
Injected the following into the **Username** field of the login form:

```
' OR '1'='1' -- ' OR '1'='1' # admin' OR '1'='1
```

This exploits the lack of input sanitization in the login query, turning the authentication check into an always-true condition.

**Step 5 — Access granted**
Login succeeded with **no valid password**, landing on the **"My lab reports"** page of the patient portal — M1 objective achieved. The page listed 3 password-protected PDF lab reports belonging to three distinct (redacted) patients.

---

### M2 — Data Extraction

**Step 6 — Confirming PDF protection**
Downloading and opening any of the 3 PDFs prompted for a password — client-side encryption, not something visible from the portal UI.

**Step 7 — Hash extraction**
Used the Networkwalks **Hash Calculator** tool: uploading a PDF (parsed locally, nothing sent to a server) extracted a `$pdf$...` hash string in a hashcat/John-compatible format, along with metadata confirming **Revision 3, 128-bit key, PDF 1.4**.

**Step 8 — File 1: cracked successfully**
Ran the extracted hash through the **Password Cracker** tool with its built-in 100-word list.
Result: **match found almost immediately** — the password was a classic weak numeric sequence.
→ PDF opened, confidential lab report content visible (now redacted for this repository).

**Step 9 — File 2: wordlist exhausted**
Same process, but the built-in 100-word list was **exhausted with no match** — the tool explicitly flagged that a **larger wordlist is required**.
→ Marked as an **open item**; the next step would be to re-run the attack with a bigger list (e.g., a trimmed `rockyou.txt`).

**Step 10 — File 3: tooling failure → fallback method**
- Extracted the hash the same way as before.
- Attempted to crack it with `hashcat` (mode 10500, the mode for PDF) and John the Ripper → **both rejected the hash** (`"Token length exception"` / `"No password hashes loaded"`), even though `qpdf --check` confirmed the file itself was structurally valid.
- **Fallback:** ran `pdfcrack` directly against the PDF file (not the extracted hash) with `rockyou.txt`:
  ```
  pdfcrack -w /usr/share/wordlists/rockyou.txt ~/Downloads/patient_report_3.pdf
  ```
  → Successfully recovered a **symbol-based password**, confirming the file's encryption parameters (`V:2 R:3`, 128-bit, FileID) in the process.
- PDF opened successfully with the recovered password.

> 💡 *Key lesson: don't assume one tool/format works for every file. `pdf2john`-style extraction isn't always compatible with every hash-cracking tool — attacking the file directly with `pdfcrack` is a useful fallback.*

---

### M3 — Pivot / Secondary Exposure

**Step 11 — Decrypting the recovered PDF for inspection**
With the password cracked in Step 10, the PDF was fully decrypted with `qpdf`:
```
qpdf --password='<recovered_password>' --decrypt patient_report_3.pdf patient_report_3_decrypted.pdf
```

**Step 12 — Reviewing metadata, not just content**
Running `exiftool` against the decrypted file — rather than just reading the visible lab results — surfaced hidden document properties: a `Creator` field confirming **Mediroza CMS 1.4.2**, and an **`Comments`** field left behind by whoever generated the file, referencing that a database backup had been *"moved to `/old/` before site migration"* and should *not be deleted*.

> 💡 *This is the pivot: a field nobody was meant to read turned a solved CTF-style task into a lead toward a completely different part of the file system.*

**Step 13 — Following the lead**
Navigated to `https://medirozahospital.com/old/` → another unprotected **directory listing**, this time exposing a single file: a SQL database backup (~7 KB).

**Step 14 — Downloading and reviewing the backup**
The backup turned out to be a full MySQL dump of the hospital's internal `mediroza_hr` database, containing two complete tables:
- `staff` — ~30 records (name, job title, department, email, phone, **national ID number**, monthly salary, start date)
- `shareholders` — records of ownership stakes in the institution

→ **F4 confirmed**: unauthenticated exposure of internal HR and financial data, reachable purely by following a forgotten path referenced in file metadata — no credentials or further exploitation required.

> 💡 *Lesson: metadata review (EXIF/PDF properties) is an easy step to skip — but it's a common source of accidental data leakage (file paths, internal usernames, old backup locations, software versions). A single forgotten comment field turned a "finished" task into a full secondary breach.*

**Full chain, end to end:**
`robots.txt` → directory listing → SQLi auth bypass → access to PDFs → PDF password cracked → PDF metadata → forgotten `/old/` path → SQL backup → HR & shareholder data exposed.

---

## 📊 Findings Summary (masked)

| # | Finding | Location | Risk |
|---|---|---|---|
| F1 | SQL Injection — authentication bypass | `/patient/login.php` | Critical |
| F2 | Directory listing / information disclosure | `/patient/` | Medium |
| F3 | Weak PDF passwords (encryption cracked) | 3 lab report PDFs | High |
| F4 | Exposure of HR & shareholder data via forgotten backup | `/old/mediroza_db_backup_2019.sql` | Critical |

---

## 🛡️ Remediation Takeaways

- **SQLi** → use parameterized queries / an ORM; never concatenate user input into SQL.
- **Directory listing** → disable it at the web server level (`Options -Indexes` on Apache); move logs outside the public web root.
- **Weak PDF passwords** → enforce strong, randomly generated passwords for any document containing sensitive data; distribute the password via a separate channel from the file.
- **HR/shareholder data exposure (F4)** → never leave backup files in a web-accessible path, even "temporarily" during a migration; backups should be stored outside the web root, access-controlled, and encrypted at rest. Outdated CMS versions referenced in file metadata should also be flagged for patching.
- **General** → metadata/properties should be scrubbed before sharing files publicly; error logs should never be reachable from the web root.

---

## 📂 Open Items

- [ ] Re-attempt `patient_report_2.pdf` with an extended wordlist.
- [x] ~~Document the M3 pivot finding in full once M2 is complete.~~
- [ ] Write the final M4 report (Executive Summary, full findings, CVSS-style risk ratings, remediation plan).

---

## 🗒️ Personal Notes (for revision)

- `robots.txt` / `sitemap.xml` = reconnaissance goldmine, check first, always.
- Different error messages on login = enumeration risk — should always be generic ("Invalid username or password").
- One failed tool ≠ dead end — know at least one alternative method per task category (e.g., `pdfcrack` as a fallback to `hashcat`/John for PDFs).
- Always check file **metadata**, not just content — it's an easy pivot source (this lab: a `Comments` field alone led to a critical HR/financial data breach).
- A "temporary" file left in a public path during a migration is a very common real-world finding — always check for `/old/`, `/backup/`, `/tmp/`-style paths.
- Document every step **as you go** (tool, command, result, screenshot) — it's 10x harder to reconstruct a report afterward from memory.
