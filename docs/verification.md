# Client verification checklist

Run these read-only checks on PC10 in the lab. Compare the values with DHCP Manager and DNS Manager on PDC.

| Command | What to check |
| --- | --- |
| `ipconfig /all` | DHCP server 192.168.1.2 and the address recorded in the active lease |
| `ping http` | Name resolves to 192.168.1.2 and responds to ICMP |
| `nslookup ftp` | Alias ftp.SYS.local points to http.SYS.local |
| `nslookup 192.168.1.2` | Follow-up check for reverse DNS after the initial timeout |
| `gpresult /r` | Compare applied user policies under the restricted account and the DevOps exception |

The last two checks remain open. The configured GPO alone cannot prove that the intended exception took effect. Keep client identifiers and user names private when sharing output.
