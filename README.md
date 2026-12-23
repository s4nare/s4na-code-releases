<p align="center"><img src="icon.png" width="64" alt=""></p>

<h1 align="center">S4NA Code</h1>

<p align="center">Un éditeur Windows pour le développement web et FiveM, avec aperçu 3D de GTA V et sessions collaboratives.<br>Claude Code, Codex et Antigravity intégrés.</p>

<p align="center"><strong><a href="https://github.com/s4nare/s4na-code-releases/releases/latest">Télécharger pour Windows</a></strong> · <a href="#installation">Installation</a> · <a href="https://github.com/s4nare/s4na-code-releases/releases">Toutes les versions</a></p>

![S4NA Code en thème Mica sur un fond d’écran Windows](docs/images/mica.png)

<p align="center"><sub>Thème Mica · Flou du bureau simulé · Réglable dans Paramètres → Apparence → Assombrissement Mica</sub></p>

<details>
<summary>Voir aussi le thème sombre</summary>

![Éditeur, terminal et assistant sur le projet Atlas](docs/images/editeur.png)

</details>

## Travailler avec l’IA

<table>
<tr><td width="46%"><img src="docs/images/contexte.png" alt="Recherche de fichiers avec @weather"></td><td><strong>Choisissez le contexte</strong><br><br>Tapez <code>@</code> pour chercher un fichier ou glissez un dossier dans le chat. Utilisez <code>/</code> pour trouver une commande et régler le modèle ou l’effort de réflexion.</td></tr>
</table>

**Revoyez les changements dans l’éditeur.** Cliquez sur **Revoir** puis gardez ou annulez les modifications par bloc, par fichier ou pour toute la conversation.

<p align="center"><img src="docs/images/review-preview.png" width="740" alt="Revue des ajouts et suppressions dans Monaco"></p>

> Les assistants écrivent directement sur disque. Les points de restauration durent le temps de la session et peuvent inclure vos éditions simultanées. Vérifiez le diff avant d’annuler.

## Fonctionnalités

| Outil | Fonctions principales |
| --- | --- |
| Éditeur Monaco | Écran partagé, recherche globale, formatage et suggestions de renommage |
| Espace de travail | Projets multi-dossiers, profils, raccourcis VS Code, restauration des onglets et des fichiers non enregistrés |
| Personnalisation | Thèmes, Mica, icônes, extensions et statut Discord Rich Presence |
| Git | Indexation, historique, comparaison et synchronisation des branches |
| Développement | Terminaux multiples, débogueur Node.js, aperçu web et gestion des ports |
| GTA V · 3D | Visualisez les modèles `.ydr`, `.ydd`, `.yft`, les collisions `.ybn` et les animations `.ycd`. Remplacez les textures `.ytd` ou exportez-les en PNG. |
| FiveM · Lua | Recherchez les natives et consultez les exemples **ESX, QBCore, Qbox et Overextended**. Lancez FXServer et redémarrez vos ressources depuis l’éditeur. |
| Sessions en direct | Partagez un projet ou rejoignez une session par code d’invitation pour travailler à plusieurs. |
| SFTP intégré | Parcourez le serveur, modifiez les fichiers à distance et transférez-les par glisser-déposer. |
| MySQL et MariaDB | Explorez les tables, modifiez les données, importez et exportez du SQL. Importez aussi vos connexions HeidiSQL. |

<table>
<tr><td width="37%" valign="middle"><img src="docs/images/git.png" alt="Modifications et graphe Git"></td><td valign="middle"><img src="docs/images/parametres.png" alt="Réglages de l’éditeur"></td></tr>
</table>

**Antigravity** apparaît dans les paramètres quand l’application détecte un compte connecté. Vous pouvez masquer son logo et choisir entre une nouvelle conversation et la reprise de la dernière session.

<sub>Projet Atlas · Captures de démonstration avec comptes, conversations, consommation et historique Git simulés.</sub>

<details>
<summary>Autres outils de développement</summary>

