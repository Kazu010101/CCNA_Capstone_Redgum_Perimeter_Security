
# Securing Redgum Pty Ltd: a Two-Site Network Perimeter - CCNA Capstone

*Redgum company is made up, but the lab is real. Every config, output and log line in this note comes from my own Cisco Packet Tracer build, unless I've marked it **Illustrative**. Since I did this capstone project on ongoing basis, I spotted some corrections required in the work after review. This is marked as **WORK_CORRECTION**. 

> [!NOTE]
> **At a glance**
>
> - **The company:** Redgum Accounting Group has a head office (HQ) in Melbourne CBD and a smaller branch in Geelong, about 30 staff. They store clients' tax file numbers (TFNs), so a leak would be a big deal.
> - **The problem:** the network was built to *work*, but not to be *safe*. Anyone could get into the devices, traffic between the two offices wasn't encrypted, nothing filtered traffic at the branch, nothing watched for attacks, and there were no useful logs.
> - **What I did:** I assessed the network and found 10 problems, planned a fix for each one, then built and secured 3 routers, 3 switches and an ASA 5505 firewall. Then I attacked my own build to check the fixes really worked.
> - **What happened:** password guessing over SSH got locked out after 3 tries (for 300 seconds, and every attempt was logged) · a flood of pings was blocked by the IPS (20 out of 20 dropped, each one alerted) · traffic between the offices was encrypted with AES-256 IPsec (I proved it three different ways) · the branch router now only lets in replies to conversations started from inside (testing the "block everything else" part is still on my re-test list).
> - **Short on time?** Jump to the [summary](#9-summary).

| Item | Detail |
|---|---|
| **Role** | Network security consultant (simulated engagement) |
| **Primary tool** | Cisco Packet Tracer - 1941 routers (securityk9 licence), 2960 switches, ASA 5505 |
| **Disciplines** | CCNA routing and switching (90%)· Security+ (5%)· SOC detection (5%)|

> [!NOTE]
> **How to read this note**
>
> I'm studying defensive cybersecurity and I had studied CCNA for my networking skills. I wrote this for other learners at the same stage. So, whenever a new idea comes up, look for a **"What is...?"** box. It explains the idea in beginner-friendly and plain English, usually with an everyday comparison. If you already know it, just skip past it.

## Contents

- [1. Scenario](#1-scenario)
- [2. Approach](#2-approach)
- [3. Phase 1 - Assess](#3-phase-1---assess)
- [4. Phase 2 - Design](#4-phase-2---design)
- [5. Phase 3 - Build and harden](#5-phase-3---build-and-harden)
- [6. Phase 4 - Attack and verify](#6-phase-4---attack-and-verify)
- [7. Troubleshooting log](#7-troubleshooting-log)
- [8. Security lens](#8-security-lens)
- [9. Summary](#9-summary)
- [10. Skills demonstrated](#10-skills-demonstrated)
- [Appendix - Final configurations](#appendix---final-configurations)
- [References](#references)

---

## 1. Scenario

### The client

Redgum Accounting Group Pty Ltd is a made-up accounting and tax firm with two offices.

| | HQ - Melbourne CBD | Branch - Geelong |
|---|---|---|
| Staff | About 22 | About 8, including the firm's only IT Officer |
| What lives there | Staff LAN and the application server segment (practice management and tax software) | Staff LAN |
| Edge devices | R1 router + ASA 5505 firewall | R3 router |

Why does security matter so much for a firm like this? I used the CIA triad to think it through.

> [!TIP]
> **What is the CIA triad?**
>
> It's the three things security tries to protect: **Confidentiality** (only the right people can see the data), **Integrity** (nobody can secretly change it) and **Availability** (it's there when people need it). Think of a bank vault: only staff get in, nobody swaps the cash for fake notes, and it opens during business hours.

- **Confidentiality** - client TFNs, bank details and financial statements must stay private. Because Redgum handles TFNs, any breach involving TFN information falls under the Privacy Act's Notifiable Data Breaches (NDB) scheme, whatever the firm's turnover. In simple terms: if TFNs leak, the firm may have to report it to the regulator and tell the affected clients, and that would at least cause some reputational damage.
- **Integrity** - if someone changed figures or bank details, clients could lose real money.
- **Availability** - July to October is tax season, so the branch needs the HQ servers all day.

### Why Redgum engaged me

In this story, the firm's cyber-insurance renewal asked three questions nobody could answer "yes" to:

1. Is administrative access to network devices encrypted and individually authenticated?
2. Is data travelling between sites encrypted?
3. Can you detect attacks and produce logs to investigate them?

And when someone asked the company's only jack-of-all-trades IT Officer, "would we even know if someone tried?", nobody had an answer either. Answering these questions is the focus of this project.

### Scope and constraints

"Scope" just means what I'm allowed to work on.

- **In scope (mine to change):** R1, R3, S1-S3, the ASA and both WAN links.
- **Out of scope (not mine to touch):** the PCs themselves, the server operating systems, and R2 (it belongs to the ISP).
- **Constraints:** use the hardware the firm already owns (1941 routers with the securityk9 licence, 2960 switches, ASA 5505). In this scenario, there's no budget yet for an AAA server (a central login server) or a SIEM (a system that collects and analyses logs).

### Device roles

Here's the part each lab device plays in the story:

| Lab device | Role in the scenario | Security job |
|---|---|---|
| R1 (1941) | HQ edge router | OSPF, VPN endpoint, protected management plane |
| CCNAS-ASA (5505) | HQ firewall | Stateful filtering, PAT, DHCP for staff |
| S1, S2 (2960) | HQ access switches | Staff LAN, hardened trunk |
| PC-A, PC-B | HQ staff workstations | - |
| R1 Loopback 1 | HQ application server segment (simulated) | The asset the branch needs to reach |
| R2 (1941) | ISP router - "the Internet" | Untrusted; the external attacker's vantage point |
| R3 (1941) | Branch edge router | Zone-based firewall, IPS, VPN endpoint |
| S3 (2960) | Branch switch | Branch LAN |
| PC-C | IT Officer's admin workstation | The only host allowed to manage the ASA |

### Network Topology

There is a VPN tunnel between R1 and R3. The tunnel's traffic still physically travels through R2 (the internet), but R2 can't read it.

![Redgum's topology screenshot](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/Redgum's%20Network%20Topology.png)

### IP Addressing

| Device | Interface | IP address | Mask | Gateway |
|---|---|---|---|---|
| R1 | G0/0 | 209.165.200.233 | 255.255.255.248 | - |
| R1 | S0/0/0 (DCE) | 12.12.12.1 | 255.255.255.252 | - |
| R1 | Loopback 1 | 192.168.20.1 | 255.255.255.0 | - |
| R2 | S0/0/0 | 12.12.12.2 | 255.255.255.252 | - |
| R2 | S0/0/1 (DCE) | 23.23.23.2 | 255.255.255.252 | - |
| R3 | G0/1 | 192.168.30.1 | 255.255.255.0 | - |
| R3 | S0/0/1 | 23.23.23.1 | 255.255.255.252 | - |
| ASA | VLAN 1 - INSIDE (E0/1) | 192.168.10.1 | 255.255.255.0 | - |
| ASA | VLAN 2 - OUTSIDE (E0/0) | 209.165.200.234 | 255.255.255.248 | - |
| S1 | VLAN 1 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| S2 | VLAN 1 | 192.168.10.12 | 255.255.255.0 | 192.168.10.1 |
| S3 | VLAN 1 | 192.168.30.11 | 255.255.255.0 | 192.168.30.1 |
| PC-A | NIC | 192.168.10.2 | 255.255.255.0 | 192.168.10.1 |
| PC-B | NIC | 192.168.10.3 | 255.255.255.0 | 192.168.10.1 |
| PC-C | NIC | 192.168.30.3 | 255.255.255.0 | 192.168.30.1 |

> [!TIP]
> **What do /24, /29 and /30 mean?**
>
> The number after the slash says how much of the address is the *network* part. Think of it like a street name (the network) and house numbers (the hosts): the bigger the slash number, the fewer houses on the street. A /30 has just 2 usable addresses, which is perfect for a link between two routers. A /29 has 6, and a /24 has 254. In networking, the slashing of IP addresses is called CIDR notation. 

> [!NOTE]
> **Lab simplifications (things I simplified on purpose)**
>
> - **R2 plays "the Internet".** In my lab, R2 runs OSPF with both offices, so it also learns Redgum's private routes. A real ISP would never carry private (RFC 1918) addresses like 192.168.x.x. In real life, each office would send everything to the ISP using a default route, and private traffic would only travel inside the VPN.
> - **The server segment is a loopback** (Lo1). A loopback is a virtual interface that is always up, which makes it a handy Packet Tracer trick for pretending a whole server subnet exists.
> - **Passwords and keys are default lab values** from the Cisco training material. Never reuse them, and never publish real ones.

---

## 2. Approach

```mermaid
flowchart LR
    A["1 Assess<br/>as-found review"] --> B["2 Design<br/>controls + trade-offs"]
    B --> C["3 Build<br/>configure + verify"]
    C --> D["4 Attack<br/>simulate + collect evidence"]
    D --> E["5 Review<br/>in Part 2"]
```

Let's this like a small real-world job: look at what's already there, plan the fixes (and what each one costs), build and check each one, then attack the finished network. Reviewing my own work for mistakes is the last step, and it has its own note: [Part 2](CCNA_Capstone_Redgum_Part2_Review_and_Improvements.md).

To keep my testing and investigating focused, I used the **Alexiou Principle**. It's four questions that stop me from poking around randomly:

1. What question am I trying to answer?
2. What data do I need to answer it?
3. How do I get that data?
4. What does the data tell me?

---

## 3. Phase 1 - Assess

**How I checked it:** I read every device's `show running-config` (its current settings), checked how the login lines and interfaces were set up, traced the path branch traffic takes to reach the HQ servers, and asked two questions about each part of the network: who can reach this, and what could they do with it?

| ID | Finding (as found) | What could go wrong | CIA | Severity |
|---|---|---|---|---|
| F-01 | Console and privileged EXEC unprotected on every router and switch | Anyone with a console cable can plug in and control the device | C I A | Critical |
| F-02 | No secure remote management - a console visit or cleartext Telnet were the only options | Credentials sniffed on the wire; slow incident response (the IT Officer drives between sites) | C A | High |
| F-03 | No individual accounts, no AAA, no privilege model | Shared access and zero accountability | C I | High |
| F-04 | No limit on login attempts (urgent the moment remote access is turned on) | Password guessing against the edge routers | C I | High |
| F-05 | Switch ports accept any device; unused ports are live | Rogue device or MAC flooding on the staff LAN | C I A | Medium |
| F-06 | S1-S2 trunk on defaults: DTP negotiation, native VLAN 1 | VLAN hopping (switch spoofing, double tagging) | C | Medium |
| F-07 | Branch-to-HQ server traffic crosses the ISP in cleartext | Interception or tampering in transit | C I | High |
| F-08 | Branch edge router has no firewall policy | Anyone upstream can start connections into the branch LAN | C I A | High |
| F-09 | No intrusion detection or prevention at the branch edge | Reconnaissance and attacks go unseen | C I A | Medium |
| F-10 | HQ ASA at factory defaults (outside interface on DHCP, no NAT or management policy) | No controlled, predictable path in or out of the staff LAN | C I A | High |

The CIA column shows which part of the CIA triad each problem puts at risk. Severity is my own judgement of how likely and how harmful each one is.

> [!TIP]
> **A lesson from F-04**
>
> Every fix can open a new door. Turning on SSH fixed F-02 (no secure remote access), but it also gave attackers a login prompt to guess passwords at - so brute-force protection had to go in at the same time.

---

## 4. Phase 2 - Design

For each problem I picked a control, which is a fix or a protection. The last column uses CompTia Security+ terminology: *technical* means it's done with technology (rather than a policy or a person), *preventive* means it stops something happening, and *detective* means it notices when something happens.

| Finding | Control | Device(s) | Security+ control type |
|---|---|---|---|
| F-01 | Enable secret, authenticated console and VTY, idle timeouts | All | Technical · Preventive |
| F-02 | SSH v2 only, Telnet disabled | Routers, ASA | Technical · Preventive |
| F-03 | Local AAA with a named admin account | Routers, ASA | Technical · Preventive (enables accountability) |
| F-04 | Login block, failure logging, minimum password length | Routers | Technical · Preventive + Detective |
| F-05 | Port security, unused ports shut | Switches | Technical · Preventive - planned here, built in Phase 5 |
| F-06 | Static trunk, DTP off, unused native VLAN 99 | S1, S2 | Technical · Preventive |
| F-07 | Site-to-site IPsec VPN | R1, R3 | Technical · Preventive |
| F-08 | Zone-Based Policy Firewall: inside-to-outside inspected, everything else dropped | R3 | Technical · Preventive |
| F-09 | IOS IPS inline on the WAN interface | R3 | Technical · Detective + Preventive |
| F-10 | ASA security levels, PAT, DHCP, restricted SSH, ICMP inspection | ASA | Technical · Preventive |

### Key decisions and trade-offs

A trade-off is what you give up to get something else. Here's what I chose, and why:

- **Zone-based firewall on R3, not a second ASA.** The branch router (a 1941 with the securityk9 licence) can already do firewalling, IPS and VPN. One box does it all, and the firm doesn't have to buy anything, which is perfect because in this scenario, the company has no budget.
- **Site-to-site VPN, not remote-access VPN.** A site-to-site VPN connects two whole offices; a remote-access VPN connects one person's laptop. The whole branch needs HQ all day, so encrypting between the two routers means no VPN software on every PC (another less operational expenditure).
- **Local AAA, not RADIUS or TACACS+.** RADIUS and TACACS+ are central login servers, and the firm doesn't have one yet. Local AAA (accounts stored on each device) still gives everyone a named login and a lockout. The downside for this scenario: accounts live separately on every device, and there's no MFA (see the roadmap).
- **The IPS only checks incoming WAN traffic.** That's where untrusted traffic comes in, and checking just one direction stops a small router from working too hard.
- **PAT on the ASA.** It hides internal addresses and lets every staff PC share one outside address (more on PAT in 5.7).
- **ASA management from one PC only.** The IT Officer works from Geelong, so SSH to the ASA is allowed from PC-C and nowhere else. This is the idea of *least privilege*: give only the access that's actually needed.

---

## 5. Phase 3 - Build and harden

This is the basic yet important step. I built basic connectivity first (because you can't test a security control on a network that doesn't route), then the switches, then device logins, then the branch's protection, then the VPN, and finally the HQ firewall.

> [!TIP]
> **What does "harden" mean?**
>
> Hardening means removing the easy ways in: changing defaults, adding passwords and turning off things you don't use. It's like securing a house where you lock the doors, shut the windows you never open, and don't leave a key under the mat.

> [!NOTE]
> **How each control is written up**
>
> Each control follows the same pattern: **Finding → Decision → Config → Evidence → Why it matters for security.** The configs are written so you can paste them in after `configure terminal`. Lines starting with `!` are my comments explaining the why. Steps where the device asks you a question are shown with their prompts.

### 5.1 Foundation - addressing and OSPF

**Why first:** every later control (SSH, the firewall, the IPS and the VPN) depends on the routers being able to reach each other. Layer 3 (routing) has to work before you can secure it.

> [!TIP]
> **What is OSPF?**
>
> OSPF is a routing protocol: routers tell each other which networks they know about, and each router works out the best path. It's like a group of friends sharing one map - everyone adds the streets they know, then each person plans their own fastest route.

**Decision:** OSPFv2, process 1, single area 0. Interfaces facing a LAN or the ASA are passive: their networks are still advertised, but no hellos go out of them.

> [!TIP]
> **What is a passive interface?**
>
> OSPF routers find each other by sending small "hello" messages. A passive interface still puts its network on the shared map, but stops sending hellos out of that port, so nothing on that side can join the conversation. It's like putting your street on the map without inviting strangers on that street to help draw it.


```cisco
! ===== R1 (MELB) =====
hostname R1
interface GigabitEthernet0/0
 ip address 209.165.200.233 255.255.255.248
 no shutdown
interface Serial0/0/0
 ip address 12.12.12.1 255.255.255.252
 no shutdown
interface Loopback1
 ip address 192.168.20.1 255.255.255.0
router ospf 1
 network 12.12.12.0 0.0.0.3 area 0
 network 192.168.20.0 0.0.0.255 area 0
 ! Added during troubleshooting (section 7) - advertises the ASA outside subnet
 network 209.165.200.232 0.0.0.7 area 0
 passive-interface GigabitEthernet0/0
```
![R1 CONFIG](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/CCNA%20Capstone%20SS2.png)


```cisco
! ===== R2 (ISP) =====
hostname R2
interface Serial0/0/0
 ip address 12.12.12.2 255.255.255.252
 no shutdown
interface Serial0/0/1
 ip address 23.23.23.2 255.255.255.252
 no shutdown
router ospf 1
 network 12.12.12.0 0.0.0.3 area 0
 network 23.23.23.0 0.0.0.3 area 0
```
![R2 CONFIG](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/CCNA%20Capstone%20SS4.png)

```cisco
! ===== R3 (GEELONG) =====
hostname R3
interface GigabitEthernet0/1
 ip address 192.168.30.1 255.255.255.0
 no shutdown
interface Serial0/0/1
 ip address 23.23.23.1 255.255.255.252
 no shutdown
router ospf 1
 network 23.23.23.0 0.0.0.3 area 0
 network 192.168.30.0 0.0.0.255 area 0
 passive-interface GigabitEthernet0/1
```
![R3 CONFIG](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/CCNA%20Capstone%20SS6.png)

**Evidence from my build**

- Pings between all three routers: `Success rate is 100 percent (5/5)` in every direction.

![R1 ping ](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/CCNA%20Capstone%20SS12.png)
![R2 ping ](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/CCNA%20Capstone%20SS13.png)
![R3 ping ](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/CCNA%20Capstone%20SS14.png)

- PC-C to the HQ server segment (192.168.20.1): 4/4 replies at **TTL=253**. Keep that number in mind as it becomes important in [Test 3](#63-test-3---is-branch-to-hq-traffic-really-encrypted).
  
![PC-C ping ](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/CCNA%20Capstone%20SS15.png)

- `show ip ospf neighbor` (look for FULL, which means two routers have fully shared their maps) and `show ip route ospf` (the routes learned through OSPF).

![show ip ospf neighbor](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/CCNA%20Capstone%20show%20ip%20ospf%20and%20route.png)

> [!NOTE]
> **Why configuring passive interface matters for security**

> A passive interface means a rogue device plugged into the branch LAN can't make friends with R3 over OSPF and feed it fake routes (an attack called route poisoning). The analogy: share the map, but don't talk to strangers.

### 5.2 Switching layer - management and trunk security

**Finding:** F-06. Out of the box, a 2960 trunk negotiates with DTP and uses VLAN 1 as its native VLAN.

> [!TIP]
> **What are VLANs, trunks and the native VLAN?**
>
> A VLAN splits one physical switch into separate virtual networks - like separate floors in one building. A trunk is a link that carries traffic for many VLANs, like a lift that stops at every floor; each frame wears a floor badge (an 802.1Q tag) so the next switch knows where it belongs. The native VLAN is where frames *without* a badge end up.

> [!TIP]
> **What is DTP?**
>
> DTP (Dynamic Trunking Protocol) lets a switch port ask the device at the other end, "shall we be a trunk?", and set itself up automatically. It is smart, but that means an attacker's laptop can answer "yes".

**Decision:** set the trunk manually, turn DTP off and move the native VLAN to an unused VLAN (99). I also gave each switch a management IP and default gateway, so it can be managed (and later send logs) across subnets.

```cisco
! ===== S1 (S2 is identical except the SVI address: 192.168.10.12) =====
hostname S1
interface FastEthernet0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport nonegotiate
interface Vlan1
 ip address 192.168.10.11 255.255.255.0
 no shutdown
ip default-gateway 192.168.10.1
```
![S1 Config ](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/CCNA%20Capstone%20SS9.png)
![S2 Config ](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/CCNA%20Capstone%20SS10.png)
```cisco
! ===== S3 =====
hostname S3
interface Vlan1
 ip address 192.168.30.11 255.255.255.0
 no shutdown
ip default-gateway 192.168.30.1
```
![S3 Config ](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/CCNA%20Capstone%20SS11.png)

**Evidence from my build:** `show interfaces trunk` on S1 and S2:

![Trunk ](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/CCNA%20Capstone%20SS7.png)

![Trunk ](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/CCNA%20Capstone%20SS8.png)

> [!NOTE]
> **Why this matters for security**
>
> - **Switch spoofing:** if DTP is on, an attacker's laptop can pretend to be a switch, negotiate a trunk and see every VLAN - like getting into the lift that stops at every floor. Setting the trunk manually and adding `nonegotiate` switches that feature off.
> - **Double tagging:** the attacker hides a second badge under the first one. The first switch removes the outer badge, and the next switch reads the hidden one and delivers the frame to a VLAN the attacker shouldn't reach. It only works when the attacker's VLAN matches the trunk's native VLAN, so an unused native VLAN (99) breaks the trick.

### 5.3 Management plane - passwords, SSH, AAA and brute-force protection

**Findings:** F-01 to F-04.

> [!TIP]
> **What is the management plane?**
>
> It's everything you use to manage the device itself: logging in through the console cable or remotely, typing commands and changing settings. Think of it as a building's control room; whoever gets in there controls everything.

**Decision:** protect every way in (console, VTY and privileged EXEC) with hashed secrets; allow SSH v2 only; make people log in with a named local account through AAA; log out idle sessions; and slow down and log failed logins. I applied this to R1 and R3 (and to R2 in the packet tracer lab, where I first practised it).

```cisco
! ===== R1 (R3 identical apart from the hostname) =====
hostname R1
! .internal was reserved by ICANN in 2024 for private networks
ip domain-name koko.com
!
! Hashed secrets: privileged EXEC plus a named admin account
enable secret ciscoenapa55
username admin privilege 15 secret ciscoenapa55
security passwords min-length 10
!
! AAA: every login is checked against the local user database
aaa new-model
aaa authentication login default local enable
!
! SSH v2 only - the RSA key pair needs the hostname and domain name above
! (interactive form: crypto key generate rsa, then 1024 at the prompt)
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
!
line console 0
 exec-timeout 15 0
line vty 0 4
 transport input ssh
 exec-timeout 5 0
!
! Brute-force throttling: 3 failures within 30 s = no logins for 300 s
login block-for 300 attempts 3 within 30
login on-failure log
```

> [!NOTE]
> **Why no** `login local` **or line passwords?**
>
> This one confused me at first. Once `aaa new-model` is turned on, every line automatically uses the AAA `default` login method, so the per-line `login local` and line passwords in my first draft weren't needed any more. The `enable` at the end of the method list is only a backup for when the local user database can't be used at all - typing a wrong password does not fall through to it.

Cisco uses privilege levels from 0 to 15 to decide which commands someone can run - the higher the number, the more power:

| Level | What the user can do |
|---|---|
| 0 | `disable`, `enable`, `exit`, `help`, `logout` only |
| 1 | User EXEC - basic `show` and `ping` |
| 2-14 | Custom levels, built by assigning commands with `privilege exec level` |
| 15 | Privileged EXEC - everything (the `admin` account here) |

**Evidence from my build:** R1's running-config shows `transport input ssh`, `security passwords min-length 10` and `login on-failure log`, and PC-C gets an SSH password prompt from R1. [Test 1](#61-test-1---ssh-brute-force-against-r1) proves the lockout works.

**Also worth checking:** `show ip ssh` (it should say SSH is enabled, version 2.0) and `show login` (the lockout settings, and whether the router is blocking logins right now).

![show ip ssh](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/CCNA%20Capstone%20show%20ip%20ssh.png)

![show login](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/CCNA%20Capstone%20show%20login.png)

> [!NOTE]
> **Why this matters for security**
>
> - **AAA:** Authentication (who are you?), Authorisation (what are you allowed to do?) and Accounting (what did you do?) are like showing ID at the front desk, the rooms your key card opens, and the visitor log. This build covers authentication. However, the Accounting  at this stage stays weak until Phase 5 adds central logging.
> - **Secret vs password:** `secret` stores a hash; `password` stores plaintext, or reversible Type 7 at best. A hash is like a fingerprint of your password: the router can check it, but nobody can turn it back into the password. Type 7 is more like a simple code that anyone who knows the trick can undo. Always use `secret`.
> - **Telnet vs SSH:** Telnet sends your password in cleartext, like writing it on a postcard - anyone handling it can read it (ATT&CK T1040, Network Sniffing). SSH is a sealed envelope.
> - **Login block:** like a phone that locks for a while after too many wrong PINs. It slows down an online guessing attack from thousands of tries per minute into 3 tries per 5 minutes.

### 5.4 Branch perimeter - Zone-Based Policy Firewall on R3

> [!TIP]
> **Before you start - the securityk9 licence on R1 and R3**
>
> ZPF, IPS and IPsec are all part of the router's security feature pack, which has to be switched on with a licence first (and needs a reload). Both running-configs in my build show the licence line.
> ```cisco
> R3(config)# license boot module c1900 technology-package securityk9
> ACCEPT? [yes/no]: yes
> R3(config)# end
> R3# copy running-config startup-config
> R3# reload
> ```
![Security License ](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/CCNA%20Capstone%20SS20.png)

**Finding:** F-08. Anything on the internet side of R3 could open a connection straight into the branch LAN.

> [!TIP]
> **What are zones and a stateful firewall?**
>
> A zone is a group of interfaces with the same trust level - here, we have IN-ZONE (the branch LAN) and OUT-ZONE (towards the internet). A stateful firewall remembers who started each conversation. Picture a receptionist who knows you rang the plumber, so when the plumber calls back they're put straight through - but random callers aren't.

**Decision:** two zones, one direction. Traffic from the branch LAN going out is inspected (that's the stateful part), so the replies are allowed back in automatically. There's no rule letting the outside start a conversation inwards, so new inbound sessions are dropped by default. I chose ZPF over plain ACLs because it's stateful, it blocks traffic between zones by default.

```mermaid
flowchart LR
    subgraph IN["IN-ZONE - G0/1"]
        LAN["Branch LAN<br/>192.168.30.0/24"]
    end
    subgraph OUT["OUT-ZONE - S0/0/1"]
        WAN["ISP and HQ<br/>via R2 and the VPN"]
    end
    SELF(["Self zone<br/>R3 itself"])
    DROP(("Dropped"))
    LAN -->|"IN-2-OUT-PAIR: inspect, ACL 110"| WAN
    WAN -.->|"replies to inspected sessions"| LAN
    WAN -->|"new inbound sessions"| DROP
    WAN -.->|"to R3 itself: not filtered by this policy"| SELF
```

```cisco
! ===== R3 =====
zone security IN-ZONE
zone security OUT-ZONE
!
! What counts as "internal" traffic
access-list 110 permit ip 192.168.30.0 0.0.0.255 any
access-list 110 deny ip any any
!
class-map type inspect match-all INTERNAL-CLASS-MAP
 match access-group 110
!
policy-map type inspect IN-2-OUT-PMAP
 class type inspect INTERNAL-CLASS-MAP
  inspect
!
zone-pair security IN-2-OUT-PAIR source IN-ZONE destination OUT-ZONE
 service-policy type inspect IN-2-OUT-PMAP
!
interface GigabitEthernet0/1
 zone-member security IN-ZONE
interface Serial0/0/1
 zone-member security OUT-ZONE
```

**Evidence from my build:** `show policy-map type inspect zone-pair sessions` while PC-C pinged the HQ server (excerpt):

![show policy-map type ](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/CCNA%20Capstone%20SS16.png)

PC-C's ping created a tracked session (`SIS_OPEN`). That entry in the firewall's memory is what lets the replies back in. Anything that doesn't match ACL 110 falls into `class-default` and gets dropped.

> [!NOTE]
> **Design consequences**
>
> - **No OUT-2-IN pair** means HQ can't *start* a connection into the branch, not even through the VPN, because traffic that comes out of the tunnel still arrives on the OUT-ZONE interface. That's fine for Redgum, because the branch pulls data from HQ, not the other way round. However, ff HQ ever needed to push something, it is necessary to add a narrow OUT-2-IN rule.
> - **The self zone** (traffic to and from R3 itself) isn't covered by this policy - it's like mail addressed to the security guard rather than to a tenant. So R3's own logins need their own protection: 5.3 now, plus the management ACL in Phase 5.

> [!NOTE]
> **Why this matters for security**
>
> - **Stateful vs stateless:** a stateless ACL judges every packet on its own, with no memory. A stateful firewall remembers who started the conversation.
> - **Implicit deny between zones:** if no rule allows it, it's blocked. This "default deny" approach is the common starting point.
> - **Zones are segmentation** (Security+ calls them "security zones"): trust depends on where traffic comes from, not just on its IP address.

### 5.5 Branch perimeter - IOS IPS on R3

**Finding:** F-09. Nothing watched for, or blocked, hostile traffic arriving at the branch.

> [!TIP]
> **IDS vs IPS - what's the difference?**
>
> An IDS (intrusion detection system) watches traffic and raises an alert. An IPS (intrusion prevention system) sits in the path of the traffic, so it can also block it. Think smoke alarm versus sprinkler: one makes noise, the other actually does something about it.

**Decision:** Cisco IOS IPS, checking traffic coming in on S0/0/1 (the WAN side). It's signature-based, which means it looks for known attack patterns. I started small on purpose: retire (switch off) every signature group, switch the `ios_ips basic` group back on, then enable signature 2004 (ICMP Echo Request - the message a normal ping sends) with **alert + drop**. The goal is to make the branch invisible to ping sweeps (an attacker pinging a whole range of addresses to see who answers; it is like knocking on every door in a street to see who's home) and to stop ping floods at the door. Packet Tracer already keeps the signature files in flash, so I didn't need to import a key.

R3 Configuration:

```text
R3# mkdir ipsdir
Create directory filename [ipsdir]? <Enter>
R3# configure terminal
R3(config)# ip ips config location flash:ipsdir
R3(config)# ip ips name IPS-RULE
R3(config)# ip ips signature-category
R3(config-ips-category)# category all
R3(config-ips-category-action)# retired true
R3(config-ips-category-action)# exit
R3(config-ips-category)# category ios_ips basic
R3(config-ips-category-action)# retired false
R3(config-ips-category-action)# exit
R3(config-ips-category)# exit
Do you want to accept these changes? [confirm] <Enter>
R3(config)# interface Serial0/0/1
R3(config-if)# ip ips IPS-RULE in
R3(config-if)# exit
R3(config)# ip ips signature-definition
R3(config-sigdef)# signature 2004 0
R3(config-sigdef-sig)# status
R3(config-sigdef-sig-status)# retired false
R3(config-sigdef-sig-status)# enabled true
R3(config-sigdef-sig-status)# exit
R3(config-sigdef-sig)# engine
R3(config-sigdef-sig-engine)# event-action produce-alert
R3(config-sigdef-sig-engine)# event-action deny-packet-inline
R3(config-sigdef-sig-engine)# exit
R3(config-sigdef-sig)# exit
R3(config-sigdef)# exit
Do you want to accept these changes? [confirm] <Enter>
```

**Evidence from my build:** `show ip ips all`:

![show ip ips all](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/CCNA%20Capstone%2017.png)

- Also below, a working IPS on R3 as signified by the blocking of ping coming from R2, and generation of IPS-blocking logs on R3.
  
![R2 ping block](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/CCNA%20Capstone%20SS18.png)

> [!NOTE]
> **Why this matters for security**
>
> - **Signature-based** detection looks for known patterns - like a bouncer with photos of people who are banned. **Anomaly-based** detection flags anything unusual compared with normal behaviour - like a bouncer who notices someone acting strangely.
> - **IPS vs IDS:** this IPS sits inline (in the path), so it can drop packets (`deny-packet-inline`). An IDS can only alert.
> - **Fail-open vs fail-closed:** `IPS fail closed is disabled` means fail-open: if the IPS engine breaks, traffic keeps flowing without being checked. Think of an electronic door lock in a power cut - fail-open unlocks so people can still move around; fail-closed stays locked. Here availability wins over security. That's reasonable for a branch during busy tax season, but it should be a written-down decision, not a default nobody noticed.
> - **Tuning:** blocking every ping also stops ping-based monitoring tools from checking that R3 is alive. Later, A SOC would tune this - adjusting the rules so they block attacks without breaking normal work.

### 5.6 Site-to-site IPsec VPN between R1 and R3

**Finding:** F-07. Branch staff reached the HQ servers across the ISP in cleartext, so anyone on the path could read the traffic.

> [!TIP]
> **What are a VPN and IPsec?**
>
> A VPN builds a private, encrypted tunnel across a network you don't trust. IPsec is the set of protocols doing the encrypting and checking here. It's like putting your letters in a locked box before handing them to the public post: the postie still carries them, but can't read them.

**Decision:** a site-to-site IPsec tunnel between R1 and R3, set up with a crypto map using IKEv1 (also called ISAKMP). "Interesting traffic", which is the traffic that should go through the tunnel, is the HQ server segment talking to the branch LAN (ACL 101).

> [!TIP]
> **What are IKE Phase 1 and Phase 2?**
>
> The tunnel is built in two steps. In **Phase 1**, the two routers prove who they are and build a safe channel to talk in - like two people stepping into a private room and agreeing on a secret language. In **Phase 2**, they use that room to agree on how to pack and lock the actual data. These agreements are called SAs (security associations). Phase 2 creates two of them, one for each direction, and each gets an ID number called an SPI.

| | Phase 1 - IKE (ISAKMP SA) | Phase 2 - IPsec SAs |
|---|---|---|
| **Purpose** | Build an authenticated, encrypted channel to negotiate in | Build the tunnels that carry the data |
| **Negotiated here** | AES-256, SHA, pre-shared key, DH group 5, lifetime 3600 s | Transform set VPN-SET (ESP AES-256 + ESP SHA-HMAC), PFS group 5, proxy IDs from ACL 101 |
| **Result** | One bidirectional ISAKMP SA | Two one-way IPsec SAs, each with its own SPI |
| **Verify with** | `show crypto isakmp sa` | `show crypto ipsec sa` |

![show crypto ipsec](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/CCNA%20Capstone%20show%20crypto%20ipsec%20sa.png)

```mermaid
sequenceDiagram
    autonumber
    participant PCC as PC-C (branch)
    participant R3 as R3 (branch edge)
    participant R1 as R1 (HQ edge)
    participant SRV as HQ server (Lo1)
    PCC->>R3: Echo to 192.168.20.1 (matches ACL 101)
    Note over R3: No SA yet - packet dropped (send errors 1)
    R3->>R1: IKE Phase 1 - AES-256, SHA, pre-shared key, DH group 5
    R1-->>R3: ISAKMP SA up - secure channel for negotiation
    R3->>R1: IKE Phase 2 - transform set VPN-SET, proxy IDs from ACL 101
    R1-->>R3: Two IPsec SAs, one SPI per direction
    PCC->>R3: Next echo
    R3->>R1: ESP via R2 - payload unreadable to the ISP
    R1->>SRV: Decrypted echo
    SRV-->>PCC: Reply returns inside the tunnel (TTL 254)
```

```cisco
! ===== R1 (licence prerequisite: see 5.4) =====
! Interesting traffic: HQ server segment <-> branch LAN
access-list 101 permit ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
!
! Phase 1
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 5
 lifetime 3600
crypto isakmp key ciscovpnpa55 address 23.23.23.1
!
! Phase 2
crypto ipsec transform-set VPN-SET esp-aes 256 esp-sha-hmac
crypto map CMAP 10 ipsec-isakmp
 set peer 23.23.23.1
 set pfs group5
 set transform-set VPN-SET
 match address 101
!
interface Serial0/0/0
 crypto map CMAP
```

```cisco
! ===== R3 - as built =====
access-list 101 permit ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 5
 lifetime 3600
crypto isakmp key ciscovpnpa55 address 12.12.12.1
crypto ipsec transform-set VPN-SET esp-aes 256 esp-sha-hmac
crypto map CMAP 10 ipsec-isakmp
 set peer 12.12.12.1
 set transform-set VPN-SET
 match address 101
interface Serial0/0/1
 crypto map CMAP
```

**Evidence from my build:** PC-C's ping to 192.168.20.1 lost the first packet, then got 3 replies at TTL=254. Here's `show crypto ipsec sa` on R1:

![show cypto ipsac sa](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/CCNA%20Capstone%20SS26.png)

R3 shows the mirror image, with one difference that matters: `#send errors 1`. I explain what that means in [Test 3](#63-test-3---is-branch-to-hq-traffic-really-encrypted).

> [!NOTE]
> **Why this matters for security - which piece does which job**
>
>
> | Goal | Mechanism in this tunnel |
> |---|---|
> | Confidentiality | AES-256 (symmetric encryption) |
> | Integrity and origin | HMAC-SHA (`esp-sha-hmac`) |
> | Peer authentication | Pre-shared key (certificates scale better) |
> | Key exchange over an untrusted path | Diffie-Hellman group 5 |
> | Old sessions stay safe if a key leaks | PFS - a fresh DH exchange for Phase 2 keys |
> | Whole original packet protected | ESP in tunnel mode (new outer IP header) |
>
> **Is this crypto still current?** RFC 8247 (the IETF's guidance for IKEv2) rates DH group 5 as SHOULD NOT and HMAC-SHA1 as MUST- (still allowed, but on its way out). The lab brief used both. For a real network, I'd use IKEv2, DH group 14 or 19+, SHA-256 or better, and a long random key or certificates.

> [!TIP]
> **What are Diffie-Hellman and PFS?**
>
> Diffie-Hellman (DH) lets two routers end up with the same secret key without ever sending the key itself. The classic picture is two people each mixing a secret paint colour into a shared colour and swapping the results - both end up with the same final colour, but anyone watching can't un-mix it. PFS (perfect forward secrecy) means a fresh DH exchange for each new set of keys, so one stolen key only unlocks one session, not every session before it.

### 5.7 HQ perimeter - ASA 5505

**Finding:** F-10. The ASA was still on its factory settings.

**Decisions:**

- Two VLAN interfaces with security levels: INSIDE = 100 (fully trusted) and OUTSIDE = 0 (not trusted). Out of the box, a 5505 puts port E0/0 in VLAN 2 and E0/1 in VLAN 1.
- A fixed (static) outside address instead of one from DHCP, so routing and rules always point at the same address.
- SSH only, checked against the ASA's local user list, only from PC-C, with a 10-minute timeout.
- DHCP gives staff PCs addresses from .5 to .30, skipping the addresses already used by the gateway, switches and static PCs.
- A default route to R1, PAT for the whole staff LAN, and ICMP inspection so staff pings get their replies.

> [!TIP]
> **What are NAT and PAT?**
>
> NAT (Network Address Translation) swaps private addresses for public ones at the edge of the network. PAT (Port Address Translation) is the many-to-one version: every staff PC shares the ASA's single outside address, and the ASA uses port numbers to remember which reply belongs to which PC. It's like an office switchboard - everyone shares one public phone number, and the receptionist knows which extension each call belongs to.

```cisco
! ===== CCNAS-ASA =====
interface Vlan1
 nameif INSIDE
 security-level 100
 ip address 192.168.10.1 255.255.255.0
interface Vlan2
 nameif OUTSIDE
 security-level 0
 no ip address dhcp
 ip address 209.165.200.234 255.255.255.248
!
hostname CCNAS-ASA
domain-name koko.com
enable password ciscoenapa55
!
! Management: local AAA, SSH from the IT Officer's workstation only
username admin password adminpa55
aaa authentication ssh console LOCAL
crypto key generate rsa modulus 1024
ssh 192.168.30.3 255.255.255.255 OUTSIDE
ssh timeout 10
!
dhcpd address 192.168.10.5-192.168.10.30 INSIDE
dhcpd enable INSIDE
!
route OUTSIDE 0.0.0.0 0.0.0.0 209.165.200.233
!
! PAT: the whole staff LAN shares the outside interface address
object network INSIDE-NET
 subnet 192.168.10.0 255.255.255.0
 nat (INSIDE,OUTSIDE) dynamic interface
!
! Stateful ICMP: replies to pings that staff start are allowed back in
class-map inspection_default
 match default-inspection-traffic
policy-map global-policy
 class inspection_default
  inspect icmp
service-policy global-policy global
```
> [!TIP]
> **What is an RSA key pair?**
>
> SSH needs a pair of keys to set up its encryption: a public key the ASA hands out, and a private key it keeps to itself. It's like giving out open padlocks that anyone can snap shut on a box, while you keep the only key that opens them.

**Evidence from my build:** after the OSPF fix in section 7, PC-C opened an SSH session to the ASA at 209.165.200.234 - the only source the ASA accepts for SSH.

![ASA CLI: show crypto key mypubkey rsa, show route and show xlate](asa_show_crypto_key_and_route.png)

What this screenshot shows:

- **Enable:** typing `enable` asks for a password, so privileged mode on the ASA is protected.
- **RSA key:** `show crypto key mypubkey rsa` lists a 1024-bit key pair called `<Default-RSA-Key>`, generated at `0:0:9 UTC March 1 1993` - nine seconds after the simulated boot. I never ran `crypto key generate rsa` on the ASA. The "Default" name and the boot-time timestamp suggest Packet Tracer's ASA made this key pair by itself, which explains why SSH from PC-C worked without a key step in my config.
- **Routing:** `show route` shows the default route `S* 0.0.0.0/0 via 209.165.200.233` (towards R1), plus the INSIDE network 192.168.10.0/24 on Vlan1 and the OUTSIDE network 209.165.200.232/29 on Vlan2 - matching the config above. The table also lists 209.165.200.0/29 on OUTSIDE, which isn't in my config. I haven't worked out where it comes from yet.
- **PAT:** `show xlate` says `0 in use`. Nothing was crossing the ASA when I took this, so it doesn't show PAT in action.
- **DHCP:** my Packet Tracer version answered `show dhcpd binding` with `% Incomplete command`, so the DHCP pool isn't shown here.

> [!NOTE]
> **Why this matters for security**
>
> - **Security levels are trust levels:** traffic going from 100 down to 0 is allowed and tracked; traffic going from 0 up to 100 is blocked unless an ACL allows it. Think of water: it flows downhill on its own, but needs a pump to go uphill.
> - **NAT is not a firewall rule**, but with PAT, outsiders have no direct way to reach a staff PC unless that PC started the conversation. It adds a layer of protection (defence in depth - like having a fence, a locked door *and* an alarm), but it doesn't replace proper rules.
> - **ICMP inspection** (`inspect icmp`) lets the replies come back without opening ICMP to everyone outside.
> - On the ASA, `enable password` is stored as a hash - unlike IOS, where you need `enable secret` for that.

---

## 6. Phase 4 - Attack and verify

Next, I attacked my own build on the Packet Tracer. Each test answers one question, using the Alexiou Principle from section 2.

> [!TIP]
> **What is MITRE ATT&CK?**
>
> It's a free catalogue of real attacker techniques, each with an ID such as T1110.001. Think of it as a dictionary of attacker "moves", so defenders everywhere can describe an attack in the same language.

| # | Question | Simulated technique (ATT&CK) | Expected | Result |
|---|---|---|---|---|
| T1 | Can someone guess R1's admin password over SSH? | Password guessing (T1110.001) from PC-C | Lockout after 3 failures, logged | **PASS** |
| T2 | Can the Internet side sweep or flood the branch edge with ICMP? | ICMP flood (T1498.001) / sweep (T1595.001) from R2 | Dropped inline, alerted | **PASS** |
| T3 | Is branch-to-HQ server traffic really encrypted? | Interception on the ISP path (T1040) | ESP-encapsulated, counters rising | **PASS** |
| T4 | Can the outside start a session into the branch LAN? | Unsolicited inbound connection | Dropped by the ZPF | Not tested in the original build - on the re-test list |

### 6.1 Test 1 - SSH brute force against R1

> [!TIP]
> **What is a brute-force attack?**
>
> It's guessing passwords over and over until one works - like trying every key on a giant key ring. Against a live login prompt, the device can fight back by slowing the attacker down, which is exactly what the login block does.

1. **Question:** if an attacker gets onto a branch PC and tries to guess R1's admin password, does R1 stop them - and would we even know?
2. **Data:** R1's `SEC_LOGIN` log messages, and what PC-C sees on screen.
3. **How:** I ran `ssh -l admin 12.12.12.1` from PC-C and typed wrong passwords while watching R1's log. The lab brief asked for a Telnet test, but Telnet is switched off (`transport input ssh`), so SSH was the realistic way in.
4. **What it told me:**

![brute ](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/CCNA%20Capstone%20SS24.png)

- **3 failures in 13 seconds** (00:40:59 to 00:41:12), all from the same source, 192.168.30.3, against the same account, `admin`, on port 22 (SSH).
- The third failure switched on "quiet mode" (the lockout), logged at **severity 1 (alert)** - the router's way of saying "look at this now".
- While quiet mode was on, PC-C got `% Connection refused by remote host`. R1 had automatically built an ACL called `sl_def_acl` that blocks Telnet, HTTP and SSH.
- Quiet mode switched off at 00:46:12 - **exactly 300 seconds** later - and the next attempt got a password prompt again.

```mermaid
sequenceDiagram
    participant A as PC-C (simulated attacker)
    participant R1 as R1 (HQ edge)
    A->>R1: SSH as admin, wrong password (00:40:59)
    R1-->>A: LOGIN_FAILED 1
    A->>R1: Wrong password (00:41:01)
    R1-->>A: LOGIN_FAILED 2
    A->>R1: Wrong password (00:41:12)
    R1-->>A: LOGIN_FAILED 3, QUIET_MODE_ON (sl_def_acl)
    A->>R1: New SSH session
    R1-->>A: Connection refused
    Note over R1: 300 s block period
    R1->>R1: QUIET_MODE_OFF (00:46:12)
    A->>R1: New SSH session
    R1-->>A: Password prompt again
```

> [!TIP]
> **Analyst notes**
>
> - **Why PC-C?** It's the worst case. PC-C is the admin's PC, and after Phase 5 it's the only PC allowed to reach the login prompt at all. Security people call this "assume breach": plan as if an attacker is already inside - for example, after a phishing email lands on that exact PC.
> - **The attacker guessed the username `admin`.** A default-looking username gives away half of the login. A less obvious admin username makes guessing harder.

### 6.2 Test 2 - ICMP flood against the branch edge

1. **Question:** can someone on the internet side sweep or flood R3 with pings - and does the IPS see it?
2. **Data:** R2's ping results and R3's IPS alerts.
3. **How:** an extended ping from R2 to 23.23.23.1 with a repeat count of 20. (tried `ping -t` but it is a Windows option, Cisco IOS doesn't have it.)
4. **What it told me:** R2 reported `Success rate is 0 percent (0/20)`, and R3 logged one alert per packet:

![Redgum's topology screenshot](https://github.com/Kazu010101/CCNA_Capstone_Redgum_Perimeter_Security/blob/main/CCNA%20Capstone%20SS/CCNA%20Capstone%20SS24.png)

- Signature 2004 is ICMP Echo Request - a normal ping. The source was 23.23.23.2 (the ISP side), and the target was R3's WAN address.
- RiskRating 25 is low on Cisco's 0-100 scale. One alert on its own is just noise; twenty in a few seconds from the same source is a pattern worth a ticket.
- Earlier, a ping from R2 to the branch gateway (192.168.30.1) was dropped with the same alert, so the IPS covers anything coming in through R3's WAN interface.

> [!IMPORTANT]
> **What this test does and doesn't prove**
>
> Signature 2004 fires on **every** ping, so this proves the IPS blocks ping-based scanning - not that it protects against a big flood (a denial-of-service, or DoS, attack, which tries to overwhelm something so real users can't use it). One ping or a million, the IPS treats each packet the same way, and a real flood would fill the internet link before R3 even saw it. It's the difference between hanging up on one prank caller and your phone line being jammed by thousands of calls at once. Real DoS protection happens further upstream (the ISP's DDoS protection) and through rate limiting.

### 6.3 Test 3 - Is branch-to-HQ traffic really encrypted

1. **Question:** is branch-to-HQ server traffic really encrypted across the ISP, or just routed normally?
2. **Data:** PC-C's ping output, `show crypto ipsec sa` on both routers, and the reply TTLs from before and after the VPN.
3. **How:** I pinged 192.168.20.1 from PC-C to create interesting traffic, then read the SAs on R1 and R3.
4. **What it told me:** six observations from three different sources, all pointing the same way.

| # | Observation | Source | What it means |
|---|---|---|---|
| 1 | First reply "Request timed out", then 3 replies (25 % loss) | PC-C | The first packet triggered IKE and was dropped while the tunnel was built |
| 2 | `#send errors 1` on R3 only | R3 | That one dropped packet - R3 (the branch) started the tunnel |
| 3 | `#pkts encaps: 3` and `#pkts decaps: 3` on both peers | R1, R3 | The 3 successful echo/reply pairs travelled inside ESP |
| 4 | R1 inbound SPI 0xE1EEF96F = R3 outbound SPI; R1 outbound SPI 0x28A54D34 = R3 inbound SPI | R1, R3 | Two one-way SAs, mirrored on both peers |
| 5 | `esp-aes 256 esp-sha-hmac`, `in use settings ={Tunnel, }`, `Status: ACTIVE` | R1, R3 | AES-256 confidentiality, HMAC-SHA integrity, whole original packet encapsulated |
| 6 | Reply TTL 253 before the VPN, 254 after | PC-C | The inner packet no longer "sees" R2 - encapsulation visible from the endpoint |

> [!TIP]
> **What is TTL?**
>
> TTL (time to live) is a countdown number inside every packet. Each router the packet passes through takes 1 off, and if it reaches zero the packet is thrown away - that stops packets looping around forever. So the TTL you receive tells you how many routers the packet went through.

> [!NOTE]
> **Why the TTL went up by one**
>
> This was my favourite discovery in the whole project. R1 sends its reply with TTL 255. **Before the VPN**, R2 and R3 each take 1 off, so PC-C sees 253. **After the VPN**, R1 puts the reply inside a new ESP packet - a new envelope with new addresses on it - and R2 only changes the TTL on the outside envelope. R3 opens the envelope and forwards the original packet (its TTL is still 255), taking 1 off, so PC-C sees 254. R2 has become invisible to the packet inside, which is exactly what tunnel mode is supposed to do.

### 6.4 Test 4 - Does the ZPF block unsolicited inbound traffic

I didn't run this one in the original build. The session table proves the firewall tracks conversations started from inside; it doesn't prove that conversations started from outside get dropped.

---

## 7. Troubleshooting log

This was the most useful mistake I made in the whole project.

**Symptom:** PC-C couldn't SSH to the ASA at 209.165.200.234, even though the ASA allowed SSH from 192.168.30.3.

1. **Question:** is the ASA refusing me, or is my traffic never getting there?
2. **Data:** whether each hop on the path can be reached, and R1's OSPF settings.
3. **How:** I pinged R1's ASA-facing interface (209.165.200.233) from PC-C - it failed, so the ASA wasn't the problem. Then `show ip ospf interface` on R1 showed that G0/0's subnet wasn't part of OSPF.
4. **Root cause:** 209.165.200.232/29 was never advertised, so R3 had no route to the ASA's outside subnet. My traffic was being dropped long before it got anywhere near the firewall.

**Fix:**

```cisco
! ===== R1 =====
router ospf 1
 network 209.165.200.232 0.0.0.7 area 0
```

G0/0 stays passive. SSH from PC-C to the ASA worked on the next try.

> [!TIP]
> **Lessons**
>
> - Check the layers from the bottom up before blaming a security control. A missing route can look exactly like a firewall block.
> - `passive-interface` stops OSPF hellos, but it doesn't advertise anything by itself - the subnet still needs a `network` statement.
> - A faster clue for next time: `show ip route` on R3 would have shown there was no route to 209.165.200.232/29.

---

## 8. Security lens

This section links the project to the cybersecurity side of what I'm studying: Security+, SOC work and digital forensics.

### 8.1 Security+ mapping

Security+ (SY0-701) splits its content into five domains. Here's where each one shows up in this project:

| Security+ (SY0-701) domain | Where it shows up in this project |
|---|---|
| 1.0 General Security Concepts | CIA rating per finding; AAA; control categories and types; cryptography (AES, HMAC-SHA, Diffie-Hellman, pre-shared keys, PFS); change management (the PFS drift) |
| 2.0 Threats, Vulnerabilities and Mitigations | Brute force, sniffing, on-path attacks, VLAN hopping, rogue devices, reconnaissance, DoS; mitigations: hardening, least privilege, encryption, segmentation, monitoring |
| 3.0 Security Architecture | Security zones (ZPF, ASA security levels), device placement (inline IPS at the WAN edge), fail-open vs fail-closed, IPsec tunnel mode, NAT |
| 4.0 Security Operations | Hardening network devices, log aggregation and alerting, alert tuning (signature 2004), investigation, digital forensics (time sync, preservation, baselines) |
| 5.0 Security Program Management and Oversight | Findings register with severities, NDB obligations, insurer-driven requirements, testing and documentation |

Security+ also sorts controls by what they do. A compensating control (the last row) is a stand-in you use when the ideal control isn't possible yet:

| Control type | Examples in this build |
|---|---|
| Preventive | SSH only, login block, ZPF, ASA policy, IPsec, port security |
| Detective | IPS alerts, `SEC_LOGIN` logs, ACL deny logging, port-security violations, central syslog |
| Deterrent / directive | Login banner - states the rules and warns that activity is monitored |
| Corrective | Configuration baselines to restore a known-good state |
| Compensating | Login block and management ACL standing in for MFA until a central AAA server exists |

### 8.2 SOC - detection use cases

> [!TIP]
> **What are a SOC and a SIEM?**
>
> A SOC (security operations centre) is the team that watches for attacks and responds to them. A SIEM is their main tool: it collects logs from everywhere, looks for patterns and raises alerts. If logs are puzzle pieces, the SIEM is the table where the SOC lays them out to see the whole picture.

Every use case below relies on logs this build already produces (or will produce after Phase 5). IOS puts the severity in the message name: `SEC_LOGIN-1` is level 1 (alert), `IPS-4` is level 4 (warning) and `SEC_LOGIN-5` is level 5 (notice). A lower number means more urgent, so `logging trap informational` sends levels 0-6.

| Use case | Log source and event | Detection logic | First triage steps |
|---|---|---|---|
| Brute force against a network device | `SEC_LOGIN-5-LOGIN_FAILED`, `SEC_LOGIN-1-QUIET_MODE_ON` | 3+ failures from one source in 30 s, or any `QUIET_MODE_ON` | Who owns the source host? Any success afterwards? Same source hitting other devices? |
| Brute force followed by success | `LOGIN_FAILED` then `LOGIN_SUCCESS` (after Pack B) | Success from a source with 2+ failures in the previous 10 minutes | Treat as a likely compromise: confirm with the admin, review config changes, reset credentials |
| Unauthorised management attempt | `SEC-6-IPACCESSLOGS` on `MGMT-ONLY` | Any hit | Scanner, misconfiguration or attacker? |
| ICMP reconnaissance or flood at the branch edge | `IPS-4-SIGNATURE` Sig:2004 | 10+ alerts from one source in 60 s | Who owns the source? Other signatures from it? Upstream block needed? |
| Rogue device on the staff LAN | `PORT_SECURITY-2-PSECURE_VIOLATION` | Any hit | Physical check of the port: who plugged in what? |
| Routing or tunnel instability | `OSPF-5-ADJCHG`, crypto session events | Adjacency or tunnel down for 5+ minutes in business hours | Availability incident: peer reachability, config drift |
| Log source goes quiet | Any device | No messages from a device for 15+ minutes | Device down - or someone silenced it (ATT&CK T1070) |

> [!WARNING]
> **Low and slow beats a threshold**
>
> The login block only trips at 3 failures in 30 seconds. An attacker who guesses twice, waits 31 seconds and repeats never trips it - that's more than 5,000 guesses a day. The router slows down the fast attacker; the SIEM, which looks at longer time windows, catches the slow one.

**Illustrative** - this is the pattern the second use case alerts on once Packs B and D are in place (it's an example, not a capture from my build):

```text
Nov  1 14:02:05.118: %SEC_LOGIN-5-LOGIN_FAILED: Login failed [user: admin] [Source: 192.168.30.3] [localport: 22] [Reason: Login Authentication Failed] at 14:02:05 UTC Sun Nov 1 2026
Nov  1 14:02:09.402: %SEC_LOGIN-5-LOGIN_FAILED: Login failed [user: admin] [Source: 192.168.30.3] [localport: 22] [Reason: Login Authentication Failed] at 14:02:09 UTC Sun Nov 1 2026
Nov  1 14:02:40.977: %SEC_LOGIN-5-LOGIN_SUCCESS: Login Success [user: admin] [Source: 192.168.30.3] [localport: 22] at 14:02:40 UTC Sun Nov 1 2026
```

### 8.3 DFIR - evidence on network devices

> [!TIP]
> **What is DFIR?**
>
> DFIR stands for digital forensics and incident response: working out what happened during an attack (forensics) and dealing with it (incident response). A big part of it is collecting evidence without accidentally destroying it.

**Order of volatility** (from RFC 3227) means collecting the evidence that disappears fastest first - like photographing footprints in the snow before they melt. On a Cisco router, work from the top of this table down, and never reboot a suspect device first - a reboot wipes everything in RAM.

| Most to least volatile | Where it lives | Capture with |
|---|---|---|
| Sessions and state: logged-in users, ARP, crypto SAs, ZPF sessions, NAT | RAM | `show users`, `show arp`, `show crypto ipsec sa`, `show policy-map type inspect zone-pair sessions`, ASA `show conn` and `show xlate` |
| Log buffer | RAM - lost on reload | `show logging` |
| Running configuration | RAM | `show running-config` |
| Startup configuration and IOS image | NVRAM and flash | `show startup-config`, `dir flash:` |


> [!TIP]
> **Corroboration beats a single artefact**
>
> Test 3 didn't rely on one counter. A ping result on PC-C, the SA counters on two routers, matching SPIs and a TTL change all had to agree. Forensics works the same way: one artefact is a lead, but several independent artefacts that agree are evidence - like a detective wanting more than one witness.

### 8.4 MITRE ATT&CK coverage

Here's how the attacks I simulated (and a few related ones) map to ATT&CK, and what in this build prevents or detects them:

| Technique | Where it applies | Prevent | Detect |
|---|---|---|---|
| [T1110.001 Password Guessing](https://attack.mitre.org/techniques/T1110/001/) | SSH to the routers | Login block, strong secrets, management ACL | `SEC_LOGIN` failures, quiet mode, success after failures |
| [T1078 Valid Accounts](https://attack.mitre.org/techniques/T1078/) | Stolen admin credentials | Named accounts, management ACL | `LOGIN_SUCCESS` from an unusual source or time |
| [T1040 Network Sniffing](https://attack.mitre.org/techniques/T1040/) | ISP path, management sessions | IPsec, SSH v2 | Prevented rather than detected |
| [T1557 Adversary-in-the-Middle](https://attack.mitre.org/techniques/T1557/) | Inter-site traffic | IPsec peer authentication and HMAC integrity | IPsec errors and counters |
| [T1595.001 Scanning IP Blocks](https://attack.mitre.org/techniques/T1595/001/) | Branch WAN edge | IPS signature 2004, ZPF default deny | IPS alerts |
| [T1498.001 Direct Network Flood](https://attack.mitre.org/techniques/T1498/001/) | Branch WAN edge | Partial (IPS); ISP-level protection on the roadmap | IPS alert volume |

### 8.5 Beyond the course

Packet Tracer was the course tool, so it stays my main tool here. If I rebuilt this outside the course, these tools would add the most:

| Tool | What it would add |
|---|---|
| Wireshark | See ESP versus cleartext on the wire, and prove SSH hides credentials |
| GNS3, Cisco CML or EVE-NG | Real IOS images with strict behaviour - the PFS mismatch would have failed |
| Wazuh, Splunk or Elastic | Real SIEM correlation and alerting on the syslog feed |
| Nmap | Proper scan tests of the ZPF and ASA (filtered versus closed ports) |
| Hydra | Scripted password guessing to stress-test the login block (lab only) |
| Snort or Suricata | Modern open-source IPS with community rule sets |

---

## 9. Summary

- **What I built it for:** to secure a small two-office network with CCNA-level skills, then attack it myself to prove each protection works.
- **What I was trying to detect:** password guessing on network devices, ping sweeps and floods at the branch edge, and unencrypted traffic between the offices.
- **What happened:** 3 wrong SSH passwords in 13 seconds locked R1 for 300 seconds, the IPS dropped 20 out of 20 pings, and branch-to-HQ traffic travelled through the IPsec tunnel.
- **What the logs showed:** `SEC_LOGIN` failures then quiet mode on R1, `IPS-4-SIGNATURE Sig:2004` alerts on R3, and matching encrypt/decrypt counters and SPIs on both VPN routers.
- **Biggest challenge:** SSH to the ASA failed because R1 wasn't advertising the ASA's subnet in OSPF - not because of the firewall.
- **What I'd improve:** my review of this build, and the fixes, are in [Part 2](CCNA_Capstone_Redgum_Part2_Review_and_Improvements.md).
- **What I'd recommend:** treat network devices as privileged assets, encrypt links between sites, block by default at every edge, and test every control by trying to break it.

---

## 10. Skills demonstrated

If you're building something similar, these are the skills this project gave me practice in:

| Area | Demonstrated |
|---|---|
| CCNA | IPv4 addressing (/24, /29, /30), OSPFv2 with passive interfaces, 802.1Q trunks and native VLAN, SVIs and default gateways, standard/extended/named ACLs and wildcard masks, NAT/PAT, DHCP, SSH, NTP, syslog, port security, BPDU guard, layered troubleshooting |
| Network security (CCNA Security course content) | Zone-Based Policy Firewall, IOS IPS, IKE/IPsec site-to-site VPN, ASA security levels, NAT and inspection policy, AAA, login enhancements |
| Security+ | CIA, AAA, control types including compensating controls, cryptography, hardening, security zones, fail-open vs fail-closed, risk and compliance |
| SOC | Reading device logs, writing detection use cases, alert triage and tuning, spotting low-and-slow evasion |
| DFIR | Alexiou Principle, evidence corroboration, order of volatility, time synchronisation, log preservation, configuration baselines |

---

## Appendix - Final configurations

Here's each device's full configuration as I built it, in case you want to rebuild the lab from scratch. The one-time steps where the device asks you questions (the licence and reload, and the IPS folder and signatures) are in sections 5.4 and 5.5. Click a device name to open its config.

<details>
<summary>R1 - HQ edge router</summary>

```cisco
hostname R1
ip domain-name koko.com
security passwords min-length 10
enable secret ciscoenapa55
username admin privilege 15 secret ciscoenapa55
!
aaa new-model
aaa authentication login default local enable
!
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
login block-for 300 attempts 3 within 30
login on-failure log
!
access-list 101 permit ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
!
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 5
 lifetime 3600
crypto isakmp key ciscovpnpa55 address 23.23.23.1
crypto ipsec transform-set VPN-SET esp-aes 256 esp-sha-hmac
crypto map CMAP 10 ipsec-isakmp
 set peer 23.23.23.1
 set pfs group5
 set transform-set VPN-SET
 match address 101
!
interface GigabitEthernet0/0
 ip address 209.165.200.233 255.255.255.248
 no shutdown
interface Serial0/0/0
 ip address 12.12.12.1 255.255.255.252
 crypto map CMAP
 no shutdown
interface Loopback1
 ip address 192.168.20.1 255.255.255.0
!
router ospf 1
 passive-interface GigabitEthernet0/0
 network 12.12.12.0 0.0.0.3 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 209.165.200.232 0.0.0.7 area 0
!
line console 0
 exec-timeout 15 0
line vty 0 4
 exec-timeout 5 0
 transport input ssh
```

</details>

<details>
<summary>R2 - ISP router (simulated Internet)</summary>

```cisco
hostname R2
interface Serial0/0/0
 ip address 12.12.12.2 255.255.255.252
 no shutdown
interface Serial0/0/1
 ip address 23.23.23.2 255.255.255.252
 no shutdown
router ospf 1
 network 12.12.12.0 0.0.0.3 area 0
 network 23.23.23.0 0.0.0.3 area 0
```

In the lab I also applied the 5.3 baseline to R2 for practice. In the scenario the ISP owns it.

</details>

<details>
<summary>R3 - branch edge router</summary>

```cisco
hostname R3
ip domain-name koko.com
security passwords min-length 10
enable secret ciscoenapa55
username admin privilege 15 secret ciscoenapa55
!
aaa new-model
aaa authentication login default local enable
!
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
login block-for 300 attempts 3 within 30
login on-failure log
!
access-list 101 permit ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
access-list 110 permit ip 192.168.30.0 0.0.0.255 any
access-list 110 deny ip any any
!
zone security IN-ZONE
zone security OUT-ZONE
class-map type inspect match-all INTERNAL-CLASS-MAP
 match access-group 110
policy-map type inspect IN-2-OUT-PMAP
 class type inspect INTERNAL-CLASS-MAP
  inspect
zone-pair security IN-2-OUT-PAIR source IN-ZONE destination OUT-ZONE
 service-policy type inspect IN-2-OUT-PMAP
!
! Signature category and signature 2004 settings: see 5.5 (interactive)
ip ips config location flash:ipsdir
ip ips name IPS-RULE
!
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 5
 lifetime 3600
crypto isakmp key ciscovpnpa55 address 12.12.12.1
crypto ipsec transform-set VPN-SET esp-aes 256 esp-sha-hmac
crypto map CMAP 10 ipsec-isakmp
 set peer 12.12.12.1
 set transform-set VPN-SET
 match address 101
!
interface GigabitEthernet0/1
 ip address 192.168.30.1 255.255.255.0
 zone-member security IN-ZONE
 no shutdown
interface Serial0/0/1
 ip address 23.23.23.1 255.255.255.252
 zone-member security OUT-ZONE
 ip ips IPS-RULE in
 crypto map CMAP
 no shutdown
!
router ospf 1
 passive-interface GigabitEthernet0/1
 network 23.23.23.0 0.0.0.3 area 0
 network 192.168.30.0 0.0.0.255 area 0
!
line console 0
 exec-timeout 15 0
line vty 0 4
 exec-timeout 5 0
 transport input ssh
```

</details>

<details>
<summary>S1 - HQ access switch</summary>

```cisco
hostname S1
interface FastEthernet0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport nonegotiate
interface Vlan1
 ip address 192.168.10.11 255.255.255.0
 no shutdown
ip default-gateway 192.168.10.1
```

</details>

<details>
<summary>S2 - HQ access switch (ASA uplink)</summary>

```cisco
hostname S2
interface FastEthernet0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport nonegotiate
interface Vlan1
 ip address 192.168.10.12 255.255.255.0
 no shutdown
ip default-gateway 192.168.10.1
```

</details>

<details>
<summary>S3 - branch switch</summary>

```cisco
hostname S3
interface Vlan1
 ip address 192.168.30.11 255.255.255.0
 no shutdown
ip default-gateway 192.168.30.1
```

</details>

<details>
<summary>CCNAS-ASA - HQ firewall</summary>

```cisco
interface Vlan1
 nameif INSIDE
 security-level 100
 ip address 192.168.10.1 255.255.255.0
interface Vlan2
 nameif OUTSIDE
 security-level 0
 no ip address dhcp
 ip address 209.165.200.234 255.255.255.248
!
hostname CCNAS-ASA
domain-name koko.com
enable password ciscoenapa55
username admin password adminpa55
aaa authentication ssh console LOCAL
ssh 192.168.30.3 255.255.255.255 OUTSIDE
ssh timeout 10
!
dhcpd address 192.168.10.5-192.168.10.30 INSIDE
dhcpd enable INSIDE
!
route OUTSIDE 0.0.0.0 0.0.0.0 209.165.200.233
!
object network INSIDE-NET
 subnet 192.168.10.0 255.255.255.0
 nat (INSIDE,OUTSIDE) dynamic interface
!
class-map inspection_default
 match default-inspection-traffic
policy-map global-policy
 class inspection_default
  inspect icmp
service-policy global-policy global
```

No `crypto key generate rsa` here: Packet Tracer's ASA created its own key pair (see 5.7).

</details>

---

## References

- OAIC - [Part 4: Notifiable Data Breach (NDB) Scheme](https://www.oaic.gov.au/privacy/privacy-guidance-for-organisations-and-government-agencies/preventing-preparing-for-and-responding-to-data-breaches/data-breach-preparation-and-response/part-4-notifiable-data-breach-ndb-scheme) - coverage of TFN recipients
- IETF - [RFC 8247: Algorithm Implementation Requirements and Usage Guidance for IKEv2](https://www.rfc-editor.org/rfc/rfc8247.html) - DH group and integrity algorithm status
- IETF - [RFC 3227: Guidelines for Evidence Collection and Archiving](https://www.rfc-editor.org/rfc/rfc3227) - order of volatility
- Cisco Community - [How to configure PFS with IPsec VPN](https://community.cisco.com/t5/security-documents/how-to-configure-pfs-with-ipsec-vpn/ta-p/3130878) - a peer with PFS configured requires it on incoming requests
- Wikipedia - [.internal](https://en.wikipedia.org/wiki/.internal) - ICANN reserved the TLD for private use on 29 July 2024
- MITRE - [ATT&CK Enterprise matrix](https://attack.mitre.org/)
