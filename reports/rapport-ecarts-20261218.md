# Rapport des écarts — référentiel API Wildix

Révision du 2026-12-18, comparée à la révision du 2026-12-11.

## Synthèse

- **945 routes publiées** dans 49 services.
- **11 routes nouvelles**.
- **0 routes de nouveau publiées**.
- **21 routes retirées** de la documentation depuis la révision précédente ; **29 routes deprecated conservées** au total, avec leur description d'origine et leur date de retrait.
- **78 routes existantes modifiées** dans leur structure.
- **22 routes publiées mais marquées `deprecated`** par Wildix.

## Détail par service

### PBX API

- **Retirées (conservées en deprecated)** : `DELETE /api/v2/call-groups/{id}/members/dynamic/{member}`, `GET /api/v2/personal/features`, `GET /api/v2/personal/features/`, `GET /call-control/list-calls/`, `GET /call-control/list-devices/`, `POST /api/v2/call-groups/{id}/forward/`, `POST /api/v2/call-groups/{id}/members/dynamic/`, `POST /api/v2/personal/features`, `POST /api/v2/personal/features/`, `POST /broadcasts/reload/`, `POST /call-control/answer/`, `POST /call-control/attendant-transfer/`, `POST /call-control/blind-transfer/`, `POST /call-control/dtmf/`, `POST /call-control/hangup/`, `POST /call-control/hold/`, `POST /call-control/make-call/`, `POST /call-control/unhold/`, `POST /call-control/update-contact-info/`, `PUT /PBX/settings/`, `PUT /call-control/set-active-device/`
- **Routes modifiées (37)** :
  - `DELETE /Phonebooks/{phonebookID}/Contacts/{contactId}/` — codes d'erreur : `401`, `403` → `401`
  - `DELETE /Sounds/{path}/` — codes d'erreur : `400`, `401`, `403` → `400`, `401`
  - `GET /Colleagues/` — codes d'erreur : `400`, `401`, `403` → `400`, `401`
  - `GET /Colleagues/{id}/` — codes d'erreur : `401`, `403`, `404` → `401`, `404`
  - `GET /Contacts/` — codes d'erreur : `401`, `403`, `500` → `401`, `500`
  - `GET /Devices/` — codes d'erreur : `401`, `403` → `401`
  - `GET /Devices/verify/` — codes d'erreur : `400`, `401`, `403` → `400`, `401`
  - `GET /Dialplan/GeneralSettings/` — champ(s) retiré(s) : `personalRecordType`
  - `GET /PBX/AclGroups/Permissions/` — codes d'erreur : `401`, `403`, `500` → `401`, `500`
  - `GET /PBX/AclGroups/Rules/` — codes d'erreur : `401`, `403`, `500` → `401`, `500`
  - `GET /PBX/Ports/Status/` — codes d'erreur : `401`, `403`, `500` → `401`, `500`
  - `GET /PBX/candidates` — codes d'erreur : `401`, `403`, `500` → `401`, `500`
  - `GET /PBX/recordings/download/{id}` — codes d'erreur : `401`, `403` → `401`
  - `GET /PBX/settings/` — champ(s) retiré(s) : `allowCustomTags`, `available`, `database`, `error`, `features`, `hint`, `isServerManagement`, `label`, `message`, `partnerLogo`, `user` ; codes d'erreur : `401`, `403` → `401`
  - `GET /PBX/settings/license/` — champ(s) ajouté(s) : `wizyWebinar`
  - `GET /PBX/version/` — codes d'erreur : `401`, `403` → `401`
  - `GET /Phonebooks/` — codes d'erreur : `401`, `403`, `500` → `401`, `500`
  - `GET /Phonebooks/{id}/` — codes d'erreur : `401`, `403`, `500` → `401`, `500`
  - `GET /Phonebooks/{phonebookID}/Contacts/` — codes d'erreur : `401`, `403`, `500` → `401`, `500`
  - `GET /Phonebooks/{phonebookID}/Contacts/{contactId}` — codes d'erreur : `401`, `403`, `500` → `401`, `500`
  - `GET /Sounds/{path}/` — codes d'erreur : `403` → —
  - `GET /Trunks/Sip/` — champ(s) retiré(s) : `kernelLevelMedia`
  - `POST /Contacts` — codes d'erreur : `401`, `403`, `500` → `401`, `500`
  - `POST /Device/ResetToken/` — codes d'erreur : `401`, `403`, `404`, `500` → `401`, `404`, `500`
  - `POST /Devices/` — codes d'erreur : `400`, `401`, `403` → `400`, `401`
  - `POST /Devices/scan/` — codes d'erreur : `400`, `401`, `403` → `400`, `401`
  - `POST /PBX/recordings/download/` — codes d'erreur : `401`, `403` → `401`
  - `POST /Phonebooks` — codes d'erreur : `401`, `403`, `500` → `401`, `500`
  - `POST /Phonebooks/{phonebookID}/Contacts` — codes d'erreur : `401`, `403`, `500` → `401`, `500`
  - `POST /Trunks/Sip/` — champ(s) retiré(s) : `kernelLevelMedia`
  - `POST /notifications/` — champ(s) ajouté(s) : `conferenceId` ; champ(s) retiré(s) : `broadcastId`, `extension`, `skills`, `skipTranscribe`
  - `PUT /Dialplan/GeneralSettings/` — champ(s) retiré(s) : `personalRecordType`
  - `PUT /PBX/Colleagues/{id}/` — paramètre(s) retiré(s) : `transferRnaChats`
  - `PUT /PBX/Colleagues/{id}/preferences/` — codes d'erreur : `401`, `403`, `404` → `401`, `404`
  - `PUT /Sounds/{path}/` — codes d'erreur : `400`, `401`, `403` → `400`, `401`
  - `PUT /Trunks/Sip/{id}` — champ(s) retiré(s) : `kernelLevelMedia`
  - `PUT /phonebooks/{phonebookID}/Contacts/{contactId}` — codes d'erreur : `401`, `403`, `500` → `401`, `500`

