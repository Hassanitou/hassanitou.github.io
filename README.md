# ⚡ FlashDrop

**FlashDrop** est une application Flutter permettant de transférer rapidement des fichiers entre appareils grâce à un **QR Code** et une connexion locale.

Le destinataire scanne simplement le QR Code affiché par l'appareil émetteur pour accéder au fichier et le télécharger depuis son navigateur, sans avoir besoin d'installer FlashDrop.

---

## 🚀 Fonctionnalités

* 📁 Sélection et partage de fichiers
* 📱 Intégration au menu **Partager** d'Android
* 📷 Génération automatique d'un QR Code
* 🌐 Serveur HTTP local intégré
* 📡 Création d'un hotspot Wi-Fi local sur Android
* 🔐 URL de téléchargement protégée par un jeton temporaire
* 📊 Suivi de la progression du transfert
* 🌍 Téléchargement depuis un navigateur web
* 📦 Prise en charge de différents types de fichiers
* 🚫 Aucun stockage cloud nécessaire

---

## 🔄 Fonctionnement

Le principe de fonctionnement est simple :

```text
1. L'utilisateur sélectionne ou partage un fichier vers FlashDrop
                         ↓
2. FlashDrop crée une session de transfert temporaire
                         ↓
3. Un serveur HTTP local est démarré sur l'appareil émetteur
                         ↓
4. Un QR Code contenant l'adresse du fichier est généré
                         ↓
5. Le destinataire se connecte au réseau local si nécessaire
                         ↓
6. Il scanne le QR Code avec son appareil
                         ↓
7. Le fichier est téléchargé depuis son navigateur
```

Les fichiers ne transitent pas par un serveur cloud externe : le transfert s'effectue directement sur le réseau local.

---

## 🛠️ Technologies utilisées

* **Flutter**
* **Dart**
* **Kotlin** pour l'intégration native Android
* **Swift** pour la future intégration native iOS
* Serveur HTTP local avec `dart:io`
* QR Code
* Android Share Intent
* Method Channels Flutter/Android

---

## 📱 Plateformes

| Plateforme | État                   |
| ---------- | ---------------------- |
| Android    | ✅ Fonctionnelle        |
| iOS        | 🚧 En développement    |
| Web        | Non prévu actuellement |
| Windows    | Non prévu actuellement |
| macOS      | Non prévu actuellement |
| Linux      | Non prévu actuellement |

---

## 📂 Architecture du projet

```text
flashdrop/
├── android/                  # Code natif Android
├── ios/                      # Code natif iOS
├── lib/
│   ├── controllers/          # Contrôleurs
│   ├── models/               # Modèles de données
│   ├── screens/              # Interfaces utilisateur
│   ├── services/             # Services métier et réseau
│   └── main.dart             # Point d'entrée Flutter
├── test/                     # Tests
├── pubspec.yaml              # Dépendances Flutter
├── README.md                 # Documentation
└── .gitignore                # Fichiers exclus de Git
```

---

## 🔧 Installation pour le développement

### Prérequis

* Flutter SDK
* Dart SDK
* Android Studio ou Visual Studio Code
* Android SDK
* Git

Pour le développement iOS :

* macOS
* Xcode
* CocoaPods

### Cloner le projet

```bash
git clone https://github.com/Hassanitou/flashdrop.git
cd flashdrop
```

Installer les dépendances :

```bash
flutter pub get
```

Vérifier l'environnement :

```bash
flutter doctor
```

Lancer l'application :

```bash
flutter run
```

---

## 🌿 Organisation Git

Le projet utilise plusieurs branches pour séparer la version stable des développements en cours.

```text
main
│
└── develop
     │
     ├── feature/android-hotspot
     │
     ├── feature/android-share
     │
     └── feature/ios-support
```

### `main`

Contient la version stable de FlashDrop.

### `develop`

Contient les développements en cours avant leur intégration dans `main`.

### `feature/...`

Branches temporaires utilisées pour développer une fonctionnalité spécifique sans perturber la version stable.

Exemples :

```text
feature/android-hotspot
feature/ios-support
feature/share-intent
```

---

## 🔐 Sécurité

Les fichiers sensibles ne doivent jamais être publiés sur GitHub.

Le fichier `.gitignore` exclut notamment :

```text
android/key.properties
*.jks
*.keystore
```

Ces fichiers contiennent les informations utilisées pour signer la version Android de l'application.

---

## 🍎 Développement iOS

La version iOS sera développée à partir du même projet Flutter.

Le code Dart partagé restera principalement dans :

```text
lib/
```

Les fonctionnalités spécifiques à chaque plateforme seront séparées entre :

```text
android/    → Kotlin et configuration Android
ios/        → Swift et configuration iOS
```

Cette organisation permet de partager l'interface et une grande partie de la logique métier tout en adaptant les fonctionnalités natives à chaque système.

---

## 🗺️ Feuille de route

* [x] Sélection de fichiers
* [x] Serveur HTTP local
* [x] Génération de QR Code
* [x] Téléchargement depuis un navigateur
* [x] Intégration au menu Partager d'Android
* [x] Création d'un hotspot local sur Android
* [ ] Amélioration de la gestion des connexions réseau
* [ ] Adaptation complète à iOS
* [ ] Intégration au menu Partager d'iOS
* [ ] Tests entre Android et iPhone
* [ ] Publication sur l'App Store

---

## 👤 Auteur

**Hassanitou**

Développeur de FlashDrop.

---

## 📄 Licence et droits d'auteur

Copyright © 2026 Hassanitou.

Tous droits réservés.

Le code source de FlashDrop ne peut pas être copié, modifié, distribué ou utilisé sans autorisation préalable de l'auteur.
