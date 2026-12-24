# LinkMedia pour UGREEN DXP4800 Plus

**Préversion 7 · Édition U2** pour Docker sous UGOS Pro, Linux x86-64. Installe ton serveur multimédia depuis le navigateur, sans SSH. Les mises à jour se font par import local. Aucun compte GitHub ni registre n’est nécessaire sur le NAS.

| Téléchargement | Contenu |
|---|---|
| **[Guide illustré en PDF](https://raw.githubusercontent.com/Ayuki-Projects/LinkMedia-Releases/main/LinkMedia-UGREEN-DXP4800-Plus.pdf)** · [Lire sur GitHub](./LinkMedia-UGREEN-DXP4800-Plus.pdf) | 4 pages pour choisir le SSD, configurer les partages et te connecter |
| **[Paquet UGREEN U2 en ZIP](https://raw.githubusercontent.com/Ayuki-Projects/LinkMedia-Releases/main/LinkMedia-UGREEN-DXP4800-Plus.zip)** | 9,37 Mio avec image Docker, deux modèles Compose, guide et notices |
| [Contrôle du ZIP](https://raw.githubusercontent.com/Ayuki-Projects/LinkMedia-Releases/main/LinkMedia-UGREEN-DXP4800-Plus.zip.sha256) · [Toutes les empreintes](./SHA256SUMS) | SHA-256 du ZIP et du PDF |

## Première installation

1. Compare l’empreinte du ZIP avec le fichier de contrôle avant extraction. Sous Windows, utilise par exemple **7-Zip → CRC SHA → SHA-256**. Le paquet de préversion est non signé.
2. Repère tes volumes dans UGOS. Laisse le SSD de cache en place. Conserve les partages existants et crée un dossier privé sur un volume de stockage. Le guide donne les droits à attribuer au compte du service.
3. Dans Docker, importe **image.tar** puis crée un projet Compose v2. Utilise **compose.yaml** pour deux partages ou **compose-commun.yaml** pour un dossier commun. Adapte les lignes numérotées puis démarre le projet.
4. Suis la page 4 du guide pour vérifier le certificat propre au NAS. Ouvre ensuite `https://IP_UGREEN_LOCALE:8787` en remplaçant le repère par l’adresse privée du NAS. Sur un autre site, utilise un VPN qui rejoint son réseau. Garde le port 8787 fermé sur Internet.

| Dossier | Exemple sur le NAS | Dans le conteneur |
|---|---|---|
| Projet Docker | `/volume2/docker/projets/linkmedia` | Hors du conteneur |
| Données privées | `/volume2/docker/LinkMedia` | `/config` en lecture et écriture |
| Musique | `/volume1/Musique` | `/musique` en lecture seule |
| Films et séries | `/volume1/Videos` | `/videos` en lecture seule |

Les numéros de volumes et les noms de dossiers sont des exemples. Le fichier **README.md** du ZIP détaille la configuration du partage commun, le dépannage et le renouvellement du certificat.

## Mettre à jour

Consulte les [versions publiées](https://github.com/Ayuki-Projects/LinkMedia-Releases/releases). Vérifie le nouveau ZIP puis importe sa nouvelle image. Arrête le projet et sauvegarde le dossier privé complet, avec ses permissions, sur un autre support protégé. Conserve ton ancien fichier Compose, les chemins et l’ancienne image. Mets à jour la ligne `image`, redéploie et contrôle `/health`, tes profils et une lecture dans chaque partage.

**Depuis U1**, utilise le modèle commun avec la même source pour `/media`. Monte le dossier **parent** de l’ancien `data` sur `/config`. La clé reste la même. Installe le nouveau certificat avant de te connecter en HTTPS.

## Périmètre des essais

Les essais Docker sous Linux amd64 ont couvert les deux modèles, l’accès HTTPS, la migration U1, la lecture simultanée et la restauration. Le serveur a atteint 18,2 Mio de mémoire résidente avec quatre clients sur deux fichiers d’essai. L’image représente environ 20,6 Mio, hors catalogue et stockage propre à Docker. Les résultats varient selon la médiathèque. Le matériel UGREEN et l’interface d’UGOS Pro restent à valider sur appareil.

Ne publie jamais de dossier privé, mot de passe, clé, certificat du NAS ou fichier de projet personnalisé ici.
