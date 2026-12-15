# Prerequisites Required for MSc Cybersecurity (Manchester, UK)

If you are starting a Master's in Cybersecurity with **zero prior IT or technical knowledge**, these are the **7 core prerequisites** you need before classes begin. Everything is in this single file—no jumping between separate documents.

---

## 1. Which Prerequisites Are Required for Each Module?

Use this table to see **what you must learn before each module** and roughly how long each foundation takes for a complete beginner:

| Module | Required Prerequisites | Technical Level | Estimated Prep Time |
| :--- | :--- | :--- | :--- |
| **1. Network Security** | **Prereq 2** (Networks, IPs, Ports, DNS, HTTP/HTTPS) + **Prereq 4** (Encryption/TLS) | Medium | 5–7 hours |
| **2. Penetration Testing** | **Prereq 1** (Linux terminal) + **Prereq 2** (Networking) + **Prereq 5** (Web, Cookies, APIs, SQL) + **Prereq 6** (Light Python) | High | 10–12 hours |
| **3. Digital Forensics** | **Prereq 1** (Hardware: RAM vs SSD, File deletion, OS) + **Prereq 4** (SHA-256 Hashing) | Medium | 4–6 hours |
| **4. InfoSec Management & Compliance** | **Prereq 3** (CIA Triad, Risk = Likelihood × Impact) + **Prereq 7** (UK GDPR, ISO 27001, Cyber Essentials) | Low (No coding!) | 3–4 hours |
| **5. Operating Systems Security** | **Prereq 1** (OS, Users vs `root`, Processes, `rwx` permissions) | Medium | 4–5 hours |
| **6. Distributed Systems Security** | **Prereq 1** (OS) + **Prereq 2** (Networking) + **Prereq 4** (Public/Private Keys & Certificates) + **Prereq 5** (APIs/JSON) | High | 8–10 hours |
| **7. Responsible Technology** | **Prereq 7** (UK legal/academic basics) + Critical writing & awareness of AI/privacy in society | Low (No coding!) | 2–3 hours |
| **8. Preparation for Placement** | Early career readiness (UK CV rules, LinkedIn, TryHackMe portfolio, STAR stories) | Low (No coding!) | 3–4 hours |
| **9. Cybersecurity Master's Project** | **Prereq 7** (Reading academic papers, Ethics, Referencing) + foundations from Modules 1–7 | Medium–High | Ongoing |

---

## 2. The 7 Required Prerequisites (Explained From Scratch)

---

### Prerequisite 1: Computer Hardware, Operating Systems & Linux Basics
**Needed for:** Modules 1, 2, 3, 5, 6

#### 1.1 Inside a Computer (The Office Analogy)
* **CPU (Processor):** The **worker's brain**—does calculations and runs instructions fast.
* **RAM (Memory):** The **desk surface**—holds apps and files you are actively using right now. **When power turns off, RAM is wiped completely clean.**
* **Hard Drive / SSD (Storage):** The **filing cabinet**—keeps photos, documents, and software permanently even when shut down.
* **Bits & Bytes:** Deep down, computers only store electrical switches (`1` = ON, `0` = OFF). One `0` or `1` is a **bit**; **8 bits** make a **byte** (enough for one letter like `A`).

#### 1.2 Operating Systems, Users & `root`
* **Operating System (OS):** Software like **Windows**, **macOS**, or **Linux** acts as the **office manager** controlling hardware and files. Most servers and security tools (**Kali Linux**) use **Linux** because it is free, stable, and controlled easily via text commands.
* **Standard User vs. `root`:** A normal user can only touch their own files; **`root`** is the master-key super-administrator on Linux. Putting **`sudo`** ("SuperUser Do") before a command runs that command as `root`.
* **Process:** Any program currently running (e.g., Chrome or hidden malware).
* **Why "Deleting" Doesn't Erase Data:** Emptying the Recycle Bin just rips the file's entry out of the index book and marks the disk space "available"—until overwritten, forensics tools can still recover it!

#### 1.3 Essential Linux Terminal Commands

| Command | Meaning | Example |
| :--- | :--- | :--- |
| `pwd` | Show current folder ("Where am I?") | `pwd` → `/home/alex` |
| `ls -la` | List all files (including hidden files & permissions) | `ls -la` |
| `cd` | Open another folder (`cd ..` goes up one folder) | `cd Documents` |
| `cat` | Print the text inside a file | `cat notes.txt` |
| `mkdir` | Create a new folder | `mkdir labs` |
| `cp` / `mv` | Copy (`cp`) or Move/Rename (`mv`) a file | `mv old.txt new.txt` |
| `rm` | Delete a file permanently (no Recycle Bin!) | `rm temp.txt` |
| `grep` | Search for text inside files | `grep "Failed" auth.log` |
| `whoami` | Show your current username | `whoami` |
| `chmod` | Change file permissions (`rwx`) | `chmod +x script.sh` |
| `sudo` | Run a command as `root` administrator | `sudo apt update` |

