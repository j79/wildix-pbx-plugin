# Journal des modifications — plugin wildix-pbx

Toutes les évolutions notables du plugin sont consignées ici, la plus récente en tête.

- Une **nouvelle version** n'est publiée que si la documentation Wildix comporte des routes **ajoutées** (nouvelles routes, nouveaux services, routes de nouveau publiées).
- Les routes retirées de la documentation sont **conservées** et marquées *deprecated (non publiée)*, avec leur date de retrait, jusqu'à leur décommissionnement réel.
- Les révisions sans route ajoutée sont notées dans la section « Révisions sans publication », sans changement de version ; leurs écarts sont intégrés à la version suivante.
- Le détail complet de chaque révision figure dans le rapport des écarts du dossier [`reports/`](reports/).

## [0.3.7] — 2027-01-01

Révision de la référence API du 2027-01-01, comparée à celle du 2026-12-25. Rapport : [`reports/rapport-ecarts-20270101.md`](reports/rapport-ecarts-20270101.md).

### Synthèse

- 982 routes publiées dans 49 services.
- 8 routes nouvelles, 21 routes de nouveau publiées, 76 routes modifiées, 1 route retirée de la documentation (conservée en *deprecated (non publiée)*).
- 24 routes publiées mais marquées `deprecated` par Wildix ; 9 routes retirées conservées au total.
- La spécification de l'**x-caracal API** demeure introuvable sur docs.wildix.com (erreur 404) : sa section est conservée telle quelle.

### Ajouté

- **PBX API** (5 routes) : consultation des fichiers du spool — `GET /spoolview/recordings/{path}`, `GET /spoolview/voicemail/{path}`, `GET /spoolview/{folder}/{path}` — et réveils, `GET /originate/AlarmClocks/` et `PUT /originate/AlarmClocks/{id}`.
- **Kite API** (3 routes) : adresse électronique de l'appelant pour le calendrier — `GET /v2/kite/calendar/caller-email` et sa vérification (`POST …/caller-email/verification`, `POST …/caller-email/verification/confirm`).
- **PBX API — de nouveau publiées** (21 routes) : les routes retirées lors de la révision du 2026-12-18 réapparaissent dans la documentation — contrôle d'appel (`/call-control/*` : décrocher, raccrocher, mise en attente, transferts, DTMF, numérotation, appareil actif, listes d'appels et d'appareils), membres dynamiques et renvoi des groupes d'appel, fonctions personnelles (`/api/v2/personal/features`), `POST /broadcasts/reload/` et `PUT /PBX/settings/`. Elles quittent le statut *deprecated (non publiée)*.

### Modifié

- **PBX API** (65 routes) : code `403` ajouté sur la quasi-totalité des routes ; champs supplémentaires sur `GET /PBX/settings/` (`allowCustomTags`, `features`, `partnerLogo`, etc.) ; `wizyWebinar` retiré de la licence ; `kernelLevelMedia` sur les trunks SIP ; `personalRecordType` sur les réglages généraux du plan de numérotation ; `broadcastId`, `extension`, `skills` et `skipTranscribe` sur `POST /notifications/` (`conferenceId` retiré) ; paramètre `transferRnaChats` sur `PUT /PBX/Colleagues/{id}/`.
- **Wilma Secrets API** (6 routes) : champ `account` sur les connexions.
- **Wilma Assistant API** (3 routes) : paramètre `connectorId` et code `409` sur l'autorisation des connecteurs.
- **Kite API** (2 routes) : champ `callerEmail` sur les événements du calendrier et les widgets.

### Marqué `deprecated` par Wildix

- 2 routes nouvellement marquées dans la **PBX API** : `POST /PBX/Applications/SimpleToken/` et `POST /PBX/Applications/s2s/`.
- 22 routes inchangées depuis la version 0.3.2 (Wilma Assistant, Integrations, Insights, Conversations, Users & ChatBots, WNS Email).

### Conservé

- Nouvellement retirée et conservée : `GET /originate/AlarmClocks/{id}/` (PBX API).
- 8 routes retirées lors de révisions antérieures, sans changement : WMP Info API (3), STT Service (2), TTS Service (2), URL-Preview Service (1).
- Section **x-caracal API** reprise de la version précédente, faute de spécification disponible.
- Section **Webhooks** reprise sans modification.

