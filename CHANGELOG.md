# Changelog

## 0.9.46 (2026-12-16) - Correctif : la mise à jour des serveurs Empyrion ne reste plus bloquée
- Corrigé : Steam peut refuser le manifeste de la version installée (« Access Denied ») et SteamCMD annulait alors chaque mise à jour (steamcmd_exit_7 ou 8, « state 0x6 »). Après un premier échec, EAM met de côté le fichier appmanifest du serveur (copie .eam-bak) et relance avec vérification des fichiers : seuls les fichiers modifiés sont téléchargés, les sauvegardes, scénarios et mods ne sont pas touchés. Si tout échoue, l'ancien fichier est remis.

## 0.9.45 (2026-11-23) - Correctif critique : le serveur Empyrion ne gèle plus à cause du mod EAM
- Corrigé : le mod EAM envoyait ses messages à EAM directement depuis le fil principal du jeu. Quand EAM ne lisait plus assez vite, tout le serveur se figeait (1 à 7 min), les playfields étaient tués et les joueurs déconnectés. Même cause pour « le jeu n'a pas répondu à temps » en cliquant sur un joueur.
- Le mod ne fait plus aucun accès réseau sur le fil du jeu : les messages vont dans une file limitée, envoyée par un fil séparé avec un délai maximum de 10 s. Si EAM ne lit plus, le lien est coupé (EAM se reconnecte), le jeu n'attend jamais.
- EAM lit le lien sans arrêt, même pendant le traitement d'un message.

## 0.9.44 (2026-11-20) - Satisfactory
- Nouveau jeu : **Satisfactory**. « Ajouter un serveur » > Jeu « Satisfactory » : EAM l'installe avec SteamCMD (app 1690800, version stable ou expérimentale).
- Ports : port de jeu 7777 en UDP + TCP (jeu et API HTTPS du serveur) et port fiable 8888 en TCP, proposés automatiquement sans conflit avec les autres serveurs. Sur la box : rediriger les deux.
- Au premier démarrage, EAM revendique le serveur avec un mot de passe admin qu'il crée (visible par le propriétaire dans la vue d'ensemble, pour le Server Manager du jeu), puis lui donne son nom et le mot de passe de connexion.
- Arrêt propre : sauvegarde de la partie en cours (« <partie>_eam ») puis arrêt par l'API du serveur. Console par l'API (RunCommand), joueurs connectés, partie et palier dans la vue d'ensemble, journal du jeu.
- Mise à jour automatique comme pour Vita Somnium Life.
- Sauvegardes : le jeu les met toujours dans le profil Windows du compte qui le lance. EAM les garde dans le dossier du serveur (dossier saves) et place un lien à cet endroit au démarrage ; un dossier déjà présent avec des fichiers est renommé, jamais supprimé. Un seul serveur Satisfactory peut donc tourner à la fois sur une machine.

## 0.9.43 (2026-11-18) - Vita Somnium Life : l'arrêt marche aussi après une mise à jour d'EAM
- Corrigé : après un redémarrage d'EAM (mise à jour automatique), EAM ne pouvait plus taper « stop » dans la console d'un serveur Vita Somnium Life déjà lancé ; l'arrêt attendait puis forçait. Le serveur est maintenant lancé par un petit relais (PowerShell de Windows) qui garde sa console ouverte même quand EAM redémarre.
- Un serveur lancé avant cette version est arrêté tout de suite par force (au lieu d'attendre), puis relancé normalement.
- Arrêt d'un serveur Vita Somnium Life : délai par défaut 0 minute (le jeu ne permet pas encore d'avertir les joueurs).

## 0.9.42 (2026-11-18) - Vita Somnium Life : réinitialiser le serveur
- Bouton **Réinitialiser** sur un serveur Vita Somnium Life arrêté (propriétaire seulement) : vide toute la base de données du jeu (joueurs, argent, rôles, métiers…). Les tables restent et la configuration n'est pas touchée. Il faut taper le nom du serveur pour confirmer.
- Avant d'effacer, EAM enregistre une copie de toutes les lignes dans eam\vsl-reset-backups (fichier .json.gz).

## 0.9.41 (2026-11-17) - Vita Somnium Life : joueurs, configuration, base de données
- Onglet **Configuration** : toutes les clés de server_config.json (joueurs max, mot de passe, carte, région, tags, whitelist, serverId…) et la connexion à la base (databaseinfo.json). Le nom et les ports restent sur « Renommer » et « Réglages ».
- Onglet **Joueurs** : qui est en ligne (port de requête Steam, aucune requête au jeu) et la table des joueurs de la base du jeu.
- Onglet **Base de données** : toutes les tables du jeu, lues directement dans MySQL (le jeu crée ses tables au premier démarrage). Recherche, pages, et modification d'une ligne en un clic : argent, rôle admin, accès police ou médecin… Chaque modification est notée dans le journal EAM avec l'ancienne valeur.

