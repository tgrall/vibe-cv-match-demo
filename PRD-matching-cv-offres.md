# PRD — Application de Matching CV ↔ Offres d'emploi

## 1. Résumé exécutif

L'application **CV Match** est un outil de démonstration conçu pour France Travail. Elle permet à un demandeur d'emploi d'uploader son CV (PDF ou saisie manuelle), d'en extraire automatiquement les compétences et expériences, puis de les mettre en correspondance avec les offres d'emploi les plus pertinentes via l'API France Travail. L'application identifie également les compétences manquantes et suggère des formations, tout en proposant une génération automatique de lettre de motivation personnalisée.

---

## 2. Contexte & Problématique

### 2.1 Contexte
- France Travail accompagne des millions de demandeurs d'emploi chaque année.
- Les conseillers disposent de peu de temps par entretien (~20 min en moyenne).
- Les demandeurs d'emploi ont du mal à identifier les offres réellement compatibles avec leur profil.
- Le volume d'offres disponibles rend la recherche manuelle fastidieuse et inefficace.

### 2.2 Problèmes identifiés
| Problème | Impact |
|----------|--------|
| Recherche d'offres chronophage | Découragement des demandeurs, abandon de recherche |
| Mauvaise adéquation CV/offre | Candidatures non pertinentes, taux de conversion faible |
| Compétences manquantes non identifiées | Pas de plan de formation ciblé |
| Lettres de motivation génériques | Candidatures peu différenciantes |

### 2.3 Objectifs
- **Réduire de 70%** le temps de recherche d'offres pertinentes
- **Améliorer le taux de matching** entre candidats et offres
- **Identifier automatiquement** les écarts de compétences
- **Générer des candidatures personnalisées** en quelques secondes

---

## 3. Personas

### 3.1 Marie — Demandeuse d'emploi
- **Âge :** 34 ans
- **Situation :** En reconversion professionnelle (ancienne commerciale → développeuse web)
- **Besoin :** Trouver rapidement des offres qui valorisent ses compétences transférables
- **Frustration :** Ne sait pas quelles offres cibler avec son profil hybride

### 3.2 Thomas — Conseiller France Travail
- **Âge :** 42 ans
- **Situation :** Accompagne 120 demandeurs d'emploi
- **Besoin :** Outil rapide pour orienter les demandeurs vers les bonnes offres
- **Frustration :** Manque de temps pour analyser chaque CV en détail

---

## 4. Périmètre fonctionnel

### 4.1 MVP (Démo 30 minutes)

#### 🟢 P0 — Indispensable

| ID | Fonctionnalité | Description |
|----|----------------|-------------|
| F01 | **Upload de CV** | Upload d'un fichier PDF ou saisie manuelle des informations |
| F02 | **Parsing & extraction** | Extraction automatique des compétences, expériences, formations, langues |
| F03 | **Affichage du profil structuré** | Visualisation du CV parsé sous forme de carte de compétences |
| F04 | **Matching avec les offres** | Recherche et scoring des offres France Travail par pertinence |
| F05 | **Affichage des résultats** | Liste des offres triées par score de compatibilité avec détails |
| F06 | **Score de compatibilité** | Pourcentage de match affiché pour chaque offre |

#### 🟡 P1 — Important

| ID | Fonctionnalité | Description |
|----|----------------|-------------|
| F07 | **Analyse des écarts** | Identification des compétences manquantes par rapport aux offres ciblées |
| F08 | **Suggestion de formations** | Recommandation de formations pour combler les écarts |
| F09 | **Génération de lettre de motivation** | Lettre personnalisée générée par IA pour une offre sélectionnée |

#### ⚪ P2 — Nice to have (hors démo)

| ID | Fonctionnalité | Description |
|----|----------------|-------------|
| F10 | Historique des recherches | Sauvegarde des matchings précédents |
| F11 | Alertes email | Notification quand de nouvelles offres matchent le profil |
| F12 | Mode conseiller | Vue consolidée multi-candidats pour les conseillers |

---

### 4.2 User Stories (MVP)

