Day1:
Operating systems is a program but special privileges on the hardware allows it to manage other programs aswell.
Theyre the first ones to start when a computer turns on and all subsequent programs are launched by the OS

Virtualization helps to hide the complexity of how data is scattered around blocks of memory
With virtual memory programs can assume their memory always start from address 0.The actual physical location is hidden by the OS
Dynamic memory allocation allows programs to have flexible memory sizes that appear to be continuous to the.This aids in multitasking of programs and better isolation
of programs from one another in memory.so if a program does something wrong it can only trash its own memory without affecting that of another,This feature is known as memory protection

UNIX-Seperating the OS into 2 parts
Kernel;-memory management,multitasking and dealing with IO
a set of useful tools

## tracert -d 8.8.8.8 (28 Dec)

| Hops in total | Hop 1 address | Hop 1 = my gateway? (yes/no) | Lines with * * * | Times on the last line |
|---|---|---|---|---|
| 11 | 10.147.201.20 | yes | 1 (hop 2) | 59 ms, 67 ms, 54 ms |

### Reading it line by line

How tracert works: it sends a packet that's allowed 1 hop, then 2, then 3, and so on. The router where the packet runs out sends back "it stopped here", so each router shows up as one line. The 3 times on each line are 3 tries.

| Hops | Addresses | Where my packet is | Time |
|---|---|---|---|
| 1 | 10.147.201.20 | My own gateway, the first door out (private address) | 3 ms |
| 2 | * * * | A router that doesn't answer tracert. It still passed my packet on, because hop 3 answered | none |
| 3 to 6 | 10.30.x.x, 10.33.x.x | Still private, so still inside my internet provider's network | about 40 ms |
| 7 to 8 | 196.201.2.x | First public addresses. Probably where my provider hands my traffic to the wider internet (my guess from the addresses) | about 45 ms |
| 9 to 10 | 172.253.x.x | Inside Google's network | about 55 ms |
| 11 | 8.8.8.8 | Arrived at Google's DNS server | about 60 ms |

### What I learned
- 10.x.x.x = still inside my home or my provider. First public address = I've left them.
- A * * * line in the middle = a router staying quiet, not a broken path.
- The jump from 3 ms (hop 1) to about 40 ms (hop 3) is the trip from my gateway into my provider's network.
- Same phone hotspot both times, but my gateway changed: Week 2 it was `10.33.128.86`, today `10.147.201.20`.
-My phone picks a new private address range each time I turn the hotspot on.
- In Week 2 I got 14 hops, today 11. The likely reason: my mobile network sent my traffic along a different path that day.

2.Windows 11 Version 21H2 OS Build 22000.2538

Processor:AMD Ryzen 3 3300U with Radeon Vega Mobile Gfx     2.10 GHz
Installed RAM:8.00 GB (5.92 GB usable)
System type:64-bit operating system, x64-based processor
Edition:Windows 11 pro

