# Contrat d'interface — App mobile → API-CORE

Mission sprint 1 : contrat REST entre l'app propriétaire et l'API-CORE. Le Portail Vet est hors périmètre (pas de Vet-DB ni de maquette pour l'instant).

## Où j'en suis

- **Fait (2026-10-24 → 30)** : C2 validé. `openapi.yaml` créé : `POST /auth/register`, `/auth/login`, `/auth/refresh`, `/auth/logout`, `GET/PATCH /me`, `GET/PATCH /me/preferences`, `DELETE /me` (provisoires) : C3 écrit. C4 : `GET /pets`, `POST /pets`, `POST /pets/{id}/photo` (photos d'exemple embarquées dans l'app, clé stockée), `PATCH /pets/{id}`, `GET /breeds` : C4 écrit. C5 : `GET/PUT /pets/{id}/collar` (un seul PUT pour associer et remplacer). C6 : `GET /pets/{id}/health`, `GET /pets/{id}/health/{indicator}`, rappels `GET/POST /pets/{id}/reminders`, `PATCH/DELETE /reminders/{id}` : C6 écrit. C7 : `GET /pets/{id}/location`, `GET /pets/{id}/trail`, zones `GET/POST /pets/{id}/zones`, `PATCH/DELETE /zones/{id}` : C7 écrit. C8 : `GET /notifications`, `PATCH /notifications/{id}`, `POST /notifications/read-all` : C8 écrit. C9 : `GET/POST /pets/{id}/conversation/messages`, `POST /pets/{id}/conversation/context` : C9 écrit. C10 : `GET /pets/{id}/owners`, `POST /pets/{id}/owners/{userId}/chief`, `POST /pets/{id}/invitations`, `GET /me/invitations`, `POST /invitations/{id}/accept` et `/decline` : C10 écrit. **Tout le contrat app est écrit (provisoire).** Écarts D13, D14, D15 ajoutés ; D15 tranché (table `refresh_token`, BDD à mettre à jour) ; D9 tranché (colliers enregistrés avant la vente) ; D3 tranché (table `reminder`) ; D5 tranché (zone du chien) ; D4 tranché (table `notification`) ; D12 tranché (un fil par chien et par propriétaire) ; D10 tranché (API-CORE lit TimescaleDB en lecture seule, score par l'IA-ENGINE ; `context/architecture.md` mis à jour, à confirmer avec Yassine) ; `maquette-a-modifier.md` (M1–M6) ; sommaire `../context/references.md`.
- **Fait (2026-12-04)** : dépôt transféré dans l'org (Pawrise/pawrise-api-core-doc). D16 : écarts E0–E13 de pawrise-auth acceptés et reportés (7 endpoints Compte ajoutés, `User.emailVerified`, codes d'erreur, service AUTH dans `../context/architecture.md`) ; M7 ajouté. État de l'implémentation dans l'org : `etat-equipe.md`.
- **Question en cours** : D17 (suppression du compte entre pawrise-auth et l'API-CORE). Ensuite : BDD de D16 (tables d'auth hors App-DB), écarts de l'API-CORE.
- **BDD locale mise à jour (2026-10-30)** : `bdd/` (SQL validé sur PostgreSQL 16, 27 tables), `schema.md`, `mcd-doc.md` (RG77–RG85, RG14/16/28/33/34/36/59 réécrites), `mld-doc.md`, les trois `.drawio`. Reste : Notion (fin de session) et draw.io cloud.
- Validé 2026-10-30 : `DELETE /me`, chef avec un second actif → 409 `CHIEF_TRANSFER_REQUIRED` (transfert d'abord, M4).
- **Ensuite** : synchro Notion (file perso dans `.local/suivi-perso.md`, non versionné), puis C11 relecture équipe (Yassine : D10 et architecture ; équipe : Q1–Q3, M1–M6).
- **Méthode** : un endpoint à la fois ; à chaque avancée, mettre à jour `openapi.yaml`, `questions.md`, la carte (`carte-contrat.html` ; lancer `python3 build-carte-doc.py` pour réinjecter la doc des endpoints depuis `openapi.yaml`, puis republier l'artifact avec son URL), puis commit + push (github.com/Pawrise/pawrise-api-core-doc).
- **En attente de l'équipe** : T1, Q1, Q2, Q3 (voir `questions.md`).

## Fichiers

| Fichier | Rôle |
| --- | --- |
| `README.md` | Où j'en suis + Kanban (à lire en revenant) |
| `questions.md` | Registre des divergences et questions, avec hypothèses de travail |
| `maquette-a-modifier.md` | Changements à proposer sur la maquette, une ligne par écran (M1, M2…) |
| `conventions.md` | Règles communes à tous les endpoints (dates, ids, erreurs, pagination…) |
| `ecrans.md` | Lien US / écran / overlay → données lues et écrites → endpoint (ordre du Figma) |
| `openapi.yaml` | Le contrat, C3–C10 écrits (provisoires) |
| `etat-equipe.md` | État de l'implémentation du contrat dans les dépôts de l'org |
| `build-carte-doc.py` | Injecte dans la carte la doc de chaque endpoint (résumé, règles, corps, réponses) depuis `openapi.yaml` |
| `carte-contrat.html` | Source de la carte visuelle (avancement, endpoints ↔ écrans, registre). Modifier ce fichier puis le publier sur l'artifact https://claude.ai/artifact/D2uBEcXosYW5a7KR8ZNcAz (passer cette URL en `url`) |

Sources croisées pour chaque sujet : BDD `../bdd/`, maquette `../pawrise-figma/` (`src/`, `docs/USER_STORIES_FIGMA.md`), architecture `../context/architecture.md`.

## Méthode

1. Pour chaque domaine : écrans de la maquette → données nécessaires → croisement BDD.
2. Divergence ou question → `questions.md` avec une hypothèse de travail. On ne bloque pas : l'endpoint est marqué `provisoire`.
3. Règle BDD modifiée → Notion + `../bdd/` en même temps (dont `.drawio` local), avec `/!\ draw.io cloud pas à jour` aux deux endroits jusqu'au report sur le cloud.
4. Endpoints écrits dans `openapi.yaml`, domaine par domaine.

## Kanban

### À faire

- [ ] **B3** BDD : sortir les tables d'auth de l'App-DB, ajouter `user_identity`, `email_token`, `login_attempt`, `token_version` (D16)
- [ ] **C13** Écarts de l'API-CORE à reporter (`GET`/`DELETE /pets/{id}`, routes `/internal`)
- [ ] **D17** Suppression du compte entre deux services
- [ ] **B2** Publier Q1–Q3 sur Confluence

### En cours

- [ ] **C11** Relecture équipe (Yassine : archi ; Ibrahim, Adam : app)
- [ ] **B1** BDD co-propriété (D1) : local fait (`mcd-doc.md`, `mld-doc.md`, `.drawio`, `schema.md`, SQL) ; Notion en fin de session

### En attente de l'équipe

- [ ] **T1** Type de jeton
- [ ] **Q1** Données à la suppression du compte (RGPD, avocate)
- [ ] **Q2** Droits d'un second
- [ ] **Q3** Acceptation d'une invitation

### Hors sprint

- Rendez-vous et disponibilités (dépendent de l'API du Portail, RG42)
- Contrat Portail Vet → API-CORE

### Fait

- [x] **C12** Écarts de pawrise-auth reportés dans le contrat (D16, 2026-12-04)
- [x] **C10** OpenAPI — Partage, écrit en provisoire, acceptation explicite (2026-10-30)
- [x] **C9** OpenAPI — Chat IA, écrit en provisoire, sans escalade (2026-10-30)
- [x] **C8** OpenAPI — Notifications, écrit en provisoire (2026-10-30)
- [x] **C7** OpenAPI — Localisation, écrit en provisoire (2026-10-30)
- [x] **C6** OpenAPI — Santé, écrit en provisoire (2026-10-30)
- [x] **C5** OpenAPI — Colliers, écrit en provisoire (2026-10-30)
- [x] **C4** OpenAPI — Animaux, écrit en provisoire (2026-10-30)
- [x] **C3** OpenAPI — Compte & auth, écrit en provisoire (2026-10-30)

- [x] **C2** Conventions transverses validées (`conventions.md`, 9 sujets)

- [x] **C1** Inventaire des écrans → données (`ecrans.md`, ordre du Figma, overlays compris) ; écarts D2–D12 ouverts

- [x] Architecture macroservices documentée (`../context/architecture.md`)
- [x] Registre des questions ouvert
