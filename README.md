# AzizIPTV pour TV Samsung

Ce dépôt contient l'app à installer, l'outil des favoris et celui du certificat, pas le code source de l'app.

Lecteur IPTV (Xtream Codes) pour les TV Samsung de 2020 et plus récentes (Tizen 5.5 au moins). Développé pour l'UE65TU7100.

> **Pré-version 0.2.18.** Essayée sur une vraie TV de 2021 (43AU7000, Tizen 6.0) : chaînes, guide, replay, films et séries. Pas encore essayée sur une UE65TU7100 (Tizen 5.5), où la 0.1.0 a fonctionné. Si les listes s'affichent mais pas la vidéo, voir [le réglage DNS](#les-listes-saffichent-mais-pas-la-vidéo).

## Ce que fait l'app
- **Accueil** : recherche (chaînes, films, séries, même avec une petite faute de frappe), prochains matchs du Real Madrid et rediffusions, chaînes favorites, chaînes regardées récemment, documentaires (arabe, français, anglais), combats UFC et Glory, reprises, Ma liste, titres proches de ceux déjà regardés.
- **Direct, Guide, Films et Séries** : une case de recherche en haut de l'onglet, qui cherche dans toutes ses catégories.
- **Direct** : favoris à ordonner, historique, copies HD / FHD / 4K sur une ligne, liste des chaînes par-dessus l'image, chaîne précédente, numéro tapé, autre flux trouvé tout seul si le premier ne répond pas, flux plus léger si l'image s'arrête souvent.
- **Guide** : grille de plusieurs jours, replay des chaînes qui le proposent, rappels tant que l'app est ouverte.
- **Films et séries** : tri, titres vus, versions, épisode suivant avec compte à rebours.
- **Réglages** : français, anglais, arabe ; langues préférées, sous-titres, minuterie, « Toujours là ? », catégories masquées ou déplacées, contrôle parental (réglages protégés, catégories verrouillées, mode enfant, temps maximum par jour), plusieurs abonnements.

L'app ne contient ni chaînes ni abonnement : il faut ses propres identifiants Xtream. Ils sont saisis sur la TV et y restent ; ils ne sont envoyés qu'au serveur indiqué.

## Installer sur la TV

Il faut un PC et la TV **sur le même réseau** (sans VPN ni réseau invité).

