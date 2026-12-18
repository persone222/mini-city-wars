# Mini City Wars (Roblox) — v16.9

Jeu de strategie/tycoon fait maison, inspire du concept de Mini City Wars :
construis ta ville, fais tourner l'economie, recherche des technologies, recrute une armee et conquiers les autres joueurs.

## Comment importer le jeu

1. Telecharge le fichier `MiniCityWars.zip` (ou `MiniCityWars.rbxlx`)
2. Ouvre **Roblox Studio**
3. Menu **File > Open from File...** et selectionne `MiniCityWars.rbxlx`
4. **F5** pour tester en solo, ou **File > Publish to Roblox** pour jouer a plusieurs

## Nouveautes v16.9 (gros correctif d'affichage)

### Les fenetres vides sont reparees !
- **C'etait ca le vrai probleme** : le contenu des fenetres (cartes d'ACHETER, 100 commandes admin, DISPOSITION, VOYAGE, INVENTAIRE...) etait rendu DERRIERE le fond des fenetres
- Avant la v16.8 on le voyait "en transparence", et des que les fenetres sont devenues opaques, le contenu a disparu
- Le jeu force maintenant le bon mode d'affichage : tout le contenu s'affiche AU-DESSUS des fenetres

### Bouton CHAT supprime
- Le bouton rond CHAT a gauche a ete retire (et toute la fenetre chat avec)

## Nouveautes v16.8 (correctifs)

### Commandes admin reparees (le vrai bug !)
- Les 100 commandes du panneau ADMIN ne faisaient rien a cause d'un bug dans le code du serveur
- Le panneau s'ouvrait et le code etait accepte, mais chaque clic sur une commande plantait silencieusement
- Maintenant : clique sur une commande admin = elle s'execute vraiment !

### Categories bien visibles dans ACHETER
- Nouvelle barre d'onglets TOUS / MILITAIRE / CIVILE / BUREAU / DIVERS en haut de la fenetre
- La categorie est aussi ecrite **sur chaque carte** de batiment (ex : "MILITAIRE | 25 000$"), impossible de la rater

### Fenetres opaques
- Toutes les fenetres du jeu sont maintenant **totalement opaques** (avant elles etaient semi-transparentes)

### Important
- Verifie en bas a droite que le badge affiche **MiniCityWars v16.8**. Si tu vois une autre version, tu as ouvert un vieux fichier !

## Nouveautes v16.7

### Code admin corrige
- Le code du panneau ADMIN est maintenant **Mmmmm@19Lllll@14** (sans etoile au debut)

### Fin du bonus "batiment militaire"
- Construire un batiment militaire ne donne **plus d'unites gratuites**
- Tes soldats viennent des garnisons de tes batiments militaires (ils defendent et se battent) et des commandes admin
- Le bouton MILITAIRE reste dedie aux **ordres de deplacement** (AVANCER / RETOUR AUX POSTES) et aux missiles

### Categories dans ACHETER
- La page ACHETER a maintenant 5 onglets : **TOUS / MILITAIRE / CIVILE / BUREAU / DIVERS**
- MILITAIRE : casernes, usines de chars, silos de missiles, defenses AA, radar, bunker, prison...
- CIVILE : maisons, hopitaux, ecoles, magasins, restos, loisirs...
- BUREAU : usines, centrales, banque, mines, imprimerie, studio TV...
- DIVERS : routes, parcs, fontaines, statue, pont, cascade, eau

## Nouveautes v13

### Monnaie premium : gemmes
- **Gemmes** : nouvelle monnaie rare, gagnee via les meteorites, le tresor hebdo, les tropees, la saison classee et la boutique
- Affichee dans le HUD et dans tes leaderstats

### Decoration vivante
- **Citoyens NPC** qui marchent dans les rues de ta ville
- **Voitures** qui circulent entre tes batiments
- **Avions** qui traversent le ciel
- **Oiseaux, arbres et fleurs** decoratifs

### Personnalisation
- **6 couleurs de ville** au choix (dans la boutique)
- **5 skins de batiments** : Classique, Noel, Halloween, Futuriste, Or
- **Cycle jour/nuit** : les fenetres s'allument la nuit !
- **Camera libre** avec zoom jusqu'a 500, et **mode PHOTO** pour cacher l'interface

