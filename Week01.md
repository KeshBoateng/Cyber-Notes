# Week 1: What security is, and how a computer starts

**Memory chain for the week:**
think like an attacker → red vs blue → my laptop's startup settings → CIA → client and server → URL → cookie → single point of failure

---

## Day 1: Offensive security

**Offensive security** = playing the attacker, **with permission**, to find weak spots before a real attacker does.

A very common weak spot: **hidden pages** left open (like `/admin` or `/backup`). No link points to them, but they are still there.

**Scenario: finding a hidden page**
1. A website only shows its home page.
2. I run `dirb http://target-site` (only on a site I'm allowed to test).
3. dirb tries a long list of common page names, one after another: `/admin`, `/login`, `/backup`...
4. Every time you ask a website for a page, it answers with a number: **200** = "here it is", **404** = "no such page". When the site answers **200** for `/admin`, that page exists, even though nothing links to it.
5. The fix for the owner: delete the page, or put it behind a login.

| Tool | What it is |
|---|---|
| `dirb` | Finds hidden pages, typed in the terminal (the text window where you type commands) |
| DirBuster | Same idea, but a program with windows and buttons |
| gobuster | A faster terminal version |

---

## Day 2: Red team vs Blue team

| | Red team | Blue team |
|---|---|---|
| Job | Attacks (with legal permission) to find weak spots | Defends: watches systems, spots attacks, responds |
| Picture it as | The burglar the owner hired to test the locks | The security guard in the CCTV room |

**Scenario: one test, both teams**
1. Red team sends staff a fake login email.
2. One person types their password into the fake page.
3. Red team logs in with it at 2 AM.
4. Blue team sees a login at a strange hour from a strange place.
5. Blue team locks the account and works out what happened (**incident response**).
6. Both teams write it up, so the company trains staff and turns on extra login checks.

---

## Day 3: Jobs I looked at

- **Penetration tester:** paid to break in legally, then report how they did it and how to fix it.
- **AppSec (application security):** makes sure apps and websites are built without holes, for example checking a login page before it goes live.

---

## Day 4: My laptop's startup settings

| Setting | My laptop |
|---|---|
| BIOS mode | UEFI |
| Secure Boot | Off |
| BIOS version | AMI F.42 (2019) |

First, two words:
- **UEFI** (older name: BIOS) = the built-in software on the motherboard that runs the moment you press power, before Windows.
- **Bootloader** = the small program that starts Windows. (The full startup order is in Day 5.)

**Secure Boot = a bouncer at the door during startup.**
It checks the ID card of the very first programs that run: the bootloader and early drivers. That ID card is a **digital signature**, a stamp that only the real maker (like Microsoft) can create, and it breaks if anyone changes the program. A program with no valid stamp, or one that was changed, is not let in.

- Mine is **Off**, so a tampered bootloader (a "bootkit") could run before Windows and the antivirus even wake up.
- If I turn it on, I should test that my Kali USB still boots.

### CIA triad

| Letter | Means | Ask yourself |
|---|---|---|
| **C**onfidentiality | Only the right people can see it | Who can see it? |
| **I**ntegrity | It hasn't been changed or broken | Is it still correct? |
| **A**vailability | I can get to it when I need it | Can I use it right now? |

**Scenario: the lights go off (dumsor)**
1. A desktop with no UPS (a battery box that keeps a desktop on for a few minutes) switches off at once. → I can't use it: **Availability** lost.
2. A Word file was saving at that second, and it gets corrupted. → **Integrity** hurt.
3. Nobody can read my files because the power went off. → **Confidentiality** is fine.
4. My laptop keeps running on its battery. The battery is a spare, so **Availability** is kept.

**The question:** in a power cut, my laptop stays on but a desktop goes off. Which CIA letter is that about?
**Answer: A**, because it's about whether the computer can still be used.

---

## Day 5: Client and server

- **Client** = the one that asks.
- **Server** = the one that answers.
- Any program or device can be a server. It doesn't have to be a big, powerful machine.

**Scenario on my phone: sending "hi" on WhatsApp**
1. The WhatsApp app on my phone (**client**) sends "hi" to WhatsApp's computers (**server**).
2. The server keeps it and passes it on.
3. My friend's WhatsApp app (another **client**) picks it up.
4. The server tells my app it was delivered, and the grey ticks appear.

### From the power button to the login screen

1. Power reaches the motherboard, and the CPU wakes up.
2. The CPU runs the **UEFI firmware** (the built-in motherboard software from Day 4).
3. UEFI checks the hardware is there and working (RAM, CPU, keyboard). This check is called **POST**.
4. UEFI looks on the drive for the **bootloader** (on Windows: Windows Boot Manager).
5. **Secure Boot happens here:** UEFI checks the bootloader's signature against the list of trusted keys kept in the firmware. Match → it runs. No match → startup stops.
6. The bootloader loads the Windows **kernel** into RAM. The kernel is the core of Windows, the boss that controls everything else. RAM is the fast short-term memory a computer works from.
7. The kernel starts the **drivers** (the programs that talk to hardware).
8. Background **services** start, including the antivirus.
9. The **login screen** appears.

**Memory:** power → firmware → check hardware → find bootloader → check its ID → kernel → drivers → services → login.

### Taking a URL apart

`https://en.wikipedia.org/wiki/Ghana`

| Part | Value | Means |
|---|---|---|
| Scheme | `https` | How to talk: the secure way |
| Host | `en.wikipedia.org` | Which computer |
| Path | `/wiki/Ghana` | Which page on that computer |
| Port | `443` (not shown) | Which door. One computer can run many services, and each listens at its own numbered door. https uses door 443, plain http uses 80 |

### Cookies

A **cookie** is a small note a website saves in my browser so it remembers me.
After I log in, I get a **session cookie**. It works like an event wristband: show it, and you get in without showing your ticket again.

**Scenario: a stolen cookie**
1. I log in to a site. It gives my browser a session cookie.
2. Every page I open sends that cookie back, so I stay logged in.
3. An attacker steals the cookie (for example with malware, or by reading traffic on a site that uses plain http).
4. The attacker puts my cookie in their own browser.
5. The site thinks the attacker is me. **No password needed.**

Protect it: log out on shared computers, stick to https sites, and don't install random browser extensions.

### Single point of failure

**Single point of failure** = one part that, if it breaks, stops everything.
**The fix** = redundancy, which just means keeping a spare.

| Single point of failure | What breaks | The spare |
|---|---|---|
| My phone hotspot is my only internet | No hotspot, no internet | A second SIM on another network |
| Akosombo Dam supplies a big share of Ghana's power | Problem at the dam, power cuts | Other plants (Kpong, Bui, thermal plants) keep supply going |