- **Code** — Multi-curseurs, snippets, Emmet, IntelliSense, Error Lens, Prettier et StyLua.
- **Navigation** — Palette de commandes, symboles, fil d’Ariane, plan du fichier et recherche par expression régulière.
- **Git** — Branches, graphe des commits, historique, auteur de chaque ligne, intégration GitHub, génération de messages de commit et revue des changements avec Claude.
- **Affichage** — Mode Zen, aperçu Markdown, visionneuse d’images et réouverture des onglets fermés.
- **Ressources GTA V** — Inspection des fichiers `.ymap`, `.ytyp`, `.gfx` et `.ymt`, avec export XML.
- **Exécution** — PowerShell, CMD, Git Bash, tâches npm, TypeScript et CMake, console de débogage et gestion des processus.
- **Web et FiveM** — Aperçu web, outils de développement, console FXServer, RCON et redémarrage des ressources à l’enregistrement.
- **Assistants** — Dictée, historique par projet, file de messages, plugins Claude, réglage de l’effort, autorisations et suivi des quotas selon le CLI.
- **Maintenance** — Vérification des mises à jour, suivi de la mémoire, contrôle des manifestes FiveM et désobfuscation JavaScript avec WebCrack.

</details>

<details>
<summary>Les 59 réglages de l’éditeur par catégorie</summary>

Certains réglages dépendent du thème ou des assistants connectés.

| Catégorie | Réglages |
| --- | --- |
| Apparence | Thème de couleurs · Assombrissement Mica · Taille de l'interface · Police du code · Taille du texte dans l'éditeur · Icônes des fichiers · Ligatures |
| Éditeur | Taille des indentations · Numéros de ligne · Minimap · Retour automatique à la ligne · Couleurs des parenthèses · Guides d'indentation · Afficher les espaces · Fermeture automatique · Révéler le fichier actif dans l'Explorateur · Onglets d'aperçu · Statut Discord (Rich Presence) · ID d'application Discord · Dossiers compacts · Regroupement de fichiers · Erreurs dans la ligne (Error Lens) · Défilement collant (sticky scroll) · Suggestions pendant la frappe |
| Fichiers | Sauvegarde automatique · Délai de sauvegarde automatique · Formater à l'enregistrement · Supprimer les espaces en fin de ligne · Ligne vide à la fin du fichier |
| Terminal | Terminal par défaut · Taille du texte dans les terminaux |
| Git | Auteur de la ligne (blame) |
| SFTP | Vitesse max d'envoi · Vitesse max de téléchargement · Fichiers transférés en même temps · Flux par gros fichier · Fichiers et dossiers ignorés · Envoyer à l'enregistrement · Afficher le fichier après téléchargement · Fermer la fenêtre de transfert à la fin |
| FiveM | Chemin de FXServer.exe · Redémarrer la ressource à l'enregistrement · Mot de passe RCON · Adresse RCON · Port RCON |
| Performances | Fichiers JS/TS analysés en arrière-plan · Dépôt GitHub des mises à jour |
| Web / React | Ouvrir l'aperçu automatiquement · Redémarrer le serveur de dev à l'enregistrement |
| Assistants IA | Dictée en un clic · Panneau IA ouvert |
| Claude | Code Mode expérimental · Suggestions IA pendant la frappe · Modèle Claude des suggestions IA · Au lancement de Claude |
| Codex | Logo dans la barre du haut · Au lancement de Codex |
| Antigravity | Logo dans la barre du haut · Au lancement d’Antigravity |

</details>

## Installation

Sur Windows 10 ou 11 avec WebView2, [téléchargez la dernière version](https://github.com/s4nare/s4na-code-releases/releases/latest). Choisissez **Setup** pour installer S4NA Code ou **Portable** pour le lancer directement. Pour le chat, installez le CLI de votre choix et connectez-vous à votre compte.

<details>
<summary>Raccourcis et limites des points de restauration</summary>

| Action | Raccourci |
| --- | --- |
| Palette de commandes | `Ctrl+Shift+P` |
| Aller au fichier | `Ctrl+P` |
| Accepter le renommage suivant | `Alt+Entrée` |
| Garder ou annuler un bloc | `Ctrl+Entrée` / `Ctrl+Shift+Entrée` |

Les points de restauration couvrent les fichiers texte UTF-8 jusqu’à 512 Kio par fichier, pour un maximum de 32 Mio et 20 000 fichiers. Les éléments masqués, les fichiers ignorés et certains dossiers de compilation sont exclus.

</details>
