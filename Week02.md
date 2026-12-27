# Week 2: How the internet works, from my laptop to Google

**Memory chain for the week:**
**DHCP** gives me an address → **hosts file and cache** don't know google.com → **subnet mask** says the DNS server is local → **ARP** finds its MAC → **DNS** turns the name into an IP → **subnet mask** says "Google isn't local, use the gateway" → **TCP** opens the connection → **packets** carry the data → **NAT** swaps my private IP → **routers** hop it across → the reply comes back

Don't worry if that line makes no sense yet. Each part is explained below, and the big story near the bottom shows all of it happening in order, with my own numbers.

---

## 1. The basics

| Word | Plain meaning | Picture it as |
|---|---|---|
| Network | Devices joined so they can share data | Houses joined by roads |
| Bit / Byte | A bit is 0 or 1. A byte is 8 bits | |
| Bandwidth | How much data can flow at once | How wide the pipe is |
| Latency | How long data takes to arrive, in ms (milliseconds: 1000 ms = 1 second). Ping shows the **round trip**: there and back | How long the pipe is |
| Protocol | A set of rules for how devices talk (TCP, UDP, HTTP, DNS, DHCP, ARP) | The language both sides agree to speak |
| Packet | A small piece of data. Big things are cut into packets and rebuilt at the other end | One page of a letter sent in separate envelopes |

---

## 2. Addresses: who is who

| | IP address | MAC address |
|---|---|---|
| What it is | An address the network gives you | The ID built into the network card (the Wi-Fi part inside the laptop) |
| Used for | Finding a device across networks | Delivering on the **local** network only |
| Changes? | Yes, new network = new IP | Usually no, but phones and Windows can use a random one per Wi-Fi |
| Mine | `10.33.128.30` | `4C-EB-BD-13-28-EF` |
| Picture it as | The house address on a letter | The name of the person inside the house |

**Why each IPv4 number stops at 255:** each of the four numbers is 8 bits. In binary, each position is worth double the one to its right: 1, 2, 4, 8, 16, 32, 64, 128. The biggest 8-bit number is all ones, `11111111` = 128+64+32+16+8+4+2+1 = **255**. So `192.168.1.256` is impossible.

- **IPv4:** 32 bits, four numbers from 0 to 255, like `192.168.1.100`.
- **IPv6:** 128 bits, written in hex (numbers that use 0-9 and A-F, see "Hex by hand" near the bottom), like `2a00:1450:4003:804::200e`. Far more addresses.

**Private vs public**

| Private ranges (inside a home or hotspot) | Public |
|---|---|
| `10.0.0.0` to `10.255.255.255` | Given by the ISP |
| `172.16.0.0` to `172.31.255.255` | Identifies my whole network on the internet |
| `192.168.0.0` to `192.168.255.255` | |

ISP = Internet Service Provider, the company that gives you internet (for me, my mobile network).

**NAT:** my router swaps my private IP for its one public IP when I go online, and keeps a list of who asked for what, so replies come back to the right device. That's how many devices share one public IP.

**Scenario: NAT on my hotspot** (`41.0.0.5` is a made-up public IP, just for the example)
1. My laptop `10.33.128.30` asks Google for a page.
2. My phone crosses out `10.33.128.30` and writes its own public IP, `41.0.0.5`, then writes in its list: "this one belongs to .30".
3. Google only ever sees `41.0.0.5`, so it replies to `41.0.0.5`.
4. My phone checks its list, sees "belongs to .30", and hands the reply to my laptop.

---

## 3. Subnet mask: "is it on my network or not?"

The mask splits an IP into two parts: the **network** part (which street) and the **host** part (which house).

**Worked example with my numbers:** IP `10.33.128.30`, mask `255.255.255.0` (also written `/24`, which means the first 24 bits, the first three numbers, are the network part)
1. `255` means "this number must match", `0` means "this number can be anything".
2. So the network is `10.33.128.x`, and my laptop is house number `30`.
3. My phone `10.33.128.86` starts with `10.33.128` → **same network**, talk to it directly.
4. Google `142.251.140.238` doesn't → **different network**, send it to the gateway.

| Address type | Meaning | On my hotspot |
|---|---|---|
| Network address | The name of the network itself | `10.33.128.0` |
| Host address | One device | `10.33.128.30` (me) |
| Broadcast | Goes to every device on the network | `10.33.128.255` |
| Default gateway | The way out to other networks | `10.33.128.86` (my phone) |

