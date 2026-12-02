# 04 - Ingénierie sociale

## Objectif
Explorer le facteur humain comme vecteur d'attaque : interception de trafic en
clair, usurpation d'identité, et automatisation de campagnes de phishing avec
le Social-Engineer Toolkit (SET).

## Sniffing réseau (Wireshark / tshark)

### Capture et analyse d'une négociation SMB
```bash
sudo tshark -i any -f "host 192.168.1.X" -w capture_smb.pcap
tshark -r capture_smb.pcap
sudo tshark -r capture_smb.pcap -V -Y "frame.number==19"
```
Une capture sur une cible Windows pendant un scan nmap révèle en clair le
hostname, le groupe de travail, le dialecte SMB négocié, et le challenge NTLM
— autant d'informations qu'un attaquant récupère sans aucune authentification.

### Interception de credentials FTP en clair
```bash
sudo tshark -i lo -f "port 21" -w capture_ftp.pcap
sudo tshark -r capture_ftp.pcap -Y "ftp"
```
Le protocole FTP classique transmet `USER` et `PASS` sans aucun chiffrement :
visibles en clair dans la capture. Illustre pourquoi FTP doit être remplacé
par SFTP/FTPS dès qu'une authentification est en jeu.

### MAC flooding (macof)
```bash
sudo apt install dsniff -y
which macof
```
Principe : saturer la table CAM d'un switch avec de fausses adresses MAC pour
le forcer à agir comme un hub (diffusion à tous les ports) plutôt qu'à
commuter intelligemment — ce qui permettrait d'intercepter du trafic qui ne
nous est normalement pas destiné. **Non testé en conditions réelles** : les
pilotes Wi-Fi modernes bloquent le spoofing MAC nécessaire à cette attaque,
et le test n'a de sens que sur un réseau filaire dédié.

## Usurpation d'identité email (spoofing SMTP)

### Mise en place d'un serveur local
```bash
sudo apt install postfix mailutils -y   # configuration "Local only"
sudo systemctl start postfix
```

### Envoi manuel d'un email usurpé
```bash
nc localhost 25
HELO test
MAIL FROM: <pdg@monentreprise.test>
RCPT TO: <moi@localhost>
DATA
From: "Le Directeur General" <pdg@monentreprise.test>
Subject: Urgent - Action requise
...
.
QUIT
```
Le protocole SMTP n'intègre aucune vérification d'identité de l'expéditeur :
n'importe qui peut déclarer être n'importe qui dans l'en-tête `From:`. C'est
la base technique de toutes les attaques de type "fraude au président".

**Contre-mesures réelles** : SPF (liste des serveurs autorisés à émettre pour
un domaine), DKIM (signature cryptographique du message), DMARC (politique
appliquée en cas d'échec SPF/DKIM).

## Social-Engineer Toolkit (SET)

### Installation (hors dépôts Ubuntu)
```bash
git clone https://github.com/trustedsec/social-engineer-toolkit/ setoolkit
cd setoolkit
pip3 install -r requirements.txt --break-system-packages
sudo python3 setup.py install
sudo ./setoolkit
```

### Credential Harvester
Clone une page de connexion réelle (ex: Google), intercepte tout ce qui est
soumis dans le formulaire. Testé avec succès en local : les identifiants
saisis apparaissent en clair dans le terminal SET dès la soumission.

### Mass Mailer Attack
Automatise l'envoi d'un email usurpé (From falsifié, priorité haute pour créer
un sentiment d'urgence) via un relais SMTP — reproduit en quelques questions
ce qu'on a fait "à la main" avec `nc` plus haut.

### Java Applet Attack Method (obsolète, documenté pour compréhension)
Clone un site (ex: trustedsec.com) et y injecte un faux certificat Java pour
délivrer un payload Metasploit si la victime autorise l'exécution de l'applet.
**Techniquement mort depuis 2016** : tous les navigateurs modernes ont retiré
le support des plugins Java (NPAPI).

Trois bugs rencontrés en tentant de la faire fonctionner malgré tout, bon
exemple de code legacy mal maintenu :
1. `METASPLOIT_PATH` mal configuré dans `/etc/setoolkit/set.config` (pointait
   vers un chemin inexistant) → corrigé en pointant vers le binaire snap.
2. `import thread` (Python 2) non protégé par un fallback `_thread` dans
   `src/html/spawn.py` → ligne buguée supprimée (import déjà fait plus haut
   dans le fichier).
3. `pyinjector.binary` absent du dépôt (probablement retiré par TrustedSec,
   signalé comme malware par les antivirus) → contourné en générant le
   payload directement avec `msfvenom` et en l'import via "Import your own
   executable".
4. Bug final non résolu : erreur `multiprocessing`/`freeze_support` liée à une
   version de Python trop récente (3.14) pour ce code jamais mis à jour.

## Enseignements clés
- La majorité des attaques de phishing réussies n'exploitent **aucune faille
  technique** — juste la confiance visuelle et l'urgence psychologique.
- Un outil "clé en main" comme SET democratise ces attaques : zéro compétence
  en programmation n'est nécessaire pour les mener.
- Les outils de sécurité open-source vieillissent mal : SET cumule plusieurs
  incompatibilités avec les versions récentes de Python, ce qui est en soi une
  leçon utile sur la maintenance logicielle à long terme.
- Toujours tester avec des identifiants fictifs, même en local — une bonne
  habitude à conserver par réflexe, pas seulement en environnement réel.
