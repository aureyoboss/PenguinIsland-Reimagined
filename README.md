<div align="center">

# 🐧 Penguin Island - Reimagined

### Vous vous souvenez du tchat 3d révolutionnaire de Pierre et Rémi LEFORT, « Penguin-Island » ?

</div>

---

## 🌍 L'esprit de Penguin Island

**Penguin Island - Reimagined** est un projet indépendant de modernisation d'un tchat communautaire en trois dimensions créé initialement par Pierre et Rémi LEFORT - Sysness (moteur graphique, le CyberEngine).

Imaginez une île sur laquelle on se retrouve simplement pour discuter, se promener, explorer des villages, admirer un coucher de soleil ou croiser quelques manchots curieux.

L'ambition est de préserver le charme et l'identité visuelle du monde historique des débuts des années 2000, tout en lui donnant une nouvelle vie grâce à un moteur graphique moderne, une ambiance sonore immersive et des outils de création.

## ✨ Un monde qui prend vie

| Le monde | L'expérience communautaire |
| --- | --- |
| 🌅 Levers et couchers de soleil, cycle jour/nuit | 💬 Tchat en temps réel et bulles de conversation |
| 🌙 Lune, ciel étoilé et aurores boréales | 👤 Avatars masculins et féminins personnalisables |
| 🌧️ Météo régionale, pluie, orages, neige et vent | 👋 Gestes, danses et expressions des personnages |
| 🌊 Eau animée, reflets et effets de rivage | 🐧 Manchots animés et animaux à rencontrer |
| 🖼️ Remplacement des textures par des versions HD | 🎵 Ambiances, bruitages de proximité |
| 🏡 Villages, monuments et décors personnalisables | 🖥️ Mode solo, hébergement LAN et serveur dédié |

Le rendu haute définition, les effets audio, la météo, les astres, le ciel, les effets et les nouveaux objets 3D peuvent être désactivés avec **F12** pour retrouver la version classique du début des années 2000, puis réactivés à tout moment.

### 🎨 Faites de l'île un nouveau monde

L'éditeur de niveau permet d'aménager l'environnement, mais sa diffusion au public n'est pas prévue :

- Choisir des bâtiments et objets du monde dans le catalogue, avec un aperçu.
- Importer des objets statiques Wavefront OBJ avec leurs matériaux MTL et leurs textures.
- Déplacer, orienter, redimensionner, dupliquer ou supprimer les nouveaux éléments.
- Prévisualiser les changements en direct dans la scène 3D.
- Enregistrer les placements, sans modifier les données de la carte historique.
- Configurer la DukeBox avec une adresse de flux MP3 HTTPS.

### 🔊 Une ambiance sonore immersive

Le moteur audio propose une écoute de proximité des bruitages et un mixage indépendant des quatre familles de sons :

- Météo (pluie, orage, vent...).
- Bruit de vos pas sur les différentes textures.
- Cris des animaux (chat et escargot).
- Interactions avec le décor.
- Environnements.

## 🛠️ Technologies

| Technologie | Utilisation |
| --- | --- |
| **C++17** | Logique applicative, moteur et simulation |
| **Qt** | Interface, réseau, multimédia et gestion des ressources |
| **OpenGL** | Rendu 3D, éclairage, textures, effets atmosphériques et reflets |
| **CMake** | Configuration et compilation du client et du serveur |
| **TCP / Qt Network** | Communications entre clients et serveur LAN |
| **JSON** | Enregistrement des placements de l'éditeur |

Le projet privilégie une architecture native C++, sans moteur de jeu externe. La plateforme de référence est Windows.

Les textures HD utilisent le **nom exact de la ressource d'origine**. Si aucun remplacement valide n'est disponible, le moteur conserve la texture d'origine intégrée.

## 🌐 Jouer ensemble

Trois façons de rejoindre le monde :

| Mode | Description |
| --- | --- |
| **Solo** | Explorer librement, tester ses décors et profiter de l'ambiance. |
| **Héberger** | Démarrer une session depuis le client sur un réseau local. |
| **Rejoindre** | Se connecter à une session hébergée en réseau local ou à un serveur dédié (toujours local). |

