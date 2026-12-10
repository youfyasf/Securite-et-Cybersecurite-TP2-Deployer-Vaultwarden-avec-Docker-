# Documentation administrateur - Vaultwarden sous WSL2

## 1. Périmètre

Cette documentation décrit le déploiement d'un serveur Vaultwarden sur Windows 11 avec Ubuntu 24.04 sous WSL2. Docker Engine est installé directement dans Ubuntu. Caddy publie uniquement le port HTTPS 443 et transmet les requêtes à Vaultwarden sur le réseau interne Docker.

### Architecture déployée

```mermaid
flowchart LR
    subgraph HOTSPOT["Réseau du point d'accès 192.168.137.0/24"]
        PHONE["iPhone<br/>192.168.137.x<br/>Bitwarden et Safari"]
    end

    subgraph WIN["Windows 11"]
        ICS["ICS<br/>DHCP et NAT"]
        PP["portproxy<br/>192.168.137.1:443"]
        FW["Pare-feu Windows<br/>TCP 443 entrant"]
        subgraph WSL["Ubuntu 24.04 WSL2 - IP interne variable"]
            PKI[("~/TP2/pki<br/>ca.key hors conteneur")]
            subgraph DOCKER["Docker Compose - réseau interne"]
                CADDY["caddy<br/>port publié 443"]
                VW["vaultwarden<br/>port 80 non publié"]
                DB[("vw-data<br/>db.sqlite3")]
            end
        end
    end

    PHONE -->|"HTTPS 443"| FW --> PP -->|"TCP 443"| CADDY
    CADDY -->|"HTTP 80"| VW --> DB
    ICS -.->|"adresse IP"| PHONE
    PKI -.->|"signe server.crt"| CADDY
```

Seul Caddy publie un port. La clé de l'autorité reste dans `~/TP2/pki`, hors de tout conteneur.

## 2. Prérequis

- Windows 11 avec WSL2 et la virtualisation activée ;
- Ubuntu 24.04 sous WSL2 ;
- Docker Engine, Docker Compose et OpenSSL ;
- droits administrateur Windows pour le pare-feu et la redirection de port ;
- un smartphone compatible avec l'application Bitwarden.

Vérifications réalisées dans PowerShell :

```powershell
wsl --install -d Ubuntu-24.04
wsl --update
wsl -l -v
```

La colonne `VERSION` doit afficher `2`.

Dans Ubuntu, systemd doit être activé :

```bash
cat /etc/wsl.conf
```

```ini
[boot]
systemd=true
```

Si ces lignes sont absentes, les ajouter puis exécuter `wsl --shutdown` dans PowerShell.

Vérifications réalisées dans Ubuntu :

```bash
docker --version
docker compose version
openssl version
curl --version
docker run --rm hello-world
```

## 3. Installation de Docker Engine dans Ubuntu

Docker Desktop doit être arrêté afin d'éviter un conflit avec le moteur installé directement dans Ubuntu.

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list >/dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker "$USER"
```

Après fermeture et réouverture du terminal :

```bash
docker run --rm hello-world
docker compose version
```

## 4. Création du réseau Wi-Fi privé

Dans **Paramètres > Réseau et Internet > Point d'accès sans fil mobile** :

1. partager la connexion Wi-Fi active ;
2. donner au réseau un nom tel que `TP-VW-YOUSFI` ;
3. utiliser un mot de passe d'au moins 12 caractères ;
4. désactiver l'économie d'énergie ;
5. activer le point d'accès et y connecter l'iPhone.

La commande `ipconfig` a confirmé l'adresse du point d'accès Windows :

```text
Adresse IPv4 : 192.168.137.1
Masque       : 255.255.255.0
```

Windows utilise ICS pour fournir DHCP et NAT au smartphone.

## 5. Création de la mini-PKI

L'autorité est conservée séparément du projet Docker :

```bash
mkdir -p ~/TP2/pki
cd ~/TP2/pki
chmod 700 ~/TP2/pki

openssl req -x509 -newkey rsa:4096 -sha256 -days 365 -nodes \
  -keyout ca.key -out ca.crt \
  -subj "/CN=CA TP Vaultwarden - YOUSFI Youcef" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign"
chmod 600 ca.key
```

Création du certificat serveur :

```bash
openssl req -newkey rsa:2048 -nodes \
  -keyout server.key -out server.csr \
  -subj "/CN=192.168.137.1"

cat > server.ext <<'EOF'
basicConstraints=CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=IP:192.168.137.1,IP:127.0.0.1,DNS:localhost
EOF

openssl x509 -req -in server.csr \
  -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out server.crt -days 365 -sha256 -extfile server.ext

