# FlashDrop

FlashDrop est une application Flutter permettant de transférer rapidement des fichiers entre appareils Android grâce à une connexion locale et un QR Code, sans passer par un service cloud.

## ✨ Fonctionnalités

* 📁 Transfert de tous types de fichiers
* 📷 Connexion rapide par QR Code
* 📤 Intégration au menu **Partager** d'Android
* 📥 Réception simple des fichiers
* 🔒 Transfert direct entre appareils
* ☁️ Aucun stockage sur un serveur distant
* 🚀 Interface simple et intuitive

## 🛠️ Technologies utilisées

* Flutter
* Dart
* Kotlin (Android)
* QR Code
* HTTP Server local
* Wi-Fi local / Wi-Fi Direct (en cours de développement)

## 📱 Plateformes

| Plateforme | État                |
| ---------- | ------------------- |
| Android    | ✅ Disponible        |
| iOS        | 🚧 En développement |
| Windows    | 🚧 Développement    |
| macOS      | 🚧 Développement    |

## 📦 Installation

Clonez le dépôt :

```bash
git clone https://github.com/<votre-utilisateur>/FlashDrop.git
```

Accédez au projet :

```bash
cd FlashDrop
```

Installez les dépendances :

```bash
flutter pub get
```

Lancez l'application :

```bash
flutter run
```

## 📂 Structure du projet

```text
lib/
 ├── models/
 ├── screens/
 ├── services/
 ├── widgets/
 └── main.dart

android/
ios/
assets/
```

## 🔒 Confidentialité

FlashDrop respecte la vie privée de ses utilisateurs.

* Les fichiers sont transférés directement entre les appareils.
* Aucun fichier n'est envoyé vers un serveur distant.
* Aucun compte utilisateur n'est nécessaire.
* Aucune donnée personnelle n'est collectée à des fins commerciales.

Consultez la politique de confidentialité :

**https://<votre-utilisateur>.github.io/FlashDrop/privacy.html**

## 🚧 Feuille de route

* ✅ Transfert via QR Code
* ✅ Partage depuis Android
* ✅ Serveur local intégré
* 🚧 Wi-Fi Direct
* 🚧 Version iOS
* 🚧 Chiffrement de bout en bout
* 🚧 Historique des transferts
* 🚧 Reprise automatique des transferts interrompus

## 🤝 Contribution

Les contributions sont les bienvenues.

1. Forkez le projet.
2. Créez une branche :

```bash
git checkout -b feature/ma-fonctionnalite
```

3. Committez vos modifications :

```bash
git commit -m "Ajout d'une nouvelle fonctionnalité"
```

4. Poussez votre branche :

```bash
git push origin feature/ma-fonctionnalite
```

5. Ouvrez une Pull Request.

## 📄 Licence

Copyright © 2026 Lina Bezzazi.

Tous droits réservés.

Aucune partie de ce projet ne peut être reproduite, distribuée ou utilisée sans l'autorisation écrite de l'auteur.

## 👨‍💻 Auteur

**Lina Bezzazi**

Projet développé avec Flutter pour proposer une solution rapide, simple et sécurisée de transfert de fichiers entre appareils.

---

⭐ Si ce projet vous plaît, n'hésitez pas à lui attribuer une étoile sur GitHub !