#### 1.4 File Permissions (`rwx`)
Running `ls -la` shows permission codes like `-rw-r-----`:
* **3 Permissions:** `r` = **Read**, `w` = **Write**, `x` = **Execute** (run as program).
* **3 Groups (in order):** **Owner** (`rw-`) | **Group** (`r--`) | **Others** (`---`).
* **Rule:** Follow the **Principle of Least Privilege**—never give "Others" access to secret files or run normal apps as `root`.

#### 1.5 Where to Practice Safely (On Your Own Laptop)
You do **not** need to erase Windows or Mac to learn Linux:
* **Easiest (Zero Setup):** Use **TryHackMe** (`tryhackme.com`), which opens a live Linux terminal right inside your web browser.
* **Windows Built-In Option (WSL):** Windows 10/11 can run an official Ubuntu Linux terminal inside Windows (**Windows Subsystem for Linux**).
* **Virtual Machine (VM):** Install free **VirtualBox** to run a practice Linux computer (e.g., Ubuntu or Kali Linux) inside a safe window on your laptop—if you break something inside the VM, you simply reset it!

---

### Prerequisite 2: How the Internet & Networks Work
**Needed for:** Modules 1, 2, 6

#### 2.1 IP Address vs. MAC Address
* **IP Address:** A computer's **postal street address** (e.g., `142.250.180.14`).
  * **Public IP:** Your router's address visible on the global internet.
  * **Private IP:** Internal room numbers inside home/office Wi-Fi (e.g., `192.168.1.15`).
* **MAC Address:** A permanent **factory serial number** burned into your Wi-Fi/network card (`00:1A:2B:3C:4D:5E`), used locally on the same Wi-Fi/cable network.

#### 2.2 Ports (Apartment Door Numbers)
One server (one IP) runs multiple apps at once. **Ports** (`0–65535`) act like **apartment doors** guiding traffic to the right app:

| Port | Service | Meaning |
| :-: | :--- | :--- |
| **22** | **SSH** | Encrypted text remote login to manage a Linux server. |
| **53** | **DNS** | Internet's phonebook (converts names like `bbc.co.uk` into IPs). |
| **80** | **HTTP** | Unencrypted websites (anyone on the wire can read traffic!). |
| **443** | **HTTPS** | Encrypted websites (padlock icon—safe). |
| **3389** | **RDP** | Windows graphical Remote Desktop login. |

#### 2.3 DNS, Subdomains, Packets, TCP vs. UDP, Firewalls & VPNs
* **DNS & Subdomains:** Translates human names (`manchester.ac.uk`) into IP addresses automatically. A **subdomain** is a prefix separating sections of a site (e.g., `mail.google.com` and `drive.google.com` are two subdomains—and often two separate servers—under `google.com`).
* **Packets:** Large files are chopped into tiny envelopes (**packets**) labeled with Source IP, Destination IP, and data (**payload**).
* **TCP vs. UDP:** **TCP** is *tracked signed-for delivery* (checks nothing was lost—used for websites/downloads). **UDP** is *throwing postcards* (faster, no receipt checks—used for video calls/gaming/DNS).
* **Router:** Directs packets between networks. **Firewall:** Security guard allowing/blocking packets by rule. **VPN:** Encrypted tunnel hiding your traffic on public Wi-Fi.
* **The TCP/IP 4-Layer Model (Envelopes Inside Envelopes):** When you send a message online, it gets wrapped in 4 layers like nested envelopes:
  1. **Application Layer:** Your message/app data (HTTP/HTTPS, DNS, SSH).
  2. **Transport Layer:** Adds Port numbers & delivery rules (TCP or UDP).
  3. **Internet Layer:** Adds Source & Destination **IP addresses**.
  4. **Network Access Layer:** Adds **MAC addresses** and sends electrical/Wi-Fi signals across cables or air.

---

### Prerequisite 3: The Cybersecurity Mindset (CIA Triad & Risk)
**Needed for:** All 9 Modules (especially Module 4)

