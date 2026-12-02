# 02 - Scan actif

## Objectif
Une fois la cible identifiée (reconnaissance passive), cartographier précisément
son infrastructure réseau en interagissant directement avec elle : hôtes actifs,
ports ouverts, services, version d'OS, vulnérabilités connues.

## Concepts théoriques

### Le three-way handshake TCP
Toute connexion TCP s'établit en 3 échanges :
1. **SYN** — le client propose d'ouvrir une connexion
2. **SYN-ACK** — le serveur accepte et renvoie son propre SYN
3. **ACK** — le client confirme

Comprendre ce mécanisme explique pourquoi certains scans nmap (`-sS`, scan SYN)
n'envoient jamais le ACK final : la connexion n'est jamais complètement établie,
ce qui la rend plus discrète (moins de traces dans les logs applicatifs) tout en
révélant si le port est ouvert (réponse SYN-ACK) ou fermé (réponse RST).

### Sous-réseaux et segmentation
Un masque de sous-réseau (ex: `/24` = `255.255.255.0`) détermine combien
d'adresses IP appartiennent au même réseau local. Scanner `192.168.1.0/24`
couvre les 254 adresses possibles de ce segment.

## Découverte d'hôtes sur le réseau local
```bash
fping -a -g 192.168.1.0/24 2>/dev/null
nmap -sn 192.168.1.0/24          # ping scan, liste les hôtes actifs sans scanner leurs ports
```

## Scan de ports et détection de services
```bash
nmap -sV 192.168.1.X             # détection de version de service sur les ports ouverts
nmap -sT -p- -Pn 192.168.1.X     # scan TCP connect complet (handshake entier), tous les ports
sudo nmap -sS -p- -Pn 192.168.1.X  # scan SYN ("furtif"), nécessite les droits root
```

## Scans alternatifs (évasion de pare-feu / IDS)
```bash
sudo nmap -sU 192.168.1.X        # scan UDP
sudo nmap -sX 192.168.1.X        # scan Xmas (flags FIN+PSH+URG) 
sudo nmap -sF 192.168.1.X        # scan FIN
sudo nmap -sN 192.168.1.X        # scan Null (aucun flag)
```
Ces scans exploitent des comportements non-standards de la pile TCP : un port
fermé doit répondre par un RST même à un paquet "anormal", alors qu'un port
ouvert l'ignore silencieusement — ce qui permet de déduire son état sans jamais
compléter de connexion.

## Détection d'OS
```bash
sudo nmap -O 192.168.1.X          # tente d'identifier le système d'exploitation
                                   # via les particularités de sa pile TCP/IP
```

## Scripts NSE (Nmap Scripting Engine)
```bash
nmap --script banner -p 135,139,445,5357 192.168.1.X      # récupère les bannières de service
nmap --script smb-os-discovery -p 445 192.168.1.X         # infos système via SMB
nmap --script smb-enum-shares,smb-enum-users -p 445 192.168.1.X  # partages/utilisateurs SMB
nmap --script vuln -p 445 192.168.1.X                     # scan générique de vulnérabilités connues
nmap --script smb-vuln-ms17-010 -p 445 192.168.1.X -v     # test de la faille EternalBlue (MS17-010)
```

## Vérification manuelle
```bash
telnet 192.168.1.X 445            # connexion brute pour observer une bannière/réponse de service
```

## Enseignements clés
- Le scan `-sS` (SYN) est le compromis standard en pentest : rapide, relativement
  discret, et ne nécessite pas d'établir de connexion complète.
- Les scans "exotiques" (`-sX`, `-sF`, `-sN`) sont surtout utiles contre des
  pare-feux mal configurés qui filtrent le SYN mais laissent passer d'autres
  combinaisons de flags — en pratique, de moins en moins efficaces contre des
  systèmes modernes correctement durcis.
- Les scripts NSE transforment nmap en véritable outil d'audit : en une seule
  commande (`smb-vuln-ms17-010`), on peut confirmer la présence d'une faille
  critique connue (ici, celle exploitée par WannaCry en 2017) sans avoir besoin
  d'un framework d'exploitation séparé pour la détection.
- Toujours combiner plusieurs techniques de scan : un port peut apparaître
  "filtered" avec un type de scan et révéler son vrai état avec un autre.
