# Week 3 notes: Windows and files

**Memory chain for Day 1:**
I press power → the **OS** starts first → it launches and manages every other program → it gives each program its own pretend memory (**virtual memory**) → so one broken program can't wreck the others (**memory protection**) → the **kernel** does the heavy work, small **tools** do the rest

---

## Day 1: What an operating system does

**Operating system (OS)** = a program, but a special one:
- It has **special powers over the hardware** that normal programs don't get.
- It's the **first program to start** when the computer turns on.
- **Every other program is launched by it.** Chrome, Word and games all start because the OS started them.

**Picture it as a kitchen:**
- The **hardware** is the kitchen: the stoves are the CPU (the part that does the thinking), the fridge shelves are the RAM (the fast short-term memory).
- The **programs** are the cooks.
- The **OS** is the kitchen manager. It decides which cook uses which stove and which shelf, and stops cooks from fighting over them.

### The OS's 5 jobs

| # | Job | In plain words | On my laptop |
|---|---|---|---|
| 1 | Run programs (**multitasking**) | Shares the CPU between programs by switching between them very fast | Chrome, WhatsApp and music all running "at once" |
| 2 | Manage **memory** | Gives each program its own space in RAM and takes it back when it closes | Closing Chrome frees its RAM for other programs |
| 3 | Manage **files and storage** | Keeps track of where every file sits on the drive, in folders | Saving Week03.md to my Documents folder |
| 4 | Handle **input and output** (I/O) | Talks to the hardware through **drivers** (small programs that know each device) | Keyboard presses, the screen, my Wi-Fi card |
| 5 | **Security and users** | Separate user accounts, passwords, and keeping programs out of each other's memory | Signing in to Windows; one app can't read another's memory |

### Virtual memory and memory protection

**The problem:** RAM is one big row of numbered boxes (addresses). Programs start and stop all the time, so free space ends up scattered in pieces all over RAM.

**The OS's trick (virtual memory):** every program is told "your memory starts at address 0 and runs in one straight line". The OS secretly keeps a map of where each piece really is.

**Scenario: Chrome and Word open together** (the RAM numbers are made up, just for the example)
1. I open Chrome. It thinks its memory starts at **address 0**. Really, the OS put it at RAM box **5000**.
2. I open Word. It also thinks it starts at **address 0**. Really, it's at RAM box **9000**.
3. Both programs say "address 0", and the OS's map turns each one into the right real box.
4. Chrome opens 20 tabs and asks for more space. The OS finds free boxes wherever there's room, maybe box 12000, but Chrome still sees one smooth, unbroken block. This is **dynamic memory allocation**: a program's memory can grow and shrink while it runs.
5. Chrome crashes and starts writing rubbish. It can only reach **its own** boxes, because it only knows its own map. Word is safe. This is **memory protection**.

**Picture it as a hostel:** every student's key says "Room 1", but the warden (the OS) knows each student's real room number. Nobody can open another student's room, so one messy student can't trash anyone else's room.

**Why this matters for security:** memory protection is what stops a bad program from reading another program's secrets, like a password typed into Chrome.

### UNIX: split the OS into 2 parts

| Part | What it does | Picture it as |
|---|---|---|
| **Kernel** | The core: memory management, multitasking, and input/output | The engine of a car |
| **Useful tools** | Lots of small programs for everyday jobs, like listing or copying files | The buttons and switches on the dashboard |

Why split it? The kernel stays small and does only the important, risky work. Everything else is a separate tool that can be added or swapped.
Linux (including the Kali on my USB) and macOS all come from this UNIX idea.

---

## Day 1 hands-on: my laptop

### My real network results today (ipconfig /all and nslookup, 28 Dec)

**My Wi-Fi card (Wireless LAN adapter Wi-Fi 3), on my phone's hotspot:**