## 0.9.40 (2026-11-17) - EAM plus rapide après un import EAH
- Corrigé : l'import EAH créait une règle de limite (et de wipe auto) par playfield. Sur RE1 le réglage « Monde/Structures » pesait 282 Mo et EAM le relisait souvent, d'où la lenteur. Les règles identiques sont maintenant regroupées en une seule (liste de playfields), automatiquement, au premier chargement. Rien n'est perdu.

## 0.9.39 (2026-11-17) - Vita Somnium Life
- Nouveau jeu : **Vita Somnium Life**. « Ajouter un serveur » > Jeu « Vita Somnium Life » : EAM l'installe avec SteamCMD (app 5164760), écrit server_config.json (nom, port de jeu, port de requête Steam, joueurs max, mot de passe) et databaseinfo.json (base MySQL à créer avant, vide).
- Démarrage, arrêt propre (EAM tape « stop » dans la console du serveur), redémarrage après plantage, console et journal du jeu.
- Mise à jour automatique : Steam est vérifié toutes les 10 minutes ; une nouvelle version arrête le serveur, le met à jour et le relance.
- Joueurs max : jusqu'à 1000.

## 0.9.38 (2026-11-17) - Easy Admin Manager
- Le logiciel s'appelle maintenant **Easy Admin Manager** (toujours EAM). Le nom des fichiers, du service Windows et des mises à jour ne change pas : rien à refaire sur un serveur déjà installé.

## 0.9.37 (2026-11-17) - Vrai god mode, ajout de serveur
- God mode depuis EAM : c'est maintenant le vrai god mode du jeu (« gm »), lancé dans la console du joueur comme s'il l'avait tapé. Avant, EAM ne faisait que noter le réglage. Le joueur doit être connecté.
- « Ajouter un serveur » : choix du jeu (Empyrion ; Vita Somnium Life bientôt), import d'un serveur existant / EAH en haut, installation d'un nouveau serveur en dessous.
- La mise à jour d'EAM est refusée pendant la copie, l'installation ou la mise à jour d'un serveur (elle les couperait).
- Éditeur des options : il indique où changer le nom du serveur (bouton « Renommer »).

## 0.9.36 (2026-11-14) - Import des très gros serveurs
- Corrigé : « Analyser » ne répondait jamais pour un serveur avec une très grosse sauvegarde (RE1 : 2,3 millions de fichiers, 9 minutes rien que pour les lister ; la page était coupée avant). L'analyse répond maintenant tout de suite.
- La copie mesure la taille et vérifie la place libre en arrière-plan, puis copie plusieurs fichiers à la fois. L'avancement est affiché dans la liste des serveurs.
- Chaque refus ou erreur d'import est aussi écrit dans le journal d'EAM.

## 0.9.35 (2026-11-14) - Mise à jour du jeu : 5 minutes de préavis
- Bouton « Mettre à jour » sur un serveur en marche : les joueurs ont maintenant 5 minutes de préavis (alertes rouges comme pour un redémarrage programmé) au lieu d'1 minute. La mise à jour automatique gardait déjà 5 minutes.

## 0.9.34 (2026-11-13) - Recommencer la survie à zéro
- Corrigé : CB:reset et le bouton « Recommencer la survie à zéro » ne remettaient pas vraiment le joueur à zéro (il revenait avec ses affaires). Maintenant : le joueur est kické, EAM attend que le jeu ait fini d'écrire son fichier, puis le supprime (une copie est gardée dans eam\players-removed). S'il se reconnecte pendant le reset, il est kické de nouveau. Si ça rate, EAM affiche une erreur au lieu de « ok ».
- Le fichier du joueur est cherché dans le vrai dossier de sauvegarde du serveur (SaveDirectory du dedicated.yaml).
- CB:reset : le joueur confirme en répondant « oui » (ou en retapant CB:reset) dans la minute. CB:restart reste le redémarrage du serveur (admins).
- Le bouton « Recommencer la survie à zéro » demande une confirmation et fonctionne joueur connecté ou non (rôle admin).

