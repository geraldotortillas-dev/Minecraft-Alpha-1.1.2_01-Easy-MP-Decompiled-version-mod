# Easy MP – Changelog (Minecraft Alpha 1.1.2_01 moddée)

---

## Partie 1 – Nouveautés depuis l'ajout du chat vocal

### Chat vocal de proximité
- Nouveau menu **Options > Chat vocal...**, activable et désactivable.
- On entend les joueurs jusqu'à **48 blocs**. Le volume baisse avec la distance et le son vient de gauche ou de droite selon la position du joueur.
- Deux modes :
  - **appuyer pour parler** (touche **V**) ;
  - **activation vocale**, avec un seuil réglable en dB et une jauge du niveau du micro.
- Touches :
  - **M** coupe le micro ;
  - **N** active la **sourdine** : tu n'entends plus personne et personne ne t'entend.
- Réglages :
  - volume du micro et volume des voix (de 0 à 200 %) ;
  - **test du micro**, pour t'entendre toi-même.
- Les trois touches (parler, couper le micro, sourdine) se changent dans **Commandes**.
- Affichage en jeu :
  - le nom de la personne qui parle devient **vert** au-dessus de sa tête ;
  - la liste des joueurs qui parlent s'affiche en haut à droite ;
  - l'icône de ton micro s'affiche en bas à gauche : vert quand tu parles, barré quand il est coupé ou en sourdine.
- Fonctionne pour l'hôte et pour les joueurs qui ont rejoint. L'hôte ne relaie une voix qu'aux joueurs assez proches pour l'entendre.
- La voix est compressée (environ 8 Ko/s par personne qui parle) et passe par la même connexion que le reste du jeu. Il n'y a aucun port à ouvrir en plus.

