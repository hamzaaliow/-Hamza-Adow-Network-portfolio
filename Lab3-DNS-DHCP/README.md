# Lab 3 – DHCP, DNS & HTTP in a Small Office LAN (Cisco Packet Tracer)

**Author:** Hamza Adow  
**Tool:** Cisco Packet Tracer 9.0  
**File:** `Lab3-DNS.pkt`

## Objective
Build a small office network where clients get their IP settings automatically from the router (DHCP), reach an internal web server by name (DNS), and load an intranet page (HTTP).

## Topology

```
              [R1 – Cisco 1941]
               G0/0 192.168.10.1
                      |
              [Switch0 – 2960-24TT]
          /         |          \           \
       [PC0]      [PC1]       [PC2]      [Server0]
       DHCP       DHCP        DHCP     192.168.10.5 (static)
                                       DNS + HTTP
```

## Addressing

| Device  | Interface | IP address      | How assigned | Gateway      | DNS          |
|---------|-----------|-----------------|--------------|--------------|--------------|
| R1      | G0/0      | 192.168.10.1/24 | Static       | –            | –            |
| Server0 | Fa0       | 192.168.10.5/24 | Static       | 192.168.10.1 | 192.168.10.5 |
| PC1     | Fa0       | 192.168.10.21   | DHCP         | 192.168.10.1 | 192.168.10.5 |
| PC0     | Fa0       | 192.168.10.22   | DHCP         | 192.168.10.1 | 192.168.10.5 |
| PC2     | Fa0       | 192.168.10.23   | DHCP         | 192.168.10.1 | 192.168.10.5 |

Addresses .1 to .20 are kept out of the DHCP range for infrastructure (router, servers).

## Router configuration (R1)

```
hostname R1
enable secret <secret>
line console 0
 password <password>
 login
banner motd #Authorized access only#
!
interface GigabitEthernet0/0
 description office LAN
 ip address 192.168.10.1 255.255.255.0
 no shutdown
!
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp pool OFFICE
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.10.5
!
end
copy running-config startup-config
```

![R1 configuration](screenshots/01-router-r1-config.png)

## Server configuration (Server0)
- Static IP 192.168.10.5/24, gateway 192.168.10.1, DNS 192.168.10.5
- **DNS service:** On, with an A record `www.office.lan → 192.168.10.5`
- **HTTP service:** On, serving the "office intranet" page

## Verification

| Test | Command / action | Result |
|------|------------------|--------|
| Clients get their settings from DHCP | `ipconfig /all` on each PC | IP .21–.23, gateway .1, DNS .5 ✅ |
| DNS resolves the name | `nslookup www.office.lan` | 192.168.10.5 ✅ |
| Connectivity by name | `ping www.office.lan` | 4/4 replies ✅ |
| Web access by name | Web Browser → `http://www.office.lan` | Intranet page loads on PC0, PC1, PC2 ✅ |
| DHCP leases | `show ip dhcp binding` on R1 | 3 automatic leases ✅ |
| Config survives a reboot | R1 reloaded | Hostname, banner and password kept ✅ |

| PC0 | PC1 | PC2 |
|-----|-----|-----|
| ![PC0 browser](screenshots/09-pc0-browser.png) | ![PC1 browser](screenshots/10-pc1-browser.png) | ![PC2 browser](screenshots/11-pc2-browser.png) |

![PC0 ipconfig](screenshots/07-pc0-ipconfig.png)
![PC1 ipconfig](screenshots/08-pc1-ipconfig.png)
![PC2 nslookup](screenshots/06-pc2-nslookup-success.png)
![Final DHCP bindings](screenshots/12-r1-dhcp-bindings-final.png)

## Troubleshooting log

**1. `nslookup` timed out on the server.**  
*Symptom:* "DNS request timed out", followed by "could not find host".  
*Cause:* The DNS service wasn't answering at first. Once it answered, it had no record for the name.  
*Fix:* Turned on DNS on Server0 and added the `www.office.lan` A record. After that, `nslookup` and `ping` by name both succeeded.  
![Server DNS before and after](screenshots/02-server-dns-before-and-after.png)

**2. PC0 browser: "Host Name Unresolved".**  
*Cause:* PC0 made its first request before DNS was ready, and before ARP had learned the server's address.  
*Fix:* Retried after DNS was working, and the page loaded.  
![PC0 unresolved](screenshots/03-pc0-host-name-unresolved.png)

**3. Only 2 of 3 PCs listed in `show ip dhcp binding`.**  
*Cause:* PC2 had a static IP (192.168.10.12, inside the excluded range) with DNS set to 0.0.0.0. It also didn't help that R1 forgets its bindings when it reboots.  
*Fix:* Switched PC2 to DHCP. It got 192.168.10.23 with DNS 192.168.10.5, and R1 then listed all three leases.  
![PC2 static](screenshots/04-pc2-static-no-dns.png)
![PC2 after DHCP](screenshots/05-pc2-after-dhcp.png)

**4. `http://192.168.10.5` typed in Command Prompt → "Invalid Command".**  
*Lesson:* Packet Tracer's Command Prompt can't open URLs. Use **Desktop → Web Browser** instead.

## Skills demonstrated
- Basic Cisco IOS router hardening (hostname, enable secret, console login, MOTD banner)
- Configuring a router as a DHCP server (pools, excluded addresses, default gateway and DNS options)
- Setting up DNS A records and HTTP services on a server
- Testing a network from the client side with `ipconfig`, `nslookup`, `ping` and a web browser
- Diagnosing problems step by step: DNS service vs. missing record vs. client misconfiguration
