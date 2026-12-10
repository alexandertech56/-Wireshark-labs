# Wireshark Labs
 
Packet analysis exercises for our cybersecurity club, built around [Wireshark](https://www.wireshark.org/).
 
---
 
## Case File #001 — "Who Is My Computer Talking To?"
 
**Mission briefing:** every time you open a website, your computer sends and receives hundreds of tiny messages called packets. Wireshark lets you see them. In this case file you'll capture your own traffic, find out who your computer asked for directions (DNS), uncover your own IP address, and read the "doors" (ports) your computer used to talk to the internet.
 
**Rules of the lab:** only capture on your own workstation, and only inside the lab. Analysts never share what they find without permission.
 
### Part 1 — Generate Network Traffic
 
1. Open Wireshark. On the home screen, click the interface with a moving line graph next to it (usually **Wi-Fi** or **Ethernet**).
2. Click **Start Capture** (blue shark fin).
3. Visit two or three websites of your choice (school-appropriate!). Stay about 20 seconds.
4. Return to Wireshark and click **Stop** (red square).
 
**Questions:**
- Which interface did you capture on, and how many packets did you capture? (bottom status bar: "Packets: ___")
- Name the websites you visited while capturing.
 
**Decode the packet.** Click any packet — the Packet Details pane shows about five lines, each one layer of the OSI model, bottom of the stack first.
 
| Line in Wireshark | What it handles | Layer # | Layer name |
|---|---|---|---|
| Frame | The raw bits on the wire | | |
| Ethernet II | MAC addresses (device to device) | | |
| Internet Protocol Version 4 | IP addresses (computer to computer) | | |
| TCP or UDP | Ports (program to program) | | |
| DNS, TLS, or HTTP | The actual app data | | |
 
*Word bank: Physical (1) · Data Link (2) · Network (3) · Transport (4) · Application (7)*
 
### Part 2 — View DNS Traffic
 
Before your computer can visit a website, it has to ask: "What is the address for this name?" That question is a DNS query.
 
1. Click the Display Filter bar and type `dns`, press Enter.
2. Select any DNS packet whose Info column says **Standard query**.
3. Expand **Domain Name System → Queries**.
 
**Questions:**
- Which website (domain name) did your computer ask about?
- What is DNS and why does your computer need it? (Hint: think of a phone contacts list.)
- Find the matching **Standard query response**. Expand **Domain Name System → Answers**. What IP address did DNS give back?
 
### Part 3 — Find Your IP Address
 
1. Filter is still `dns`. Find a **Standard query** packet.
2. Expand **Internet Protocol Version 4**.
3. Locate **Source Address** (that's your computer) and **Destination Address** (that's who you asked).
 
**Questions:**
- What is your computer's IP address?
- What is the Destination IP of your DNS query? (usually your router or the school's DNS server)
- Private IP addresses start with `10.`, `172.16–31.`, or `192.168.`. Is yours private or public?
 
### Part 4 — View TCP Traffic
 
1. Clear the filter, type `tcp`, press Enter.
2. Select any TCP packet, expand **Transmission Control Protocol**, locate **Source Port** and **Destination Port**.
 
**Port cheat sheet** (a port is like an apartment number: the IP is the building, the port is which door):
 
| Port | Service |
|---|---|
| 22 | SSH (secure remote login) |
| 53 | DNS |
| 80 | HTTP (web, not encrypted) |
| 443 | HTTPS (web, encrypted) |
 
**Questions:**
- What are the Source Port and Destination Port of your TCP packet?
- Which one is on the cheat sheet, and what service is it?
- Challenge: filter `tcp.port == 443`, click any packet, look at the Protocol column. What does it say? Can you read what's inside?
 
### Part 5 — Evidence Summary & Sign-Off
 
Record your findings: website visited, your IP address, DNS server IP, IP address of the website, source/destination port.
 
**Final question:** in 3–4 sentences, explain what you did and what commands you used, using terms from this lab (DNS, IP address, port, packet, TCP).
 
**Case #001 closed — rank earned: Junior Packet Analyst**
 
### Part 6 — Extra Credit: Catch Your Computer Joining the Network
 
When your computer joins a network, it doesn't have an IP address yet — it has to ask for one. This part catches that conversation (DHCP) as it happens.
 
1. Start a new capture.
2. Disconnect from Wi-Fi (or unplug Ethernet). Wait ~5 seconds, then reconnect and wait for the internet to come back.
3. Stop the capture.
4. Filter `dhcp` (try `bootp` if nothing shows).
 
**Questions:**
- Which packet number is the DHCP Request, and which is the DHCP ACK?
- Click the Request packet — what are its Source and Destination IP addresses?
- Click the ACK packet, expand **Dynamic Host Configuration Protocol**, find "Your (client) IP address." Does it match your earlier answer?
- Find **Option: (3) Router** and **Option: (51) IP Address Lease Time**. What's the router's IP, and how long is the lease?
 
---
 
*Part of my [cybersecurity club lab series](https://github.com/alexandertech56) — see also: [Cisco-Packet-Tracer-Labs](https://github.com/alexandertech56/Cisco-Packet-Tracer-Labs), [TryHackMe-Writeups](https://github.com/alexandertech56/TryHackMe-Writeups)*
 