## [0.3.6] — 2026-12-25

Révision de la référence API du 2026-12-25, comparée à celle du 2026-12-18. Rapport : [`reports/rapport-ecarts-20261225.md`](reports/rapport-ecarts-20261225.md).

### Synthèse

- 954 routes publiées dans 49 services.
- 9 routes nouvelles, 103 routes modifiées, aucune route retirée de la documentation.
- 22 routes publiées mais marquées `deprecated` par Wildix ; 29 routes retirées conservées au total.
- La spécification de l'**x-caracal API** demeure introuvable sur docs.wildix.com (erreur 404) : sa section est conservée telle quelle.

### Ajouté

- **History API** (4 routes) : historique des diffusions (*broadcasts*) — `GET /v2/history/broadcasts/{broadcastDayId}`, sa transcription (`/transcription`, `/transcription/text`) — et agrégations d'appels, `POST /v2/history/calls/aggregations`.
- **Insights API** (3 routes) : analyses des diffusions — `GET /v2/insights/broadcasts/{broadcastDayId}/insights`, `GET /v2/insights/broadcasts/{broadcastDayId}/state` et `DELETE /v2/insights/broadcasts/{broadcastDayId}/assets`.
- **Stream API** : transcription en flux des diffusions, `GET /v2/stream/broadcasts/{broadcastDayId}/transcription`.
- **Wilma Audit API** : `POST /v2/audit/references/batch`.

### Modifié

- **Insights API** (62 routes) : code `401` ajouté sur l'ensemble des routes ; champs `broadcast` et `broadcastDayId` sur les conversations, agrégations, projections, listes de lecture, tableaux de bord et réglages d'analyse ; paramètre `storeIntelligence` sur les listes de tableaux de bord et de projections ; `calleeStatus` remplacé par `callStatusForCallee`, et champs `hasSpeech`, `date`, `timeZone` sur l'historique.
- **History API** (24 routes) : code `401` ajouté sur l'ensemble des routes ; `calleeStatus` remplacé par `callStatusForCallee` sur les flux d'appel, les conversations et l'historique utilisateur.
- **Stream API** (16 routes) : code `401` ajouté (et `403` sur les transcriptions et conférences) ; nouveaux événements de diffusion (`BroadcastAnalytics*`, `BroadcastEventType`) et nombreux champs sur `POST /v2/stream/events/consume` ; champs `broadcastId`, `broadcasts` et `date` sur les conversations ; `calleeStatus` remplacé par `callStatusForCallee`.
- **Wilma Traces API** : paramètres `duration` et `status` sur `GET /v2/traces/metrics`.

### Marqué `deprecated` par Wildix

- Inchangé depuis la version 0.3.2 : 22 routes (Wilma Assistant, Integrations, Insights, Conversations, Users & ChatBots, WNS Email).

### Conservé

- 29 routes retirées conservées, sans changement : PBX API (21), WMP Info API (3), STT Service (2), TTS Service (2), URL-Preview Service (1).
- Section **x-caracal API** reprise de la version précédente, faute de spécification disponible.
- Section **Webhooks** reprise sans modification.

## [0.3.5] — 2026-12-18

Révision de la référence API du 2026-12-18, comparée à celle du 2026-12-11. Rapport : [`reports/rapport-ecarts-20261218.md`](reports/rapport-ecarts-20261218.md).

### Synthèse

- 945 routes publiées dans 49 services.
- 11 routes nouvelles, 78 routes modifiées, 21 routes retirées de la documentation (toutes conservées en *deprecated (non publiée)*).
- 22 routes publiées mais marquées `deprecated` par Wildix ; 29 routes retirées conservées au total.
- La spécification de l'**x-caracal API** demeure introuvable sur docs.wildix.com (erreur 404) : sa section est conservée telle quelle.

### Ajouté

