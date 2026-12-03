# Moteur 3D DirectX 12

Petit moteur 3D en C++ fait à trois pendant ma deuxième année à GTech, entre février et mars 2025. On est partis de l'API DirectX 12, sans Unity ni Unreal, et on a fait un FPS dessus pour le tester.

Le moteur fonctionne en ECS (entités, composants, systèmes). Il gère le rendu, les lumières, les collisions, les particules et une petite interface. Dans la démo, on se balade dans une arène avec des murs placés au hasard et on tire sur des ennemis qui nous foncent dessus.

## Ce que j'ai fait

Surtout la partie rendu : l'initialisation de DirectX 12, les buffers, le pipeline et les lumières. J'ai aussi travaillé sur les transforms, la caméra, les particules et la barre de vie.

L'IA des ennemis, le tir et la scène de jeu viennent surtout de Killian.

## Lancer le projet

Il faut Windows et Visual Studio 2022 avec le C++.

Ouvrir `ide/vs/Moteur.sln`, mettre `Game` en projet de démarrage et compiler en x64.

| Touche | Action |
|---|---|
| E | Commencer |
| ZQSD | Se déplacer |
| Souris | Regarder |
| Clic gauche | Tirer |
| Espace | Sauter |

## Équipe

Eric Nunes, Killian Abboud et Ilan Konan.

`GameTimer` et `MathHelper` viennent du livre de Frank Luna sur DirectX 12. `d3dx12.h` et `DDSTextureLoader` sont de Microsoft.