**Counting hosts in a /24:** 32 bits − 24 = 8 bits left for hosts. 2⁸ = 2×2×2×2×2×2×2×2 = 256 addresses, minus the network address and the broadcast = **254 usable** (`.1` to `.254`).

**Why split networks?** Speed, safety (for example, a café keeps staff computers away from customer Wi-Fi), and easier control.

---

## 4. ARP: from IP to MAC

Wi-Fi and cables deliver by **MAC**, but I usually only know the **IP**. ARP fills that gap.

**Scenario:**
1. My laptop wants to send to `10.33.128.86`, but doesn't know its MAC.
2. It shouts to everyone on the network (broadcast): "Who has 10.33.128.86?"
3. My phone answers: "That's me, my MAC is `62-03-03-55-b0-00`."
4. My laptop saves the answer in its **ARP cache** (`arp -a` shows it), so it doesn't have to shout again.

- ARP only works on the **local** network. For anything outside, the laptop only ever needs the **gateway's** MAC.
- **Weak spot:** ARP believes any answer. An attacker can answer "I'm 10.33.128.86" with their own MAC (**ARP spoofing**), and my traffic goes through them first.

---

## 5. DHCP: getting an address automatically

My phone hotspot is the DHCP server here. Remember **DORA**:

1. **D**iscover: my laptop shouts "Any DHCP server out there?"
2. **O**ffer: my phone says "You can have 10.33.128.30."
3. **R**equest: my laptop says "I'll take it."
4. **A**CK (short for acknowledge): my phone says "Confirmed. Your gateway and DNS are 10.33.128.86."

- **Dynamic IP:** handed out by DHCP for a set time (a **lease**). Mine lasted about 4.5 hours. It can change next time.
- **Static IP:** typed in by hand. Good for servers and printers that must stay at one address.

---

## 6. DNS: from name to IP

DNS is the internet's phone book: `google.com` → `142.251.140.238`.

