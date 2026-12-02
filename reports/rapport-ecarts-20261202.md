# Rapport des écarts — référentiel API Wildix

Révision du 2026-12-02, comparée à la révision du 2026-11-20.

## Synthèse

- **927 routes publiées** dans 49 services.
- **10 routes nouvelles**.
- **0 routes de nouveau publiées**.
- **0 routes retirées** de la documentation depuis la révision précédente ; **8 routes deprecated conservées** au total, avec leur description d'origine et leur date de retrait.
- **58 routes existantes modifiées** dans leur structure.
- **22 routes publiées mais marquées `deprecated`** par Wildix.

## Détail par service

### Cloud PBX API (Permissions)

- **Nouvelles routes** : `POST /v1/permissions/ai_data_boost/check`, `POST /v1/permissions/use_x_caracal/check`

### Cloud PBX Server API

- **Nouvelles routes** : `GET /api/v1/pbx/aclgroups/`
- **Routes modifiées (3)** :
  - `GET /api/v1/PBX/Colleagues` — type, caractère obligatoire ou structure de champ(s) modifié(s)
  - `GET /api/v1/personal/info/` — type, caractère obligatoire ou structure de champ(s) modifié(s)
  - `POST /api/v1/originate/` — champ(s) ajouté(s) : `earlyMedia`

### Conversations API

- **Marquées `deprecated` par Wildix** : `POST /v2/conversations/invite`
- **Routes modifiées (4)** :
  - `POST /v2/conversations/channels/{channelId}/messages` — type, caractère obligatoire ou structure de champ(s) modifié(s)
  - `POST /v2/conversations/channels/{channelId}/system-messages` — champ(s) ajouté(s) : `attendees`, `calendarEvent`, `calendarId`, `description`, `end`, `eventData`, `eventId`, `localStatus`, `owner`, `start`, `status`, `transparency` …
  - `POST /v2/conversations/kite` — type, caractère obligatoire ou structure de champ(s) modifié(s)
  - `PUT /v2/conversations/channels/{channelId}/messages/{messageId}` — type, caractère obligatoire ou structure de champ(s) modifié(s)

### Kite API

- **Routes modifiées (9)** :
  - `DELETE /v2/kite/calendar/channels/{channelId}/events/{eventOwner}/{eventId}` — champ(s) ajouté(s) : `status`
  - `GET /v2/kite/calendar/widgets/{targetId}/slots` — type, caractère obligatoire ou structure de champ(s) modifié(s)
  - `GET /v2/kite/widgets` — champ(s) ajouté(s) : `minimumBookingGapMinutes`
  - `GET /v2/kite/widgets/{widgetId}` — champ(s) ajouté(s) : `minimumBookingGapMinutes`
  - `PATCH /v2/kite/calendar/channels/{channelId}/events/{eventOwner}/{eventId}` — champ(s) ajouté(s) : `status` ; codes d'erreur : `400`, `403`, `404`, `429` → `400`, `403`, `404`, `406`, `429`
  - `POST /v2/kite/calendar/widgets/{targetId}` — champ(s) ajouté(s) : `status` ; codes d'erreur : `400`, `403`, `404`, `429` → `400`, `403`, `404`, `406`, `409`, `429`
  - `POST /v2/kite/widgets` — champ(s) ajouté(s) : `minimumBookingGapMinutes`
  - `POST /v2/kite/widgets/preview` — champ(s) ajouté(s) : `minimumBookingGapMinutes`
  - `PUT /v2/kite/widgets/{widgetId}` — champ(s) ajouté(s) : `minimumBookingGapMinutes`

### Users & ChatBots API

- **Nouvelles routes** : `POST /v2/users/reset-chat-history`
- **Marquées `deprecated` par Wildix** : `POST /v2/users/UploadPicture`
- **Routes modifiées (1)** :
  - `POST /v2/users/query-colleagues` — champ(s) ajouté(s) : `sortBy`

### Auth Service