- **Classound API** (5 routes) : médias (`POST /v1/a2s/media`, `POST /v1/s2s/media`, `GET /v1/s2s/media/{mediaId}`) et Instagram (`GET /v1/s2s/instagram/accounts`, `POST /v1/s2s/instagram/send`).
- **Cloud PBX Server API** (3 routes) : `GET /api/v1/Contacts/`, `GET /api/v1/Phonebooks/` et `GET /api/v1/pbx/zohocrm/`.
- **Cloud PBX API (Permissions)** : `POST /v1/permissions/use_campaigns/check`.
- **History API** : archivage d'appels, `POST /v2/history/user/calls/archive`.
- **Wilma Agents API** : `GET /v2/agents/agents/{agentId}/references`.

### Modifié

- **PBX API** (37 routes) : retrait quasi général du code `403` introduit en 0.3.3 ; champs retirés sur `GET /PBX/settings/` (`features`, `database`, `partnerLogo`, `user`, etc.), sur les trunks SIP (`kernelLevelMedia`) et sur les réglages généraux du plan de numérotation (`personalRecordType`) ; `POST /notifications/` gagne `conferenceId` et perd `broadcastId`, `extension`, `skills` et `skipTranscribe` ; paramètre `transferRnaChats` retiré de `PUT /PBX/Colleagues/{id}/` ; champ `wizyWebinar` sur la licence.
- **Insights API** (10 routes) : code `503` sur les tableaux de bord (et `404` sur la modification de leurs accès) ; champ `calleeStatus` sur l'historique et les conversations.
- **Wilma Tools API** (8 routes) : brouillons d'outils (`hasUnpublishedChanges`, `draft`, `revision`), filtre `id` sur `GET /v2/tools`, code `409` sur l'exécution.
- **History API** (7 routes) : champ `calleeStatus` sur les flux d'appel et les conversations, champ `archived` sur l'historique utilisateur, paramètre `user` sur les routes `/v2/history/services/conversations*`.
- **Stream API** (5 routes) : événements Instagram (`instagramInbound`, `instagramStatus`), champ `source` sur la présence, agents des services (`agents`, `includeAgents`, `userExtension`, `userLicense`).
- **WNS Email API** (4 routes) : code `409` ; `POST /api/v2/mail/template` gagne pièces jointes, images en ligne, clé d'idempotence, langue et lien de désinscription.
- **Cloud PBX Server API** (2 routes) : champ `source` sur la présence.
- **Wilma Chat API** (2 routes) : `useDrafts` sur les simulations, `context` sur leurs messages.
- **Wilma Assistant API** : `useDrafts` sur `POST /v2/assistant/sessions`.
- **Wilma Agents API** : code `503` sur la création de versions.
- **Classound API** : champ `media` sur `POST /v1/a2s/whatsapp/template`.

### Retiré de la documentation (conservé en *deprecated*)

- **PBX API** (21 routes) : l'ensemble du contrôle d'appel `/call-control/*` (appel, réponse, raccrochage, mise en attente, transferts, DTMF, liste des appels et des postes, poste actif, informations de contact), les fonctions personnelles `/api/v2/personal/features` (désormais documentées dans la Cloud PBX Server API depuis 0.3.4), les membres dynamiques et le renvoi des groupes d'appel, `POST /broadcasts/reload/` et `PUT /PBX/settings/`.

### Marqué `deprecated` par Wildix

- Inchangé depuis la version 0.3.2 : 22 routes (Wilma Assistant, Integrations, Insights, Conversations, Users & ChatBots, WNS Email).

### Conservé

- 29 routes retirées conservées : les 21 routes PBX API de cette révision et 8 routes retirées antérieurement — WMP Info API (3), STT Service (2), TTS Service (2), URL-Preview Service (1).
- Section **x-caracal API** reprise de la version précédente, faute de spécification disponible.
- Section **Webhooks** reprise sans modification.

## [0.3.4] — 2026-12-11

Révision de la référence API du 2026-12-11, comparée à celle du 2026-12-02. Rapport : [`reports/rapport-ecarts-20261211.md`](reports/rapport-ecarts-20261211.md).

Cette version intègre les écarts de la révision sans publication du 2026-12-04 (WDA History, WDA Insights, WDA Stream, x-bees Conversations).

### Synthèse

- 955 routes publiées dans 49 services.
- 28 routes nouvelles, 44 routes modifiées, aucune route retirée.
- 22 routes publiées mais marquées `deprecated` par Wildix ; 8 routes retirées conservées au total.
- La spécification de l'**x-caracal API** demeure introuvable sur docs.wildix.com (erreur 404) : sa section est conservée telle quelle.