### Cloud PBX API (Permissions)

- **Nouvelles routes** : `POST /v1/permissions/use_campaigns/check`

### Cloud PBX Server API

- **Nouvelles routes** : `GET /api/v1/Contacts/`, `GET /api/v1/Phonebooks/`, `GET /api/v1/pbx/zohocrm/`
- **Routes modifiées (2)** :
  - `PUT /api/v1/Personal/Presence/` — champ(s) ajouté(s) : `source`
  - `PUT /api/v1/user/{extension}/presence/` — champ(s) ajouté(s) : `source`

### Conversations API

- **Marquées `deprecated` par Wildix** : `POST /v2/conversations/invite`

### Users & ChatBots API

- **Marquées `deprecated` par Wildix** : `POST /v2/users/UploadPicture`

### Integrations API

- **Marquées `deprecated` par Wildix** : `DELETE /v2/integrations/companies/{companyId}/integrations/{integrationId}`, `GET /v2/integrations/by-companys-and-services`, `GET /v2/integrations/by-id/{integrationId}`, `GET /v2/integrations/companies`, `GET /v2/integrations/companies/{companyId}`, `GET /v2/integrations/services`, `GET /v2/integrations/services/{service}`, `PATCH /v2/integrations/companies/{companyId}/integrations/{integrationId}`, `POST /v2/integrations/bulk/delete`, `PUT /v2/integrations/bulk/put`, `PUT /v2/integrations/companies/{companyId}`

### WNS Email API

- **Marquées `deprecated` par Wildix** : `POST /api/v2/mail/admin`
- **Routes modifiées (4)** :
  - `POST /api/v2/mail` — codes d'erreur : `400` → `400`, `409`
  - `POST /api/v2/mail/admin` — codes d'erreur : `400` → `400`, `409`
  - `POST /api/v2/mail/template` — champ(s) ajouté(s) : `attachments`, `contentId`, `deferred`, `email`, `fileKey`, `filename`, `idempotencyKey`, `inlineImages`, `language`, `listUnsubscribeUrl`, `recipients`, `rejected` … ; codes d'erreur : `400` → `400`, `409`
  - `POST /api/v2/url` — codes d'erreur : `400` → `400`, `409`

### WMP Info API

- **Retirées lors d'une révision antérieure (toujours conservées)** : `GET /v1/companies/{companyId}`, `GET /v1/pbxs/{nameOrSerial}`, `POST /v1/pbx-key/check`

### STT Service

- **Retirées lors d'une révision antérieure (toujours conservées)** : `POST /api/v1/Common`, `POST /api/v1/Voicemail`

### TTS Service

- **Retirées lors d'une révision antérieure (toujours conservées)** : `GET /api/v2/Settings`, `POST /api/v2/Audio`

### URL-Preview Service

- **Retirées lors d'une révision antérieure (toujours conservées)** : `POST /api/v2/Url/`

### Classound API

- **Nouvelles routes** : `GET /v1/s2s/instagram/accounts`, `GET /v1/s2s/media/{mediaId}`, `POST /v1/a2s/media`, `POST /v1/s2s/instagram/send`, `POST /v1/s2s/media`
- **Routes modifiées (1)** :
  - `POST /v1/a2s/whatsapp/template` — champ(s) ajouté(s) : `media`

### History API

- **Nouvelles routes** : `POST /v2/history/user/calls/archive`
- **Routes modifiées (7)** :
  - `GET /v2/history/calls/{callId}/flows/{flowIndex}` — paramètre(s) ajouté(s) : `user` ; champ(s) ajouté(s) : `calleeStatus`
  - `POST /v2/history/conversations` — champ(s) ajouté(s) : `calleeStatus`
  - `POST /v2/history/services/conversations` — paramètre(s) ajouté(s) : `user`
  - `POST /v2/history/services/conversations/aggregations` — paramètre(s) ajouté(s) : `user`
  - `POST /v2/history/services/conversations/get` — paramètre(s) ajouté(s) : `user`
  - `POST /v2/history/user/calls` — champ(s) ajouté(s) : `archived`, `calleeStatus`
  - `PUT /v2/history/calls/{callId}/flows/{flowIndex}` — champ(s) ajouté(s) : `calleeStatus`

