# Rapport des écarts — référentiel API Wildix

Révision du 2026-12-25, comparée à la révision du 2026-12-18.

## Synthèse

- **954 routes publiées** dans 49 services.
- **9 routes nouvelles**.
- **0 routes de nouveau publiées**.
- **0 routes retirées** de la documentation depuis la révision précédente ; **29 routes deprecated conservées** au total, avec leur description d'origine et leur date de retrait.
- **103 routes existantes modifiées** dans leur structure.
- **22 routes publiées mais marquées `deprecated`** par Wildix.

## Détail par service

### PBX API

- **Retirées lors d'une révision antérieure (toujours conservées)** : `DELETE /api/v2/call-groups/{id}/members/dynamic/{member}`, `GET /api/v2/personal/features`, `GET /api/v2/personal/features/`, `GET /call-control/list-calls/`, `GET /call-control/list-devices/`, `POST /api/v2/call-groups/{id}/forward/`, `POST /api/v2/call-groups/{id}/members/dynamic/`, `POST /api/v2/personal/features`, `POST /api/v2/personal/features/`, `POST /broadcasts/reload/`, `POST /call-control/answer/`, `POST /call-control/attendant-transfer/`, `POST /call-control/blind-transfer/`, `POST /call-control/dtmf/`, `POST /call-control/hangup/`, `POST /call-control/hold/`, `POST /call-control/make-call/`, `POST /call-control/unhold/`, `POST /call-control/update-contact-info/`, `PUT /PBX/settings/`, `PUT /call-control/set-active-device/`

### Conversations API

- **Marquées `deprecated` par Wildix** : `POST /v2/conversations/invite`

### Users & ChatBots API

- **Marquées `deprecated` par Wildix** : `POST /v2/users/UploadPicture`

### Integrations API

- **Marquées `deprecated` par Wildix** : `DELETE /v2/integrations/companies/{companyId}/integrations/{integrationId}`, `GET /v2/integrations/by-companys-and-services`, `GET /v2/integrations/by-id/{integrationId}`, `GET /v2/integrations/companies`, `GET /v2/integrations/companies/{companyId}`, `GET /v2/integrations/services`, `GET /v2/integrations/services/{service}`, `PATCH /v2/integrations/companies/{companyId}/integrations/{integrationId}`, `POST /v2/integrations/bulk/delete`, `PUT /v2/integrations/bulk/put`, `PUT /v2/integrations/companies/{companyId}`

### WNS Email API

- **Marquées `deprecated` par Wildix** : `POST /api/v2/mail/admin`

### WMP Info API

- **Retirées lors d'une révision antérieure (toujours conservées)** : `GET /v1/companies/{companyId}`, `GET /v1/pbxs/{nameOrSerial}`, `POST /v1/pbx-key/check`

### STT Service

- **Retirées lors d'une révision antérieure (toujours conservées)** : `POST /api/v1/Common`, `POST /api/v1/Voicemail`

### TTS Service

- **Retirées lors d'une révision antérieure (toujours conservées)** : `GET /api/v2/Settings`, `POST /api/v2/Audio`

### URL-Preview Service

- **Retirées lors d'une révision antérieure (toujours conservées)** : `POST /api/v2/Url/`

### History API

