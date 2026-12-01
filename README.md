# Mini City Wars (Roblox) — v2

Jeu de strategie/tycoon fait maison, inspire du concept de Mini City Wars :
construis ta ville, fais tourner l'economie, recherche des technologies, recrute une armee et conquiers les autres joueurs.

## Comment importer le jeu

1. Telecharge le fichier `MiniCityWars.zip` (ou `MiniCityWars.rbxlx`)
2. Ouvre **Roblox Studio**
3. Menu **File > Open from File...** et selectionne `MiniCityWars.rbxlx`
4. **F5** pour tester en solo, ou **File > Publish to Roblox** pour jouer a plusieurs

## Nouveautes v2

- **11 batiments modeles en 3D** (toits, portes, cheminees, drapeaux, domes...)
- **Systeme de RECHERCHE** : Labo de recherche, ameliorations revenus/puissance, deblocage des tanks
- **Nouveaux batiments** : Appartement, Supermarche, Centrale electrique (+10% revenus), Labo, Usine de Tanks, Tour de Defense
- **Tanks** (400$, 100 puissance) via Recherche + Usine de Tanks
- **Tour de defense** (+30 defense chaque)
- **Evenements aleatoires** toutes les 2 min 30 : Pluie d'argent, Percee scientifique, Tempete, Foire commerciale (revenus x2), Raid de pillards, Don anonyme
- **Panneau ADMIN** : actif pour le createur du jeu (et en test Studio) — +argent, +soldats, +tanks, +recherche, declencher un event, tout nettoyer
  - Pour ajouter un admin : mets son pseudo dans `BuildingConfig` > `Config.AdminUsernames`
- **Gros bouton ACHETER** + barre de batiments defilante + HUD complet (Argent / Population / Soldats / Tanks / Recherche)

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
| Tour de Defense | 800$ | +30 defense |

- Revenus toutes les 2 secondes, les batiments doivent toucher une route
- Ameliorations de recherche : +8% revenus/niveau, +10% puissance/niveau, deblocage tanks
- Attaque : puissance (soldats + tanks + tours + population) vs defense adverse.
  Victoire = vol de 25% de l'argent, destruction de 3 batiments. Cooldown 45s.
- Demolition : rembourse 50%
