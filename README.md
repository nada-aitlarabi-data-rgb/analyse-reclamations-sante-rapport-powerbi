# Analyse des Réclamations Santé – Reporting Power BI & Audit

Projet d'analyse de données portant sur *4 500 réclamations d'assurance santé* (montant global de *22,56 M DH) couvrant la période **2022–2024* (*Trim 3 2022 – Trim 3 2024*).
L'objectif est de concevoir un tableau de bord exécutif interactif sous *Power BI*, appuyé par un contrôle de cohérence des indicateurs, afin de suivre l'évolution trimestrielle et la répartition des montants par statut, spécialité médicale et genre.

## Aperçu des indicateurs clés (KPI)

* *Volume total des dossiers :* 4 500 réclamations
* *Montant total analysé :* 22,56 M DH
* *Répartition par statut :*
  * *Approuvée :* 1 522 dossiers (33,8 %) — 7,80 M DH
  * *Refusée :* 1 512 dossiers (33,6 %) — 7,55 M DH
  * *En attente :* 1 466 dossiers (32,6 %) — 7,21 M DH
* *Répartition par genre :* 50,77 % Femmes / 49,23 % Hommes (contrôle de structure)
* *Période des données :* 2022–2024 (Trim 3 2022 à Trim 3 2024) — Date d'analyse : 2026

## Stack technique et méthodologie

* *Power BI Desktop :* modélisation des données, mesures DAX, formatage dynamique des KPIs, navigation multi-pages (Accueil, Tableau de Bord, Audit et Note) et mise en page du rapport.
* *Audit et qualité :* vérification de la cohérence des totaux, des pourcentages et de la structure des dossiers.
* *SQL (contexte amont) :* travaux de préparation et de vérification initialement menés sur le jeu de données enhanced_health_insurance_claims (scripts SQL non inclus dans ce dépôt).

## Constats et interprétation métier

L'analyse met en évidence une répartition quasi uniforme entre les statuts (environ un tiers chacun) et un écart limité entre les spécialités médicales (*Pédiatrie, **Orthopédie, **Neurologie, **Médecine générale, **Cardiologie*).

Sur l'*évolution trimestrielle* (Trim 3 2022 – Trim 3 2024), la courbe reste relativement stable avant d'enregistrer une baisse marquée au dernier trimestre (*Trim 3 2024*), ce qui indique probablement un trimestre partiel/incomplet dans la base source.

Ce profil correspond à un *jeu de données équilibré ou synthétique*, utile pour valider la structure du modèle de données et la fiabilité du pipeline avant toute interprétation opérationnelle avancée.

## Contenu du dépôt

* *Rapport Power BI (Analyse Réclamations Santé.pbix) :* tableau de bord interactif avec page d'*Accueil* (navigation), *Tableau de Bord* (KPIs & vue trimestrielle) et *Note d'Audit*.
* *Synthèse PDF (Rapport Analyse Réclamations Santé.pdf) :* version exportée du reporting et de la note d'audit.
* Note : les scripts SQL ne sont pas inclus dans ce dépôt ; la présentation se concentre sur les livrables BI et d'audit.

## Pistes d'amélioration

* Intégrer les *motifs de refus* pour identifier les causes racines des rejets.
* Mesurer le *délai de traitement moyen (Cycle Time)* des dossiers en attente.
* Ajouter le *montant moyen par dossier (Claim Size / Severity)* par spécialité et par statut.
* Vérifier la complétude du *Trim 3 2024* avant toute analyse de tendance définitive.
