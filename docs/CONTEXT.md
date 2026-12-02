---
titre: CONTEXT — Nighthub
projet: Nighthub
statut: actif
last_reviewed: 2026-11-19
context_for_commit: 18bc0df907088f6d114ffd7adb10cf7db3af6a1d
genere_le: 2026-12-02T17:39:14+01:00
genere: scripts/devbrain/memory.py
---

# CONTEXT — Nighthub

> À lire **avant** de modifier ce projet. Généré depuis la fiche, git,
> les décisions et les statuts ; ne pas éditer à la main.

## Reprise

Dashboard personnel nocturne : agrège en UNE page les sources que JF regarde chaque jour (Twitch live, YouTube, Trump Watch, veille news IA, météo, marchés) — zéro donnée en dur.

- État : **actif** · fiche revue le 2026-11-19
- Validation : non renseigné (aucun `status.json`)
- Bloquants / pièges : Deux défauts côté API : une lecture d'URL interne possible, et des réglages jetés

## Stack

Angular 21.2 (standalone, zoneless, Signals) + Nx 22.6.5, Tailwind 3.4, Chart.js 4.5, lucide-angular, Jest 29 (front) ; backend Express 4.21 + tsx (TypeScript) + Prisma 5 + SQLite + node-cron, Vitest 4 (back)

## Commandes

```bash
front : npx jest (194/194 verts, 28 suites — 2026-09-19). back : cd server && npm test (Vitest, 246/246 verts — 2026-10-05). Types : cd server && npm run typecheck.
curl -s http://127.0.0.1:3001/health → {\"status\":\"ok\"} ; curl -s -o /dev/null -w '%{http_code}' http://[::1]:4201/ → 200
```

## Décisions à respecter

- non renseigné (aucune ADR)

## Problèmes connus

- Deux défauts côté API : une lecture d'URL interne possible, et des réglages jetés

## En cours / à venir

- Inventaire tiré du code, revu le 2026-10-12 (branche feat/evo, HEAD 39260ec). État ∈ {FAIT, EN CHANTIER, À VENIR, MOCK, RETIRÉ}. Preuve = chemin / route / test
- Chargement des données au lancement | EN CHANTIER / À VENIR | PLAN.md (chantier annoncé) | non implémenté à ce stade |

## Derniers changements

- 18bc0df 2026-11-19 docs(fiche): revue du 2026-11-19
- 39260ec 2026-10-05 docs(nighthub): SSRF detect-feed + frequences perdues (audit 05/10)
- b715f44 2026-10-05 fix(securite,prefs): garde-fou anti-SSRF sur detect-feed + 5 frequences persistables
- af13d62 2026-09-19 docs: structure standard du dossier docs
- b479508 2026-09-19 docs: fiche projet du vault DevBrain (role, ports, etat, diagnostic)

## Références

- `FICHE.md` — présentation, démarrage, diagnostic
- `RUNBOOK.md` — absent
- `decisions/` — ADR (lecture seule via MCP)
- `bugs/`, `features/`, `architecture/` — détail