### Ajouté

- **Cloud PBX Server API** (16 routes) : messagerie vocale (`GET`, `PUT`, `DELETE` sur `/api/v1/VoiceMail/` et `/api/v1/user/{extension}/voicemail/`), présence (`PUT /api/v1/Personal/Presence/`, `PUT /api/v1/user/{extension}/presence/`), réglages (`GET /api/v1/pbx/settings`, `GET`/`PUT /api/v1/personal/settings`), fonctions personnelles (`GET`/`POST /api/v2/personal/features`), ainsi que `GET /api/v1/Colleagues/`, `GET /api/v1/PBX/candidates` et `GET /api/v1/PBX/ping`.
- **History API** (5 routes) : statistiques par agent sous `POST /v2/history/services/users/…` (`aggregations`, `events`, `pauses`, `rings`, `sessions`).
- **Insights API** (3 routes) : objectifs de service — `GET /v2/insights/service-targets`, `PUT …/service-targets/defaults` et `PUT …/service-targets/queues/{serviceId}`.
- **Classound API** : `GET /v1/a2s/whatsapp/numbers` et `GET /v1/s2s/whatsapp/senders`.
- **Wilma Tools API** : migration des outils hérités, `POST /v2/tools/legacy-migrations/preview` et `…/apply`.

### Modifié

- **History API** (7 routes) : champ `consultationOf` sur les flux d'appel et les conversations ; agrégations de files d'attente refondues (taux de réponse et d'abandon, médianes et 90ᵉ centiles d'attente, etc. ; `rates`, `held` et `abandonedOnHold` retirés) ; codes `422` et `503` sur les routes `/v2/history/services/conversations*`.
- **Stream API** (7 routes) : champ `consultationOf` ; sur les événements, sonneries d'agents (`agentRings`, `ringStartTime`, `ringEndTime`, `ringEndCause`, `refused`) et champs `campaignId`, `clientMessageId`, `supplierCode`.
- **Wilma Agents API** (7 routes) : champ `greetingInstructions`.
- **Knowledge Base API** (6 routes) : sources de données SharePoint (`sharepoint`, `drives`, `siteId`, `driveId`) et `excludedSensitivityLabels`.
- **Classound API** (4 routes) : modèles WhatsApp enrichis (`body`, `header`, `parameters`, `statusReason`) ; `POST /v1/s2s/whatsapp/templates` accepte `campaignId`, `clientMessageId`, `duplicate` et renvoie aussi `409` et `429` ; adresse et client final sur `POST /v1/numbers/ordering/order`.
- **Wilma Secrets API (Credential Broker)** (4 routes) : code `503` sur la confirmation et l'obtention de jetons.
- **Wilma Skills API** (4 routes) : champ `startInstructions`.
- **Insights API** (2 routes) : champ `consultationOf`.
- **Wilma Tools API** (2 routes) : code `503` sur l'exécution d'outils et de connecteurs.
- **Kite API** : `GET /v2/kite/whatsapp/templates/{serviceNumber}`, champs `body`, `header`, `parameters` et `statusReason`.

### Marqué `deprecated` par Wildix

- Inchangé depuis la version 0.3.2 : 22 routes (Wilma Assistant, Integrations, Insights, Conversations, Users & ChatBots, WNS Email).

### Conservé

- 8 routes retirées lors de révisions antérieures, toujours conservées : WMP Info API (3), STT Service (2), TTS Service (2), URL-Preview Service (1).
- Section **x-caracal API** reprise de la version précédente, faute de spécification disponible.
- Section **Webhooks** reprise sans modification.

## [0.3.3] — 2026-12-02

Révision de la référence API du 2026-12-02, comparée à celle du 2026-11-20. Rapport : [`reports/rapport-ecarts-20261202.md`](reports/rapport-ecarts-20261202.md).

### Synthèse

- 927 routes publiées dans 49 services.
- 10 routes nouvelles, 58 routes modifiées, aucune route retirée.
- 22 routes publiées mais marquées `deprecated` par Wildix ; 8 routes retirées conservées au total.
- La spécification de l'**x-caracal API** est momentanément introuvable sur docs.wildix.com (erreur 404) : sa section (14 routes) est conservée telle quelle et n'entre pas dans le décompte des routes publiées.