| Setting | Value | Whose |
|---|---|---|
| IPv4 Address | `10.147.201.30` | My laptop |
| Physical Address (MAC) | `4C-EB-BD-13-28-EF` | My laptop's Wi-Fi card |
| Subnet Mask | `255.255.255.0` | Network is `10.147.201.x` |
| Default Gateway | `10.147.201.20` | My phone |
| DHCP Server | `10.147.201.20` | My phone |
| DNS Servers | `10.147.201.20` | My phone (passes questions on) |
| Lease Obtained | Mon 28 Dec 2026, 8:19:22 PM | |
| Lease Expires | Tue 29 Dec 2026, 12:45:57 AM | About 4.5 hours, same as in Week 2 |

**What a lease is:** my IP isn't mine to keep. My phone (`10.147.201.20`) **lends** it to my laptop for a set time. That loan is the **lease**.

**Picture it as a hostel room:** the warden (my phone) gives me Room 30 (`.30`) until a set time. If I want to stay, I go back and ask for more time before it runs out. If I leave and come back later, I might get a different room.

**Scenario: my lease today**
1. **8:19 PM:** my laptop joins the hotspot. My phone lends it `10.147.201.30` until **12:45 AM** (about 4.5 hours).
2. **About 10:30 PM** (halfway): my laptop quietly asks my phone, "Can I keep `.30` a bit longer?" My phone says yes, and the end time moves later. I never notice.
3. **If my laptop can't ask** (it was asleep or off the hotspot) and 12:45 AM passes, the loan ends and `.30` goes back to my phone.
4. **Next time I connect,** I go through DORA again and might get a different address. If my phone also picked a new range, like it did between Week 2 and today, the address will definitely be different.

**Commands to see it happen** (my Wi-Fi drops for a few seconds in between):
- `ipconfig /release` = hand the address back now.
- `ipconfig /renew` = ask for one again. Lease Obtained in `ipconfig /all` then shows the new time.

**Week 2 vs today: what changed and what didn't**

| | Week 2 (15 Nov) | Today (28 Dec) | Changed? |
|---|---|---|---|
| My IPv4 | `10.33.128.30` | `10.147.201.30` | Yes |
| Gateway, DHCP and DNS (my phone) | `10.33.128.86` | `10.147.201.20` | Yes |
| My MAC | `4C-EB-BD-13-28-EF` | `4C-EB-BD-13-28-EF` | **No** |

**The lesson:** the IP address is given by the network, so it changes when the network changes (my phone picked a new range for the hotspot). The MAC address is built into the Wi-Fi card, so it stays the same.

**The other adapters in the list:**
- **VirtualBox Host-Only (`192.168.56.1`):** a pretend network card that VirtualBox makes so my laptop can talk to my virtual machines.
- **Ethernet and the two Wi-Fi Direct adapters:** "Media disconnected", so not in use. Ignored.

**Gmail's mail servers (nslookup -type=mx gmail.com):**

| Preference | Mail server | Role |
|---|---|---|
| **5** | `gmail-smtp-in.l.google.com` | **Smallest number, so tried first** |
| 10 | `alt1.gmail-smtp-in.l.google.com` | Backup 1 |
| 20 | `alt2.gmail-smtp-in.l.google.com` | Backup 2 |
| 30 | `alt3.gmail-smtp-in.l.google.com` | Backup 3 |
| 40 | `alt4.gmail-smtp-in.l.google.com` | Backup 4 |

**Scenario: someone emails a Gmail address**
1. Their mail server asks DNS: "Where do I deliver mail for gmail.com?" (an MX lookup)
2. DNS gives back this list of 5 servers with their preference numbers.
3. It tries the **smallest number first**: preference 5.
4. If that server doesn't answer, it tries 10, then 20, and so on.
5. So Gmail still gets its mail even if one server is down. That's redundancy, like the spare in Week 1.

The answer was "non-authoritative" because my phone (`10.147.201.20`) passed my question on, and the answer came back through it.

### Windows edition (winver)

| | Mine |
|---|---|
| Windows | Windows 11 |
| Version | 21H2 |
| OS Build | 22000.2538 |

**What this means for security:** 21H2 was the very first version of Windows 11, and Microsoft has stopped sending it security updates.
1. Someone finds a new hole in Windows.
2. Microsoft fixes it, but only for versions it still supports.
3. A laptop still on 21H2 never gets that fix, so the hole stays open.

