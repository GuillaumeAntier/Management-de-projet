# 🤖 Plateforme IA Hybride — Automatisation du Support Client

> Solution d'IA hybride (NLP & Analytics) permettant d'automatiser le support de niveau 1 et d'extraire des tendances prédictives, afin de réduire les coûts opérationnels de 25% et de recentrer les collaborateurs sur l'expertise métier.

[![Status](https://img.shields.io/badge/status-en%20développement-yellow)]()
[![License](https://img.shields.io/badge/license-MIT-blue)]()
[![Scrum](https://img.shields.io/badge/methodology-Scrum-green)]()

---

## 📋 Table des matières

- [Vision du projet](#-vision-du-projet)
- [Objectifs SMART](#-objectifs-smart)
- [Architecture](#-architecture)
- [Fonctionnalités principales](#-fonctionnalités-principales)
- [Stack technique](#-stack-technique)
- [Installation](#-installation)
- [Utilisation](#-utilisation)
- [Organisation du projet](#-organisation-du-projet)
- [Méthodologie](#-méthodologie)
- [Équipe](#-équipe)
- [Contribuer](#-contribuer)
- [Licence](#-licence)

---

## 🎯 Vision du projet

Pour les **directions opérationnelles des entreprises de services**, notre solution est une **plateforme d'IA hybride (NLP & Analytics)** qui permet d'**automatiser le support de niveau 1 et d'extraire des tendances prédictives**, afin de **réduire les coûts opérationnels de 25% et de recentrer les collaborateurs sur l'expertise métier**, contrairement à une gestion de tickets traditionnelle ou un chatbot basique sans analyse de sentiment.

---

## 📊 Objectifs SMART

| Objectif | Description | Cible |
|----------|-------------|-------|
| **Automatisation** | Résoudre les requêtes entrantes sans intervention humaine | 40% dès le 2e mois de production |
| **Qualité** | Maintenir un taux de faux positifs bas avec fallback humain | < 5% de faux positifs, fallback si confiance < 0.75 |
| **Disponibilité** | Assurer la continuité du service via une architecture micro-services | 99.9% de disponibilité |

---

## 🏗️ Architecture

Le projet est structuré autour de **3 Épics** qui correspondent aux grands domaines fonctionnels :

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   Épic 1 : Gouvernance des Données & Sécurité               │
│   └── Anonymisation, pipeline d'ingestion, RGPD             │
│                                                             │
│   Épic 2 : Intelligence Service                             │
│   └── NLP, classification, sentiment, self-care             │
│                                                             │
│   Épic 3 : Interface Utilisateur & Pilotage                 │
│   └── Workspace agent, feedback loop, analytics             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## ✨ Fonctionnalités principales

### 🔒 Épic 1 — Gouvernance des Données & Sécurité
- **US-1** — Anonymisation automatique (PII Masking) via NER
- Pipeline d'ingestion centralisé pour les flux mails/chat

### 🧠 Épic 2 — Intelligence Service
- **US-2** — Classification automatique des intentions (Facturation, SAV, Information)
- **US-3** — Résumé automatique de l'historique des tickets
- **US-4** — Analyse de sentiment et priorisation des urgences
- **US-5** — Seuil de confiance configurable et fallback humain
- **US-7** — Widget de réponse rapide pour le client (self-care 24/7)

### 📈 Épic 3 — Interface Utilisateur & Pilotage
- **US-6** — Système de validation humaine (feedback loop)
- **US-8** — Tableau de bord des performances (analytics & ROI)

---

## 🛠️ Stack technique

> ⚠️ Stack prévisionnelle, à ajuster selon les choix définitifs de l'équipe.

| Domaine | Technologies envisagées |
|---------|------------------------|
| **Backend** | Python (FastAPI), Node.js |
| **IA / NLP** | spaCy, Hugging Face Transformers, OpenAI API |
| **Base de données** | PostgreSQL, Redis (cache) |
| **Frontend** | React, TailwindCSS |
| **Infrastructure** | Docker, Kubernetes, architecture micro-services |
| **Monitoring** | Prometheus, Grafana |
| **CI/CD** | GitHub Actions |

---

## 🚀 Installation

### Prérequis

- Python 3.10+
- Node.js 18+
- Docker & Docker Compose
- Git

### Cloner le projet

```bash
git clone https://github.com/<votre-org>/<nom-du-repo>.git
cd <nom-du-repo>
```

### Configuration de l'environnement

```bash
cp .env.example .env
# Éditer le fichier .env avec vos clés API et paramètres
```

### Lancer en local avec Docker

```bash
docker-compose up -d
```

L'application sera accessible sur `http://localhost:3000`.

### Lancer sans Docker (développement)

```bash
# Backend
cd backend
pip install -r requirements.txt
uvicorn main:app --reload

# Frontend (dans un autre terminal)
cd frontend
npm install
npm run dev
```

---

## 💡 Utilisation

### Exemple d'anonymisation (US-1)

**Entrée :**
```
"Bonjour, je suis Jean Dupont, mon email est jean.dupont@example.com"
```

**Sortie après PII Masking :**
```
"Bonjour, je suis [NOM_1] [NOM_2], mon email est [EMAIL_1]"
```

### Exemple de classification (US-2)

```json
{
  "message": "Je n'ai toujours pas reçu ma facture du mois dernier",
  "intent": "Facturation",
  "confidence": 0.92
}
```

---

## 📁 Organisation du projet

### Structure du repo

```
.
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   └── user_story.md
│   └── pull_request_template.md
├── backend/
│   ├── compliance/        # Module PII Masking (US-1)
│   ├── intelligence/      # NLP, classification, sentiment
│   └── analytics/         # Dashboard & KPI
├── frontend/
│   ├── workspace/         # Interface agent
│   └── dashboard/         # Interface manager
├── docs/
│   ├── backlog.md
│   └── architecture.md
├── tests/
├── docker-compose.yml
└── README.md
```

### Parties prenantes

| Acteur | Pouvoir | Intérêt | Stratégie |
|--------|---------|---------|-----------|
| **Direction (Sponsor)** | Maximal | Élevé | Reporting KPI & ROI |
| **DSI / SysAdmin** | Élevé | Moyen | Validation technique & sécurité |
| **Métier (Users finaux)** | Faible | Élevé | Inclusion dans les UAT |
| **DPO** | Critique | Moyen | Compliance RGPD |

---

## 🔄 Méthodologie

Le projet est géré en **Scrum** avec des sprints de 2 semaines.

### Cérémonies

- **Sprint Planning** — Début de sprint, sélection des US depuis le backlog
- **Daily Stand-up** — Point quotidien de 15 minutes
- **Sprint Review** — Démonstration des US terminées
- **Rétrospective** — Amélioration continue de l'équipe

### Outils

- **GitHub Issues** — Gestion du backlog (User Stories, bugs, tâches)
- **GitHub Projects** — Tableau Kanban Scrum (Backlog → Sprint Ready → In Progress → In Review → Done)
- **GitHub Milestones** — Suivi des sprints

### Workflow Git

```
main                 ← branche de production
 └── develop         ← branche d'intégration
      └── feature/us-X-<nom>   ← branches de feature
```

### Convention de commit

Le projet suit la convention [Conventional Commits](https://www.conventionalcommits.org/) :

```
feat(scope): description courte

Description détaillée si nécessaire.

Closes #<numéro-issue>
```

Exemples :
- `feat(compliance): add PII masking module`
- `fix(intelligence): correct confidence score calculation`
- `docs(readme): update installation section`

---

## 👥 Équipe

| Membre | Rôle |
|--------|------|
| **Guillaume Antier** | Développeur |
| **Edgar Couthouis** | Développeur |
| **Arthur Baudet** | Développeur |
| **Jeremy Gaudin** | Développeur |
| **Benjamin Philibert** | Développeur |

---

## 🤝 Contribuer

### Créer une nouvelle User Story

1. Ouvre une issue en utilisant le template **User Story**
2. Renseigne le format (En tant que... je veux... afin de...) et les critères d'acceptation
3. Ajoute les labels : `user-story` + `epic:<nom>`
4. Ajoute l'issue au projet GitHub

### Workflow de développement

1. Crée une branche depuis `develop` : `git checkout -b feature/us-X-nom-court`
2. Développe la fonctionnalité et ajoute des tests
3. Commit avec la convention Conventional Commits
4. Push la branche et ouvre une Pull Request vers `develop`
5. Assigne un reviewer et lie la PR à l'issue correspondante
6. Une fois validée et mergée, la carte passe automatiquement en "Done"

### Checklist avant PR

- [ ] Le code suit les conventions du projet
- [ ] Les tests unitaires passent
- [ ] La CI est au vert
- [ ] La documentation est à jour
- [ ] Les critères d'acceptation de l'US sont remplis

---

## 📜 Licence

Ce projet est réalisé dans un cadre pédagogique.

---

## 📚 Ressources

- [Documentation Scrum](https://scrumguides.org/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [GitHub Projects — Documentation](https://docs.github.com/en/issues/planning-and-tracking-with-projects)

---

<p align="center">
  Fait avec ❤️ par l'équipe projet — Séance 4 TP Groupe
</p>