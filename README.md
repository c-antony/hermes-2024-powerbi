# 📊 Hermès 2024 — Rapport Power BI

Rapport d'analyse des ventes **Hermès 2024** développé sous Power BI Desktop.  
Ce projet couvre les performances commerciales par produit, canal de vente, pays client et période.

---

## 🗂️ Structure du rapport

| Page | Description |
|------|-------------|
| 🏠 **Accueil** | Page de navigation avec accès rapide aux sections |
| 📊 **Dashboard** | Vue d'ensemble des KPIs clés (CA, marge, transactions) |
| 📦 **Produits** | Analyse des performances par catégorie et produit |
| 📅 **Temporel** | Évolution des ventes dans le temps (MoM, YoY) |

---

## 📈 KPIs & Mesures

- **CA Total** — Chiffre d'affaires global
- **CA 2023 vs 2024** — Comparaison annuelle
- **Var YoY %** — Variation Year-over-Year
- **Var MoM %** — Variation Month-over-Month
- **Panier Moyen** — Valeur moyenne par transaction
- **Taux de Marge** — Rentabilité des ventes
- **Transactions** — Nombre de ventes réalisées

---

## 🔍 Dimensions d'analyse

- Année / Mois
- Canal de vente
- Catégorie de produit
- Produit
- Pays client
- Vendeur

---

## 🎨 Charte graphique

Palette inspirée de l'univers Hermès :

| Couleur | Code | Usage |
|---------|------|-------|
| Or foncé | `#B8860B` | Accents & mise en valeur |
| Crème | `#F5F0E8` | Arrière-plans |
| Anthracite | `#2C2C2C` | Textes & titres |

---

## 🛠️ Modèle de données

- **Table Ventes** — Données transactionnelles
- **Calendrier** — Table de dates pour l'intelligence temporelle
- **_Mesure** — Table de mesures DAX

---

## 🚀 Utilisation

1. Ouvrir le fichier `hermes_2024.pbix` avec **Power BI Desktop**
2. Actualiser les données si besoin via *Accueil > Actualiser*
3. Utiliser les slicers pour filtrer par période, canal, catégorie ou produit

---

## 📁 Fichiers

```
📦 hermes-2024-powerbi
 ┣ 📊 hermes_2024.pbix
 ┗ 📄 README.md
```

---

*Projet réalisé avec Power BI Desktop*
