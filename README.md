# 🏀 Basket 1 contre 1

Jeu de basket en ligne **1 contre 1**, en français, dans un seul fichier `index.html` (aucun build).

## Règles

- Un joueur crée un salon (code de 5 caractères) et partage le lien `?room=CODE` à son adversaire.
- Dès que les **2 joueurs** sont dans le salon, la partie démarre automatiquement (compte à rebours 3-2-1).
- **1 minute** pour marquer le plus de paniers possible : glisser vers le panier (souris ou tactile) et relâcher pour tirer.
- Le panier change de position après chaque panier marqué.
- Celui qui a marqué le plus de paniers gagne. Bouton **Revanche** : la partie repart quand les 2 joueurs ont cliqué.
- **Classement** des meilleurs joueurs (victoires, paniers, parties jouées) sur la page d'accueil.
- Mode démo solo contre la montre pour s'entraîner.

## Technique

- Front : HTML/CSS/JS vanilla, canvas 2D, responsive mobile + desktop.
- Backend : [Supabase](https://supabase.com)
  - **Realtime** (presence + broadcast) sur le canal `basket-room-<code>` pour le salon, le départ synchronisé, les scores en direct et la revanche.
  - Table `public.basket_scores` (`match_id`, `slot`, `player_name`, `baskets`, `won`, `created_at`, unicité `(match_id, slot)`) pour le classement. Seul l'hôte insère les 2 lignes en fin de partie.
- La clé Supabase utilisée est la clé *publishable* (destinée au navigateur), protégée par les policies RLS de la table.

## Lancer en local

```bash
python3 -m http.server 8000
# puis ouvrir http://localhost:8000
```

## Hébergement

Site statique : GitHub Pages (branche `main`, racine du dépôt) suffit.