* **The CIA Triad (3 Core Security Goals):**
  1. **Confidentiality:** Keep secrets secret (only authorized users can read data). *Example defense: encryption, MFA.*
  2. **Integrity:** Keep data accurate and untampered (no unauthorized edits). *Example defense: hashing, digital signatures.*
  3. **Availability:** Keep systems working when needed. *Example defense: backups, DDoS protection.*
* **Asset, Threat, Vulnerability, Risk:**
  * **Asset:** Something valuable (customer data, laptop).
  * **Vulnerability:** A weakness/flaw (unpatched bug, password `123456`).
  * **Threat:** Danger that could exploit a flaw (hacker, phishing email, flood).
  * **Risk:** `Likelihood × Impact` if a threat exploits a vulnerability.
* **Authentication vs. Authorization:**
  * **Authentication ("Who are you?"):** Showing ID at reception (password + 2FA phone code).
  * **Authorization ("What can you access?"):** Which doors your hotel keycard unlocks (your room yes, manager's office no).
* **Social Engineering & Phishing (Attacking Humans, Not Software):** Even the strongest lock fails if someone tricks you into handing over the key! **Social engineering** manipulates people into breaking security rules; **Phishing** is the most common form—sending fake urgent emails, texts (**smishing**), or calls (**vishing**) pretending to be your bank, HMRC, or university IT to steal passwords or install malware.

---

### Prerequisite 4: Cryptography Basics
**Needed for:** Modules 1, 3, 5, 6

* **Encryption (Two-Way):** Scrambles readable **plaintext** into **ciphertext** with a key, and **decrypts** it back with the key.
* **Hashing (One-Way — e.g., SHA-256):** Runs data through a one-way blender to make a fixed-length **digital fingerprint**. You **cannot** reverse a hash back into the file! Changing even 1 capital letter changes the whole hash (*avalanche effect*)—proving whether evidence or files were tampered with.
* **Symmetric vs. Asymmetric Encryption:**
  * **Symmetric (e.g., AES):** One shared key locks and unlocks (super fast, used for bulk data).
  * **Asymmetric (e.g., RSA):** Two keys—a **Public Key** (open padlock anyone can lock messages with) and a secret **Private Key** (only you can unlock it). **Digital Signatures** flip this: sign with Private Key, anyone verifies with Public Key.
* **Digital Certificates & Certificate Authorities (CAs):** How does your browser know `barclays.co.uk`'s padlock is really Barclays and not a fake lookalike? Barclays gets a **Digital Certificate** (an unforgeable digital passport holding their Public Key) signed by a trusted global referee called a **Certificate Authority (CA)**. Your browser already trusts top CAs built in, so it checks the signature automatically!
* **How HTTPS (TLS) Works:** Uses Asymmetric crypto first to verify the website's **Digital Certificate** and safely agree on a temporary secret key, then switches to fast Symmetric AES encryption for your browsing.

---

### Prerequisite 5: How Websites, Cookies, APIs & Databases Work
**Needed for:** Modules 2 & 6

* **Client, Server & API (Restaurant Analogy):**
  * **Client (Browser/App):** Customer reading the menu (`HTML`/`CSS`/`JavaScript` running in your browser).
  * **Server (Kitchen):** Remote computer storing data and handling requests.
  * **API (Waiter):** Carries structured requests (`GET /balance`) and brings back **JSON** data (`{"user": "Sara", "balance": 250}`).
* **HTTP Status Codes (How Servers Reply):** When your browser asks for a page, the server replies with a 3-digit code:
  * **`200 OK`** = Page loaded normally.
  * **`403 Forbidden`** = Server knows what you asked for, but you lack permission.
  * **`404 Not Found`** = That webpage/file does not exist.
  * **`500 Internal Server Error`** = The server crashed while processing your request (often a clue during Penetration Testing!).
* **Browser Cookies:** Small "VIP wristband" text stored in your browser after logging in so you stay logged in across page clicks.
* **Databases & SQL:** Websites store records in table-based databases queried with **SQL** (`SELECT email FROM users WHERE id = 42;`).
  * **SQL Injection (SQLi):** Gluing unvalidated user input straight into SQL lets attackers type `' OR 1=1 --` to dump data *(fixed with **parameterized queries**)*.
  * **IDOR (Broken Access Control):** Changing `/profile?id=105` to `id=106` and seeing someone else's account because Authorization wasn't checked.
* **CVE & Zero-Day:** A **CVE** is a public ID catalog number for a known bug (`CVE-2021-44228`); a **Zero-Day** is a brand-new secret bug with *zero days* of available patches.

---

### Prerequisite 6: Beginner Python & Scripting Basics
**Needed for:** Modules 2, 5, 9

You do **not** need to be a software developer—just learn to read short scripts. Start with this **5-line warm-up**:

```python
ports = [80, 443]           # A list of two port numbers
for p in ports:             # Check each port one by one
    if p == 443:
        print("Port 443 is encrypted (HTTPS)")
    else:
        print("Port", p, "is NOT encrypted!")
```

Now read a slightly larger **10-line security script** using a dictionary (`counts`) to spot repeated failed logins:

```python
failed_logins = ["192.168.1.5", "10.0.0.8", "192.168.1.5", "192.168.1.5"]
counts = {}                 # Empty scorebook to count failures per IP
for ip in failed_logins:
    counts[ip] = counts.get(ip, 0) + 1   # Add 1 to this IP's count

for ip, total in counts.items():
    if total >= 3:
        print(f"ALERT: {ip} had {total} failed logins — block this IP!")
```

---

### Prerequisite 7: UK Frameworks, Laws & Academic Research Basics
**Needed for:** Modules 2, 4, 7, 8, 9

* **UK Computer Misuse Act 1990:** Accessing or altering any computer system **without written authorization** is a criminal offence—practice strictly on TryHackMe, Hack The Box, or your own virtual machines!
* **NCSC Cyber Essentials (5 Core Controls):** (1) Firewalls, (2) Secure configuration, (3) User access control (least privilege + MFA), (4) Malware protection, (5) Patching critical updates within 14 days.
* **UK GDPR (7 Core Principles):** Lawfulness/fairness/transparency, Purpose limitation, Data minimisation, Accuracy, Storage limitation, Integrity & confidentiality, Accountability. *(Serious breaches must be reported to the **ICO** within 72 hours.)*
* **ISO/IEC 27001:** Global framework for an **Information Security Management System (ISMS)** across people, processes, and technology.
* **Academic Reading & Referencing:** Skim **Title & Abstract** → **Introduction & Conclusion** → **Method & Results**. Always cite sources properly (**Harvard** or **IEEE** style).

---

## 3. Pre-Arrival Readiness Checklist & Free Resources

Tick these off before Week 1 in Manchester:

- [ ] Understand CPU vs. RAM vs. SSD and why RAM clears on power-off.
- [ ] Practice basic Linux commands (`pwd`, `ls -la`, `cd`, `cat`, `grep`, `chmod`, `sudo`) on **TryHackMe — *Pre Security* path** (free/browser-based).
- [ ] Memorize the Big 5 Ports (`22`, `53`, `80`, `443`, `3389`) and explain DNS + HTTPS in 3 sentences.
- [ ] Explain the **CIA Triad** and **Authentication vs. Authorization** with a real-life example.
- [ ] Understand **Encryption vs. Hashing** and try hashing a text file with SHA-256 (`Get-FileHash` on Windows or `shasum -a 256` on Mac).
- [ ] Read and trace a 10-line Python `for` loop and `if/else` check (try **freeCodeCamp Python for Beginners**).
- [ ] Skim the 5 controls of **Cyber Essentials** on the official **UK NCSC (`ncsc.gov.uk`)** website.
- [ ] Watch **Professor Messer (YouTube)** free **Network+** / **Security+** intro videos or **Harvard CS50 Cybersecurity**.

---

## 4. Quick Self-Check (5 Questions + Answers)

Try answering these without scrolling up:

1. **Q1:** Why shouldn't a forensic investigator immediately pull the power cable out of a hacked computer?
2. **Q2:** If a file has Linux permissions `-rw-r--r--`, who can read it?
3. **Q3:** What is the difference between **Port 80** and **Port 443**, and who verifies that a website's HTTPS padlock is genuine?
4. **Q4:** A site shows your profile at `/profile?id=10`, and changing it to `id=11` shows someone else's account. Did the site fail **Authentication** or **Authorization**?
5. **Q5:** What happens to a file's **SHA-256 hash** if you change a single capital letter inside the file?

### Answers
1. **A1:** Powering off wipes **RAM** completely, destroying live evidence like active malware, network connections, and encryption keys.
2. **A2:** **Everyone** on the system—the Owner (`rw-`), the Group (`r--`), and **Others** (`r--`) can all read it.
3. **A3:** Port `80` is unencrypted **HTTP**; Port `443` is encrypted **HTTPS**. A trusted **Certificate Authority (CA)** signs the site's Digital Certificate so your browser trusts the padlock.
4. **A4:** **Authorization** (IDOR / Broken Access Control)—the site already knew *who* you were, but failed to check *whether you were allowed* to view `id=11`.
5. **A5:** The entire 64-character SHA-256 hash changes completely (*avalanche effect*).
