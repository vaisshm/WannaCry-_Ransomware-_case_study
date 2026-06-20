
*WannaCry Ransomware Case Study*
*[vaissh M]* 

*1. Attack Overview*
The WannaCry attack succeeded by combining ransomware encryption with an aggressive network propagation mechanism, behaving like a worm.

*The Exploit (EternalBlue)*  
The attackers targeted a severe vulnerability in Microsoft’s Server Message Block version 1 (SMBv1) protocol. This exploit, dubbed "EternalBlue," allowed unauthorized users to execute arbitrary remote code on unpatched Windows machines.

*Delivery and Propagation*  
Unlike traditional ransomware that relies on phishing emails, WannaCry actively scanned the internet and local networks for open SMB ports, specifically Port 445. Once a vulnerable machine was found, it injected the payload automatically with no human interaction required.

*Encryption Mechanism*  
Upon entry, the malware encrypted user files using strong AES and RSA encryption algorithms. It then changed the desktop wallpaper to display a ransom note demanding $300 to $600 in Bitcoin to decrypt the files.

*2. Impact and Consequences*
- *Operational Devastation*: The UK’s National Health Service (NHS) was forced to turn away patients, cancel over 19,000 appointments, and revert to manual pen-and-paper systems.
- *Global Reach*: Major corporations including FedEx, Renault, and Telefonica suffered severe logistical and operational shutdowns.
- *Financial Loss*: Total economic damages globally were estimated at approximately $4 billion.

*3. Mitigation Strategies: How It Could Have Been Prevented*
The severity of the WannaCry outbreak was largely preventable through basic cybersecurity hygiene:

- *Routine Patch Management*: Microsoft released a critical security patch, MS17-010, two months prior in March 2017. Systems that were updated were completely immune. This highlights the importance of frequent patching cycles.
- *Disabling Legacy Protocols*: SMBv1 was an outdated and fundamentally insecure protocol. Network administrators should have disabled SMBv1 and blocked external access to Port 445.
- *Robust Backup Strategies*: Organizations with isolated, offline, and regularly tested data backups could have wiped infected machines and restored operations immediately, without considering a ransom payment.

---