### 1. Activer le mode développeur de la TV
1. Touche Home, puis **Apps**.
2. Taper `12345` avec la télécommande (ou le pavé numérique à l'écran, touche **123**).
3. Mettre **Developer mode** sur **On**.
4. Dans **Host PC IP**, saisir l'adresse IP du PC, puis **OK**.
5. Redémarrer vraiment la TV : garder la touche marche/arrêt appuyée jusqu'au logo, ou la débrancher 30 secondes.

### 2. Installer l'app
1. Télécharger `AzizIPTV-0.2.18.wgt` dans les [versions publiées](../../releases/latest).
2. Installer [Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung/releases/latest) sur le PC (Windows, macOS ou Linux). C'est un outil libre, indépendant d'AzizIPTV et de Samsung.
3. L'ouvrir et choisir la TV. Si elle n'apparaît pas : menu **⋯**, puis **Add TV by IP…**
4. Onglet **Install**, puis **Install a file…** : choisir le fichier `.wgt`, puis **Install**.
5. L'outil crée le certificat de signature. S'il demande un compte Samsung, la connexion se fait sur la page de Samsung.

Une TV Samsung n'accepte que des apps signées pour elle, c'est pourquoi le paquet est fourni **non signé**. L'installation avec Apps2Samsung a fonctionné sur une UE65TU7100. Pour une mise à jour, refaire les mêmes étapes avec le nouveau fichier, **sans désinstaller l'ancienne version** : le compte, les favoris et les reprises sont gardés.

### 3. Premier lancement
Ouvrir AzizIPTV, puis saisir l'adresse du serveur, le nom d'utilisateur et le mot de passe.

### Exporter ou importer les favoris depuis le PC
Facultatif : pour garder une copie des favoris, ou reprendre ceux d'une autre TV ou des apps AzizIPTV Android et PC. Comme pour l'installation, la TV est en mode développeur, sur le même réseau, avec l'adresse du PC dans **Host PC IP**. Il faut AzizIPTV 0.2.12 ou plus.

1. Ouvrir AzizIPTV sur la TV et attendre 15 secondes.
2. Sur le PC, télécharger l'outil dans les [versions publiées](../../releases/latest), puis l'ouvrir :
   - **Windows** : `Favoris-AzizIPTV.cmd`, double-clic. Rien à installer. Si Windows affiche un avertissement : **Informations complémentaires**, puis **Exécuter quand même**.
   - **Linux, macOS** : `node favoris.mjs`, avec [Node.js](https://nodejs.org) 18 ou plus.
3. Taper **1** pour exporter ou **2** pour importer, puis Entrée. L'outil cherche la TV tout seul ; s'il ne la trouve pas, saisir son adresse IP.
   - **Exporter** crée `AzizIPTV-favorites.json` (sur le Bureau avec Windows).
   - **Importer** demande ce fichier, puis indique combien de favoris ont été ajoutés, étaient déjà présents ou sont introuvables.

Le fichier ne contient ni adresse de serveur ni identifiant. L'import ajoute les favoris manquants et n'en retire aucun ; chez un autre fournisseur, les chaînes sont retrouvées par leur nom, et certaines peuvent manquer. Les titres des catégories verrouillées ne sont pas exportés.

> La version Windows n'a pas encore été essayée sur un vrai PC Windows. En cas de problème, envoyer une photo de la fenêtre.

### En cas de problème
| Message ou symptôme | Solution |
|---|---|
| TV introuvable | La TV est allumée, sur le même réseau, avec la bonne adresse dans **Host PC IP** |
| « Could not read a valid TV DUID » | Vérifier **Host PC IP**, puis redémarrer vraiment la TV |
| « Invalid signature » depuis le 1er janvier 2027 | Une autorité de certification de Tizen a expiré ce jour-là. **Ne pas désinstaller l'app** : elle continue de marcher. Sur Windows, [réparer le certificat](#réparer-le-certificat-tizen-windows), puis réinstaller par-dessus. Sinon, mettre Apps2Samsung à jour, ou signer avec un certificat Samsung ; si l'app était installée avec un autre certificat, il faudra alors la désinstaller (favoris et reprises effacés, à exporter avant) |
| « Author certificate not match » | Désinstaller l'app de la TV, puis réinstaller (favoris et reprises sont effacés) |

### Réparer le certificat Tizen (Windows)
Pour le message « Invalid signature » apparu le 1er janvier 2027. L'outil remplace l'autorité expirée dans le certificat créé par Apps2Samsung, sans changer la clé : la mise à jour s'installe donc par-dessus l'app, et le compte et les favoris sont gardés. Il n'envoie rien sur Internet et ne fait rien sur la TV.

1. Utiliser le PC et la session Windows qui ont servi à installer l'app. Fermer Apps2Samsung.
2. Télécharger `Certificat-Tizen-AzizIPTV.cmd` dans les [versions publiées](../../releases/latest), puis double-cliquer dessus. Si Windows affiche un avertissement : **Informations complémentaires**, puis **Exécuter quand même**.
3. Attendre la ligne verte « réparé », puis installer le fichier `.wgt` avec Apps2Samsung, **sans désinstaller l'app**.

- « certificat Samsung ou autre, pas concerné » ou « déjà réparé » : rien à faire, passer à l'installation.
- « rien changé », en jaune : s'arrêter et envoyer une photo de la fenêtre.
- Pour revenir en arrière : relancer l'outil et taper **R**. L'ancien fichier est gardé à côté du nouveau.

> Un certificat réparé de la même façon a été accepté par une TV de 2021 (Tizen 6.0). L'outil n'a pas encore été essayé sur un vrai PC Windows, ni avec une TV sous Tizen 5.5.

### Les listes s'affichent mais pas la vidéo
Le DNS de la connexion ne trouve peut-être pas le serveur qui envoie la vidéo. Sur la TV (les noms des menus peuvent varier) :
1. **Paramètres → Général → Réseau → État du réseau → Param. IP**.
2. **Paramètre DNS → Saisir manuellement**, puis `8.8.8.8`.
3. Éteindre vraiment la TV (débranchée 30 secondes), la rallumer et ouvrir une chaîne.

Ce réglage a résolu le problème sur la TV d'essai. Pour revenir en arrière : **Obtenir automatiquement**. S'il ne suffit pas, lancer le test de lecture ci-dessous.

## Télécommande
| Touche | Action |
|---|---|
| OK | Ouvrir ; pause pendant un film ; dans le guide : regarder, revoir ou mettre un rappel |
| OK maintenu sur une chaîne | Ajouter aux favoris ou retirer |
| OK maintenu sur un film, une série, un épisode ou une catégorie | Options (vu, ordre, tri, masquer, verrouiller…) |
| Haut / bas, CH+ / CH- pendant le direct | Changer de chaîne |
| Gauche pendant le direct | Liste des chaînes, puis catégories |
| Droite pendant le direct, bas pendant un film | Options : audio, sous-titres, image, minuterie, autres flux |
| Rouge ou « chaîne précédente » pendant le direct | Revenir à la chaîne d'avant |
| Chiffres pendant le direct | Aller à ce numéro |
| Gauche / droite pendant un film | Reculer / avancer (par minute dans un replay) |
| Bas, depuis les onglets Direct, Guide, Films ou Séries | Case de recherche (OK ouvre le clavier) ; OK va droit au contenu |
| Retour | Revenir ; pendant une recherche : à la case, puis à la catégorie |

## Tester la lecture
1. Ouvrir une chaîne HD ou SD (droite pour entrer dans la liste, puis OK).
2. Appuyer sur **Droite**, puis choisir **Tester la lecture**.
3. Attendre « Terminé » (2 à 3 minutes au plus) en regardant si une image apparaît à droite de l'écran.
4. Envoyer une photo de l'écran. Il ne montre ni identifiants ni adresse de serveur.

Le premier essai lit une vidéo de démonstration publique d'Apple ; les autres utilisent la chaîne choisie.

## Ce qu'il serait utile de signaler
- Les chaînes et les films se lancent-ils ? Avec du son ?
- Le zapping et le défilement sont-ils rapides ?
- Que montre **Détails du flux** (droite pendant une chaîne) ?

Ne jamais publier ses identifiants ni l'adresse de son serveur, y compris sur une capture d'écran.

## Limites connues
- Pas de pause du direct, d'enregistrement, de multi-écran ni de listes M3U.
- L'écran « Tester la lecture » n'existe qu'en français.
- Le son DTS n'est pas lu par les TV Samsung de 2020.
