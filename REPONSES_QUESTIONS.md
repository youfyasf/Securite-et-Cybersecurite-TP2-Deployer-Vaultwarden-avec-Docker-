# Réponses aux questions - TP2 Vaultwarden

## Question 1

**Pourquoi l'ajout de l'utilisateur au groupe Docker équivaut-il, du point de vue de la sécurité, à lui donner les droits root ?**

Le démon Docker fonctionne avec les privilèges root. Un membre du groupe `docker` peut démarrer un conteneur privilégié, monter le système de fichiers de l'hôte dans ce conteneur et modifier des fichiers appartenant à root. L'accès au socket Docker permet donc, en pratique, d'obtenir un contrôle équivalent à celui de root. L'appartenance à ce groupe doit être limitée aux utilisateurs de confiance.

## Question 2

**Quel mécanisme Windows attribue l'adresse du téléphone et réalise le NAT vers Internet ? Le téléphone peut-il joindre les autres machines du réseau de l'établissement ?**

Windows utilise le partage de connexion Internet, ou ICS. Il fournit un service DHCP au smartphone et réalise une traduction d'adresses NAT entre le réseau privé du point d'accès, ici `192.168.137.0/24`, et la connexion Internet du PC. Le réseau `192.168.137.0/24` est isolé derrière le PC. Les machines du réseau de l'établissement ne voient que l'adresse du PC et ne peuvent pas ouvrir de connexion vers le téléphone. Le téléphone peut en revanche initier des connexions sortantes vers ce réseau, traduites par le NAT avec l'adresse du PC, sauf si le pare-feu ou le réseau de l'établissement les bloque. Il ne fait donc pas directement partie du réseau de l'établissement.

## Question 3

**Que se passerait-il si `ca.key` fuitait ? Pourquoi le jeton administrateur est-il stocké sous forme de hash Argon2 plutôt qu'en clair ?**

La fuite de `ca.key` permettrait à un attaquant de signer de faux certificats reconnus par tous les appareils ayant installé cette autorité. Il pourrait alors usurper le serveur ou mener une attaque de l'homme du milieu. La clé doit donc rester hors des conteneurs et ne jamais être transmise au téléphone.

Le jeton administrateur est stocké sous forme de hash Argon2 afin que sa valeur originale ne soit pas directement révélée si le fichier de configuration fuit. Argon2 est volontairement coûteux en temps et en mémoire, ce qui ralentit les tentatives de recherche par force brute. Un mot de passe robuste reste nécessaire.

## Question 4

**Comparer les deux méthodes d'exposition de WSL. Quelle règle de pare-feu s'applique dans chaque cas et pourquoi n'ouvrir que le port 443 ?**

En mode miroir, WSL partage les interfaces réseau de Windows. Le trafic entrant vers WSL est alors contrôlé par le pare-feu Hyper-V et une règle `New-NetFirewallHyperVRule` autorise le port 443.

En mode NAT classique, WSL utilise une adresse interne. Windows doit écouter sur `192.168.137.1:443` et rediriger le trafic vers l'adresse WSL au moyen de `netsh interface portproxy`. Une règle du pare-feu Windows créée avec `New-NetFirewallRule` autorise le port TCP 443.

Seul le port 443 est ouvert afin de réduire la surface d'attaque. Vaultwarden n'est jamais publié directement sur son port 80 : Caddy est l'unique point d'entrée et impose HTTPS.

Dans l'installation réalisée, le mode miroir ne reprenait pas l'interface Wi-Fi Direct du point d'accès. La méthode NAT avec redirection a donc été retenue.

## Question 5

**Quel pouvoir donne l'installation d'une autorité racine sur un téléphone ? Quelles précautions prendre en entreprise ?**

Le détenteur de la clé privée de cette autorité peut créer des certificats que le téléphone considérera comme fiables. Si le trafic peut être redirigé vers un équipement contrôlé par ce détenteur, il devient possible d'intercepter ou de modifier des connexions TLS. L'autorité du TP n'a pas de contrainte de noms : elle peut signer un certificat pour n'importe quel site, par exemple une banque ou une messagerie, et pas seulement pour `192.168.137.1`.

En entreprise, il faut utiliser une autorité dédiée, protéger sa clé dans un équipement adapté, limiter les usages autorisés, définir des contraintes de noms, distribuer les certificats par une solution MDM, journaliser les opérations et prévoir la révocation ou le retrait du profil. L'autorité temporaire du TP doit être supprimée après utilisation.

## Question 6

**Que contient le champ `name` ? Que peut apprendre l'administrateur du serveur sur les secrets ?**

La requête SQLite a montré que le champ `name` contient une valeur chiffrée commençant par `2.` et non le nom lisible de l'élément. Le champ `data`, qui contient notamment le nom d'utilisateur et le mot de passe, est également chiffré côté client avant son envoi au serveur.

L'administrateur ne peut donc pas lire les noms, mots de passe, URI ou notes. Il peut néanmoins observer certaines métadonnées : existence et nombre d'éléments, taille des enregistrements, compte propriétaire, dates de création ou de modification, adresses IP de connexion et fréquence des accès selon les journaux disponibles.

Extrait observé :

```text
2.oEhq...|...|...|{"password":"2.XRtX..."
2.CZjB...|...|...|{"password":"2.U9o3..."
```

Ces valeurs ne révèlent pas les deux identifiants fictifs créés pendant le test.

## Question 7

**Que voit un camarade qui capture le trafic sur le point d'accès ? Que se passe-t-il s'il obtient `ca.key` ?**

Sans la clé privée de l'autorité, la capture montre principalement les adresses IP, le port 443, les tailles, les horaires et le volume des échanges. Le contenu applicatif, les identifiants et les mots de passe restent protégés par TLS. Même le serveur stocke les secrets du coffre sous forme chiffrée par le client.

Si l'attaquant obtient `ca.key`, il peut signer un faux certificat accepté par le téléphone qui fait confiance à cette autorité. En contrôlant également le trajet réseau, il peut réaliser une attaque de l'homme du milieu et déchiffrer le trafic TLS. Cette compromission n'annule cependant pas automatiquement le chiffrement de bout en bout du coffre : les secrets restent chiffrés par le client. L'attaquant obtient toutefois les jetons de session et le hash d'authentification envoyé à la connexion. Il peut surtout servir au navigateur une version modifiée du coffre Web, dont le code JavaScript capturerait le mot de passe maître avant le chiffrement. Le risque de vol de tout le coffre est donc majeur.