## 0.9.33 (2026-11-12) - Bouton « Mettre à jour » sans risque
- Bouton « Mettre à jour » sur un serveur en marche déjà à jour sur Steam : rien n'est fait (pas de redémarrage, les joueurs ne sont pas kickés). EAM affiche « déjà à jour ».

## 0.9.32 (2026-11-12) - Mises à jour du jeu fiables
- Bouton « Mettre à jour » : il fonctionne aussi serveur en marche. Les joueurs reçoivent une alerte rouge et sont kickés à 1 minute, puis EAM sauvegarde, arrête le serveur, fait une copie de sécurité, met le jeu à jour et redémarre le serveur.
- SteamCMD : si une mise à jour échoue, EAM vide les caches de SteamCMD, puis pour le dernier essai réinstalle une copie neuve de SteamCMD (une copie bloquée peut échouer sans fin alors qu'une neuve fonctionne).
- Mise à jour automatique : Steam est vérifié toutes les 10 minutes (au lieu de toutes les heures). Une mise à jour qui échoue est retentée aux vérifications suivantes (3 essais au plus), au lieu d'être abandonnée. Le serveur est toujours redémarré, même si la mise à jour échoue.
- La version du jeu installée est relue dans les fichiers du jeu : une mise à jour faite en dehors d'EAM (SteamCMD à la main) est reconnue, sans mise à jour en double.

## 0.9.31 (2026-11-12) - Mise à jour du jeu depuis EAM
- Corrigé : la mise à jour du jeu depuis EAM pouvait échouer à chaque essai (« Failed to get manifest request code, 'Access Denied' », « state 0x6 »). Entre deux essais, EAM vide maintenant les caches de SteamCMD et le téléchargement inachevé du jeu (rien du jeu installé ni des sauvegardes n'est touché), puis réessaie.

## 0.9.30 (2026-11-11) - Wipes programmés à l'heure d'un redémarrage
- Corrigé : un wipe programmé à la même heure qu'un redémarrage (par exemple 04:55 et 18:55) était refusé (« not_running ») parce que le serveur était déjà en train de s'arrêter, et n'était donc jamais fait. Il attend maintenant que le serveur soit de nouveau en ligne (30 minutes au plus), puis se fait.

## 0.9.29 (2026-11-11) - Lecture des structures encore plus discrète
- La lecture de la base de la sauvegarde se fait au plus toutes les 10 minutes (au lieu de 3) : un petit ralentissement d'environ 1 s du jeu avait été vu au même rythme. Si une lecture dure plus de 0,3 s, sa durée est écrite dans le journal du serveur.

## 0.9.28 (2026-11-11) - Le moins de demandes possible au jeu
- La liste des structures est maintenant lue directement dans la base de la sauvegarde (global.db), en lecture seule : le jeu n'est plus sollicité du tout, aucun gel, quel que soit le nombre de joueurs. La page Structures, les limites et les tâches programmées ont donc à nouveau une liste à jour pendant que les joueurs jouent. Si la base ne peut pas être lue, EAM revient à l'ancienne méthode, seulement quand personne n'est connecté.
- Infos des joueurs connectés : avant, EAM demandait les détails de chaque joueur toutes les 5 secondes (14 demandes par seconde à 70 joueurs). Maintenant : tout de suite pour un joueur qui arrive, puis chacun à son tour environ toutes les 30 secondes. Avant un téléport vers un joueur (ou « getshiphere », ou une sortie de zone de pôle), sa position est relue juste avant.
- Copies d'inventaire automatiques : étalées sur l'intervalle (quelques joueurs à la fois) au lieu de tous les joueurs à la même seconde.

## 0.9.27 (2026-11-11) - Zéro gel pendant que des joueurs jouent
- EAM ne demande plus jamais au jeu la liste globale des structures tant qu'un joueur est connecté (le jeu se fige plusieurs secondes pendant cette lecture). La lecture automatique, et celle des tâches programmées (limites, nettoyage des Shared), se fait seulement quand personne n'est connecté ; sinon EAM utilise la dernière liste connue.
- Le bouton « Relire depuis le jeu » de la page Structures demande une confirmation quand des joueurs sont connectés.

## 0.9.26 (2026-11-11) - Plus de gel du serveur toutes les 3 minutes
- Corrigé : EAM demandait au jeu la liste de toutes les structures de l'univers toutes les 3 minutes (et toutes les 90 secondes après un échec). Sur un gros univers, le jeu se fige 6 à 7 secondes pendant cette lecture : un joueur qui changeait de planète à ce moment perdait la connexion (« Connection to playfield server lost »).
- La liste est maintenant lue au plus toutes les 10 minutes quand les limites de structures sont actives, et toutes les 30 minutes sinon. Un échec n'est plus retenté aussitôt. Le bouton « Actualiser » de la page Structures lit la liste tout de suite.

## 0.9.25 (2026-11-11) - Liaison avec le mod stable, téléport vers un joueur
- Corrigé : sur un serveur avec beaucoup de structures, la liaison entre EAM et son mod en jeu se coupait toutes les 90 secondes (la liste des structures dépassait 1 Mo). Pendant chaque coupure, les actions passant par le mod échouaient (téléport, don d'objets, kick...). Les grandes réponses sont maintenant acceptées.
- Une action lancée pendant une reconnexion attend quelques secondes la liaison au lieu d'échouer. Si la liaison tombe pendant l'action, l'erreur s'affiche tout de suite au lieu d'attendre la fin du délai.
- Un message du mod qui ne peut pas être traité est ignoré et noté dans le journal, au lieu de couper la liaison. La cause d'une coupure est maintenant écrite dans le journal du serveur.
- Téléporter vers un joueur : choix du joueur dans une liste des joueurs connectés (plus besoin du Steam ID). Le nom du joueur est aussi accepté.
- Téléporter vers une structure : on choisit d'abord le playfield (avec le nombre de structures, celui du joueur en premier), puis la structure dans la liste (nom, type, propriétaire, numéro), avec une recherche.

## 0.9.24 (2026-11-10) - On reste dans le champ de texte
- Corrigé : pendant qu'un serveur tourne, chaque mise à jour en direct faisait sortir du champ de texte en cours de saisie (annonces, réglages, chat, console...). Les mises à jour en direct ne changent plus que la barre du haut et l'avertissement ; l'onglet ouvert n'est plus touché (champ, défilement et listes déroulantes restent comme ils sont).

## 0.9.23 (2026-11-09) - Annonces automatiques
- Nouvel onglet « Annonces » (administrateurs) : une liste de messages envoyés en jeu à tour de rôle, un toutes les N minutes (1 à 1440), puis retour au premier. Affichage au choix : chat, fenêtre à l'écran ou alerte rouge. Option pour n'annoncer que lorsque des joueurs sont connectés.

## 0.9.22 (2026-11-08) - Messages en double
- Corrigé : les messages d'EAM dans le chat (arrivées/départs, messages programmés, chat depuis EAM, compte à rebours) s'affichaient 2 fois en jeu. La commande console « say » est affichée deux fois par le jeu : le mod EAM écrit maintenant dans le chat par l'API de chat du jeu (une seule ligne). Repli sur « say » si cette API n'est pas disponible.
- Le mod EAM est mis à jour au prochain démarrage de chaque serveur.

## 0.9.21 (2026-11-08) - Inventaire visuel
- Inventaire des joueurs affiché comme en jeu : barre d'outils (9 cases) et sac (7 × 7), avec l'image de chaque item, la quantité dans le coin et le nom au survol. Mêmes grilles pour les copies de sacs à dos.
- Les images et les noms viennent du serveur lui-même (scénario de RE1, de RE2…) : images du scénario (SharedData\Content\Bundles\ItemIcons), puis du jeu, puis d'EAH si copié avec le serveur, ou eam\icons pour ajouter les siennes.
- Inventaire en direct quand le joueur est connecté (rafraîchi toutes les 5 s). Joueur déconnecté : dernière copie connue.
- Modification seulement quand le joueur est déconnecté : quantités, retrait, ajout d'items ; mise en place à sa prochaine connexion, après une copie de son inventaire actuel.
- Corrigé : numéros des items dans les inventaires = Id + 8192 (et non 4096) ; noms du scénario qui priment sur ceux du jeu ; blocs sans numéro lus dans blocksmap.dat de la sauvegarde.

## 0.9.20 (2026-11-08) - Alerte rouge et mise à jour automatique du jeu
- Compte à rebours de redémarrage/arrêt : alerte rouge avec alarme (en plus du chat) à 5, 3, 2 et 1 minute ; à 1 minute les joueurs sont déconnectés, puis le serveur sauvegarde et redémarre. Plus de message à 4 minutes.
- Nouveau mode de message « Alerte rouge (avec alarme) » dans le chat et le planificateur.
- Mises à jour du jeu (onglet Gameplay) : EAM regarde sur Steam toutes les heures. « Prévenir seulement » (par défaut) ou « Mettre à jour automatiquement » (compte à rebours, sauvegarde, mise à jour SteamCMD, redémarrage). Une version déjà essayée n'est jamais réessayée.
- Corrigé : la vérification des versions Steam ne donnait rien quand SteamCMD manquait (serveur copié depuis EAH) ; EAM l'installe maintenant tout seul.

## 0.9.19 (2026-11-08) - Kick à 1 minute du redémarrage
- Voir 0.9.18 : le compte à rebours envoie un message à 5, 4, 3 et 2 minutes, puis déconnecte tous les joueurs à 1 minute.

## 0.9.18 (2026-11-08) - Compte à rebours de redémarrage
- Avant un redémarrage ou un arrêt avec compte à rebours : un message chaque minute des 5 dernières minutes (5, 4, 3, 2) qui demande de se déconnecter (FR/EN), comme EAH. À 1 minute, tous les joueurs sont déconnectés (kick), puis encore une fois juste avant la sauvegarde pour ceux qui seraient revenus. Annuler l'arrêt annule aussi le kick.

## 0.9.17 (2026-11-08) - Chat qui remontait tout seul
- Corrigé pour de bon : quand un serveur tourne, chaque mise à jour en direct (toutes les quelques secondes) remettait le chat, la console et les journaux tout en haut. Les positions de défilement sont maintenant relevées avant de reconstruire la page. On peut lire les anciens messages à la molette sans être renvoyé ailleurs, et la liste suit les nouveaux messages seulement si on est déjà en bas.

## 0.9.16 (2026-11-08) - Correctif démarrage après import
- Corrigé : une clé ajoutée par EAM dans dedicated.yaml (mot de passe telnet...) était décalée de 4 espaces quand le fichier en utilise 2. Empyrion ne pouvait plus lire le fichier et lançait une partie neuve. EAM reprend maintenant le décalage du fichier et répare une clé mal décalée.
- Le mod de jeu d'EAH (EPF) est aussi mis de côté lors d'un import « copier », en plus de son plugin (EPM).

## 0.9.15 (2026-11-08) - Import « copier » plus sûr
- Le dossier de sauvegarde (SaveDirectory) de l'ancien serveur est redirigé vers la copie : la copie ne joue jamais sur la sauvegarde de l'original.
- Le plugin d'EAH copié avec le serveur est mis de côté (pas effacé), puisqu'EAM remplace EAH.
- Les tâches EAH « Wipe all » deviennent des wipes de POI (c'est ce qu'elles font dans EAH), « all » = tous les playfields.

## 0.9.14 (2026-11-08) - 100 % portable
- Tout reste dans le dossier d'EAM (`data` à côté des .exe) : réglages, comptes, journaux, certificats, clés, SteamCMD, mises à jour et serveurs par défaut. Plus rien dans C:\ProgramData, rien sur un autre disque sans votre choix.
- Au premier démarrage, les réglages et comptes d'une ancienne version sont recopiés depuis C:\ProgramData\EmpyrionAdminManager (sans les serveurs de jeu). L'ancien dossier n'est pas effacé.
- Le fichier portable.txt n'est plus nécessaire.

## 0.9.13 (2026-11-08) - Dossier des serveurs au choix
- Les nouveaux serveurs ne vont plus dans C:\ProgramData : par défaut à côté du programme EAM (ex. F:\EAM\servers), ou dans le dossier choisi dans Paramètres.
- Import « copier » : choix du dossier de destination, taille à copier et place libre affichées, refus clair s'il manque de la place.
- La mise à jour automatique ne touche jamais au dossier servers à côté du programme.
- Chat, console et journaux : ne remontent plus tout en haut à chaque mise à jour en direct. Ils suivent les nouveaux messages seulement si on est déjà en bas.

## 0.9.12 (2026-11-08) - Import EAH fidèle
- Tâches EAH : les listes de playfields séparées par « # » sont bien découpées, « all » = tous les playfields, chaque tâche garde son état (active ou non) comme dans EAH, deux tâches à la même heure ne fusionnent plus, les tâches mensuelles restent mensuelles.
- Planificateur : nouveau rythme « Tous les mois ».
- Nom du serveur : le nom EAM (qui sert aussi de nom de dossier, ex. RE2) est séparé du nom affiché dans la liste des serveurs du jeu. À l'import, ce nom est repris de la config du serveur.
- Import « copier » : un fichier que Windows interdit de lire n'arrête plus la copie. Il est laissé de côté et listé clairement.

## 0.9.11 (2026-11-08) - Messages d'erreur clairs
- Plus jamais « Une erreur est survenue » tout seul : EAM affiche la vraie cause (par exemple le fichier qui n'a pas pu être copié et pourquoi).
- Import « copier » : message clair quand Windows interdit à EAM de lire un fichier du serveur à copier.

## 0.9.10 (2026-11-08) - Accès derrière Apache, nginx ou IIS
- Nouveau réglage « Port pour le serveur web » : si un serveur web de la machine gère déjà HTTPS pour un domaine, il peut renvoyer vers EAM sans qu'EAM croie que les visiteurs sont sur la machine. Adresse réelle des visiteurs reprise pour la protection contre les essais de mot de passe.

## 0.9.9 (2026-11-08) - Import plus sûr
- Import EAH en mode « copier » : refusé si l'ancien serveur tourne encore, pour ne jamais copier une sauvegarde en cours d'écriture.

## 0.9.8 (2026-11-07) - Ce qui manquait encore par rapport à EAH et EWA
- Chat : recherche dans tout l'historique, filtre par canal, défilement auto activable, couleur par canal, message privé à un joueur connecté.
- Joueurs : bannir ou débannir par SteamID (même un joueur jamais venu), bouton « Débannir » dans la liste des bannis, liste des factions avec leurs membres en ligne, lien vers le profil Steam.
- Vue d'ensemble : dernières alertes des 24 dernières heures, et badge « Mise à jour du jeu disponible » (EAM regarde sur Steam toutes les 3 heures).
- Sécurité : playfields exclus des statistiques et du suivi des positions.

## 0.9.7 (2026-11-07) - Messages de connexion, nom de l'admin, bases plus solides
- Chat : option pour annoncer « X a rejoint le serveur » et « X a quitté le serveur » (textes modifiables, pseudo Steam). Pas d'annonce pour les joueurs déjà là quand EAM redémarre.
- Chat : les messages écrits dans EAM s'affichent en jeu avec le nom de l'admin (« Adrien: bonjour »). Option dans Communauté.
- Vue d'ensemble : un clic sur un joueur en ligne ouvre sa fiche.
- Expulsion : se fait par Steam ID et passe par le mod EAM (repli par telnet). La réponse du jeu est notée dans le journal du serveur, avec un nouvel essai si le joueur est encore là après 10 secondes.
- Bases de données : sous forte charge, les écritures d'EAM sur une même base passent chacune leur tour (plus d'erreur « database is locked » ni d'écriture perdue sous Windows) ; réglage SQLite recommandé (WAL + synchronous NORMAL), jamais de corruption même en cas de coupure.
- Tests anti-corruption : deux serveurs écrits en même temps par 18 tâches, et programme tué en pleine écriture, vérifiés à chaque envoi sous Windows.

## 0.9.6 (2026-11-07) - Correctif Windows
- Installation de scénario (Reforged Eden depuis le Workshop) : corrige l'erreur « accès refusé » quand Windows (antivirus, indexation, OneDrive) bloque un instant le dossier qui vient d'être copié. EAM réessaie, puis déplace fichier par fichier. Même protection pour les sauvegardes, les mods, les structures et le renommage d'un serveur.
- Si le remplacement d'un scénario échoue, l'ancienne version est remise en place.

## 0.9.5 (2026-11-07) - Import EAH, historique des sacs à dos, mise à jour automatique
- Import en un clic d'un serveur qui utilisait EAH : EAM lit seul ses bases chiffrées et ses réglages. Joueurs, notes et marqués, chat (90 jours), historiques (actions, kicks, bans, positions, intrusions), copies des sacs à dos, structures et leur historique, statistiques, réglages (MOTD, filtre, chatbot, Discord, limites, wipes), tâches planifiées (importées désactivées), modèles d'inventaire. Le serveur peut être copié dans EAM, utilisé tel quel, ou ses données ajoutées à un serveur EAM existant.
- Historique des sacs à dos : copie régulière du sac des joueurs connectés et à chaque mort, voir une copie, la rendre ou donner les objets en plus, inventaires à la mort de tous les joueurs, copies gardées, modèles d'inventaire.
- Mise à jour automatique : EAM cherche une nouvelle version sur GitHub toutes les heures, « Mise à jour disponible » en haut du menu, mise à jour en un clic sans toucher aux données ni arrêter les serveurs de jeu (copie de l'ancienne version gardée, retour arrière si la copie échoue).
- Joueurs : connectés en tête de liste et entourés en vert, mode dieu, notes des admins et joueurs marqués, jamais banni automatiquement, faction, ressources de plans, remise à zéro de la survie ou du temps de jeu, copies du fichier joueur, « prendre sa place », expulser tout le monde.
- Sauvegardes : sauvegarde des structures seules, sauvegardes gardées pour toujours, restauration partielle (structures ou fichier d'un joueur), suppression après N jours, espace disque minimum.
- Planificateur : suites d'actions avec délais, sauvegarde des structures, nettoyage du dossier Shared, contrôle des limites, nettoyage des joueurs inactifs et des copies de sacs à dos, wipe d'un système solaire entier avec exceptions.
- Monde : sanction des structures en trop (données à une faction puis détruites), nombre total de structures par joueur, structures publiques abandonnées, wipe seulement si le propriétaire n'est pas venu.
- Communauté : les joueurs peuvent repartir à zéro eux-mêmes (nombre gratuit puis délai).
- Mod EAM 0.9.5.

## 0.9.0 (2026-11-07) - Étapes 6 à 9 : monde, communauté, sécurité, outils
- Structures : liste complète (filtres par type, playfield, propriétaire, alimentation), fiche détaillée (blocs, appareils, objets), renommer, changer de propriétaire, déplacer (vers un playfield, une position ou un joueur), exporter, cloner, détruire (exportée d'abord), restaurer depuis la bibliothèque d'EAM, historique de chaque structure.
- Plans (.epb) : import, liste, apparition dans le jeu. Nettoyage du dossier Shared (dossiers de structures disparues mis de côté, jamais effacés).
- Limites par joueur ou faction (nombre, classe, blocs, par playfield), avertissement puis suppression après délai ; wipes automatiques (structures non visitées, playfields de départ) ; playfields réservés à certains joueurs ou factions.
- Playfields : liste, chargement, wipe ; carte 2D/3D des structures et joueurs ; carte de la galaxie.
- Chatbot des joueurs (préfixe au choix) : aide, infos, heure, prochain redémarrage et wipe, message privé, soin quotidien, kit de survie, ramener/aller à son vaisseau, détruire, redémarrage par les admins en jeu, commandes personnalisées.
- Alertes (mots surveillés, événements graves) avec son et notification, traduction des messages du chat, filtre d'insultes (avertissements puis bannissements progressifs), joueurs muets, message du jour, bienvenue, message à l'entrée d'un playfield.
- Pont Discord : chat global dans les deux sens, salons de faction, salon des admins pour les alertes.
- Sécurité : anti-triche (objets interdits, piles trop grandes, vie et nourriture, crédits qui sautent, bannissement automatique possible), journal des attaques de bases, historique « que s'est-il passé ici » (positions des joueurs et structures sur 14 jours), suivi d'un joueur, contrôle des pôles, téléportation d'urgence à la déconnexion, protection contre le flood telnet.
- Statistiques sur 7 jours : joueurs, FPS, mémoire, playfields, morts, cœurs posés et retirés, avec conseils.
- Let's Encrypt : certificat HTTPS gratuit, renouvelé tout seul.
- Gestionnaire de mods : installation (.zip ou .dll), activer, désactiver, supprimer (gardé de côté), édition des fichiers de réglages avec copie de l'ancien.
- Autominer : mineurs virtuels achetés avec des crédits, carburant, stock limité, 13 minerais par défaut.
- Événements : inscriptions des joueurs, départ avec kit et téléportation, inventaire mis de côté et rendu, retour à la position d'origine (même s'ils étaient déconnectés).
- Maintenance : compactage des bases, nouveau départ pour une nouvelle saison (sauvegarde avant), fichiers joueurs abîmés, convertisseur de numéros d'objets.
- Mod EAM 0.9.0 : structures, export/import, apparition, déplacements, statistiques du jeu.

## 0.5.0 (2026-11-07) - Étapes 4 et 5 : sauvegardes, planificateur, options, scénarios, joueurs
- Sauvegardes de chaque serveur : partie (Saves\Games\<nom>), plans des joueurs, adminconfig.yaml, options et données EAM. Création à chaud, téléchargement, suppression, restauration (serveur arrêté, avec sauvegarde de sécurité avant), conservation des N dernières automatiques, copie dans un dossier Google Drive / OneDrive.
- Planificateur : redémarrage (avec avertissements et sauvegarde avant), arrêt, démarrage, sauvegarde, message, commande console, wipe de playfields, nettoyage des journaux, mise à jour du jeu. Heures fixes par jour de la semaine ou intervalle ; « Lancer maintenant ».
- Options : toutes les options de dedicated.yaml (actives ou en commentaire dans le modèle du jeu, avec leur aide), nom de la sauvegarde, scénario, mode, graine, édition du fichier complet, et toutes les options de jeu de la sauvegarde (gameoptions.yaml).
- Scénarios : liste des scénarios installés, installation et mise à jour de Reforged Eden 1 et 2 (ou de tout scénario) depuis le Steam Workshop, import depuis un dossier, suppression.
- Joueurs : tous les joueurs vus, fiche détaillée, inventaire (modifiable), crédits, expérience et points, objet à donner (catalogue traduit du scénario), téléportation, soin, plan terminé, message (remis à la prochaine connexion s'il est hors ligne), expulsion, ban/déban, liste des bannis, rôles (adminconfig.yaml), historique complet des actions et des connexions.
- Mod EAM 0.5.0 : nouvelles commandes (inventaire, crédits, expérience, téléportation, plans, bannis) avec réponse du jeu.

## 0.3.2 (2026-11-07) - Direct plus réactif, barre du haut
- Joueurs actualisés toutes les 5 secondes, factions toutes les 15 secondes et immédiatement quand un joueur change de faction (création, départ, suppression).
- Les écrans ne sont mis à jour que si quelque chose a vraiment changé (pas de trafic ni de redessin inutile).
- Page d'un serveur : nom, pastille d'état et boutons (Arrêter, Redémarrer, Forcer l'arrêt...) regroupés dans la barre du haut, plus de double en-tête.

## 0.3.1 (2026-11-07) - Corrections
- Le mod EAM ne se chargeait pas : le jeu attend Content\Mods\EAM\EAM.dll (même nom que le dossier). Le DLL s'appelle maintenant EAM.dll ; l'ancien EamMod.dll est retiré automatiquement.
- « Forcer l'arrêt » ou « Arrêter » n'est plus pris pour un plantage suivi d'un redémarrage automatique quand des processus du jeu mettent du temps à se fermer.

## 0.3.0 (2026-11-07) - Mod EAM et vue en direct / EAM mod and live view
- Mod EAM écrit à neuf, installé et mis à jour automatiquement dans chaque serveur à chaque démarrage (Content\Mods\EAM).
- Lien local uniquement (127.0.0.1), une clé secrète différente par serveur, aucun port ouvert sur Internet.
- Vue en direct : joueurs en ligne (faction, playfield, niveau, ping, temps de connexion), playfields actifs (joueurs, FPS, mémoire, structures), FPS du serveur.
- Processeur et mémoire utilisés par chaque serveur (tous ses processus).
- Chat en direct, historique conservé 90 jours dans la base du serveur, envoi d'un message dans le chat ou en fenêtre à l'écran des joueurs.
- Notifications quand un joueur se connecte ou se déconnecte.
- Base de données propre à chaque serveur (chat, joueurs vus, temps de jeu).

## 0.2.0 (2026-11-07) - Serveurs / Servers
- SteamCMD intégré : téléchargé automatiquement au premier besoin, dans le dossier d'EAM.
- Création d'un serveur avec le nom de son choix (nom EAM, dossier et nom dans la liste du jeu), renommable ensuite.
- Installation, mise à jour et vérification des fichiers d'Empyrion depuis EAM, avec progression en direct (branche stable ou expérimentale).
- Plusieurs serveurs séparés : un dossier par serveur, ports attribués et vérifiés automatiquement, configuration propre à EAM (dedicated-eam.yaml) jamais écrasée par Steam.
- Une seule opération à la fois par serveur (protection contre la corruption).
- Démarrer, arrêter avec avertissement des joueurs et compte à rebours (annulable), redémarrer, forcer l'arrêt.
- Surveillance : détection des plantages, redémarrage automatique, suspension après 3 plantages en 15 minutes.
- Console telnet, journal du jeu et journal EAM de chaque serveur.
- Tableau de bord : liste des serveurs et leur état en direct.

## 0.1.0 (2026-11-07) - Fondations / Foundations
- Moteur EAM : service Windows ou mode portable, base de données SQLite, journaux quotidiens.
- Interface unique (fenêtre de bureau + navigateur), français et anglais.
- Premier compte administrateur créé uniquement sur la machine d'EAM.
- Comptes et rôles : propriétaire, administrateur, game master, modérateur, lecture seule.
- Connexion sécurisée : mots de passe chiffrés (PBKDF2), blocage après 5 échecs, sessions coupées si le mot de passe ou le rôle change.
- Tableau de bord en direct : processeur, mémoire, disques, mémoire d'EAM.
- Accès à distance en HTTPS (désactivé par défaut), certificat auto-signé ou personnel.
- Scripts d'installation et de désinstallation du service Windows.
