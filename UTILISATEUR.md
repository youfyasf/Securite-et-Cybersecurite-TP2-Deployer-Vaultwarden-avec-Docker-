# Guide utilisateur - Coffre Vaultwarden

## 1. Objet du service

Vaultwarden permet d'enregistrer des identifiants et des mots de passe dans un coffre chiffré. Le serveur du TP est accessible uniquement depuis le réseau Wi-Fi privé créé par le PC.

L'application utilisée sur l'iPhone est **Bitwarden**, publiée par **Bitwarden Inc.**

### Parcours de mise en service

```mermaid
flowchart TD
    A["Recevoir de l'administrateur :<br/>Wi-Fi, adresse, ca-tp-vaultwarden.crt"] --> B["Installer le profil de l'autorité"]
    B --> C["Activer la confiance totale"]
    C --> D["Se connecter au Wi-Fi TP-VW-YOUSFI"]
    D --> E{"Safari ouvre<br/>https://192.168.137.1<br/>sans alerte ?"}
    E -->|"Non"| F["Voir la section Dépannage"]
    F --> E
    E -->|"Oui"| G["Bitwarden : serveur Auto-hébergé<br/>https://192.168.137.1"]
    G --> H["Connexion au compte Vaultwarden"]
    H --> I["Ajouter des identifiants et synchroniser"]
```

## 2. Prérequis fournis par l'administrateur

L'utilisateur doit recevoir :

- le nom et le mot de passe du réseau Wi-Fi privé ;
- l'adresse du serveur : `https://192.168.137.1` ;
- le certificat public `ca-tp-vaultwarden.crt` ;
- les identifiants de son compte Vaultwarden.

La clé privée `ca.key` ne doit jamais être communiquée.

## 3. Installer l'autorité de certification sur l'iPhone

1. Ouvrir le fichier `ca-tp-vaultwarden.crt`.
2. Accepter le téléchargement du profil.
3. Ouvrir **Réglages > Profil téléchargé**, ou **Réglages > Général > VPN et gestion de l'appareil**.
4. Sélectionner **CA TP Vaultwarden - YOUSFI Youcef**.
5. Appuyer sur **Installer**, saisir le code de l'iPhone et confirmer.
6. Ouvrir **Réglages > Général > Informations > Réglages de confiance des certificats**.
7. Activer la confiance totale pour cette autorité et confirmer l'avertissement.

Cette opération autorise l'iPhone à reconnaître le certificat HTTPS du serveur. Elle doit être réalisée uniquement avec un certificat transmis par l'administrateur du TP.

Sur Android, le chemin équivalent est généralement **Paramètres > Sécurité et confidentialité > Autres paramètres de sécurité > Installer depuis l'espace de stockage > Certificat CA**. Il peut varier selon le constructeur.

## 4. Se connecter au réseau du TP

1. Ouvrir **Réglages > Wi-Fi**.
2. Se connecter au réseau `TP-VW-YOUSFI`.
3. Saisir le mot de passe Wi-Fi communiqué par l'administrateur.

Le PC doit avoir activé son point d'accès sans fil mobile et le serveur Vaultwarden doit être démarré.

## 5. Tester le serveur dans Safari

Ouvrir :

```text
https://192.168.137.1
```

La page Vaultwarden doit apparaître sans alerte de certificat. En cas d'alerte, vérifier que la confiance totale a bien été activée pour l'autorité.

## 6. Configurer l'application Bitwarden

1. Installer **Bitwarden** depuis l'App Store.
2. Sur l'écran de connexion, ouvrir le sélecteur de serveur ou de région.
3. Choisir **Auto-hébergé** ou **Self-hosted**.
4. Saisir l'adresse :

```text
https://192.168.137.1
```

5. Enregistrer cette configuration.
6. Se connecter avec l'adresse électronique et le mot de passe du compte Vaultwarden.

Ce compte est hébergé sur le serveur du TP. Il ne faut pas créer un compte sur le service public `bitwarden.com`.

## 7. Utiliser le coffre

Pour ajouter un identifiant fictif :

1. ouvrir le coffre ;
2. appuyer sur **Ajouter** ;
3. choisir **Identifiant** ;
4. renseigner un nom, un nom d'utilisateur, un mot de passe et éventuellement une URI ;
5. enregistrer.

Les champs **Clé d'authentification**, **Dossier** et **Notes** sont facultatifs. Pour les essais du TP, aucune donnée personnelle réelle ne doit être saisie.

## 8. Vérifier la synchronisation

1. Créer un identifiant fictif dans l'application sur l'iPhone.
2. Sur le PC qui héberge le serveur, ouvrir `https://localhost`. Depuis un autre appareil du réseau du TP, utiliser `https://192.168.137.1`.
3. Se connecter avec le même compte utilisateur.
4. Actualiser le coffre.

L'élément créé sur l'iPhone doit apparaître sur le PC. Inversement, un élément créé sur le PC doit apparaître dans l'application après synchronisation.

## 9. Différence entre compte utilisateur et administration

- `https://192.168.137.1`, ou `https://localhost` sur le PC serveur : coffre de l'utilisateur ;
- `https://localhost/admin` : panneau d'administration du serveur, réservé à l'administrateur.

Le mot de passe du compte utilisateur ne doit pas être confondu avec le mot de passe du jeton administrateur.

## 10. Dépannage

| Problème | Vérification |
|---|---|
| Le serveur est introuvable | Vérifier la connexion au Wi-Fi `TP-VW-YOUSFI` et l'adresse `192.168.137.1` |
| Alerte de certificat | Vérifier l'installation du profil et l'activation de la confiance totale |
| Connexion refusée dans Bitwarden | Vérifier que le serveur sélectionné est **Auto-hébergé** |
| Le coffre ne se synchronise pas | Actualiser le coffre et vérifier que le serveur est encore accessible dans Safari |
| L'adresse électronique est refusée | Vérifier que le compte existe sur le serveur Vaultwarden du TP |
| Safari fonctionne mais l'application Bitwarden refuse le certificat | Utiliser le coffre Web dans Safari à l'adresse `https://192.168.137.1` |
| Délai dépassé | Vérifier que l'iPhone n'est pas reconnecté au Wi-Fi de l'établissement ou au réseau mobile |

## 11. Fin du TP

Après validation du TP :

1. se déconnecter de Bitwarden ;
2. supprimer le serveur auto-hébergé de l'application ;
3. supprimer le profil de l'autorité dans **Réglages > Général > VPN et gestion de l'appareil** ;
4. oublier le réseau Wi-Fi `TP-VW-YOUSFI`.

La suppression de l'autorité est importante : une autorité racine installée sur un téléphone possède un niveau de confiance élevé et ne doit pas être conservée inutilement.