### Hardware (Settings → System → About)

| Setting | Mine | What it means |
|---|---|---|
| Processor | AMD Ryzen 3 3300U with Radeon Vega Mobile Gfx, 2.10 GHz | The CPU, the brain. "Radeon Vega Mobile Gfx" means the graphics chip is built into it. 2.10 GHz = about 2.1 billion ticks a second |
| Installed RAM | 8.00 GB (5.92 GB usable) | About 2 GB is missing because the built-in graphics borrows part of the RAM as its own video memory |
| System type | 64-bit operating system, x64-based processor | A 64-bit system can use much more RAM. 32-bit Windows could only use about 4 GB |
| Edition | Windows 11 Pro | Pro has extras Home doesn't, like BitLocker, which scrambles the whole drive so a thief who steals the laptop can't read the files |

---

## tracert -d 8.8.8.8 (28 Dec)

| Hops in total | Hop 1 address | Hop 1 = my gateway? (yes/no) | Lines with * * * | Times on the last line |
|---|---|---|---|---|
| 11 | 10.147.201.20 | yes | 1 (hop 2) | 59 ms, 67 ms, 54 ms |

### Reading it line by line

How tracert works: it sends a packet that's allowed 1 hop, then 2, then 3, and so on. The router where the packet runs out sends back "it stopped here", so each router shows up as one line. The 3 times on each line are 3 tries.

| Hops | Addresses | Where my packet is | Time |
|---|---|---|---|
| 1 | 10.147.201.20 | My own gateway (my phone), the first door out. Private address | 3 ms |
| 2 | * * * | A router that doesn't answer tracert. It still passed my packet on, because hop 3 answered | none |
| 3 to 6 | 10.30.x.x, 10.33.x.x | Still private, so still inside my internet provider's network | about 40 ms |
| 7 to 8 | 196.201.2.x | First public addresses. Probably where my provider hands my traffic to the wider internet (my guess from the addresses) | about 45 ms |
| 9 to 10 | 172.253.x.x | Inside Google's network | about 55 ms |
| 11 | 8.8.8.8 | Arrived at Google's DNS server | about 60 ms |

### What I learned from tracert
- 10.x.x.x = still inside my home or my provider. First public address = I've left them.
- A * * * line in the middle = a router staying quiet, not a broken path.
- The jump from 3 ms (hop 1) to about 40 ms (hop 3) is the trip from my gateway into my provider's network.
- Same phone hotspot both times, but my gateway changed: Week 2 it was `10.33.128.86`, today `10.147.201.20`. My phone picks a new private address range each time I turn the hotspot on.
- In Week 2 I got 14 hops, today 11. The likely reason: my mobile network sent my traffic along a different path that day.

---

## Quick revision (Day 1)

1. **OS:** the first program to start. It launches and manages all the others.
2. **5 jobs:** run programs, manage memory, manage files, handle input/output, keep things secure.
3. **Virtual memory:** every program thinks it starts at address 0. The OS keeps the real map.
4. **Memory protection:** a program can only touch its own memory.
5. **UNIX:** kernel (the core) + small tools.
6. **My laptop:** Windows 11 Pro 21H2, Ryzen 3 3300U, 8 GB RAM (5.92 usable), 64-bit.
7. **tracert:** 11 hops to 8.8.8.8, hop 1 is my gateway.
8. **IP vs MAC:** my IP changed between Week 2 and today, my MAC didn't.
9. **MX:** smallest preference number is tried first. For Gmail that's 5.

---

## Day 2: Windows editions, folders, file systems and users

**Memory chain for Day 2:**
which Windows I have → where everything lives (folders) → how the drive stores it (file system) → who is allowed to change it (users and UAC)

### Windows editions and versions

