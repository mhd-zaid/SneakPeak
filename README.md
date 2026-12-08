# SneakPeak

Application e-commerce développée dans le cadre d'un projet académique de Mastère à l'ESGI.

## Présentation

SneakPeak est une application organisée autour d'une interface client, d'un espace d'administration et d'une API. Le projet aborde plusieurs problématiques d'une plateforme e-commerce : catalogue, panier, commandes, gestion des stocks, facturation et paiement.

## Fonctionnalités

- Consultation et recherche de produits
- Panier et parcours de commande
- Paiement en ligne avec Stripe
- Gestion des stocks
- Historique des commandes
- Gestion des factures et des adresses de livraison
- Espace d'administration
- Prise en compte de demandes liées aux données personnelles (RGPD)

## Stack technique

- Node.js
- API backend et interfaces web
- MongoDB et PostgreSQL
- Docker
- Stripe pour le paiement

## Installation locale

Prérequis : Docker et Docker Compose.

1. Cloner le dépôt :
   ```bash
   git clone https://github.com/mhd-zaid/SneakPeak.git
   cd SneakPeak
   ```
2. Créer les fichiers d'environnement locaux nécessaires à partir des modèles `.env` présents dans les différents dossiers. Ne pas y placer de véritables secrets dans Git.
3. Démarrer les services :
   ```bash
   docker compose up -d
   ```
4. Charger les données de démonstration :
   ```bash
   docker compose exec api npm run fixtures:load
   ```
5. Exécuter les migrations :
   ```bash
   docker compose exec api npm run migrate:schema
   ```
6. Lancer les tests :
   ```bash
   docker compose exec api npm run test
   ```

## Accès aux interfaces locales

- Client : [http://localhost:5173](http://localhost:5173)
- Dashboard : [http://localhost:5174](http://localhost:5174)
- API : [http://localhost:3000](http://localhost:3000)

Les services de base de données et leurs paramètres sont définis dans la configuration Docker du projet.

## Équipe et contributions

Projet réalisé en équipe. Les contributions identifiées dans le cadre du projet comprennent notamment l'intégration du paiement Stripe, la gestion des stocks, l'historique des commandes et la facturation.

- Zaid MOUHAMAD — [mhd-zaid](https://github.com/mhd-zaid)
- Rafael TAVARES DE PINHO — [Rafael93150](https://github.com/Rafael93150)
- Riadh BENCHOUCHE — [riadh-benchouche](https://github.com/riadh-benchouche)

Les fonctionnalités ont été réparties entre les membres de l'équipe ; le détail des contributions figure dans l'historique et le code du dépôt.

> Projet académique : aucune instance publique de démonstration n'est actuellement proposée. Utiliser uniquement des identifiants et secrets de test en local.