- **Routes modifiées (5)** :
  - `GET /api/v2/token/` — codes d'erreur : `401` → `400`, `401`
  - `GET /api/v2/token/{service}/` — codes d'erreur : `401` → `400`, `401`
  - `GET /api/v2/users/me/` — codes d'erreur : `401` → `400`, `401`
  - `POST /api/v2/cpa/` — codes d'erreur : `401` → `400`, `401`
  - `POST /api/v2/openid/pbx/` — champ(s) ajouté(s) : `skipPbxUserCheck` ; codes d'erreur : `400`, `401` → `400`, `401`, `403`, `404`, `500`

### CDS Console API

- **Routes modifiées (1)** :
  - `GET /v1/usage` — paramètre(s) ajouté(s) : `company`

### Integrations API

- **Marquées `deprecated` par Wildix** : `DELETE /v2/integrations/companies/{companyId}/integrations/{integrationId}`, `GET /v2/integrations/by-companys-and-services`, `GET /v2/integrations/by-id/{integrationId}`, `GET /v2/integrations/companies`, `GET /v2/integrations/companies/{companyId}`, `GET /v2/integrations/services`, `GET /v2/integrations/services/{service}`, `PATCH /v2/integrations/companies/{companyId}/integrations/{integrationId}`, `POST /v2/integrations/bulk/delete`, `PUT /v2/integrations/bulk/put`, `PUT /v2/integrations/companies/{companyId}`

### Calendar API

- **Nouvelles routes** : `GET /calendar/event`
- **Routes modifiées (5)** :
  - `GET /calendar/events` — type, caractère obligatoire ou structure de champ(s) modifié(s)
  - `GET /calendar/slots` — type, caractère obligatoire ou structure de champ(s) modifié(s)
  - `POST /calendar/cancel` — type, caractère obligatoire ou structure de champ(s) modifié(s)
  - `POST /calendar/reschedule` — champ(s) ajouté(s) : `locale`
  - `POST /calendar/schedule` — champ(s) ajouté(s) : `channelId`, `countryName`, `dialInNumbers`, `kiteId`, `lang`, `locale`, `phone`, `roomPin`, `wizy`

### Cache API

- **Routes modifiées (1)** :
  - `POST /v1/cache/weight` — champ(s) ajouté(s) : `entityType`, `integrationId`, `target`

### WNS Email API

- **Marquées `deprecated` par Wildix** : `POST /api/v2/mail/admin`

### WMP Info API

- **Retirées lors d'une révision antérieure (toujours conservées)** : `GET /v1/companies/{companyId}`, `GET /v1/pbxs/{nameOrSerial}`, `POST /v1/pbx-key/check`

### SSL Service

- **Nouvelles routes** : `GET /api/v2/ssh-key`

### STT Service

- **Retirées lors d'une révision antérieure (toujours conservées)** : `POST /api/v1/Common`, `POST /api/v1/Voicemail`

### TTS Service

- **Retirées lors d'une révision antérieure (toujours conservées)** : `GET /api/v2/Settings`, `POST /api/v2/Audio`

### URL-Preview Service

- **Retirées lors d'une révision antérieure (toujours conservées)** : `POST /api/v2/Url/`

### Classound API

- **Routes modifiées (2)** :
  - `POST /v1/a2s/sms` — codes d'erreur : `400`, `403`, `404`, `408`, `503` → `400`, `403`, `404`, `408`, `500`, `503`
  - `POST /v1/a2s/whatsapp/template` — champ(s) ajouté(s) : `extension`

### History API

- **Nouvelles routes** : `POST /v2/history/services/conversations`, `POST /v2/history/services/conversations/aggregations`, `POST /v2/history/services/conversations/get`

### Insights API