### Competition
- **8 trophees** avec fenetre dediee (TROPHEES)
- **Palmares permanent** : Meilleur Attaquant, Meilleur Batisseur, Riche le Plus Rapide
- **Saison classee mensuelle** avec remise a zero et recompenses
- **Tournoi du vendredi 20h** (bracket automatique)
- **Evenements saisonniers** : Halloween (octobre), Noel (decembre), Paques (avril)
- **Meteorites** a collecter, **tresor hebdomadaire**, **code limite** V13BONUS
- **Boutique** de cosmetiques (fenetre BOUTIQUE)

## Nouveautes v16.6 (admin repare, routes, ordres militaires)

- **Panneau ADMIN repare** : les 100 commandes etaient empilees au meme endroit (invisible) a cause d'un
  bug de layout -> maintenant elles s'affichent en liste apres avoir entre le code.
- **DISPOSITION reparee** : meme bug, les 3 boutons (DEMOLIR / ROUTE / EAU) etaient superposes ->
  les 3 sont maintenant cliquables. Construis tes routes et plans d'eau !
- **MILITAIRE refait** : le bouton sert maintenant UNIQUEMENT a donner des ordres :
  - **ORDRE : AVANCER** -> clique sur le sol, un fanion vert apparait et tes escouades y marchent
    (elles continuent a tirer sur les ennemis sur le chemin) ;
  - **ORDRE : RETOUR AUX POSTES** -> tes soldats regagnent leur garnison.
  - Toujours dedans : tes 6 escouades, les munitions, et les missiles (avec silo obligatoire).
- **Plus d'achat d'unites** : tu gagnes maintenant des soldats en construisant des batiments militaires
  (Caserne +5, Caserne 2 +8, Bunker +4, Tour de defense +3, Prison +3, Radar +3, Antenne +2,
  Usine de tanks +2 tanks, Heliport +1 helico, Aeroport +1 jet, DefenseAA +4, Silo +2,
  Centre de commandement +6). Demolir un batiment militaire retire ses unites.

Badge en bas a droite : **v16.6**.

## Nouveautes v16.5 (inventaire, disposition, escouades, missiles)

- **Bouton UNITES retire** des boutons ronds.
- **3 boutons en bas** : INVENTAIRE, DISPOSITION, MILITAIRE.
- **Inventaire** : quand tu cliques sur un batiment dans la page ACHETER, il est **achete et va dans ton inventaire**
  (l'argent est depense a l'achat). Dans l'inventaire, chaque objet a **PLACER** (pose sur ta parcelle, gratuit)
  ou **VENDRE** (rembourse 50%). L'inventaire est sauvegarde.
- **DISPOSITION** : DEMOLIR un batiment, construire des **ROUTES**, construire de l'**EAU** (nouveaux plans d'eau).
- **MILITAIRE** : en haut tes **6 ESCOUADES** (tes unites reparties automatiquement), puis les classes,
  et **en bas la section MISSILE** : le bouton ENVOYER UN MISSILE ne marche que si tu possedes un **SILO A MISSILES** pose.
