# Android Product Management App

Application Android développée en Java dans le cadre d’un projet académique de Master 1 Informatique.

## Présentation

Android Product Management App est une application mobile permettant la gestion complète de produits à travers des opérations CRUD (Create, Read, Update, Delete).

Le projet utilise un backend local développé en Spring Boot, exposant une API REST connectée à une base de données locale.

## Fonctionnalités

* Ajout de produits
* Modification de produits
* Suppression de produits
* Liste des produits
* Consultation des détails d’un produit
* Communication avec une API REST locale
* Interface simple et fonctionnelle

## Architecture

L’application est basée sur une architecture client-serveur :

* **Frontend :** Android (Java)
* **Backend :** Spring Boot (API REST locale)
* **Base de données :** Locale (MySQL ou équivalent selon configuration)

## Technologies utilisées

* Java (Android)
* Android Studio
* Spring Boot
* API REST
* JSON
* Base de données locale

## Installation

### 1. Cloner le projet Android

```bash id="inst1"
git clone https://github.com/ConstantAndriamirado/AndroidProductManagement.git
```

### 2. Ouvrir le projet

Ouvrir avec **Android Studio**

### 3. Synchroniser Gradle

```text id="inst2"
File > Sync Project with Gradle Files
```

---

## Backend (Spring Boot)

Le backend doit être lancé localement avant l’application Android.

### Lancer le backend :

```bash id="inst3"
./mvnw spring-boot:run
```

ou via IDE (IntelliJ / Eclipse)

---

## Objectifs du projet

* Maîtriser le développement Android natif
* Implémenter une architecture client-serveur
* Créer une API REST avec Spring Boot
* Gérer les opérations CRUD complètes
* Comprendre la communication mobile-backend

## Améliorations possibles

* Authentification utilisateur
* Upload d’images produits
* Hébergement du backend en ligne
* Mode hors ligne (cache local)
* Interface UI/UX améliorée (Material Design)

## Contexte académique

Projet réalisé en Master 1 Informatique (2025) dans le cadre d’un module de développement mobile et architecture logicielle.

## Auteur

Constant Andriamirado

Master 1 Informatique – ENI Fianarantsoa

GitHub : https://github.com/ConstantAndriamirado
