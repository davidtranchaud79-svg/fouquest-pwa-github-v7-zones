# Fouques’t Suite v9.1 — Pro (PWA) — v7 (Zones dynamiques)

- **Zones dynamiques** chargées depuis l’API `?path=zones` (feuille `Zones_Config` + `Templates_Journalier`).
- **Écritures via GET** (pas de CORS). 
- **Modal Clé API** au premier lancement.

**URL API par défaut**
```
https://script.google.com/macros/s/AKfycbx_aTmsQpsA5bf94EiZyGHjsn36M5lYl0Ig1QtxxJVbuT_UnTQWTmWQZeojRB7jB3q1/exec
```

## Déploiement
1. Pousse ce dossier sur un repo GitHub (`main`).
2. Active **GitHub Pages** (source = GitHub Actions). Le workflow `deploy.yml` est fourni.
3. Ouvre la page : saisis **l’URL /exec** et la **clé API** → Valider.
