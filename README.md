<img src="logo.png" width="96" alt="">

# Mjoll

Le compagnon PC de l'AYN Thor : branche la console en USB ou en Wi-Fi, et tout se règle depuis Windows.

![L'accueil de Mjoll, avec la Thor et ses deux écrans en direct](apercu.png)

## Ce qu'il fait

- **Sauvegardes de jeux** : copie, remplace ou ajoute une sauvegarde téléchargée, jeu par jeu
- **Jeux** : envoie-les sur la console, ou passe-les de la mémoire interne à la carte SD
- **Entretien** : nettoyage, stockage, applis, températures et batterie
- **Écran** : affiche la console sur le PC et fais des captures

## Installer

1. Installe [Python](https://www.python.org/downloads/) en cochant « Add python.exe to PATH ».
2. Télécharge [`Mjoll.zip`](https://github.com/ethanfi0/Mjoll/raw/main/Mjoll.zip) et décompresse-le.
3. Ouvre `Lancer Mjoll.bat`. Pour avoir un vrai `Mjoll.exe` avec son raccourci, ouvre plutôt `Creer Mjoll.exe.bat`.

Sur la console, active le débogage USB dans les options pour les développeurs.

## Mises à jour

Mjoll regarde [`version.json`](version.json) au démarrage, télécharge la nouvelle version, vérifie son empreinte et sa signature, puis l'installe au lancement suivant. Ça se règle dans les Paramètres.

Les changements de chaque version sont dans [`NOUVEAUTES.md`](NOUVEAUTES.md).

Mjoll ne contient aucun jeu ni aucun émulateur. Il fonctionne aussi avec d'autres consoles et téléphones Android.

## Crédits

Pictogrammes des consoles : [retroarch-assets](https://github.com/libretro/retroarch-assets), licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Les jaquettes ne sont pas dans Mjoll : elles sont cherchées en ligne, sur libretro-thumbnails et l'eShop.