### Langue : français / anglais
- Nouveau bouton **Options > Langue** qui bascule entre Français et English.
- Tout est traduit :
  - les menus d'origine du jeu (menu principal, options, vidéo, commandes, création et suppression de monde, mort, pause, coffres, four, établi...) ;
  - les menus moddés (multijoueur, amis, hébergement, shaders, chat vocal, menu F7) ;
  - les messages (vol, remplissage, cheats, captures d'écran...) et les noms des blocs et objets.
- En multijoueur, les messages envoyés par l'hôte (connexions, morts, expulsions, admin...) s'affichent dans la langue de **chaque** joueur.
- Au premier lancement, la langue est choisie d'après celle de Windows.

### Serveur public
- Dans le panneau d'hébergement :
  - bouton **Public : OUI/NON** ;
  - bouton **Code public**, qui copie le code d'invitation public.
- Avec le mode public activé, **toute personne qui a le code public peut rejoindre**, même si elle n'est pas dans ta liste d'amis.
- Ces joueurs apparaissent comme **(invité)** dans la liste. Tu peux les expulser ou les mettre admin.
- Le code public contient un secret propre à la partie : quelqu'un qui connaît seulement ton IP ne peut pas entrer.
- En désactivant le mode public, plus personne ne peut entrer avec le code. Les joueurs déjà connectés restent.

### Nouveau menu F7 (style « premier inventaire créatif »)
- Le menu F7 n'est plus une liste de noms. C'est maintenant :
  - une **grille d'icônes** de tous les blocs et objets ;
  - une **barre de défilement** (glisser ou molette) ;
  - ta **barre d'objets** en dessous.
- **Tous les ids sont présents**, y compris ceux qu'on ne peut pas obtenir normalement : eau et lave (courantes et immobiles), feu, fil de redstone, blé planté, terre labourée, four allumé, panneaux et portes posés, minerai de redstone allumé, torche de redstone éteinte, cannes à sucre en bloc...
- Contrôles :
  - **clic gauche** : stack complet ;
  - **clic droit** : un seul objet ;
  - **Maj + clic** : stack complet directement dans l'inventaire ;
  - **1 à 9** : met l'objet dans cette case de la barre.
- Reposer un objet dans la grille le **supprime**.
- Un champ **Rechercher** (clic dessus, ou touche T) filtre par nom, en français ou en anglais.
- Toujours réservé aux cheats et aux admins.

### Fichiers .bat
- Chaque .bat existe maintenant en **français (FR-)** et en **anglais (EN-)** :
  - `FR-Installer-Alpha-1.1.2_01-moddee.bat` / `EN-Install-Alpha-1.1.2_01-modded.bat`
  - `FR-Desinstaller-Alpha-1.1.2_01-moddee.bat` / `EN-Uninstall-Alpha-1.1.2_01-modded.bat`
  - `FR-Convertir-monde-modde-vers-original.bat` / `EN-Convert-modded-world-to-original.bat`
  - `FR-RetroMPC.bat` / `EN-RetroMPC.bat`
  - (projet) `FR-creer-installateur.bat` / `EN-create-installer.bat`
- Les guides d'installation FR et EN pointent vers les nouveaux noms.

### Compatibilité
- Le protocole multijoueur passe en **version 3**. Tous les joueurs doivent avoir cette version pour jouer ensemble.

---

## Partie 2 – Changelog complet par rapport à Minecraft Alpha 1.1.2_01 original

### Monde
- **Hauteur du monde doublée : 256 blocs** au lieu de 128 (génération, éclairage, rendu, sauvegarde, arbres, portes...).
- Les chunks sont chargés autour de **chaque joueur** et déchargés quand ils sont loin de tout le monde, ce qui permet le multijoueur.
- Correction d'un plantage (*StackOverflowError*) de l'éclairage quand on remplit une très grande zone.
- Un **convertisseur de monde** (.bat) transforme une copie d'un monde moddé en monde lisible par le jeu original. Tout ce qui est au-dessus de y=127 est retiré, et le monde de départ n'est jamais modifié.

### Gameplay et blocs
- **Escaliers** : ils s'orientent selon la direction où regarde le joueur au moment de la pose.
- **Barrières** : on peut les empiler les unes sur les autres.
- **Cannes à sucre** : on peut les poser sur du **sable** (à côté de l'eau).
- **Terre labourée** posée sur une barrière : elle n'est plus piétinée.
- **Panneaux** : clic droit pour modifier le texte (Maj + clic droit pour poser un bloc dessus).
- **Plaques de pression** : celle en bois est faite en bois (bon outil, bon son), celle en pierre en pierre.
- **Outils** :
  - la hache est efficace sur tout ce qui est en bois ;
  - la pioche sur toute la pierre et le métal ;
  - la pelle sur la terre labourée.
- **Clic molette** : sélectionne dans la barre le bloc visé, s'il est dans ton inventaire.

### Commandes et raccourcis
- **F5** : vue à la 3e personne (de dos, puis de face).
- **F2** : capture d'écran.
- **F11** : plein écran.
- **F1** : cacher l'interface.
- **F3 + H** : infos avancées (id, durabilité) dans les infobulles.
- **F3 + G** : bordures de chunks.
- **F3 + B** : hitbox.
- **F3 + S** : recharger les sons et les ressources.
- **O** : menu des shaders ; **K** : shaders on/off.
- **Infobulles** avec le nom des objets dans les inventaires.

### Cheats (option « Cheats » dans les options)
- **F7** : menu créatif avec tous les blocs et objets (voir partie 1).
- **G** : vol. **Flèche haut/bas** : vitesse de vol.
- **H** : outil de remplissage. On appuie sur H là où on se trouve (premier coin), on se déplace, puis on rappuie sur H (second coin) : la zone se remplit avec le bloc tenu en main (jusqu'à 1 000 000 de blocs). Maj + H annule.
- Les cheats peuvent être coupés dans les options. En multijoueur, ils sont réservés aux joueurs de la **liste d'admins** de l'hôte.

### Inventaires (style Mouse Tweaks)
- Glisser avec un objet en main : **clic gauche** répartit le stack, **clic droit** pose un objet par case.
- Glisser à vide : ramasse les objets identiques.
- **Double-clic** : regroupe tous les objets identiques dans le curseur.
- **Maj + clic** : transfert rapide. **Maj + double-clic** : transfère tous les objets du même type.
- **Molette** sur une case : déplace les objets un par un.
- **Touches 1 à 9** : échange avec la barre d'objets.
- **Touche Jeter** sur une case : jette un objet (avec Ctrl : tout le stack).
- Corrigé : il fallait spammer le clic pour qu'une action marche.

### Graphismes et options vidéo
- Nouveau menu **Vidéo** :
  - champ de vision (FOV) ;
  - V-Sync ;
  - plein écran ;
  - taille de l'interface ;
  - feuilles détaillées ou rapides ;
  - nuages (off / rapides / détaillés) ;
  - neige fine ;
  - affichage de la version ;
  - format d'image (auto, 4:3, 3:4) ;
  - **résolution de rendu**.
- Limite de FPS réglable.
- **Shaders** : support de packs de shaders (.zip ou dossiers) dans `shaderpacks`, avec un menu de sélection et d'options par pack. Trois packs sont fournis (style VHS / cassette).
- Interface adaptée aux petites résolutions et aux grands écrans.

### Multijoueur entre amis (style Essential)
- **Héberger** : depuis le menu pause, « Ouvrir aux amis », ou depuis Multijoueur > Héberger un monde. L'hôte continue de jouer normalement, sans serveur à installer.
- **Ouverture du port automatique (UPnP)**, avec affichage de l'IP publique. Sinon, il faut ouvrir le port TCP 25565 ou passer par un VPN de type Radmin / ZeroTier.
- **Comptes et amis** :
  - chaque joueur a un compte sécurisé (paire de clés) et un **code ami** (`Pseudo#XXXX-XXXX-XXXX-XXXX`) ;
  - on peut ajouter, retirer et renommer des amis, et changer son pseudo ;
  - personne ne peut se faire passer pour toi sans ton fichier de compte.
- **Invitations** :
  - un **code d'invitation** (`MCA-...`) est copié dans le presse-papier pour l'ami invité ;
  - option « Tous mes amis » pour laisser entrer tous ses amis ;
  - **serveur public** avec un code public (voir partie 1).
- **Gestion par l'hôte** : liste des connectés, expulsion, **liste d'admins** (droit aux cheats).
- **Tout est synchronisé** :
  - blocs, physique, mobs, objets au sol, wagonnets et bateaux ;
  - coffres, fours, établi, panneaux ;
  - inventaire, armure, vie, dégâts et morts, réapparition ;
  - chat, animations, sons et particules ;
  - heure, neige, remplissage (H).
- **Sauvegarde** de l'inventaire et de la position de chaque joueur dans le monde de l'hôte.
- **Chat vocal de proximité** (voir partie 1).
- Seuls des joueurs qui ont **exactement la même version** du mod peuvent jouer ensemble (vérification automatique).
- L'ancien écran « Connexion directe » reste disponible.

### Langue
- Jeu complet en **français ou en anglais** (voir partie 1).

### Outils fournis
- Installateur et désinstallateur du patch (FR/EN). L'installation transforme une version originale décompilée avec RetroMCP en version moddée ; la désinstallation la remet exactement comme l'originale.
- Convertisseur de monde moddé vers original (FR/EN).
- Lanceur RetroMCP (FR/EN).
