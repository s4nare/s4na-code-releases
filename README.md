<p align="center"><img src="icon.png" width="64" alt=""></p>

<h1 align="center">S4NA Code</h1>

<p align="center">Un éditeur Windows natif, écrit en Rust, pour le développement web et FiveM.<br>Claude Code, Codex et Antigravity intégrés.</p>

<p align="center"><strong><a href="https://github.com/s4nare/s4na-code-releases/releases/latest">Télécharger pour Windows</a></strong> · <a href="#installation">Installation</a> · <a href="#ce-qui-change-depuis-la-02">Ce qui change</a> · <a href="https://github.com/s4nare/s4na-code-releases/releases">Toutes les versions</a></p>

![Explorateur, éditeur, terminal et assistant](docs/images/accueil.png)

## Version 0.3 : entièrement réécrite

S4NA Code n’est plus une page web dans une fenêtre : l’interface est native (GPUI), sans WebView2. Au repos, elle prend environ 100 Mo de mémoire et moins de 1 % d’un cœur.

## IA

- **Claude Code** : réponses en direct, outils regroupés, autorisations, questions, interfaces de plugins, sous-agents avec avatar, tes skills et serveurs MCP.
- **Plusieurs conversations en parallèle**, avec la liste de celles qui tournent sur le PC.
- **Messages en attente** modifiables et réordonnables, envoyés à la fin de la tâche.
- **Pièces jointes** : images, vidéos, PDF et fichiers.
- **Usage** : limites 5 h et 7 jours, contexte utilisé, sans consommer de tokens.
- **Codex** et **Antigravity** dans le même panneau.
- **Dictée locale** en direct : le son reste sur le PC.

## Éditeur

![Fichier Lua avec auteur de la ligne et diagnostics](docs/images/editeur.png)

Multi-curseur, en-tête collant, minimap, erreurs dans la ligne, deux volets, espaces de travail à plusieurs dossiers, reprise des onglets et historique local. Serveurs de langage installables en un clic, dont **CfxLua** pour FiveM.

<table>
<tr><td width="50%"><img src="docs/images/extensions.png" alt="Extensions et langages"></td><td width="50%"><img src="docs/images/parametres.png" alt="Paramètres"></td></tr>
</table>

## Git

![Diff côte à côte, modifications et graphe](docs/images/git.png)

Diff côte à côte avec annuler, indexer ou désindexer un seul bloc, graphe avec auteurs et co-auteurs, plusieurs dépôts, branches, remises, clonage et publication sur GitHub.

## Bases de données

![Grille d’une table SQLite et journal SQL](docs/images/base.png)

MySQL, MariaDB, PostgreSQL et SQLite : grille éditable, structure, index, clés étrangères, export, recherche sur le serveur, tunnel SSH et SSL.

## FiveM

![Natives GTA 5](docs/images/natives.png)

Natives GTA 5 et GTA 6, exemples ESX, QB et ox, nettoyage de Lua décompilé (LuaCrack) et désobfuscation JavaScript (WebCrack).

## Et aussi

Terminaux divisés (PowerShell, CMD, Git Bash), SFTP, partage de projet en direct sur le réseau local, statut Discord, mise à jour intégrée.

## Ce qui change depuis la 0.2

Au premier lancement, les réglages, projets récents, connexions et mots de passe de la 0.2 sont repris.

Pas encore repris dans la 0.3 : visionneuse 3D GTA V, débogueur Node.js, aperçu web et ports, console FXServer et RCON, thèmes et extensions VS Code, Emmet et Prettier, revue des changements de l’IA bloc par bloc, import HeidiSQL, raccourcis personnalisés. L’ancienne version reste disponible : [0.2.39](https://github.com/s4nare/s4na-code-releases/releases/tag/v0.2.39).

Les sessions en direct ne sont pas compatibles entre la 0.2 et la 0.3.

## Installation

Windows 10 ou 11, 64 bits. **Setup** installe S4NA Code, **Portable** le lance directement. L’exécutable n’est pas signé : SmartScreen peut demander une confirmation.

- Chat : installe le CLI de ton choix et connecte-toi à ton compte.
- Dictée : processeur AVX2 et un téléchargement unique d’environ 560 Mo.

| Action | Raccourci |
| --- | --- |
| Palette de commandes | `Ctrl+Shift+P` |
| Aller au fichier | `Ctrl+P` |
| Ajouter l’occurrence suivante | `Ctrl+D` |
| Raccourcis clavier | `Ctrl+K Ctrl+S` |

<sub>Captures faites sur un projet de démonstration.</sub>
