# 🌐 Networking Basics: 7-Day Module

**Goal:** Go from "I've heard of an IP address" to **"I can explain what happens when I open a website, and prove it with a packet capture"**.

**When to do this:** alongside or straight after [Week 1 of the Foundations Track](../README.md#week-1-build-your-lab-and-learn-how-computers-talk). Day 4 introduces networking in one sitting; this module gives it a full week. Already comfortable? Try the [self-check](#-self-check) first and skip ahead if you pass.

**You need:** your Ubuntu VM, plus Wireshark and Nmap from Week 1.

🆓 = free · 🧪 = hands-on lab

> ⚠️ Only scan or capture traffic on networks and machines you own or have written permission to test.

---

## 🗺️ The 7 days

| Day | Learn | 🧪 Do this | ✅ Done when |
|---|---|---|---|
| N1 | **The layers.** How the OSI and TCP/IP models split the job up. 🆓 [OSI model (Cloudflare)](https://www.cloudflare.com/learning/ddos/glossary/open-systems-interconnection-model-osi/) | Open one packet in Wireshark and match each section to a layer | You can point to the Ethernet, IP, TCP and application parts |
| N2 | **Addresses.** MAC, IPv4, IPv6, private vs public, and NAT | Run `ip a` and `ip route` in your VM. Find your IP, subnet and default gateway | You can explain why your VM's IP differs from the one websites see |
| N3 | **Subnets.** What `/24` means and why networks get split up | Work through the [subnet practice](#-subnet-practice) below, then check with `ipcalc` (`sudo apt install ipcalc`) | You get all four right without a calculator |
| N4 | **TCP, UDP and ports.** The three-way handshake | Run `ss -tulpn` to see what's listening. Capture a connection and find SYN, SYN-ACK, ACK | You can say when an app would pick UDP over TCP |
| N5 | **DNS, DHCP and ARP.** How devices find names, addresses and each other | Run `dig example.com`. Open `dns.cap` and `dhcp.pcap` from 🆓 [Wireshark sample captures](https://wiki.wireshark.org/SampleCaptures) | You can name the four DHCP steps and read a DNS answer |
| N6 | **HTTP, HTTPS and TLS.** What encryption hides and what it doesn't. 🆓 [TLS handshake (Cloudflare)](https://www.cloudflare.com/learning/ssl/what-happens-in-a-tls-handshake/) | Compare an unencrypted `telnet` sample capture with your own HTTPS traffic | You can list what someone on your Wi-Fi could still see over HTTPS |
| N7 | **Defending a network.** Firewalls, segmentation, VPNs and IDS | Do the [firewall lab](#-firewall-lab) | A scan shows only the ports you meant to open |

**Want a full course to go with it?** 🆓 [Networking Basics (Cisco Networking Academy)](https://www.netacad.com/courses/networking-basics?courseLang=en-US) is self-paced, and 🆓🧪 [Packet Tracer](https://www.netacad.com/cisco-packet-tracer) lets you build virtual networks with routers and switches. For video, use the 🆓 [Professor Messer Network+ series](https://www.professormesser.com/).

---

## 🔌 Ports worth knowing

You'll see these constantly in logs, scans and alerts.

| Port | Service | Why defenders care |
|---|---|---|
| 22 | SSH | Password guessing when exposed to the internet |
| 23 | Telnet | Unencrypted, so it should be switched off |
| 25 | SMTP | Email delivery, and a route for spam |
| 53 | DNS | Can be abused to smuggle data out |
| 80 / 443 | HTTP / HTTPS | Most web traffic, and where attackers try to blend in |
| 445 | SMB | Windows file sharing, often used to move between machines |
| 3389 | RDP | Remote desktop, and a common ransomware entry point |

A port number is a **convention, not proof**. Any service can run on any port, so check what's actually answering.

---

## 🧮 Subnet practice

The number after the slash is how many of the 32 bits identify the network. The rest identify hosts. Usable hosts = 2^(host bits) − 2, because the first address names the network and the last is the broadcast address.

1. How many usable hosts are in `192.168.1.0/24`?
2. How many usable hosts are in `10.0.0.0/26`?
3. Are `192.168.1.20/25` and `192.168.1.200/25` on the same network?
4. Which of these are private: `172.20.5.1`, `8.8.8.8`, `10.4.4.4`, `172.40.1.1`?

<details>
<summary>Show answers</summary>

1. **254.** 8 host bits: 256 − 2.
2. **62.** 6 host bits: 64 − 2.
3. **No.** A `/25` splits the range at 128, so one is in `.0–.127` and the other in `.128–.255`. They need a router to talk.
4. **`172.20.5.1` and `10.4.4.4`.** The private ranges are `10.0.0.0/8`, `172.16.0.0/12` (172.16 to 172.31) and `192.168.0.0/16`.

</details>

---

## 🧱 Firewall lab

Use two machines in your lab, for example your Ubuntu VM and your host. Put them on the same VirtualBox network (**Host-only Adapter** works well), or the scan won't reach the VM.

1. On the VM, start a small web server: `python3 -m http.server 8000`
2. From the other machine, scan it: `nmap -p 22,8000 <VM IP>`. Port 8000 should be **open**.
3. In a second terminal on the VM, turn on the firewall:

   ```bash
   sudo ufw default deny incoming
   sudo ufw allow 22/tcp     # only if you use SSH
   sudo ufw enable
   ```

4. Scan again. Port 8000 should now be **filtered**.
5. Allow it for one machine only: `sudo ufw allow from <other machine IP> to any port 8000 proto tcp`
6. Scan once more and explain what changed.
7. Clean up: stop the web server and remove the rule. `sudo ufw status numbered` lists the rules and `sudo ufw delete <number>` removes one.

**Think about it:** "filtered" and "closed" are different answers. What does each tell an attacker?

---

## 🧠 Self-check

Answer these out loud, without searching:

1. What happens, in order, between typing a web address and seeing the page?
2. What's the difference between a MAC address and an IP address?
3. Why does DNS usually use UDP, and when does it use TCP?
4. Why would a company put its database on a different network segment from its web server?
5. HTTPS is on. What can someone watching the network still learn?

<details>
<summary>What a good answer includes</summary>

1. DNS lookup → TCP handshake → TLS handshake → HTTP request → response. (HTTP/3 uses QUIC over UDP instead of a separate TCP handshake.)
2. A MAC address works on the local network; an IP address gets traffic between networks.
3. UDP is quick for small queries. TCP is used for large answers and zone transfers.
4. Segmentation: if the web server is taken over, the attacker still has a barrier before the data.
5. The IP addresses, timing and amount of data, and often the site's name through DNS or the TLS handshake. Not the page contents.

</details>

---

## 🏁 Mini-project

Add a `networking/` folder to your GitHub with:

- A diagram of your home lab showing IPs, subnet, gateway and firewall (🆓 [draw.io](https://www.drawio.com/))
- An annotated capture of one website visit: DNS, TCP handshake, TLS handshake
- Your before and after firewall scans, with two sentences on what changed

> 🔒 Before publishing, remove your public IP address, Wi-Fi name and MAC addresses. Post screenshots rather than raw capture files.

✅ **After this module:** you're ready for [Week 2](../README.md#week-2-core-security-concepts), and later for [network detection in the Defensive path](DEFENSIVE.md#week-8-network-detection).

---

⬅️ [Back to the roadmap](../README.md) · 🎯 [Threat Management](THREAT-MANAGEMENT.md) · 🤖 [AI Security](AI-SECURITY.md)
