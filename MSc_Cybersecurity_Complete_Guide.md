# MSc Cybersecurity (Manchester, UK) — Complete Beginner's Study Guide

Welcome! This single, self-contained guide is designed for someone starting a **Master's in Cybersecurity in Manchester, UK with zero prior IT or cybersecurity background**. Everything is arranged in **proper reading order** from start to finish—no jumping between separate files.

## Table of Contents
* **Part 1:** [Big-Picture Overview, Learning Roadmap & UK Study Tips](#part-1-big-picture-overview-learning-roadmap--uk-study-tips)
* **Part 2:** [Absolute Beginner Foundations (Learn These First)](#part-2-absolute-beginner-foundations-learn-these-first)
  * [2.1 Computers, Operating Systems & Linux Basics](#21-computers-operating-systems--linux-basics)
  * [2.2 How the Internet & Networks Work](#22-how-the-internet--networks-work)
  * [2.3 The CIA Triad & Security Thinking](#23-the-cia-triad--security-thinking)
  * [2.4 Cryptography Made Simple](#24-cryptography-made-simple)
  * [2.5 How Websites, APIs & Databases Work](#25-how-websites-apis--databases-work)
  * [2.6 Beginner Python & Scripting Basics](#26-beginner-python--scripting-basics)
  * [2.7 UK Frameworks & MSc Research Cheat Sheet](#27-uk-frameworks--msc-research-cheat-sheet)
* **Part 3:** [All 9 MSc Modules — Every Concept Explained From Scratch](#part-3-all-9-msc-modules--every-concept-explained-from-scratch)
  * [Module 1: Network Security](#module-1-network-security)
  * [Module 2: Penetration Testing](#module-2-penetration-testing-ethical-hacking)
  * [Module 3: Digital Forensics](#module-3-digital-forensics)
  * [Module 4: Information Security Management & Compliance](#module-4-information-security-management--compliance)
  * [Module 5: Operating Systems Security](#module-5-operating-systems-security)
  * [Module 6: Distributed Systems Security](#module-6-distributed-systems-security)
  * [Module 7: Responsible Technology](#module-7-responsible-technology)
  * [Module 8: Preparation for Placement](#module-8-preparation-for-placement)
  * [Module 9: Cybersecurity Master's Project](#module-9-cybersecurity-masters-project-msc-dissertation)
* **Part 4:** [8-Week "Zero-to-Ready" Pre-Study Schedule](#part-4-8-week-zero-to-ready-pre-study-schedule)
* **Part 5:** [Practice Exercises & Full Answer Key](#part-5-practice-exercises--full-answer-key)

---

# Part 1: Big-Picture Overview, Learning Roadmap & UK Study Tips

## 1.1 All 9 Modules at a Glance

| # | Module | Plain-English Summary | Main Prerequisites | Example |
| :- | :--- | :--- | :--- | :--- |
| 1 | **Network Security** | Protecting data moving across networks and blocking unauthorized traffic at network gates. | IP, ports, DNS, HTTP/HTTPS, TCP/UDP | Using HTTPS/VPN on café Wi-Fi to stop eavesdropping; firewall blocking port 22. |
| 2 | **Penetration Testing** | Legal "ethical hacking" to find and report security flaws before criminals exploit them. | Networking, Linux terminal, Web & SQL | Testing a login box with `' OR 1=1 --` to uncover SQL Injection and reporting the fix. |
| 3 | **Digital Forensics** | Acting as a digital detective after a crime/breach while keeping evidence court-valid. | File systems, RAM vs Disk, SHA-256 hashing | Cloning a suspect's laptop read-only, verifying hash, recovering deleted files & USB logs. |
| 4 | **InfoSec Management & Compliance** | Policies, risk management, laws, and security standards for people & businesses. | CIA Triad, common threats (no coding) | A UK hospital following UK GDPR (72-hr breach reporting) and ISO 27001 risk controls. |
| 5 | **Operating Systems Security** | Locking down Windows/Linux so rogue apps or users cannot hijack the whole computer. | OS users/admin (`root`), processes, `rwx` | Running a web app as restricted `www-data` instead of `root` so breaches stay contained. |
| 6 | **Distributed Systems Security** | Securing modern multi-server, cloud, and microservice apps where machines must verify trust. | Networking, OS, cloud & crypto basics | Using mTLS certificates + short-lived JWT tokens so a hacked Cart service can't fake Payments. |
| 7 | **Responsible Technology** | Ethics, privacy, AI fairness, sustainability, and human impact of security & tech. | Critical thinking, tech awareness | Privately notifying a medical-device vendor of a flaw before publishing so patients stay safe. |
| 8 | **Preparation for Placement** | Career bootcamp: UK CVs, interviews, portfolios, and landing a 6–12 month placement. | Early preparation, portfolio building | Turning a Wireshark lab into an impact-focused UK CV bullet and practicing STAR answers. |
| 9 | **Cybersecurity Master's Project** | Independent 60-credit dissertation: researching, building/evaluating, and writing 10k–15k words. | Modules 1–7 + research & referencing | Building and testing a Python phishing-detector or studying Cyber Essentials adoption in UK charities. |

## 1.2 Visual Learning Roadmap

```mermaid
flowchart TD
    Pre["Part 2: Foundations (OS, Networking, CIA Triad, Crypto, Web/SQL, Basic Python)"]
    M1["1. Network Security"]
    M2["2. Penetration Testing"]
    M3["3. Digital Forensics"]
    M4["4. InfoSec Management and Compliance"]
    M5["5. Operating Systems Security"]
    M6["6. Distributed Systems Security"]
    M7["7. Responsible Technology"]
    M8["8. Preparation for Placement"]
    M9["9. Cybersecurity Master's Project"]

    Pre --> M1
    Pre --> M5
    Pre --> M3
    M1 --> M2
    M5 --> M2
    M1 --> M6
    M5 --> M6
    Pre --> M4
    M4 --> M7
    M1 --> M9
    M2 --> M9
    M3 --> M9
    M4 --> M9
    M5 --> M9
    M6 --> M9
    M7 --> M9
    M8 -. "Job prep alongside modules" .-> M9
```

## 1.3 UK Academic Survival Tips (Manchester MSc)
* **180 Credits Total:** Typically 120 credits of taught modules (Autumn + Spring) and 60 credits for your Summer Master's Project.
* **Critical Evaluation Beats Memorization:** UK markers reward *why* a tool, policy, or defense works, its *limitations*, and *evidence* from peer-reviewed papers (IEEE, ACM, USENIX) or UK NCSC guidance.
* **Academic Integrity & Referencing:** Always cite sources properly (usually **Harvard** or **IEEE** style, depending on your department). Never copy-paste text without quotation marks and citation.
* **Legal Warning:** Never test hacking tools against real websites, university Wi-Fi, or anyone else's devices. Only practice on authorized labs like **TryHackMe**, **Hack The Box**, or your own local virtual machines. Under the **UK Computer Misuse Act 1990**, unauthorized testing is a criminal offence.

---

# Part 2: Absolute Beginner Foundations (Learn These First)

Read these **7 short foundation lessons** before diving into the Master's modules. Every single technical term is explained in plain English with everyday analogies.

## 2.1 Computers, Operating Systems & Linux Basics

### Inside a Computer (The Office Analogy)
Imagine a computer as an office worker at a desk:
* **CPU (Processor):** The **worker's brain**. It reads instructions and does calculations very fast.
* **RAM (Memory):** The **desk surface**. Whatever you are currently working on (open browser tabs, Word document) sits on the desk for fast access. **Important:** When power turns off, the desk is wiped clean!
* **Hard Drive / SSD (Storage):** The **filing cabinet**. Saves your photos, apps, and documents permanently even when shut down.
* **Bits & Bytes (How Data Is Stored):** Deep down, computers only understand electrical switches (`1` = ON, `0` = OFF). One `0` or `1` is a **bit**; **8 bits** together make a **byte** (enough to store one letter like `A`). A 1-megabyte photo is roughly 1 million bytes!

> **Why this matters:** In *Digital Forensics*, investigators capture **RAM** before turning off a hacked computer because active malware and encryption keys might exist *only* on the "desk" (RAM), never saved to the "filing cabinet" (disk).

### What Is an Operating System (OS)?
Software like **Windows**, **macOS**, or **Linux** is the **office manager**. Apps (Chrome, Word, games) cannot touch hardware directly—they must ask the OS. Most internet servers, cloud systems, and security tools (like **Kali Linux**) run on **Linux** because it is free, customizable, stable, and easily controlled via text commands.

### Users, Admin (`root`), and Processes
* **Standard User:** Can open their own files and run normal apps, but cannot change system-wide settings.
* **Administrator / `root`:** The building master-key holder. On Linux, the super-admin is called **`root`**. Prefixing a command with **`sudo`** ("SuperUser Do") means *"run this one command with admin power."*
* **Process:** Any program currently running (e.g., Chrome is a process; background malware is also a process).

### Why "Deleting" a File Doesn't Instantly Erase It
When you delete a file and empty the Recycle Bin, the computer doesn't scrub the filing cabinet. It simply **rips the page out of the index book** and marks that shelf space as "available for new files." Until new data overwrites that spot, **Digital Forensics** tools can still recover the old file.

### Essential Linux Commands
Typing commands in a **Terminal** is faster and easier to automate than clicking folders:

| Command | Meaning | Example |
| :--- | :--- | :--- |
| `pwd` | **P**rint **W**orking **D**irectory ("Where am I?") | `pwd` → `/home/alex` |
| `ls` | **L**i**s**t files in the current folder (`ls -la` shows hidden files & permissions) | `ls -la` |
| `cd` | **C**hange **D**irectory (open a folder) | `cd Documents` (`cd ..` goes up) |
| `cat` | Show the contents of a small text file | `cat notes.txt` |
| `mkdir` | **M**a**k**e a new folder (**dir**ectory) | `mkdir labs` |
| `cp` | **C**o**p**y a file | `cp notes.txt backup.txt` |
| `mv` | **M**o**v**e or rename a file | `mv old.txt new.txt` |
| `rm` | **R**e**m**ove (delete) a file — careful, no Recycle Bin! | `rm temp.txt` |
| `grep` | Search for a word inside files | `grep "Failed" auth.log` |
| `whoami` | Shows which user account you are currently using | `whoami` |
| `chmod` | Change file permissions (**r**ead, **w**rite, e**x**ecute) | `chmod +x script.sh` |
| `sudo` | Run a command as `root` (admin) | `sudo apt update` |

### Linux File Permissions (`rwx`) & Least Privilege
Running `ls -la` shows permission codes like `-rw-r-----`:
* **3 Permissions:** `r` = **Read**, `w` = **Write** (edit/delete), `x` = **Execute** (run as program).
* **3 Groups (in order):** **Owner** (you) | **Group** (your team) | **Others** (everyone else).

So `-rw-r-----` means Owner can read/write (`rw-`), Group can only read (`r--`), and Others have zero access (`---`). Never give `rwx` to "Others" on private keys or password files.

### Where to Practice Linux Safely
You don't need to wipe Windows or Mac to learn Linux: use browser-based **TryHackMe** (`tryhackme.com`), Windows' built-in **WSL (Windows Subsystem for Linux)**, or free **VirtualBox** virtual machines inside a safe window on your laptop.

---

## 2.2 How the Internet & Networks Work

### IP Address vs. MAC Address
* **IP Address (Internet Protocol):** Like a **postal street address** (e.g., `142.250.180.14`). Tells the internet *where* to send data.
  * **Public IP:** Visible on the global internet (your home router's outside address).
  * **Private IP:** Used *inside* your home or office (like `192.168.1.15`—internal office room numbers).
* **MAC Address:** Like a **hardware serial number** burned into your Wi-Fi/network card at the factory (`00:1A:2B:3C:4D:5E`), used locally on the same Wi-Fi/cable network.

### Ports (Apartment Door Numbers)
One server (one IP) runs many services at once. **Ports** (`0` to `65535`) act like **apartment doors** so traffic reaches the right app:

| Port | Protocol / Service | Plain-English Meaning |
| :-: | :--- | :--- |
| **22** | **SSH** (Secure Shell) | Encrypted remote terminal login to manage a Linux server. |
| **53** | **DNS** (Domain Name System) | Translates domain names (`manchester.ac.uk`) into IP addresses. |
| **80** | **HTTP** | Unencrypted web traffic (anyone snooping on the wire can read it). |
| **443** | **HTTPS** | Encrypted web traffic (safe—padlock icon in your browser). |
| **3389** | **RDP** (Remote Desktop) | Graphical remote login to a Windows computer. |

### DNS (The Internet's Phonebook) & Subdomains
When you type `bbc.co.uk`: (1) your laptop asks a **DNS server** for its IP address, (2) DNS replies with `151.101.0.81`, and (3) your browser connects to `151.101.0.81` on **Port 443 (HTTPS)**.
* **Subdomain:** An extra prefix added before a website's main name to separate sections—for example, `mail.google.com` and `drive.google.com` are two different **subdomains** (and often different servers!) belonging to `google.com`.

### Packets, TCP vs. UDP
Large files are chopped into tiny envelopes called **Packets** (with "From IP", "To IP", and data):
* **TCP (Transmission Control Protocol):** Like **tracked, signed-for delivery**. Ensures every packet arrives in order and resends lost ones (websites, emails, file downloads).
* **UDP (User Datagram Protocol):** Like **throwing postcards**. Fast, no receipt checking (live video calls, online gaming, DNS lookups).

### Firewalls, Routers & VPNs
* **Router:** Traffic director sending packets along the best path between networks.
* **Firewall:** Security guard checking packets against rules (*"Allow port 443 in; block port 22 from strangers"*).
* **VPN:** Builds an encrypted tunnel between your laptop and a trusted server so nobody on café Wi-Fi can read your traffic.

### The TCP/IP 4-Layer Model (Envelopes Inside Envelopes)
When you send data online, your computer wraps it in 4 nested envelopes: (1) **Application** (HTTPS/DNS/SSH message), (2) **Transport** (adds Port numbers + TCP/UDP), (3) **Internet** (adds Source & Destination IP addresses), and (4) **Network Access** (adds MAC addresses and sends signals over Wi-Fi or cables).

---

## 2.3 The CIA Triad & Security Thinking

### The CIA Triad (The 3 Pillars of Security)
1. **Confidentiality (Keep Secrets Secret):** Only authorized people can view data (*Attack:* leaking customer passwords; *Defense:* encryption, MFA).
2. **Integrity (Keep Data Accurate & Untampered):** Data hasn't been secretly altered (*Attack:* changing a grade from `52%` to `88%`; *Defense:* hashing, digital signatures).
3. **Availability (Keep Systems Working):** Authorized users can access systems when needed (*Attack:* ransomware or DDoS; *Defense:* backups, extra servers).

### Asset, Threat, Vulnerability, Risk
* **Asset:** Anything valuable to protect (payroll data, laptop, reputation).
* **Vulnerability:** A weakness or flaw (unpatched bug, password `123456`).
* **Threat:** Something/someone that *could* cause harm (a hacker group, phishing email, flood).
* **Risk:** Chance of harm **if** a threat exploits a vulnerability: `Risk = Likelihood × Impact`.

### Authentication vs. Authorization
* **Authentication ("Who are you?"):** Showing your passport at a hotel desk (username + password + MFA code).
* **Authorization ("What are you allowed to do?"):** What rooms your programmed hotel keycard opens (your room yes, manager's office no).

### Social Engineering & Phishing (Hacking Humans)
Even the strongest technical lock fails if an attacker tricks a human into handing over the key! **Social engineering** uses urgency, fear, or trust to manipulate people; **Phishing** sends fake emails, SMS texts (**smishing**), or phone calls (**vishing**) pretending to be a bank, HMRC, or university IT to steal logins.

---

## 2.4 Cryptography Made Simple

### Encryption vs. Hashing
* **Encryption (Two-Way):** Scrambles readable **plaintext** into unreadable **ciphertext** with a key—and can be **decrypted** back with the right key.
* **Hashing (One-Way):** Runs data through a math blender (like **SHA-256**) to create a fixed-length **digital fingerprint**. You **cannot** reverse a hash back into the file! Even changing 1 capital letter changes the entire hash completely (*avalanche effect*).

### Symmetric vs. Asymmetric Encryption & HTTPS
1. **Symmetric (One Shared Key — e.g., AES):** Same key locks and unlocks. Super fast, but hard to share the key safely over the internet.
2. **Asymmetric (Public + Private Key — e.g., RSA):** Your **Public Key** is an open padlock anyone can use to lock a message to you; only your secret **Private Key** unlocks it. (**Digital Signatures** flip this: sign with Private Key, anyone verifies with Public Key.)
3. **Digital Certificates & Certificate Authorities (CAs):** How does your browser know `barclays.co.uk`'s padlock is genuinely Barclays and not a fake lookalike? Barclays gets a **Digital Certificate** (an unforgeable digital passport holding its Public Key) signed by a trusted global referee called a **Certificate Authority (CA)** built into your browser.
4. **How HTTPS (TLS) combines both:** Your browser checks the website's **Digital Certificate** (Asymmetric), uses Asymmetric crypto briefly to agree on a temporary session key, then switches to fast **Symmetric** encryption (AES) for your browsing.

---

## 2.5 How Websites, APIs & Databases Work

### Client, Server & API (The Restaurant Analogy)
* **Client (Your Browser/App):** Customer at the table viewing the menu (HTML/CSS/JavaScript).
* **Server (The Kitchen):** Remote computer storing data and processing requests.
* **API (The Waiter):** Carries structured requests (e.g., `GET /balance`) to the server and brings back data (usually **JSON**, a tidy text format like `{"user": "Sara", "balance": 250}`).
* **HTTP Status Codes (How Servers Reply):** `200 OK` (worked), `403 Forbidden` (blocked—no permission), `404 Not Found` (missing page), `500 Internal Server Error` (server crashed—often a useful clue in Pentesting!).
* **Browser Cookies (The VIP Wristband):** When you log into a website, it hands your browser a small piece of text called a **cookie** (a temporary ticket). On every click afterward, your browser automatically flashes that wristband so you don't have to re-type your password on every single page!
* **JavaScript:** Programming code that runs *inside your browser* to make web pages interactive (popups, menus, live chat).

### Databases, SQL & Known Bugs (CVEs / Zero-Days)
Websites store accounts and orders in a **Database** (tables of rows and columns) queried with **SQL**:
```sql
SELECT username, email FROM users WHERE user_id = 42;
```
* **SQL Injection (SQLi):** If a website glues user input directly into SQL without validation, typing `' OR 1=1 --` into a login box tricks the database into returning *all* users. *(Fix: **parameterized queries**, which tell the database "treat whatever the user typed strictly as plain text, never as a command.")*
* **Broken Access Control (IDOR):** If changing `/profile?id=105` to `id=106` shows someone else's account, the server forgot to verify Authorization.
* **CVE (Common Vulnerabilities and Exposures):** A global public "ID number" given to every known software bug (e.g., `CVE-2021-44228`) so defenders everywhere can look it up and patch it.
* **Zero-Day Vulnerability:** A brand-new secret bug that **not even the software maker knows about yet**—meaning there have been *zero days* to build a fix!

---

## 2.6 Beginner Python & Scripting Basics

You don't need to be a software engineer—just learn to read short scripts. Start with this **5-line warm-up**:

```python
ports = [80, 443]           # A list of two port numbers
for p in ports:             # Check each port one by one
    if p == 443:
        print("Port 443 is encrypted (HTTPS)")
    else:
        print("Port", p, "is NOT encrypted!")
```

Now read this **14-line security script** using a dictionary (`counts`) to spot repeated failed logins:

```python
# A simple list of failed login attempts (IP addresses)
failed_logins = ["192.168.1.5", "10.0.0.8", "192.168.1.5", "192.168.1.5"]

# Count how many times each IP failed
counts = {}
for ip in failed_logins:
    counts[ip] = counts.get(ip, 0) + 1

# Alert if any IP failed 3 or more times (possible brute-force attack!)
for ip, total in counts.items():
    if total >= 3:
        print(f"ALERT: {ip} had {total} failed logins — block this IP!")
    else:
        print(f"OK: {ip} only had {total} failed login(s).")
```

---

## 2.7 UK Frameworks & MSc Research Cheat Sheet

* **NCSC Cyber Essentials (5 Core Controls):** (1) Firewalls, (2) Secure configuration, (3) User access control (least privilege + MFA), (4) Malware protection, (5) Security update management (patching critical flaws within 14 days).
* **UK GDPR (7 Core Principles):** Lawfulness/fairness/transparency, Purpose limitation, Data minimisation, Accuracy, Storage limitation, Integrity & confidentiality, Accountability. *(Serious breaches must be reported to the **ICO** within 72 hours.)*
* **ISO/IEC 27001:** International gold-standard framework for building an **Information Security Management System (ISMS)** across people, processes, and technology.
* **How to Read Academic Papers Fast:** (1) Read Title & Abstract (2 mins), (2) Read Introduction & Conclusion (5 mins), (3) Skim Method & Results tables, (4) Save citation immediately for **IEEE** or **Harvard** referencing.

---

# Part 3: All 9 MSc Modules — Every Concept Explained From Scratch

---

## Module 1: Network Security

> **Big Idea:** Protecting data *while it travels* between computers and guarding entry gates so attackers cannot sneak in or spy on your traffic.  
> **Prerequisites:** Part 2.2 (IP addresses, ports, DNS, HTTP/HTTPS, TCP/UDP) and Part 2.4 (Encryption).

### 1. Firewalls (Stateless vs. Stateful vs. Next-Gen)
* **What it means:** A digital security guard sitting between your private network (home or office) and the outside internet, checking every data packet against allow/block rules.
* **Three types explained simply:**
  * **Stateless (Basic Checklist):** Checks each packet alone without remembering anything (*"Block port 22 from outside"*). Fast, but easily fooled if an attacker pretends a packet is a "reply."
  * **Stateful (Smart Memory):** Remembers active conversations! If *you* asked `bbc.co.uk` for a webpage, it lets `bbc.co.uk`'s reply back in, while blocking strangers trying to start a new connection from outside.
  * **Next-Generation Firewall (NGFW):** Can peek deeper to recognize *which app* is talking (e.g., *"Allow YouTube for the marketing team, block virus downloads"*).
* **Clear Example:** A company firewall blocks all incoming traffic to **Port `3389`** (Windows Remote Desktop) from the outside internet so hackers cannot guess staff logins from abroad, while allowing staff inside to use **Port `443`** (HTTPS) to browse safely.

### 2. IDS vs. IPS (Intrusion Detection vs. Prevention)
* **IDS (Intrusion Detection System — The Security Camera & Alarm):** Watches a *copy* of network traffic. If it spots suspicious patterns (like someone trying 1,000 passwords in 2 seconds), it sends an alert to IT staff—**but it cannot stop the traffic itself**.
* **IPS (Intrusion Prevention System — The Bouncer at the Door):** All traffic must pass *through* it. The moment it spots an attack pattern, it **automatically blocks/drops the bad packets** before they reach your servers.
* **Clear Example:** An attacker sends a database attack toward a shop's website. An **IDS** wakes up the security team with an alert (*"Warning: SQL Injection attempt!"*), whereas an **IPS** immediately throws that packet in the bin so the website is never touched.

### 3. VPNs (Virtual Private Networks)
* **What it means:** Builds a locked, encrypted "private tunnel" across public or untrusted internet (like free airport or café Wi-Fi) straight to a trusted server.
* **Common protocols (rulebooks) used:** **IPsec** (often links two office buildings together) and **TLS/SSL VPN** or **WireGuard** (used by apps on laptops and phones).
* **Clear Example:** You check university files from a Manchester café. Without a VPN, the café Wi-Fi owner (or a hacker nearby) can see which websites you visit. Turning on your **VPN** scrambles *everything* leaving your laptop so outsiders only see unreadable encrypted noise going to one VPN address.

### 4. Wi-Fi Security (WEP, WPA2, WPA3 & Rogue Hotspots)
* **What Wi-Fi passwords actually do:** When your phone joins Wi-Fi, it does a quick secret greeting (**Wi-Fi handshake**) with the router to prove you know the password and start encrypting wireless signals in the air.
* **Evolution:**
  * **WEP (Ancient/Broken):** Easily cracked in 2 minutes—never use.
  * **WPA2 (Common Standard):** Uses strong AES encryption, *but* if a hacker sits nearby and records the 4-step greeting when someone connects, they can try guessing weak passwords (`Password123`) offline on their own computer.
  * **WPA3 (Modern Standard):** Blocks offline password guessing and even encrypts your traffic on open public Wi-Fi!
* **Evil Twin / Rogue Access Point Example:** A criminal at a train station creates a fake Wi-Fi hotspot on their laptop named `"Free_Station_WiFi"` with a super strong signal. Your phone connects automatically, thinking it is the real station Wi-Fi—and now every unencrypted website you visit passes straight through the criminal's laptop!

### 5. Man-in-the-Middle (MitM) & ARP Spoofing
* **Man-in-the-Middle (MitM):** An attacker secretly positions themselves *between* two people/devices talking, reading or changing messages while both sides think they are speaking directly.
* **How ARP Spoofing causes MitM on local Wi-Fi:**
  * First, a **Network Switch** is the office box that connects nearby computers/Wi-Fi together.
  * On a local network, devices don't know which hardware serial number (**MAC address**) belongs to the router's **IP address**, so they shout: *"Who has the router's IP?"* using **ARP (Address Resolution Protocol)**.
  * **The Trick:** A hacker on the same Wi-Fi shouts back fake answers: telling your laptop *"I am the router!"* and telling the router *"I am your laptop!"* Now every packet you send goes to the hacker first, who reads it and forwards it to the router so you suspect nothing!
* **Clear Defense Example:** Always using **HTTPS/TLS** (even if the hacker intercepts your packets, they are scrambled) plus switch features (Dynamic ARP Inspection) that reject fake ARP shouts.

### 6. DoS vs. DDoS (Overwhelming a Website)
* **DoS (Denial of Service):** *One* computer floods a website with fake requests or sends a malformed packet that crashes it, knocking it offline for real customers.
* **DDoS (Distributed Denial of Service):** A hacker infects 50,000 home cameras/PCs (**a Botnet**—an army of "zombie" devices) and commands *all 50,000* to visit one website at the exact same second so it collapses under traffic.
  * **SYN Flood (Half-Open Handshakes):** Normally, connecting to a website is like shaking hands (`SYN` → `SYN-ACK` → `ACK`). In a SYN Flood, attackers send millions of *"Hello!" (`SYN`)* greetings and never finish the handshake—leaving the server's waiting room completely full so real visitors can't get in!
  * **Amplification Attack:** Attacker sends a tiny 50-byte question to a public **DNS** or **NTP (Network Time Protocol)** server pretending to be the victim's IP—and the server blasts a huge 5,000-byte reply straight at the victim!
* **Clear Example:** Before Black Friday sales, rivals hire a botnet to flood a retailer's site with 10 million fake visitors/second. A cloud DDoS shield (like Cloudflare) absorbs and filters out the fake robots before traffic hits the shop.

### 7. Network Segmentation & DMZ (Buffer Zone)
* **Network Segmentation (Subnets / VLANs):** Instead of putting every computer in one giant open warehouse, IT splits the network into **separate locked rooms** (called **subnets** or **VLANs — Virtual Local Area Networks**).
* **DMZ (Demilitarized Zone):** A separate "front lobby" zone facing the public internet.
* **Clear Example:** A hospital puts **Guest Wi-Fi** in Room A, **Public Website** in the **DMZ** (Room B), and **Patient Medical Records** in locked Room C. If a hacker breaks into the Public Website in the DMZ, an inner firewall still blocks them from reaching Patient Records in Room C!

### 8. Wireshark & Packet Analysis
* **What it means:** **Wireshark** is a free "X-ray machine" for network traffic. It saves packets into a `.pcap` (Packet Capture) file so you can open each packet and inspect: *Who sent it (Source IP)? Where is it going (Destination IP)? What door (Port)? What message is inside (**Payload**—the actual letter inside the packet envelope)?*
* **Clear Example:** You capture traffic while logging into a test website and type `http` in Wireshark's search bar—you shockingly see your exact username and password in plain English inside the payload! Then you switch to `https` (`tls` filter) and see only scrambled symbols—proving why encryption works.

---

## Module 2: Penetration Testing ("Ethical Hacking")

> **Big Idea:** Being legally hired (with a signed contract) to try breaking into a company's apps and networks—just like a real criminal—so you can report weak spots and how to fix them **before** real hackers find them.  
> **Prerequisites:** Part 2.1 (Linux), Part 2.2 (Networking), and Part 2.5 (Websites, Cookies, APIs & SQL).

### 1. The 5 Phases of a Penetration Test
1. **Reconnaissance (OSINT — Open-Source Intelligence):** Gathering *public* clues without touching the company's servers yet (searching Google for subdomains like `dev.company.com`, reading job adverts that accidentally reveal *"Must know Apache 2.4"*, checking LinkedIn staff emails).
2. **Scanning & Enumeration:** Knocking on the company's digital doors to map out live servers, open ports, and exact software versions.
3. **Exploitation:** Safely proving a weakness is real—for example, logging in without a password or getting a **shell** (a remote text command prompt on the target server).
4. **Post-Exploitation & Privilege Escalation:** Seeing how bad the damage could be: if you broke in as a low-level user, can you **escalate privileges** to become `root`/Administrator, or **pivot** (hop sideways from one server to another inside the network)?
5. **Reporting:** The most important phase! Writing a clear report for both managers and programmers: listing every flaw, its risk level (**Critical / High / Medium / Low**), screenshot proof, and exact steps to fix it.

### 2. Black-Box vs. Grey-Box vs. White-Box Testing
* **Black-Box:** You are given *zero* internal information (just the company name)—simulates a total outsider hacking blind.
* **Grey-Box:** You are given *partial* info (like a normal customer account)—simulates a malicious user or employee trying to abuse the app.
* **White-Box:** You are given *everything* (source code, network diagrams, admin logins)—allows the deepest security review in limited time.

### 3. Nmap & Burp Suite
* **Nmap (Network Mapper):** A command-line tool that scans ports `1–65535` to see which doors are open and which programs are running behind them.
  * *Clear Example:* Running `nmap -sV 10.10.10.5` in a practice lab shows `80/tcp open Apache 2.4.49` (Apache is a popular web-server software). You look up `Apache 2.4.49` in the **CVE** database and discover it has a known critical bug!
* **Burp Suite (Web Proxy):** A **proxy** means a middleman. Burp sits between your browser and a website, letting you **pause any click**, inspect the hidden data your browser is sending, edit it, and then send it on.
  * *Clear Example:* An online store's checkout page hides `price=50` inside your browser. Using Burp Suite, you pause the checkout click, change `price=50` to `price=0.01`, and press Forward. If the store charges you 1p instead of checking the real price in its database, you just proved a critical security bug!

### 4. Key Web Vulnerabilities (OWASP Top 10)
*(In addition to **SQL Injection** and **IDOR** in Part 2.5:)*
* **Cross-Site Scripting (XSS):** An attacker sneaks **JavaScript** code into a website so it runs inside *other innocent visitors' browsers*.
  * *Stored XSS Example:* You post a product review containing `<script>stealCookie()</script>`. Every customer who reads that review accidentally runs the script in their browser, silently mailing their **login cookie (VIP wristband)** to the attacker!
  * *Reflected XSS Example:* An attacker sends you a sneaky link (`shop.com/search?q=<script>...</script>`) where the website repeats the search text straight back onto the page as live code.
* **Cross-Site Request Forgery (CSRF):** Tricking a logged-in person's browser into silently performing an unwanted action on *another* website where they are already logged in!
  * *Clear Example:* You are logged into `mybank.com` (so your browser holds your VIP wristband cookie). You open a spam tab that secretly submits an invisible request to `mybank.com/send?to=hacker&amount=500`. Because your browser automatically attaches cookies, the bank obeys! *(Defense: **CSRF Tokens**—the bank adds a secret one-time random code inside its real transfer button that the spam site cannot guess.)*
* **Broken Authentication & Session Hijacking:** Letting attackers guess unlimited passwords, skipping 2-step MFA, or using predictable session cookie numbers so someone can guess your wristband ID.
* **Security Misconfiguration & Outdated Components:** Leaving default `admin`/`admin` passwords enabled, showing detailed database error messages to visitors, or forgetting to update old website plugins with known **CVEs**.

### 5. Password Cracking & Defenses
* **Dictionary Attack:** Trying a list of millions of common/leaked passwords (`123456`, `Manchester2024!`, leaked lists like `rockyou.txt`).
* **Brute Force:** Trying every possible letter/symbol combination (`aaaa`, `aaab`, ...).
* **Rainbow Tables:** Giant pre-made cheat sheets matching millions of common passwords to their SHA-256 hashes so hackers don't even have to do math during an attack.
* **Salting & Slow Hashing (The Defense):** Before saving your password, the website adds a unique random secret seasoning (**"salt"**) to *your* password, and hashes it using an intentionally **slow** algorithm (**bcrypt** or **Argon2**).
  * *Why "slow" is good here:* A normal user waiting 0.1 seconds to log in doesn't notice—but a hacker trying to test 10 billion stolen passwords gets slowed down to a crawl, and random salts make Rainbow Tables completely useless!

### 6. Legal & Ethical Boundaries (UK Context)
* **Scope & Rules of Engagement (RoE):** A signed legal document stating *exact* IP addresses/websites you may test, allowed hours, and forbidden actions (e.g., *"Do not crash the live server"*).
* **UK Computer Misuse Act 1990:** Typing even one hacking test against a website, school Wi-Fi, or company **without written permission**—even if you were "just checking to help them"—is a crime in the UK. Practice strictly on TryHackMe, Hack The Box, or your own virtual machines!

---

## Module 3: Digital Forensics

> **Big Idea:** Being the **digital detective after a cybercrime or breach**—carefully preserving and inspecting laptops, phones, and memory so findings are 100% trustworthy in a UK court of law.  
> **Prerequisites:** Part 2.1 (Hardware, RAM vs Disk, Deleted files) and Part 2.4 (SHA-256 Hashing).

### 1. Order of Volatility
* **What it means:** Digital clues disappear at different speeds. Investigators always rescue the **most temporary (volatile) clues first** before they vanish forever!
* **Order (Vanishes Fastest → Lasts Longest):**
  1. **CPU registers / cache** (tiny ultra-fast scratchpad inside the brain chip—changes every microsecond).
  2. **RAM (Memory)** (the desk surface—wiped completely the instant power turns off!).
  3. **Live network connections & running programs**.
  4. **Hard drive / SSD files** (survive power-off).
  5. **Remote logs & offline backups**.
* **Clear Example:** If an office computer is infected with **fileless malware** (malware living *only* in RAM, never saved as a file on disk), panicking and pulling out the power cord destroys the entire crime scene! First you capture a copy of **RAM**, *then* examine the hard drive.

### 2. Write-Blockers & Disk Imaging
* **The Golden Rule:** Never plug a suspect's hard drive straight into your laptop to browse it! Even opening one folder updates hidden "Last Opened" dates—a defense lawyer will argue you corrupted the evidence.
* **Write-Blocker:** A physical box (or software mode) plugged between the suspect's drive and your computer that **blocks all changes**—making it strictly **read-only**.
* **Disk Imaging:** Making an exact **bit-for-bit clone** (every single `1` and `0`, including empty/deleted space—saved as `.dd` or `.E01`), then taking the **SHA-256 digital fingerprint** of both the original drive and the clone. If both hashes match, you have mathematical proof you didn't alter a single bit!

### 3. Chain of Custody
* **What it means:** A strict signed paper/digital diary tracking **whoever held the evidence at every moment** from seizure to courtroom:
  * Who collected it, exact date & time, serial number, SHA-256 hash, locked evidence locker used, and signatures every time it changed hands.
* **Clear Example:** If an investigator leaves a suspect's USB stick on an unlocked desk over the weekend with no log entry, a judge can dismiss it from the trial because nobody can prove it wasn't swapped or tampered with.

### 4. File Systems, Unallocated Space & File Carving
* **How deletion works:** **File systems** (Windows uses **NTFS**; Linux uses **ext4**) are the filing cabinet's index book (called the **MFT — Master File Table** on Windows). Deleting a file just crosses out its index line and marks those storage shelves as **"unallocated space"** (free to reuse).
* **File Carving:** Even if the index line is totally gone, every file type has a recognizable **start stamp and end stamp** hidden inside its raw data (in hexadecimal numbers—for instance, every JPEG photo begins with `FF D8 FF` and ends with `FF D9`). **File carving** scans raw empty space for those stamps to piece deleted photos or PDFs back together!

### 5. Key Forensic Artifacts (Where Clues Hide)
* **Windows Registry:** Windows' master settings diary—records installed apps, recent documents, and the **exact serial number + first/last connection time of every USB flash drive** ever plugged in!
* **Browser History (SQLite):** Browsers like Chrome store searches, visited pages, and downloads inside tiny local database files (**SQLite**). Even after hitting "Clear History," fragments often survive in temporary journal files or RAM.
* **Event Logs:** Automatic security diaries (Windows Event Logs / Linux `/var/log/auth.log`) recording every login, failed password attempt, and admin change.
* **EXIF / Metadata & MACB Times:** Photos and Word docs store hidden details (**EXIF**)—camera model, GPS coordinates where a photo was taken, author name—plus four timestamps: **M**odified, **A**ccessed, **C**reated, **B**orn (**MACB**).

### 6. Memory (RAM) Forensics & Key Tools
* **Volatility:** A free Python tool that reads a captured RAM file and reveals what was happening at that exact second: running programs, hidden malware injected inside normal apps, **open network sockets** (which external hacker IP the laptop was currently talking to!), command history, and even encryption passwords sitting in RAM.
* **FTK Imager:** Free tool used to safely create bit-for-bit disk images, preview files read-only, and verify SHA-256 hashes.
* **Autopsy:** Free graphical forensic toolkit—you load a disk image into Autopsy and it neatly displays deleted files, USB drives, emails, browser history, and GPS photos.
* **Timeline Analysis:** Lining up every timestamp (USB plugged in at 23:10 → sensitive file opened at 23:12 → file copied at 23:14 → file deleted at 23:16) to tell a clear minute-by-minute story.

---

## Module 4: Information Security Management & Compliance

> **Big Idea:** Managing the **people, rules, risks, money, and laws** of cybersecurity. *(No coding required!)*  
> **Prerequisites:** Part 2.3 (CIA Triad, Risk = Likelihood × Impact) and Part 2.7 (UK GDPR, ISO 27001, Cyber Essentials).

### 1. GRC (Governance, Risk & Compliance)
* **Governance (Who is in charge & what are the goals?):** Top-level leadership (the Board of Directors) approving the security budget, setting company direction, and appointing a **CISO (Chief Information Security Officer)**.
* **Risk Management (What could go wrong & how much should we spend?):** Identifying threats/weaknesses and prioritizing defenses sensibly.
* **Compliance (Are we obeying the law & rules?):** Proving the organization meets legal duties (UK GDPR) and industry standards (ISO 27001).

### 2. Risk Assessment: Qualitative vs. Quantitative
* **Qualitative (Descriptive Ratings):** Uses words/scales like **High / Medium / Low** on a 5×5 grid (`Likelihood × Impact`). Fast and great when exact cash figures are hard to estimate.
* **Quantitative (Exact Money Math):** Estimates financial loss per year:
  * **SLE (Single Loss Expectancy):** Cost if the disaster happens *once* (e.g., £50,000).
  * **ARO (Annual Rate of Occurrence):** How many times per year it's expected (e.g., `0.2` = once every 5 years).
  * **ALE (Annualized Loss Expectancy):** `SLE × ARO` = `£50,000 × 0.2 = £10,000/year`.
* **Clear Example:** If a server failure costs £10,000/year on average (`ALE`), and a backup system costs £2,000/year, the math clearly convinces non-technical bosses to approve the £2,000 budget!

### 3. The 4 Risk Treatment Options
Once you identify a risk, you pick one of four actions:
1. **Mitigate (Reduce):** Add security controls to lower the chance or damage (enable MFA, encrypt laptops, patch bugs).
2. **Transfer (Share):** Pay another company to absorb the financial hit (buy **cyber insurance**, or let Stripe handle credit-card numbers instead of storing them yourself).
3. **Avoid:** Stop doing the risky activity completely (stop collecting customer passport photos if you don't legally need them).
4. **Accept:** If fixing a tiny annoyance costs £20,000 and the worst damage is £500, executives formally sign off and accept it.

### 4. Policy Hierarchy (Policies → Standards → Procedures → Guidelines)
* **Policy (High-Level Mandatory Rule):** *"What must happen."* (e.g., *"All staff working remotely must use strong authentication."*)
* **Standard (Mandatory Specific Numbers/Tech):** *"Exact rule."* (e.g., *"Passwords must be 14+ characters; MFA must use an authenticator app."*)
* **Procedure (Mandatory Step-by-Step Guide):** *"Click-by-click instructions."* (e.g., *"1. Open Settings → 2. Scan QR code..."*)
* **Guideline (Optional Best Advice):** *"Helpful tip, not enforced."* (e.g., *"Using a password manager for personal shopping is recommended."*)

### 5. Business Continuity (BCP) vs. Disaster Recovery (DRP)
* **BCP (Business Continuity Plan):** Keeping the **entire business serving customers** during a crisis (moving staff to another building or using paper forms while IT is down).
* **DRP (Disaster Recovery Plan):** The **IT technical manual** for rebuilding crashed servers, networks, and backups.
* **RTO (Recovery Time Objective):** *"How fast must IT be back online?"* (e.g., `RTO = 4 hours`).
* **RPO (Recovery Point Objective):** *"How much recent work can we afford to lose?"* (e.g., `RPO = 1 hour` means you **must** back up data every hour so at most 1 hour of work is lost!).

### 6. Security Auditing & Supply-Chain Risk
* **Internal vs. External Audits:** Internal teams check their own rules; an **External Independent Auditor** inspects evidence objectively to award official certificates (like ISO 27001).
* **Supply-Chain Risk:** Even if your company has ironclad locks, hackers might break into your **trusted software vendor** and slip malicious code inside an official software update—so thousands of innocent customers automatically install the malware when they click "Update"! *(This is how major real-world supply-chain attacks work.)*

### 7. UK Compliance Deep-Dive
* **UK GDPR & Data Protection Act 2018:**
  * You need a valid **Lawful Basis** to collect personal data (consent, fulfilling a contract, legal duty).
  * **DPIA (Data Protection Impact Assessment):** A mandatory privacy risk check *before* launching risky new tech (like workplace cameras).
  * **SAR (Subject Access Request):** Any UK resident can ask a company *"Send me all personal data you hold on me"* (usually free, answered within 1 month).
  * **72-Hour Rule:** Serious data breaches must be reported to the UK regulator (**ICO — Information Commissioner's Office**) within 72 hours.
* **ISO/IEC 27001:** Builds an **ISMS (Information Security Management System)**—a company-wide security program—using a continuous improvement loop (**PDCA:** *Plan → Do → Check → Act*) and **Annex A** (a checklist of practical security controls covering locks, passwords, encryption, and incident plans).
* **NCSC Cyber Essentials & Plus:** UK government baseline certificate; **"Plus"** means an outside assessor actually runs hands-on tests against your laptops and network to verify controls work.

---

## Module 5: Operating Systems Security

> **Big Idea:** Locking down the core software running a computer (**Windows**, **Linux**, **macOS**) so even if one app gets hacked or a user makes a mistake, the whole computer stays safe.  
> **Prerequisites:** Part 2.1 (OS, `root`, processes, `rwx` permissions).

### 1. Kernel Space vs. User Space (The Bank Vault Analogy)
Modern CPUs divide the operating system into privileged security zones (**Protection Rings**):
* **Ring 0 — Kernel Space (The Bank Vault):** The inner core of the OS with **unlimited access** to the CPU, RAM, and hard drive. If malware breaks in here, it owns the entire computer completely.
* **Ring 3 — User Space (The Public Lobby):** Where everyday apps (Chrome, Word, Spotify) run. Apps cannot touch hardware or peek inside another app's memory—if Word wants to save a file, it must politely hand a request across the counter (**System Call / syscall**) to the Kernel, which checks permissions first.

### 2. Access Control Models: DAC vs. MAC vs. RBAC
How does an OS decide *"Can User X open File Y?"*
* **DAC (Discretionary Access Control):** The **owner who created the file** chooses permissions (`chmod`). *Flaw:* If you accidentally run a malicious email attachment, that malware runs as *you* and can read/delete all your files!
* **MAC (Mandatory Access Control):** Strict **system-wide security labels** (`Top Secret`, or strict app cages in **SELinux / AppArmor**) enforced by the OS that even the file owner cannot override. Even if a web server gets hacked, MAC rules block it from touching `/etc/shadow` (password hashes).
* **RBAC (Role-Based Access Control):** Permissions belong to **job titles/roles** (`Doctor`, `Nurse`, `Billing`), not individual people. When a nurse moves to Billing, IT just swaps their role instead of editing 500 file permissions manually.

### 3. Principle of Least Privilege & Separation of Duties
* **Least Privilege:** Give every user and app (`www-data`) *only* the minimum access needed—never run normal apps as `root`.
* **Separation of Duties:** Split sensitive powers across two people so no single person can commit fraud alone (e.g., Person A creates a bank payment, Person B must approve it).

### 4. OS Hardening, Sandboxing & Virtual Machines
* **OS Hardening:** Turning off unused features, closing unused ports, deleting default accounts, disabling remote `root` login, turning on auto-updates, and enabling **Full-Disk Encryption** (**BitLocker** on Windows, **LUKS** on Linux) so a thief who steals your laptop on a train cannot read your hard drive even if they unscrew it and plug it into another PC!
* **Sandboxing:** Trapping untrusted things (like a browser tab or suspicious PDF) inside an isolated glass box so nothing inside can touch your real files.
* **Virtual Machines (VMs):** Software like **VirtualBox** or **VMware** lets you run a pretend computer (e.g., Kali Linux) inside a window on your Windows laptop—perfect for practicing cybersecurity safely!

### 5. Memory Vulnerabilities & Defenses
* **Buffer Overflow (The Overfilled Cup):** Imagine a programmer reserves a tiny 10-letter cup in RAM for someone's first name. In older languages like **C and C++**, the computer doesn't automatically check if the input is too big! If an attacker types 100 letters, the extra 90 letters spill over into neighboring RAM—potentially overwriting the CPU's "next instruction" and tricking the computer into running the attacker's code!
* **Three Built-In OS Defenses:**
  * **DEP / NX (Data Execution Prevention / No-Execute):** Stamps user-input RAM areas as *"Data only—never run this as CPU instructions!"*
  * **ASLR (Address Space Layout Randomization):** Scrambles the exact RAM locations of programs every time you turn on the computer, so attackers cannot guess where to aim their spill.
  * **Stack Canaries:** Places a secret random guard number right before sensitive memory; if a spillover crushes that guard number, the OS spots the tampering and shuts the program down immediately.

### 6. Windows vs. Linux Security Tools
* **Windows:** **UAC** (popups asking *"Allow this app to make changes?"*), **Active Directory** (a central company "master phonebook" letting IT manage passwords and rules across 5,000 staff PCs at once), **Windows Defender**, and **BitLocker**.
* **Linux:** `sudo` for temporary admin rights, **SELinux / AppArmor** (MAC cages around apps), **ufw / nftables** host firewalls, and **LUKS** disk encryption.

---

## Module 6: Distributed Systems Security

> **Big Idea:** Modern apps (like Netflix, Uber, or banking apps) don't run on one single computer—they run across **dozens or thousands of connected cloud servers** working together. This module teaches how to keep data safe when many machines talk over networks and might not even trust each other.  
> **Prerequisites:** Part 2.2 (Networking), Part 2.4 (Cryptography), Part 2.5 (APIs), and Module 5 (OS basics).

### 1. Microservices, Lateral Movement & Why Distributed Apps Are Harder
* **Microservices:** Instead of one giant program doing everything, modern apps split into small specialist servers—one server handles *Login*, another handles *Shopping Cart*, another handles *Payments*.
* **Why security is harder:** Messages fly across networks between all these servers. If a hacker breaks into the harmless *Shopping Cart* server, they can try **lateral movement** (sneaking sideways across the internal network) to attack the *Payments* server! Also, keeping clocks, logs, and logins aligned across 50 servers is tricky.

### 2. Zero Trust Architecture
* **Old "Castle-and-Moat" Model:** Trusted everyone inside the office firewall (*"You're inside the castle, so we trust you"*). Problem: once one employee clicks a phishing email, the hacker is inside the castle and can attack any internal server freely!
* **Zero Trust ("Never Trust, Always Verify"):** Treat the internal network as *already unsafe*. Every single request—even from one company server to another—must prove **identity and permission every time**, using **micro-segmentation** (putting tight security walls around each individual app/service, not just around the whole building).

### 3. OAuth 2.0 vs. OpenID Connect (OIDC)
* **OAuth 2.0 (Authorization — "What can this app touch?"):** Think of a **valet car key** that lets a valet park your car *without* opening your locked glovebox or trunk.
  * *Clear Example:* You link a scheduling app to your Google Calendar using OAuth 2.0. You grant it permission to read free time slots *without* ever typing your Google password into that app!
* **OpenID Connect / OIDC (Authentication — "Who are you?"):** Built on top of OAuth 2.0—adds an **ID Token** powering *"Sign in with Google / Microsoft"* buttons on other websites.

### 4. JWT (JSON Web Tokens)
* **What it means:** A tamper-proof digital passport (`Header.Payload.Signature`) passed between apps after you log in:
  * **Header:** Names the signing method (e.g., `RS256` digital signature).
  * **Payload:** Facts ("claims") about you, like `{"user_id": 42, "role": "student", "exp": 1734280000}` (`exp` is the exact time the ticket expires).
  * **Signature:** A cryptographic seal stamped by the Login server's Private Key. If a hacker tries changing `"role": "student"` to `"role": "admin"`, the seal breaks and servers reject it!
* **Common JWT Mistakes:**
  * Setting tokens that never expire (a stolen token works forever).
  * Putting secret passwords inside the Payload (**important:** a JWT Payload is only *encoded* into readable text, **not encrypted**—anyone holding the token can decode and read the Payload!).
  * The **`alg: none` bug**: An old flaw where an attacker edits the Header to say `"algorithm: none"` and strips the signature, tricking poorly coded servers into accepting a forged token without checking any seal!

### 5. mutual TLS (mTLS)
* **Normal HTTPS (TLS):** Only the *website* shows a digital ID certificate to your browser; your browser stays anonymous.
* **mutual TLS (mTLS):** **Both sides** show digital ID certificates to prove who they are before sharing a single byte!
* **Clear Example:** Inside an online shop's cloud, the *Payments* server demands an mTLS certificate from every caller. Only the *Checkout* server holds that certificate—so even if a hacker hijacks the *Product Reviews* server, *Payments* slams the door in its face.

### 6. Cloud & Container Security (Shared Responsibility, Docker, Kubernetes)
* **Cloud Shared Responsibility Model:** When you rent servers from **AWS** (Amazon), **Microsoft Azure**, or **GCP** (Google Cloud Platform):
  * *They* protect **security OF the cloud** (locked data-centre buildings, physical servers, cables).
  * *You* still protect **security IN the cloud** (your passwords, MFA, firewall settings, patching your apps, and keeping cloud storage folders—like Amazon **S3 buckets**, which are basically giant cloud folders—private instead of accidentally clicking "Public"!).
* **Docker (Containers vs. VMs — House vs. Apartment Analogy):**
  * A **Virtual Machine (VM)** is like a **separate house**: it has its own roof, plumbing, and full Operating System (heavy, slower).
  * A **Container (Docker)** is like an **apartment**: lightweight and fast, because all apartments share the building's main plumbing (**the host Linux OS kernel**). *Risk:* If a container is badly configured (e.g., running as `root`), malware might break through the shared plumbing onto the host server.
* **Kubernetes (K8s):** A "building manager" that automatically runs and restarts hundreds of Docker containers (grouped into units called **pods**). Needs strict **K8s RBAC** (who can manage pods), encrypted **Secrets** (passwords/API keys), and **Network Policies** (which pods may talk to which).

### 7. Consensus & Byzantine Fault Tolerance (BFT)
* **The Problem:** Imagine 5 computers running a shared digital ledger (like a **blockchain**—a tamper-resistant shared record book) and 1 computer gets hacked and starts telling lies (*"Alice paid Bob £1,000"* to Server 2, *"Alice paid Eve £1,000"* to Server 3). How do the honest computers still agree on the truth (**Consensus**)?
* **Byzantine Fault Tolerance (BFT):** Named after the *Byzantine Generals Problem* (generals surrounding a city must agree by messenger to attack or retreat, even if some generals are traitors sending fake messages). BFT math lets honest servers reach true agreement as long as fewer than one-third of the servers are traitors (`n ≥ 3f + 1`, meaning you need at least 4 servers to survive 1 lying traitor).

---

## Module 7: Responsible Technology

> **Big Idea:** Technical classes ask *"Can we build or hack this?"* **Responsible Technology** asks *"Should we, and how does this affect real humans, privacy, fairness, and the planet?"* *(No coding required!)*  
> **Prerequisites:** Critical thinking and curiosity about how AI, phones, and data affect everyday people.

### 1. Ethical Frameworks Used in Tech & Cybersecurity
When arguing right vs. wrong in UK university essays, you use three classic frameworks:
* **Consequentialism (Utilitarianism):** Judges an action by its *results* (*"Greatest good / least harm"*). Example: deciding whether publishing a bug immediately helps defenders or causes hospital crashes.
* **Deontology (Duty-Based):** Judges an action by *moral rules/duties* (*"Never violate consent or dignity"*). Example: secretly spying on all staff chats is wrong even if it catches one thief.
* **Virtue Ethics:** Focuses on the character and integrity of the person (*honesty, fairness, accountability*).

### 2. Algorithmic Bias & AI Fairness
* **How AI learns prejudice:** Artificial Intelligence (AI) learns patterns from past human examples. If past hiring or policing data was biased, the AI repeats that unfairness automatically at massive speed!
  * *Sampling Bias:* Training facial-recognition cameras mostly on light-skinned faces causes higher error rates on darker-skinned faces.
  * *Proxy Discrimination:* Even if you delete "gender" or "ethnicity" from a job-screening AI, it might still discriminate using postcodes or school names as indirect clues (**proxies**).
* **Defenses:** Testing error rates fairly across groups, **Explainable AI (XAI)** (making AI explain *why* it rejected someone's loan), and keeping a **Human-in-the-Loop** for life-changing decisions.

### 3. Privacy by Design
* Building privacy into technology from Day 1 instead of bolting it on at the end:
  * **Data Minimization:** Collect only what you genuinely need (a torch/flashlight app has zero reason to ask for your Contacts or GPS!).
  * **Privacy as the Default:** Accounts start private—users don't have to dig through 10 menus to turn off tracking.
  * **Pseudonymization vs. Anonymization:**
    * *Pseudonymization:* Replacing `"Sara Khan"` with `"User_8921"`. Because a secret lookup table can still link `"User_8921"` back to Sara, it still counts as protected personal data under UK GDPR.
    * *Anonymization:* Permanently stripping/combining details so *nobody on Earth* can ever trace it back to Sara.

### 4. Digital Accessibility & Inclusive Security
* Security should not lock out disabled or elderly people!
* **Clear Example:** Visual squiggly CAPTCHAs lock out blind users using screen readers; forcing someone to tap a tiny button within 15 seconds excludes people with hand tremors. Inclusive security offers accessible alternatives (passkeys, audio/accessible checks, clear plain-English warnings).

### 5. Sustainability & Environmental Impact of Computing
* Training giant AI models, running 24/7 cloud server warehouses, and **Proof-of-Work** cryptocurrencies (like Bitcoin, where millions of computers race to solve huge energy-hungry math puzzles just to verify transactions) burn massive electricity and cooling water—while companies dropping security updates on older phones forces people to throw away working hardware (**e-waste**). Responsible design chooses simpler, greener tech when heavy AI isn't needed.

### 6. Coordinated Vulnerability Disclosure (CVD)
What should you do if you discover a dangerous security bug in a real product (like a hospital insulin pump)?
* **Full Disclosure (Bad):** Posting the hack publicly immediately—gives criminals a weapon before the maker can fix it!
* **Selling Exploits (Unethical/Illegal):** Selling the bug to criminals or spyware brokers.
* **Coordinated Vulnerability Disclosure (The Gold Standard):** Privately email the company (many sites list contacts in a standard `/.well-known/security.txt` file, or run **Bug Bounty** programs on platforms like HackerOne paying rewards for safe reports), give them ~**90 days** to release a patch, and publish your research *only after* users can update safely.

### 7. UK/EU Tech Regulation & Surveillance vs. Privacy
* **UK Online Safety Act:** Requires social platforms to protect children and tackle illegal content.
* **EU AI Act / UK AI Governance:** Sets strict safety and transparency rules for high-risk AI (healthcare, policing, hiring).
* **Surveillance vs. End-to-End Encryption:** Under laws like the UK **Investigatory Powers Act**, police argue they need data access to catch criminals; however, **End-to-End Encryption** (used by WhatsApp/Signal so *only* sender and receiver can read messages—not even WhatsApp itself!) cannot have a "good-guys-only backdoor," because any secret weakness built for police could eventually be discovered and abused by hackers too.

---

## Module 8: Preparation for Placement

> **Big Idea:** A practical career bootcamp to help you land a paid 6–12 month UK cybersecurity internship/placement or graduate job.  
> **Prerequisites:** Starting early! Most UK placements open **September–November** for the following summer.

### 1. UK Placement Timeline & Where to Look
* **Timeline:** Major employers—banks, the **Big 4** accounting/consulting giants (Deloitte, PwC, EY, KPMG), defense, and tech firms—open applications in **September–December** and often close by January. Smaller **SMEs (Small and Medium-sized Enterprises)** around Manchester hire from **February–May**.
* **Where to search:** University Careers Portal, **Gradcracker**, **Bright Network**, **LinkedIn**, **Indeed UK**, and Manchester hubs (MediaCityUK, Manchester Science Park).

### 2. UK CV Structure & Formatting Rules
* **Length:** 1 page (preferred for early career) or maximum 2 full pages.
* **NEVER include on a UK CV:** Photo, date of birth/age, marital status, nationality, or religion (UK anti-discrimination norm). Include only: Name, `Manchester, UK`, UK Phone, Email, LinkedIn, GitHub/TryHackMe link.
* **Bullet Formula (Action Verb + Tool + Result):**  
  *Weak:* `"Did Network Security labs at uni."`  
  *Strong:* `"Analyzed captured HTTP and TLS traffic in Wireshark to spot simulated Man-in-the-Middle attacks and documented firewall mitigation rules."`

### 3. Cover Letters & The STAR Interview Method
* **Cover Letter (3 short paragraphs):** (1) *Why This Company* (mention their real work), (2) *Why This Role*, (3) *Why Me* (2 concrete examples).
* **STAR Behavioral Interviews:** Every "Tell me about a time..." question should follow:
  * **S (Situation):** Quick 1–2 sentence backdrop.
  * **T (Task):** What you needed to achieve.
  * **A (Action):** What **you** specifically did (longest part, say *"I"*, not *"we"*).
  * **R (Result):** Measurable outcome or lesson learned.
* **Technical Screening & Assessment Centres:** Intern interviews test clear fundamentals (`HTTPS vs HTTP`, `CIA Triad`) and honesty (*"I don't know yet, here is how I'd look it up"*). Assessment centres test teamwork in group discussions (involve quiet teammates, watch the clock!) and a short presentation.

### 4. Building Proof Without Prior Tech Jobs & UK Visa Checks
* Complete **TryHackMe** beginner rooms, set up a safe home lab using **VirtualBox** (free software to run virtual computers like Kali Linux inside Windows), write beginner notes on **GitHub**, and attend free local community meetups like **BSides Manchester** or **OWASP Manchester**.
* **International Students:** Check early with your university's Careers & Visa team that your official degree title includes *"with Industrial Placement"* and verify UK Student Visa work-hour rules.

---

## Module 9: Cybersecurity Master's Project (MSc Dissertation)

> **Big Idea:** Your final independent research project (worth **60 of 180 credits**, ~3–4 months over summer, ~10,000–15,000 words).  
> **Prerequisites:** Modules 1–7 plus academic research skills (Part 2.7).

### 1. Three Project Styles & Narrowing Your Topic
* **3 Main Styles:** (1) *Technical Build & Evaluate* (build a small security tool and test how well it works), (2) *Lab Comparison* (compare 2–3 existing tools against safe test attacks), or (3) *People/Policy Study* (survey UK small businesses on why they struggle with Cyber Essentials).
* **Pick a Sharp, Specific Question:**  
  *Too broad:* `"How can we stop phishing?"` *(Takes a lifetime!)*  
  *Sharp & Doable:* `"How accurately can a Python machine-learning program (a pattern-spotting algorithm trained on thousands of real and fake web links) catch brand-new phishing URLs compared to simple blocklists, and how often does it raise false alarms?"`

### 2. Typical UK Dissertation Chapters
1. **Abstract (~250 words):** Mini-summary of whole thesis → 2. **Introduction** (Why it matters + Research Questions) → 3. **Literature Review** → 4. **Methodology** (Exact plan, datasets, ethics) → 5. **Implementation / Findings** → 6. **Evaluation & Critical Discussion** (Test numbers + honest weaknesses!) → 7. **Conclusion & Future Work**.

### 3. Literature Review & Evaluation Metrics (In Plain English)
* **Literature Review (Compare, don't list!):** Group studies by theme and compare them (*"Smith (2022) got 94% accuracy but used old 2016 emails; Patel (2024) ran 10× faster on fresh links but struggled with shortened URLs"*).
* **How You Measure Security Tools (4 Simple Numbers):** Imagine building an email spam/phishing detector tested on 100 emails:
  * **True Positive (TP):** Real phishing email **correctly caught**! (Good!)
  * **False Positive (FP — False Alarm):** Safe email from your mum **wrongly flagged as phishing**! *(Too many false alarms annoy users into turning the tool off.)*
  * **False Negative (FN — Missed Attack):** Real phishing email **that slipped past undetected**! *(Very dangerous!)*
  * **Accuracy, Precision & Recall:** Percentages combining those counts—**Accuracy** = overall % right; **Precision** = *"When it shouts Phishing!, how often is it actually right?"*; **Recall** = *"Out of all real phishing emails, how many did it catch?"*

### 4. Ethics Approval & Managing Summer Time
* **Ethics Approval (Mandatory before starting!):** Any survey, interview, or system test requires university ethics sign-off: getting **Informed Consent** (participants agree freely), storing data anonymously on encrypted university drives, and **never testing live external websites**.
* **Summer Plan:** Month 1 (Proposal, Ethics, Literature Review) → Month 2 (Build/Surveys + daily backups & lab diary) → Month 3 (Run tests, make charts, write Evaluation) → Final Weeks (Polish & format citations automatically with free **Zotero** or **Mendeley**).

---

# Part 4: 8-Week "Zero-to-Ready" Pre-Study Schedule

Designed for **~1 hour per day (5 days/week)** before your course starts in Manchester.  
*(Short on time? For a **4-week sprint**, pair Weeks 1+2, 3+4, 5+6, and 7+8 at ~2 hours/day.)*

## Week 1: Computers, Files & Linux Basics
- [ ] **Day 1:** Study Part 2.1 (CPU, RAM, Storage, OS, Users vs `root`).
- [ ] **Day 2:** Understand why terminals are used and try opening a terminal.
- [ ] **Day 3:** Practice `pwd`, `ls`, `cd`, `mkdir`, `cat` (TryHackMe *Linux Fundamentals Part 1*).
- [ ] **Day 4:** Study Linux `rwx` file permissions (`chmod`) & Least Privilege (Part 2.1).
- [ ] **Day 5:** Complete **Section A** in Part 5 and check answers.

## Week 2: How the Internet & Networks Work
- [ ] **Day 1:** Study Part 2.2 (IP vs MAC addresses, Public vs Private IPs, Packets).
- [ ] **Day 2:** Memorize the Big 5 Ports (`22` SSH, `53` DNS, `80` HTTP, `443` HTTPS, `3389` RDP).
- [ ] **Day 3:** Trace DNS resolution (`bbc.co.uk` → IP → HTTPS).
- [ ] **Day 4:** Study Firewalls, Routers, VPNs (TryHackMe *Network Fundamentals*).
- [ ] **Day 5:** Complete **Section B** in Part 5.

## Week 3: Security Mindset & Cryptography
- [ ] **Day 1:** Study Part 2.3 (CIA Triad + Asset/Threat/Vulnerability/Risk + AuthN vs AuthZ).
- [ ] **Day 2:** Study Part 2.4 (Encryption vs SHA-256 Hashing, Symmetric vs Asymmetric).
- [ ] **Day 3:** Trace how HTTPS/TLS combines Asymmetric & Symmetric crypto.
- [ ] **Day 4:** Complete **Section C & D** in Part 5 (including the safe hashing mini-task).
- [ ] **Day 5:** Review any tricky terms from Weeks 1–3.

## Week 4: Websites, Databases & Basic Python
- [ ] **Day 1:** Study Part 2.5 (Client–Server, APIs/JSON, SQL & SQL Injection / IDOR).
- [ ] **Day 2:** Study Part 2.6 (Python variables, lists, `if/else`, loops).
- [ ] **Day 3:** Run/trace the 14-line failed-login Python script in Part 2.6.
- [ ] **Day 4:** Complete **Section E** in Part 5.
- [ ] **Day 5:** Rest or catch up on missed days.

## Week 5: Defense & Attack Preview (Modules 1, 2 & 5)
- [ ] **Day 1:** Read **Module 1** in Part 3; watch a 20-min beginner Wireshark intro.
- [ ] **Day 2:** Read **Module 2** in Part 3 (5 Pentest phases, Nmap, Burp, XSS, CSRF).
- [ ] **Day 3:** Try a beginner TryHackMe room (*Intro to Offensive/Defensive Security*).
- [ ] **Day 4:** Read **Module 5** in Part 3 (Protection Rings, DAC/MAC/RBAC, ASLR/DEP).
- [ ] **Day 5:** Write a 1-page summary: *"How I would protect a small online bakery's network, site, and laptop."*

## Week 6: Forensics & Cloud/Distributed Systems (Modules 3 & 6)
- [ ] **Day 1–2:** Read **Module 3** in Part 3 (Order of Volatility, Write-Blockers, Chain of Custody, File Carving, Volatility).
- [ ] **Day 3–4:** Read **Module 6** in Part 3 (Zero Trust, OAuth/OIDC, JWT, mTLS, Shared Responsibility, BFT).
- [ ] **Day 5:** Summarize in 5 sentences how JWT + mTLS protect microservices.

## Week 7: Governance, UK Laws & Responsible Tech (Modules 4 & 7)
- [ ] **Day 1–2:** Read **Module 4** + Part 2.7 (NCSC Cyber Essentials, UK GDPR 7 principles & 72h rule, ISO 27001, BCP/DRP).
- [ ] **Day 3–4:** Read **Module 7** (Ethical frameworks, AI bias, Privacy by Design, Coordinated Vulnerability Disclosure).
- [ ] **Day 5:** Practice critical writing (300 words): *"Should companies be allowed to 'hack back' against attackers?"*

## Week 8: Placement Readiness & Master's Research (Modules 8 & 9)
- [ ] **Day 1–2:** Read **Module 8**; draft a 1–2 page UK-format CV (no photo/DOB) and create LinkedIn/TryHackMe profiles.
- [ ] **Day 3:** Write 3 **STAR** interview stories from past work/study/life.
- [ ] **Day 4:** Read **Module 9** + Part 2.7; search Google Scholar for 2 cybersecurity papers and skim their Abstract & Conclusion.
- [ ] **Day 5:** Complete **Section F (All 9 Modules Quiz)** in Part 5.

### Best Free Resources
* **TryHackMe (`tryhackme.com`):** *Pre Security* learning path (interactive, browser-based).
* **Professor Messer (YouTube):** Free **Network+** and **Security+** playlists.
* **UK NCSC (`ncsc.gov.uk`):** Official UK cybersecurity guidance cited heavily in MSc essays.
* **CS50 Cybersecurity (Harvard / YouTube):** Beginner-friendly 5-lecture big picture.

---

# Part 5: Practice Exercises & Full Answer Key

Try answering on paper before scrolling to the **Answer Key** at the bottom!

## Section A: Computers, OS & Linux (Week 1)
1. **A1.** Malware running *only* in **RAM** infects a laptop. If you pull the power plug out immediately, what happens—and why would a Digital Forensics expert be upset?
2. **A2.** Match each command to its action: `pwd`, `ls -la`, `grep "ERROR" system.log`, `chmod`, `sudo`  
   *(a) Search for "ERROR" in file · (b) Show current folder · (c) Run as admin · (d) List all files + hidden + permissions · (e) Change file permissions*
3. **A3.** Why is running a web browser or web server as `root` dangerous?
4. **A4.** A file with API keys has permissions `-rw-r--r--`. Who can read it right now, and how should it be fixed?

## Section B: Internet & Networking (Week 2)
1. **B1.** Match ports `22`, `53`, `80`, `443`, `3389` to: HTTPS, DNS, Windows RDP, SSH, HTTP.
2. **B2.** Order the 4 steps when visiting `www.manchester.ac.uk`:  
   *(a) Open TLS connection to Port 443 · (b) Ask DNS for IP · (c) Server sends HTML/CSS packets · (d) DNS replies with IP*
3. **B3.** True or False: *"On free airport Wi-Fi, visiting a plain `http://` website (no padlock) lets the router owner read what I type."*

## Section C: CIA Triad & Security Thinking (Week 3)
1. **C1.** Identify **Confidentiality**, **Integrity**, or **Availability**:  
   *(1) Ransomware locks hospital schedules · (2) Stolen customer passwords leaked online · (3) Hacker alters grade `52%` to `88%`*
2. **C2.** Classify as **Asset**, **Vulnerability**, **Threat**, or **Risk**:  
   *(1) Bug in PDF reader · (2) Company payroll data · (3) High chance criminals exploit the bug costing £200k · (4) Cybercriminal group sending malicious PDFs*
3. **C3.** Explain **Authentication** vs. **Authorization** using a hotel keycard analogy.

## Section D: Cryptography (Week 3)
1. **D1.** Explain the difference between **Hashing (SHA-256)** and **Encryption (AES)**.
2. **D2.** Alice wants to send Bob a secret message without having met to share a key. Does she lock it with Bob's **Public Key** or **Private Key**?
3. **D3 (Safe Hands-On):** Create `test.txt` containing `hello`, run a SHA-256 hash (`Get-FileHash test.txt -Algorithm SHA256` on Windows, `shasum -a 256 test.txt` on Mac, `sha256sum test.txt` on Linux), change `hello` to `Hello`, and hash again to observe the avalanche effect.

## Section E: Web/SQL & Python (Week 4)
1. **E1.** Visiting `/profile?id=105` shows your profile; changing it to `id=106` shows another customer's address. What vulnerability is this, and did the site fail **Authentication** or **Authorization**?
2. **E2.** Predict the exact output:
```python
ports = [21, 22, 80, 443]
safe_ports = [443]
for p in ports:
    if p in safe_ports:
        print(f"Port {p}: Encrypted")
    else:
        print(f"Port {p}: Check if needed!")
```

## Section F: All 9 Modules Scenario Quiz (Week 8)
Match each scenario to one of the **9 MSc modules**:
1. Signed contract to test if a banking API leaks other customers' balances.
2. Cloning a seized laptop with a write-blocker, SHA-256 hash, and Chain of Custody log.
3. Helping a Manchester firm achieve ISO 27001 and UK GDPR compliance.
4. Configuring Zero Trust, mTLS, and short-lived JWTs across 12 AWS microservices.
5. Blocking port 3389 on a firewall and inspecting packets in Wireshark.
6. Disabling `root` SSH login, enabling ASLR/DEP, and patching an Ubuntu server.
7. Auditing an AI hiring tool for postcode discrimination and writing ethical guardrails.
8. Writing a 1-page UK CV (no photo) with STAR stories for placement interviews.
9. Formulating a research question, reviewing 25 papers, building a phishing detector, and writing 12,000 words.

---

## Answer Key & Explanations

* **Section A:**  
  * **A1:** Pulling the plug wipes **RAM**, destroying volatile evidence (fileless malware, network sockets, encryption keys)—always dump RAM first!  
  * **A2:** `pwd`→(b), `ls -la`→(d), `grep`→(a), `chmod`→(e), `sudo`→(c).  
  * **A3:** Under **Least Privilege**, if a browser/web server running as `root` is hacked, the attacker owns the entire OS immediately.  
  * **A4:** Owner (`rw-`), Group (`r--`), and **Others** (`r--`) can all read it! Restrict to `-rw-------` so only the owner can read it.
* **Section B:**  
  * **B1:** `22` SSH, `53` DNS, `80` HTTP, `443` HTTPS, `3389` RDP.  
  * **B2:** `(b) → (d) → (a) → (c)`.  
  * **B3:** **True**—plain HTTP traffic is unencrypted on the wire.
* **Section C:**  
  * **C1:** (1) Availability, (2) Confidentiality, (3) Integrity.  
  * **C2:** (1) Vulnerability, (2) Asset, (3) Risk, (4) Threat.  
  * **C3:** Authentication = showing passport at reception (*who you are*); Authorization = which doors your keycard opens (*what you're allowed to access*).
* **Section D:**  
  * **D1:** Encryption is two-way (reversible with key); Hashing is one-way (fixed digital fingerprint to detect tampering).  
  * **D2:** Bob's **Public Key** (only Bob's Private Key can unlock it).  
  * **D3:** Changing one capital letter completely alters the entire 64-character SHA-256 string.
* **Section E:**  
  * **E1:** **Broken Access Control (IDOR)**—failed **Authorization** (it knew who you were, but didn't check permission for `id=106`).  
  * **E2:** Prints `Port 21: Check if needed!`, `Port 22: Check if needed!`, `Port 80: Check if needed!`, `Port 443: Encrypted`.
* **Section F:**  
  1. Module 2 (Penetration Testing) · 2. Module 3 (Digital Forensics) · 3. Module 4 (InfoSec Management & Compliance) · 4. Module 6 (Distributed Systems Security) · 5. Module 1 (Network Security) · 6. Module 5 (Operating Systems Security) · 7. Module 7 (Responsible Technology) · 8. Module 8 (Preparation for Placement) · 9. Module 9 (Cybersecurity Master's Project).