chmod 600 server.key
openssl verify -CAfile ca.crt server.crt
openssl x509 -in server.crt -noout -text | grep -A1 "Subject Alternative Name"
```

Résultat obtenu :

```text
server.crt: OK
Subject Alternative Name:
IP Address:192.168.137.1, IP Address:127.0.0.1, DNS:localhost
```

La clé `ca.key` ne doit jamais être copiée dans le projet Docker ni transmise au téléphone.

Chaîne de confiance obtenue :

```mermaid
flowchart TD
    CAKEY[("ca.key<br/>reste dans ~/TP2/pki")] --> CA["ca.crt<br/>CA TP Vaultwarden - YOUSFI Youcef"]
    CA -->|"signe"| SRV["server.crt<br/>SAN : 192.168.137.1, 127.0.0.1, localhost"]
    SRV --> CADDY["Caddy<br/>présente server.crt"]
    CA -->|"copie publique uniquement"| IOS["iPhone<br/>profil installé et confiance totale"]
    IOS -->|"vérifie le certificat présenté"| CADDY
```

## 6. Préparation de Vaultwarden

```bash
mkdir -p ~/TP2/vaultwarden/certs
cp ~/TP2/pki/server.crt ~/TP2/pki/server.key ~/TP2/vaultwarden/certs/
cd ~/TP2/vaultwarden
```

### 6.1 Jeton administrateur

```bash
docker run --rm -it vaultwarden/server:latest /vaultwarden hash
```

Le mot de passe administrateur est saisi deux fois. La ligne obtenue est placée dans `.env`, guillemets simples compris :

```dotenv
ADMIN_TOKEN='$argon2id$VALEUR_NON_PUBLIEE'
```

```bash
chmod 600 .env
```

### 6.2 Caddyfile

```caddyfile
{
    default_sni 192.168.137.1
}

https://192.168.137.1, https://localhost {
    tls /certs/server.crt /certs/server.key
    reverse_proxy vaultwarden:80
}
```

### 6.3 docker-compose.yml

```yaml
services:
  vaultwarden:
    image: vaultwarden/server:latest
    container_name: vaultwarden
    restart: unless-stopped
    environment:
      DOMAIN: "https://192.168.137.1"
      SIGNUPS_ALLOWED: "true"
      ADMIN_TOKEN: ${ADMIN_TOKEN}
    volumes:
      - ./vw-data:/data

  caddy:
    image: caddy:2
    container_name: caddy
    restart: unless-stopped
    ports:
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - ./certs:/certs:ro
      - ./caddy-data:/data
    depends_on:
      - vaultwarden
```

Vaultwarden ne publie pas directement son port 80. Seul Caddy publie le port 443.

## 7. Démarrage et validation locale

```bash
docker compose config --quiet
docker compose up -d
docker compose ps
docker compose logs --tail 30 vaultwarden
docker compose logs --tail 30 caddy
curl --cacert ~/TP2/pki/ca.crt -I https://localhost
```

Résultats obtenus :

```text
vaultwarden : healthy
caddy       : Up
HTTP/2 200
```

L'accès local est disponible à `https://localhost`. Le panneau d'administration se trouve à `https://localhost/admin`.

## 8. Exposition du service au smartphone

### 8.1 Choix de la méthode

La méthode A, mode réseau WSL miroir, a d'abord été essayée. Fichier `C:\Users\yousfi\.wslconfig` :

```ini
[wsl2]
networkingMode=mirrored
```

Puis dans PowerShell administrateur :

```powershell
wsl --shutdown
New-NetFirewallHyperVRule -Name "TP-VW-443" -DisplayName "TP Vaultwarden 443" `
  -Direction Inbound -VMCreatorId '{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}' `
  -Protocol TCP -LocalPorts 443
```

Dans l'environnement testé, `ip addr` dans WSL montrait l'adresse de la Livebox mais pas l'interface Wi-Fi Direct `192.168.137.1`. La ligne `networkingMode=mirrored` a donc été retirée de `.wslconfig`, WSL a été redémarré avec `wsl --shutdown`, et la méthode B, NAT avec redirection de port, a été retenue.

L'adresse WSL est obtenue avec :

```bash
hostname -I
```

Il faut retenir la première adresse, notée `<IP_WSL>`, et non les adresses des ponts Docker `172.17.0.1` et `172.18.0.1`.

Dans PowerShell administrateur :

```powershell
netsh interface portproxy add v4tov4 listenaddress=192.168.137.1 listenport=443 connectaddress=<IP_WSL> connectport=443

New-NetFirewallRule -DisplayName "TP Vaultwarden 443 NAT" `
  -Direction Inbound -Protocol TCP -LocalPort 443 -Action Allow

