# 🏀 Basket 1 contre 1

Jeu de basket en ligne **1 contre 1**, en français, dans un seul fichier `index.html` (aucun build).
Graphisme 100 % canvas/CSS (arène en profondeur, foule en ola avec pancartes, écran géant, LED défilant, projecteurs, halos, vignettage, parquet détaillé avec veines du bois, logo central et reflets, joueurs animés en détail, poussière au sol, confettis, secousses et zooms), aucun asset externe.
Responsive et optimisé : téléphone, tablette (portrait et paysage) et desktop — arrière-plan statique pré-rendu en cache, qualité adaptative automatique selon les fps, `devicePixelRatio` plafonné selon l'écran, particules/foule adaptatives, zones sûres (encoche) et boutons tactiles grands pour les pouces.

## Deux modes de jeu

À la création du salon, l'hôte choisit le mode (cartes sur l'accueil) ; l'invité le voit dans le salon d'attente. La revanche repart dans le même mode.

### 🏀 Concours de tirs (1 minute)

- Dès que les **2 joueurs** sont dans le salon, la partie démarre automatiquement (compte à rebours 3-2-1).
- **1 minute** pour marquer le plus de **points** possible : glisser vers le panier (souris ou tactile) et relâcher pour tirer. Un panier vaut **1 point**.
- **🔥 Combo de 3 = paniers à 3 points** : 3 paniers d'affilée sans rater, le joueur est « en feu » et chacun de ses paniers suivants vaut **3 points**, jusqu'à son prochain tir raté.
- Chaque joueur voit **le terrain de son adversaire en direct** (mini-terrain à côté sur tablette/desktop, en dessous sur mobile).
- Le panier change de position après chaque panier marqué.

### ⚔️ Match 1 contre 1 (3 minutes)

Vrai duel sur le **même demi-terrain**, les 2 joueurs ensemble à l'écran :

- **3 minutes**, le plus de points gagne. Égalité à la fin = **mort subite** : le prochain panier gagne.
- Déplacements, sauts, dribble ; tir avec **jauge de puissance** (maintenir puis relâcher, zone verte = tir parfait) : **2 points**, ou **3 points** si le tir part derrière la ligne des 3 points.
- **Dunk** en sautant très près du panier (effet spectaculaire, ralenti + zoom).
- Défense : **interception** (avec temps de recharge et risque d'échec) et **contre** en sautant près du tireur.
- **🦘 Saut par-dessus l'adversaire** : en courant, un saut permet de passer par-dessus l'autre joueur (pose d'enjambée, annonce). En défense, sauter par-dessus le porteur de balle permet de **lui prendre la balle en plein saut** : automatiquement en le survolant de près, ou avec le bouton VOLER / touche E en l'air (rayon et chances augmentés). Spectaculaire mais pas automatique : probabilité selon la hauteur, la distance et la position du ballon en dribble, temps de recharge partagé avec l'interception au sol ; raté = on atterrit de l'autre côté et le porteur garde la balle. L'IA tente aussi l'interception aérienne et l'enjambée offensive, avec modération.
- **💥 Poster dunk** : dunker avec le défenseur juste sous soi déclenche une annonce spéciale, ralenti et secousse renforcés.
- Rebond et ramassage du ballon libre après un raté ; après un panier ou une sortie, **remise en jeu au centre** pour l'autre joueur.
- **Horloge de possession de 20 s** : sinon, perte de balle.
- Contrôles clavier : flèches ou A/D bouger, W/↑ sauter, maintenir Espace (ou S/↓) charger le tir et relâcher, E ou Maj voler/contrer.
- Contrôles tactiles : boutons ◀ ▶, SAUT, VOLER et TIR (maintenir/relâcher) sur mobile et tablette.

### Solo

- Entraînement concours de tirs contre la montre (1 minute).
- **Match solo contre une IA** (3 minutes) : elle se déplace, défend, intercepte et tire.
- Les scores solo n'entrent pas au classement.

## Classement

Victoires, points et parties jouées des meilleurs joueurs sur la page d'accueil (les 2 modes comptent).

## Technique

- Front : HTML/CSS/JS vanilla, canvas 2D. Optimisations mobile/tablette : arrière-plan statique (fond, gradins, mur, parquet) **pré-rendu sur canvas hors-écran** et redessiné seulement au resize/changement de panier/qualité ; **qualité adaptative** (3 niveaux : foule, particules, reflets, vignettage) qui baisse si les fps chutent durablement et remonte ensuite, sans toucher au gameplay ; `devicePixelRatio` plafonné selon la largeur d'écran (téléphone 1,5 / tablette 1,75 / desktop 2 pour le terrain principal) ; caches LED/écran géant/vignettage, pas d'allocations dans les boucles chaudes ; contrôles tactiles `touch-action: none`, `env(safe-area-inset-*)`, paysage téléphone compact et astuce rotation en portrait.
- Backend : [Supabase](https://supabase.com)
  - **Realtime** (presence + broadcast) sur le canal `basket-room-<code>` pour le salon (le mode choisi voyage dans la presence de l'hôte), le départ synchronisé et la revanche.
  - **Concours de tirs** : visée diffusée en throttlé (~11/s), chaque tir diffusé une fois et **rejoué par simulation locale déterministe** sur le mini-terrain adverse ; événements `score`/`miss`/`state` numérotés pour le score/combo autoritaires.
  - **Match 1 contre 1 — hôte autoritaire** : l'hôte simule joueurs, ballon, possession, score et horloges ; l'invité envoie ses entrées (changements + battement ~11/s, arêtes numérotées) et reçoit des **snapshots compacts ~20/s** qu'il affiche avec **interpolation** (tampon 100 ms) et **prédiction locale** de son propre déplacement. Snapshots périmés ignorés (numérotation), déconnexion adverse = fin propre (victoire par forfait).
  - Table `public.basket_scores` (`match_id`, `slot`, `player_name`, `baskets`, `won`, `created_at`, unicité `(match_id, slot)`) pour le classement. La colonne `baskets` reçoit le **score en points** (borné 0-200). Seul l'hôte insère les 2 lignes en fin de partie.
- La clé Supabase utilisée est la clé *publishable* (destinée au navigateur), protégée par les policies RLS de la table.

## Lancer en local

```bash
python3 -m http.server 8000
# puis ouvrir http://localhost:8000
```

## Hébergement

Site statique : GitHub Pages (branche `main`, racine du dépôt) suffit.