- **Nouvelles routes** : `GET /v2/history/broadcasts/{broadcastDayId}`, `GET /v2/history/broadcasts/{broadcastDayId}/transcription`, `GET /v2/history/broadcasts/{broadcastDayId}/transcription/text`, `POST /v2/history/calls/aggregations`
- **Routes modifiées (24)** :
  - `GET /v2/history/calls/{callId}/flows/{flowIndex}` — champ(s) ajouté(s) : `callStatusForCallee` ; champ(s) retiré(s) : `calleeStatus` ; codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/history/calls/{callId}/flows/{flowIndex}/annotations` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/history/calls/{callId}/flows/{flowIndex}/transcription` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/history/calls/{callId}/flows/{flowIndex}/transcription/text` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/history/chats/{chatId}` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/history/chats/{chatId}/annotations` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/history/chats/{chatId}/transcription` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/history/chats/{chatId}/transcription/text` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/history/conferences/{conferenceId}` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/history/conferences/{conferenceId}/annotations` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/history/conferences/{conferenceId}/transcription` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/history/conferences/{conferenceId}/transcription/text` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `POST /v2/history/conversations` — champ(s) ajouté(s) : `callStatusForCallee` ; champ(s) retiré(s) : `calleeStatus` ; codes d'erreur : `400` → `400`, `401`
  - `POST /v2/history/services/conversations` — codes d'erreur : `400`, `403`, `422`, `503` → `400`, `401`, `403`, `422`, `503`
  - `POST /v2/history/services/conversations/aggregations` — codes d'erreur : `400`, `403`, `422`, `503` → `400`, `401`, `403`, `422`, `503`
  - `POST /v2/history/services/conversations/get` — codes d'erreur : `400`, `403`, `404`, `422`, `503` → `400`, `401`, `403`, `404`, `422`, `503`
  - `POST /v2/history/services/users/aggregations` — codes d'erreur : `400`, `403`, `422`, `503` → `400`, `401`, `403`, `422`, `503`
  - `POST /v2/history/services/users/events` — codes d'erreur : `400`, `403`, `422`, `503` → `400`, `401`, `403`, `422`, `503`
  - `POST /v2/history/services/users/pauses` — codes d'erreur : `400`, `403`, `422`, `503` → `400`, `401`, `403`, `422`, `503`
  - `POST /v2/history/services/users/rings` — codes d'erreur : `400`, `403`, `422`, `503` → `400`, `401`, `403`, `422`, `503`
  - `POST /v2/history/services/users/sessions` — codes d'erreur : `400`, `403`, `422`, `503` → `400`, `401`, `403`, `422`, `503`
  - `POST /v2/history/user/calls` — champ(s) ajouté(s) : `callStatusForCallee` ; champ(s) retiré(s) : `calleeStatus` ; codes d'erreur : `400` → `400`, `401`
  - `POST /v2/history/user/calls/archive` — codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `PUT /v2/history/calls/{callId}/flows/{flowIndex}` — champ(s) ajouté(s) : `callStatusForCallee` ; champ(s) retiré(s) : `calleeStatus` ; codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`

### Insights API

