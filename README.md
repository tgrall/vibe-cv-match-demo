# 🎯 CV Match — France Travail

Application de démonstration permettant de matcher un CV avec des offres d'emploi, d'analyser les écarts de compétences et de générer des lettres de motivation personnalisées.

> **⚡ Ce projet a été entièrement réalisé en Vibe Coding avec [GitHub Copilot CLI (Claude Opus 4.6)](https://githubnext.com/projects/copilot-workspace/).**
> Aucune ligne de code n'a été écrite manuellement. Tout a été généré par IA à partir de prompts conversationnels, du scaffold Next.js jusqu'aux données mock et au polish final.

---

## 📸 Fonctionnalités

| Fonctionnalité | Description |
|----------------|-------------|
| **Upload de CV** | Drag & drop d'un PDF ou saisie manuelle complète |
| **Profil structuré** | Compétences en tags éditables, expériences, formations |
| **Matching intelligent** | Scoring pondéré (compétences 60%, expérience 25%, localisation 15%) |
| **Filtres avancés** | Type de contrat, localisation, salaire minimum |
| **Analyse des écarts** | Radar chart comparant compétences CV vs offres |
| **Formations recommandées** | Suggestions basées sur les compétences manquantes |
| **Lettre de motivation** | Génération template-based + éditeur + export PDF |
| **Mode démo** | Bouton "Démo rapide" pour parcourir le flow en 1 clic |

---

## 🛠️ Stack technique

- **Framework** : Next.js 16.1.6 (App Router, `next start`, pas d'API routes)
- **UI** : shadcn/ui + Tailwind CSS v4
- **State** : Zustand avec persistance localStorage
- **Charts** : Recharts (radar chart)
- **PDF** : html2pdf.js (export lettre de motivation)
- **Icônes** : Lucide React
- **Données** : 100% mock (31 offres, 15 formations, 3 CV de démo)
- **Serveur** : Aucun — tout fonctionne côté client

---

## 🚀 Démarrage rapide

```bash
cd cv-match
npm install
npm run dev
```

Ouvrir [http://localhost:3000](http://localhost:3000) dans le navigateur.

---

## 🧠 Vibe Coding — Comment ce projet a été construit

Ce projet est un exemple de **vibe coding** : un workflow où le développeur décrit ce qu'il veut en langage naturel et l'IA génère tout le code. Voici les prompts exacts utilisés, dans l'ordre chronologique.

### Prompt 1 — Création du plan d'implémentation

```
peux tu prendre le fichier PRD-matching-cv-offres.md et preparer un plan
pour une implementation en nextjs 16 + shadcn avec local storage (no server)
```

L'IA a analysé le PRD (Product Requirements Document) de 183 lignes, posé 4 questions de clarification (choix du LLM, source de données, mode de déploiement, dossier cible), puis généré un plan structuré avec 26 todos répartis en 8 phases.

**Réponses aux questions :**
- LLM : Mock data / données de démo pré-chargées
- API France Travail : Mock data / offres pré-chargées en local
- Déploiement : App Next.js classique avec `next start`
- Dossier : `cv-match/` dans le répertoire courant

### Prompt 2 — Implémentation complète (automatique)

Le plan a été approuvé et l'IA a lancé l'implémentation en mode **fleet** (sous-agents parallèles) :

1. `create-next-app` + `shadcn init` + installation des composants
2. 4 agents en parallèle : types TypeScript, 31 offres mock, 15 formations mock, 3 CV de démo, hooks localStorage
3. 4 agents en parallèle : algorithme de matching, parser CV simulé, générateur de lettre, layout + navigation
4. 5 agents en parallèle : page upload CV, page profil, page matching, page analyse, page lettre
5. 1 agent de polish : responsive, accessibilité, mode démo

**Temps total** : ~15 minutes pour 26 fichiers, 31 offres d'emploi, et un build Next.js fonctionnel.

### Prompt 3 — Correction de bug

```
la page offres ne fonctionne pas
```

L'IA a lancé le serveur de dev, navigué avec Playwright, identifié que le lien "Offres" dans la navigation pointait vers `/offres` (404) au lieu de `/matching`, et corrigé le problème dans 6 fichiers + un doublon dans le stepper + une référence manquante à une icône.

---

## 📁 Structure du projet

```
src/
├── app/
│   ├── page.tsx              # Landing page + bouton Démo rapide
│   ├── cv/
│   │   ├── page.tsx          # Upload CV (drag & drop + tabs)
│   │   └── saisie/page.tsx   # Formulaire saisie manuelle
│   ├── profil/page.tsx       # Profil structuré éditable
│   ├── matching/page.tsx     # Résultats matching + filtres
│   ├── analyse/page.tsx      # Radar chart + formations
│   └── lettre/page.tsx       # Génération lettre + export PDF
├── components/
│   ├── ui/                   # Composants shadcn (17 fichiers)
│   ├── nav-header.tsx        # Navigation responsive
│   ├── stepper.tsx           # Wizard étapes
│   ├── offre-card.tsx        # Carte offre + score
│   ├── offre-detail.tsx      # Sheet détail offre
│   ├── competence-badge.tsx  # Badge compétence coloré
│   └── radar-chart.tsx       # Radar chart recharts
├── lib/
│   ├── types.ts              # 10 types TypeScript
│   ├── matching.ts           # Algorithme de scoring
│   ├── cv-parser.ts          # Parser CV simulé
│   ├── lettre-generator.ts   # Générateur de lettre
│   └── mock-data/
│       ├── offres.ts         # 31 offres d'emploi
│       ├── formations.ts     # 15 formations
│       └── cv-samples.ts     # 3 CV de démo
├── store/
│   └── cv-store.ts           # Zustand + localStorage
└── hooks/
    ├── use-local-storage.ts  # Hook générique localStorage
    └── use-cv-store.ts       # Hook état CV
```

---

## 📊 Données de démo

### CV de démo
| Profil | Localisation | Spécialité |
|--------|-------------|------------|
| Marie Dupont | Nantes | Reconversion commerciale → dev web |
| Thomas Martin | Paris | Data Analyst senior |
| Sophie Bernard | Lyon | Marketing digital junior |

### Offres d'emploi (31)
Dev/tech (6), Data/IA (4), Commercial (4), Marketing (3), RH (3), Finance (3), Santé (2), Logistique (2), Cybersécurité (1), RSE (1), Produit/UX (2).

Mix de contrats : CDI (20), CDD (2), Stage (3), Alternance (4).
Localisations : Nantes (16), Paris (5), Lyon (2), Bordeaux (2), Toulouse (1).

---

## 🔒 RGPD

- Données stockées uniquement dans le localStorage du navigateur
- Bouton "Supprimer mes données" accessible dans la navigation
- Aucune donnée envoyée à un serveur
- Aucun tracking, aucun cookie tiers

---



---

*Généré avec ❤️ et GitHub Copilot CLI — Mars 2026*
