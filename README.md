# ActForGood

Plateforme de dons pour le Cameroun qui met en relation des donateurs et des organisations caritatives vérifiées (ONG, institutions). Les ONG publient des campagnes, les donateurs reçoivent des recommandations et donnent par Mobile Money ou carte, et chaque don est inscrit dans un registre chaîné pour être traçable.

## Fonctionnalités

| Pour qui | Ce qu'on peut faire |
| --- | --- |
| Donateurs | Découvrir les campagnes, recevoir des recommandations, donner, suivre ses dons et son portefeuille |
| ONG et institutions | Créer et gérer des campagnes, suivre les fonds reçus |
| Administrateurs | Valider les organisations et les campagnes, superviser la plateforme |

## Architecture

```mermaid
flowchart LR
    web[ActForGood Web<br/>Angular 20] --> gw[api-gateway :8080]
    mobile[ActForGood Mobile<br/>Expo] --> gw
    gw --> user[user-service]
    gw --> campaign[campaign-service]
    gw --> matching[matching-service]
    gw --> donation[donation-service]
    gw --> wallet[wallet-service]
    gw --> tx[transaction-service]
    gw --> payment[payment-service]
    gw --> chain[blockchain-service]
    donation -.-> mq[[RabbitMQ]] -.-> notif[notification-service]
    disc[service-discovery<br/>Eureka :8761] -.- gw
    conf[config-server :8888] -.- gw
```

| Service | Port | Rôle |
| --- | --- | --- |
| `config-server` | 8888 | Configuration centralisée (Spring Cloud Config) |
| `service-discovery` | 8761 | Annuaire Eureka |
| `api-gateway` | 8080 | Point d'entrée unique (Spring Cloud Gateway) |
| `user-service` | 8081 | Comptes donateurs, ONG, institutions, administrateurs |
| `campaign-service` | 8082 | Campagnes et leur validation |
| `matching-service` | 8083 | Recommandation de campagnes selon le profil du donateur |
| `donation-service` | 8084 | Enregistrement des dons |
| `wallet-service` | 8085 | Portefeuille et soldes |
| `transaction-service` | 8086 | Historique des mouvements |
| `notification-service` | 8087 | Notifications, alimentées par RabbitMQ |
| `payment-service` | 8088 | Paiements : MTN MoMo, Orange Money, Stripe |
| `blockchain-service` | 8089 | Registre des dons chaîné par hachage SHA-256 (chaque entrée référence la précédente) |

**Pile technique :**

- **Backend :** Java 21, Spring Boot 3.2, Spring Cloud (Config, Eureka, Gateway), Maven
- **Données :** PostgreSQL 15, Redis 7, MongoDB, RabbitMQ
- **Web :** Angular 20
- **Mobile :** Expo SDK 54, React Native 0.81, React Navigation 7, Tailwind (NativeWind), architecture MVVM
- **Exploitation :** Docker Compose, Makefile

## Démarrage en local

Prérequis : Docker, Java 21 et Maven, Node.js 20 ou plus récent.

```bash
git clone https://github.com/VaneckMinlaa/ActForGood.git && cd ActForGood
cp .env.example .env
make setup        # dépendances npm (web, mobile) et build Maven des microservices
make start        # PostgreSQL, Redis, RabbitMQ, MongoDB et services via Docker Compose
```

Pour lancer les applications séparément :

```bash
cd "ActForGood Web" && npm start        # http://localhost:4200
cd "ActForGood Mobile" && npm start     # Expo, QR code pour Expo Go
```

Sans Docker, `scripts/start-microservices.sh` (ou `.bat`) démarre les microservices dans l'ordre : configuration, annuaire, passerelle, puis services métier.

## Commandes Make

| Commande | Rôle |
| --- | --- |
| `make setup` | Installation complète et création de `.env` |
| `make start` / `make stop` / `make restart` | Pile Docker |
| `make logs`, `make logs-backend` | Journaux |
| `make build` | Build backend, web et mobile |
| `make test` | Tests backend (Maven), web et mobile (Jest) |
| `make coverage` | Couverture de tests |

## Documentation

- Architecture : [Documentation/ARCHITECTURE_COMPLETE.md](Documentation/ARCHITECTURE_COMPLETE.md)
- Installation détaillée : [Documentation/GETTING_STARTED.md](Documentation/GETTING_STARTED.md)
- Variables d'environnement : [Documentation/ENVIRONMENT_CONFIGURATION.md](Documentation/ENVIRONMENT_CONFIGURATION.md)
- Déploiement : [Documentation/DEPLOYMENT.md](Documentation/DEPLOYMENT.md)
- Portefeuille et opérations : [Documentation/WALLET_BANKING_SYSTEM.md](Documentation/WALLET_BANKING_SYSTEM.md)
- Feuille de route : [Documentation/ROADMAP.md](Documentation/ROADMAP.md)
- Diagrammes Mermaid (entités, séquences) : [Diagrammes/](Diagrammes/) ; cas d'utilisation : [Modélisation/](Modélisation/)

## Organisation du dépôt

```text
ActForGood Microservices/   Microservices Spring Boot (un dossier par service)
ActForGood Web/             Application web Angular
ActForGood Mobile/          Application mobile Expo
Docker/postgres/            Création des bases au premier démarrage
scripts/                    Démarrage et arrêt des microservices
Documentation/              Architecture, installation, déploiement, feuille de route
Diagrammes/, Modélisation/  Modèles de données, séquences, cas d'utilisation
```

## Auteur

Vaneck Minla'a Dongmo Mintidem, étudiant ingénieur à l'Université de Technologie de Troyes, orienté DevOps et Cloud.
