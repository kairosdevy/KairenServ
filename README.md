<div align="center">

# 💜 KaïrenServ

**Le gestionnaire de serveurs Minecraft Bedrock pour Windows.**

[![Version](https://img.shields.io/github/v/release/kairosdevy/KairenServ?color=cba6f7&label=Version&style=for-the-badge)](https://github.com/kairosdevy/KairenServ/releases)
![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-89b4fa?style=for-the-badge&logo=windows)
![Minecraft](https://img.shields.io/badge/Minecraft-Bedrock-a6e3a1?style=for-the-badge)
![Thème](https://img.shields.io/badge/Catppuccin-Mocha%20Mauve-cba6f7?style=for-the-badge)

[**📥 Télécharger KaïrenServ**](https://github.com/kairosdevy/KairenServ/releases/latest) • [**🐞 Signaler un problème**](https://github.com/kairosdevy/KairenServ/issues/new) • [**📋 Historique des versions**](https://github.com/kairosdevy/KairenServ/releases)

</div>

---

## Présentation

**KaïrenServ**, anciennement JadoServ, est une application de gestion locale conçue pour créer, importer et administrer des serveurs Minecraft Bedrock sur Windows.

Son interface **Catppuccin Mocha Mauve** réunit les outils nécessaires au lancement des serveurs, à la gestion des fichiers et des plugins, à la configuration réseau et à la sauvegarde des données. Plusieurs logiciels serveur sont disponibles dans une seule application.

## ✨ Fonctionnalités

- **Création et importation** de serveurs dans le dossier de ton choix.
- **Gestion des processus** : démarrage, arrêt, redémarrage et suivi de l'état.
- **Console** : affichage des journaux, commandes pour les moteurs qui prennent en charge l'entrée standard, export des logs.
- **Surveillance** : mémoire utilisée, durée d'exécution et PID.
- **Fichiers et plugins** : accès aux configurations et gestion des formats de plugins compatibles.
- **Sauvegardes ZIP** des serveurs arrêtés.
- **Gestion réseau** : attribution et vérification des ports dans la plage 19130–19180.
- **Mises à jour** de l'application et des logiciels serveur gérés.
- **Interface personnalisée** : thème mauve, assistant de création et fenêtre de nouveautés au démarrage.

## 🧩 Logiciels compatibles

| Logiciel | Environnement requis | Mise à jour du logiciel |
| :--- | :--- | :--- |
| [PowerNukkitX](https://github.com/PowerNukkitX/PowerNukkitX) | Java 21+ 64 bits | Releases GitHub |
| [Altay](https://getaltay.org/) | PHP compatible avec le moteur | Releases GitHub |
| [BetterAltay](https://github.com/BetterAltayBedrock/BetterAltay) | PHP compatible avec le moteur | Releases GitHub |
| [Dragonfly](https://github.com/df-mc/dragonfly) | Go (compilation) ou exécutable local | Go pour les installations gérées |
| [Bedrock Dedicated Server](https://www.minecraft.net/en-us/download/server/bedrock) | Windows 64 bits | Source officielle Minecraft ou ZIP local |
| [Endstone](https://endstone.dev/stable/) | Python compatible ou installation existante | pip pour les installations gérées |

> Les environnements Java, PHP, Go et Python doivent être installés lorsqu'ils sont nécessaires. Pour Bedrock Dedicated Server, l'acceptation des conditions officielles Minecraft est requise avant d'activer le téléchargement automatique. Dragonfly se lance dans sa console Windows et s'arrête proprement avec `Ctrl+C`.

## 📥 Installation sous Windows

### Prérequis

- Windows 10 ou Windows 11 **64 bits**.
- .NET Framework 4.8.
- Une connexion Internet pour les téléchargements et les mises à jour.
- Un espace disque adapté aux serveurs et à leurs sauvegardes.

### Installation

1. Ouvre la [page des téléchargements](https://github.com/kairosdevy/KairenServ/releases/latest).
2. Télécharge l'installateur `KairenServ-Setup-X.Y.Z.exe`.
3. Exécute l'installateur, choisis le dossier d'installation et sélectionne si tu souhaites créer un raccourci sur le bureau.
4. Lance KaïrenServ, puis clique sur **Nouveau serveur** ou **Importer un serveur**.
5. Sélectionne le logiciel serveur et configure son environnement, ses ports et ses options.

**Tu utilises déjà JadoServ ?** Ferme l'ancienne application avant de lancer KaïrenServ. Les répertoires de données existants sont réutilisés lorsqu'ils sont détectés.

## 🌐 Configuration réseau

KaïrenServ vérifie les ports locaux et les ports attribués aux autres serveurs de l'application. Pour PowerNukkitX, si NetherNet est compatible, le mode automatique privilégie le premier port UDP libre situé après le port principal.

| Exemple de serveur | Port principal | NetherNet UDP |
| :--- | :---: | :---: |
| Lobby | 19132 | 19133 |
| Faction | 19134 | 19135 |
| Mini-jeux | 19136 | 19137 |

Les ports réels dépendent de leur disponibilité sur la machine. Une configuration locale ne rend pas automatiquement le serveur accessible depuis Internet : le pare-feu et le routeur peuvent nécessiter une configuration complémentaire.

## 🔄 Système de mises à jour

### Application

Au démarrage, KaïrenServ affiche une fenêtre de nouveautés et recherche les versions publiées sur ce dépôt GitHub. Si une version plus récente est disponible, il propose de télécharger son installateur.

Le manifeste `kairenserv-update.json` contient notamment le numéro de version, le lien de téléchargement, la taille et l'empreinte SHA-256 de l'installateur. L'installation est soumise à confirmation et exige que les serveurs soient arrêtés.

### Logiciels serveur

Pour les installations officielles gérées, KaïrenServ permet de rechercher une version plus récente avant le lancement et de sauvegarder les données avant le remplacement du moteur. L'option reste configurable pour chaque serveur.

Les moteurs personnalisés ou importés ne doivent pas être remplacés sans ton accord. Vérifie également la compatibilité des plugins avant toute mise à jour.

## 🗂️ Données et sauvegardes

Les nouvelles installations stockent leurs données locales dans :

```text
%LOCALAPPDATA%\KairenServ
├── serveurs/
├── sauvegardes/
└── serveurs.json
```

Si des données JadoServ existantes sont détectées, leur emplacement historique peut être conservé. Chaque serveur peut utiliser un dossier personnalisé.

## 🐞 Assistance et développement

Tu peux signaler un bug ou proposer une fonctionnalité dans les [Issues](https://github.com/kairosdevy/KairenServ/issues).

Pour faciliter le diagnostic, indique la version de KaïrenServ, le moteur serveur utilisé et les messages d'erreur pertinents, sans communiquer de mots de passe, de clés privées ou de jetons d'accès.

---

<div align="center">

**KaïrenServ — Développé par Kaïros 💜**

*Gère tes serveurs. Crée tes mondes.*

</div>
