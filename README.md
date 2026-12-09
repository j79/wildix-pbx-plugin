# wildix-tools — catalogue de plugins Claude

Dépôt public contenant le plugin **wildix-pbx** : interroger et administrer n'importe quel PBX Wildix et les services cloud Wildix via leurs API REST, avec une référence API embarquée (mise à jour à partir de docs.wildix.com).

## Installation

### Option simple : télécharger le fichier

1. Ouvrez la dernière release : [Releases › Latest](https://github.com/j79/wildix-pbx-plugin/releases/latest).
2. Dans la rubrique *Assets*, téléchargez **wildix-pbx-X.Y.Z.zip**.
3. Dans Claude : Customize › Plugins, puis importez le fichier téléchargé.

Avec cette option, les nouvelles versions ne sont pas reçues automatiquement : il faut télécharger et importer à nouveau le fichier de la dernière release.

### Option reliée au dépôt GitHub

1. Reliez votre compte GitHub à Claude (Customize › Connectors › GitHub).
2. Dans Claude, ajoutez ce dépôt comme source de plugins : `j79/wildix-pbx-plugin`.
3. Installez le plugin **wildix-pbx**.

Dans Claude Code : `/plugin marketplace add j79/wildix-pbx-plugin`, puis `/plugin install wildix-pbx@wildix-tools`.

#### Recevoir les nouvelles versions

Les nouvelles versions publiées ici ne sont **pas** installées d'elles-mêmes : la mise à jour automatique des sources de plugins tierces est désactivée par défaut, et elle n'est pas fiable dans Claude Desktop (macOS comme Windows). Pour récupérer la dernière version :

1. mettez à jour la source de plugins : `claude plugin marketplace update wildix-tools` ;
2. mettez à jour le plugin : `claude plugin update wildix-pbx@wildix-tools` ;
3. redémarrez Claude pour que la nouvelle version soit prise en compte.

Les nouvelles versions paraissent en général le vendredi. Le plus simple est de demander à Claude de créer une **tâche planifiée** le lundi matin qui exécute ces deux commandes ; il ne reste alors qu'à redémarrer Claude.

## Mises à jour

Une tâche planifiée vérifie chaque vendredi la documentation des API Wildix. Une nouvelle version n'est proposée que si des routes ont été **ajoutées** ; les routes retirées de la documentation sont conservées et marquées *deprecated*. Chaque proposition arrive sous forme de demande de fusion (pull request), avec son rapport des écarts dans `reports/` et son entrée dans le journal des modifications, et n'est publiée qu'après validation par le propriétaire. Les semaines sans route nouvelle sont simplement consignées dans le journal, sans nouvelle version.

Historique des versions : [CHANGELOG.md](CHANGELOG.md).

Détails du plugin : [plugins/wildix-pbx/README.md](plugins/wildix-pbx/README.md).
