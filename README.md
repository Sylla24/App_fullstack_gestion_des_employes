# Employee Management System - Fullstack Java/Angular

## Description

**Employee Management System** est une application web complète de gestion d'employés construite avec une architecture découplée. Elle combine une REST API backend robuste avec une interface utilisateur moderne et responsive, permettant une gestion efficace des données d'employés.

- **Backend** : REST API Spring Boot
- **Frontend** : Single Page Application Angular
- **Architecture** : Separation of Concerns (SPA + REST)

## Stack Technique

### Backend
- **Java 8**
- **Spring Boot 2.3.1**
- **Spring Data JPA**
- **MySQL Database**
- **Maven** (build automation)

### Frontend
- **Angular 9.1.6**
- **TypeScript 3.8.3**
- **Bootstrap 4.2.1** (UI Framework)
- **RxJS 6.5.4** (Reactive programming)

## Fonctionnalités

L'application offre un **CRUD complet** pour la gestion des employés :

- ✅ **Ajouter** un nouvel employé
- ✅ **Lister** tous les employés
- ✅ **Modifier** les informations d'un employé
- ✅ **Supprimer** un employé
- ✅ **Rechercher** des employés par nom
- ✅ **Affichage dynamique** avec images, contact et poste

## Architecture

```
├── backend/                 # REST API (Spring Boot)
│   ├── src/main/java/
│   │   └── tech/getarrays/employeemanager/
│   │       ├── model/           # Entité Employee
│   │       ├── service/         # Logique métier
│   │       ├── resource/        # Endpoints REST
│   │       ├── repo/            # Accès données (JPA)
│   │       └── exception/       # Gestion erreurs
│   └── pom.xml              # Dépendances Maven
│
└── frontend/                # Angular SPA
    ├── src/app/
    │   ├── app.component.*  # Composant principal
    │   ├── employee.service.ts   # Service HTTP
    │   └── employee.ts          # Modèle Employee
    └── package.json         # Dépendances NPM
```

## Guide de Démarrage

### Prérequis

- **Java 8+** installé
- **Node.js & npm** (pour Angular)
- **MySQL Server** en cours d'exécution
- **Maven** (inclus avec le projet via `mvnw`)

### Configuration Base de Données

1. **Créer une base de données MySQL** :

```sql
CREATE DATABASE employeemanager_db;
```

2. **Mettre à jour les credentials MySQL** dans [backend/src/main/resources/application.properties](backend/src/main/resources/application.properties) :

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/employeemanager_db
spring.datasource.username=root
spring.datasource.password=votre_motdepasse
spring.jpa.hibernate.ddl-auto=create-drop
```

### Lancer le Backend

Depuis le dossier `backend/` :

```bash
# Windows
./mvnw spring-boot:run

# Linux/Mac
./mvnw spring-boot:run
```

Le serveur backend démarre sur **http://localhost:8080**

### Lancer le Frontend

Depuis le dossier `frontend/` :

```bash
# Installer les dépendances
npm install

# Démarrer le serveur de développement Angular
npm start
# ou
ng serve
```

L'application s'ouvre automatiquement sur **http://localhost:4200**

## Endpoints API REST

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| `GET` | `/employee/all` | Récupérer tous les employés |
| `GET` | `/employee/find/{id}` | Récupérer un employé par ID |
| `POST` | `/employee/add` | Ajouter un nouvel employé |
| `PUT` | `/employee/update` | Modifier un employé |
| `DELETE` | `/employee/delete/{id}` | Supprimer un employé |

## Modèle Employee

```json
{
  "id": 1,
  "name": "Jean Dupont",
  "email": "jean.dupont@example.com",
  "jobTitle": "Développeur Java",
  "phone": "+33 1 23 45 67 89",
  "imageUrl": "https://example.com/image.jpg",
  "employeeCode": "UUID unique"
}
```

## Scripts Disponibles

### Backend
```bash
./mvnw clean      # Nettoyer les fichiers générés
./mvnw test       # Exécuter les tests unitaires
./mvnw package    # Compiler et packager l'application
```

### Frontend
```bash
npm start         # Démarrer le serveur de dev
npm run build     # Compiler pour production
npm test          # Exécuter les tests Karma
npm run e2e       # Exécuter les tests E2E Protractor
npm run lint      # Analyser le code avec TSLint
```

## Structure du Projet

- **backend/pom.xml** : Configuration Maven et dépendances Spring Boot
- **frontend/package.json** : Configuration npm et dépendances Angular
- **backend/src/main/resources/application.properties** : Configuration Spring Boot (DB, port, logging)

## Versions des Composants

- Spring Boot Parent Starter: **2.3.1.RELEASE**
- Angular: **9.1.6**
- Angular CLI: **9.1.5**
- TypeScript: **3.8.3**
- Java: **1.8**
- Bootstrap: **4.2.1**

## Développement

1. **Code Backend** : `backend/src/main/java/tech/getarrays/employeemanager/`
2. **Code Frontend** : `frontend/src/app/`
3. **Tests Backend** : `backend/src/test/java/`
4. **Tests Frontend** : `frontend/src/app/*.spec.ts`

## Gestion des Erreurs

L'application gère les erreurs suivantes :

- **404 Not Found** : Employé inexistant
- **400 Bad Request** : Données invalides
- **500 Internal Server Error** : Erreur serveur

## Configuration CORS

Le backend accepte les requêtes CORS en provenance de :
- **http://localhost:4200** (développement)

À adapter pour la production selon vos besoins.

## Exécution des Tests

```bash
# Backend - Tests unitaires
cd backend
./mvnw test

# Frontend - Tests Karma
cd frontend
npm test
```

## Compilation pour Production

### Backend
```bash
cd backend
./mvnw clean package
# Le JAR généré se trouve dans target/employeemanager-0.0.1-SNAPSHOT.jar
```

### Frontend
```bash
cd frontend
npm run build
# Les fichiers compilés se trouvent dans dist/employeemanagerapp/
```

## Troubleshooting

| Problème | Solution |
|----------|----------|
| Port 8080 déjà utilisé | Modifier `server.port` dans application.properties |
| Port 4200 déjà utilisé | `ng serve --port 4300` |
| Connexion MySQL échouée | Vérifier credentials et que le serveur MySQL s'exécute |
| CORS error | Vérifier la configuration CORS en backend |
| Module non trouvé (npm) | Exécuter `npm install` à nouveau |

## Améliorations Futures

- [ ] Authentification et autorisation (JWT)
- [ ] Pagination et tri sur les listes
- [ ] Upload d'images pour les employés
- [ ] Validation avancée côté client/serveur
- [ ] Notifications et alertes visuelles
- [ ] Responsive design amélioré
- [ ] Tests de couverture exhaustive
- [ ] Documentation API Swagger/OpenAPI

## Licence

Ce projet est à usage personnel.

---

**Dernière mise à jour** : 2026