```
US-01: En tant que demandeur d'emploi, je veux uploader mon CV en PDF
        afin que mes compétences soient automatiquement extraites.
        Critères d'acceptation :
        - Formats acceptés : PDF, DOCX
        - Taille max : 5 Mo
        - Extraction en moins de 10 secondes
        - Affichage d'un message d'erreur clair si le format est invalide

US-02: En tant que demandeur d'emploi, je veux voir mon profil structuré
        afin de vérifier que les informations extraites sont correctes.
        Critères d'acceptation :
        - Affichage des compétences sous forme de tags
        - Affichage des expériences avec intitulé, entreprise, durée
        - Possibilité d'éditer/corriger les informations extraites

US-03: En tant que demandeur d'emploi, je veux voir les offres qui matchent
        mon profil afin de candidater aux plus pertinentes.
        Critères d'acceptation :
        - Minimum 10 offres affichées
        - Score de compatibilité visible (0-100%)
        - Tri par pertinence par défaut
        - Filtres par localisation, type de contrat, salaire

US-04: En tant que demandeur d'emploi, je veux connaître mes compétences
        manquantes afin de planifier ma montée en compétences.
        Critères d'acceptation :
        - Liste des compétences manquantes par offre
        - Visualisation graphique des écarts (radar chart)

US-05: En tant que demandeur d'emploi, je veux générer une lettre de
        motivation personnalisée afin de gagner du temps dans ma candidature.
        Critères d'acceptation :
        - Lettre générée en moins de 15 secondes
        - Personnalisée avec les infos du CV et de l'offre
        - Téléchargeable en PDF
        - Possibilité d'éditer avant téléchargement
```

---

## 5. Exigences non fonctionnelles

| Catégorie | Exigence | Cible |
|-----------|----------|-------|
| **Performance** | Temps de parsing CV | < 10 secondes |
| **Performance** | Temps de matching | < 5 secondes |
| **Performance** | Génération lettre de motivation | < 15 secondes |
| **Disponibilité** | Uptime (contexte démo) | 99% pendant la démo |
| **Sécurité** | Données CV | Non stockées après la session (RGPD) |
| **Sécurité** | Communication | HTTPS obligatoire |
| **Accessibilité** | RGAA | Niveau AA minimum |
| **Compatibilité** | Navigateurs | Chrome, Firefox, Safari, Edge (dernières versions) |
| **Langue** | Interface | Français |

---

## 6. Métriques de succès (Démo)

| Métrique | Objectif |
|----------|----------|
| Temps total du parcours utilisateur (upload → résultats) | < 20 secondes |
| Pertinence perçue des offres matchées | > 80% des offres dans le top 5 jugées pertinentes |
| Qualité de la lettre de motivation générée | Jugée "utilisable en l'état" ou "avec modifications mineures" |
| Réaction de l'audience | Effet "wow" mesurable (questions, demandes de déploiement) |

---

## 7. Contraintes

| Type | Contrainte |
|------|------------|
| **Temps** | Développement en mode prototype (1-2 semaines) |
| **API** | Dépendance à l'API France Travail (disponibilité, rate limiting) |
| **Budget** | Utilisation de services cloud avec free tier ou coûts minimaux |
| **Données** | Pas de stockage de données personnelles (démo stateless) |
| **Réglementation** | Conformité RGPD (consentement, droit à l'effacement) |

---

## 8. Planning prévisionnel

| Phase | Durée | Livrables |
|-------|-------|-----------|
| **Semaine 1** | 5 jours | Setup projet, parsing CV, intégration API France Travail |
| **Semaine 2** | 5 jours | Algorithme de matching, UI complète, génération lettre de motivation |
| **Jour J-2** | 1 jour | Tests end-to-end, préparation données de démo |
| **Jour J-1** | 1 jour | Répétition générale, fallback plan |
| **Jour J** | 30 min | 🎤 Démo live |

---

## 9. Risques

| Risque | Probabilité | Impact | Mitigation |
|--------|-------------|--------|------------|
| API France Travail indisponible | Moyenne | Critique | Cache local + données de démo pré-chargées |
| Parsing CV imprécis | Haute | Moyen | Saisie manuelle en fallback + CV de démo pré-testé |
| Temps de réponse LLM trop long | Moyenne | Moyen | Streaming des réponses + loader UX |
| Dépassement du temps de démo | Faible | Moyen | Script de démo chronométré + raccourcis |