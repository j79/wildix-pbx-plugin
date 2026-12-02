# wildix-tools — catalogue de plugins Claude

Dépôt public contenant le plugin **wildix-pbx** : interroger et administrer n'importe quel PBX Wildix et les services cloud Wildix via leurs API REST, avec une référence API embarquée (mise à jour à partir de docs.wildix.com).

## Installation

1. Reliez votre compte GitHub à Claude (Customize › Connectors › GitHub).
2. Dans Claude, ajoutez ce dépôt comme source de plugins : `j79/wildix-pbx-plugin`.
3. Installez le plugin **wildix-pbx**.

Dans Claude Code : `/plugin marketplace add j79/wildix-pbx-plugin`, puis `/plugin install wildix-pbx@wildix-tools`.

Les nouvelles versions publiées ici vous parviennent ensuite automatiquement.

## Mises à jour

Une tâche planifiée vérifie chaque vendredi la documentation des API Wildix. Une nouvelle version n'est proposée que si des routes ont été **ajoutées** ; les routes retirées de la documentation sont conservées et marquées *deprecated*. Chaque proposition arrive sous forme de demande de fusion (pull request), avec son rapport des écarts dans `reports/` et son entrée dans le journal des modifications, et n'est publiée qu'après validation par le propriétaire. Les semaines sans route nouvelle sont simplement consignées dans le journal, sans nouvelle version.

Historique des versions : [CHANGELOG.md](CHANGELOG.md).

Détails du plugin : [plugins/wildix-pbx/README.md](plugins/wildix-pbx/README.md).