- **Nouvelles routes** : `DELETE /v2/insights/broadcasts/{broadcastDayId}/assets`, `GET /v2/insights/broadcasts/{broadcastDayId}/insights`, `GET /v2/insights/broadcasts/{broadcastDayId}/state`
- **Marquées `deprecated` par Wildix** : `DELETE /v2/insights/projections-categories/{id}`, `POST /v2/insights/calls/{callId}/flows/{flowIndex}/schedule_summary_generation`, `POST /v2/insights/conferences/{conferenceId}/schedule_summary_generation`, `POST /v2/insights/conversations/insights`, `POST /v2/insights/conversations/insights/aggregations`, `POST /v2/insights/projections-categories`, `PUT /v2/insights/projections-categories/{id}`
- **Routes modifiées (62)** :
  - `DELETE /v2/insights/calls/{callId}/assets` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `DELETE /v2/insights/conferences/{conferenceId}/assets` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `DELETE /v2/insights/dashboards/{id}` — codes d'erreur : `400`, `403`, `503` → `400`, `401`, `403`, `503`
  - `DELETE /v2/insights/filters/{id}` — codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `DELETE /v2/insights/playlists/{id}` — codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `DELETE /v2/insights/projections-categories/{id}` — codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `DELETE /v2/insights/projections/{id}` — codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `GET /v2/insights/analysis/settings` — champ(s) ajouté(s) : `broadcast` ; codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `GET /v2/insights/calls/{callId}/flows/{flowIndex}/characteristics` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/insights/calls/{callId}/flows/{flowIndex}/insights` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/insights/calls/{callId}/flows/{flowIndex}/state` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/insights/calls/{callId}/flows/{flowIndex}/summary` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/insights/chats/{chatId}/insights` — codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `GET /v2/insights/chats/{chatId}/state` — codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `GET /v2/insights/chats/{chatId}/summary` — codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `GET /v2/insights/conferences/recording/download_url` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/insights/conferences/{conferenceId}/insights` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/insights/conferences/{conferenceId}/state` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/insights/conferences/{conferenceId}/summary` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/insights/conferences/{conferenceId}/timeframes` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/insights/conversations/tags` — codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `GET /v2/insights/dashboards` — paramètre(s) ajouté(s) : `storeIntelligence` ; champ(s) ajouté(s) : `broadcast` ; codes d'erreur : `400`, `403`, `503` → `400`, `401`, `403`, `503`
  - `GET /v2/insights/dashboards-pinned` — paramètre(s) ajouté(s) : `storeIntelligence` ; champ(s) ajouté(s) : `broadcast` ; codes d'erreur : `400`, `403`, `503` → `400`, `401`, `403`, `503`
  - `GET /v2/insights/dashboards/{id}` — champ(s) ajouté(s) : `broadcast` ; codes d'erreur : `400`, `403`, `404`, `503` → `400`, `401`, `403`, `404`, `503`
  - `GET /v2/insights/filters` — codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `GET /v2/insights/history` — champ(s) ajouté(s) : `broadcast`, `broadcastDayId`, `broadcastId`, `callStatusForCallee`, `date`, `hasSpeech`, `timeZone` ; champ(s) retiré(s) : `calleeStatus` ; codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `GET /v2/insights/playlists` — codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `GET /v2/insights/playlists/{id}` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/insights/playlists/{playlistId}/items` — champ(s) ajouté(s) : `broadcast` ; codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `GET /v2/insights/projections` — paramètre(s) ajouté(s) : `storeIntelligence` ; champ(s) ajouté(s) : `broadcast` ; codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `GET /v2/insights/projections/{id}` — champ(s) ajouté(s) : `broadcast` ; codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/insights/service-targets` — codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `PATCH /v2/insights/dashboards/{id}/access` — champ(s) ajouté(s) : `broadcast` ; codes d'erreur : `400`, `403`, `404`, `503` → `400`, `401`, `403`, `404`, `503`
  - `PATCH /v2/insights/playlists/{id}/access` — codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `PATCH /v2/insights/projections/{id}/disable` — champ(s) ajouté(s) : `broadcast` ; codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `PATCH /v2/insights/projections/{id}/enable` — champ(s) ajouté(s) : `broadcast` ; codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `PATCH /v2/insights/projections/{id}/pause` — champ(s) ajouté(s) : `broadcast` ; codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `POST /v2/insights/calls/{callId}/flows/{flowIndex}/schedule_summary_generation` — codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `POST /v2/insights/conferences/{conferenceId}/schedule_summary_generation` — codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `POST /v2/insights/conversations` — champ(s) ajouté(s) : `broadcast`, `broadcastDayId`, `broadcastId`, `callStatusForCallee`, `hasSpeech` ; champ(s) retiré(s) : `calleeStatus` ; codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `POST /v2/insights/conversations/aggregations` — champ(s) ajouté(s) : `broadcast`, `broadcastDayId`, `label` ; codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `POST /v2/insights/conversations/aggregations/nested` — champ(s) ajouté(s) : `broadcast`, `broadcastDayId`, `label` ; codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `POST /v2/insights/conversations/count` — champ(s) ajouté(s) : `broadcast`, `broadcastDayId` ; codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `POST /v2/insights/conversations/insights` — champ(s) ajouté(s) : `broadcast`, `broadcastDayId` ; codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `POST /v2/insights/conversations/insights/aggregations` — champ(s) ajouté(s) : `broadcast`, `broadcastDayId`, `label` ; codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `POST /v2/insights/dashboards` — champ(s) ajouté(s) : `broadcast` ; codes d'erreur : `400`, `403`, `503` → `400`, `401`, `403`, `503`
  - `POST /v2/insights/filters` — codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `POST /v2/insights/history` — champ(s) ajouté(s) : `broadcast`, `broadcastDayId` ; codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `POST /v2/insights/playlists` — codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `POST /v2/insights/playlists/{playlistId}/items/associate` — champ(s) ajouté(s) : `broadcast`, `broadcastDayId` ; codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `POST /v2/insights/playlists/{playlistId}/items/delete` — champ(s) ajouté(s) : `broadcast`, `broadcastDayId` ; codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `POST /v2/insights/projections` — champ(s) ajouté(s) : `broadcast`, `broadcastDayId` ; codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `POST /v2/insights/projections-categories` — codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `PUT /v2/insights/analysis/settings` — champ(s) ajouté(s) : `broadcast`, `broadcastDayId` ; codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `PUT /v2/insights/dashboards-pinned` — codes d'erreur : `400`, `403`, `503` → `400`, `401`, `403`, `503`
  - `PUT /v2/insights/dashboards/{id}` — champ(s) ajouté(s) : `broadcast` ; codes d'erreur : `400`, `403`, `404`, `503` → `400`, `401`, `403`, `404`, `503`
  - `PUT /v2/insights/filters/{id}` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `PUT /v2/insights/playlists/{id}` — codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `PUT /v2/insights/projections-categories/{id}` — codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `PUT /v2/insights/projections/{id}` — champ(s) ajouté(s) : `broadcast`, `broadcastDayId` ; codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `PUT /v2/insights/service-targets/defaults` — codes d'erreur : `400`, `403`, `409` → `400`, `401`, `403`, `409`
  - `PUT /v2/insights/service-targets/queues/{serviceId}` — codes d'erreur : `400`, `403`, `409` → `400`, `401`, `403`, `409`

### Stream API

- **Nouvelles routes** : `GET /v2/stream/broadcasts/{broadcastDayId}/transcription`
- **Routes modifiées (16)** :
  - `GET /v2/stream/calls/{callId}` — codes d'erreur : `400`, `403`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/stream/calls/{callId}/annotations` — codes d'erreur : `400`, `404` → `400`, `401`, `404`
  - `GET /v2/stream/calls/{callId}/transcription` — codes d'erreur : `400`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/stream/chats/{chatId}/annotations` — codes d'erreur : `400`, `404` → `400`, `401`, `404`
  - `GET /v2/stream/conferences/match/{channelId}` — codes d'erreur : `400`, `404` → `400`, `401`, `404`
  - `GET /v2/stream/conferences/{conferenceId}` — codes d'erreur : `400`, `404` → `400`, `401`, `403`, `404`
  - `GET /v2/stream/conferences/{conferenceId}/annotations` — codes d'erreur : `400`, `404` → `400`, `401`, `404`
  - `GET /v2/stream/conferences/{conferenceId}/transcription` — codes d'erreur : `400`, `404` → `400`, `401`, `403`, `404`
  - `POST /v2/stream/conversations` — champ(s) ajouté(s) : `broadcastId`, `broadcasts`, `date` ; codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `POST /v2/stream/events/consume` — champ(s) ajouté(s) : `battery_level`, `broadcastId`, `broadcast_message`, `broadcast_name`, `cancel_reason`, `chunkId`, `conf_id`, `confirmation_timeout`, `custom_rid`, `deviceId`, `duration`, `extension` … ; codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `POST /v2/stream/events/describe` — champ(s) ajouté(s) : `BroadcastAnalyticsLiveCompleteEvent`, `BroadcastAnalyticsLiveProgressEvent`, `BroadcastAnalyticsLiveTranscriptionEvent`, `BroadcastAnalyticsRecordEvent`, `BroadcastAnalyticsTranscriptionRecordEvent`, `BroadcastEventType`, `broadcastStartTime`, `callStatusForCallee`, `date`, `hasSpeech` ; champ(s) retiré(s) : `calleeStatus` ; codes d'erreur : `400` → `400`, `401`
  - `POST /v2/stream/presence/query` — codes d'erreur : `400`, `404` → `400`, `401`, `404`
  - `POST /v2/stream/presence/query_multiple` — codes d'erreur : `400` → `400`, `401`
  - `POST /v2/stream/presence/update_last_seen` — codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `POST /v2/stream/services` — codes d'erreur : `400`, `403` → `400`, `401`, `403`
  - `POST /v2/stream/services/stats` — codes d'erreur : `400`, `403` → `400`, `401`, `403`

### x-caracal API

- ⚠️ Spécification introuvable : section précédente conservée telle quelle.

### Wilma Assistant API

- **Marquées `deprecated` par Wildix** : `GET /v2/assistant/connectors`

### Wilma Audit API

- **Nouvelles routes** : `POST /v2/audit/references/batch`

### Wilma Traces API

- **Routes modifiées (1)** :
  - `GET /v2/traces/metrics` — paramètre(s) ajouté(s) : `duration`, `status`

## Remarques

- **Webhooks** : section reprise sans modification de la révision précédente.
- Les changements de forme (descriptions, contraintes, renvois à l'annexe) ne sont pas comptés comme des modifications.