| Word | Means | Why security cares |
|---|---|---|
| **Version** | Windows 10 or Windows 11 | Old versions stop getting security fixes. Windows 10's ended on 14 Oct 2025 |
| **Home** | The edition on most personal laptops | No BitLocker settings, no Group Policy editor, can't be a Remote Desktop host (a PC someone else can control from another computer) |
| **Pro** | For work and power users | Has BitLocker, Remote Desktop host and the Group Policy editor (`gpedit.msc`, where you set rules for the whole PC) |
| **Server** | Windows for servers (websites, logins for a whole office) | Active Directory, the system that manages everyone's logins in an office, runs on it (Phase 3) |
| **Build number** | The exact update level | Attackers read it to guess which holes are still open |

**On my laptop:** Windows 11 **Pro**, so I have BitLocker and `gpedit.msc`. My build is **22000**, while a recent one is 26100. The lower the build, the more old holes may still be open, which is another reason to run Windows Update.

### The Windows folder tree

**Picture it as a hostel block:**
- `C:\` is the gate. Every path starts here (it's the **root** of drive C).
- `Windows\` is the management office. Inside it, `System32\` is the core of Windows. **Never delete anything there.**
- `Program Files\` holds 64-bit apps. `Program Files (x86)\` holds 32-bit apps.
- `Users\` has one room per person. Each room has shelves: `Desktop`, `Documents`, `Downloads`, and a hidden one, `AppData`.

**Scenario: walking to a file**
My user folder is `HP` (my Command Prompt starts at `C:\Users\HP>`). A file saved in Documents lives at:
1. `C:\` the gate
2. `Users\` the student wing
3. `HP\` my room
4. `Documents\` my shelf
5. So the full path is `C:\Users\HP\Documents\notes.txt`

`\` (backslash) separates folders on Windows. Linux uses `/` (Week 4).
**AppData** is hidden on purpose: apps keep their settings there, and malware likes to hide there too.

#### %windir%: a nickname for the Windows folder (from TryHackMe: Windows Fundamentals 1)

The Windows folder is **usually** `C:\Windows`, but it doesn't have to be. It can sit on another drive (like `D:\Windows`) or in a different folder.

So Windows keeps **environment variables**: saved nicknames that point to important places and facts about the system (where Windows is, where temporary files go, how many processors there are). The one for the Windows folder is `%windir%`. The `%` signs around it mean "swap this nickname for the real value".

**Scenario: saving Mum in my phone as "Mum"**
1. I don't call Mum by typing her number. I tap "Mum".
2. If she changes her number, I update it once, and "Mum" still works.
3. In the same way, a program doesn't say "go to `C:\Windows`". It says "go to `%windir%`".
4. If Windows sits on `D:` on some PC, `%windir%` points there, and the program still works.

**Try it on my laptop (safe, it only shows things):**
1. Windows key + R → type `%windir%` → Enter. It opens the Windows folder.
2. In Command Prompt, `echo %windir%` prints where it is (most likely `C:\Windows`).
3. `echo %temp%` prints my temporary-files folder (most likely `C:\Users\HP\AppData\Local\Temp`).

**System32 reminder:** it's inside `%windir%` and holds the files Windows needs to run. Deleting anything there can stop Windows from starting.

### File systems: how a drive keeps files

A **file system** is the drive's filing method: how it stores files and remembers where each one is.

| Name | Found on | Good to know |
|---|---|---|
| **NTFS** | My Windows C: drive | Has permissions (who may open what), encryption (scrambling files so others can't read them), and a journal (a log of changes it was about to make) that helps fix things after a crash |
| **FAT32** | Old or small USB drives, SD cards | Works on almost everything, but no single file can be bigger than 4 GB, and **no permissions** |
| **exFAT** | Newer USB drives, big SD cards | Big files are fine, but still **no permissions** |
| **ext4** | Linux (Week 4) | Linux's usual file system |

**Scenario: why security cares**
1. On my laptop (NTFS), a file is set so only my account can open it.
2. I copy it to an old FAT32 USB.
3. FAT32 has no permissions, so the "only me" rule is lost on the way.
4. I lose the USB. Whoever finds it can open the file.

### NTFS up close (from TryHackMe: Windows Fundamentals 1)

NTFS fixes the things the older FAT file systems couldn't do:

| NTFS can | In plain words | FAT32 can't |
|---|---|---|
| **Journaling** | Keeps a log of changes it's about to make, so it can repair itself after a crash | No log, so a crash can leave folders broken |
| **Files over 4 GB** | One file can be any size | Max 4 GB per file |
| **Permissions** | Set who may open or change each file and folder | Anyone can open anything |
| **Compression** | Squeezes files smaller to save space. They still open normally | No |
| **Encryption (EFS)** | EFS = Encrypting File System. Scrambles chosen files so only my account can read them | No |

**Scenario: journaling during a power cut (dumsor)**
1. I'm moving a folder. NTFS first writes in its log: "about to move folder X from Downloads to Documents."
2. Halfway through, the lights go off and my laptop dies.
3. When it starts again, NTFS reads its log: "a move was half done."
4. It finishes the move or undoes it, so the folder ends up in one place, not broken in between.
5. On FAT32 there's no log, so the drive may need a repair check (`chkdsk`, Windows' disk-checking tool), and folders can be damaged.

Note: the journal protects the drive's **filing system** (which folders and files exist and where). A document I was in the middle of saving can still lose its last changes, so save often.

**EFS vs BitLocker** (both need Pro, which I have):
- **EFS** locks **chosen files**, tied to my account.
- **BitLocker** locks the **whole drive** (Day 1).

### NTFS permissions: who may do what (from TryHackMe: Windows Fundamentals 1)

NTFS lets each file and folder have its own list of who can do what. There are 6 permissions, listed here from smallest to biggest:

| Permission | On a folder | On a file |
|---|---|---|
| **Read** | See what's inside | Open and look at it |
| **Write** | Add new files and folders | Change what's in it |
| **Read & Execute** | See what's inside and run programs in it | Open it, and run it if it's a program |
| **List Folder Contents** | Same as Read & Execute, but for folders only | Doesn't apply to files |
| **Modify** | Read, write **and delete** | Read, write **and delete** |
| **Full Control** | Everything, **plus** change who has which permission | Everything, **plus** change who has which permission |

**Modify vs Full Control:** both let you delete. Only **Full Control** lets you change the permissions themselves (and take ownership). So Full Control is the master key.

**Scenario: my hostel room (a folder) and my roommates**
1. **Read:** a visitor can look around my room but touch nothing.
2. **Write:** a friend can drop new things into my room.
3. **Read & Execute:** a friend can look around and use my kettle (run a program).
4. **Modify:** my roommate can look, add, change and throw things away.
5. **Full Control:** only I (or the hall manager) can do all that **and** decide who else gets a key.

**Why security cares:** give each person the lowest permission their job needs (least privilege again). If a malware program runs as an account with **Full Control**, it can lock everyone else out.

**See it on my laptop:** right-click any file or folder → **Properties** → **Security** tab. It lists each user and which of these 6 they have.

### Alternate Data Streams (ADS): a hidden extra page inside a file (from TryHackMe: Windows Fundamentals 1)

**The picture:** a file is an envelope.
- The **main letter** inside is what I see when I open the file. NTFS calls it the main data stream, `$DATA`. Every file has one.
- An **ADS** is a **hidden second sheet** tucked in behind the letter, in the same envelope.
- File Explorer only shows me the main letter. It doesn't show the hidden sheet, and the file size it shows doesn't count it.
- Only NTFS can do this. Copy the file to a FAT32 USB and the hidden sheets are dropped.

**Good use. Scenario: downloading a file**
1. I download `report.pdf` in Chrome.
2. Windows saves the PDF as the main letter, and tucks in a hidden sheet called `Zone.Identifier` that says `ZoneId=3`. Zone 3 means "this came from the internet".
3. When I open it, Windows reads that hidden sheet and warns me: "This file came from another computer..." (or Office opens it in Protected View).
4. If I trust it, Properties → tick **Unblock** removes that hidden sheet, and the warning stops.

**Bad use. Scenario: malware hiding something**
1. An attacker takes a harmless file, `notes.txt`, that just says "hello".
2. They hide a bad script inside it as a second stream, `notes.txt:evil`.
3. In Explorer, `notes.txt` still looks tiny and opens to "hello". Nothing looks wrong.
4. The bad script is still there, waiting to be run by another program.

**Try it on my laptop (safe, it only reads)**, in PowerShell:
1. `cd Downloads`
2. `Get-Item .\somefile.pdf -Stream *` lists every stream. A downloaded file shows `:$DATA` (the main letter) and `Zone.Identifier` (the hidden sheet).
3. `Get-Content .\somefile.pdf -Stream Zone.Identifier` shows what the hidden sheet says, like `ZoneId=3`.

Swap `somefile.pdf` for the name of any file I downloaded.

### Users, administrators and UAC

| Account | Can do | Picture it as |
|---|---|---|
| **Standard user** | Use apps and change their own files. Can't install for everyone or change system settings | A student who can rearrange their own room |
| **Administrator** | Change anything: add or remove users, change groups and settings, even `System32` and other users' files | The hall manager with the master key |

#### Seeing the accounts (from TryHackMe: Windows Fundamentals 1)

**In Settings:** Start → type **Other users** → open it.
- Admins see **Add someone else to this PC**. Standard users don't see that button at all.
- Click an account → **Change account type** shows whether it's Administrator or Standard User. **Remove** deletes the account.

**User profiles:** each account gets its own folder in `C:\Users` (for example `C:\Users\Max`, and mine is `C:\Users\HP`). Inside are the same shelves for everyone: Desktop, Documents, Downloads, Music, Pictures.

**Scenario: a new student arrives at the hostel**
1. The hall manager (an admin) adds the student's name to the list. That's **creating the account**.
2. The room isn't set up yet. It's only made the **first time the student arrives**, which is the first login.
3. On that first login, Windows shows "User Profile Service" for a while. That's Windows building the room: `C:\Users\Name` with its Desktop, Documents and the other shelves.
4. From then on, the student walks straight into their ready room.

#### Groups: clubs that hand out keys

**lusrmgr.msc** (Local Users and Groups) shows every account and every group. Open it with Windows key + R → `lusrmgr.msc` → Enter. It has two folders: **Users** and **Groups**. (It's on Pro, which I have, but not on Home.)

- A **group** is a set of permissions with a name, like "Administrators" or "Users".
- An admin puts users into groups. A user **gets every permission of every group they're in**, and can be in several groups.

**Scenario: hostel clubs**
1. Joining the Football club gives you a key to the sports store.
2. Joining the Library club gives you a key to the reading room.
3. A student in both clubs has both keys.
4. Leave a club and you hand back that club's key.
5. Being in the **Administrators** group is like holding the hall manager's master key.

**My answers: TryHackMe Windows Fundamentals 1, Task 6** (found in `lusrmgr.msc` on the lab machine)

| Question | My answer | What it means |
|---|---|---|
| Name of the other user account | `tryhackmebilly` | Besides the admin I was signed in as, the lab PC had one more normal account, listed under **Users** |
| Groups this user is in | `Remote Desktop Users,Users` | Billy is an ordinary user who is also allowed to sign in to this PC from another computer (Remote Desktop) |
| Built-in account for guest access | `Guest` | Windows makes a Guest account itself, for visitors with very limited rights. It's usually switched off |
| The account description | `window$Fun1!` | Someone typed Billy's password into the **Description** box, where anyone who opens lusrmgr.msc can read it. That's a real security mistake to watch for |

How I found them: **Users** list → the **Description** column. Double-click an account → **Member Of** tab shows its groups.

**UAC (User Account Control)** = the "Do you want to allow this app to make changes to your device?" box. Even an administrator works with normal rights until they press **Yes**.

**Least privilege** (from Week 1): give each person only the rights their job needs.

#### UAC up close (from TryHackMe: Windows Fundamentals 1)

**The problem:** most people at home sign in as an administrator. Browsing the web or typing in Word doesn't need admin rights, but if malware sneaks in, it runs with **my** rights. If I'm an admin, so is the malware.

**The fix (UAC, since Windows Vista):** even when an admin signs in, Windows runs their work with normal rights. Admin rights are only switched on for one action at a time, after a UAC prompt says yes.

**Picture it as a hostel manager:** the manager owns the master key but keeps it in a locked drawer. Walking around the hostel, they carry only a normal key. Each time they need the master key, they have to stop and unlock the drawer on purpose.

**The shield icon:** a small blue-and-yellow shield on a program's icon means "this will ask for admin rights when you run it".

**Scenario: a standard user tries to install a program**
1. I sign in as a **standard user** and see the program has a shield on its icon.
2. I double-click it. A UAC box appears, already filled in with the **administrator's** name, asking for **the admin's password**.
3. If someone types the admin password, it installs.
4. If nobody types it, the box disappears after a while and **nothing installs**.
5. So malware running as a standard user can't install itself without that password.

| Who is signed in | What the UAC box asks for |
|---|---|
| An administrator | Just **Yes** or **No** |
| A standard user | The **admin's password** |

**One catch:** by default, UAC doesn't apply to the **built-in Administrator** account (the special account named "Administrator" that Windows creates itself). Anything run there gets full rights with no prompt, so it's best not to use it for everyday work.

**My answer: TryHackMe Windows Fundamentals 1, Task 7**

| Question | My answer | What it means |
|---|---|---|
| What does UAC mean? | `User Account Control` | The Windows feature behind the "Do you want to allow this app to make changes?" box, which keeps admin rights switched off until I say yes |

**Scenario: deciding on a UAC box**
1. A box pops up: "Do you want to allow this app from an **unknown publisher** to make changes?"
2. Ask: did **I** just start an installer myself, from a site I trust?
3. **No** → press **No**. Malware needs that Yes.
4. **Yes** → read the publisher name. Is it the company I expected? (For example, Google LLC for Chrome.)
5. The name matches → press **Yes**. It says "unknown publisher" or a name I don't expect → press **No**.

**Rule:** never press Yes on a UAC box I didn't expect.

## Quick revision (Day 2)

1. **Home vs Pro:** Pro adds BitLocker, Remote Desktop host and `gpedit.msc`. Mine is Pro.
2. **Build number:** the exact update level. Mine is 22000, which is old.
3. **Paths:** start at `C:\`. My files live under `C:\Users\HP\`.
4. **System32:** core of Windows, never delete from it. **AppData:** hidden, where malware likes to hide. **`%windir%`:** a nickname that always points to the Windows folder, wherever it is.
5. **NTFS** has permissions. **FAT32** and **exFAT** don't. FAT32 can't hold files over 4 GB.
6. **NTFS extras:** journaling (repairs itself after a crash), compression, and EFS (encrypts chosen files).
7. **NTFS permissions**, smallest to biggest: Read, Write, Read & Execute, List Folder Contents, Modify (can delete), Full Control (can also change permissions).
8. **ADS:** a hidden extra stream inside an NTFS file. Good: Zone.Identifier marks downloads. Bad: malware hides there.
9. **Profiles:** made in `C:\Users\Name` on first login. **Groups:** a user gets every permission of every 
group they're in. See them in `lusrmgr.msc`.
10. **Standard user** vs **administrator**. **UAC** = the "allow changes?" box. Never press Yes on one I didn't expect.
11. **UAC:** admins run with normal rights until a prompt says yes. A shield icon means it will ask. Standard users must type the admin's password. The built-in Administrator account skips UAC.





Assignment
C:\Windows\System32 - It contains the core of the windows operating system and its environment variables that allow the OS to run

C:\Users\Saint - IT contains all the necessary files and folders for the user

AppData- This is where apps store their settings and necessary files that allow them to run properly


HANDS-ON
whoami printed desktop-516db8b\kesh
My account is an administrator
It helps to prevent the use of elevated priviledges for everyday use and this preventing unintentional damage
Hidden-AppData,.opera,NTUSER.DAT
AppData-local,LocalLow,Roaming

The (Get-ChildItem C:\Windows\System32).count printed 4779.Deleting unknown files is a bad idea because every file in the folder is essential to the core of the operating system and deleting it will break it

