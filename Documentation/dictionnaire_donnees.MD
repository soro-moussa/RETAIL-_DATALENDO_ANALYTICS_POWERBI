# DICTIONNAIRE DES DONNEES

## 1. Présentation

Ce document présente la structure des données utilisées dans le projet RETAIL DATALENDO ANALYTICS.

## 2. Sources de données

| fichier	| Description | sources du fichier |
|---|---:|---:|
|clients | Informations sur les clients | [clients](../Data/clients.csv) |
|paiements | Historique des commandes | [paiements](../Data/paiements.csv) |
|produits | Catalogue des produits | [produits](../Data/produits.csv) |
|ventes | Détails des ventes | [ventes](../Data/ventes.csv) |

## 3. Modélisation

Le modèle de données repose sur une architecture en étoile.

### Table de faits
- ventes

### Tables de dimensions
- clients
- paiements
- produits
- calendrier (Créer par une mesure DAX)

## 4. Traitement des données

- Modification du type de la colonne marge dans la table produits (type **texte** à type **nombre décimal fixe**)

## 5. Mesures DAX

Voir le modèle sémantique