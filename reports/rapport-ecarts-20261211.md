# Rapport des écarts — référentiel API Wildix

Révision du 2026-12-11, comparée à la révision du 2026-12-02.

## Synthèse

- **955 routes publiées** dans 49 services.
- **28 routes nouvelles**.
- **0 routes de nouveau publiées**.
- **0 routes retirées** de la documentation depuis la révision précédente ; **8 routes deprecated conservées** au total, avec leur description d'origine et leur date de retrait.
- **44 routes existantes modifiées** dans leur structure.
- **22 routes publiées mais marquées `deprecated`** par Wildix.

## Détail par service

### Cloud PBX Server API

- **Nouvelles routes** : `DELETE /api/v1/VoiceMail/{ids}/`, `DELETE /api/v1/user/{extension}/voicemail/{ids}/`, `GET /api/v1/Colleagues/`, `GET /api/v1/PBX/candidates`, `GET /api/v1/PBX/ping`, `GET /api/v1/VoiceMail/`, `GET /api/v1/pbx/settings`, `GET /api/v1/personal/settings`, `GET /api/v1/user/{extension}/voicemail/`, `GET /api/v2/personal/features`, `POST /api/v2/personal/features`, `PUT /api/v1/Personal/Presence/`, `PUT /api/v1/VoiceMail/{ids}/`, `PUT /api/v1/personal/settings`, `PUT /api/v1/user/{extension}/presence/`, `PUT /api/v1/user/{extension}/voicemail/{ids}/`

### Conversations API

- **Marquées `deprecated` par Wildix** : `POST /v2/conversations/invite`

### Kite API

- **Routes modifiées (1)** :
  - `GET /v2/kite/whatsapp/templates/{serviceNumber}` — champ(s) ajouté(s) : `body`, `header`, `parameters`, `statusReason`

### Users & ChatBots API

- **Marquées `deprecated` par Wildix** : `POST /v2/users/UploadPicture`

### Integrations API

- **Marquées `deprecated` par Wildix** : `DELETE /v2/integrations/companies/{companyId}/integrations/{integrationId}`, `GET /v2/integrations/by-companys-and-services`, `GET /v2/integrations/by-id/{integrationId}`, `GET /v2/integrations/companies`, `GET /v2/integrations/companies/{companyId}`, `GET /v2/integrations/services`, `GET /v2/integrations/services/{service}`, `PATCH /v2/integrations/companies/{companyId}/integrations/{integrationId}`, `POST /v2/integrations/bulk/delete`, `PUT /v2/integrations/bulk/put`, `PUT /v2/integrations/companies/{companyId}`

### Knowledge Base API

- **Routes modifiées (6)** :
  - `GET /api/v1/data-sources` — champ(s) ajouté(s) : `drives`, `excludedSensitivityLabels`, `sharepoint`
  - `GET /api/v1/data-sources/{dataSourceId}` — champ(s) ajouté(s) : `drives`, `excludedSensitivityLabels`, `sharepoint`
  - `POST /api/v1/data-sources` — champ(s) ajouté(s) : `drives`, `excludedSensitivityLabels`, `sharepoint`
  - `POST /api/v1/data-sources/{dataSourceId}/describe` — champ(s) ajouté(s) : `description`, `driveId`, `drives`, `labels`, `search`, `sharepoint`, `siteId`, `sites`, `webUrl`
  - `PUT /api/v1/data-sources/{dataSourceId}` — champ(s) ajouté(s) : `drives`, `excludedSensitivityLabels`, `sharepoint`
  - `PUT /api/v1/data-sources/{dataSourceId}/configure` — champ(s) ajouté(s) : `driveId`, `drives`, `excludedSensitivityLabels`, `sharepoint`, `siteId`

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

### Classound API

