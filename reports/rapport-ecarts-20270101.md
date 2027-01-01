# Rapport des écarts — référentiel API Wildix

Révision du 2027-01-01, comparée à la révision du 2026-12-25.

## Synthèse

- **982 routes publiées** dans 49 services.
- **8 routes nouvelles**.
- **21 routes de nouveau publiées**.
- **1 routes retirées** de la documentation depuis la révision précédente ; **9 routes deprecated conservées** au total, avec leur description d'origine et leur date de retrait.
- **76 routes existantes modifiées** dans leur structure.
- **24 routes publiées mais marquées `deprecated`** par Wildix.

## Détail par service

### PBX API

- **Nouvelles routes** : `GET /originate/AlarmClocks/`, `GET /spoolview/recordings/{path}`, `GET /spoolview/voicemail/{path}`, `GET /spoolview/{folder}/{path}`, `PUT /originate/AlarmClocks/{id}`
- **De nouveau publiées** : `DELETE /api/v2/call-groups/{id}/members/dynamic/{member}`, `GET /api/v2/personal/features`, `GET /api/v2/personal/features/`, `GET /call-control/list-calls/`, `GET /call-control/list-devices/`, `POST /api/v2/call-groups/{id}/forward/`, `POST /api/v2/call-groups/{id}/members/dynamic/`, `POST /api/v2/personal/features`, `POST /api/v2/personal/features/`, `POST /broadcasts/reload/`, `POST /call-control/answer/`, `POST /call-control/attendant-transfer/`, `POST /call-control/blind-transfer/`, `POST /call-control/dtmf/`, `POST /call-control/hangup/`, `POST /call-control/hold/`, `POST /call-control/make-call/`, `POST /call-control/unhold/`, `POST /call-control/update-contact-info/`, `PUT /PBX/settings/`, `PUT /call-control/set-active-device/`
- **Retirées (conservées en deprecated)** : `GET /originate/AlarmClocks/{id}/`
- **Marquées `deprecated` par Wildix** : `POST /PBX/Applications/SimpleToken/`, `POST /PBX/Applications/s2s/`
- **Routes modifiées (65)** :
  - `DELETE /Phonebooks/{phonebookID}/Contacts/{contactId}/` — codes d'erreur : `401` → `401`, `403`
  - `DELETE /Sounds/{path}/` — codes d'erreur : `400`, `401` → `400`, `401`, `403`
  - `DELETE /originate/AlarmClocks/{id}` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `DELETE /personal/locations/{ip}` — codes d'erreur : `401`, `404`, `500` → `401`, `403`, `404`, `500`
  - `GET /Colleagues/` — codes d'erreur : `400`, `401` → `400`, `401`, `403`
  - `GET /Colleagues/{id}/` — codes d'erreur : `401`, `404` → `401`, `403`, `404`
  - `GET /Contacts/` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `GET /Devices/` — codes d'erreur : `401` → `401`, `403`
  - `GET /Devices/verify/` — codes d'erreur : `400`, `401` → `400`, `401`, `403`
  - `GET /Dialplan/GeneralSettings/` — champ(s) ajouté(s) : `personalRecordType`
  - `GET /Groups/` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `GET /PBX/AclGroups/Permissions/` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `GET /PBX/AclGroups/Rules/` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `GET /PBX/Ports/Status/` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `GET /PBX/candidates` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `GET /PBX/recordings/download/{id}` — codes d'erreur : `401` → `401`, `403`
  - `GET /PBX/settings/` — champ(s) ajouté(s) : `allowCustomTags`, `available`, `database`, `error`, `features`, `hint`, `isServerManagement`, `label`, `message`, `partnerLogo`, `user` ; codes d'erreur : `401` → `401`, `403`
  - `GET /PBX/settings/license/` — champ(s) retiré(s) : `wizyWebinar`
  - `GET /PBX/version/` — codes d'erreur : `401` → `401`, `403`
  - `GET /Personal/Acl/` — codes d'erreur : `400`, `401`, `500` → `400`, `401`, `403`, `500`
  - `GET /Personal/Info/` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `GET /Personal/PagingGroups/` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `GET /Personal/settings/` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `GET /Phonebooks/` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `GET /Phonebooks/{id}/` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `GET /Phonebooks/{phonebookID}/Contacts/` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `GET /Phonebooks/{phonebookID}/Contacts/{contactId}` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `GET /Sounds/{path}/` — codes d'erreur : — → `403`
  - `GET /Trunks/Sip/` — champ(s) ajouté(s) : `kernelLevelMedia`
  - `GET /User/{extension}/Presence/` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `GET /VoiceMail/` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `GET /iOS/Config/` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `GET /personal/locations/` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `GET /personal/logout/` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `GET /videoConference/Rooms/` — codes d'erreur : `401` → `401`, `403`
  - `POST /Contacts` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `POST /Device/ResetToken/` — codes d'erreur : `401`, `404`, `500` → `401`, `403`, `404`, `500`
  - `POST /Devices/` — codes d'erreur : `400`, `401` → `400`, `401`, `403`
  - `POST /Devices/scan/` — codes d'erreur : `400`, `401` → `400`, `401`, `403`
  - `POST /Originate/` — codes d'erreur : `400`, `401`, `500` → `400`, `401`, `403`, `500`
  - `POST /Originate/Call/` — codes d'erreur : `400`, `401`, `500` → `400`, `401`, `403`, `500`
  - `POST /Originate/mobility/` — codes d'erreur : `400`, `401`, `500` → `400`, `401`, `403`, `500`
  - `POST /Originate/sms/` — codes d'erreur : `400`, `401`, `500` → `400`, `401`, `403`, `500`
  - `POST /PBX/recordings/download/` — codes d'erreur : `401` → `401`, `403`
  - `POST /Phonebooks` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `POST /Phonebooks/{phonebookID}/Contacts` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `POST /Trunks/Sip/` — champ(s) ajouté(s) : `kernelLevelMedia`
  - `POST /fax/` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `POST /fax/file/` — codes d'erreur : `400`, `401`, `500` → `400`, `401`, `403`, `500`
  - `POST /notifications/` — champ(s) ajouté(s) : `broadcastId`, `extension`, `skills`, `skipTranscribe` ; champ(s) retiré(s) : `conferenceId`
  - `POST /originate/AlarmClocks/` — codes d'erreur : `400`, `401`, `500` → `400`, `401`, `403`, `500`
  - `POST /personal/login/` — codes d'erreur : `400`, `500` → `400`, `403`, `500`
  - `POST /videoConference/invite/` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `PUT /Dialplan/GeneralSettings/` — champ(s) ajouté(s) : `personalRecordType`
  - `PUT /PBX/Colleagues/{id}/` — paramètre(s) ajouté(s) : `transferRnaChats`
  - `PUT /PBX/Colleagues/{id}/preferences/` — codes d'erreur : `401`, `404` → `401`, `403`, `404`
  - `PUT /Personal/Presence/` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `PUT /Personal/Presence/location/` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `PUT /Personal/settings/` — codes d'erreur : `400`, `401`, `500` → `400`, `401`, `403`, `500`
  - `PUT /Sounds/{path}/` — codes d'erreur : `400`, `401` → `400`, `401`, `403`
  - `PUT /Trunks/Sip/{id}` — champ(s) ajouté(s) : `kernelLevelMedia`
  - `PUT /User/{extension}/Presence` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `PUT /VoiceMail/{id}/` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `PUT /personal/roster/` — codes d'erreur : `401`, `500` → `401`, `403`, `500`
  - `PUT /phonebooks/{phonebookID}/Contacts/{contactId}` — codes d'erreur : `401`, `500` → `401`, `403`, `500`