### Insights API

- **Marquées `deprecated` par Wildix** : `DELETE /v2/insights/projections-categories/{id}`, `POST /v2/insights/calls/{callId}/flows/{flowIndex}/schedule_summary_generation`, `POST /v2/insights/conferences/{conferenceId}/schedule_summary_generation`, `POST /v2/insights/conversations/insights`, `POST /v2/insights/conversations/insights/aggregations`, `POST /v2/insights/projections-categories`, `PUT /v2/insights/projections-categories/{id}`
- **Routes modifiées (10)** :
  - `DELETE /v2/insights/dashboards/{id}` — codes d'erreur : `400`, `403` → `400`, `403`, `503`
  - `GET /v2/insights/dashboards` — codes d'erreur : `400`, `403` → `400`, `403`, `503`
  - `GET /v2/insights/dashboards-pinned` — codes d'erreur : `400`, `403` → `400`, `403`, `503`
  - `GET /v2/insights/dashboards/{id}` — codes d'erreur : `400`, `403`, `404` → `400`, `403`, `404`, `503`
  - `GET /v2/insights/history` — champ(s) ajouté(s) : `calleeStatus`
  - `PATCH /v2/insights/dashboards/{id}/access` — codes d'erreur : `400`, `403` → `400`, `403`, `404`, `503`
  - `POST /v2/insights/conversations` — champ(s) ajouté(s) : `calleeStatus`
  - `POST /v2/insights/dashboards` — codes d'erreur : `400`, `403` → `400`, `403`, `503`
  - `PUT /v2/insights/dashboards-pinned` — codes d'erreur : `400`, `403` → `400`, `403`, `503`
  - `PUT /v2/insights/dashboards/{id}` — codes d'erreur : `400`, `403` → `400`, `403`, `404`, `503`

### Stream API

- **Routes modifiées (5)** :
  - `POST /v2/stream/events/consume` — champ(s) ajouté(s) : `instagramInbound`, `instagramStatus`
  - `POST /v2/stream/events/describe` — champ(s) ajouté(s) : `InstagramInboundEvent`, `InstagramStatusEvent`, `WebhookInstagramStatusEvent`, `calleeStatus`
  - `POST /v2/stream/presence/query` — champ(s) ajouté(s) : `source`
  - `POST /v2/stream/presence/query_multiple` — champ(s) ajouté(s) : `source`
  - `POST /v2/stream/services` — champ(s) ajouté(s) : `agents`, `includeAgents`, `userExtension`, `userLicense`

### x-caracal API

- ⚠️ Spécification introuvable : section précédente conservée telle quelle.

### Wilma Agents API

- **Nouvelles routes** : `GET /v2/agents/agents/{agentId}/references`
- **Routes modifiées (1)** :
  - `POST /v2/agents/agents/{agentId}/versions` — codes d'erreur : `400`, `404`, `409` → `400`, `404`, `409`, `503`

### Wilma Assistant API

- **Marquées `deprecated` par Wildix** : `GET /v2/assistant/connectors`
- **Routes modifiées (1)** :
  - `POST /v2/assistant/sessions` — champ(s) ajouté(s) : `useDrafts`

### Wilma Chat API

- **Routes modifiées (2)** :
  - `POST /v2/chat/simulations` — champ(s) ajouté(s) : `useDrafts`
  - `POST /v2/chat/simulations/{sessionId}/messages` — champ(s) ajouté(s) : `context`

### Wilma Tools API

- **Routes modifiées (8)** :
  - `GET /v2/tools` — paramètre(s) ajouté(s) : `id` ; champ(s) ajouté(s) : `hasUnpublishedChanges`
  - `GET /v2/tools/items/{toolId}` — champ(s) ajouté(s) : `hasUnpublishedChanges`
  - `POST /v2/tools` — champ(s) ajouté(s) : `hasUnpublishedChanges`
  - `POST /v2/tools/capabilities/describe` — champ(s) ajouté(s) : `draft`, `revision`
  - `POST /v2/tools/describe` — champ(s) ajouté(s) : `draft`, `revision`
  - `POST /v2/tools/execute` — codes d'erreur : `400`, `401`, `403`, `404`, `500`, `503` → `400`, `401`, `403`, `404`, `409`, `500`, `503`
  - `POST /v2/tools/items/{toolId}/versions/{version}/draft` — champ(s) ajouté(s) : `hasUnpublishedChanges`
  - `PUT /v2/tools/items/{toolId}` — champ(s) ajouté(s) : `hasUnpublishedChanges`

## Remarques

- **Webhooks** : section reprise sans modification de la révision précédente.
- Les changements de forme (descriptions, contraintes, renvois à l'annexe) ne sont pas comptés comme des modifications.