- **Nouvelles routes** : `GET /v1/a2s/whatsapp/numbers`, `GET /v1/s2s/whatsapp/senders`
- **Routes modifiées (4)** :
  - `GET /v1/a2s/whatsapp/templates` — champ(s) ajouté(s) : `body`, `header`, `parameters`, `statusReason`
  - `GET /v1/s2s/whatsapp/templates` — paramètre(s) ajouté(s) : `companyId` ; champ(s) ajouté(s) : `body`, `header`, `parameters`, `statusReason`
  - `POST /v1/numbers/ordering/order` — champ(s) ajouté(s) : `address`, `endCustomer`, `houseNumber`, `name`, `postalCode`, `province`, `registrationNumber`, `street`
  - `POST /v1/s2s/whatsapp/templates` — champ(s) ajouté(s) : `campaignId`, `clientMessageId`, `duplicate` ; codes d'erreur : `400`, `403`, `404`, `408`, `500`, `503` → `400`, `403`, `404`, `408`, `409`, `429`, `500`, `503`

### History API

- **Nouvelles routes** : `POST /v2/history/services/users/aggregations`, `POST /v2/history/services/users/events`, `POST /v2/history/services/users/pauses`, `POST /v2/history/services/users/rings`, `POST /v2/history/services/users/sessions`
- **Routes modifiées (7)** :
  - `GET /v2/history/calls/{callId}/flows/{flowIndex}` — champ(s) ajouté(s) : `consultationOf`
  - `POST /v2/history/conversations` — champ(s) ajouté(s) : `consultationOf`
  - `POST /v2/history/services/conversations` — champ(s) ajouté(s) : `scannedUntil`, `toTime` ; codes d'erreur : `400`, `403` → `400`, `403`, `422`, `503`
  - `POST /v2/history/services/conversations/aggregations` — champ(s) ajouté(s) : `abandonedOrUnansweredAvgWaitMs`, `abandonedOrUnansweredMaxWaitMs`, `abandonedOrUnansweredMedianWaitMs`, `abandonedOrUnansweredP90WaitMs`, `abandonedRate`, `abandonedWithinRate`, `answeredMedianWaitMs`, `answeredP90WaitMs`, `answeredRate`, `answeredRateOfReceived`, `answeredWithinRate`, `avgHoldPerAnsweredMs` … ; champ(s) retiré(s) : `abandonedOnHold`, `held`, `holdKnownConversations`, `rates`, `unansweredAvgWaitMs`, `unansweredMaxWaitMs` ; codes d'erreur : `400`, `403` → `400`, `403`, `422`, `503`
  - `POST /v2/history/services/conversations/get` — codes d'erreur : `400`, `403`, `404` → `400`, `403`, `404`, `422`, `503`
  - `POST /v2/history/user/calls` — champ(s) ajouté(s) : `consultationOf`
  - `PUT /v2/history/calls/{callId}/flows/{flowIndex}` — champ(s) ajouté(s) : `consultationOf`

### Insights API

- **Nouvelles routes** : `GET /v2/insights/service-targets`, `PUT /v2/insights/service-targets/defaults`, `PUT /v2/insights/service-targets/queues/{serviceId}`
- **Marquées `deprecated` par Wildix** : `DELETE /v2/insights/projections-categories/{id}`, `POST /v2/insights/calls/{callId}/flows/{flowIndex}/schedule_summary_generation`, `POST /v2/insights/conferences/{conferenceId}/schedule_summary_generation`, `POST /v2/insights/conversations/insights`, `POST /v2/insights/conversations/insights/aggregations`, `POST /v2/insights/projections-categories`, `PUT /v2/insights/projections-categories/{id}`
- **Routes modifiées (2)** :
  - `GET /v2/insights/history` — champ(s) ajouté(s) : `consultationOf`
  - `POST /v2/insights/conversations` — champ(s) ajouté(s) : `consultationOf`

### Stream API

