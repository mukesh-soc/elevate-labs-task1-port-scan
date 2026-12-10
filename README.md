\# Task 1: Scan Your Local Network for Open Ports



\## Objective

Discover open TCP ports on devices within the local network to understand network exposure and service security risks.



\## Steps Performed

\- Installed Nmap and identified the active local IPv4 address and `/24` subnet.

\- Ran a TCP SYN scan (`nmap -sS 192.168.1.0/24 -oN scan\_results.txt`) and saved the output.

\- Reviewed the discovered ports (`135`, `139`, `445`, `902`, `912`, `3306`, `5432`, `8000`, `8089`), associated services, risks, and hardening measures.



\## Files Included

\- `scan\_results.txt` — Raw Nmap scan output

\- `findings\_summary.txt` — Summary of open ports, risks, and mitigations

\- `README.md` — Task overview and findings



\## Risk \& Mitigation Summary

\- \*\*135/tcp (`msrpc`) \& 139/tcp (`netbios-ssn`)\*\*: Restrict via firewall to trusted internal hosts and disable unneeded legacy/RPC services.

\- \*\*445/tcp (`microsoft-ds`)\*\*: Keep systems patched, enforce strong authentication, and restrict SMB access.

\- \*\*902/tcp (`iss-realsecure`) \& 912/tcp (`apex-mesh`)\*\*: Verify virtualization helper/daemon necessity and restrict access via firewall.

\- \*\*3306/tcp (`mysql`) \& 5432/tcp (`postgresql`)\*\*: Bind databases to localhost when local-only and use strong credentials.

\- \*\*8000/tcp (`http-alt`) \& 8089/tcp (`unknown`)\*\*: Stop unneeded dev/test servers, verify service versions (`-sV`), and restrict access.

