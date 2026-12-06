# Comparateur de prix automatisé avec n8n

Workflow n8n qui compare automatiquement le prix d'un produit (exemple : **SanDisk Ultra Flair 64GB USB 3.0**) sur plusieurs sites, enregistre les résultats dans Google Sheets et envoie un récapitulatif par e-mail.

## Fonctionnement

1. **Schedule Trigger** : déclenche le workflow automatiquement.
2. **Collecte en parallèle** sur 4 sites :
   - Jumia Maroc (via ScraperAPI)
   - Avito Maroc
   - AliExpress (via ScraperAPI, rendu JavaScript activé)
   - eBay France
3. **Extraction HTML** : récupération des titres et des prix avec des sélecteurs CSS.
4. **Nettoyage (nœuds Code)** : normalisation des données (date, site, nom, prix).
5. **Merge** : fusion des 4 sources en une seule liste.
6. **Google Sheets** : ajout des lignes (historique des prix).
7. **Gmail** : envoi d'un e-mail HTML qui regroupe les prix par site.

## Technologies

n8n, ScraperAPI, HTTP Request, extraction HTML (CSS selectors), JavaScript, Google Sheets API, Gmail API.

## Prérequis

- Une instance n8n (cloud ou auto-hébergée)
- Un compte [ScraperAPI](https://www.scraperapi.com/) et sa clé API
- Un compte Google (Sheets et Gmail) avec les credentials OAuth2 configurés dans n8n
- Un Google Sheet avec les colonnes : `date`, `site`, `nom`, `prix`

## Installation

1. Dans n8n : **Workflows > Import from file** et sélectionner `price-comparison-workflow.json`.
2. Remplacer les valeurs suivantes (aucune donnée personnelle n'est stockée dans le fichier) :

   | Placeholder | Où | À remplacer par |
   |---|---|---|
   | `YOUR_SCRAPERAPI_KEY` | URL des nœuds `HTTP Request` (Jumia) et `HTTP Request2` (AliExpress) | votre clé ScraperAPI |
   | `YOUR_GOOGLE_SHEET_ID` | nœud `Append row in sheet1` | l'ID de votre Google Sheet |
   | `YOUR_EMAIL@example.com` | nœud `Send a message1` | l'adresse qui reçoit le récapitulatif |
   | `YOUR_CREDENTIAL_ID` | nœuds Google Sheets et Gmail | reconnecter vos credentials dans n8n |

3. Régler la fréquence dans le nœud **Schedule Trigger**.
4. Tester avec **Execute workflow**, puis activer le workflow.

## Adapter à un autre produit

Modifier la recherche dans les URL des nœuds `HTTP Request`, `HTTP Request1`, `HTTP Request2` et `HTTP Request4`, ainsi que le sujet de l'e-mail.

## Limites

- Les sélecteurs CSS dépendent de la structure des sites : ils peuvent devoir être mis à jour si un site change son HTML.
- Respecter les conditions d'utilisation de chaque site et les limites de votre offre ScraperAPI.

## Sécurité

Ne publiez jamais votre clé API ni vos identifiants. Ce dépôt contient uniquement des placeholders.