### Conversations API

- **Marquées `deprecated` par Wildix** : `POST /v2/conversations/invite`

### Kite API

- **Nouvelles routes** : `GET /v2/kite/calendar/caller-email`, `POST /v2/kite/calendar/caller-email/verification`, `POST /v2/kite/calendar/caller-email/verification/confirm`
- **Routes modifiées (2)** :
  - `PATCH /v2/kite/calendar/channels/{channelId}/events/{eventOwner}/{eventId}` — champ(s) ajouté(s) : `callerEmail`
  - `POST /v2/kite/calendar/widgets/{targetId}` — champ(s) ajouté(s) : `callerEmail`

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

### Insights API

- **Marquées `deprecated` par Wildix** : `DELETE /v2/insights/projections-categories/{id}`, `POST /v2/insights/calls/{callId}/flows/{flowIndex}/schedule_summary_generation`, `POST /v2/insights/conferences/{conferenceId}/schedule_summary_generation`, `POST /v2/insights/conversations/insights`, `POST /v2/insights/conversations/insights/aggregations`, `POST /v2/insights/projections-categories`, `PUT /v2/insights/projections-categories/{id}`

### x-caracal API

- ⚠️ Spécification introuvable : section précédente conservée telle quelle.

### Wilma Assistant API

- **Marquées `deprecated` par Wildix** : `GET /v2/assistant/connectors`
- **Routes modifiées (3)** :
  - `DELETE /v2/assistant/connectors/{key}/authorize` — paramètre(s) ajouté(s) : `connectorId` ; codes d'erreur : `400`, `403`, `404` → `400`, `403`, `404`, `409`
  - `POST /v2/assistant/connectors/{key}/authorize` — paramètre(s) ajouté(s) : `connectorId` ; codes d'erreur : `400`, `403`, `404` → `400`, `403`, `404`, `409`
  - `POST /v2/assistant/connectors/{key}/authorize/complete` — paramètre(s) ajouté(s) : `connectorId` ; codes d'erreur : `400`, `403`, `404` → `400`, `403`, `404`, `409`

### Wilma Secrets API (Credential Broker)

- **Routes modifiées (6)** :
  - `GET /v2/secrets/connections` — champ(s) ajouté(s) : `account`
  - `GET /v2/secrets/connections/{connectionId}` — champ(s) ajouté(s) : `account`
  - `POST /v2/secrets/connections` — champ(s) ajouté(s) : `account`
  - `POST /v2/secrets/connections/{connectionId}/confirm` — champ(s) ajouté(s) : `account`
  - `POST /v2/secrets/user-connections/{provider}/confirm` — champ(s) ajouté(s) : `account`
  - `PUT /v2/secrets/connections/{connectionId}` — champ(s) ajouté(s) : `account`

## Remarques

- **Webhooks** : section reprise sans modification de la révision précédente.
- Les changements de forme (descriptions, contraintes, renvois à l'annexe) ne sont pas comptés comme des modifications.
