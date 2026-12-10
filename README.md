# TP2 - Déploiement de Vaultwarden avec Docker sous WSL2

**Auteur :** Youcef Yousfi - STRI 5A, UPSSITECH  
**Enseignant :** Fabrice Crasnier  
**UE :** Internet des objets

## Objectif

Ce dépôt documente le déploiement d'un gestionnaire de mots de passe Vaultwarden sur un PC Windows 11. Vaultwarden et le reverse proxy Caddy sont exécutés dans Docker Engine sous Ubuntu 24.04 avec WSL2. Un iPhone se connecte au service par un point d'accès Wi-Fi créé par Windows.

La connexion est protégée par HTTPS au moyen d'une autorité de certification créée pour le TP. Les secrets du coffre sont chiffrés côté client avant d'être stockés dans la base du serveur.

## Documents fournis

- [Documentation administrateur](ADMINISTRATION.md) : installation, architecture, déploiement, tests, durcissement, sauvegarde et nettoyage.
- [Documentation utilisateur](UTILISATEUR.md) : installation du certificat, configuration de Bitwarden et utilisation du coffre.
- [Réponses aux questions](REPONSES_QUESTIONS.md) : réponses aux sept questions de l'énoncé.

## Architecture

```mermaid
flowchart LR
    I["iPhone<br/>Bitwarden et Safari"] -->|"Wi-Fi privé<br/>HTTPS 443"| W["Point d'accès Windows<br/>192.168.137.1"]
    W -->|"portproxy TCP 443"| U["Ubuntu WSL2<br/>IP interne variable"]
    U --> C["Caddy<br/>Terminaison TLS"]
    C -->|"HTTP 80<br/>réseau Docker interne"| V["Vaultwarden"]
    V --> D[("SQLite<br/>données chiffrées")]
```

## Résultats obtenus

- Docker Engine et Docker Compose fonctionnels sans Docker Desktop.
- Vaultwarden et Caddy démarrés avec Docker Compose.
- Certificat serveur valide pour `192.168.137.1`.
- Réponse HTTPS locale : `HTTP/2 200`.
- Accès à Vaultwarden depuis Safari et l'application Bitwarden sur l'iPhone.
- Synchronisation validée dans les deux sens entre le coffre Web et l'iPhone.
- Vérification dans SQLite : noms, identifiants et mots de passe non lisibles en clair.

## Sécurité du dépôt

Ce dépôt ne contient volontairement aucun secret. Ne doivent jamais être publiés :

- `.env` et le jeton d'administration ;
- `ca.key` et `server.key` ;
- le dossier `vw-data/` et sa base SQLite ;
- les mots de passe et les données personnelles utilisés pendant les tests.

Les valeurs sensibles montrées dans la documentation sont fictives ou remplacées par des variables telles que `<IP_WSL>`.