- **Nouveaux batiments** : SiloMissile (25000$, obligatoire pour lancer des missiles),
  DefenseAA (12000$, defense antiaerienne : intercepte les missiles ennemis + garnison),
  Water (50$, plan d'eau decoratif). Total : **79 batiments**.

Badge en bas a droite : **v16.5**.

## Nouveautes v16.4 (interface alliegee)

- **Boutons du bas supprimes** (INVENTAIRE, MILITAIRE, MENU, ACHETER, VENDRE, ANNULER) : plus rien en bas de l'ecran.
- Pour construire : ouvre **ACHETER** (en haut) puis **clique directement sur un batiment** dans la page -> il se construit sur ta parcelle (re-clique sur le meme batiment pour annuler).
- **VENDRE** (demolir) devient un petit bouton en haut a cote de VOYAGE.
- **UNITES** et **MENU** (classement, code bonus, impots) deviennent des boutons ronds a gauche.
- **Boutique supprimee** : le bouton rond BOUTIQUE, la fenetre, les skins/couleurs/packs payants ont ete retires.
- **Bouton ADMIN repare** : le rond rouge ADMIN ouvre maintenant le panneau (code + 100 commandes) ; le bouton fermer de la fenetre marche aussi.

Badge en bas a droite : **v16.4**.

## Nouveautes v16.3 (fix bouton ACHETER + warning Artillery)

Le jeu demarrait mais le clic sur ACHETER n'ouvrait rien :

- **Cause** : le serveur ne creait pas de leaderstats pour Artillery, Submarine, Warship, General et Mercenary.
  Le client restait bloque sur `WaitForChild("Artillery")` ligne 322, et TOUT ce qui etait cree apres
  (fenetre TOUS LES BATIMENTS, boutons, boutique, admin...) n'existait jamais.
- **Fix** : le serveur cree maintenant une leaderstat pour CHAQUE unite de `Config.UnitStats` (a 0 pour un nouveau joueur).
- Le warning `Infinite yield possible on ... WaitForChild("Artillery")` a disparu.

Badge en bas a droite : **v16.3**.

## Nouveautes v16.2 (correction du bug "ecran vide")

Le badge s'affichait mais le reste restait vide : le script serveur mourait au chargement.
Deux bugs trouves et corriges :

1. **Connexion `Players.PlayerAdded` manquante** : les nouveaux joueurs n'avaient jamais de parcelle
   ni de `leaderstats`, donc le client restait bloque sur `WaitForChild("leaderstats")` et l'ecran restait vide.
   C'etait la vraie cause racine du probleme.
2. **`adminCustom` declaree au mauvais endroit** (au milieu d'une fonction a cause d'un patch v15) :
   la table n'existait pas au chargement -> `attempt to index a nil value (global 'adminCustom')` -> le serveur mourait.

Le script serveur a ete teste avec un simulateur Lua (stubs Roblox) : il charge maintenant sans aucune erreur.
Le badge en bas a droite affiche **v16.2** pour verifier que tu as bien la bonne version.

## Nouveautes v16

### CORRECTION MAJEURE : le jeu ne se lance plus bugge !
- Le crash `attempt to call a nil value` au lancement (ligne 1103) est repare : la fonction basicBuilder etait utilisee avant d'etre definie, ce qui tuait tout le script serveur (d'ou le chargement infini des leaderstats). Tous les batiments V14/V15 sont de nouveau constructibles.

