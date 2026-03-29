# 🐳 Conteneurisation d'une Application Spring Boot avec Docker

> Mise en œuvre de la conteneurisation d'une application Java Spring Boot connectée à MySQL, orchestrée via Docker Compose.

---

## 📌 Aperçu du projet

Ce projet a pour objectif de mettre en œuvre la **conteneurisation d'une application Java** développée avec **Spring Boot** en utilisant **Docker**. L'application est configurée pour se connecter à une base de données **MySQL** et déployée dans un environnement multi-conteneurs à l'aide de **Docker Compose**.

Le projet couvre les étapes suivantes :

1. Création d'une application Spring Boot avec les dépendances nécessaires
2. Test local de l'application et de la connexion à la base de données
3. Écriture d'un `Dockerfile` pour transformer l'application en image Docker
4. Construction de l'image et lancement du conteneur
5. Mise en place d'une architecture multi-conteneurs via `docker-compose.yml`

---

## 🛠️ Technologies utilisées

| Technologie | Rôle |
|---|---|
| Java / Spring Boot | Framework applicatif |
| Spring Data JPA | Accès aux données |
| Spring Web | API REST |
| Lombok | Réduction du code boilerplate |
| MySQL | Base de données relationnelle |
| Docker | Conteneurisation |
| Docker Compose | Orchestration multi-conteneurs |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────┐
│              Docker Network                  │
│                                             │
│  ┌──────────────────┐  ┌──────────────────┐ │
│  │  Spring Boot App │  │   MySQL Database │ │
│  │   (Port 8081)    │◄─►│   (Port 3307)   │ │
│  └──────────────────┘  └──────────────────┘ │
└─────────────────────────────────────────────┘
```

La communication entre les conteneurs est assurée grâce à un **réseau Docker interne**, en utilisant le **nom du service** comme hôte de connexion.

---


## 🎬 Vidéo de démonstration



https://github.com/user-attachments/assets/1264ee6a-e2b3-4727-af72-df247102dd1c



---

