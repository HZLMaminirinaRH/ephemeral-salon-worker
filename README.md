# ephemeral-salon-worker

[[https://zenodo.org/badge/DOI/10.5281/zenodo.25182182.svg]](https://doi.org/10.5281/zenodo.25182182)

Template **Cloudflare Worker** (Durable Objects SQLite + WebSockets) pour créer un salon de discussion éphémère modéré, sans base de données externe.

## Fonctionnalités
- Temps réel via WebSockets (`/ws`) et historique récent (`/messages`).
- Compteur de présence active (`/presence`).
- Rétention automatique configurable (`TTL_HOURS`, 24 h par défaut) via `alarm()`.
- Anti-spam intégré : délai (`COOLDOWN_MS`), taille max (`MAX_MSG_LEN`), blocage des liens.
- Signalement communautaire (`spam` / `offensant`) avec masquage automatique au seuil `REPORT_THRESHOLD` et routes de modération (`/mod/*`).
- Multi-salles via `?room=<nom>` (défaut : `global`).

## Déploiement rapide
1. Cliquer sur **Use this template** sur GitHub.
2. Adapter `[vars]` dans `wrangler.toml` (`ALLOWED_ORIGINS`, `TTL_HOURS`, etc.).
3. Ajouter les secrets GitHub `CLOUDFLARE_API_TOKEN` et `MOD_TOKEN`.
4. Pousser sur `main` : GitHub Actions déploie le Worker automatiquement.
