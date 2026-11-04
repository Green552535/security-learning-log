# security-learning-log
De Développeur Java à la sécurité IT / LLM - notes et labs et apprentissage pratique

## Contexte

Développeur backend Java (4+ ans d'expérience), en montée de compétences vers la cybersécurité et la sécurité des systèmes IA/LLM, dans une optique de spécialisation freelance.

**Supports de formation :**
- *Les bases du hacking* — Patrick Engebretson
- OWASP Top 10 LLM 2025 — AI Security Essentials (Udemy)

**Avertissement éthique** : tous les tests pratiques présentés ici sont réalisés dans un environnement de lab isolé, propriété personnelle, à but strictement pédagogique. Aucun test actif n'est effectué sur des systèmes tiers sans autorisation écrite.

---

##  Mon lab

- **Machine d'attaque** : Ubuntu 24.04 (poste personnel)
- **Cible** : Windows 10 (ancien PC dédié)
- **Réseau** : isolé via réseau invité Freebox, séparé du réseau principal

---

##  Progression

### Phase 1 — Reconnaissance passive (terminé)

**DNS**
- `dig`, `nslookup`, `whois` — résolution, enregistrements A/MX/TXT/NS/SOA
- Comprendre le résolveur stub vs résolveur récursif
- Transfert de zone (AXFR) — pourquoi c'est une faille critique si mal configuré

**OSINT**
- `theHarvester` — collecte d'emails/sous-domaines publics
- `Metagoofil` — extraction de métadonnées de documents publics
- `Fierce` — reconnaissance DNS semi-automatisée
- `Netcraft`, `Shodan`, `Maltego` — prise en main des outils de cartographie

**Réseau local**
- `fping -g` — balayage rapide d'une plage réseau
- `nmap -sn` — ping scan, identification des hôtes actifs

###  Phase 2 — Scan actif (en cours)

- Comprendre le protocole **TCP** et le 3-way handshake (SYN / SYN-ACK / ACK)
- Masques de sous-réseau et segmentation réseau
- Premiers scans **Nmap** sur la cible du lab

###  À venir

- Détection de services et d'OS avec Nmap
- Introduction à Metasploit
- Sécurité LLM — OWASP Top 10 (prompt injection, data leakage, etc.)

---

## Outils utilisés

`nmap` · `dig` · `whois` · `theHarvester` · `metagoofil` · `fierce` · `fping` · `shodan` · `maltego`

---

##  Licence

MIT — libre réutilisation avec attribution.
