---
titre: FICHE — NightHub
projet: nighthub
role: "Dashboard personnel nocturne : agrège en UNE page les sources que JF regarde chaque jour (Twitch live, YouTube, Trump Watch, veille news IA, météo, marchés) — zéro donnée en dur."
stack: [Angular 21.2 (standalone, zoneless, Signals) + Nx 22.6.5, Tailwind 3.4, Chart.js 4.5, lucide-angular, Jest 29 (front) ; backend Express 4.21 + tsx (TypeScript) + Prisma 5 + SQLite + node-cron, Vitest 4 (back)]
ports: { frontend: 4201, backend: 3001 }
urls: ["http://localhost:4201", "http://127.0.0.1:3001/health"]
depots: ["C:\\Bureau\\Dev\\nighthub", "https://github.com/JFoissac/nighthub.git"]
services: ["backend Express/tsx sur :3001 (server/)", "front Angular/Nx sur :4201 (racine Nx)", "démarrage auto Windows : HKCU\\Run → wscript nighthub-start.vbs (caché, vérifié le 2026-10-12)", "cron node-cron (server/src/jobs/aggregator.cron.ts) : refresh global */30, Twitch */5, lives YouTube */5, tweets Trump */15", "profil Trump ré-entraîné toutes les 6 h par setInterval (trump.trainer.ts), pas node-cron"]
donnees: "SQLite Prisma : server/prisma/dev.db (Tweet, TrumpTweet, TrumpNewsItem, TwitchStream, TwitchFollow, YoutubeVideo, AiNewsItem, WeatherCache, OAuthToken, UserPreference, ContentScore) + snapshots JSON persistants server/data/{dashboard-snapshot,market-snapshot,trump-trained-profile}.json"
depend_de: ["Twitch (Helix/GQL), YouTube (RSS + API v3 + repli Piped), X/Nitter (multi-instances), flux RSS médias, météo (Open-Meteo), marchés (Binance, Yahoo, Alpha Vantage, CoinGecko, newsapi.org), provider OpenAI-compatible pour Trump Watch IA", "LifeHub : le micro-frontend vanilla NightHub (apps/nighthub, :4331, proxy /api/nh → :3001) vit sur la branche feat/nighthub du dépôt LifeHub — non fusionnée dans sa branche courante", "DevHub (launcher : steps front :4201 + back :3001)"]
sante: "curl -s http://127.0.0.1:3001/health → {\"status\":\"ok\"} ; curl -s -o /dev/null -w '%{http_code}' http://[::1]:4201/ → 200"
tests: "front : npx jest (194/194 verts, 28 suites — 2026-09-19). back : cd server && npm test (Vitest, 246/246 verts — 2026-10-05). Types : cd server && npm run typecheck."
branche_courante: feat/evo
owner: JF
statut: actif
last_reviewed: 2026-11-19
---

# FICHE — NightHub

## 1. À quoi ça sert
NightHub est le tableau de bord nocturne de JF : une seule page qui rassemble les streams Twitch en direct des chaînes suivies, les dernières vidéos YouTube, les posts de Trump scorés (criticité 0-10) avec une veille presse associée, les news IA, la météo de la semaine et les marchés (crypto et actions par groupes de tickers, avec sparklines et un indice de sentiment). Aucune donnée n'est codée en dur : tout vient de flux (RSS/GQL/scraping) ou des préférences de l'utilisateur.
> Note de revue (2026-10-12) : **il n'y a plus de « timeline X/Twitter » dans le dashboard.** La table `Tweet` n'est jamais écrite (aucun `prisma.tweet.create/upsert` dans le code) et aucun composant `tweet` n'est importé par `dashboard.component.ts` — seuls les posts Trump (`TrumpTweet`, via Nitter RSS) sont affichés. L'ancienne description « timeline X/Twitter » était obsolète.

