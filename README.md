# TTES-ICG — Infra (Docker & déploiement)

Ce dépôt orchestre les 3 conteneurs du projet (PostgreSQL, backend Laravel, frontend Angular) via Docker Compose.

## Prérequis
- Docker + Docker Compose installés
- Avoir cloné les 3 dépôts **côte à côte**, dans le même dossier parent :

```
mon-dossier-projet/
├── ttes-icg-backend/
├── ttes-icg-frontend/
└── ttes-icg-infra/      <- vous êtes ici
```

## Cloner les 3 dépôts d'un coup
```bash
mkdir mon-dossier-projet && cd mon-dossier-projet
git clone https://github.com/<votre-compte>/ttes-icg-backend.git
git clone https://github.com/<votre-compte>/ttes-icg-frontend.git
git clone https://github.com/<votre-compte>/ttes-icg-infra.git
cd ttes-icg-infra
```

## Lancer tout le projet
```bash
docker compose up --build
```
- Backend disponible sur http://localhost:8000
- Frontend disponible sur http://localhost:4200
- PostgreSQL disponible sur le port 5432

## Arrêter
```bash
docker compose down
```

## Responsable
Étudiant E (DevOps/QA) — garant que l'environnement Docker tourne pour toute l'équipe dès la Semaine 1, et que le contrat API est respecté par le frontend et le backend.

## À faire en Semaine 1-2
- [ ] Affiner les `Dockerfile` de `ttes-icg-backend` et `ttes-icg-frontend` (actuellement des squelettes de base)
- [ ] Ajouter un script d'initialisation de la base (migrations automatiques au démarrage)
- [ ] Documenter les variables d'environnement dans `.env.example`
- [ ] Mettre en place la protection des branches `main`/`develop` sur les 3 dépôts GitHub