- **Routes modifiées (7)** :
  - `GET /v2/stream/calls/{callId}` — champ(s) ajouté(s) : `consultationOf`
  - `GET /v2/stream/calls/{callId}/annotations` — champ(s) ajouté(s) : `consultationOf`
  - `GET /v2/stream/calls/{callId}/transcription` — champ(s) ajouté(s) : `consultationOf`
  - `POST /v2/stream/conversations` — champ(s) ajouté(s) : `consultationOf`
  - `POST /v2/stream/events/consume` — champ(s) ajouté(s) : `agentRings`, `campaignId`, `clientMessageId`, `consultationOf`, `supplierCode`
  - `POST /v2/stream/events/describe` — champ(s) ajouté(s) : `agentRings`, `campaignId`, `clientMessageId`, `consultationOf`, `refused`, `ringEndCause`, `ringEndTime`, `ringStartTime`, `supplierCode`
  - `POST /v2/stream/services/stats` — champ(s) ajouté(s) : `refused`

### x-caracal API

- ⚠️ Spécification introuvable : section précédente conservée telle quelle.

### Wilma Agents API

- **Routes modifiées (7)** :
  - `GET /v2/agents/agents` — champ(s) ajouté(s) : `greetingInstructions`
  - `GET /v2/agents/agents/{agentId}` — champ(s) ajouté(s) : `greetingInstructions`
  - `GET /v2/agents/agents/{agentId}/versions/{version}` — champ(s) ajouté(s) : `greetingInstructions`
  - `POST /v2/agents/agents` — champ(s) ajouté(s) : `greetingInstructions`
  - `POST /v2/agents/agents/{agentId}/versions` — champ(s) ajouté(s) : `greetingInstructions`
  - `POST /v2/agents/agents/{agentId}/versions/{version}/draft` — champ(s) ajouté(s) : `greetingInstructions`
  - `PUT /v2/agents/agents/{agentId}` — champ(s) ajouté(s) : `greetingInstructions`

### Wilma Assistant API

- **Marquées `deprecated` par Wildix** : `GET /v2/assistant/connectors`

### Wilma Secrets API (Credential Broker)

- **Routes modifiées (4)** :
  - `POST /v2/secrets/connections/{connectionId}/confirm` — codes d'erreur : `400`, `404`, `409` → `400`, `404`, `409`, `503`
  - `POST /v2/secrets/connections/{connectionId}/token` — codes d'erreur : `400`, `404`, `409` → `400`, `404`, `409`, `503`
  - `POST /v2/secrets/user-connections/{provider}/confirm` — codes d'erreur : `400`, `404`, `409` → `400`, `404`, `409`, `503`
  - `POST /v2/secrets/user-connections/{provider}/token` — codes d'erreur : `400`, `404`, `409` → `400`, `404`, `409`, `503`

### Wilma Skills API

- **Routes modifiées (4)** :
  - `GET /v2/skills/items/{skillId}` — champ(s) ajouté(s) : `startInstructions`
  - `POST /v2/skills` — champ(s) ajouté(s) : `startInstructions`
  - `POST /v2/skills/items/{skillId}/versions/{version}/draft` — champ(s) ajouté(s) : `startInstructions`
  - `PUT /v2/skills/items/{skillId}` — champ(s) ajouté(s) : `startInstructions`

### Wilma Tools API

- **Nouvelles routes** : `POST /v2/tools/legacy-migrations/apply`, `POST /v2/tools/legacy-migrations/preview`
- **Routes modifiées (2)** :
  - `POST /v2/tools/connectors/items/{connectorId}/execute` — codes d'erreur : `400`, `401`, `403`, `404`, `500` → `400`, `401`, `403`, `404`, `500`, `503`
  - `POST /v2/tools/execute` — codes d'erreur : `400`, `401`, `403`, `404`, `500` → `400`, `401`, `403`, `404`, `500`, `503`

## Remarques

- **Webhooks** : section reprise sans modification de la révision précédente.
- Les changements de forme (descriptions, contraintes, renvois à l'annexe) ne sont pas comptés comme des modifications.
