# pawrise-api-core-doc

Documentation de conception de l'API-CORE de Pawrise Care :

- `contrat-interface/` : contrat app mobile ↔ API (`openapi.yaml`, `conventions.md`), écarts et questions ;
- `bdd/` : BDD App-DB (MCD, MLD, SQL, diagrammes) ;
- `context/` : contexte du projet, architecture, décisions.

Hors périmètre : le code (dépôts `pawrise-api-core`, `pawrise-auth`, `pawrise-mobile`) et la doc des autres composants, qui vit dans leur dépôt.

Point d'entrée : `AGENTS.md`.

## Cloner

```bash
git clone --recurse-submodules https://github.com/Pawrise/pawrise-api-core-doc.git
```

La maquette ([Pawrise/pawrise-figma](https://github.com/Pawrise/pawrise-figma)) est un sous-module : `pawrise-figma/`.

Onboarding d'un dev sur son dépôt de code : `onboarding/`.