**Scenario: who gets asked, in order**
1. **Hosts file** on my laptop (checked first, before any DNS).
2. My laptop's **DNS cache**: "Did I look this up recently?"
3. The **recursive server** (my phone passes the question to my carrier's one; carrier = my mobile network). It does the searching for me.
4. It asks a **root server**: "Who handles .com?"
5. It asks the **.com TLD server** (TLD = the last part of a name, like `.com`): "Who handles google.com?"
6. It asks Google's **authoritative server**: "What's the IP?" → gets the real answer.
7. The answer comes back to me and is **cached** (saved for later) for its TTL, which is how many seconds to keep it.

| Server | Its one line |
|---|---|
| Recursive | "I'll find it for you" |
| Root | "Ask the .com people" |
| TLD | "Ask google.com's own server" |
| Authoritative | "Here's the real answer" |

**Reading a name right to left:** `admin.tryhackme.com`
- `.com` = top-level domain (TLD). Can be general like `.com`, `.org` or a country like `.gh`, `.uk`.
- `tryhackme` = the name you buy.
- `admin` = a subdomain the owner makes for free.
- Rules: up to 63 characters per part, 253 in total, only `a-z`, `0-9` and `-`, and no `-` at the start or end.

**Record types**

| Record | Answers | Example from my labs |
|---|---|---|
| A | Name → IPv4 | `google.com` → `142.251.140.238` |
| AAAA | Name → IPv6 | `google.com` → `2a00:1450:4003:804::200e` |
| CNAME | Name → another name (an alias) | `login.live.com` went through 4 of these |
| MX | Which server takes this domain's email. Lowest number is tried first | `gmail.com` → `gmail-smtp-in.l.google.com` |
| NS | Which servers are in charge of the domain | |
| TXT | Free text, used for checks and email security | |
| PTR | IP → name (backwards lookup) | My phone had none, so nslookup showed `UnKnown` |

- **DNS TTL** = how many **seconds** an answer is kept in cache. (Different from packet TTL below.)
- **"Non-authoritative answer"** = it came from a cache or a middleman, not from the domain's own server. It's still a correct answer.
- **DNS spoofing** = tricking DNS (or the hosts file) so a real name points to an attacker's IP.

---

## 7. Packets, routers and TTL

- A **packet** = a **header** (from, to, TTL, which piece it is) + a **payload** (the actual data).
- Why packets? If one piece is lost, only that piece is resent, and many people can share the same cables.
- A **router** reads the "to" address and passes the packet one step closer. Each step is a **hop**. Hop 1 is my own gateway.

**Scenario: why packets can't loop forever**
1. My laptop sends a packet with **TTL 128** (Windows starts at 128, Linux and Android at 64).
2. Router 1 takes 1 off → 127. Router 2 → 126. And so on.
3. If it ever reaches **0**, the router throws the packet away and sends back a "time exceeded" message.
4. So a packet stuck going round in circles dies instead of clogging the internet.

**How tracert uses this:** it sends a packet with TTL 1 (dies at router 1, which replies), then TTL 2 (dies at router 2), then 3... Every router that replies shows up as one line. That's the path.

---

## 8. TCP vs UDP

| | TCP | UDP |
|---|---|---|
| Promise | Everything arrives, in order. Lost pieces are resent | No promise |
| Starts with | A handshake (SYN → SYN-ACK → ACK) | Nothing, just sends |
| Speed | Slower | Faster |
| Used for | Websites, email, downloads, payments, Netflix-style video | Live calls, online games, DNS questions |
| Picture it as | A registered parcel with a signature | Shouting across the road |

**The TCP handshake, in plain words:**
1. **SYN:** my laptop: "Can we talk?"
2. **SYN-ACK:** the server: "Yes. Can you hear me?"
3. **ACK:** my laptop: "Yes." Now the data can flow.

**Rule:** every byte must arrive → TCP. Speed matters more than a missing bit → UDP.

---

## 9. Network health and attacks

- **ping** sends an ICMP "echo request" and waits for an "echo reply". (ICMP = the internet's little message system for tests and error notes.) It shows if a device answers, and how long the round trip took.
- **Packet loss** = packets that never come back. 3 lost out of 20 = 3 ÷ 20 = **15%**.
- **Good network:** 0% loss, and the fastest and slowest replies are close together.
- **Weak network:** some loss and big swings (like 60 ms one moment, 900 ms the next).
- **DDoS:** many machines flood one server so real users can't get in. It attacks **Availability**.

---

## 10. Windows commands

| Command | What it shows |
|---|---|
| `ipconfig` | My IP, mask and gateway |
| `ipconfig /all` | Adds MAC, DHCP server, lease times and DNS |
| `ipconfig /displaydns` | The DNS cache |
| `ipconfig /flushdns` | Empties the DNS cache |
| `ping 8.8.8.8` | Does it answer, and how fast? |
| `ping -n 20 8.8.8.8` | Same, but 20 times, to measure loss |
| `tracert -d 8.8.8.8` | The path, hop by hop (`-d` = show numbers, skip name lookups) |
| `nslookup google.com` | DNS lookup |
| `nslookup -type=MX gmail.com` | Look up one record type |
| `arp -a` | The ARP cache |
| `Get-Content C:\Windows\System32\drivers\etc\hosts` | Shows the hosts file (PowerShell, read only) |

`8.8.8.8` is Google's public DNS server. It's used for tests because it's always up.

---

# The big story: I open google.com on my laptop

My laptop is on my phone's hotspot.

| Who | Address | Job |
|---|---|---|
| My laptop | `10.33.128.30`, MAC `4C-EB-BD-13-28-EF` | Asks for the page |
| My phone | `10.33.128.86`, MAC `62-03-03-55-b0-00` | DHCP server, gateway, DNS forwarder, NAT |
| My carrier's DNS server | not visible to me | Recursive DNS |
| Routers | many | Pass packets along |
| Google's server | `142.251.140.238` | Has the page |

**The key idea:** my laptop wants a page, but it only knows a **name**, `google.com`. Computers can only send to **IP addresses**, and on Wi-Fi they can only deliver to **MAC addresses**. Every step happens because the step before it left a question that still needs an answer.

**The whole story in one table.** Read it row by row. The last column of each row is the reason the next row happens.

| # | Step | Why it starts | What happens (my numbers) | Leads to |
|---|---|---|---|---|
| 1 | **DHCP** | I just joined the hotspot and have no IP | Laptop: "Any DHCP server?" → Phone: "Take `10.33.128.30`. Your gateway and DNS server are both `.86`" | I have an address. I type `google.com` |
| 2 | **Hosts file and cache** | I typed a name, but I need an IP to send anything | Windows checks the hosts file, then the DNS cache. Neither has google.com. Nothing has left my laptop yet | I must ask the DNS server, `.86` |
| 3 | **Subnet mask** | Before sending to `.86`: deliver it myself, or give it to the gateway? | `10.33.128.86` starts with `10.33.128`, same as me → same network, deliver it myself | I need `.86`'s MAC, because Wi-Fi delivers by MAC |
| 4 | **ARP** | My DNS question is ready, but I don't know `.86`'s MAC | Laptop to everyone: "Who has `.86`?" → Phone: "Me, `62-03-03-55-b0-00`". Saved in ARP cache | The waiting DNS question can now be sent |
| 5 | **DNS** | I can finally deliver my question | Laptop → phone → carrier's recursive server → root → .com TLD → Google's server. Answer: `142.251.140.238`. Saved in cache | I know Google's IP |
| 6 | **Subnet mask** | How do I reach `142.251.140.238`? | It doesn't start with `10.33.128` → not my network → send to the gateway `.86`. I know its MAC from row 4, so no new ARP | Everything for Google goes to my phone |
| 7 | **TCP handshake** | A web page must arrive complete | "Can we talk?" (SYN) → "Yes, can you hear me?" (SYN-ACK) → "Yes" (ACK). These travel the same road as rows 8 to 10 | Connection open. Send the request |
| 8 | **Packets** | The request is ready to travel | Cut into packets: from `.30`, to `142.251.140.238`, TTL 128. Each delivered to my phone's MAC | The packets are at my phone |
| 9 | **NAT** | `.30` is private, so the internet can't reply to it | Phone swaps `.30` for its public IP and notes "this belongs to `.30`" | The packets can go out on the internet |
| 10 | **Routers** | Google is many networks away | Each router passes it one step closer and takes 1 off the TTL. About 14 hops | Google gets my request |
| 11 | **Reply** | Google sends the page | Sent to my phone's public IP → routers → phone's NAT list says "`.30`" → my laptop → TCP puts the packets in order | The page appears |

> **ARP doesn't talk to DNS.** ARP only finds a MAC. It runs (row 4) because my laptop wanted to send its DNS question to the phone and needed the phone's MAC to do it. The hosts file check (row 2) happened even earlier, inside my laptop, before anything was sent.

---

**The whole thing in one line:**
no address → **DHCP** → typed a name → **hosts file and cache** (nothing) → must ask `.86` → **mask** (same network) → **ARP** (get its MAC) → **DNS** (get Google's IP) → **mask** (not my network, use the gateway) → **TCP** (open the connection) → **packets** → **NAT** → **routers** → page comes back the same way

**Where an attacker could get in:**
- **Hosts file trick** at row 2: malware adds a line, so I'm sent to a fake IP before DNS is even asked.
- **ARP spoofing** at row 4: the attacker answers "I'm `.86`" with their MAC, so my DNS question and everything after it goes through them first.
- **DNS spoofing** at row 5: a fake answer gives me the attacker's IP instead of Google's.
- **DDoS** at rows 10 to 11: Google's server is flooded, so my packets can't get through.

---

# My lab results

All on my phone's hotspot. The hotspot can give a different range each time it's turned on, so the numbers differ between days.

## nslookup

| Lookup | Result |
|---|---|
| `google.com` IPv4 (A) | `142.251.140.238` |
| `google.com` IPv6 (AAAA) | `2a00:1450:4003:804::200e` |
| `gmail.com` mail server (MX) | `gmail-smtp-in.l.google.com` |
| DNS server shown | `UnKnown`, because my phone has no PTR record. The answer was non-authoritative because my phone passed the question on |

## DNS cache (`ipconfig /displaydns`)

- It held names I never typed (Windows Update, Google certificate checks), because background apps do lookups too.
- `login.live.com` went through **4 CNAMEs** before the A record. Big companies do this to steer traffic.
- A site I opened in the browser wasn't there, because the browser keeps its own cache. After `ping tryhackme.com` it showed up as type 1 (an A record).
- The TTL counted down each time I looked. `ipconfig /flushdns` emptied it.

## Hosts file

- Lines not starting with `#`: not recorded.
- **Why malware would add `6.6.6.6 mtn.com.gh`:**
  1. I type `mtn.com.gh`.
  2. My laptop checks the hosts file **before** DNS and finds `6.6.6.6`.
  3. It goes straight to the attacker's server, which shows a fake MTN page.
  4. I type my login, and the attacker has it.
  Malware also uses this trick to block antivirus update sites.

## tracert to 8.8.8.8

- **14 hops** in total. Hops 2 and 7 showed `* * *` (those routers don't reply to tracert), but the trace still finished.
- Hops 1 to 6 were private `10.x.x.x` addresses (my phone first, then my carrier's own network). Public addresses started around hop 8.

## Near vs far

| Destination | Hops | Last hop time |
|---|---|---|
| `8.8.8.8` (Google DNS) | 14 | about 55 ms |
| `wikipedia.org` | 20 | about 270 to 305 ms |

Wikipedia is further away. **Time is the better proof**, because it shows the real delay, while hop count only shows how many routers were crossed. Google probably has servers closer to Ghana.

## Packet loss (`ping -n 20 8.8.8.8`)

| Sent | Lost | Loss | Min | Max | Average |
|---|---|---|---|---|---|
| 20 | 0 | 0% | 46 ms | 77 ms | 57 ms |

Stable network. The replies came back with TTL 115. If they started at 128, that's 128 − 115 = about **13 routers** on the way back (my guess, since I can't see the starting TTL).

## `ipconfig /all` (Wi-Fi adapter)

| Setting | Value | Whose |
|---|---|---|
| Physical Address (MAC) | `4C-EB-BD-13-28-EF` | My laptop |
| IPv4 Address | `10.33.128.30` | My laptop |
| Subnet Mask | `255.255.255.0` | Network is `10.33.128.x` |
| DHCP Enabled | Yes | |
| DHCP Server | `10.33.128.86` | My phone |
| Lease Obtained | Sun 15 Nov 2026, 12:33:58 PM | |
| Lease Expires | Sun 15 Nov 2026, 5:00:55 PM | |
| Default Gateway | `10.33.128.86` | My phone |
| DNS Servers | `10.33.128.86` | My phone (passes questions on) |

**Trick to read it:** lines about **me** (IP, MAC, mask, lease) are the laptop. Lines about **who gave me this or where I send things** (gateway, DHCP server, DNS) are the phone.

Earlier session: IP `10.187.149.32`, gateway `10.187.149.25`. Different day, different range.

## `arp -a`

On interface `10.33.128.30` (my Wi-Fi card):
- `10.33.128.86` → `62-03-03-55-b0-00` (dynamic) = my phone. **1** dynamic entry.
- The static rows aren't devices: `10.33.128.255` and `255.255.255.255` are broadcast, `224.0.0.x` are multicast.
- Broadcast = sent to every device on the network. Multicast = sent only to a group of devices that asked for it.
- The `192.168.56.1` block is a virtual adapter, a pretend network card made by software (most likely VirtualBox, which uses this range). Ignored.

## Hex by hand

Each hex digit = 4 bits. A=10, B=11, C=12, D=13, E=14, F=15.
To turn 2 hex digits into a number: **first digit × 16 + second digit**.

| Hex | Binary | Decimal |
|---|---|---|
| `3C` | `0011 1100` | 3×16 + 12 = **60** |
| `FF` | `1111 1111` | 15×16 + 15 = **255** |
| `0A` | `0000 1010` | 0×16 + 10 = **10** |
| `4C` (first part of my MAC) | `0100 1100` | 4×16 + 12 = **76** |

## My network map

- **Network:** my phone's hotspot.
- **Router:** my phone, `10.33.128.86`. It's also the DHCP server and passes on DNS.
- **Devices:** my laptop `10.33.128.30`, plus anything else connected.
- **Shape:** **star.** Every device connects to one middle point (the phone), which connects out to the carrier and the internet.

---

# Quick revision

1. **IP vs MAC:** IP finds a device across networks. MAC delivers it on the local network.
2. **ARP:** IP → MAC, local only. Believes any answer, so it can be spoofed.
3. **DHCP:** gives out addresses. **DORA**.
4. **DNS:** name → IP. Hosts file → cache → recursive → root → TLD → authoritative.
5. **Subnet mask:** "same network? deliver direct. Different? send to the gateway."
6. **NAT:** many private devices share one public IP.
7. **TTL:** packet TTL = hops left. DNS TTL = seconds kept in cache.
8. **TCP** = reliable, with a handshake. **UDP** = fast, no promise.
9. **ping** = does it answer and how fast. **tracert** = which road it takes.
