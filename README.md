# RoomMVVMDemo

Une application Android de démonstration illustrant l'architecture **MVVM (Model-View-ViewModel)** utilisant la bibliothèque **Room** pour la persistance des données.

## 🚀 Fonctionnalités

- **Gestion de Notes** : Ajouter et supprimer des notes.
- **Persistance Locale** : Utilisation de Room Database pour stocker les données de manière permanente.
- **Architecture Moderne** : Séparation claire des responsabilités avec MVVM.
- **Réactivité** : Utilisation de LiveData pour mettre à jour l'interface utilisateur automatiquement.

## 🏗️ Architecture

Le projet est structuré selon les composants suivants :

- **Model (Room)** :
    - `Note` : L'entité représentant une note (id, titre, description).
    - `NoteDao` : Interface d'accès aux données.
    - `NoteDatabase` : Point d'accès principal à la base de données SQLite.
- **Repository** : `NoteRepository` gère les opérations de données et sert d'abstraction entre la source de données et le ViewModel.
- **ViewModel** : `NoteViewModel` fournit les données à l'UI et survit aux changements de configuration.
- **View** :
    - `MainActivity` : Affiche la liste des notes.
    - `NoteAdapter` : Gère l'affichage des éléments dans le RecyclerView.

## 🛠️ Technologies utilisées

- **Langage** : Java
- **Base de données** : [Room](https://developer.android.com/training/data-storage/room)
- **Composants d'architecture** : LiveData, ViewModel
- **UI** : RecyclerView, CardView, Material Design

## 📦 Installation

1. Clonez le dépôt.
2. Ouvrez le projet dans **Android Studio**.
3. Synchronisez le projet avec les fichiers Gradle.
4. Lancez l'application sur un émulateur ou un appareil physique.

---
Projet réalisé dans le cadre d'un apprentissage sur la persistance de données Android.