## 2. État actuel
- **Revue du 2026-11-19** — fiche relue contre le code au commit `39260ec` (`feat/evo`, arbre sale (7 fichiers)). Aucune correction factuelle. Service : backend **:3001 en écoute**, `GET /health` → `{"status":"ok"}` (uptime ≈ 70 min) au relevé du 2026-11-19 ; front **:4201 refusé** au même moment (arrêté, pas une panne du code) ; clé `HKCU\Run` « Nighthub » toujours présente. Tests non rejoués.
- **Corrigé le 2026-10-05 (audit complet des 23 apps du porteur)** — deux défauts d'API traités :
  1. **SSRF** : `detectFeed()` (`POST /api/sites/detect-feed`) lisait une URL d'appelant sans le
     garde-fou anti-IP-privée utilisé par `/news/extract` → une adresse interne était lisible par le
     serveur. Corrigé ; **vérifié en service** : URL interne refusée en **28 ms** (aucune requête émise,
     refus journalisé), URL légitime toujours acceptée (`lemonde.fr` → 200 + `une.xml`).
  2. **5 fréquences de rafraîchissement jetées** : le schéma Zod ne déclarait que `refreshInterval`, donc
     `market/trump/news/streams/youtubeRefreshInterval` n'étaient ni enregistrables ni renvoyées. Après
     correctif, `GET /api/preferences` renvoie **5 / 210 / 160 / 10 / 60** — des valeurs réelles,
     différentes des défauts du modèle : elles existaient en base et l'API les ignorait.
     → `docs/bugs/2026-10-05-ssrf-detect-feed-et-frequences-perdues.md`
  Backend relancé (console cachée), `/health` → 200 ; `tsc` propre ; tests serveur **246/246**.
  **En attente de ta décision** : la rotation des clés Twitter/OpenWeatherMap et la purge de
  `server/.env` de l'historique (valeurs réelles) — la purge force-push un dépôt **public**, donc je ne
  la lance pas sans ton accord ; et le durcissement de l'API (aujourd'hui sans authentification sur
  `0.0.0.0`, exposition LAN).
- **Marche** : backend sur :3001 (`/health` 200, `/api/dashboard` 200) et front sur :4201 servi (200 en IPv6) — **constats datés du 19/09, NON revérifiés le 2026-10-12** (aucun service démarré pendant cette revue de doc) ; 246/246 tests backend (05/10) et 194/194 tests front (19/09) verts ; cron actifs ; démarrage auto Windows en place (`HKCU\Run` → `nighthub-start.vbs`). Derniers commits : `b715f44` « fix(securite,prefs) » puis `39260ec` « docs(nighthub) », tous deux le 2026-10-05 ; dernier commit de code antérieur au correctif : `d45ac01` (2026-08-26, cache YouTube 7 j 20 → 100). Le démarrage auto a été revérifié le 2026-10-12 (clé `HKCU\Run` « Nighthub » présente).
- **En chantier** : branche `feat/evo`. Le module Énergie (Conso API/Linky) **n'existe plus dans le code** (ni `energy.*.ts` côté serveur ni route) : il a été stoppé et retiré — à ne pas confondre avec une fonctionnalité en place. Restent non commités au 2026-10-12 : `server/data/trump-trained-profile.json` (snapshot réentraîné, modifié) et des fichiers non suivis (`.freebuff/`, `docs/.hermes-tmp.sqXl2n/`, `server/src/routes/.hermes-tmp.hZtKS6/`). `docs/review/crypto-dashboard-reference.png` et `docs/review/prompt-refonte-lifehub.txt`, cités comme « non suivis » dans la version précédente, sont désormais **suivis** (ajoutés par le commit `af13d62`).
- **À VENIR** : chantier annoncé dans `PLAN.md` — **chargement des données au lancement** (dashboard quasi instantané au boot, stale-while-revalidate) ; P1/P2 du diagnostic UI/UX non traités (unifier les 3 sources de couleurs — tokens Tailwind vs `:root` vs hex inline, unités 24 h incohérentes entre crypto et actions, `lg:col-span-5/7` inertes, focus trap des modales) ; badge « DÉMO » si la source l'est, sinon LIVE.

## 3. Démarrage / arrêt
```bash
# démarrage normal (caché, sans console) — ne PAS lancer si :3001/:4201 sont déjà pris (EADDRINUSE)
wscript.exe "C:\Users\Donwar\nighthub-start.vbs"

# démarrage manuel (2 terminaux)
cd C:/Bureau/Dev/nighthub && npm start          # front Nx → :4201
cd C:/Bureau/Dev/nighthub/server && npm run dev # back tsx → :3001
npm run dev:all                                 # les deux en concurrence (racine Nx)

# logs / debug (fichiers posés par le porteur)
#   C:\Users\Donwar\nighthub-logs\backend.log + frontend.log   (redirigés à chaque boot)
#   C:\Users\Donwar\nighthub-logs.bat (2 fenêtres tail) · nighthub-debug.bat (consoles visibles)

# arrêt d'un service
MSYS_NO_PATHCONV=1 taskkill /F /PID <pid>      # ⚠ taskkill en git-bash : //F échoue
```