netsh interface portproxy show all
Test-NetConnection 192.168.137.1 -Port 443
```

Résultat obtenu :

```text
TcpTestSucceeded : True
```

L'adresse WSL peut changer après `wsl --shutdown`. Dans ce cas, supprimer puis recréer la redirection :

```powershell
netsh interface portproxy delete v4tov4 listenaddress=192.168.137.1 listenport=443
```

Puis reprendre l'adresse courante fournie par `hostname -I`.

## 9. Installation de l'autorité sur iOS

Seul `ca.crt` est copié vers Windows puis transféré à l'iPhone :

```bash
cp ~/TP2/pki/ca.crt /mnt/c/Users/yousfi/Desktop/ca-tp-vaultwarden.crt
```

Sur iOS :

1. ouvrir le fichier ;
2. installer le profil dans **Réglages > Général > VPN et gestion de l'appareil** ;
3. activer la confiance totale dans **Réglages > Général > Informations > Réglages des certificats**.

Le test `https://192.168.137.1` dans Safari a ouvert Vaultwarden sans erreur de certificat.

## 10. Vérifications fonctionnelles et de sécurité

La synchronisation a été validée dans les deux sens :

- création d'un identifiant fictif dans le coffre Web puis apparition sur l'iPhone ;
- création de `Test créé sur l'iPhone` dans l'application puis apparition dans le coffre Web.

Inspection de la base :

```bash
sudo apt install -y sqlite3
sudo sqlite3 ~/TP2/vaultwarden/vw-data/db.sqlite3 \
  "SELECT name, substr(data,1,60) FROM ciphers;"
```

Les champs observés commencent par `2.` et restent illisibles : les noms, identifiants et mots de passe ne sont pas stockés en clair.

Vérification de la chaîne de certificats :

```bash
openssl s_client -connect 192.168.137.1:443 \
  -CAfile ~/TP2/pki/ca.crt </dev/null | \
  grep -E "subject|issuer|Verify return code"
```

Le code attendu est `Verify return code: 0 (ok)`.

## 11. Durcissement final

Après création des comptes nécessaires, remplacer dans `docker-compose.yml` :

```yaml
SIGNUPS_ALLOWED: "false"
```

Puis appliquer :

```bash
docker compose up -d
```

Une tentative de création d'un nouveau compte doit alors être refusée.

## 12. Sauvegarde

```bash
cd ~/TP2/vaultwarden
docker compose stop
sudo tar czf ~/TP2/vw-backup.tgz -C ~/TP2/vaultwarden vw-data
docker compose start
```

La sauvegarde contient les données chiffrées du coffre. Elle doit néanmoins être protégée contre la copie et la modification.

## 13. Arrêt et nettoyage

Arrêt de la pile :

```bash
cd ~/TP2/vaultwarden
docker compose down
```

Dans PowerShell administrateur :

```powershell
# Méthode B retenue
netsh interface portproxy delete v4tov4 listenaddress=192.168.137.1 listenport=443
Remove-NetFirewallRule -DisplayName "TP Vaultwarden 443 NAT"

# Règle créée lors de l'essai de la méthode A
Remove-NetFirewallHyperVRule -Name "TP-VW-443"
```

Sur Windows :

- désactiver le point d'accès sans fil mobile ;
- vérifier que `networkingMode=mirrored` ne figure plus dans `.wslconfig`.

Sur l'iPhone :

- supprimer le serveur auto-hébergé de Bitwarden ;
- supprimer le profil `CA TP Vaultwarden - YOUSFI Youcef` ;
- oublier le réseau Wi-Fi `TP-VW-YOUSFI`.

## 14. Incidents rencontrés

| Incident | Cause | Correction |
|---|---|---|
| Safari ne trouvait pas le serveur | L'iPhone avait initialement été utilisé comme point d'accès | Création du point d'accès sur Windows, conformément à l'énoncé |
| Le mode miroir ne publiait pas le service sur `192.168.137.1` | L'interface Wi-Fi Direct n'apparaissait pas dans WSL | Utilisation de `portproxy` avec l'adresse NAT de WSL |
| `Test-NetConnection` échouait avant la redirection | Aucun service Windows n'écoutait sur l'adresse du point d'accès | Redirection TCP 443 vers Caddy dans WSL |
| Le service n'est plus joignable après un redémarrage | `IP_WSL` a changé après `wsl --shutdown` | Supprimer et recréer la règle `portproxy` avec la nouvelle adresse |

## 15. Fichiers à exclure d'un dépôt Git

```gitignore
.env
pki/ca.key
certs/server.key
vw-data/
caddy-data/
*.db
*.sqlite3
*.srl
vw-backup.tgz
```