### Ajouté

- **Cloud PBX API (Permissions)** : `POST /v1/permissions/ai_data_boost/check` et `POST /v1/permissions/use_x_caracal/check`.
- **Cloud PBX Server API** : `GET /api/v1/pbx/aclgroups/`.
- **Users & ChatBots API** : `POST /v2/users/reset-chat-history`.
- **Calendar API** : `GET /calendar/event`.
- **SSL Service** : `GET /api/v2/ssh-key`.
- **History API** : `POST /v2/history/services/conversations`, `…/conversations/aggregations` et `…/conversations/get`.
- **Wilma Assistant API** : `POST /v2/assistant/dictation/describe`.

### Modifié

- **Cloud PBX Server API** (3 routes) : champ `earlyMedia` sur `POST /api/v1/originate/` ; structure revue pour `GET /api/v1/PBX/Colleagues` et `GET /api/v1/personal/info/`.
- **Conversations API** (4 routes) : les messages système (`…/system-messages`) peuvent porter un événement d'agenda (`calendarEvent`, `attendees`, `start`, `end`, `status`, etc.) ; structure revue pour l'envoi et la modification de messages et pour `POST /v2/conversations/kite`.
- **Kite API** (9 routes) : réglage `minimumBookingGapMinutes` sur les widgets ; champ `status` sur les événements d'agenda, avec nouveaux codes `406` et `409`.
- **Users & ChatBots API** : `POST /v2/users/query-colleagues`, tri `sortBy`.
- **Auth Service** (5 routes) : code `400` ajouté ; `POST /api/v2/openid/pbx/` accepte `skipPbxUserCheck` et renvoie désormais aussi `403`, `404` et `500`.
- **CDS Console API** : `GET /v1/usage`, paramètre `company`.
- **Calendar API** (5 routes) : `POST /calendar/schedule` enrichi (`channelId`, `kiteId`, `dialInNumbers`, `roomPin`, `locale`, `lang`, etc.) ; `locale` sur `POST /calendar/reschedule` ; structure revue pour la lecture des événements et créneaux et l'annulation.
- **Cache API** : `POST /v1/cache/weight`, champs `entityType`, `integrationId` et `target`.
- **Classound API** (2 routes) : code `500` sur l'envoi de SMS ; champ `extension` sur les modèles WhatsApp.
- **Insights API** (10 routes) : paramètre ou champ `target` sur les tableaux de bord ; code `404` retiré de trois routes déjà marquées `deprecated`.
- **Stream API** (7 routes) : champ `eventTrigger` sur les annotations, conférences et transcriptions ; indicateurs de mise en attente (`holdCount`, `holdTime`, `maxHoldTime`, `endedOnHold`) sur les événements.
- **Wilma Assistant API** (4 routes) : code `403` sur les connecteurs.
- **Wilma Skills API** (4 routes) : champs `announcementInstructions` et `ringTimeoutSeconds`.
- **Wilma Voice API** (2 routes) : `POST /v2/voice/describe` décrit les appels sortants (`originate`, `originateAccept`, `originateCancel`, `originateDecline`, `originated`), l'annonce (`announce`) et `ringTimeoutSeconds` ; code `503` sur `GET /v2/voice/voices`.

### Marqué `deprecated` par Wildix

- Inchangé depuis la version 0.3.2 : 22 routes (Wilma Assistant, Integrations, Insights, Conversations, Users & ChatBots, WNS Email).

### Conservé

- 8 routes retirées lors de révisions antérieures, toujours conservées : WMP Info API (3), STT Service (2), TTS Service (2), URL-Preview Service (1).
- Section **x-caracal API** reprise de la version 0.3.2, faute de spécification disponible.
- Section **Webhooks** reprise sans modification.

## [0.3.2] — 2026-11-20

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

- **2026-12-04** : aucune route nouvelle ; 0 route retirée, 12 routes modifiées — WDA History, WDA Insights, WDA Stream et x-bees Conversations (spécifications révisées) ; spécification x-caracal toujours introuvable (404) ; écarts reportés à la prochaine version.
