# 🏀 Basket 1 contre 1

Jeu de basket en ligne **1 contre 1**, en français, dans un seul fichier `index.html` (aucun build).
Graphisme 100 % canvas/CSS (arène, public animé, projecteurs, parquet, joueur animé, confettis), aucun asset externe.
Responsive : téléphone, tablette (portrait et paysage) et desktop.

## Règles

- Un joueur crée un salon (code de 5 caractères) et partage le lien `?room=CODE` à son adversaire.
- Dès que les **2 joueurs** sont dans le salon, la partie démarre automatiquement (compte à rebours 3-2-1).
- **1 minute** pour marquer le plus de **points** possible : glisser vers le panier (souris ou tactile) et relâcher pour tirer. Un panier vaut **1 point**.
- **🔥 Combo de 3 = paniers à 3 points** : 3 paniers d'affilée sans rater, le joueur est « en feu » et chacun de ses paniers suivants vaut **3 points**, jusqu'à son prochain tir raté (le combo retombe alors à zéro et les paniers reviennent à 1 point).
- Pendant la partie, chaque joueur voit **le terrain de son adversaire en direct** (mini-terrain à côté sur tablette/desktop, en dessous sur mobile) : sa visée, ses tirs, ses paniers et son combo.
- Le panier change de position après chaque panier marqué.
- Celui qui a le plus de points gagne. Bouton **Revanche** : la partie repart quand les 2 joueurs ont cliqué.
- **Classement** des meilleurs joueurs (victoires, points, parties jouées) sur la page d'accueil.
- Mode démo solo contre la montre pour s'entraîner (sans mini-terrain adverse).

## Technique

- Front : HTML/CSS/JS vanilla, canvas 2D (net via `devicePixelRatio`, plafonné pour la fluidité), responsive mobile + tablette + desktop, contrôles tactiles `touch-action: none` (pas de scroll/zoom pendant le tir).
- Backend : [Supabase](https://supabase.com)
  - **Realtime** (presence + broadcast) sur le canal `basket-room-<code>` pour le salon, le départ synchronisé, les scores/combos en direct et la revanche.
  - **Mini-terrain adverse économe en messages** : la visée est diffusée en throttlé (~11/s) pendant le glisser, chaque tir est diffusé une fois avec ses paramètres (position, vélocité, panier, valeur 1/3 pts) et **rejoué par simulation locale déterministe** (même physique des deux côtés) avec rattrapage de la latence réseau ; les événements `score`/`miss`/`state` (numérotés) font foi pour le score et le combo adverses, plus une resynchronisation toutes les 3 s.
  - Table `public.basket_scores` (`match_id`, `slot`, `player_name`, `baskets`, `won`, `created_at`, unicité `(match_id, slot)`) pour le classement. La colonne `baskets` reçoit le **score en points** (borné 0-200). Seul l'hôte insère les 2 lignes en fin de partie.
- La clé Supabase utilisée est la clé *publishable* (destinée au navigateur), protégée par les policies RLS de la table.

## Lancer en local

```bash
python3 -m http.server 8000
# puis ouvrir http://localhost:8000
```

## Hébergement

Site statique : GitHub Pages (branche `main`, racine du dépôt) suffit.