### Serveur dédié

Le serveur peut fonctionner sans client graphique, sans contexte OpenGL et sans les ressources 3D du monde. Sa capacité actuelle est configurable jusqu'à 16 connexions en réseau local, pour le moment pour les tests.

> [!IMPORTANT]
> En l'état, le multijoueur est destiné à un **réseau local privé**.

## 🎮 Commandes principales

| Commande | Action |
| --- | --- |
| Clic gauche sur le sol | Se déplacer |
| Z Q S D ou flèches | Déplacer le personnage |
| Ctrl + déplacement | Courir |
| Clic gauche maintenu + souris | Orienter la caméra |
| Molette | Modifier la distance de la caméra |
| Entrée | Envoyer un message |
| F4 - F7 | Animations spéciales |
| F8 | Sourire |
| F9 | S'asseoir |
| F10 | Performances graphiques et réglages avancés |
| F12 | Basculer entre mode classique et mode amélioré |

## 🗺️ Vers de nouveaux horizons

Le projet évolue régulièrement, mais lentement ! J'espère pouvoir le diffuser un jour !

## ❤️ Crédits et remerciements

| | |
| --- | --- |
| **Lefort Brothers** | Technologie, code, design et graphismes de Penguin Island d'origine |
| **AureyoBoss** | Projet Penguin Island - Reimagined |
| **Poly by Google** | Modèles 3D, [CC-BY] via [Poly Pizza](https://poly.pizza/) |

Ce projet rend hommage au travail des créateurs du monde d'origine.

### Licence et ressources tierces

La licence du code Penguin Island - Reimagined est à préciser avant publication définitive. Les ressources historiques, les sons, les textures et les modèles tiers restent soumis à leurs droits et licences propres. Les crédits ne constituent pas une autorisation de redistribution.

### 📷 Captures d'écran
![Penguin Island - Reimagined](https://github.com/aureyoboss/PenguinIsland-Reimagined/blob/main/images/PenguinIsland%20-%20Reimagined%20(AureyoBoss)%20-%2003.jpg?raw=true)
![Penguin Island - Reimagined](https://github.com/aureyoboss/PenguinIsland-Reimagined/blob/main/images/PenguinIsland%20-%20Reimagined%20(AureyoBoss)%20-%2002.jpg?raw=true)
![Penguin Island - Reimagined](https://github.com/aureyoboss/PenguinIsland-Reimagined/blob/main/images/PenguinIsland%20-%20Reimagined%20(AureyoBoss)%20-%2004.jpg?raw=true)
![Penguin Island - Reimagined](https://github.com/aureyoboss/PenguinIsland-Reimagined/blob/main/images/PenguinIsland%20-%20Reimagined%20(AureyoBoss)%20-%2001.jpg?raw=true)

**Avant :**
![Penguin Island - Reimagined](https://github.com/aureyoboss/PenguinIsland-Reimagined/blob/main/images/PenguinIsland%20-%20Reimagined%20(AureyoBoss)%20-%2006.jpg?raw=true)
**Après :**
![Penguin Island - Reimagined](https://github.com/aureyoboss/PenguinIsland-Reimagined/blob/main/images/PenguinIsland%20-%20Reimagined%20(AureyoBoss)%20-%2005.jpg?raw=true)

**Avant :**
![Penguin Island - Reimagined](https://github.com/aureyoboss/PenguinIsland-Reimagined/blob/main/images/PenguinIsland%20-%20Reimagined%20(AureyoBoss)%20-%2008.jpg?raw=true)
**Après :**
![Penguin Island - Reimagined](https://github.com/aureyoboss/PenguinIsland-Reimagined/blob/main/images/PenguinIsland%20-%20Reimagined%20(AureyoBoss)%20-%2007.jpg?raw=true)

---

<div align="center">

Si le projet vous plaît, pensez à une ⭐ sur GitHub !

</div>
