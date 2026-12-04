# État de l'implémentation du contrat — organisation Pawrise

Relevé du 2026-12-04, à partir des dépôts de https://github.com/orgs/Pawrise (toutes branches, PR comprises).
Contrat de référence : `openapi.yaml` au commit `a1218f8` (40 endpoints). La copie de pawrise-mobile (`api/openapi.yaml`) est à ce même commit : elle est à jour.

## Synthèse

| | Fait | Où |
| --- | --- | --- |
| Endpoints du contrat implémentés côté serveur | **18 / 40** | Compte : pawrise-auth (9) ; Animaux, Collier, Santé : pawrise-api-core (9) |
| Endpoints du contrat consommés par l'app | 16 / 40 | Compte + Animaux + Collier (Santé pas encore appelée, données locales dans l'app) |
| Domaines non commencés | Rappels, Localisation, Zones, Notifications, Partage | aucun dépôt |
| Chat IA | contourne le contrat | l'app appelle pawrise-assistant directement (port 8100), pas `/pets/{id}/conversation/*` |

**Attention : presque rien n'est sur `main`.** Seul pawrise-api-core a son code sur `main`. Le reste est sur des branches dont la PR est ouverte :

| Dépôt | `main` | Travail réel | PR |
| --- | --- | --- | --- |
| pawrise-auth | README + docs seulement | `feature/nestjs-service` (2026-11-06) | Pawrise/pawrise-auth#1 ouverte |
| pawrise-mobile | squelette Android du 2026-11-09 | `merge/ios-android-main` (+63 commits, iOS + Android, 2026-11-13) | Pawrise/pawrise-mobile#11 ouverte ; #2, #5–#10 ouvertes aussi (branches intermédiaires, à fermer si #11 les contient) |
| pawrise-assistant | README + docs seulement | `fix/donnees-collier-etat-du-chien` (+44) | Pawrise/pawrise-assistant#1 ouverte |
| pawrise-api-core | code (2026-11-13) | — | 6 PR Dependabot ouvertes |

## Par endpoint

✅ fait · ⚠️ fait avec écart · ❌ pas fait

| Domaine | Endpoint | Serveur | App (iOS / Android) |
| --- | --- | --- | --- |
| Compte | `POST /auth/register`, `/login`, `/refresh`, `/logout` | ✅ auth | ✅ |
| Compte | `GET` / `PATCH /me` | ✅ auth | ✅ |
| Compte | `DELETE /me` | ⚠️ auth : ne vérifie pas `CHIEF_TRANSFER_REQUIRED`, ne supprime pas les chiens (E7) | ✅ |
| Compte | `GET` / `PATCH /me/preferences` | ✅ auth | ✅ |
| Animaux | `GET` / `POST /pets`, `PATCH /pets/{id}`, `POST /pets/{id}/photo`, `GET /breeds` | ✅ api-core | ✅ |
| Colliers | `GET` / `PUT /pets/{id}/collar` | ⚠️ api-core : pas de notification « Nouveau collier associé » | ✅ |
| Santé | `GET /pets/{id}/health`, `/health/{indicator}` | ⚠️ api-core : données simulées (scénario normal / anomalie) | ❌ données locales dans l'app |
| Rappels | 4 endpoints | ❌ | ❌ |
| Localisation | `location`, `trail` | ❌ | ❌ |
| Zones | 4 endpoints | ❌ | ❌ |
| Notifications | 3 endpoints | ❌ | ❌ |
| Chat IA | 3 endpoints `conversation` | ❌ (l'assistant lit l'api-core via `/internal/pets/{ref}/*`) | ⚠️ appelle pawrise-assistant en direct |
| Partage | 6 endpoints | ❌ | ❌ |

## Ajouts hors contrat (à reporter ou refuser dans la doc)

- **pawrise-auth** (`ECARTS.md`, E0–E13, « à reporter dans pawrise-doc par Aaditya ») : service séparé avec sa propre base (E0) ; Apple / Google (`POST /auth/apple`, `/google`) ; vérification d'e-mail et mot de passe oublié (5 endpoints) ; colonnes et tables `token_version`, `user_identity`, `email_token`, `login_attempt` ; `User.emailVerified` ; 11 codes d'erreur ; plus de FK vers `user_account` depuis l'App-DB (E8).
- **pawrise-api-core** (README, « Écarts ») : `GET` et `DELETE /pets/{id}` ; `PUT /dev/pets/{id}/scenario` ; routes `/internal/pets/{ref}/profile|telemetry|alerts` pour l'assistant ; codes `EMPTY_PATCH`, `INVALID_DATE`, `INVALID_INDICATOR`, `NOT_PET_CHIEF`, `AUTH_UNAVAILABLE` ; table provisoire `pet_health_simulation`.
- **Source de vérité du schéma** : api-core et auth déclarent leurs `prisma/migrations` « seule source du schéma », alors que `AGENTS.md` désigne `bdd/diagrams/*.drawio`. À trancher.

## Dépôt de la doc

Transféré le 2026-12-04 de `AadiDevv/pawrise-doc` vers [Pawrise/pawrise-api-core-doc](https://github.com/Pawrise/pawrise-api-core-doc). GitHub redirige l'ancienne adresse (liens, `git pull`).

Reste côté équipe : les dépôts qui supposent un clone `../pawrise-doc` (`pawrise-mobile/scripts/sync-contract.sh`, `CLAUDE.md` / `AGENTS.md` des dépôts de code) continuent de marcher tant que le dossier local garde ce nom ; un nouveau clone s'appelle `pawrise-api-core-doc`.
