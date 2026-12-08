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

### Version compilée
- Nouveau dossier `Easy_mp-compiled` dans la distribution :
  - `Easy_mp-classes` contient les 128 classes du mod, compilées et réobfusquées avec RetroMCP, à glisser dans le `minecraft.jar` d'origine (renommé en `.zip`, après avoir supprimé `META-INF`) ;
  - `shaderpacks` contient les packs de shaders fournis ;
  - un guide d'installation FR et EN.
- On peut jouer au mod sans RetroMCP ni JDK.

### Lanceurs RetroMCP
- `FR-RetroMPC.bat` et `EN-RetroMPC.bat` démarrent maintenant RetroMCP avec un **JDK 8** trouvé automatiquement. Avant, Windows le lançait avec un JRE, sans compilateur, et la recompilation échouait. Si aucun JDK n'est installé, le .bat le dit.

### Skins
- Nouveau menu **Options > Skin...** :
  - liste des skins du dossier `skins` (dans le dossier du jeu), plus le skin **par défaut (Steve)** ;
  - aperçu **devant / dos** du skin choisi ;
  - bouton **Importer un skin...** qui ouvre l'explorateur Windows (plusieurs fichiers possibles) et copie le skin dans le dossier `skins` ;
  - bouton **Ouvrir le dossier**.
- Formats acceptés : PNG **64x32** ou **64x64** (le haut est utilisé), 64 Ko max. Les fichiers invalides sont refusés avec un message.
- Le skin s'affiche sur ton personnage (vue à la 3e personne, main en 1re personne, inventaire).
- En multijoueur, **les autres joueurs voient ton skin** : il est envoyé à l'hôte, qui le transmet aux joueurs proches. Un changement de skin en cours de partie est visible tout de suite.

### Nouveaux cheats
- **U** : **invincibilité** (aucun dégât : mobs, chute, lave, feu, noyade...). Appuie encore sur U pour l'enlever.
- **Y** : menu **Téléportation** avec la liste des joueurs connectés :
  - **Aller à** : tu te téléportes vers le joueur ;
  - **Amener ici** : le joueur est téléporté vers toi.
  - Les deux joueurs reçoivent un message. Marche pour l'hôte et pour les joueurs admins.
- Comme les autres cheats, U et Y demandent l'option Cheats (et d'être admin en multijoueur). L'invincibilité se coupe si les cheats sont retirés.