- **Marquées `deprecated` par Wildix** : `DELETE /v2/insights/projections-categories/{id}`, `POST /v2/insights/calls/{callId}/flows/{flowIndex}/schedule_summary_generation`, `POST /v2/insights/conferences/{conferenceId}/schedule_summary_generation`, `POST /v2/insights/conversations/insights`, `POST /v2/insights/conversations/insights/aggregations`, `POST /v2/insights/projections-categories`, `PUT /v2/insights/projections-categories/{id}`
- **Routes modifiées (10)** :
  - `GET /v2/insights/dashboards` — paramètre(s) ajouté(s) : `target`
  - `GET /v2/insights/dashboards-pinned` — paramètre(s) ajouté(s) : `target`
  - `GET /v2/insights/dashboards/{id}` — champ(s) ajouté(s) : `target`
  - `PATCH /v2/insights/dashboards/{id}/access` — champ(s) ajouté(s) : `target`
  - `POST /v2/insights/calls/{callId}/flows/{flowIndex}/schedule_summary_generation` — codes d'erreur : `400`, `403`, `404` → `400`, `403`
  - `POST /v2/insights/conferences/{conferenceId}/schedule_summary_generation` — codes d'erreur : `400`, `403`, `404` → `400`, `403`
  - `POST /v2/insights/dashboards` — champ(s) ajouté(s) : `target`
  - `PUT /v2/insights/dashboards-pinned` — paramètre(s) ajouté(s) : `target`
  - `PUT /v2/insights/dashboards/{id}` — champ(s) ajouté(s) : `target`
  - `PUT /v2/insights/projections-categories/{id}` — codes d'erreur : `400`, `403`, `404` → `400`, `403`

### Stream API

- **Routes modifiées (7)** :
  - `GET /v2/stream/chats/{chatId}/annotations` — champ(s) ajouté(s) : `eventTrigger`
  - `GET /v2/stream/conferences/{conferenceId}` — champ(s) ajouté(s) : `eventTrigger`
  - `GET /v2/stream/conferences/{conferenceId}/annotations` — champ(s) ajouté(s) : `eventTrigger`
  - `GET /v2/stream/conferences/{conferenceId}/transcription` — champ(s) ajouté(s) : `eventTrigger`
  - `POST /v2/stream/conversations` — type, caractère obligatoire ou structure de champ(s) modifié(s)
  - `POST /v2/stream/events/consume` — champ(s) ajouté(s) : `endedOnHold`, `holdCount`, `holdTime`, `maxHoldTime`
  - `POST /v2/stream/events/describe` — champ(s) ajouté(s) : `endedOnHold`, `holdCount`, `maxHoldTime`

### x-caracal API

- ⚠️ Spécification introuvable : section précédente conservée telle quelle.

### Wilma Assistant API

- **Nouvelles routes** : `POST /v2/assistant/dictation/describe`
- **Marquées `deprecated` par Wildix** : `GET /v2/assistant/connectors`
- **Routes modifiées (4)** :
  - `DELETE /v2/assistant/connectors/{key}/authorize` — codes d'erreur : `400`, `404` → `400`, `403`, `404`
  - `GET /v2/assistant/connectors` — codes d'erreur : `400` → `400`, `403`
  - `POST /v2/assistant/connectors/{key}/authorize` — codes d'erreur : `400`, `404` → `400`, `403`, `404`
  - `POST /v2/assistant/connectors/{key}/authorize/complete` — codes d'erreur : `400`, `404` → `400`, `403`, `404`

### Wilma Skills API

- **Routes modifiées (4)** :
  - `GET /v2/skills/items/{skillId}` — champ(s) ajouté(s) : `announcementInstructions`, `ringTimeoutSeconds`
  - `POST /v2/skills` — champ(s) ajouté(s) : `announcementInstructions`, `ringTimeoutSeconds`
  - `POST /v2/skills/items/{skillId}/versions/{version}/draft` — champ(s) ajouté(s) : `announcementInstructions`, `ringTimeoutSeconds`
  - `PUT /v2/skills/items/{skillId}` — champ(s) ajouté(s) : `announcementInstructions`, `ringTimeoutSeconds`

### Wilma Voice API

- **Routes modifiées (2)** :
  - `GET /v2/voice/voices` — codes d'erreur : `400`, `403` → `400`, `403`, `503`
  - `POST /v2/voice/describe` — champ(s) ajouté(s) : `announce`, `features`, `originate`, `originateAccept`, `originateCancel`, `originateDecline`, `originated`, `ringTimeoutSeconds`, `status`

## Remarques

- **Webhooks** : section reprise sans modification de la révision précédente.
- Les changements de forme (descriptions, contraintes, renvois à l'annexe) ne sont pas comptés comme des modifications.
