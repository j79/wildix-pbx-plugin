# Journal des modifications — plugin wildix-pbx

Toutes les évolutions notables du plugin sont consignées ici, la plus récente en tête.

- Une **nouvelle version** n'est publiée que si la documentation Wildix comporte des routes **ajoutées** (nouvelles routes, nouveaux services, routes de nouveau publiées).
- Les routes retirées de la documentation sont **conservées** et marquées *deprecated (non publiée)*, avec leur date de retrait, jusqu'à leur décommissionnement réel.
- Les révisions sans route ajoutée sont notées dans la section « Révisions sans publication », sans changement de version ; leurs écarts sont intégrés à la version suivante.
- Le détail complet de chaque révision figure dans le rapport des écarts du dossier [`reports/`](reports/).

## [0.3.2] — 2026-11-20 (en attente de fusion)

Révision de la référence API du 2026-11-20, comparée à celle du 2026-11-10. Rapport : [`reports/rapport-ecarts-20261120.md`](reports/rapport-ecarts-20261120.md).

### Synthèse

- 931 routes publiées dans 50 services.
- 1 route nouvelle, 21 routes modifiées, aucune route retirée.
- 22 routes publiées mais marquées `deprecated` par Wildix ; 8 routes retirées conservées au total.

### Ajouté

- **Wilma Assistant API** : `POST /v2/assistant/voice/describe`.

### Modifié

- **Wilma Voice API** :
  - `POST /v2/voice/describe` : refonte du modèle d'événements de session vocale. Apparaissent notamment `agent`, `caller`, `callSocket`, `client`, `company`, `connectionId`, `digits`, `dropped`, `audioBegin`, `audioEnd`, `atMs` et l'événement `agentTranscription` (transcription de la parole de l'agent telle que l'appelant l'entend). Les anciens événements WebSocket (`audioWebsocketEvent`, `controlWebsocketEvent`, `hangupWebsocketCommand`, etc.) sont retirés.
  - `POST /v2/voice/sessions/{sessionId}/say` : champ `voice` retiré.
  - Fin de session : champ `reason` (`hangup`, `transfer`, `timeout`, `error`, `complete`), renseigné pour les agents vocaux Wilma et absent pour les voicebots.
- **Wilma Agents API** (7 routes : liste, lecture, création, versions et brouillons d'agents) : nouveaux réglages de détection de la voix et de fin de tour de parole — `voiceDetection`, `turnEnd`, `holdMs`, `maxWaitMs`, `minConfidence`, `lowConfidence`, `silenceMs`, `silenceLevelDb`, `speechLevelDb`, `duckAfterMs`, `duckVolumeDb`, `restoreAfterMs`.
- **VoiceBots API** : `POST /v2/voicebots/describe`, champ `finalDropReason` ajouté.
- **Cache API** (11 routes) : code d'erreur `429` (limitation de débit) ajouté.

### Marqué `deprecated` par Wildix

- **Wilma Assistant API** : `GET /v2/assistant/connectors`.
- **Integrations API** : 11 routes `/v2/integrations/*`.
- **Insights API** : 7 routes (catégories de projections, programmation de résumés, agrégations).
- **Conversations API** : `POST /v2/conversations/invite`.
- **Users & ChatBots API** : `POST /v2/users/UploadPicture`.
- **WNS Email API** : `POST /api/v2/mail/admin`.

### Conservé (retiré de la documentation lors d'une révision antérieure)

- WMP Info API (3 routes), STT Service (2), TTS Service (2), URL-Preview Service (1).

## [0.3.1] — 2026-11-12

Première version publiée dans ce dépôt (catalogue de plugins initial). Référence API du 2026-11-10, comparée à celle du 2026-10-18. Rapport : [`reports/rapport-ecarts-20261110.md`](reports/rapport-ecarts-20261110.md).

### Synthèse

- 930 routes publiées dans 50 services (contre 35 auparavant).
- 224 routes nouvelles, dont 15 nouveaux services.
- 21 routes de nouveau publiées, 159 routes modifiées, 3 routes retirées de la documentation et conservées (8 au total).
- Vérification automatique : aucune route perdue, chaque route antérieure figure dans la nouvelle référence, publiée ou marquée *deprecated*.

### Ajouté

- **x-caracal API (WDA)** : nouveau service.
- **Wilma** (`api.wilma.wildix.com`) : 14 nouveaux services — Agents, Artifacts, Assistant, Audit, Chat, Copilot, Copilot Sessions, Sandbox, Secrets (Credential Broker), Skills, Tools, Traces, Voice, Workflows.
- **PBX API**, routes de nouveau publiées, dont tout le bloc de contrôle d'appel `/call-control/*` : `answer`, `attendant-transfer`, `blind-transfer`, `dtmf`, `hangup`, `hold`, `unhold`, `make-call`, `list-calls`, `list-devices`, `set-active-device`, `update-contact-info` ; ainsi que les membres dynamiques et le renvoi des groupes d'appel, les fonctions personnelles (`/api/v2/personal/features`), `PUT /PBX/settings/` et `POST /broadcasts/reload/`.
- Nouvelles routes ponctuelles : Cloud PBX API (Permissions), WMP Info API, Classound API, Insights API, Stream API.

### Modifié

- **PBX API** (55 routes) : ajout généralisé du code `403`, paramètres de pagination et de filtre retirés de l'historique d'appels (`/CallHistory/`, `/PBX/CallHistory/`, `/User/{extension}/CallHistory/`), schémas des groupes d'appel, SVI, groupes de trunks et salles de visioconférence revus, champ `kernelLevelMedia` sur les trunks SIP, champs `broadcastId`, `skills` et `skipTranscribe` sur `POST /notifications/`.
- **PBX API** : chaque route indique désormais ses droits (**Scopes**) et, lorsqu'elle accepte une Company API Key, le droit exigé (**Company API Key scope**).

## Révisions sans publication

Révisions de la documentation qui n'ont apporté aucune route nouvelle : pas de nouvelle version, écarts reportés à la version suivante.

- *(aucune pour l'instant)*