### Soldats qui poursuivent les ennemis
- Les soldats NPC ne restent plus sur place : ils **poursuivent** tout ennemi a moins de 110 studs (vitesse 12), tirent des 45 studs, et **retournent a leur poste** quand il n'y a plus d'ennemi (limite d'eloignement 150 studs)
- Ils epargnent maintenant les **allies** de leur proprietaire !

### Les bots defendent aussi leurs villes
- Les villes neutres (Village tranquille, Cite marchande, Empire rouge, MEGACITE) ont leurs **propres garnisons** de soldats NPC dans leurs batiments militaires
- Ces soldats poursuivent et tirent sur les joueurs qui s'approchent de leur ville

### Guerre de garnisons
- Quand tu attaques un joueur ou un bot, ses soldats se battent contre ton armee :
  - Tu perds des soldats selon la puissance de ses garnisons
  - Tes soldats blessent (et peuvent tuer) ses garnisons, qui respawnent apres
  - La puissance des garnisons s'ajoute a la defense dans TOUS les combats (attaques, events, raids de bots)

### Alliances officielles avec drapeau et couleur partagee
- Dans la fenetre ALLIANCES, choisis maintenant une **couleur de drapeau** (6 couleurs : Rouge, Bleu, Vert, Violet, Or, Turquoise) avant de proposer l'alliance
- Quand l'alliance est acceptee : un **drapeau plante aux DEUX bases** avec le nom de la couleur, annonce a tous les joueurs
- Rompre l'alliance retire les drapeaux

## Nouveautes v15

### Nouvelle interface
- **Petits boutons en haut de l'ecran** : ACHETER (ouvre la page de TOUS les batiments), PAYS (te teleporte directement devant ta base !), VOYAGE (liste des bases adverses ou te faire teleporter)
- **Boutons ronds sur le cote gauche** : RECHERCHE (arbre de recherche), ADMIN, ALLIANCE, QUETES, CHAT, TROPHEES, BOUTIQUE

### PANNEAU ADMIN avec code secret (100 commandes !)
- Nouveau bouton rond **ADMIN** a gauche : ouvre une page avec une ligne pour entrer le code admin
- Une fois le code accepte, tu debloques **100 commandes** classees par categorie : argent (jusqu'a +1 milliard$, pour toi ou tous), gemmes, unites (soldats/tanks/helicos/jets), recherche, ressources, population, evenements (10 events declenchables individuellement), meteo (4), heure du jour (4), monde (nettoyer parcelles, dettes, skins, encheres, quetes, trophees, faire grandir les bots), saison, perso (invincible, vitesse, super saut, teleportation)
- Les vrais admins (proprietaire du jeu) y ont aussi acces directement

### Garnisons : soldats NPC dans tes batiments militaires !
- Chaque batiment militaire construit fait maintenant spawn un **soldat NPC** devant, avec un nom flottant et ses PV
- Il **tire une balle** (projett neon anime) sur tout ennemi qui s'approche, avec des **degats selon la rarete** du batiment
- S'il meurt, il **respawn** devant son batiment apres un temps de regeneration
- Raretes : Commun (100 PV, 10 deg), Rare (220 PV, 25 deg), Epique (400 PV, 45 deg), Legendaire (700 PV, 80 deg)
- Caserne et Caserne 2 = Commun | Tour de defense, Bunker, Prison, Antenne radio = Rare | Usine de tanks, Usine de missiles, Radar = Epique | **Centre de commandement = Legendaire**

### Boutique : packs payants en gemmes
- 10 nouveaux packs achetables avec des gemmes : argent, soldats, tanks, munitions, bois, nourriture, energie, population, effacer sa dette

### Corrections
- Nettoyage des garnisons quand un joueur quitte la partie

## Nouveautes v14

### 40 nouveaux batiments (101-140) !
Ta ville passe de 36 a **76 batiments** constructibles :

Culture & loisirs : Cascade artificielle, Zoo, Aquarium, Cinema, Bowling, Piscine municipale, Parc d'attractions (montagnes russes), Manege, Fontaine, Statue a ton effigie, Pont decoratif, Cimetiere

Education & culture : Bibliotheque, Creche, Imprimerie (theme quetes), Studio de television

Services publics : Caserne de pompiers 2, Tribunal, Prison, Mairie, Megahopital (+30 population), Gratte-ciel, Tour d'observation, Chateau d'eau

Militaire : Antenne radio (moral armee +3%), Satellite de communication (recherche), Usine de missiles (-1 munition par missile !), Centre de commandement (+5% armee), Depot de munitions (production passive)

Industrie & energie : Raffinerie de petrole, Ferme solaire, Recyclage, Decharge, Marche aux puces, Serre

Commerces & restauration : Restaurant gastronomique, Kebab, Pizzeria, Boulangerie, Magasin de meubles

### Correction de bug importante
- **Parc, Hopital et Radar** (batiments de la V1) n'avaient JAMAIS pu etre construits : ils n'avaient aucun modele ! C'est repare, les 3 sont maintenant constructibles.

Notes honnetes :
- Tour d'observation : la mini-carte est deja disponible pour tous, la tour est donc surtout decorative et donne des revenus
- Imprimerie : theme, pas d'acceleration reelle des quetes
- Les "bonheur" des descriptions sont mappes sur revenus/population/moral de l'armee (pas de stat bonheur separee)

## Nouveautes v12 — TOUT ce qui etait en attente est la !

### Campagne solo (49)
- **10 niveaux de campagne** : du Camp de bandits (300 pw) a la MEGACITE PRIMEVALE (15 000 pw) !
- Chaque niveau conquis rapporte de 1000$ a 60 000$. Echec = -10% de soldats. Bouton dans MENU > CAMPAGNE SOLO

### Quetes quotidiennes & hebdomadaires (58)
- **2 quetes quotidiennes** (rebondissent chaque jour) : construire, gagner de l'argent, attaquer, recruter...
- **1 quete hebdomadaire** qui tourne chaque semaine
- Tout se reclame dans la fenetre QUETES (les missions classiques y sont toujours)

### Encheres (62)
- **Toutes les 4 minutes**, un batiment rare (Centre commercial, Banque, Mine d'or, Barrage...) est mis aux encheres !
- Enchere dans MENU > ENCHERES : la meilleure offre gagne, le batiment est livre gratuitement dans ta ville
- Les encherisseurs devances sont rembourses automatiquement

### Artisanat (63)
- 4 recettes dans MENU > ARTISANAT : bois -> argent, nourriture -> soldats, bois+energie -> munitions, et le **Coffre de guerre** (butin aleatoire : 5000$, 5 tanks ou 25 soldats !)

### Boussole (66)
- Bouton **CIBLER** dans la fenetre PAYS : une fleche doree en haut de l'ecran te guide vers le joueur choisi (distance affichee en direct)

### Monde : iles/ponts (70), tunnels (71), zones neutres (72)
- **Ponts en bois** decoratifs reliant les parcelles entre elles
- **Tunnels secrets** : la porte noire au coin de chaque ville te teleporte vers une ville aleatoire !
- **3 usines abandonnees** a conquerir sur la map : approche-toi et capture (1500$) pour +300$/cycle pour toujours

### Chat ville (73)
- Bouton **CHAT** a gauche : chat de ville avec le tag de ta guilde, cooldown 2s anti-spam

### Guerre de guildes (75)
- **Toutes les 10 minutes** : la guilde avec la plus grande puissance cumulee gagne — chaque membre recoit +2000$ !

### Dons de batiments (77)
- MENU > DON & VOTE : offre un batiment de ta ville a un allie (il apparait directement dans sa ville)

### Vote de bannissement (79)
- Un joueur soupconne de triche ? Lance un **vote de bannissement** (MENU > DON & VOTE) : majorite requise (min. 3 votes, 60s)

## Nouveautes v11

### Boss & evenements mondiaux
- **MEGACITE, le boss final** : un 4e bot extremement puissant (puissance x4, 16 batiments au depart) qui grandit sans arret. Conquiers-le si tu oses !
- **Vague de zombies** : evenement mondial, ta defense doit atteindre la vague (300 + 100 x niveau de ville). Succes = +400$, echec = -10% de soldats
- **Invasion alienne** : evenement cooperatif, TOUS les joueurs s'unissent ! Puissance totale du serveur vs 2000 + 500 x joueurs. Succes = +1500$ pour chacun
- **Chef de gang** : un joueur au hasard affronte le gang (puissance 800). Victoire = +500$, defaite = -10% d'argent

### Progression
- **Niveaux de ville** : 1 niveau tous les 10 batiments (+2% revenus par niveau, affiche en haut a gauche)
- **Grades de joueur** : Recrue > Soldat > Capitaine > Colonel > General > Marechal (selon ta puissance militaire, affiche partout)
- **PRESTIGE** (100 000$) : tu perds ta ville, tes unites et ta recherche, mais tu gagnes **+10% de revenus PERMANENTS par prestige** (cumulable) et +2 niveaux de ville ! Double-clic pour confirmer
- **2 nouvelles recherches** : Fortification (+5% defense/niveau) et Urbanisme (+2% revenus/niveau)

### Casino, loterie & coffres
- **Casino** (MENU > PROGRESSION & SOCIAL) : parie 1000$ — 47% de chance de doubler, 5% de gagner x5 !
- **Loterie** : toutes les 10 minutes, un joueur au hasard gagne 2500$ (annonce a tout le monde)
- **Coffres au tresor** : toutes les 90 secondes, un coffre dore apparait sur la map (max 3). Cours dessus pour +500$ !

### Monde
- **10e parcelle de ville** : 2 nouvelles parcelles debloquables (etagement)
- **Biomes** : tes parcelles sont maintenant en plaine, desert, neige ou ile (cycles de 4)
- **Mini-carte** (a gauche) : position de tous les joueurs et bots en temps reel (bleu = joueur, rouge = bot, vert = toi)

### Social
- **Guildes** : fonde la tienne (5000$) ou rejoins celle d'un autre. Ton nom de guilde s'affiche dans le classement et le panneau PAYS
- **Echange d'argent** : envoie de l'argent a un autre joueur (taxe de 10%)
- **Renforts de defense** (2000$) : protege la ville d'un allie pendant 60s (+1000 de defense)
- **Profil joueur** : bouton MON PROFIL pour voir ton resume (grade, guilde, prestige, niveaux...)

### Note honnete sur la liste 50-80
Implemente : 50, 51, 52, 53, 54, 56, 57, 60, 61, 67, 68, 69, 74, 76, 78, 80 + partiellement 55 (recherches), 64 (demolition rembourse en bois), 59 (deja fait en v10).
Reportes en v12 : 58 (quetes), 62 (encheres), 63 (artisanat), 66 (boussole), 70 (ponts), 71 (tunnels), 72 (zones neutres), 73 (chat), 75 (guerre de guilde), 77 (dons de batiments), 79 (vote de bannissement).

## Nouveautes v10

### Economie & ressources
- **Nourriture** : les Fermes en produisent (+3/cycle), ton armee en consomme ! Si tu es a court : FAMINE, des soldats desertent
- **Energie** : Centrale (+10), Eolienne (+4), Barrage (+25) la produisent ; usines, banques, musee... en consomment. Manque d'energie = rien de casse, mais surveille ton solde
- **Impots reglables** (MENU > ECONOMIE) : Faibles (-15% revenus, immigration) / Normales / Elevees (+20% revenus, les citoyens partent)
- **Inflation** : au-dela de 1M$ tes revenus -20%, au-dela de 5M$ -40%
- **Interets bancaires** : avec une Banque, +2% de ton argent toutes les 10s (max +1000$)
- **Prets** : emprunte 5000$ (MENU), remboursement auto de 200$/cycle (6000$ au total)
- **Marche noir** (600$) : 55% +15 soldats, 25% +1 tank... 20% ARNAQUE !
- **Bonus quotidien croissant** : +500$ x ta serie de jours consecutifs (max 5000$)
- **Taxes de guerre** : chaque victoire rapporte +500$ supplementaires

### Militaire & combat
- **5 nouvelles unites** : Artillerie (1500$), Sous-marin (3000$, surprise : defense ennemie -25%), Navire de guerre (5000$), General (10000$, +10% puissance d'armee chacun, max 3), Mercenaires (40$ mais ils desertent peu a peu !)
- **Munitions** : achete-en dans MILITAIRE (25$ piece), chaque attaque en coute 10
- **Missile balistique** (8000$ + 5 mun.) : detruit 2 batiments ennemis d'un coup !
- **Radar (nouveau batiment)** : 50% de chance d'intercepter un missile ou un espion
- **Espion** (2000$) : vole les infos detaillees de l'ennemi (argent, unites, puissance)
- **Saboteur** (3000$) : desactive une tour de defense ou un Radar ennemi
- **Occupation** : 35% de chance apres une victoire d'occuper la ville ennemie 60s et de toucher 20% de ses revenus
- **Capitulation** : la ville occupee peut payer 3000$ pour arreter le tribut (MENU)
- **Indemnite de reconstruction** : quand tes batiments sont detruits, tu recuperes 25% de leur valeur
- La **defense automatique** existe deja : tes Tours + armee ripostent seuls

### IA & solo
- **3 BOTS avec personnalites** : Village tranquille (Batisseur, facile), Cite marchande (Commercant, moyen), Empire rouge (Agressif, difficile !)
- Chaque bot grandit a sa vitesse, raid selon sa personnalite et a sa couleur de sol
- Les bots sont allies entre eux (ils ne s'attaquent jamais)

## Nouveautes v9

- **20 NOUVEAUX BATIMENTS** (35 au total !) avec effets uniques :
  - **Stade** (+5% revenus, bonheur) · **Ecole** (+2 recherche/cycle) · **Universite** (recherche x2 si tu as une Ecole)
  - **Pompier** (-50% degats des evenements) · **Poste de police** (repousse les raids de pillards, +150$)
  - **Banque** (+10% revenus mais l'attaquant vole +25% par banque) · **Bunker** (-50% argent pille)
  - **Port maritime** (+8$/cycle par allie) · **Aeroport civil** (tourisme +25$/cycle) · **Eglise** (+2% revenus)
  - **Centre commercial** (+30$, x1.5 le week-end !) · **Hotel** (revenus selon ta population) · **Musee** (+1 recherche/cycle)
  - **Ferme** (+30 soldats max) · **Grande caserne** (+100 soldats max) · **Station-service** (tanks -25%)
  - **Mine d'or** (+80$/cycle, tres chere) · **Barrage** (+20% revenus) · **Eolienne** (+3% revenus, pas chere)
- **NOUVELLE RESSOURCE : LE BOIS** ! Compteur "Wood" dans les stats, produite par la **Scierie** (+2/cycle).
  Les batiments avances (Stade, Universite, Banque... non) demandent du bois : Hotel, Musee, Port, Bunker, Barrage...
- Chaque nouveau batiment a son **modele 3D unique** : eolienne avec pales, eglise avec clocher et croix, barrage, station-service avec auvent, stade...
- Les pillards et la Ville Neutre sont contrés par la **Police** et le **Bunker** ; la **Banque** vous rend plus rentable mais plus vulnerable.

## Nouveautes v8

- **INTERFACE ENTIEREMENT REFAITE** dans le style des grands jeux de ville :
  - **En haut au centre** : 3 gros boutons **ACHETER** (violet), **PAYS** (vert), **VOYAGER** (bleu)
  - **En haut a gauche** : compteur d'argent vert style tycoon ($ avec separateurs de milliers) + citoyens
  - **A gauche** : boutons lateraux **RECHERCHE**, **ALLIANCE**, **QUETES** (chacun ouvre sa fenetre)
  - **En haut a droite** : panneau **MA VILLE** (Militaire, Citoyens, Recherche, Batiments, Bouclier ACTIF/OFF)
  - **En bas** : 3 gros boutons **INVENTAIRE** (orange), **MILITAIRE** (rose), **MENU** (gris) + ACHETER/VENDRE/ANNULER
- **Popup BIENVENUE DE NOUVEAU !** : ton pays travaille pendant ton absence ! A ton retour, tu gagnes de l'argent hors-ligne (jusqu'a 1h d'absence, selon ta richesse, max 500 000$) avec le popup et son bouton **GENIAL !**
- **Fenetre MENU** : classement en direct, code bonus, et panneau admin (si admin)
- Tous les montants sont affiches avec separateurs de milliers ($ 1 234 567)

## Nouveautes v7

- **3 nouveaux boutons** en bas a gauche : **UNITES**, **VOYAGE**, **PAYS** — chacun ouvre une vraie fenetre avec bouton X (fermeture aussi avec Echap)
- **Fenetre UNITES** : toutes les classes d'unites a acheter (Soldat, Tank, Helicoptere, Jet) avec prix, puissance, batiment requis, limite max, nombre possede en direct et boutons d'achat **x1** et **x10**
- **Fenetre VOYAGE** : teleportation instantanee vers ta ville, la Ville Neutre, ou la ville de n'importe quel joueur (delai de 3s entre les voyages)
- **Fenetre PAYS** : la liste de tous les pays du monde (joueurs + Ville Neutre) avec argent, puissance, nombre de batiments et population, mise a jour en direct, et un bouton **Aller** pour voyager vers chaque pays

## Nouveautes v6

- **Systeme de MISSIONS** : chaque joueur recoit 3 missions (parmi 7 possibles : construire des maisons, recruter des soldats, gagner de l'argent, gagner une attaque, poser des routes, avoir un labo, construire une usine).
  - Panneau **MISSIONS** en jeu avec progression en direct (`Desc (P/G)`)
  - Bouton **OK !** pour reclamé la recompense (argent) quand la mission est terminee, une nouvelle mission arrive aussitot
- **METEO dynamique** : le ciel change toutes les ~2 minutes !
  - **Degage** : normal | **Pluie** : revenus x1.1 | **Orage** : recherche x2 mais defense -10% | **Brouillard** : defense +20% mais revenus x0.9
  - L'eclairage du ciel change reellement (lumiere, brouillard, heure du jour) et un message annonce chaque changement
- **2 nouveaux batiments** : **Parc** (+3% de revenus chacun) et **Hopital** (+10 population), la barre de construction passe a 15 batiments

## Nouveautes v5

- **Ville Neutre (bot solo)** : une ville ennemie geree par le serveur apparaît a cote des parcelles.
  - Elle **grandit toute seule** (nouveau batiment toutes les 15s)
  - Elle **raid les joueurs** toutes les 90s (protegez-vous avec des Tours de Defense !)
  - Bouton orange **"Attaquer la Ville Neutre"** : pillable pour gagner de l'argent (200$ + 60$ par batiment)
  - Sa puissance augmente avec sa taille : attaquez-la tot ou entrainez-vous !
- Reglages du bot dans `BuildingConfig` > `Config.BotCity` (Enabled, GrowInterval, RaidInterval)

## Nouveautes v4

- **Systeme d'ALLIANCES** : propose une alliance a un autre joueur (panneau ALLIANCES), accepte ou romps-la.
  Les allies ne peuvent plus s'attaquer entre eux.
- **Effets visuels** : fumee qui sort des usines, lumiere jaune sur les centrales, gyrophare rouge sur les tours de defense
- **Effets sonores** : son de construction, son de victoire, son de defaite (sons integres Roblox, aucun upload necessaire)

## Nouveautes v3

- **Sauvegarde de la progression** (DataStore) : argent, unites, recherche et ameliorations sauvegardes a la deconnexion
- **Nouvelles unites** : Helicoptere (1000$, 250 puissance), Jet de chasse (2500$, 700 puissance)
- **Nouveaux batiments** : Heliport (1200$), Aeroport (3000$ avec petit avion 3D)
- **Classement global en direct** (top 5 par argent + puissance, mis a jour toutes les 10s)
- **Codes bonus** : panneau en bas a gauche. Codes actifs :
  - `CITY500` = +500$
  - `RECHERCHE10` = +10 points de recherche
  - `TANKGIFT` = +1 tank gratuit
  - `AIRFORCE` = +2 helicopteres
  - Ajoute tes propres codes dans `BuildingConfig` > `Config.Codes`
- Ajouts v2 : 13 batiments 3D, recherche, tanks, evenements aleatoires, panneau admin, gros bouton ACHETER

## Gameplay

| Batiment | Prix | Effet |
|---|---|---|
| Route | 25$ | Relie les batiments (obligatoire) |
| Petite Maison | 100$ | +5 population |
| Appartement | 500$ | +15 population |
| Cafe | 150$ | +5$ / cycle |
| Supermarche | 600$ | +20$ / cycle |
| Usine | 400$ | +15$ / cycle |
| Centrale | 900$ | +10% revenus globaux |
| Labo | 700$ | +1 point de recherche / 5s |
| Caserne | 300$ | Debloque les soldats (50$) |
| Usine de Tanks | 1500$ | Debloque les tanks (400$, requiert Recherche) |
| Heliport | 1200$ | Debloque les helicopteres (1000$, requiert Recherche) |
| Aeroport | 3000$ | Debloque les jets (2500$, requiert Recherche) |
| Tour de Defense | 800$ | +30 defense |

- Revenus toutes les 2 secondes, les batiments doivent toucher une route
- Ameliorations de recherche : +8% revenus/niveau, +10% puissance/niveau, deblocage tanks/helicos/jets
- Attaque : puissance (toutes unites + tours + population) vs defense adverse.
  Victoire = vol de 25% de l'argent + destruction de 3 batiments. Defaite = moitie de l'armee perdue. Cooldown 45s.
- Evenements aleatoires toutes les 2 min 30 : Pluie d'argent, Percee scientifique, Tempete, Foire commerciale (x2 revenus), Raid de pillards, Don anonyme
- Panneau ADMIN actif pour le createur du jeu (et en test Studio). Ajoute des admins dans `Config.AdminUsernames`
- Progression sauvegardee automatiquement (activer "Enable Studio Access to API Services" pour tester la sauvegarde en Studio)
