# 📱 RoomMVVMDemo — Notes App (Android MVVM + Room)
Application Android simple de gestion de notes utilisant *Room, ViewModel, LiveData et RecyclerView* selon une architecture MVVM propre.
---
## 🚀 Objectif du projet
Créer une application permettant de :
- Ajouter une note (titre + description)
- Afficher les notes dans une liste
- Supprimer une note (clic long)
- Supprimer toutes les notes
- Conserver les données localement avec Room (SQLite)
---
## 🧱 Architecture utilisée
Pattern *MVVM (Model - View - ViewModel)*

UI (Activity + RecyclerView)
↓
ViewModel
↓
Repository
↓
Room (DAO + Database)
↓
SQLite

---
## 📦 Fonctionnalités
- ✔️ Ajout de notes
- ✔️ Suppression d’une note
- ✔️ Suppression de toutes les notes
- ✔️ Affichage dynamique avec LiveData
- ✔️ Persistance locale (Room)
- ✔️ Architecture propre et maintenable
- ✔️ UI avec RecyclerView + CardView
---
## 🛠️ Technologies utilisées
- Java (Android)
- Room Persistence Library
- LiveData
- ViewModel
- RecyclerView
- CardView
- ExecutorService (threads background)
---
## 📁 Structure du projet

com.example.roommvvmdemo
│
├── data
│   ├── local
│   │   ├── Note.java
│   │   ├── NoteDao.java
│   │   └── NoteDatabase.java
│   └── NoteRepository.java
│
├── ui
│   ├── MainActivity.java
│   └── NoteAdapter.java
│
└── viewmodel
└── NoteViewModel.java

---
## 📌 Dépendances Gradle
```gradle
def room_version = "2.8.4"
def lifecycle_version = "2.9.3"
implementation "androidx.room:room-runtime:$room_version"
annotationProcessor "androidx.room:room-compiler:$room_version"
implementation "androidx.room:room-livedata:$room_version"
implementation "androidx.lifecycle:lifecycle-viewmodel:$lifecycle_version"
implementation "androidx.lifecycle:lifecycle-livedata:$lifecycle_version"
implementation "androidx.recyclerview:recyclerview:1.4.0"
implementation "androidx.cardview:cardview:1.0.0"

⸻

🧠 Fonctionnement global

➕ Ajouter une note

1. L’utilisateur saisit un titre + description
2. Clique sur AJOUTER
3. ViewModel → Repository → Room
4. La base SQLite est mise à jour
5. LiveData notifie automatiquement l’UI
6. RecyclerView se met à jour

⸻

🗑️ Supprimer une note

* Clic long sur une note
* Suppression via DAO
* Mise à jour automatique de la liste

⸻

🔄 LiveData

* Observe les changements de la base de données
* Met à jour l’UI automatiquement
* Respecte le cycle de vie Android

⸻

💾 Persistance

Les données sont stockées localement dans SQLite via Room :

* Les notes restent après fermeture de l’app
* Les données restent après redémarrage du téléphone

⸻

🧪 Tests à effectuer

Test 1 — Ajout

* Ajouter plusieurs notes
* ✔️ Elles apparaissent instantanément

Test 2 — Suppression

* Maintenir un clic sur une note
* ✔️ Elle disparaît

Test 3 — Suppression totale

* Cliquer sur “SUPPRIMER TOUTES LES NOTES”
* ✔️ Liste vide

Test 4 — Rotation écran

* Tourner l’écran
* ✔️ Données conservées

Test 5 — Redémarrage app

* Fermer et rouvrir l’application
* ✔️ Notes toujours présentes

⸻

📌 Points importants

* Room remplace SQLiteOpenHelper
* LiveData évite les refresh manuels
* ViewModel survit aux rotations
* Repository centralise la logique data
* RecyclerView optimise l’affichage

