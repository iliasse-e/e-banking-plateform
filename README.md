# E-Banking Platform (Docker Compose)

Dépôt d'orchestration pour lancer la stack **E-Banking** en local avec Docker Compose :
- **PostgreSQL 16** (base de données applicative)
- **Keycloak 26** (authentification OIDC / JWT, import automatique du realm `ebanking-realm`)
- **Backend Spring Boot** (Resource Server JWT)
- **Frontend Angular + Nginx** (SPA avec fallback `try_files`)

> Note : ce dépôt ne contient pas le code source du backend ni du frontend. Il sert uniquement à orchestrer l'environnement local.

## Prérequis

- Docker Desktop (avec `docker compose`)
- Git

## 1. Cloner les dépôts applicatifs

Clone les deux projets sur leurs branches dédiées à Docker (`docker-compose`) :

```bash
git clone -b docker-compose https://github.com/iliasse-e/e-banking-backend e-banking-backend
git clone -b docker-compose https://github.com/iliasse-e/e-banking-frontend digital-bank

```


## 2. Configurer les chemins absolus dans `docker-compose.yml`

Dans `docker-compose.yml`, remplace les chemins absolus locaux par ceux de ta machine :

* le contexte de build du **backend** (`e-banking-backend`)
* le volume d'import Keycloak pointant vers `realm-export.json`
* le contexte de build du **frontend** (`digital-bank`)

Exemple (Windows) :

```yaml
# Backend
build:
  context: C:\chemin\vers\e-banking-backend

# Keycloak realm import
volumes:
  - C:\chemin\vers\e-banking-backend\realm-export.json:/opt/keycloak/data/import/realm-export.json:ro

# Frontend
build:
  context: C:\chemin\vers\digital-bank

```

## 3. Démarrer la stack

Depuis ce dépôt (`e-banking-platform`) :

```bash
docker compose up -d --build

```

Pour forcer un réimport propre du realm Keycloak (supprime le volume PostgreSQL/données locales) :

```bash
docker compose down -v
docker compose up -d --build

```

## Accès et comptes de test

* **Frontend (Angular / Nginx)** : `http://localhost:4200`
* **Keycloak Admin** : `http://localhost:8080/admin`
* **Backend API** : vérifier le port exposé dans `docker-compose.yml` (ex. `8080` ou `8081`)
* **Utilisateur de test** : `testuser` (password: `test1234`), `testadmin` (password: `admin1234`) (rôles `USER` / `ADMIN` selon la config du realm).
Se rendre dans le fichier `realm-export` du backend pour modifier les utilisateurs / roles.

## Points d'attention connus

* **JWT / Docker** : le backend garde `issuer-uri` sur `http://localhost:8080/realms/ebanking-realm` et utilise `SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_JWK_SET_URI` vers `http://keycloak:8080/.../certs` pour résoudre les clés sur le réseau interne Docker.
* **SPA Nginx** : le `Dockerfile` du frontend doit copier `nginx.conf` (`try_files $uri $uri/ /index.html;`) afin d'éviter les `404` au retour du callback Keycloak.

```

```
