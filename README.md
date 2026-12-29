# Analyse des Réclamations Santé – Reporting Power BI & Audit

Projet d'analyse de données portant sur **4 500 réclamations d'assurance santé** (montant global de **22,56 M DH**) couvrant la période **2022–2024**.  
L'objectif est de concevoir un tableau de bord exécutif sous **Power BI**, appuyé par un contrôle de cohérence des indicateurs, afin de suivre la répartition des montants par statut, spécialité médicale et genre.

## Aperçu des indicateurs clés (KPIs)

- **Volume total des dossiers** : 4 500 réclamations
- **Montant total analysé** : 22,56 M DH
- **Répartition par statut** :
  - Approuvée : 1 522 dossiers (33,8 %) — 7,80 M DH
  - Refusée : 1 512 dossiers (33,6 %) — 7,55 M DH
  - En attente : 1 466 dossiers (32,6 %) — 7,21 M DH
- **Répartition par genre** : 50,77 % Femmes / 49,23 % Hommes (contrôle de structure)
- **Période des données** : 2022–2024 (Date d'analyse : 2026)

## Stack technique et méthodologie

- **Power BI Desktop** : modélisation des données, mesures DAX, formatage dynamique des KPIs et mise en page du rapport.
- **Audit et qualité** : vérification de la cohérence des totaux, des pourcentages et de la structure des dossiers.
- **SQL (contexte amont)** : travaux de préparation initialement menés sur `enhanced_health_insurance_claims` (fichiers `.sql` non inclus dans ce dépôt).

## Constats et interprétation métier

L'analyse met en évidence une répartition quasi uniforme entre les statuts (environ un tiers chacun) et un écart limité entre les spécialités médicales (Pédiatrie, Orthopédie, Neurologie, Médecine générale, Cardiologie).  
Ce profil correspond à un jeu de données équilibré ou synthétique, utile pour valider la structure du modèle de données et la fiabilité du pipeline avant toute interprétation opérationnelle avancée.

## Contenu du dépôt

- **Rapport Power BI (`Analyse Réclamations Santé...`)** : tableau de bord interactif des réclamations et KPIs.
- **Synthèse PDF (`Rapport Analyse Réclamation...`)** : version exportée du reporting et de la note d'audit.
- **Note** : les scripts SQL ne sont pas inclus dans ce dépôt ; la présentation se concentre sur les livrables BI et d'audit.

## Pistes d'amélioration

- Intégrer les motifs de refus pour identifier les causes racines.
- Mesurer le délai de traitement moyen (Cycle Time) des dossiers en attente.
- Ajouter le montant moyen par dossier (Claim Size / Severity) par spécialité et par statut.
