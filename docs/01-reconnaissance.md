# 01 - Reconnaissance

## Objectif
Collecter un maximum d'informations sur une cible (domaine `cible-exemple.fr`)
sans interagir directement avec elle de façon intrusive (reconnaissance passive),
puis cartographier son infrastructure réseau (reconnaissance active).

## Reconnaissance passive

### whois - informations d'enregistrement du domaine
```bash
whois cible-exemple.fr
whois -h whois.eurodns.com cible-exemple.fr   # requête vers un registrar spécifique
whois <adresse_IP_ou_IPv6>                    # whois sur une IP
```

### DNS - nslookup, dig, host
```bash
nslookup cible-exemple.fr
dig cible-exemple.fr
dig cible-exemple.fr +trace            # suit la chaîne de délégation DNS complète
dig cible-exemple.fr +trace +all
dig cible-exemple.fr -t AXFR           # tentative de transfert de zone (souvent refusée, bon test de durcissement)
dig cible-exemple.fr MX                # serveurs mail
host ns-XXXX.awsdns-XX.co.uk           # résolution d'un serveur de noms
host <IP>                               # reverse DNS
```

### Netcraft - empreinte technique du site
```bash
xdg-open "https://sitereport.netcraft.com/?url=cible-exemple.fr"
```
Donne l'historique d'hébergement, la techno serveur, le certificat SSL, etc.

### theHarvester - OSINT (emails, sous-domaines)
```bash
theHarvester -d cible-exemple.fr -b google
theHarvester -d cible-exemple.fr -b baidu
theHarvester -d cible-exemple.fr -b dnsdumpster
theHarvester -d cible-exemple.fr -b crtsh        # certificats SSL émis = sous-domaines révélés
```

### metagoofil - métadonnées de documents publics
```bash
python3 metagoofil.py -d cible-exemple.fr -t pdf -l 50 -n 20 -o resultats -f rapport.html
```
Cherche les PDF publics indexés et en extrait les métadonnées (auteurs, logiciels, parfois noms d'utilisateurs internes).

### Shodan - moteur de recherche d'objets/services connectés
```bash
shodan init <clé_API>
shodan host <IP>
shodan search cible-exemple.fr
```

### HTTrack - clonage de site
```bash
httrack https://cible-exemple.fr -O ~/sites_copies/cible
```
Permet d'explorer la structure complète d'un site hors ligne.

## Reconnaissance active

### Découverte d'hôtes sur le réseau local
```bash
fping -a -g 192.168.1.0/24 2>/dev/null
nmap -sn 192.168.1.0/24
```

### Scan de ports et services (nmap)
```bash
nmap -sV 192.168.1.X                    # détection de version de service
nmap -sT -p- -Pn 192.168.1.X            # scan TCP connect, tous les ports
sudo nmap -sS -p- -Pn 192.168.1.X       # scan SYN (furtif, nécessite root)
sudo nmap -sU 192.168.1.X               # scan UDP
sudo nmap -sX 192.168.1.X               # scan Xmas
sudo nmap -sF 192.168.1.X               # scan FIN
sudo nmap -sN 192.168.1.X               # scan Null
sudo nmap -O 192.168.1.X                # détection d'OS
```

### Scripts NSE ciblés (énumération SMB)
```bash
nmap --script smb-os-discovery -p 445 192.168.1.X
nmap --script smb-enum-shares,smb-enum-users -p 445 192.168.1.X
nmap --script smb-vuln-ms17-010 -p 445 192.168.1.X -v   # test de la faille EternalBlue
nmap --script vuln -p 445 192.168.1.X
nmap --script banner -p 135,139,445,5357 192.168.1.X
```

### Vérification manuelle de bannière
```bash
telnet 192.168.1.X 445
```

## Enseignements clés
- La reconnaissance passive ne touche jamais la cible directement — tout repose sur
  des informations déjà publiques (DNS, certificats, moteurs de recherche).
- `crtsh` via theHarvester est redoutable pour découvrir des sous-domaines qu'on
  ne trouverait jamais autrement, via les certificats SSL publiquement journalisés
  (Certificate Transparency).
- Un simple scan nmap `-sV` + scripts NSE ciblés (`smb-vuln-ms17-010`) permet de
  savoir en quelques secondes si une machine Windows est vulnérable à une faille
  critique connue (EternalBlue, origine de WannaCry).
- Avant toute reconnaissance active (scan de ports), s'assurer d'avoir
  l'autorisation d'agir sur la cible — ici, uniquement testé sur mon propre
  réseau local et ma machine de lab.
