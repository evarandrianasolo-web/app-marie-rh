# 🎯 Marie Fontaine RH — App de recrutement IA

Application de pilotage de missions RH construite pendant la formation Studeria.  
Sem. 6 : construction · Sem. 7 : déploiement, sécurité, mise en production.

---

## Ce que fait cette app (ce qu'un Fillout ne fait pas)

| Fonctionnalité | Fillout | Cette app |
|---|---|---|
| Formulaire de candidature | ✓ | ✓ |
| Liste des postes ouverts | ✗ | ✓ |
| Analyse IA du CV (score + synthèse) | ✗ | ✓ |
| Dashboard de pilotage pour Marie | ✗ | ✓ |
| Changement de statut en temps réel | ✗ | ✓ |
| Génération synthèse mission par IA | ✗ | ✓ |
| Navigation multi-vues dans une seule app | ✗ | ✓ |

---

## Stack

| Couche | Outil |
|--------|-------|
| Frontend | HTML/CSS/JS vanilla — zéro dépendance, aucun build |
| IA | Claude Haiku (Anthropic API) |
| Automatisation | Make.com (webhook → Airtable → Gmail) |
| Hébergement | Vercel |
| Base de données | Airtable (données candidats + missions) |

---

## Variables d'environnement

Configurer dans Vercel → Settings → Environment Variables :

```
ANTHROPIC_API_KEY=sk-ant-...
MAKE_WEBHOOK_URL=https://hook.eu2.make.com/...
```

> ⚠️ Ne jamais mettre ces valeurs dans le code. Voir `.env.example`.

---

## Déployer en 3 étapes

**1. Forker ce repo** — bouton Fork en haut à droite de GitHub

**2. Importer dans Vercel**
- New Project → Import → sélectionner le fork
- Framework Preset : **Other** (pas de build requis)
- Deploy

**3. Configurer les env vars**
- Settings → Environment Variables
- Ajouter les 2 variables ci-dessus
- Redeploy

---

## Test en local

1. Copier `config.example.js` en `config.js`
2. Remplir `ANTHROPIC_API_KEY` et `MAKE_WEBHOOK_URL` dans `config.js`
3. Ouvrir `index.html` dans le navigateur (ou **Live Server** dans VS Code)

> `config.js` est dans `.gitignore` — **ne jamais le committer**.

**Sans `config.js`** : l'app fonctionne en mode simulation (scores calculés automatiquement, pas d'appel API). Un 404 sur `config.js` dans la console est sans conséquence.

**Mot de passe démo dashboard** : `marie2026`

---

## Structure

```
/
├── index.html        # App complète — 3 vues, routing JS vanilla
├── .env.example      # Modèle de variables d'environnement
├── vercel.json       # Config Vercel (framework: null, no build)
└── README.md
```

---

## Les 3 vues de l'app

**Vue 1 — Missions publiques** : liste des postes ouverts, filtrables par type (CDI/CDD/Freelance), avec bouton Postuler par mission.

**Vue 2 — Formulaire de candidature** : formulaire pré-rempli avec le poste, analyse IA du profil, résultat visible par le candidat (score + synthèse + points clés + statut).

**Vue 3 — Dashboard Marie** (accès par mot de passe) : KPIs missions, liste des candidats par poste avec score IA, changement de statut en 1 clic, bouton "Synthèse IA" → génère un email de synthèse prêt à envoyer au client.