## 4. Architecture
- **Backend** (`server/`, hors graphe Nx, `package.json` propre) : `src/app.ts` en *listen-first* (connexion Prisma → `app.listen()` → tâches lourdes seulement APRÈS, d'où le boot passé de 60-120 s à ~5,8 s). `routes/` : `api.routes.ts` ré-exporte `createApiRouter.ts` (dashboard, youtube, twitch, news, preferences, market) — `index.routes.ts` existe mais **n'est pas monté** (`app.ts` importe `api.routes`) : doublon mort · `services/` (aggregator, twitch, youtube, trump.* : service/scoring/trainer/archive/weak-scorer/severity/ai/training/news-veille, news, weather, market, market-intel, backend.runtime ; **pas de service Twitter/Nitter séparé** — les posts Trump passent par les flux Nitter RSS de `trump.service.ts`) · `jobs/aggregator.cron.ts` · `middleware/` (validation Zod, rate limit `/api` 100/min, refresh 10/min) · `db/prisma.client.ts`.
- **Cron** : refresh global `*/30`, Twitch live `*/5`, vérification des lives YouTube `*/5`, tweets Trump `*/15` (ces 4 tâches dans `jobs/aggregator.cron.ts`). Le ré-entraînement du profil Trump (**toutes les 6 h**) n'est **pas** un cron node-cron : c'est un `setInterval` dans `trump.trainer.ts` (`DEFAULT_TRAINING_INTERVAL_MS = 6 * 60 * 60 * 1000`), snapshot persistant, pas de retrain à froid au boot.
- **Frontend** (racine Nx, projet `nighthub`) : Angular 21.2 zoneless (`provideZonelessChangeDetection` dans `app.config.ts`), composants par source (stream, video, trump, ai-news, weather, market) + `settings-modal`, composant réutilisable `sparkline.component.ts` (**Chart.js** — canvas, plugin `edgePricePlugin` pour les prix aux extrémités), `api.service.ts` sur `:3001`. Le nom de projet Nx est `nighthub` (`project.json`, port `serve` 4201) — `npx nx serve nighthub`.
- **Docs** : `PROJECT-DOC.md` (fonctionnel + technique), `PLAN.md` (phases et état), `README.md`, `docs/DASHBOARD_GOAL.md` (UX de refresh, bandes de criticité Trump, groupes de tickers), `docs/rss-youtube-analysis.md`, `docs/design-system/` (maquettes HTML/PNG + `DESIGN.md`), `docs/review/PROJECT-DOCUMENTATION.md`, `docs/architecture/ARCHITECTURE.md`, `docs/features/FEATURES.md`.

## 5. Données & dépendances externes
- **Base** : SQLite via Prisma (`server/prisma/dev.db`, `DATABASE_URL="file:./dev.db"`), schéma poussé avec `npm run db:push` / `db:migrate`. 11 modèles : Tweet, TrumpTweet, TrumpNewsItem, TwitchStream, TwitchFollow, YoutubeVideo, AiNewsItem, WeatherCache, OAuthToken, UserPreference, ContentScore.
- **Caches/snapshots** (survivent au redémarrage, dans `server/data/`) : `dashboard-snapshot.json`, `market-snapshot.json`, `trump-trained-profile.json` (~6 Mo).
- **APIs tierces** : Twitch Helix (+ GQL public en repli), YouTube RSS/API v3/Piped, Nitter (rate-limité → repli multi-instances, utilisé pour les posts Trump), RSS médias pour la veille Trump, météo **Open-Meteo** (géocodage `geocoding-api.open-meteo.com` + prévisions `api.open-meteo.com` ; `OPENWEATHERMAP_API_KEY` traîne dans `.env.example` mais **n'est plus lue par le code** depuis le passage à Open-Meteo), marchés (Binance + klines 8 j, Yahoo chart, Alpha Vantage, CoinGecko, newsapi.org), Fear & Greed `api.alternative.me`, provider OpenAI-compatible optionnel (`TRUMP_AI_*` — sans clé, repli automatique sur le scoring de criticité).
- **Config** : `server/.env` (présent sur la machine, `PORT=3001`) ; gabarit complet et commenté dans `server/.env.example` (mais `.env.example` indique encore `PORT=3000`). CORS : par défaut `4200` **et** `4201`, sur `localhost` et `127.0.0.1` (`server/src/config/env.ts`, surchargeable par `CORS_ORIGINS`).
- **Autres apps** : DevHub lance les deux process ; le micro-frontend vanilla de LifeHub (branche `feat/nighthub`) consomme `/api/nh/*` → `:3001`.

## 6. Points sensibles / pièges connus
- **Le front n'écoute qu'en IPv6** (`[::1]:4201`, vérifié le 19/09) : `curl http://127.0.0.1:4201/` échoue alors que `http://[::1]:4201/` répond 200 et que le navigateur marche. Diagnostic : regarder `netstat -ano | grep ":4201"`, pas le curl IPv4.
- **`POST /api/sites/detect-feed` et `POST /api/news/extract` refusent les URL internes** (garde-fou anti-IP-privée `isAllowedExtractionUrl()`, appliqué à `detectFeed` le 05/10 : `localhost`, `127.0.0.1`, `10.x`, `172.16-31.x`, `192.168.x`, `169.254.169.254`, `0.x`, `::1`, suffixes `.localhost/.local/.internal`, et résolution DNS du nom → toutes les IP doivent être publiques). Une URL interne renvoie **404** (`detect-feed`) ou **400 `URL_NOT_ALLOWED`** (`news/extract`) : **ce n'est pas un bug**. Refus journalisé.
- **Un `z.object()` supprime les clés non déclarées** : cause racine du bug du 05/10 sur `/api/preferences`. Toute nouvelle préférence doit être ajoutée **au schéma Zod, à la réponse `getPreferences` ET à l'écriture `savePreferences`**, sinon elle est jetée silencieusement. Bornes actuelles : `refreshInterval` 5..60, les 5 fréquences par domaine 5..1440.
- **Des worktrees d'agents traînent dans le repo** (`.freebuff/worktrees/<uuid>/`, `.claude/worktrees/<slug>/`) : `npx jest` les ramasse et affiche des suites en échec qui n'ont rien à voir avec `src/` (constaté le 19/09 : 20 suites « failed » toutes situées dans un worktree). `jest.config.ts` ignore `node_modules`, `dist`, `server/`, `.claude/`, `.opencode/` — **pas** `.freebuff/`. Run de référence : `npx jest --testPathIgnorePatterns "/node_modules/" "/dist/" "/server/" "/.claude/" "/.opencode/" "/.freebuff/"` → 28 suites / 194 tests verts. `.nxignore` (`.freebuff/`) existe pour éviter le doublon de projets Nx.
- **Le front se teste avec Jest, pas avec Nx** : `nx test` utilise le builder `@angular/build:unit-test` (Vitest) et casse sur `jest.setup.ts`. Toujours `npx jest`.
- **Nx + worktree** → « The following projects are defined in multiple locations » : le graph voit deux fois le projet. Garder `.nxignore`.
- **`ng serve` peut échouer en silence** : une erreur de compilation (méthode supprimée encore référencée dans un template) laisse le serveur servir l'ANCIENNE version. Quand un changement ne se voit pas : lire la sortie de `nx serve` (chercher `✘ [ERROR]`) AVANT de conclure au cache navigateur.
- **Prisma pendant que le serveur tsx tourne** : `db push` peut échouer en EPERM sur `query_engine-windows.dll.node` (dll verrouillée) — non bloquant, le client JS est régénéré, mais il faut redémarrer le serveur pour charger le nouveau code.
- **`npm install X` peut purger les devDependencies** sur cette machine (`npm config get omit` = dev) : utiliser `npm install --include=dev`.
- **Changements non commités fréquents** (passes d'agents) : `git status` avant d'éditer ; commiter par fichiers explicites, jamais `git add -A`.
- `PROJECT-DOC.md` s'ouvre comme du binaire dans certains lecteurs (accents/encodage) : le décoder en `utf-8` (`errors='replace'`) avant édition, réécrire en UTF-8.
- `taskkill` en git-bash : `MSYS_NO_PATHCONV=1 taskkill /F /PID <pid>`.
- **« NO STREAMS LIVE » n'est pas un bug** (correction explicite du porteur) : aucun stream en cours = état normal. Ne pas « corriger ».
- Le port du backend est **3001** (le `README.md` racine dit encore 3000, `.env.example` aussi) — la vérité est `server/.env`.

## 7. Tests & non-régression
```bash
cd C:/Bureau/Dev/nighthub

# frontend (Jest) — 194/194 verts, 28 suites (vérifié 2026-09-19)
npx jest --testPathIgnorePatterns "/node_modules/" "/dist/" "/server/" "/.claude/" "/.opencode/" "/.freebuff/"

# backend (Vitest) — 246/246 verts, 18 fichiers (vérifié 2026-10-05)
cd server && npm test            # vitest run
npm run typecheck                # tsc --noEmit — à faire passer avant de déclarer une modif backend OK
npm run lint

# santé après démarrage (le boot doit rester rapide)
curl -s http://127.0.0.1:3001/health
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:3001/api/dashboard
```
Règle du porteur : **1 feature = 1 commit + push + docs à jour** ; le backend doit passer `typecheck` + `test` avant d'être déclaré OK. Pas de nouveaux tests unitaires front par défaut (éco de tokens) — en revanche tout chantier produit un `docs/<chantier>.md` « FAIT / RESTE À FAIRE ».

## 8. Diagnostic express
| Symptôme | Commande | Cause probable |
|---|---|---|
| Dashboard vide / stale au premier affichage | `curl -s http://127.0.0.1:3001/api/dashboard \| head -c 200` | caches en cours de remplissage au boot → `server/data/dashboard-snapshot.json` absent ou invalidé |
| « No streams live » alors que des chaînes sont en live | `curl -s http://127.0.0.1:3001/api/streams` puis tester `api.twitch.tv` | GQL bloqué par le DNS du VPN (résolution 198.18.x.x) → vérifier le repli Helix et les identifiants Twitch dans `server/.env` |
| Front injoignable depuis le navigateur mais le port écoute | `netstat -ano \| grep ":4201"` | écoute IPv6 `[::1]` uniquement (curl IPv4 donne 000) |
| Build front qui ne se met pas à jour | relire la sortie de `nx serve` (chercher `✘ [ERROR]`) | erreur de compilation servie en silence (ancienne version) |
| `detect-feed` renvoie 404 alors que le site a un RSS | `curl -s -X POST http://127.0.0.1:3001/api/sites/detect-feed -H 'content-type: application/json' -d '{"url":"https://exemple.fr"}'` | soit URL interne/privée **refusée par le garde-fou anti-SSRF** (normal), soit aucun feed parmi les candidats (`/feed`, `/rss`, `/rss.xml`, `/feed.xml`, `/atom.xml`, `/feed/rss`, `/blog/feed`) |
| Une fréquence de rafraîchissement réglée « ne prend pas » | `curl -s http://127.0.0.1:3001/api/preferences` | vérifier la **présence des 5 champs** `market/trump/news/streams/youtubeRefreshInterval` (schéma Zod élargi le 05/10 ; auparavant un `z.object` les supprimait) |
| Suites Jest en échec sans rapport avec le code | `ls -d .freebuff/worktrees/*/ .claude/worktrees/*/` | worktrees d'agents ramassés par Jest → relancer avec les `testPathIgnorePatterns` |
| `nx serve` : projet en double | `cat .nxignore` | worktree Freebuff dupliquant le projet Nx |
| EADDRINUSE au boot | `netstat -ano \| grep -E ":(3001\|4201)"` | un instance tourne déjà (vbs déjà lancé) |
| `npm run db:push` en EPERM | — | serveur tsx actif qui verrouille la dll Prisma → arrêter le serveur, puis redémarrer après le push |
| Météo vide ou d'une autre source | `curl -s "http://127.0.0.1:3001/api/weather?city=Caen"` | côté NightHub la météo vient d'**Open-Meteo** (repli cache mémoire même périmé) ; la carte météo de la page LifeHub appelle le service org (:4313), pas ce backend |

## 9. Liens
- Architecture détaillée : `docs/architecture/ARCHITECTURE.md` · inventaire fonctionnel : `docs/features/FEATURES.md`
- Bugs corrigés : `docs/bugs/` (dont `2026-10-05-ssrf-detect-feed-et-frequences-perdues.md`)
- Plan en cours : `PLAN.md` (racine) — état détaillé et chantier « chargement au lancement »
- Décisions : `docs/decisions/` (dossier **en place mais encore vide** ; les `_index.md` sont générés par `C:/Bureau/Dev/DevBrain/scripts/init-project-docs.py`) ; les pense-bêtes de refonte sont dans `docs/review/` et `docs/DASHBOARD_GOAL.md`
- Runbook : `<repo>/docs/RUNBOOK.md` **à créer** — démarrage/arrêt décrits ci-dessus et dans `README.md`
- Doc fonctionnelle : `PROJECT-DOC.md` · design : `docs/design-system/`
- Dépôt : https://github.com/JFoissac/nighthub

## 10. Docs détaillées
- `docs/architecture/ARCHITECTURE.md` — arborescence, couches (routes → services → données), **toutes les routes API réellement montées** (méthode + chemin), schéma Prisma (11 modèles), appels externes, frontend, flux de bout en bout, dette et zones fragiles.
- `docs/features/FEATURES.md` — inventaire par domaine (FAIT / EN CHANTIER / À VENIR / MOCK) avec une preuve (chemin de fichier, route, test) par ligne.
- `docs/bugs/` — fiches de bugs vérifiés · `docs/decisions/` — ADR (vide) · `docs/patterns/` — conventions (vide).