### Mode hiver à la création du monde
- Avant, un nouveau monde avait 1 chance sur 4 d'être en hiver. Un bouton **Hiver** dans « Créer un nouveau monde » permet maintenant de choisir :
  - **Pas d'hiver** ;
  - **Hiver** ;
  - **Aléatoire 1/4** (comme avant, choix par défaut) ;
  - **Saisons** : le monde alterne **tous les 7 jours de jeu** entre été et hiver (7 jours sans hiver, puis 7 jours d'hiver...). En hiver la neige tombe et l'eau gèle ; au printemps la neige et la glace fondent petit à petit. Un message annonce chaque changement ;
  - **Saisons (mode sûr)** : pareil, mais l'eau qui fait pousser une **canne à sucre ne gèle jamais**, donc les cannes à sucre ne cassent pas.
- Le mode est enregistré dans le monde. En multijoueur, la saison de l'hôte est envoyée aux joueurs.

### Bouton Paisible
- Nouveau bouton **Options > Paisible : ON/OFF**. Quand il est activé, **aucun monstre n'apparaît** : ni les spawns naturels, ni les cages à monstres des donjons. La difficulté (dégâts, faim...) ne change pas. Les monstres déjà présents restent.
- En multijoueur, c'est le réglage de l'hôte qui compte.

### Téléportation aux coordonnées (cheat)
- Le menu **Y** a maintenant des champs **X Y Z** et un bouton **Téléporter**. Laisse Y vide pour arriver à la surface. Les champs sont pré-remplis avec ta position.
- Marche en solo, pour l'hôte et pour les joueurs admins.

### Capture isométrique
- **Maj + F2** fait une **capture isométrique** de la zone autour de toi (environ 190 x 190 blocs, de la surface jusqu'au fond du monde, comme une maquette). Elle est enregistrée dans le dossier `screenshots` sous le nom `iso_<date>.png`.
- **Densité au choix** : Options > **Capture iso : 8 px/bloc** (2, 4, 8, 16 ou 32 pixels par bloc). Le même réglage sert au rendu iso de l'éditeur de monde (bouton « Iso : 8 px/bloc » dans l'onglet Monde). L'image est écrite par bandes, donc même 32 px/bloc passe en mémoire.
- Les blocs ont leur vraie forme : **escaliers** en marches (bois et pierre, dans les 4 sens), **barrières** avec leur poteau et leurs barres reliées aux voisines, **torches murales** penchées contre le mur, **échelles** plaquées contre le mur, portes, plaques de pression, neige... à leur vraie taille, **panneaux** sur leur bâton ou accrochés au mur, **leviers** avec leur socle, **feu** en flammes, **eau et lave** à la bonne hauteur selon leur niveau, **glace** transparente, **cactus** un peu plus fin que le bloc (comme en jeu).

### Fours et coffres
- Les **fours** (allumés ou non) et les **coffres** sont maintenant **tournés vers le joueur** quand on les pose. Un double coffre garde la même face avant pour ses deux moitiés. Les anciens coffres gardent leur orientation d'avant.
- L'outil de remplissage (H) oriente aussi les fours et coffres vers toi.

### Musiques
- Nouveau menu **Options > Musique...** :
  - liste de toutes les musiques : celles de Minecraft et **les tiennes** ;
  - bouton **ON/OFF** pour choisir lesquelles le jeu peut jouer ;
  - bouton **Jouer** pour écouter une musique tout de suite, et **Arrêter la musique** ;
  - bouton **Ouvrir le dossier**.
- Ajoute tes musiques dans le dossier `music` du jeu, en **.ogg** (conseillé) ou **.wav**.

### Éditeur de monde (chunks et réglages)
- Dans **Solo**, nouveau bouton **Éditeur de monde...**, avec deux onglets.
- Onglet **Chunks** :
  - choisis le monde **cible** et le monde **source** (ça peut être le même monde, pour déplacer des chunks) ;
  - une **carte vue du dessus** s'affiche (ta position en rouge) : **clic ou glisser** pour sélectionner des chunks, **Maj + glisser** pour en retirer, **clic droit** pour déplacer la carte, **molette** pour zoomer ;
  - **Copier** : sélectionne des chunks sur la carte **source**, clique sur Copier, puis **clique sur la carte cible là où tu veux les coller** (aperçu en vert), ou **Même endroit**, puis **Coller ici**. Les chunks peuvent donc aller n'importe où : par ex. le chunk -47, 25 peut devenir le chunk 10, -3. Les entités et les coffres/fours qu'ils contiennent suivent ;
  - **Supprimer** : efface les chunks sélectionnés du monde affiché. Ils seront générés à nouveau quand tu y retourneras.
  - **Générer** : crée tout de suite les chunks sélectionnés **qui sont vides**, avec la graine et les réglages du monde affiché (terrain Alpha ou Infdev, hiver...). Les arbres et minerais sont ajoutés là où les chunks voisins existent déjà ; sur les bords, ils le seront quand le jeu générera les voisins.
- Avant chaque copie ou suppression, les anciens chunks sont **sauvegardés** dans un dossier `chunk-backup-<date>` du monde. Les chunks vides dans la source sont ignorés.
- La carte montre tout le monde, jusqu'à 2048 x 2048 chunks autour de l'endroit regardé (les grands mondes sont affichés en plus petit). Quand tu vas loin, la carte se recharge autour du nouvel endroit.
- **Molette** : zoom et dézoom (marche maintenant depuis le menu).
- **Aller à...** : tape des coordonnées X et Z (en blocs) pour sauter directement n'importe où, même aux Far Lands (x = 12 550 820). Pratique avec **Générer** pour créer des chunks là-bas puis les copier ailleurs, par exemple sur un monde Superflat en 0, 0.
- Quand tu cliques sur Copier, la carte cible se place sur la position du joueur de ce monde.
- Onglet **Monde** :
  - **renommer** le monde ;
  - changer son **mode d'hiver** : pas d'hiver, hiver, saisons, saisons (mode sûr) ;
  - voir son terrain (Alpha ou Infdev), le jour en cours et la graine ;
  - **Carte du dessus (PNG)** : image de tout le monde vu du dessus, à 1 pixel par bloc ;
  - **Rendu isométrique (PNG)** : image isométrique de **tout le monde**, avec la même densité de pixels que Maj + F2 (8 pixels par bloc), quelle que soit sa taille. L'image est écrite morceau par morceau, donc même un très grand monde passe en mémoire (attention, l'image peut faire des dizaines de milliers de pixels de large) ;
  - **Monolithes...** : cherche le **monolithe** le plus proche de coordonnées X Z (ou du **spawn**) dans un monde au terrain Alpha, à partir de sa graine, avec un **nombre d'essais** au choix (un essai = une colonne de 4x4 blocs ; 1 000 000 d'essais ≈ 2 000 blocs autour, quelques secondes). Même calcul que le jeu et que le site monolith-renderer de kahomayo (bruit « hill » < -512 et |bruit « depth »| ≥ 8000). La recherche s'arrête d'elle-même dès qu'aucun monolithe plus proche n'est possible. Ensuite : **Voir sur la carte** (ouvre l'onglet Chunks à cet endroit, pour Générer les chunks) ou **Copier les coordonnées**. Le bouton du haut passe en **mode « graines »** : au lieu de chercher dans un monde, il essaie un **nombre de graines** au hasard (20 000 par défaut) et garde les **5 graines** dont un monolithe est le plus proche de X Z, ou du **spawn de chaque graine** (bouton **Spawn**, en jaune quand il est actif : le spawn de chaque graine essayée est calculé, puis le monolithe est cherché autour), dans une **distance max** au choix (300 blocs par défaut). Environ 6 000 graines par seconde autour de X Z, environ 1 300 autour du spawn (tous les cœurs du processeur), même résultat exact que le calcul complet. Cliquer une ligne la sélectionne, puis **Copier la graine** ou **Créer un monde avec** (ouvre « Créer un monde » avec la graine déjà remplie) ;
  - les deux images vont dans le dossier `screenshots` (`World1_map_<date>.png`, `World1_iso_<date>.png`), avec une progression affichée pendant le rendu ;
  - **Enregistrer** modifie le `level.dat` (l'ancien est gardé en `level.dat_old`).
- **Spawn fixé par la graine** (terrain Alpha) : dans le jeu d'origine, le spawn d'un nouveau monde est cherché au hasard à partir de 0 0 jusqu'à trouver du sable, donc deux mondes avec la même graine pouvaient avoir des spawns différents. Nouveau bouton **Spawn : fixé par la graine / vanilla (aléatoire)** dans « Créer un nouveau monde » (terrain Alpha) : *fixé par la graine* (par défaut) fait venir ce hasard de la graine, donc **une graine donne toujours le même spawn** (c'est ce qui permet au chercheur de monolithes de le connaître à l'avance ; « Créer un monde avec » du chercheur le choisit toujours) ; *vanilla* garde l'algorithme d'origine. Attention : en mode fixé, la même graine dans le jeu sans mod peut donner un autre spawn (sauf si 0 0 est déjà sur du sable). Les boutons « Créer » et « Annuler » sont maintenant côte à côte.

### Génération Infdev 20100415
- Nouveau bouton **Terrain : Alpha / Infdev 20100415 / Superflat** dans « Créer un nouveau monde ».
- **Superflat** : monde tout plat (bedrock, 2 couches de terre, herbe ; le sol est à y = 4), sans arbres ni minerais. On apparaît directement sur le sol. Neige au sol si le monde est en hiver.
- Le terrain Infdev est le générateur d'origine de la version Infdev du 15 avril 2010, porté depuis le jeu décompilé : grandes falaises, surplombs et îles flottantes, mer au niveau 64, pas de grottes, seulement des minerais et de grands arbres. Les chunks font 128 blocs de haut, comme à l'époque.
- Le choix est enregistré dans le monde : les nouveaux chunks restent générés en Infdev.
- Compatible avec le mode hiver (neige au sol en hiver) et les saisons.

### Safe mode
- **Maj + clic** sur un monde dans la liste le lance en **safe mode** : aucun nouveau chunk n'est généré. Les endroits jamais visités restent vides (du vide), et rien de ce qui s'y passe n'est sauvegardé. Les chunks existants ne sont pas complétés (pas d'arbres ou de minerais ajoutés).
- « Safe mode » s'affiche en rouge à côté du texte de version en haut à gauche.
- Pratique pour visiter un monde (ou des chunks copiés, par ex. les Far Lands sur un Superflat) sans le modifier autour.

### Corrections
- Écran de mort : le score affichait « &e0 » (bug du jeu original) ; il s'affiche maintenant en jaune.

### Compatibilité
- Le protocole multijoueur passe en **version 6**. Tous les joueurs doivent avoir cette version pour jouer ensemble.

---

## Partie 2 – Changelog complet par rapport à Minecraft Alpha 1.1.2_01 original

### Monde
- **Hauteur du monde doublée : 256 blocs** au lieu de 128 (génération, éclairage, rendu, sauvegarde, arbres, portes...).
- Les chunks sont chargés autour de **chaque joueur** et déchargés quand ils sont loin de tout le monde, ce qui permet le multijoueur.
- Correction d'un plantage (*StackOverflowError*) de l'éclairage quand on remplit une très grande zone.
- **Terrain au choix** à la création : Alpha, Infdev 20100415 ou Superflat (voir partie 1).
- **Mode hiver au choix** à la création : pas d'hiver, hiver, aléatoire 1/4, saisons, saisons (mode sûr) (voir partie 1).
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
- **F2** : capture d'écran. **Maj + F2** : capture isométrique.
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
- **U** : invincibilité. **Y** : téléportation vers un joueur, d'un joueur vers soi, ou à des coordonnées (voir partie 1).
- **H** : outil de remplissage. On appuie sur H là où on se trouve (premier coin), on se déplace, puis on rappuie sur H (second coin) : la zone se remplit avec le bloc tenu en main (jusqu'à 1 000 000 de blocs). Maj + H annule.
  - À la place du deuxième H : **J** remplace **seulement les blocs d'air** ; **B** remplit **sans mettre à jour** les blocs posés ni leurs voisins (le sable ne tombe pas, l'eau ne coule pas, rien ne casse autour).
  - Avec la **main vide**, le deuxième appui (H ou B) **vide la zone** au lieu de la remplir (J fait comme H).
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
- **Skins personnalisés** visibles par tous (voir partie 1).
- Seuls des joueurs qui ont **exactement la même version** du mod peuvent jouer ensemble (vérification automatique).
- L'ancien écran « Connexion directe » reste disponible.

### Langue
- Jeu complet en **français ou en anglais** (voir partie 1).

### Outils fournis
- Installateur et désinstallateur du patch (FR/EN). L'installation transforme une version originale décompilée avec RetroMCP en version moddée ; la désinstallation la remet exactement comme l'originale.
- Convertisseur de monde moddé vers original (FR/EN).
- Lanceur RetroMCP (FR/EN), qui utilise automatiquement un JDK 8.
- **Version compilée** à glisser dans le `minecraft.jar`, sans RetroMCP (FR/EN).
