# security-learning-log
De Développeur Java à la sécurité IT / LLM — notes et labs et apprentissage pratique

## Contexte
Développeur backend Java (4+ ans d'expérience), en montée de compétences vers la
cybersécurité et la sécurité des systèmes IA/LLM.

Supports de formation :
- *Les bases du hacking* — Patrick Engebretson
- OWASP Top 10 LLM 2025 — AI Security Essentials (Udemy)

**Avertissement éthique** : tous les tests pratiques présentés ici sont réalisés
dans un environnement de lab isolé, propriété personnelle, à but strictement
pédagogique. Aucun test actif n'est effectué sur des systèmes tiers sans
autorisation écrite.

## Mon lab
- Machine d'attaque : Ubuntu 26.04.1 LTS (poste personnel)
- Cible : Windows 10 (ancien PC dédié)
- Réseau : isolé via réseau invité Freebox, séparé du réseau principal

## Progression

### Phase 1 — Reconnaissance passive (terminé)
[Détail technique](docs/01-reconnaissance.md)
- DNS : `dig`, `nslookup`, `whois`, transfert de zone (AXFR)
- OSINT : `theHarvester`, `Metagoofil`, `Fierce`, `Netcraft`, `Shodan`, `Maltego`
- Réseau local : `fping -g`, `nmap -sn`

### Phase 2 — Scan actif (terminé)
[Détail technique](docs/02-scan-actif.md)
- Protocole TCP et le 3-way handshake (SYN / SYN-ACK / ACK)
- Masques de sous-réseau et segmentation réseau
- Scans Nmap : détection de version (`-sV`), détection d'OS (`-O`), scans
  furtifs (`-sS`, `-sX`, `-sF`, `-sN`, `-sU`)
- Scripts NSE ciblés : énumération SMB, détection de vulnérabilités
  (ex: `smb-vuln-ms17-010` / EternalBlue)

### Phase 3 — Exploitation (terminé)
[Détail technique](docs/03-exploitation.md)
- Introduction à Metasploit (`msfconsole`, `msfvenom`)
- Génération de payloads (Meterpreter reverse TCP/HTTPS)
- Brute-force d'identifiants : `Hydra`, `Medusa`, `NetExec`
- Cassage de mots de passe hors-ligne : `John the Ripper`

### Phase 4 — Ingénierie sociale (terminé)
[Détail technique](docs/04-ingenierie-sociale.md)
- Sniffing réseau : `Wireshark`/`tshark` (capture SMB, FTP en clair)
- Attaques de couche 2 : MAC flooding (`macof`)
- Usurpation d'identité email (SMTP, Postfix)
- `Social-Engineer Toolkit (SET)` : Credential Harvester, Mass Mailer, Java
  Applet Attack (clonage de site + certificat falsifié)

### À venir
- Sécurité LLM — OWASP Top 10 (prompt injection, data leakage, etc.)

## Outils utilisés
`nmap` · `dig` · `whois` · `theHarvester` · `metagoofil` · `fierce` · `fping` ·
`shodan` · `maltego` · `metasploit` (`msfconsole`/`msfvenom`) · `hydra` ·
`medusa` · `netexec` · `john` · `wireshark`/`tshark` · `dsniff` (`macof`) ·
`postfix` · `social-engineer-toolkit (SET)`

## Licence
MIT — libre réutilisation avec attribution.
