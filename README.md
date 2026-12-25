# Windows Server 2025 | Domain services lab

**VMware · Windows Server 2025 · Windows 10 · December 2026**

Our six-person team built the SYS.local domain with two virtual machines. We organized six accounts into separate organizational units and configured 15 Group Policy settings. I worked with the team on the domain and client checks.

| Machine | Purpose |
| --- | --- |
| PDC | Active Directory Domain Services, DNS and DHCP at 192.168.1.2 |
| PC10 | Windows 10 workstation used to verify lease allocation and DNS resolution |

## What the client confirmed

PC10 received 192.168.1.20. The address matched the server lease and fell within the policy range of .20–.40. The policy matches a MAC prefix, so this address is not a permanent reservation.

The HTTP hostname returned four ping replies. The FTP alias resolved to the same address after an initial timeout. A successful lookup alone does not establish that either application service is running.

![DNS records and command output](images/01-DNS.png)

[Read the client verification checklist](docs/verification.md) for commands, expected values and unresolved checks.

## Separate three-site simulation

In Cisco Packet Tracer, we linked a main office and two branches with RIPv2. VLANs 10, 20, 30 and 40 separated HR, Sales, IT and servers. The HR client received four replies from Branch B.

![Three-site Packet Tracer simulation](images/02-Branches.png)

---

**Abdelrahman Waleed** · [Portfolio](https://abdelrahman-waleed17-portfolio.abdelwahab-k-9684.chatgpt.site) · [LinkedIn](https://www.linkedin.com/in/abdelrahmanwaleed17/)
