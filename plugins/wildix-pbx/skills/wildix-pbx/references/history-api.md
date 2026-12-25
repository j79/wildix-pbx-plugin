## History API

_OpenAPI: WDA History service — version v2_

**Servers**

- `https://wda.wildix.com` — Production
- `https://wda-stable.wildix.com` — Stable
- `https://wda-stage.wildix.com` — Stage

### Other

#### `GET` `/v2/history/broadcasts/{broadcastDayId}` 🆕

Gets a day of an x-hoppers broadcast by the id of the day.

- operationId: `GetBroadcastDay`
- **Scopes**: `history:GetBroadcastDay`, `history:read`
- **Parameters**
  - `broadcastDayId` (path) — string **(required)** — The id of the broadcast's day: `id` of its record.
  - `company` (query) — string
- **Response 200** (`GetBroadcastDayResponseContent`)
  - `broadcast` — BroadcastRecord **(required)**
    - `id` — string **(required)** — The day of the broadcast: a session id made by wda-flink, the same for every event of the day.
    - `broadcastId` — string **(required)** — The broadcast itself, as the channel of a chat: every day of one broadcast carries the same id.
    - `time` — number **(required)**
    - `company` — string **(required)** _(minLen=3; maxLen=30)_
    - `subject` — string **(required)** — The broadcast's name in the PBX broadcast list.
    - `date` — string **(required)** — The store's date of the day, `yyyy-MM-dd`, in `timeZone`.
    - `timeZone` — string **(required)** — IANA time zone the day was cut by: the zone of the PBX when the day opened. It describes this day and does not change within it.
    - `transcriptionLanguage` — string
    - `pbx` — string
    - `startTime` — number **(required)** — The start of the day's first line; on a day without speech (`hasSpeech` false), the first join counted in the day.
    - `endTime` — number **(required)** — The end of the day's last phrase or announcement. On a day without speech (`hasSpeech` false), the last LEAVE, or the day's close when someone was still in the broadcast then.
    - `duration` — number **(required)**
    - `participants` — array **(required)** — Everyone who was in the broadcast during the day, with the time in it and the time speaking. A member's time in the day is counted up to the day's end.
      - _array of_ `ConferenceAnalyticsRecordParticipant`
        - `jid` — string **(required)**
        - `info` — ConferenceParticipant **(required)**
          - `type` — string **(required)** _(enum: `EXTERNAL`, `EXTERNAL_DIAL_IN`, `PBX`, `PBX_SIP`, `XBS`)_
          - `role` — string _(enum: `CLIENT`, `AGENT`)_
          - `jid` — string — A unique identifier to avoid duplicates if user re-connect from different devices.
          - `name` — string
          - `email` — string
          - `phone` — string
          - `department` — string
          - `company` — string _(minLen=3; maxLen=30)_
          - `pbxSerial` — string
          - `pbxExtension` — string
          - `pbxGroupId` — string
          - `xbsId` — string
          - `license` — string _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
        - `totalDuration` — number **(required)**
        - `totalSpeakDuration` — number **(required)**
        - `joinTime` — number **(required)**
    - `hasSpeech` — boolean — False when nobody on the team spoke during the day, so its lines, if any, are announcements; absent on days stored before it existed, which all had speech.
    - `type` — object **(required)**
- Errors: `400`, `401`, `403`, `404`

#### `GET` `/v2/history/broadcasts/{broadcastDayId}/transcription` 🆕

Gets the transcription of a day of an x-hoppers broadcast.

- operationId: `GetBroadcastDayTranscription`
- **Scopes**: `history:GetBroadcastDayTranscription`, `history:read`
- **Parameters**
  - `broadcastDayId` (path) — string **(required)**
  - `company` (query) — string
- **Response 200** (`GetBroadcastDayTranscriptionResponseContent`)
  - `transcription` — BroadcastTranscriptionRecord **(required)**
    - `id` — string **(required)** — The day of the broadcast: a session id made by wda-flink, the same for every event of the day.
    - `broadcastId` — string **(required)** — The broadcast itself, as the channel of a chat: every day of one broadcast carries the same id.
    - `time` — number **(required)**
    - `company` — string **(required)** _(minLen=3; maxLen=30)_
    - `type` — object **(required)**
    - `transcriptions` — array **(required)** — The words of the day, in the shape of a conference transcription.
      - _array of_ `ConferenceTranscription`
        - `start` — number **(required)**
        - `end` — number **(required)**
        - `chunks` — array **(required)**
          - _array of_ `ConferenceTranscriptionChunk`
            - `id` — string **(required)**
            - `time` — number **(required)**
            - `jid` — string **(required)**
            - `text` — string **(required)**
            - `language` — string
            - `isFinal` — boolean **(required)**
            - `start` — number **(required)**
            - `end` — number **(required)**
            - `sentiment` — string — Sentiment label for a transcription chunk. Shared between calls and conferences. _(enum: `POSITIVE`, `NEGATIVE`, `MIXED`, `NEUTRAL`)_
- Errors: `400`, `401`, `403`, `404`

#### `GET` `/v2/history/broadcasts/{broadcastDayId}/transcription/text` 🆕

Gets the transcription text and chunks of a day of an x-hoppers broadcast.

- operationId: `GetBroadcastDayTranscriptionText`
- **Scopes**: `history:GetBroadcastDayTranscriptionText`, `history:read`
- **Parameters**
  - `broadcastDayId` (path) — string **(required)**
  - `company` (query) — string
- **Response 200** (`GetBroadcastDayTranscriptionTextResponseContent`)
  - `filename` — string **(required)**
  - `text` — string **(required)**
  - `chunks` — array **(required)**
    - _array of_ `TranscriptionTextChunk`
      - `id` — string **(required)**
      - `name` — string **(required)**
      - `text` — string **(required)**
      - `time` — string **(required)**
      - `offset` — number **(required)**
- Errors: `400`, `401`, `403`, `404`

#### `POST` `/v2/history/calls/aggregations` 🆕

Counts the calls of a company by call status, as one total or one bucket per value of groupBy. A call counts once, with the status of the whole call (see CallStatus). Only service tokens are accepted. A request the database cannot finish in time fails with ReportTimeoutException: ask for a shorter period.

- operationId: `ListCallsAggregations`
- **Scopes**: `history:ListCallsAggregations`, `history:read`
- **Parameters**
  - `company` (query) — string — The company whose calls are counted. _(minLen=3; maxLen=30)_
- **Request body** (`application/json` — `ListCallsAggregationsRequestContent`) **(required)**
  - `filter` — CallsFilter **(required)** — Which calls are counted. A call is in the window when its first flow starts in it. The department and extension of a call are the ones of its last flow. An omitted list means no restriction; an empty list is refused.
    - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day; toTime may end the last day early. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400. A period always starts at 00:00 of its first day, in the report's time zone; a start time within the first day is not supported. To report on part of a single day, use a one-day period with toTime.
      - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
      - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
      - `toTime` — string — Time of day the last day (to) ends at, exclusive, HH:MM in timeZone; the days before it stay whole. In the service-conversation reports a conversation of the last day counts only when it entered the service's queue before this time, the moment the window's dates are judged on; in the ListServiceUsers operations the period ends at this time (ServiceUsersFilter.date). Lets a window that includes today be compared with the same span of an earlier one: Monday 00:00 to Thursday 10:15 of this week against the same of the previous week. Omitted or 24:00: the last day is whole. 00:00 is rejected with 400 (send the day before as to), and so is a one-day window whose hourRange starts at or after toTime, which could hold no conversation. In the service-conversation reports, SLOW PATH for the last day only: the earlier days are still answered from the daily rows. _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
      - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
    - `pbx` — string — Serial of the PBX. Absent: every PBX of the company. _(minLen=1)_
    - `directions` — array — Direction of the call: the direction of its first flow. _(minItems=1; maxItems=3)_
      - _array of_ `ConversationDirection`
    - `callStatuses` — array _(minItems=1; maxItems=3)_
      - _array of_ `CallStatus`
    - `departments` — array — Departments, by name: the department of the user that the last flow rang (an inbound or internal flow) or that made it (an outbound flow). "" selects the calls of the "" bucket of groupBy department. _(minItems=1; maxItems=100)_
      - _array of_ `string`
    - `extensions` — array — Users, by extension: the user of the last flow, the same as for departments. "" selects the calls of the "" bucket of groupBy extension. _(minItems=1; maxItems=100)_
      - _array of_ `string`
  - `groupBy` — union — The dimension of the buckets.
    - _oneOf_ — exactly one of:
      - **`department`**
        - `department` — Unit **(required)**
      - **`extension`**
        - `extension` — Unit **(required)**
      - **`direction`**
        - `direction` — Unit **(required)**
      - **`period`**
        - `period` — string **(required)** _(enum: `day`, `week`, `month`)_
- **Response 200** (`ListCallsAggregationsResponseContent`)
  - `counts` — CallStatusCounts **(required)**
    - `calls` — number **(required)** — Every call. A call stored without a status counts here, and in none of the three others.
    - `completed` — number **(required)**
    - `missed` — number **(required)**
    - `corrupted` — number **(required)**
  - `buckets` — array — Set with groupBy: one bucket per value, the largest first. Period buckets come in time order; a period without calls has no bucket.
    - _array of_ `CallsBucket`
      - `key` — string **(required)** — The department name, extension or direction; for a period, its local start as YYYY-MM-DD.
      - `label` — string — The user name of an extension bucket.
      - `counts` — CallStatusCounts **(required)**
        - `calls` — number **(required)** — Every call. A call stored without a status counts here, and in none of the three others.
        - `completed` — number **(required)**
        - `missed` — number **(required)**
        - `corrupted` — number **(required)**
  - `truncated` — boolean — True when there were more than 1000 buckets: the smallest are left out of buckets, but not out of counts.
  - `toTime` — string — The cut of the last day this response applied: filter.date.toTime, HH:MM. Absent when the request sent none or 24:00.
- Errors: `400`, `401`, `403`, `422`

#### `GET` `/v2/history/calls/{callId}/flows/{flowIndex}`

Gets a call by callId and flowIndex.

- operationId: `GetCall`
- **Scopes**: `history:GetCall`, `history:read`
- **Parameters**
  - `callId` (path) — string **(required)**
  - `flowIndex` (path) — number **(required)**
  - `company` (query) — string
  - `user` (query) — string — With a service token: the user on whose behalf the call is read; that user's company must equal `company`, and the call is opened only if that user could open it with their own token (a participant, or the analytics ACL over the participants). Rejected with any other token. _(minLen=12; maxLen=12)_
- **Response 200** (`GetCallResponseContent`)
  - `call` — CallRecord **(required)**
    - `flowIndex` — number **(required)**
    - `startTime` — number **(required)**
    - `endTime` — number **(required)**
    - `connectTime` — number — Duration when the called party's phone rang (Ring Time in UI)
    - `talkTime` — number — Duration of conversation from the moment the call is answered until it ends, excluding hold time
    - `waitTime` — number — Duration spent on IVR, dialplan applications, playback, etc. before the call is answered
    - `queueTime` — number — Duration of call waiting in queue
    - `holdTime` — number — Duration the call was on hold after being answered
    - `duration` — number **(required)** — Total duration = connectTime + waitTime + queueTime + talkTime + holdTime
    - `caller` — CallParticipant
      - `type` — string **(required)** _(enum: `REMOTE`, `LOCAL`)_
      - `phone` — string
      - `name` — string
      - `company` — string _(minLen=3; maxLen=30)_
      - `email` — string
      - `userId` — string
      - `userExtension` — string
      - `userDepartment` — string
      - `groupId` — string
      - `groupName` — string
      - `userAgent` — string
      - `userDevice` — string _(enum: `COLLABORATION_WEB`, `COLLABORATION_IOS`, `COLLABORATION_ANDROID`, `XBEES_WEB`, `XBEES_IOS`, `XBEES_ANDROID`, `WILDIX_PHONE`, `WILDIX_DEVICE`, `VOICEBOT`, `UNKNOWN`, `COLLABORATION7_WEB`, `COLLABORATION7_IOS`, … (+5))_
      - `role` — string **(required)** _(enum: `CLIENT`, `AGENT`)_
      - `license` — string
      - `sipCallId` — string — A unique identifier for the SIP call session used to control the call e.g., answer, hold, transfer, hang up.
      - `publicAddress` — string — Represents a network endpoint consisting of a public IP address and a port number. Example: '123.45.67.89:59317'
      - `privateAddress` — string — Represents a network endpoint consisting of a private IP address and a port number. Example: '172.16.1.2:54003'
      - `location` — string — The location specifies a geographic point using latitude and longitude coordinates. Example 'lat=29.3008&lon=1.7002'
    - `callee` — CallParticipant
      - `type` — string **(required)** _(enum: `REMOTE`, `LOCAL`)_
      - `phone` — string
      - `name` — string
      - `company` — string _(minLen=3; maxLen=30)_
      - `email` — string
      - `userId` — string
      - `userExtension` — string
      - `userDepartment` — string
      - `groupId` — string
      - `groupName` — string
      - `userAgent` — string
      - `userDevice` — string _(enum: `COLLABORATION_WEB`, `COLLABORATION_IOS`, `COLLABORATION_ANDROID`, `XBEES_WEB`, `XBEES_IOS`, `XBEES_ANDROID`, `WILDIX_PHONE`, `WILDIX_DEVICE`, `VOICEBOT`, `UNKNOWN`, `COLLABORATION7_WEB`, `COLLABORATION7_IOS`, … (+5))_
      - `role` — string **(required)** _(enum: `CLIENT`, `AGENT`)_
      - `license` — string
      - `sipCallId` — string — A unique identifier for the SIP call session used to control the call e.g., answer, hold, transfer, hang up.
      - `publicAddress` — string — Represents a network endpoint consisting of a public IP address and a port number. Example: '123.45.67.89:59317'
      - `privateAddress` — string — Represents a network endpoint consisting of a private IP address and a port number. Example: '172.16.1.2:54003'
      - `location` — string — The location specifies a geographic point using latitude and longitude coordinates. Example 'lat=29.3008&lon=1.7002'
    - `service` — string
    - `serviceNumber` — string
    - `destination` — string
    - `direction` — string _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`, `UNDEFINED`)_
    - `trunkName` — string
    - `trunkDirection` — string
    - `queueName` — string
    - `queueId` — string
    - `queuePosition` — number — Position of the call in the queue (1-based). Updated from consume events and emitted on live progress and record flows.
    - `tags` — array
      - _array of_ `string`
    - `flags` — array
      - _array of_ `string`
    - `callerMos` — string
    - `calleeMos` — string
    - `xhoppersConfId` — string
    - `recordings` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
      - _array of_ `string`
    - `recordingsData` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
      - _array of_ `CallFlowRecording`
        - `fileName` — string **(required)**
        - `start` — number **(required)**
        - `end` — number **(required)**
        - `owner` — string **(required)** _(enum: `callee`, `caller`, `system`)_
        - `url` — string **(required)**
        - `pauses` — array **(required)**
          - _array of_ `CallRecordPause`
            - `start` — number
            - `end` — number
            - `reason` — string _(enum: `pause`, `hold`)_
    - `mergeWith` — string
    - `splitReason` — string
    - `splitTransferType` — string
    - `consultationOf` — string — The call that this call is a consultation for, as a PBX LinkedID without the company prefix. Present on the flow that rings the target of an attended transfer; absent on other flows and other calls.
    - `remotePhone` — string
    - `remotePhoneCountryCode` — number
    - `remotePhoneCountryCodeStr` — string
    - `remotePhoneLocation` — string
    - `callStatus` — string _(enum: `COMPLETED`, `MISSED`)_
    - `transcriptionStatus` — string _(enum: `AVAILABLE`, `POST_TRANSCRIPTION`, `UNAVAILABLE`)_
    - `transcriptionLanguage` — string
    - `transcriptionSeconds` — number
    - `annotationsStatus` — string _(enum: `AVAILABLE`, `UNAVAILABLE`)_
    - `annotationsByKey` — AnnotationsMap — The newest annotation per `AnnotationKey`: the current value of everything the conversation tracks, without reading the history. Keyed annotations only — a one-off annotation appears solely in `annotations`.
      - _map of_ `Annotation`
        - `id` — string **(required)** — Identity of this emission. Annotations are applied once per id: re-sending one already recorded on the conversation is ignored.
        - `time` — number **(required)**
        - `key` — string — Identity of the value, when the annotation is one reading of something that changes over the conversation. See AnnotationKey. _(pattern=^[a-z0-9][a-z0-9_.-]*$; maxLen=100)_
        - `payload` — union **(required)**
          - _oneOf_ — exactly one of:
            - **`tag`**
              - `tag` — string **(required)** _(maxLen=50)_
            - **`text`**
              - `text` — string **(required)** _(maxLen=4096)_
            - **`variables`**
              - `variables` — AnnotationVariablesValue **(required)** — Capability variable values captured for an annotation. Runtime services enforce serialized payload size limits.
                - _(nesting depth limit — see `AnnotationVariablesValue` in the Schemas appendix)_
            - **`result`**
              - `result` — AnnotationResultValue **(required)** — Tool result captured for an annotation. Runtime services enforce serialized payload size limits.
                - _(nesting depth limit — see `AnnotationResultValue` in the Schemas appendix)_
            - **`metric`**
              - `metric` — AnnotationMetricValue **(required)** — A named value observed during the conversation, and the reading it replaces — a CSAT score, a talk ratio, the outcome of an evaluation. Emitted with an `AnnotationKey`, which is what makes the newest reading addressable in `annotationsByKey` while the series stays in `annotations`. Runtime services enforce serialized payload size limits.
                - _(nesting depth limit — see `AnnotationMetricValue` in the Schemas appendix)_
        - `source` — AnnotationSource **(required)** — Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape.
          - `type` — string **(required)** _(enum: `chatbot`, `voicebot`, `user`, `system`, `copilot`)_
          - `id` — string — Stable identifier of the producer (e.g. tool id, user id, copilot session id).
          - `name` — string — Human-readable name of the producer (e.g. tool name, user display name).
    - `attachment` — string — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
    - `attachmentType` — string _(enum: `VOICEMAIL`, `FAX`)_
    - `attachmentDestinations` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
      - _array of_ `CallFlowAttachmentDestination`
        - `phone` — string
        - `name` — string
        - `email` — string
        - `userId` — string
        - `userExtension` — string
        - `userDepartment` — string
        - `groupId` — string
        - `groupName` — string
    - `attachments` — array
      - _array of_ `CallFlowAttachment`
        - _oneOf_ — exactly one of:
          - **`recording`**
            - `recording` — CallFlowRecording **(required)**
              - `fileName` — string **(required)**
              - `start` — number **(required)**
              - `end` — number **(required)**
              - `owner` — string **(required)** _(enum: `callee`, `caller`, `system`)_
              - `url` — string **(required)**
              - `pauses` — array **(required)**
                - _(nesting depth limit — see `CallRecordPause` in the Schemas appendix)_
          - **`fax`**
            - `fax` — CallFlowFax **(required)**
              - `url` — string **(required)**
              - `status` — string _(enum: `ok`, `error`)_
              - `destinations` — array
                - _(nesting depth limit — see `CallFlowAttachmentDestination` in the Schemas appendix)_
              - `owner` — string _(enum: `callee`, `caller`, `system`)_
              - `error` — string — Text with the reason for the error in case of unsuccessful fax delivery
          - **`voicemail`**
            - `voicemail` — CallFlowVoicemail **(required)**
              - `url` — string **(required)**
              - `destinations` — array
                - _(nesting depth limit — see `CallFlowAttachmentDestination` in the Schemas appendix)_
              - `owner` — string _(enum: `callee`, `caller`, `system`)_
    - `notifications` — CallFlowNotifications
      - `destinations` — array
        - _array of_ `CallFlowAttachmentDestination`
          - `phone` — string
          - `name` — string
          - `email` — string
          - `userId` — string
          - `userExtension` — string
          - `userDepartment` — string
          - `groupId` — string
          - `groupName` — string
      - `type` — array
        - _array of_ `string`
    - `id` — string **(required)**
    - `pbx` — string **(required)**
    - `time` — number **(required)**
    - `company` — string **(required)** _(minLen=3; maxLen=30)_
    - `licenses` — array **(required)**
      - _array of_ `License`
    - `type` — object **(required)**
    - `callStatusForCallee` — string _(enum: `ANSWERED`, `ANSWERED_LATER`, `MISSED`, `MISSED_LATER`, `VOICEMAIL_DUPLICATE`, `PENDING`)_
- Errors: `400`, `401`, `403`, `404`

#### `PUT` `/v2/history/calls/{callId}/flows/{flowIndex}`

Updates a call by callId and flowIndex. Allows modifying call metadata such as tags.

- operationId: `UpdateCall`
- **Scopes**: `history:UpdateCall`
- **Parameters**
  - `callId` (path) — string **(required)**
  - `flowIndex` (path) — number **(required)**
  - `company` (query) — string — The unique identifier of the tenant when a service token is used. _(minLen=3; maxLen=30)_
- **Request body** (`application/json` — `UpdateCallRequestContent`)
  - `tags` — array
    - _array of_ `string`
- **Response 200** (`UpdateCallResponseContent`)
  - `call` — CallRecord **(required)**
    - `flowIndex` — number **(required)**
    - `startTime` — number **(required)**
    - `endTime` — number **(required)**
    - `connectTime` — number — Duration when the called party's phone rang (Ring Time in UI)
    - `talkTime` — number — Duration of conversation from the moment the call is answered until it ends, excluding hold time
    - `waitTime` — number — Duration spent on IVR, dialplan applications, playback, etc. before the call is answered
    - `queueTime` — number — Duration of call waiting in queue
    - `holdTime` — number — Duration the call was on hold after being answered
    - `duration` — number **(required)** — Total duration = connectTime + waitTime + queueTime + talkTime + holdTime
    - `caller` — CallParticipant
      - `type` — string **(required)** _(enum: `REMOTE`, `LOCAL`)_
      - `phone` — string
      - `name` — string
      - `company` — string _(minLen=3; maxLen=30)_
      - `email` — string
      - `userId` — string
      - `userExtension` — string
      - `userDepartment` — string
      - `groupId` — string
      - `groupName` — string
      - `userAgent` — string
      - `userDevice` — string _(enum: `COLLABORATION_WEB`, `COLLABORATION_IOS`, `COLLABORATION_ANDROID`, `XBEES_WEB`, `XBEES_IOS`, `XBEES_ANDROID`, `WILDIX_PHONE`, `WILDIX_DEVICE`, `VOICEBOT`, `UNKNOWN`, `COLLABORATION7_WEB`, `COLLABORATION7_IOS`, … (+5))_
      - `role` — string **(required)** _(enum: `CLIENT`, `AGENT`)_
      - `license` — string
      - `sipCallId` — string — A unique identifier for the SIP call session used to control the call e.g., answer, hold, transfer, hang up.
      - `publicAddress` — string — Represents a network endpoint consisting of a public IP address and a port number. Example: '123.45.67.89:59317'
      - `privateAddress` — string — Represents a network endpoint consisting of a private IP address and a port number. Example: '172.16.1.2:54003'
      - `location` — string — The location specifies a geographic point using latitude and longitude coordinates. Example 'lat=29.3008&lon=1.7002'
    - `callee` — CallParticipant
      - `type` — string **(required)** _(enum: `REMOTE`, `LOCAL`)_
      - `phone` — string
      - `name` — string
      - `company` — string _(minLen=3; maxLen=30)_
      - `email` — string
      - `userId` — string
      - `userExtension` — string
      - `userDepartment` — string
      - `groupId` — string
      - `groupName` — string
      - `userAgent` — string
      - `userDevice` — string _(enum: `COLLABORATION_WEB`, `COLLABORATION_IOS`, `COLLABORATION_ANDROID`, `XBEES_WEB`, `XBEES_IOS`, `XBEES_ANDROID`, `WILDIX_PHONE`, `WILDIX_DEVICE`, `VOICEBOT`, `UNKNOWN`, `COLLABORATION7_WEB`, `COLLABORATION7_IOS`, … (+5))_
      - `role` — string **(required)** _(enum: `CLIENT`, `AGENT`)_
      - `license` — string
      - `sipCallId` — string — A unique identifier for the SIP call session used to control the call e.g., answer, hold, transfer, hang up.
      - `publicAddress` — string — Represents a network endpoint consisting of a public IP address and a port number. Example: '123.45.67.89:59317'
      - `privateAddress` — string — Represents a network endpoint consisting of a private IP address and a port number. Example: '172.16.1.2:54003'
      - `location` — string — The location specifies a geographic point using latitude and longitude coordinates. Example 'lat=29.3008&lon=1.7002'
    - `service` — string
    - `serviceNumber` — string
    - `destination` — string
    - `direction` — string _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`, `UNDEFINED`)_
    - `trunkName` — string
    - `trunkDirection` — string
    - `queueName` — string
    - `queueId` — string
    - `queuePosition` — number — Position of the call in the queue (1-based). Updated from consume events and emitted on live progress and record flows.
    - `tags` — array
      - _array of_ `string`
    - `flags` — array
      - _array of_ `string`
    - `callerMos` — string
    - `calleeMos` — string
    - `xhoppersConfId` — string
    - `recordings` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
      - _array of_ `string`
    - `recordingsData` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
      - _array of_ `CallFlowRecording`
        - `fileName` — string **(required)**
        - `start` — number **(required)**
        - `end` — number **(required)**
        - `owner` — string **(required)** _(enum: `callee`, `caller`, `system`)_
        - `url` — string **(required)**
        - `pauses` — array **(required)**
          - _array of_ `CallRecordPause`
            - `start` — number
            - `end` — number
            - `reason` — string _(enum: `pause`, `hold`)_
    - `mergeWith` — string
    - `splitReason` — string
    - `splitTransferType` — string
    - `consultationOf` — string — The call that this call is a consultation for, as a PBX LinkedID without the company prefix. Present on the flow that rings the target of an attended transfer; absent on other flows and other calls.
    - `remotePhone` — string
    - `remotePhoneCountryCode` — number
    - `remotePhoneCountryCodeStr` — string
    - `remotePhoneLocation` — string
    - `callStatus` — string _(enum: `COMPLETED`, `MISSED`)_
    - `transcriptionStatus` — string _(enum: `AVAILABLE`, `POST_TRANSCRIPTION`, `UNAVAILABLE`)_
    - `transcriptionLanguage` — string
    - `transcriptionSeconds` — number
    - `annotationsStatus` — string _(enum: `AVAILABLE`, `UNAVAILABLE`)_
    - `annotationsByKey` — AnnotationsMap — The newest annotation per `AnnotationKey`: the current value of everything the conversation tracks, without reading the history. Keyed annotations only — a one-off annotation appears solely in `annotations`.
      - _map of_ `Annotation`
        - `id` — string **(required)** — Identity of this emission. Annotations are applied once per id: re-sending one already recorded on the conversation is ignored.
        - `time` — number **(required)**
        - `key` — string — Identity of the value, when the annotation is one reading of something that changes over the conversation. See AnnotationKey. _(pattern=^[a-z0-9][a-z0-9_.-]*$; maxLen=100)_
        - `payload` — union **(required)**
          - _oneOf_ — exactly one of:
            - **`tag`**
              - `tag` — string **(required)** _(maxLen=50)_
            - **`text`**
              - `text` — string **(required)** _(maxLen=4096)_
            - **`variables`**
              - `variables` — AnnotationVariablesValue **(required)** — Capability variable values captured for an annotation. Runtime services enforce serialized payload size limits.
                - _(nesting depth limit — see `AnnotationVariablesValue` in the Schemas appendix)_
            - **`result`**
              - `result` — AnnotationResultValue **(required)** — Tool result captured for an annotation. Runtime services enforce serialized payload size limits.
                - _(nesting depth limit — see `AnnotationResultValue` in the Schemas appendix)_
            - **`metric`**
              - `metric` — AnnotationMetricValue **(required)** — A named value observed during the conversation, and the reading it replaces — a CSAT score, a talk ratio, the outcome of an evaluation. Emitted with an `AnnotationKey`, which is what makes the newest reading addressable in `annotationsByKey` while the series stays in `annotations`. Runtime services enforce serialized payload size limits.
                - _(nesting depth limit — see `AnnotationMetricValue` in the Schemas appendix)_
        - `source` — AnnotationSource **(required)** — Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape.
          - `type` — string **(required)** _(enum: `chatbot`, `voicebot`, `user`, `system`, `copilot`)_
          - `id` — string — Stable identifier of the producer (e.g. tool id, user id, copilot session id).
          - `name` — string — Human-readable name of the producer (e.g. tool name, user display name).
    - `attachment` — string — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
    - `attachmentType` — string _(enum: `VOICEMAIL`, `FAX`)_
    - `attachmentDestinations` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
      - _array of_ `CallFlowAttachmentDestination`
        - `phone` — string
        - `name` — string
        - `email` — string
        - `userId` — string
        - `userExtension` — string
        - `userDepartment` — string
        - `groupId` — string
        - `groupName` — string
    - `attachments` — array
      - _array of_ `CallFlowAttachment`
        - _oneOf_ — exactly one of:
          - **`recording`**
            - `recording` — CallFlowRecording **(required)**
              - `fileName` — string **(required)**
              - `start` — number **(required)**
              - `end` — number **(required)**
              - `owner` — string **(required)** _(enum: `callee`, `caller`, `system`)_
              - `url` — string **(required)**
              - `pauses` — array **(required)**
                - _(nesting depth limit — see `CallRecordPause` in the Schemas appendix)_
          - **`fax`**
            - `fax` — CallFlowFax **(required)**
              - `url` — string **(required)**
              - `status` — string _(enum: `ok`, `error`)_
              - `destinations` — array
                - _(nesting depth limit — see `CallFlowAttachmentDestination` in the Schemas appendix)_
              - `owner` — string _(enum: `callee`, `caller`, `system`)_
              - `error` — string — Text with the reason for the error in case of unsuccessful fax delivery
          - **`voicemail`**
            - `voicemail` — CallFlowVoicemail **(required)**
              - `url` — string **(required)**
              - `destinations` — array
                - _(nesting depth limit — see `CallFlowAttachmentDestination` in the Schemas appendix)_
              - `owner` — string _(enum: `callee`, `caller`, `system`)_
    - `notifications` — CallFlowNotifications
      - `destinations` — array
        - _array of_ `CallFlowAttachmentDestination`
          - `phone` — string
          - `name` — string
          - `email` — string
          - `userId` — string
          - `userExtension` — string
          - `userDepartment` — string
          - `groupId` — string
          - `groupName` — string
      - `type` — array
        - _array of_ `string`
    - `id` — string **(required)**
    - `pbx` — string **(required)**
    - `time` — number **(required)**
    - `company` — string **(required)** _(minLen=3; maxLen=30)_
    - `licenses` — array **(required)**
      - _array of_ `License`
    - `type` — object **(required)**
    - `callStatusForCallee` — string _(enum: `ANSWERED`, `ANSWERED_LATER`, `MISSED`, `MISSED_LATER`, `VOICEMAIL_DUPLICATE`, `PENDING`)_
- Errors: `400`, `401`, `403`, `404`

#### `GET` `/v2/history/calls/{callId}/flows/{flowIndex}/annotations`

Gets annotations for a call by callId and flowIndex.

- operationId: `GetCallAnnotations`
- **Scopes**: `history:GetCallAnnotations`, `history:read`
- **Parameters**
  - `callId` (path) — string **(required)**
  - `flowIndex` (path) — number **(required)**
  - `company` (query) — string
- **Response 200** (`GetCallAnnotationsResponseContent`)
  - `annotations` — CallAnnotationsRecord **(required)**
    - `id` — string **(required)**
    - `pbx` — string **(required)**
    - `time` — number **(required)**
    - `company` — string **(required)** _(minLen=3; maxLen=30)_
    - `licenses` — array **(required)**
      - _array of_ `License`
    - `type` — object **(required)**
    - `flowIndex` — number **(required)**
    - `flowStartTime` — number **(required)**
    - `callStartTime` — number **(required)**
    - `annotations` — array **(required)** — Every annotation recorded on the conversation, oldest first — the history of what was observed, superseded readings of a keyed value included. _(maxItems=250)_
      - _array of_ `Annotation`
        - `id` — string **(required)** — Identity of this emission. Annotations are applied once per id: re-sending one already recorded on the conversation is ignored.
        - `time` — number **(required)**
        - `key` — string — Identity of the value, when the annotation is one reading of something that changes over the conversation. See AnnotationKey. _(pattern=^[a-z0-9][a-z0-9_.-]*$; maxLen=100)_
        - `payload` — union **(required)**
          - _oneOf_ — exactly one of:
            - **`tag`**
              - `tag` — string **(required)** _(maxLen=50)_
            - **`text`**
              - `text` — string **(required)** _(maxLen=4096)_
            - **`variables`**
              - `variables` — AnnotationVariablesValue **(required)** — Capability variable values captured for an annotation. Runtime services enforce serialized payload size limits.
                - _(nesting depth limit — see `AnnotationVariablesValue` in the Schemas appendix)_
            - **`result`**
              - `result` — AnnotationResultValue **(required)** — Tool result captured for an annotation. Runtime services enforce serialized payload size limits.
                - _(nesting depth limit — see `AnnotationResultValue` in the Schemas appendix)_
            - **`metric`**
              - `metric` — AnnotationMetricValue **(required)** — A named value observed during the conversation, and the reading it replaces — a CSAT score, a talk ratio, the outcome of an evaluation. Emitted with an `AnnotationKey`, which is what makes the newest reading addressable in `annotationsByKey` while the series stays in `annotations`. Runtime services enforce serialized payload size limits.
                - _(nesting depth limit — see `AnnotationMetricValue` in the Schemas appendix)_
        - `source` — AnnotationSource **(required)** — Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape.
          - `type` — string **(required)** _(enum: `chatbot`, `voicebot`, `user`, `system`, `copilot`)_
          - `id` — string — Stable identifier of the producer (e.g. tool id, user id, copilot session id).
          - `name` — string — Human-readable name of the producer (e.g. tool name, user display name).
- Errors: `400`, `401`, `403`, `404`

#### `GET` `/v2/history/calls/{callId}/flows/{flowIndex}/transcription`

Gets the transcription for a call by callId and flowIndex.

- operationId: `GetCallTranscription`
- **Scopes**: `history:GetCallTranscription`, `history:read`
- **Parameters**
  - `callId` (path) — string **(required)**
  - `flowIndex` (path) — number **(required)**
  - `company` (query) — string
- **Response 200** (`GetCallTranscriptionResponseContent`)
  - `transcription` — CallTranscriptionRecord **(required)**
    - `id` — string **(required)**
    - `pbx` — string **(required)**
    - `time` — number **(required)**
    - `company` — string **(required)** _(minLen=3; maxLen=30)_
    - `licenses` — array **(required)**
      - _array of_ `License`
    - `type` — object **(required)**
    - `flowIndex` — number **(required)**
    - `flowStartTime` — number **(required)**
    - `callStartTime` — number **(required)**
    - `chunks` — array **(required)**
      - _array of_ `CallTranscriptionChunk`
        - `id` — string **(required)**
        - `time` — number **(required)**
        - `speaker` — string **(required)** _(enum: `callee`, `caller`)_
        - `text` — string **(required)**
        - `language` — string
        - `isFinal` — boolean **(required)**
        - `start` — number **(required)**
        - `end` — number **(required)**
        - `confidence` — number — Transcription confidence score (accuracy level) in range from 0.0 to 1.0. Value -1.0 indicates confidence is unavailable. _(format=double; min=-1; max=1)_
        - `sentiment` — string — Sentiment label for a transcription chunk. Shared between calls and conferences. _(enum: `POSITIVE`, `NEGATIVE`, `MIXED`, `NEUTRAL`)_
  - `interaction` — CallTranscriptionInteractionRecord
    - `talkRatio` — number — Percentage of the call duration during which the agent was speaking.
    - `wordsPerMinute` — number — Average words per minute spoken by the agent during their speaking time.
    - `interruptions` — number — Number of times the agent interrupted another participant during the conversation.
    - `patience` — number — Average time in seconds the agent waited after another participant finished speaking before responding. _(format=float)_
    - `longestMonologue` — number — Duration in seconds of the agent's longest uninterrupted monologue.
    - `longestCustomerStory` — number — Duration in seconds of another participant’s longest uninterrupted story or response.
    - `participants` — array — Detailed statistics for each call participant.
      - _array of_ `CallTranscriptionInteractionParticipantRecord`
        - `speaker` — string **(required)** _(enum: `callee`, `caller`)_
        - `wordsPerMinute` — number — Average words per minute spoken by the participant during the call.
        - `talkRatio` — number — Percentage of the call duration during which the participant was speaking.
        - `interruptions` — array — List of interruptions where this participant was interrupted during the conversation.
          - _array of_ `CallTranscriptionInterruption`
            - `time` — number **(required)** — Time in milliseconds from the start of the call (e.g., flowStartTime) when the interruption occurred.
            - `chunks` — array **(required)** — IDs of the chunks involved in the interruption — including the interrupting speaker and the chunk that was interrupted.
              - _array of_ `string`
- Errors: `400`, `401`, `403`, `404`

#### `GET` `/v2/history/calls/{callId}/flows/{flowIndex}/transcription/text`

Gets the transcription text and chunks for a call by callId and flowIndex.

- operationId: `GetCallTranscriptionText`
- **Scopes**: `history:GetCallTranscriptionText`, `history:read`
- **Parameters**
  - `callId` (path) — string **(required)**
  - `flowIndex` (path) — number **(required)**
  - `company` (query) — string
- **Response 200** (`GetCallTranscriptionTextResponseContent`)
  - `filename` — string **(required)**
  - `text` — string **(required)**
  - `chunks` — array **(required)**
    - _array of_ `TranscriptionTextChunk`
      - `id` — string **(required)**
      - `name` — string **(required)**
      - `text` — string **(required)**
      - `time` — string **(required)**
      - `offset` — number **(required)**
- Errors: `400`, `401`, `403`, `404`

#### `GET` `/v2/history/chats/{chatId}`

Gets a chat by chatId.

- operationId: `GetChat`
- **Scopes**: `history:GetChat`, `history:read`
- **Parameters**
  - `chatId` (path) — string **(required)** — A unique identifier that distinguishes each chat session within a channel.
  - `company` (query) — string _(minLen=3; maxLen=30)_
- **Response 200** (`GetChatResponseContent`)
  - `chat` — ChatRecord **(required)**
    - `id` — string — A unique identifier of the chat session (a WDA chat-session id, not an x-bees Stream channel id). For chats started by a message it is a UUID derived from the channel and the session start time; for a session started by CHAT.NEW it is the source event id, `<type>:<channelId>`.
    - `chatId` — string — A unique identifier that distinguishes each chat session within a channel. Equal to `id` for sessions started by a message.
    - `time` — number **(required)**
    - `company` — string **(required)** _(minLen=3; maxLen=30)_
    - `pbx` — string
    - `startTime` — number **(required)**
    - `endTime` — number **(required)**
    - `waitTime` — number
    - `duration` — number **(required)**
    - `direction` — string **(required)** _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`)_
    - `subject` — string
    - `service` — string
    - `serviceTitle` — string
    - `tags` — array
      - _array of_ `ChatTag`
    - `channel` — Channel **(required)**
      - `subject` — string
      - `description` — string
      - `picture` — string — Picture URL
      - `pictureColor` — string — Picture dominant color represented by a hex value.
      - `access` — string _(enum: `private`, `company`, `public`)_
      - `company` — string
      - `context` — ChannelContext
        - `source` — string _(enum: `kite`)_
        - `target` — string
        - `events` — array
          - _array of_ `ChannelContextEvent`
            - `id` — string
            - `owner` — string
            - `start` — string
            - `end` — string
            - `summary` — string
            - `attendees` — array
              - _(nesting depth limit — see `ChannelContextEventAttendee` in the Schemas appendix)_
        - `ptt` — ChannelContextPushToTalk
          - `broadcastId` — string — A unique identifier of x-hoppers broadcast conference. If present x-hoppers application will use broadcast and push-to-talk functionality for the channel.
      - `kite` — boolean
      - `kiteTarget` — string
      - `kiteVariant` — string
      - `kiteAssign` — string
      - `kiteServiceName` — string
      - `kiteDefaultSubject` — string
      - `service` — string
      - `serviceTitle` — string
      - `serviceRecipient` — string
      - `assignee` — User
        - `id` — string **(required)** _(minLen=12; maxLen=12)_
        - `name` — string
        - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
        - `phone` — string
        - `picture` — string
        - `locale` — string
        - `timeZone` — string
        - `company` — string
        - `bot` — boolean
        - `pbxDomain` — string
        - `pbxPort` — string
        - `pbxExtension` — string
        - `pbxSerial` — string
        - `pbxUserId` — string
        - `pbxGroupId` — string
        - `createdAt` — string
        - `updatedAt` — string
      - `telephony` — boolean
      - `sms` — boolean
      - `mms` — boolean
      - `whatsapp` — boolean
      - `whatsappStatus` — string _(enum: `24h_channel_closed`)_
      - `messagingChannel` — string — A customer messaging channel that reaches x-bees through classound and is not SMS or WhatsApp. One discriminator instead of a boolean per channel, so a new channel adds a member here and not a set of channel fields. An Instagram conversation, like a Messenger one, is not a telephony channel, and its customer id is the Instagram Scoped ID. An RCS conversation is not a telephony channel, and its customer id is the person's phone number. _(enum: `messenger`, `instagram`, `rcs`)_
      - `messagingStatus` — string — Set when classound refused a reply because the person's messaging window is closed (a 409 on the send). Unset by the next inbound message, which is the only thing that reopens the window. _(enum: `window_closed`)_
      - `messagingSenderId` — string
      - `messagingReplyUntil` — number
      - `broadcast` — boolean
      - `external` — boolean
      - `autoRecord` — boolean
      - `autoTranscribe` — boolean — Indicates if a conference in the channel starts transcription automatically. When absent, clients follow autoRecord, which used to start both recording and transcription.
      - `transcriptionLanguage` — string
      - `wizyGuestViewOnly` — boolean
      - `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
      - `channelType` — string **(required)** _(enum: `direct`, `group`)_
      - `memberCount` — number **(required)**
      - `createdAt` — string **(required)**
      - `createdBy` — string **(required)**
      - `updatedAt` — string
    - `status` — string _(enum: `WAITFIRSTREPLY`, `WAITREPLYFROMGUEST`, `WAITREPLYFROMAGENT`, `COMPLETED`, `MISSED`)_
    - `participants` — array **(required)**
      - _array of_ `ChatParticipant`
        - `id` — string **(required)**
        - `info` — ChatParticipantInfo **(required)**
          - `id` — string **(required)** _(minLen=12; maxLen=12)_
          - `name` — string
          - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
          - `phone` — string
          - `picture` — string
          - `locale` — string
          - `timeZone` — string
          - `company` — string
          - `bot` — boolean
          - `pbxDomain` — string
          - `pbxPort` — string
          - `pbxExtension` — string
          - `pbxSerial` — string
          - `pbxUserId` — string
          - `pbxGroupId` — string
          - `createdAt` — string
          - `updatedAt` — string
          - `type` — string **(required)** _(enum: `REMOTE`, `LOCAL`)_
          - `role` — string **(required)** _(enum: `CLIENT`, `AGENT`)_
    - `annotationsStatus` — string _(enum: `AVAILABLE`, `UNAVAILABLE`)_
    - `annotationsByKey` — AnnotationsMap — The newest annotation per `AnnotationKey`: the current value of everything the conversation tracks, without reading the history. Keyed annotations only — a one-off annotation appears solely in `annotations`.
      - _map of_ `Annotation`
        - `id` — string **(required)** — Identity of this emission. Annotations are applied once per id: re-sending one already recorded on the conversation is ignored.
        - `time` — number **(required)**
        - `key` — string — Identity of the value, when the annotation is one reading of something that changes over the conversation. See AnnotationKey. _(pattern=^[a-z0-9][a-z0-9_.-]*$; maxLen=100)_
        - `payload` — union **(required)**
          - _oneOf_ — exactly one of:
            - **`tag`**
              - `tag` — string **(required)** _(maxLen=50)_
            - **`text`**
              - `text` — string **(required)** _(maxLen=4096)_
            - **`variables`**
              - `variables` — AnnotationVariablesValue **(required)** — Capability variable values captured for an annotation. Runtime services enforce serialized payload size limits.
                - _(nesting depth limit — see `AnnotationVariablesValue` in the Schemas appendix)_
            - **`result`**
              - `result` — AnnotationResultValue **(required)** — Tool result captured for an annotation. Runtime services enforce serialized payload size limits.
                - _(nesting depth limit — see `AnnotationResultValue` in the Schemas appendix)_
            - **`metric`**
              - `metric` — AnnotationMetricValue **(required)** — A named value observed during the conversation, and the reading it replaces — a CSAT score, a talk ratio, the outcome of an evaluation. Emitted with an `AnnotationKey`, which is what makes the newest reading addressable in `annotationsByKey` while the series stays in `annotations`. Runtime services enforce serialized payload size limits.
                - _(nesting depth limit — see `AnnotationMetricValue` in the Schemas appendix)_
        - `source` — AnnotationSource **(required)** — Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape.
          - `type` — string **(required)** _(enum: `chatbot`, `voicebot`, `user`, `system`, `copilot`)_
          - `id` — string — Stable identifier of the producer (e.g. tool id, user id, copilot session id).
          - `name` — string — Human-readable name of the producer (e.g. tool name, user display name).
    - `type` — object **(required)**
- Errors: `400`, `401`, `403`, `404`

#### `GET` `/v2/history/chats/{chatId}/annotations`

Gets annotations for a chat by chatId.

- operationId: `GetChatAnnotations`
- **Scopes**: `history:GetChatAnnotations`, `history:read`
- **Parameters**
  - `chatId` (path) — string **(required)** — A unique identifier that distinguishes each chat session within a channel.
  - `company` (query) — string _(minLen=3; maxLen=30)_
- **Response 200** (`GetChatAnnotationsResponseContent`)
  - `annotations` — ChatAnnotationsRecord **(required)**
    - `id` — string — A unique identifier of the chat session (a WDA chat-session id, not an x-bees Stream channel id). For chats started by a message it is a UUID derived from the channel and the session start time; for a session started by CHAT.NEW it is the source event id, `<type>:<channelId>`.
    - `chatId` — string — A unique identifier that distinguishes each chat session within a channel. Equal to `id` for sessions started by a message.
    - `time` — number **(required)**
    - `company` — string **(required)** _(minLen=3; maxLen=30)_
    - `type` — object **(required)**
    - `annotations` — array **(required)** — Every annotation recorded on the conversation, oldest first — the history of what was observed, superseded readings of a keyed value included. _(maxItems=250)_
      - _array of_ `Annotation`
        - `id` — string **(required)** — Identity of this emission. Annotations are applied once per id: re-sending one already recorded on the conversation is ignored.
        - `time` — number **(required)**
        - `key` — string — Identity of the value, when the annotation is one reading of something that changes over the conversation. See AnnotationKey. _(pattern=^[a-z0-9][a-z0-9_.-]*$; maxLen=100)_
        - `payload` — union **(required)**
          - _oneOf_ — exactly one of:
            - **`tag`**
              - `tag` — string **(required)** _(maxLen=50)_
            - **`text`**
              - `text` — string **(required)** _(maxLen=4096)_
            - **`variables`**
              - `variables` — AnnotationVariablesValue **(required)** — Capability variable values captured for an annotation. Runtime services enforce serialized payload size limits.
                - _(nesting depth limit — see `AnnotationVariablesValue` in the Schemas appendix)_
            - **`result`**
              - `result` — AnnotationResultValue **(required)** — Tool result captured for an annotation. Runtime services enforce serialized payload size limits.
                - _(nesting depth limit — see `AnnotationResultValue` in the Schemas appendix)_
            - **`metric`**
              - `metric` — AnnotationMetricValue **(required)** — A named value observed during the conversation, and the reading it replaces — a CSAT score, a talk ratio, the outcome of an evaluation. Emitted with an `AnnotationKey`, which is what makes the newest reading addressable in `annotationsByKey` while the series stays in `annotations`. Runtime services enforce serialized payload size limits.
                - _(nesting depth limit — see `AnnotationMetricValue` in the Schemas appendix)_
        - `source` — AnnotationSource **(required)** — Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape.
          - `type` — string **(required)** _(enum: `chatbot`, `voicebot`, `user`, `system`, `copilot`)_
          - `id` — string — Stable identifier of the producer (e.g. tool id, user id, copilot session id).
          - `name` — string — Human-readable name of the producer (e.g. tool name, user display name).
- Errors: `400`, `401`, `403`, `404`

#### `GET` `/v2/history/chats/{chatId}/transcription`

Gets the transcription for a chat by chatId.

- operationId: `GetChatTranscription`
- **Scopes**: `history:GetChatTranscription`, `history:read`
- **Parameters**
  - `chatId` (path) — string **(required)** — A unique identifier that distinguishes each chat session within a channel.
  - `company` (query) — string _(minLen=3; maxLen=30)_
- **Response 200** (`GetChatTranscriptionResponseContent`)
  - `transcription` — ChatTranscriptionRecord **(required)**
    - `id` — string — A unique identifier of the chat session (a WDA chat-session id, not an x-bees Stream channel id). For chats started by a message it is a UUID derived from the channel and the session start time; for a session started by CHAT.NEW it is the source event id, `<type>:<channelId>`.
    - `chatId` — string — A unique identifier that distinguishes each chat session within a channel. Equal to `id` for sessions started by a message.
    - `time` — number **(required)**
    - `company` — string **(required)** _(minLen=3; maxLen=30)_
    - `type` — object **(required)**
    - `messages` — array **(required)**
      - _array of_ `Message`
        - `text` — string _(minLen=1; maxLen=5000)_
        - `elements` — array
          - _array of_ `Element`
            - _oneOf_ — exactly one of:
              - **`template`**
                - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
              - **`actions`**
                - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
              - **`wilma`**
                - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - `attachments` — array
          - _array of_ `MessageAttachment`
            - `id` — string **(required)**
            - `fsId` — string **(required)** — This *is* documentation about the field. Describe here what fsId and how to get it.
            - `mime` — string
            - `name` — string **(required)**
            - `size` — number **(required)**
            - `width` — number
            - `height` — number
            - `thumbnail` — string
        - `quote` — MessageQuote
          - `messageId` — string **(required)** _(minLen=32; maxLen=32)_
          - `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
          - `user` — User **(required)**
            - `id` — string **(required)** _(minLen=12; maxLen=12)_
            - `name` — string
            - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
            - `phone` — string
            - `picture` — string
            - `locale` — string
            - `timeZone` — string
            - `company` — string
            - `bot` — boolean
            - `pbxDomain` — string
            - `pbxPort` — string
            - `pbxExtension` — string
            - `pbxSerial` — string
            - `pbxUserId` — string
            - `pbxGroupId` — string
            - `createdAt` — string
            - `updatedAt` — string
          - `text` — string _(minLen=1; maxLen=5000)_
          - `attachments` — array
            - _array of_ `MessageAttachment`
              - _(nesting depth limit — see `MessageAttachment` in the Schemas appendix)_
          - `forward` — MessageForward
            - `forwardCompany` — string
            - `forwardDate` — string **(required)**
            - `forwardEmail` — string
            - `forwardName` — string
            - `messageId` — string **(required)** _(minLen=32; maxLen=32)_
            - `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
          - `mentions` — array
            - _array of_ `User`
              - _(nesting depth limit — see `User` in the Schemas appendix)_
          - `giphy` — MessageGiphy
            - `id` — string **(required)** _(minLen=1)_
            - `size` — string **(required)** _(pattern=^\d+$)_
            - `url` — string **(required)** _(minLen=1)_
            - `height` — string **(required)** _(pattern=^\d+$)_
            - `width` — string **(required)** _(pattern=^\d+$)_
          - `createdAt` — string **(required)**
          - `updatedAt` — string
        - `forward` — MessageForward
          - `forwardCompany` — string
          - `forwardDate` — string **(required)**
          - `forwardEmail` — string
          - `forwardName` — string
          - `messageId` — string **(required)** _(minLen=32; maxLen=32)_
          - `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
        - `whatsapp` — boolean
        - `whatsappStatus` — string _(enum: `trying`, `sent`, `delivered`, `error`)_
        - `messagingChannel` — string — A customer messaging channel that reaches x-bees through classound and is not SMS or WhatsApp. One discriminator instead of a boolean per channel, so a new channel adds a member here and not a set of channel fields. An Instagram conversation, like a Messenger one, is not a telephony channel, and its customer id is the Instagram Scoped ID. An RCS conversation is not a telephony channel, and its customer id is the person's phone number. _(enum: `messenger`, `instagram`, `rcs`)_
        - `messagingStatus` — string — The delivery state of a message an x-bees user sent over a customer messaging channel (see MessagingChannel), the same four states as WhatsApp. TRYING, SENT and ERROR are written by kite around the send; DELIVERED and a late ERROR arrive through the channel's status stream event (MESSENGER.STATUS, INSTAGRAM.STATUS, RCS.STATUS). A READ report is recorded as DELIVERED, as the WhatsApp producer does one hop earlier. _(enum: `trying`, `sent`, `error`, `delivered`)_
        - `sms` — boolean
        - `smsStatus` — string _(enum: `sent`, `delivered`, `trying`, `error`)_
        - `markdown` — boolean
        - `type` — string **(required)** _(enum: `regular`, `system`, `deleted`)_
        - `giphy` — MessageGiphy
          - `id` — string **(required)** _(minLen=1)_
          - `size` — string **(required)** _(pattern=^\d+$)_
          - `url` — string **(required)** _(minLen=1)_
          - `height` — string **(required)** _(pattern=^\d+$)_
          - `width` — string **(required)** _(pattern=^\d+$)_
        - `silent` — boolean
        - `event` — string
        - `messageId` — string **(required)** _(minLen=32; maxLen=32)_
        - `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
        - `user` — User **(required)**
          - `id` — string **(required)** _(minLen=12; maxLen=12)_
          - `name` — string
          - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
          - `phone` — string
          - `picture` — string
          - `locale` — string
          - `timeZone` — string
          - `company` — string
          - `bot` — boolean
          - `pbxDomain` — string
          - `pbxPort` — string
          - `pbxExtension` — string
          - `pbxSerial` — string
          - `pbxUserId` — string
          - `pbxGroupId` — string
          - `createdAt` — string
          - `updatedAt` — string
        - `edit` — boolean
        - `mentions` — array
          - _array of_ `User`
            - `id` — string **(required)** _(minLen=12; maxLen=12)_
            - `name` — string
            - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
            - `phone` — string
            - `picture` — string
            - `locale` — string
            - `timeZone` — string
            - `company` — string
            - `bot` — boolean
            - `pbxDomain` — string
            - `pbxPort` — string
            - `pbxExtension` — string
            - `pbxSerial` — string
            - `pbxUserId` — string
            - `pbxGroupId` — string
            - `createdAt` — string
            - `updatedAt` — string
        - `latestReactions` — array
          - _array of_ `Reaction`
            - `type` — string
            - `userId` — string _(minLen=12; maxLen=12)_
            - `messageId` — string
            - `user` — User
              - _(nesting depth limit — see `User` in the Schemas appendix)_
        - `reactionCounts` — ReactionCounts
          - _map of_ `number`
        - `createdAt` — string **(required)**
        - `updatedAt` — string
- Errors: `400`, `401`, `403`, `404`

#### `GET` `/v2/history/chats/{chatId}/transcription/text`

Gets the transcription text and chunks for a chat by chatId.

- operationId: `GetChatTranscriptionText`
- **Scopes**: `history:GetChatTranscriptionText`, `history:read`
- **Parameters**
  - `chatId` (path) — string **(required)** — A unique identifier that distinguishes each chat session within a channel.
  - `company` (query) — string _(minLen=3; maxLen=30)_
- **Response 200** (`GetChatTranscriptionTextResponseContent`)
  - `filename` — string **(required)**
  - `text` — string **(required)**
  - `messages` — array **(required)**
    - _array of_ `Message`
      - `text` — string _(minLen=1; maxLen=5000)_
      - `elements` — array
        - _array of_ `Element`
          - _oneOf_ — exactly one of:
            - **`template`**
              - `template` — MessageTemplateConfig **(required)**
                - _(nesting depth limit — see `MessageTemplateConfig` in the Schemas appendix)_
            - **`actions`**
              - `actions` — array **(required)**
                - _(nesting depth limit — see `ActionElement` in the Schemas appendix)_
            - **`wilma`**
              - `wilma` — WilmaChatElement **(required)** — On every agent reply of a Wilma chat on the stream transport: the session and turn that produced it, how the turn went and what it shared. `verbosity` is the agent's setting when the session started; clients decide from it what to show. The turn's events are `startIndex`..`endIndex` of the session log: read them with GetSessionEvents(sessionId, startIndex).
                - _(nesting depth limit — see `WilmaChatElement` in the Schemas appendix)_
      - `attachments` — array
        - _array of_ `MessageAttachment`
          - `id` — string **(required)**
          - `fsId` — string **(required)** — This *is* documentation about the field. Describe here what fsId and how to get it.
          - `mime` — string
          - `name` — string **(required)**
          - `size` — number **(required)**
          - `width` — number
          - `height` — number
          - `thumbnail` — string
      - `quote` — MessageQuote
        - `messageId` — string **(required)** _(minLen=32; maxLen=32)_
        - `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
        - `user` — User **(required)**
          - `id` — string **(required)** _(minLen=12; maxLen=12)_
          - `name` — string
          - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
          - `phone` — string
          - `picture` — string
          - `locale` — string
          - `timeZone` — string
          - `company` — string
          - `bot` — boolean
          - `pbxDomain` — string
          - `pbxPort` — string
          - `pbxExtension` — string
          - `pbxSerial` — string
          - `pbxUserId` — string
          - `pbxGroupId` — string
          - `createdAt` — string
          - `updatedAt` — string
        - `text` — string _(minLen=1; maxLen=5000)_
        - `attachments` — array
          - _array of_ `MessageAttachment`
            - `id` — string **(required)**
            - `fsId` — string **(required)** — This *is* documentation about the field. Describe here what fsId and how to get it.
            - `mime` — string
            - `name` — string **(required)**
            - `size` — number **(required)**
            - `width` — number
            - `height` — number
            - `thumbnail` — string
        - `forward` — MessageForward
          - `forwardCompany` — string
          - `forwardDate` — string **(required)**
          - `forwardEmail` — string
          - `forwardName` — string
          - `messageId` — string **(required)** _(minLen=32; maxLen=32)_
          - `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
        - `mentions` — array
          - _array of_ `User`
            - `id` — string **(required)** _(minLen=12; maxLen=12)_
            - `name` — string
            - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
            - `phone` — string
            - `picture` — string
            - `locale` — string
            - `timeZone` — string
            - `company` — string
            - `bot` — boolean
            - `pbxDomain` — string
            - `pbxPort` — string
            - `pbxExtension` — string
            - `pbxSerial` — string
            - `pbxUserId` — string
            - `pbxGroupId` — string
            - `createdAt` — string
            - `updatedAt` — string
        - `giphy` — MessageGiphy
          - `id` — string **(required)** _(minLen=1)_
          - `size` — string **(required)** _(pattern=^\d+$)_
          - `url` — string **(required)** _(minLen=1)_
          - `height` — string **(required)** _(pattern=^\d+$)_
          - `width` — string **(required)** _(pattern=^\d+$)_
        - `createdAt` — string **(required)**
        - `updatedAt` — string
      - `forward` — MessageForward
        - `forwardCompany` — string
        - `forwardDate` — string **(required)**
        - `forwardEmail` — string
        - `forwardName` — string
        - `messageId` — string **(required)** _(minLen=32; maxLen=32)_
        - `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
      - `whatsapp` — boolean
      - `whatsappStatus` — string _(enum: `trying`, `sent`, `delivered`, `error`)_
      - `messagingChannel` — string — A customer messaging channel that reaches x-bees through classound and is not SMS or WhatsApp. One discriminator instead of a boolean per channel, so a new channel adds a member here and not a set of channel fields. An Instagram conversation, like a Messenger one, is not a telephony channel, and its customer id is the Instagram Scoped ID. An RCS conversation is not a telephony channel, and its customer id is the person's phone number. _(enum: `messenger`, `instagram`, `rcs`)_
      - `messagingStatus` — string — The delivery state of a message an x-bees user sent over a customer messaging channel (see MessagingChannel), the same four states as WhatsApp. TRYING, SENT and ERROR are written by kite around the send; DELIVERED and a late ERROR arrive through the channel's status stream event (MESSENGER.STATUS, INSTAGRAM.STATUS, RCS.STATUS). A READ report is recorded as DELIVERED, as the WhatsApp producer does one hop earlier. _(enum: `trying`, `sent`, `error`, `delivered`)_
      - `sms` — boolean
      - `smsStatus` — string _(enum: `sent`, `delivered`, `trying`, `error`)_
      - `markdown` — boolean
      - `type` — string **(required)** _(enum: `regular`, `system`, `deleted`)_
      - `giphy` — MessageGiphy
        - `id` — string **(required)** _(minLen=1)_
        - `size` — string **(required)** _(pattern=^\d+$)_
        - `url` — string **(required)** _(minLen=1)_
        - `height` — string **(required)** _(pattern=^\d+$)_
        - `width` — string **(required)** _(pattern=^\d+$)_
      - `silent` — boolean
      - `event` — string
      - `messageId` — string **(required)** _(minLen=32; maxLen=32)_
      - `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
      - `user` — User **(required)**
        - `id` — string **(required)** _(minLen=12; maxLen=12)_
        - `name` — string
        - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
        - `phone` — string
        - `picture` — string
        - `locale` — string
        - `timeZone` — string
        - `company` — string
        - `bot` — boolean
        - `pbxDomain` — string
        - `pbxPort` — string
        - `pbxExtension` — string
        - `pbxSerial` — string
        - `pbxUserId` — string
        - `pbxGroupId` — string
        - `createdAt` — string
        - `updatedAt` — string
      - `edit` — boolean
      - `mentions` — array
        - _array of_ `User`
          - `id` — string **(required)** _(minLen=12; maxLen=12)_
          - `name` — string
          - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
          - `phone` — string
          - `picture` — string
          - `locale` — string
          - `timeZone` — string
          - `company` — string
          - `bot` — boolean
          - `pbxDomain` — string
          - `pbxPort` — string
          - `pbxExtension` — string
          - `pbxSerial` — string
          - `pbxUserId` — string
          - `pbxGroupId` — string
          - `createdAt` — string
          - `updatedAt` — string
      - `latestReactions` — array
        - _array of_ `Reaction`
          - `type` — string
          - `userId` — string _(minLen=12; maxLen=12)_
          - `messageId` — string
          - `user` — User
            - `id` — string **(required)** _(minLen=12; maxLen=12)_
            - `name` — string
            - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
            - `phone` — string
            - `picture` — string
            - `locale` — string
            - `timeZone` — string
            - `company` — string
            - `bot` — boolean
            - `pbxDomain` — string
            - `pbxPort` — string
            - `pbxExtension` — string
            - `pbxSerial` — string
            - `pbxUserId` — string
            - `pbxGroupId` — string
            - `createdAt` — string
            - `updatedAt` — string
      - `reactionCounts` — ReactionCounts
        - _map of_ `number`
      - `createdAt` — string **(required)**
      - `updatedAt` — string
- Errors: `400`, `401`, `403`, `404`

#### `GET` `/v2/history/conferences/{conferenceId}`

Gets a conference by conferenceId.

- operationId: `GetConference`
- **Scopes**: `history:GetConference`, `history:read`
- **Parameters**
  - `conferenceId` (path) — string **(required)**
  - `company` (query) — string
- **Response 200** (`GetConferenceResponseContent`)
  - `conference` — ConferenceRecord **(required)**
    - `id` — string **(required)**
    - `time` — number **(required)**
    - `company` — string **(required)** _(minLen=3; maxLen=30)_
    - `pbx` — string
    - `startTime` — number **(required)**
    - `endTime` — number **(required)**
    - `duration` — number **(required)**
    - `waitTime` — number
    - `subject` — string
    - `direction` — string **(required)** _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`)_
    - `service` — string
    - `status` — string _(enum: `COMPLETED`, `MISSED`)_
    - `participants` — array **(required)**
      - _array of_ `ConferenceAnalyticsRecordParticipant`
        - `jid` — string **(required)**
        - `info` — ConferenceParticipant **(required)**
          - `type` — string **(required)** _(enum: `EXTERNAL`, `EXTERNAL_DIAL_IN`, `PBX`, `PBX_SIP`, `XBS`)_
          - `role` — string _(enum: `CLIENT`, `AGENT`)_
          - `jid` — string — A unique identifier to avoid duplicates if user re-connect from different devices.
          - `name` — string
          - `email` — string
          - `phone` — string
          - `department` — string
          - `company` — string _(minLen=3; maxLen=30)_
          - `pbxSerial` — string
          - `pbxExtension` — string
          - `pbxGroupId` — string
          - `xbsId` — string
          - `license` — string _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
        - `totalDuration` — number **(required)**
        - `totalSpeakDuration` — number **(required)**
        - `joinTime` — number **(required)**
    - `recordings` — array
      - _array of_ `ConferenceRecording`
        - `url` — string **(required)**
        - `start` — number **(required)**
        - `end` — number **(required)**
    - `transcriptionStatus` — string **(required)** _(enum: `AVAILABLE`, `POST_TRANSCRIPTION`, `UNAVAILABLE`)_
    - `transcriptionLanguage` — string
    - `transcriptionSeconds` — number
    - `annotationsStatus` — string _(enum: `AVAILABLE`, `UNAVAILABLE`)_
    - `annotationsByKey` — AnnotationsMap — The newest annotation per `AnnotationKey`: the current value of everything the conversation tracks, without reading the history. Keyed annotations only — a one-off annotation appears solely in `annotations`.
      - _map of_ `Annotation`
        - `id` — string **(required)** — Identity of this emission. Annotations are applied once per id: re-sending one already recorded on the conversation is ignored.
        - `time` — number **(required)**
        - `key` — string — Identity of the value, when the annotation is one reading of something that changes over the conversation. See AnnotationKey. _(pattern=^[a-z0-9][a-z0-9_.-]*$; maxLen=100)_
        - `payload` — union **(required)**
          - _oneOf_ — exactly one of:
            - **`tag`**
              - `tag` — string **(required)** _(maxLen=50)_
            - **`text`**
              - `text` — string **(required)** _(maxLen=4096)_
            - **`variables`**
              - `variables` — AnnotationVariablesValue **(required)** — Capability variable values captured for an annotation. Runtime services enforce serialized payload size limits.
                - _(nesting depth limit — see `AnnotationVariablesValue` in the Schemas appendix)_
            - **`result`**
              - `result` — AnnotationResultValue **(required)** — Tool result captured for an annotation. Runtime services enforce serialized payload size limits.
                - _(nesting depth limit — see `AnnotationResultValue` in the Schemas appendix)_
            - **`metric`**
              - `metric` — AnnotationMetricValue **(required)** — A named value observed during the conversation, and the reading it replaces — a CSAT score, a talk ratio, the outcome of an evaluation. Emitted with an `AnnotationKey`, which is what makes the newest reading addressable in `annotationsByKey` while the series stays in `annotations`. Runtime services enforce serialized payload size limits.
                - _(nesting depth limit — see `AnnotationMetricValue` in the Schemas appendix)_
        - `source` — AnnotationSource **(required)** — Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape.
          - `type` — string **(required)** _(enum: `chatbot`, `voicebot`, `user`, `system`, `copilot`)_
          - `id` — string — Stable identifier of the producer (e.g. tool id, user id, copilot session id).
          - `name` — string — Human-readable name of the producer (e.g. tool name, user display name).
    - `type` — object **(required)**
- Errors: `400`, `401`, `403`, `404`

#### `GET` `/v2/history/conferences/{conferenceId}/annotations`

Gets annotations for a conference by conferenceId.

- operationId: `GetConferenceAnnotations`
- **Scopes**: `history:GetConferenceAnnotations`, `history:read`
- **Parameters**
  - `conferenceId` (path) — string **(required)**
  - `company` (query) — string
- **Response 200** (`GetConferenceAnnotationsResponseContent`)
  - `annotations` — ConferenceAnnotationsRecord **(required)**
    - `id` — string **(required)**
    - `time` — number **(required)**
    - `company` — string **(required)** _(minLen=3; maxLen=30)_
    - `type` — object **(required)**
    - `annotations` — array **(required)** — Every annotation recorded on the conversation, oldest first — the history of what was observed, superseded readings of a keyed value included. _(maxItems=250)_
      - _array of_ `Annotation`
        - `id` — string **(required)** — Identity of this emission. Annotations are applied once per id: re-sending one already recorded on the conversation is ignored.
        - `time` — number **(required)**
        - `key` — string — Identity of the value, when the annotation is one reading of something that changes over the conversation. See AnnotationKey. _(pattern=^[a-z0-9][a-z0-9_.-]*$; maxLen=100)_
        - `payload` — union **(required)**
          - _oneOf_ — exactly one of:
            - **`tag`**
              - `tag` — string **(required)** _(maxLen=50)_
            - **`text`**
              - `text` — string **(required)** _(maxLen=4096)_
            - **`variables`**
              - `variables` — AnnotationVariablesValue **(required)** — Capability variable values captured for an annotation. Runtime services enforce serialized payload size limits.
                - _(nesting depth limit — see `AnnotationVariablesValue` in the Schemas appendix)_
            - **`result`**
              - `result` — AnnotationResultValue **(required)** — Tool result captured for an annotation. Runtime services enforce serialized payload size limits.
                - _(nesting depth limit — see `AnnotationResultValue` in the Schemas appendix)_
            - **`metric`**
              - `metric` — AnnotationMetricValue **(required)** — A named value observed during the conversation, and the reading it replaces — a CSAT score, a talk ratio, the outcome of an evaluation. Emitted with an `AnnotationKey`, which is what makes the newest reading addressable in `annotationsByKey` while the series stays in `annotations`. Runtime services enforce serialized payload size limits.
                - _(nesting depth limit — see `AnnotationMetricValue` in the Schemas appendix)_
        - `source` — AnnotationSource **(required)** — Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape.
          - `type` — string **(required)** _(enum: `chatbot`, `voicebot`, `user`, `system`, `copilot`)_
          - `id` — string — Stable identifier of the producer (e.g. tool id, user id, copilot session id).
          - `name` — string — Human-readable name of the producer (e.g. tool name, user display name).
- Errors: `400`, `401`, `403`, `404`

#### `GET` `/v2/history/conferences/{conferenceId}/transcription`

Gets the transcription for a conference by conferenceId.

- operationId: `GetConferenceTranscription`
- **Scopes**: `history:GetConferenceTranscription`, `history:read`
- **Parameters**
  - `conferenceId` (path) — string **(required)**
  - `company` (query) — string
- **Response 200** (`GetConferenceTranscriptionResponseContent`)
  - `transcription` — ConferenceTranscriptionRecord **(required)**
    - `id` — string **(required)**
    - `time` — number **(required)**
    - `company` — string **(required)** _(minLen=3; maxLen=30)_
    - `type` — object **(required)**
    - `transcriptions` — array **(required)**
      - _array of_ `ConferenceTranscription`
        - `start` — number **(required)**
        - `end` — number **(required)**
        - `chunks` — array **(required)**
          - _array of_ `ConferenceTranscriptionChunk`
            - `id` — string **(required)**
            - `time` — number **(required)**
            - `jid` — string **(required)**
            - `text` — string **(required)**
            - `language` — string
            - `isFinal` — boolean **(required)**
            - `start` — number **(required)**
            - `end` — number **(required)**
            - `sentiment` — string — Sentiment label for a transcription chunk. Shared between calls and conferences. _(enum: `POSITIVE`, `NEGATIVE`, `MIXED`, `NEUTRAL`)_
  - `interaction` — ConferenceTranscriptionInteractionRecord
    - `talkRatio` — number — Percentage of the call duration during which the agent was speaking.
    - `wordsPerMinute` — number — Average words per minute spoken by the agent during their speaking time.
    - `interruptions` — number — Number of times the agent interrupted another participant during the conversation.
    - `patience` — number — Average time in seconds the agent waited after another participant finished speaking before responding. _(format=float)_
    - `longestMonologue` — number — Duration in seconds of the agent's longest uninterrupted monologue.
    - `longestCustomerStory` — number — Duration in seconds of another participant’s longest uninterrupted story or response.
    - `participants` — array — Detailed statistics for each participant in the call.
      - _array of_ `ConferenceTranscriptionInteractionParticipantRecord`
        - `jid` — string **(required)** — Unique identifier (JID) of the participant.
        - `wordsPerMinute` — number — Average words per minute spoken by the participant during the call.
        - `talkRatio` — number — Percentage of the call duration during which the participant was speaking.
        - `interruptions` — array — List of interruptions where this participant interrupted or was interrupted during the conversation.
          - _array of_ `ConferenceTranscriptionInterruption`
            - `time` — number **(required)** — Time in milliseconds from the start of the call (e.g., flowStartTime) when the interruption occurred.
            - `chunks` — array **(required)** — IDs of the conversation chunks involved in the interruption, including both the interrupting and interrupted speakers.
              - _array of_ `string`
- Errors: `400`, `401`, `403`, `404`

#### `GET` `/v2/history/conferences/{conferenceId}/transcription/text`

Gets the transcription text and chunks for a conference by conferenceId.

- operationId: `GetConferenceTranscriptionText`
- **Scopes**: `history:GetConferenceTranscriptionText`, `history:read`
- **Parameters**
  - `conferenceId` (path) — string **(required)**
  - `company` (query) — string
- **Response 200** (`GetConferenceTranscriptionTextResponseContent`)
  - `filename` — string **(required)**
  - `text` — string **(required)**
  - `chunks` — array **(required)**
    - _array of_ `TranscriptionTextChunk`
      - `id` — string **(required)**
      - `name` — string **(required)**
      - `text` — string **(required)**
      - `time` — string **(required)**
      - `offset` — number **(required)**
- Errors: `400`, `401`, `403`, `404`

#### `POST` `/v2/history/conversations`

Retrieves list of conversations using filters.

- operationId: `QueryConversations`
- **Scopes**: `history:QueryConversations`, `history:read`
- **Parameters**
  - `company` (query) — string — Company id. eg. it_w123123. Required for s2s auth.
  - `user` (query) — string — PBX user id. eg. 123123123. Can be applied only for s2s and pbx authorization.
- **Request body** (`application/json` — `QueryConversationsRequestContent`)
  - `limit` — number — The maximum number of rows to return. _(default=50; min=1; max=100)_
  - `offset` — number — The offset from which to start. _(default=0; min=0)_
  - `filter` — QueryConversationsFilter
    - `direction` — string _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`)_
    - `flags` — array
      - _array of_ `ConversationFlag`
    - `status` — string _(enum: `COMPLETED`, `MISSED`)_
    - `from` — string _(format=date-time)_
    - `to` — string _(format=date-time)_
    - `tags` — array
      - _array of_ `string`
    - `search` — string _(maxLen=64)_
    - `hasAttachment` — boolean
- **Response 200** (`QueryConversationsResponseContent`)
  - `conversations` — array **(required)**
    - _array of_ `Conversation`
      - _oneOf_ — exactly one of:
        - **`call`**
          - `call` — CallRecord **(required)**
            - `flowIndex` — number **(required)**
            - `startTime` — number **(required)**
            - `endTime` — number **(required)**
            - `connectTime` — number — Duration when the called party's phone rang (Ring Time in UI)
            - `talkTime` — number — Duration of conversation from the moment the call is answered until it ends, excluding hold time
            - `waitTime` — number — Duration spent on IVR, dialplan applications, playback, etc. before the call is answered
            - `queueTime` — number — Duration of call waiting in queue
            - `holdTime` — number — Duration the call was on hold after being answered
            - `duration` — number **(required)** — Total duration = connectTime + waitTime + queueTime + talkTime + holdTime
            - `caller` — CallParticipant
              - `type` — string **(required)** _(enum: `REMOTE`, `LOCAL`)_
              - `phone` — string
              - `name` — string
              - `company` — string _(minLen=3; maxLen=30)_
              - `email` — string
              - `userId` — string
              - `userExtension` — string
              - `userDepartment` — string
              - `groupId` — string
              - `groupName` — string
              - `userAgent` — string
              - `userDevice` — string _(enum: `COLLABORATION_WEB`, `COLLABORATION_IOS`, `COLLABORATION_ANDROID`, `XBEES_WEB`, `XBEES_IOS`, `XBEES_ANDROID`, `WILDIX_PHONE`, `WILDIX_DEVICE`, `VOICEBOT`, `UNKNOWN`, `COLLABORATION7_WEB`, `COLLABORATION7_IOS`, … (+5))_
              - `role` — string **(required)** _(enum: `CLIENT`, `AGENT`)_
              - `license` — string
              - `sipCallId` — string — A unique identifier for the SIP call session used to control the call e.g., answer, hold, transfer, hang up.
              - `publicAddress` — string — Represents a network endpoint consisting of a public IP address and a port number. Example: '123.45.67.89:59317'
              - `privateAddress` — string — Represents a network endpoint consisting of a private IP address and a port number. Example: '172.16.1.2:54003'
              - `location` — string — The location specifies a geographic point using latitude and longitude coordinates. Example 'lat=29.3008&lon=1.7002'
            - `callee` — CallParticipant
              - `type` — string **(required)** _(enum: `REMOTE`, `LOCAL`)_
              - `phone` — string
              - `name` — string
              - `company` — string _(minLen=3; maxLen=30)_
              - `email` — string
              - `userId` — string
              - `userExtension` — string
              - `userDepartment` — string
              - `groupId` — string
              - `groupName` — string
              - `userAgent` — string
              - `userDevice` — string _(enum: `COLLABORATION_WEB`, `COLLABORATION_IOS`, `COLLABORATION_ANDROID`, `XBEES_WEB`, `XBEES_IOS`, `XBEES_ANDROID`, `WILDIX_PHONE`, `WILDIX_DEVICE`, `VOICEBOT`, `UNKNOWN`, `COLLABORATION7_WEB`, `COLLABORATION7_IOS`, … (+5))_
              - `role` — string **(required)** _(enum: `CLIENT`, `AGENT`)_
              - `license` — string
              - `sipCallId` — string — A unique identifier for the SIP call session used to control the call e.g., answer, hold, transfer, hang up.
              - `publicAddress` — string — Represents a network endpoint consisting of a public IP address and a port number. Example: '123.45.67.89:59317'
              - `privateAddress` — string — Represents a network endpoint consisting of a private IP address and a port number. Example: '172.16.1.2:54003'
              - `location` — string — The location specifies a geographic point using latitude and longitude coordinates. Example 'lat=29.3008&lon=1.7002'
            - `service` — string
            - `serviceNumber` — string
            - `destination` — string
            - `direction` — string _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`, `UNDEFINED`)_
            - `trunkName` — string
            - `trunkDirection` — string
            - `queueName` — string
            - `queueId` — string
            - `queuePosition` — number — Position of the call in the queue (1-based). Updated from consume events and emitted on live progress and record flows.
            - `tags` — array
              - _array of_ `string`
            - `flags` — array
              - _array of_ `string`
            - `callerMos` — string
            - `calleeMos` — string
            - `xhoppersConfId` — string
            - `recordings` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
              - _array of_ `string`
            - `recordingsData` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
              - _array of_ `CallFlowRecording`
                - _(nesting depth limit — see `CallFlowRecording` in the Schemas appendix)_
            - `mergeWith` — string
            - `splitReason` — string
            - `splitTransferType` — string
            - `consultationOf` — string — The call that this call is a consultation for, as a PBX LinkedID without the company prefix. Present on the flow that rings the target of an attended transfer; absent on other flows and other calls.
            - `remotePhone` — string
            - `remotePhoneCountryCode` — number
            - `remotePhoneCountryCodeStr` — string
            - `remotePhoneLocation` — string
            - `callStatus` — string _(enum: `COMPLETED`, `MISSED`)_
            - `transcriptionStatus` — string _(enum: `AVAILABLE`, `POST_TRANSCRIPTION`, `UNAVAILABLE`)_
            - `transcriptionLanguage` — string
            - `transcriptionSeconds` — number
            - `annotationsStatus` — string _(enum: `AVAILABLE`, `UNAVAILABLE`)_
            - `annotationsByKey` — AnnotationsMap — The newest annotation per `AnnotationKey`: the current value of everything the conversation tracks, without reading the history. Keyed annotations only — a one-off annotation appears solely in `annotations`.
              - _map of_ `Annotation`
                - _(nesting depth limit — see `Annotation` in the Schemas appendix)_
            - `attachment` — string — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
            - `attachmentType` — string _(enum: `VOICEMAIL`, `FAX`)_
            - `attachmentDestinations` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
              - _array of_ `CallFlowAttachmentDestination`
                - _(nesting depth limit — see `CallFlowAttachmentDestination` in the Schemas appendix)_
            - `attachments` — array
              - _array of_ `CallFlowAttachment`
                - _(nesting depth limit — see `CallFlowAttachment` in the Schemas appendix)_
            - `notifications` — CallFlowNotifications
              - `destinations` — array
                - _(nesting depth limit — see `CallFlowAttachmentDestination` in the Schemas appendix)_
              - `type` — array
                - _array of_ `string`
            - `id` — string **(required)**
            - `pbx` — string **(required)**
            - `time` — number **(required)**
            - `company` — string **(required)** _(minLen=3; maxLen=30)_
            - `licenses` — array **(required)**
              - _array of_ `License`
            - `type` — object **(required)**
            - `callStatusForCallee` — string _(enum: `ANSWERED`, `ANSWERED_LATER`, `MISSED`, `MISSED_LATER`, `VOICEMAIL_DUPLICATE`, `PENDING`)_
        - **`conference`**
          - `conference` — ConferenceRecord **(required)**
            - `id` — string **(required)**
            - `time` — number **(required)**
            - `company` — string **(required)** _(minLen=3; maxLen=30)_
            - `pbx` — string
            - `startTime` — number **(required)**
            - `endTime` — number **(required)**
            - `duration` — number **(required)**
            - `waitTime` — number
            - `subject` — string
            - `direction` — string **(required)** _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`)_
            - `service` — string
            - `status` — string _(enum: `COMPLETED`, `MISSED`)_
            - `participants` — array **(required)**
              - _array of_ `ConferenceAnalyticsRecordParticipant`
                - _(nesting depth limit — see `ConferenceAnalyticsRecordParticipant` in the Schemas appendix)_
            - `recordings` — array
              - _array of_ `ConferenceRecording`
                - _(nesting depth limit — see `ConferenceRecording` in the Schemas appendix)_
            - `transcriptionStatus` — string **(required)** _(enum: `AVAILABLE`, `POST_TRANSCRIPTION`, `UNAVAILABLE`)_
            - `transcriptionLanguage` — string
            - `transcriptionSeconds` — number
            - `annotationsStatus` — string _(enum: `AVAILABLE`, `UNAVAILABLE`)_
            - `annotationsByKey` — AnnotationsMap — The newest annotation per `AnnotationKey`: the current value of everything the conversation tracks, without reading the history. Keyed annotations only — a one-off annotation appears solely in `annotations`.
              - _map of_ `Annotation`
                - _(nesting depth limit — see `Annotation` in the Schemas appendix)_
            - `type` — object **(required)**
- Errors: `400`, `401`

#### `POST` `/v2/history/services/conversations`

The service conversations themselves: one row per stay of a conversation in one service, newest first, keyset-paginated. Cheap: one page read through an index, however long the window; pages are requested one at a time. Each page reads at most a fixed number of the window's rows, so a value that matches few conversations can give a page with fewer items than the limit, or none, that still carries nextCursor: follow the cursor until it is absent. Conversations whose outcome could not be determined are listed with outcome unknown. A user token needs a premium licence. A service token together with user is bound by that user's licence, as a user token is. 503 when the permission check could not be completed; the request may be repeated. The generated clients repeat it on their own: with their default settings they make up to three attempts in all, with a short back-off between them, before the error reaches the caller.

- operationId: `ListServiceConversations`
- **Scopes**: `history:ListServiceConversations`, `history:read`
- **Parameters**
  - `company` (query) — string — The unique identifier of the tenant when a service token is used. _(minLen=3; maxLen=30)_
  - `user` (query) — string — With a service token: the user on whose behalf the report is read; that user's company must equal `company`, and the user's licence (and, when added, rights and queue ACL) apply. Rejected with any other token. _(minLen=12; maxLen=12)_
- **Request body** (`application/json` — `ListServiceConversationsRequestContent`) **(required)**
  - `filter` — ServiceConversationsFilter **(required)** — What the figures and the list are computed over: the window, the scope and the SLA thresholds. An omitted or empty list means no restriction. Members marked SLOW PATH cannot be answered from the daily pre-computed rows, so a request carrying one is computed from the individual conversations of the whole window; the list stays an index page.
    - `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
    - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day; toTime may end the last day early. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400. A period always starts at 00:00 of its first day, in the report's time zone; a start time within the first day is not supported. To report on part of a single day, use a one-day period with toTime.
      - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
      - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
      - `toTime` — string — Time of day the last day (to) ends at, exclusive, HH:MM in timeZone; the days before it stay whole. In the service-conversation reports a conversation of the last day counts only when it entered the service's queue before this time, the moment the window's dates are judged on; in the ListServiceUsers operations the period ends at this time (ServiceUsersFilter.date). Lets a window that includes today be compared with the same span of an earlier one: Monday 00:00 to Thursday 10:15 of this week against the same of the previous week. Omitted or 24:00: the last day is whole. 00:00 is rejected with 400 (send the day before as to), and so is a one-day window whose hourRange starts at or after toTime, which could hold no conversation. In the service-conversation reports, SLOW PATH for the last day only: the earlier days are still answered from the daily rows. _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
      - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
    - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted; a PBX of another company gives empty figures. Required with a service or API-key token.
    - `serviceIds` — array — Services (call groups, queues) to include, by id. _(maxItems=1000)_
      - _array of_ `string`
    - `extensions` — array — Users to include, by extension, across every service: the conversations one of them answered, and the conversations nobody answered that rang one of them. Only all-digit extensions are accepted. SLOW PATH. _(maxItems=1000)_
      - _array of_ `string`
    - `outcomes` — array — Keep the conversations of the counts named, combined with OR; each value selects the conversations of the ServiceConversationsCounts member of the same name (answered: completed + transferred). In ListServiceConversations every selection is a real filter: offered lists every conversation except the refused callers. In ListServiceConversationsAggregations a selection that covers every offered conversation and names neither refused nor refusedLost is no filter: offered itself, any list holding offered, received with overflow, or answered with forwarded, abandoned, unanswered and unknown. Such a request is answered as the request without outcomes, from the daily rows where that one is, with every figure the same except refused and refusedLost, which are 0; with groupBy service, a service whose callers were all refused is left out, since none of its conversations is selected. A selection of refused alone, or of refused with refusedLost, is answered from the daily rows in the metrics reads that use them (without groupBy, groupBy service without a base, groupBy period except granularity hour), when no day of the window was stored before refused callers were counted apart: refused and refusedLost are counted, and every other figure is that of no conversation. A window holding an older day is read call by call. lost, overflow, received and refusedLost are judged over the whole call, whatever services the request names. SLOW PATH, except a selection the aggregations answer as no filter, and a selection of refused callers answered from the daily rows or, in the wait ladder, without any read (see ServiceConversationsGroupByWaitTime). _(maxItems=1000)_
      - _array of_ `ServiceConversationsOutcome`
    - `hourRange` — ServiceConversationsHourRange — A time-of-day window: from inclusive, to exclusive, both HH:MM (24-hour); to may be 24:00; from must be before to.
      - `from` — string **(required)** _(pattern=^([01]\d|2[0-3]):[0-5]\d$)_
      - `to` — string **(required)** _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
    - `daysOfWeek` — array — ISO weekdays to include, 1 = Monday to 7 = Sunday, judged on the queue entry time in the window's timezone. SLOW PATH.
      - _array of_ `number`
    - `waitSecondsRange` — ServiceConversationsSecondsRange — A right-closed band of seconds, as the ladders cut them: more than from and at most to, except that a band from 0 includes a zero value; to omitted means no upper bound.
      - `from` — number **(required)** _(min=0; max=216000)_
      - `to` — number _(min=1; max=216000)_
    - `talkAndHoldSecondsRange` — ServiceConversationsSecondsRange — A right-closed band of seconds, as the ladders cut them: more than from and at most to, except that a band from 0 includes a zero value; to omitted means no upper bound.
      - `from` — number **(required)** _(min=0; max=216000)_
      - `to` — number _(min=1; max=216000)_
    - `disconnectReasons` — array — Keep only the conversations with these disconnect reasons (ServiceConversation.disconnectReason); an empty string keeps the conversations without one. SLOW PATH. _(maxItems=1000)_
      - _array of_ `string`
    - `slaSeconds` — number — SLA threshold in seconds, the default for every service not named in serviceSlaSeconds. A multiple of 5 from 5 to 120; 20 when omitted. _(default=20; min=5; max=120)_
    - `serviceSlaSeconds` — array — Per-service SLA thresholds overriding slaSeconds for the services named. A duplicate serviceId is rejected with 400. _(maxItems=1000)_
      - _array of_ `ServiceSlaSeconds`
        - `serviceId` — string **(required)**
        - `slaSeconds` — number **(required)** — This service's SLA threshold, seconds; the same rules as filter.slaSeconds. _(min=5; max=120)_
  - `conversationId` — string — Only the service conversations of this one conversation, by its id: with filter.entity call, the call's id (its session id, shared by all its flows, as in ServiceConversationCall.callId). A drill-down uses it to show every service a call went through. The filter still applies; a key lookup, however long the window.
  - `cursor` — string — The previous page's nextCursor, passed back unchanged; omit it, or send it empty, for the first page. A malformed cursor is rejected with 400. _(maxLen=2048)_
  - `limit` — number — Rows per page, 1 to 200; 50 when omitted. _(default=50; min=1; max=200)_
- **Response 200** (`ListServiceConversationsResponseContent`)
  - `timeZone` — string **(required)** — The IANA timezone the dates and buckets of this response are in: the PBX's own zone unless the request named one of the zones that PBX has stamped.
  - `pbx` — string **(required)** — The PBX serial this response covers: from filter.pbx or from the caller's token.
  - `toTime` — string — The cut of the last day this response applied: filter.date.toTime, HH:MM. Absent when the request sent none or 24:00 (the whole last day). A response without it to a request that sent a cut was answered over the whole last day by a version that does not know toTime: a client must not compare it with a cut period. _(pattern=^([01]\d|2[0-3]):[0-5]\d$)_
  - `items` — array **(required)**
    - _array of_ `ServiceConversation`
      - `entity` — union **(required)** — What is specific to a kind of conversation. A client must tolerate a member it does not know.
        - _oneOf_ — exactly one of:
          - **`call`**
            - `call` — ServiceConversationCall **(required)** — The call side of a service conversation: the call flow it belongs to, and what only a call has.
              - `callId` — string **(required)** — The call's id (its session id), shared by every flow of the call.
              - `flowIndex` — number **(required)** — The call flow, as in the call flow record: the PBX's step number within the call; not guaranteed to be consecutive.
              - `customer` — ServiceCustomer
                - _(nesting depth limit — see `ServiceCustomer` in the Schemas appendix)_
              - `ringMs` — number — From the first ring to any agent to the answer or the end; inside waitMs. Absent when no agent was rung. The call flow record calls ringing connectTime.
              - `answeringAgentRingToAnswerMs` — number — From the first ring of the agent who answered to the answer. Absent when nobody answered or no ring was recorded for that agent.
              - `answeringAgentRingMs` — number — How long the answering agent's phone actually rang, its rings added up. Absent when nobody answered or no ring was recorded for that agent.
              - `totalQueueRingMs` — number **(required)** — The call's total ringing: ringMs summed over every service conversation of the call, services outside the filter included.
      - `serviceId` — string **(required)**
      - `serviceName` — string — The service's name as stored with the conversation. Absent when the PBX sent none.
      - `enteredAt` — string **(required)** — When the conversation joined the service's queue. _(format=date-time)_
      - `answeredAt` — string — When an agent answered. Absent when nobody did. _(format=date-time)_
      - `endedAt` — string **(required)** — When this conversation ended in the service. _(format=date-time)_
      - `waitMs` — number **(required)** — Time in the service's queue, from entering it to the answer or the exit. The call flow record calls this queueTime; its waitTime is the time in IVR.
      - `talkAndHoldMs` — number **(required)** — From the answer to the end, hold included; 0 when nobody answered. The call flow record's talkTime excludes hold.
      - `holdMs` — number — The part of talkAndHoldMs the caller spent on hold. Absent when nobody answered or the PBX did not send it.
      - `holdCount` — number — How many times the caller was put on hold. Absent when holdMs is.
      - `maxHoldMs` — number — The longest single hold. Absent when holdMs is.
      - `endedOnHold` — boolean — True when the caller hung up while on hold. False when the conversation left the service another way (a transfer, the agent hanging up), even with the caller on hold then. Absent when holdMs is.
      - `talkMs` — number — talkAndHoldMs minus holdMs: the talk without hold. Absent when holdMs is.
      - `durationMs` — number **(required)** — waitMs plus talkAndHoldMs.
      - `answered` — boolean **(required)** — True exactly when an agent of the service answered; an unknown row can have answered true.
      - `answeredBy` — ServiceConversationAgent — Who a service agent is: a user as a member of one service.
        - `id` — string **(required)** — The agent's id: the user as a member of this service.
        - `name` — string — The user's display name.
        - `userExtension` — string — The user's extension. An agent has no extension of its own; the same user has the same one in every service.
      - `agentsRung` — number **(required)** — How many different agents the service offered this conversation to.
      - `startPosition` — number — The place in line on joining, as the PBX sends it (1 = first).
      - `finalPosition` — number — The place in line when the wait ended, as the PBX sends it.
      - `outcome` — string **(required)** — completed | transferred | forwarded | refused | abandoned | unanswered | unknown. forwarded: sent on before anyone answered; an answered conversation that ended with the reason FORWARD is transferred. refused: the service refused the caller at the entry (reason JOINEMPTY or FULL). An open vocabulary: a client must tolerate a value not listed here.
      - `disconnectReason` — string — The reason the conversation left the service, as the PBX gave it on the END event, upper-cased: HANGUP, TRANSFER, FORWARD, PICKUP, TIMEOUT, EMPTY, EXITWITHKEY, JOINEMPTY, FULL, COMPATIBILITY, UNKNOWN. Absent when the END carried none.
      - `lost` — boolean — On abandoned, unanswered and refused rows: no later service conversation followed. Set on these rows only: true when this was the last service conversation of its conversation (lost; on a refused row, refusedLost), false when a later one followed (overflow on an abandoned or unanswered row).
      - `totalQueueWaitMs` — number **(required)** — The total queue wait: waitMs summed over every service conversation of the same conversation, services outside the filter included.
      - `serviceConversationsCount` — number **(required)** — How many service conversations the same conversation has, services outside the filter included.
  - `nextCursor` — string — Cursor for the next page; absent on the last page.
  - `scannedUntil` — string — How far a page read when its scan budget cut it: the enteredAt of the last conversation it read, whether or not the filter kept it. Such a page may hold fewer items than the limit, or none, and still carry a nextCursor; the next page goes on from there. Absent when the page was not cut. _(format=date-time)_
- Errors: `400`, `401`, `403`, `422`, `503`

#### `POST` `/v2/history/services/conversations/aggregations`

Figures over the service conversations of one PBX: one metrics block for the whole filter, or one bucket per value of groupBy. Every bucket carries the filter that lists its conversations with ListServiceConversations. Cost: without groupBy, and with groupBy service (without a base) or period (except granularity hour), closed days come from pre-computed daily rows, and the individual conversations are read only for today, for yesterday until its daily rows exist (early each morning in the PBX's zone), and whenever the filter names extensions, outcomes (except a selection answered as no filter or a selection of refused callers answered from the daily rows, see ServiceConversationsFilter.outcomes), disconnect reasons, an hour range, days of week or a band of wait or of talk and hold; suitable for a page's first request. The other groupings read every conversation of the window on each request; request them when the user asks for them, not on page open. More than 1000 buckets is rejected with 400. A report reads one stored figure set per service per day. A request that would read more than 90,000 of them one by one is refused before it runs (ReportTimeoutException). A user token needs a premium licence; PBX, API-key and service tokens are not limited by licence. A service token together with user is bound by that user's licence, as a user token is. 503 when the permission check could not be completed; the request may be repeated. The generated clients repeat it on their own: with their default settings they make up to three attempts in all, with a short back-off between them, before the error reaches the caller. Figures without data: a count is always present where it applies, also where its type is optional; 0 means none was counted. A count that applies only to one grouping, base or requested option names it at the start of its description and is absent elsewhere. Any other figure the type requires is 0 when nothing happened. An optional average, share, percentile, longest or shortest value, or sum is absent when the conversations, rings or sessions it rests on are none, never 0 for that reason. A value the PBX did not report (a hold time, a ring length, a talk time) is left out of every figure and never counted as 0: a count says how many values a figure rests on (conversationsWithHoldData, answeredLastRingCount, answeredRingCount), and the averages and sums over them are absent when that count is 0. Where a member's description says otherwise, its description holds.

- operationId: `ListServiceConversationsAggregations`
- **Scopes**: `history:ListServiceConversationsAggregations`, `history:read`
- **Parameters**
  - `company` (query) — string — The unique identifier of the tenant when a service token is used. _(minLen=3; maxLen=30)_
  - `user` (query) — string — With a service token: the user on whose behalf the report is read; that user's company must equal `company`, and the user's licence (and, when added, rights and queue ACL) apply. Rejected with any other token. _(minLen=12; maxLen=12)_
- **Request body** (`application/json` — `ListServiceConversationsAggregationsRequestContent`) **(required)**
  - `filter` — ServiceConversationsFilter **(required)** — What the figures and the list are computed over: the window, the scope and the SLA thresholds. An omitted or empty list means no restriction. Members marked SLOW PATH cannot be answered from the daily pre-computed rows, so a request carrying one is computed from the individual conversations of the whole window; the list stays an index page.
    - `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
    - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day; toTime may end the last day early. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400. A period always starts at 00:00 of its first day, in the report's time zone; a start time within the first day is not supported. To report on part of a single day, use a one-day period with toTime.
      - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
      - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
      - `toTime` — string — Time of day the last day (to) ends at, exclusive, HH:MM in timeZone; the days before it stay whole. In the service-conversation reports a conversation of the last day counts only when it entered the service's queue before this time, the moment the window's dates are judged on; in the ListServiceUsers operations the period ends at this time (ServiceUsersFilter.date). Lets a window that includes today be compared with the same span of an earlier one: Monday 00:00 to Thursday 10:15 of this week against the same of the previous week. Omitted or 24:00: the last day is whole. 00:00 is rejected with 400 (send the day before as to), and so is a one-day window whose hourRange starts at or after toTime, which could hold no conversation. In the service-conversation reports, SLOW PATH for the last day only: the earlier days are still answered from the daily rows. _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
      - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
    - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted; a PBX of another company gives empty figures. Required with a service or API-key token.
    - `serviceIds` — array — Services (call groups, queues) to include, by id. _(maxItems=1000)_
      - _array of_ `string`
    - `extensions` — array — Users to include, by extension, across every service: the conversations one of them answered, and the conversations nobody answered that rang one of them. Only all-digit extensions are accepted. SLOW PATH. _(maxItems=1000)_
      - _array of_ `string`
    - `outcomes` — array — Keep the conversations of the counts named, combined with OR; each value selects the conversations of the ServiceConversationsCounts member of the same name (answered: completed + transferred). In ListServiceConversations every selection is a real filter: offered lists every conversation except the refused callers. In ListServiceConversationsAggregations a selection that covers every offered conversation and names neither refused nor refusedLost is no filter: offered itself, any list holding offered, received with overflow, or answered with forwarded, abandoned, unanswered and unknown. Such a request is answered as the request without outcomes, from the daily rows where that one is, with every figure the same except refused and refusedLost, which are 0; with groupBy service, a service whose callers were all refused is left out, since none of its conversations is selected. A selection of refused alone, or of refused with refusedLost, is answered from the daily rows in the metrics reads that use them (without groupBy, groupBy service without a base, groupBy period except granularity hour), when no day of the window was stored before refused callers were counted apart: refused and refusedLost are counted, and every other figure is that of no conversation. A window holding an older day is read call by call. lost, overflow, received and refusedLost are judged over the whole call, whatever services the request names. SLOW PATH, except a selection the aggregations answer as no filter, and a selection of refused callers answered from the daily rows or, in the wait ladder, without any read (see ServiceConversationsGroupByWaitTime). _(maxItems=1000)_
      - _array of_ `ServiceConversationsOutcome`
    - `hourRange` — ServiceConversationsHourRange — A time-of-day window: from inclusive, to exclusive, both HH:MM (24-hour); to may be 24:00; from must be before to.
      - `from` — string **(required)** _(pattern=^([01]\d|2[0-3]):[0-5]\d$)_
      - `to` — string **(required)** _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
    - `daysOfWeek` — array — ISO weekdays to include, 1 = Monday to 7 = Sunday, judged on the queue entry time in the window's timezone. SLOW PATH.
      - _array of_ `number`
    - `waitSecondsRange` — ServiceConversationsSecondsRange — A right-closed band of seconds, as the ladders cut them: more than from and at most to, except that a band from 0 includes a zero value; to omitted means no upper bound.
      - `from` — number **(required)** _(min=0; max=216000)_
      - `to` — number _(min=1; max=216000)_
    - `talkAndHoldSecondsRange` — ServiceConversationsSecondsRange — A right-closed band of seconds, as the ladders cut them: more than from and at most to, except that a band from 0 includes a zero value; to omitted means no upper bound.
      - `from` — number **(required)** _(min=0; max=216000)_
      - `to` — number _(min=1; max=216000)_
    - `disconnectReasons` — array — Keep only the conversations with these disconnect reasons (ServiceConversation.disconnectReason); an empty string keeps the conversations without one. SLOW PATH. _(maxItems=1000)_
      - _array of_ `string`
    - `slaSeconds` — number — SLA threshold in seconds, the default for every service not named in serviceSlaSeconds. A multiple of 5 from 5 to 120; 20 when omitted. _(default=20; min=5; max=120)_
    - `serviceSlaSeconds` — array — Per-service SLA thresholds overriding slaSeconds for the services named. A duplicate serviceId is rejected with 400. _(maxItems=1000)_
      - _array of_ `ServiceSlaSeconds`
        - `serviceId` — string **(required)**
        - `slaSeconds` — number **(required)** — This service's SLA threshold, seconds; the same rules as filter.slaSeconds. _(min=5; max=120)_
  - `groupBy` — union — The dimension of the aggregation buckets. Each member carries the settings of its grouping and no others.
    - _oneOf_ — exactly one of:
      - **`service`**
        - `service` — ServiceConversationsGroupByService **(required)**
          - `base` — string — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
      - **`period`**
        - `period` — ServiceConversationsGroupByPeriod **(required)**
          - `granularity` — string **(required)** — Time-bucketing axis. WEEK is ISO-8601, Monday-start. HOUR and DAY_OF_WEEK are recurring buckets (hour of day, ISO day 1-7) over the whole window. _(enum: `hour`, `day`, `week`, `month`, `dayOfWeek`)_
      - **`agent`**
        - `agent` — ServiceConversationsGroupByNoSettings **(required)** — A grouping without settings.
      - **`user`**
        - `user` — ServiceConversationsGroupByUser **(required)**
          - `includeRungUnanswered` — boolean — Also count, per user, the abandoned and unanswered conversations that rang the user (rungAbandonedOrUnanswered, rungAbandoned, rungUnanswered in the answered figures), and return a bucket for a user they rang who answered none: its answered counts are 0. Such buckets count toward the limit of 1000 buckets. Such a bucket's filter lists the user's answered conversations, so it matches none: list those conversations with outcomes abandoned and unanswered and extensions the user. Read in the same request and the same read of the window as the answered conversations. Off when omitted.
      - **`disconnectReason`**
        - `disconnectReason` — ServiceConversationsGroupByDisconnectReason **(required)**
          - `base` — string **(required)** — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
      - **`talkAndHoldTime`**
        - `talkAndHoldTime` — ServiceConversationsGroupByTalkAndHoldTime **(required)** — The ladder of talk and hold time: bandSteps bands of bandSeconds seconds, the last one open-ended; 20 x 7 by default.
          - `bandSeconds` — number _(default=20; min=1; max=3600)_
          - `bandSteps` — number _(default=7; min=1; max=60)_
      - **`waitTime`**
        - `waitTime` — ServiceConversationsGroupByWaitTime **(required)** — The wait ladder: bandSteps bands of bandSeconds seconds, the last one open-ended; 20 x 7 by default. bandSeconds must be a multiple of 5 and the closed bands must end at or under 120 s, else 400. With bands, the custom bands are counted instead and bandSeconds and bandSteps are ignored. With a selection of refused callers alone (filter.outcomes that selects refused callers only), the ladder has zero in every band, total 0 and, on the base answered, eligible 0, without reading the conversations: a refused caller never waited.
          - `base` — string **(required)** — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
          - `bandSeconds` — number _(default=20; min=5; max=120)_
          - `bandSteps` — number _(default=7; min=1; max=60)_
          - `bands` — array — Custom bands with uneven edges: in ascending order and contiguous, each band starting where the previous one ends (its fromSeconds equal to the previous band's toSeconds); only the last may leave toSeconds out. Anything else is rejected with 400. The buckets are one per band, in this order, count cumulative from the first band, and total is the conversations of the base within the bands. Every edge must be a multiple of 5 s at or under 120 s (an open last band may start at 120), else 400: the bands are served from the daily rows like the ladder. waitPercentiles is returned with custom bands too, over the whole base and not only the conversations inside the bands (see ListServiceConversationsAggregationsOutput.waitPercentiles). _(minItems=1; maxItems=20)_
            - _array of_ `ServiceConversationsWaitBand`
              - `fromSeconds` — number **(required)** _(min=0; max=216000)_
              - `toSeconds` — number — Above fromSeconds. Absent: every longer wait; only on the last band. _(min=1; max=216000)_
- **Response 200** (`ListServiceConversationsAggregationsResponseContent`)
  - `timeZone` — string **(required)** — The IANA timezone the dates and buckets of this response are in: the PBX's own zone unless the request named one of the zones that PBX has stamped.
  - `pbx` — string **(required)** — The PBX serial this response covers: from filter.pbx or from the caller's token.
  - `toTime` — string — The cut of the last day this response applied: filter.date.toTime, HH:MM. Absent when the request sent none or 24:00 (the whole last day). A response without it to a request that sent a cut was answered over the whole last day by a version that does not know toTime: a client must not compare it with a cut period. _(pattern=^([01]\d|2[0-3]):[0-5]\d$)_
  - `groupBy` — union — The dimension of the aggregation buckets. Each member carries the settings of its grouping and no others.
    - _oneOf_ — exactly one of:
      - **`service`**
        - `service` — ServiceConversationsGroupByService **(required)**
          - `base` — string — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
      - **`period`**
        - `period` — ServiceConversationsGroupByPeriod **(required)**
          - `granularity` — string **(required)** — Time-bucketing axis. WEEK is ISO-8601, Monday-start. HOUR and DAY_OF_WEEK are recurring buckets (hour of day, ISO day 1-7) over the whole window. _(enum: `hour`, `day`, `week`, `month`, `dayOfWeek`)_
      - **`agent`**
        - `agent` — ServiceConversationsGroupByNoSettings **(required)** — A grouping without settings.
      - **`user`**
        - `user` — ServiceConversationsGroupByUser **(required)**
          - `includeRungUnanswered` — boolean — Also count, per user, the abandoned and unanswered conversations that rang the user (rungAbandonedOrUnanswered, rungAbandoned, rungUnanswered in the answered figures), and return a bucket for a user they rang who answered none: its answered counts are 0. Such buckets count toward the limit of 1000 buckets. Such a bucket's filter lists the user's answered conversations, so it matches none: list those conversations with outcomes abandoned and unanswered and extensions the user. Read in the same request and the same read of the window as the answered conversations. Off when omitted.
      - **`disconnectReason`**
        - `disconnectReason` — ServiceConversationsGroupByDisconnectReason **(required)**
          - `base` — string **(required)** — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
      - **`talkAndHoldTime`**
        - `talkAndHoldTime` — ServiceConversationsGroupByTalkAndHoldTime **(required)** — The ladder of talk and hold time: bandSteps bands of bandSeconds seconds, the last one open-ended; 20 x 7 by default.
          - `bandSeconds` — number _(default=20; min=1; max=3600)_
          - `bandSteps` — number _(default=7; min=1; max=60)_
      - **`waitTime`**
        - `waitTime` — ServiceConversationsGroupByWaitTime **(required)** — The wait ladder: bandSteps bands of bandSeconds seconds, the last one open-ended; 20 x 7 by default. bandSeconds must be a multiple of 5 and the closed bands must end at or under 120 s, else 400. With bands, the custom bands are counted instead and bandSeconds and bandSteps are ignored. With a selection of refused callers alone (filter.outcomes that selects refused callers only), the ladder has zero in every band, total 0 and, on the base answered, eligible 0, without reading the conversations: a refused caller never waited.
          - `base` — string **(required)** — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
          - `bandSeconds` — number _(default=20; min=5; max=120)_
          - `bandSteps` — number _(default=7; min=1; max=60)_
          - `bands` — array — Custom bands with uneven edges: in ascending order and contiguous, each band starting where the previous one ends (its fromSeconds equal to the previous band's toSeconds); only the last may leave toSeconds out. Anything else is rejected with 400. The buckets are one per band, in this order, count cumulative from the first band, and total is the conversations of the base within the bands. Every edge must be a multiple of 5 s at or under 120 s (an open last band may start at 120), else 400: the bands are served from the daily rows like the ladder. waitPercentiles is returned with custom bands too, over the whole base and not only the conversations inside the bands (see ListServiceConversationsAggregationsOutput.waitPercentiles). _(minItems=1; maxItems=20)_
            - _array of_ `ServiceConversationsWaitBand`
              - `fromSeconds` — number **(required)** _(min=0; max=216000)_
              - `toSeconds` — number — Above fromSeconds. Absent: every longer wait; only on the last band. _(min=1; max=216000)_
  - `metrics` — ServiceConversationsMetrics — The metrics of a set of conversations. Every figure is per service conversation: a call that went through several services counts in each with that service's own wait and ringing, and a call that enters the same service again is counted again. The rates are fractions from 0 to 1 and do not share one base; each description opens with its formula. Each rate that describes how a conversation ended is over counts.offered: answeredRate, forwardedRate, abandonedRate and unansweredRate add up to 1 with the unknown conversations, and overflowRate is the part of abandonedRate + unansweredRate that a later service conversation followed. answeredRateOfReceived and lostRateOfReceived are over counts.received, the conversations that ended in this service or were forwarded from it before the answer: they add up to 1 with the forwarded and unknown conversations. The bases follow the nature of the number: what happened during the visit is over offered, where the call's wait ended is over received. answeredWithinRate and abandonedWithinRate are over sla.eligible; transferRate is over the answered conversations, heldRate over those with hold data. So on a row over several services, or with a call that entered the same service again, answeredRate is not the share of calls answered. Over several services or periods add the counts and divide once; never average the rates. A conversation without a reported hold time is left out of every hold figure; a hold of 0 counts as not held. Over days stored before refused callers and forwards before the answer were counted apart, a request answered from the stored days reads those days as they were stored: their refused callers and their forwards are unanswered conversations in every figure, the counts, the rates, sla (eligible included), the waits and their percentiles alike, a refused caller with a wait of 0; the same holds for the wait ladder of groupBy waitTime, its eligible and its shareOfEligible. A request read call by call counts them apart on those days too. Where a member says that refused callers or forwards are outside or inside a figure, it describes the days stored since.
    - `counts` — ServiceConversationsCounts **(required)** — Conversation counts by outcome. completed + transferred + forwarded + abandoned + unanswered + unknown = offered. Refused callers are outside offered: offered + refused is every caller that reached the service. Over days stored before refused callers and forwards were counted apart, a request answered from the stored days counts them in unanswered, here and in every other figure (see ServiceConversationsMetrics); one read call by call counts them apart. Conversations whose outcome could not be determined stay in the total as a count of their own and are left out of every average and SLA figure.
      - `offered` — number **(required)** — Every conversation, all outcomes, unknown included, refused callers not. offered + refused is every caller that reached the service.
      - `received` — number **(required)** — The conversations that ended in this service or were forwarded from it before the answer: offered - overflow = completed + transferred + forwarded + lost + unknown.
      - `completed` — number **(required)** — Answered by an agent and kept: the disconnect reason is neither TRANSFER nor FORWARD.
      - `transferred` — number **(required)** — Answered conversations that were handed on: transferred or parked. An answered conversation that ends with the reason FORWARD is counted here: a forward exists only before the answer.
      - `answered` — number **(required)** — Conversations an agent answered: completed + transferred, the conversations that filter.outcomes answered selects. A conversation forwarded before the answer is not answered (see forwarded), nor is a refused caller. Over days stored before refused callers and forwards were counted apart it adds the stored completed and transferred counts of those days, as for every other count, so the figure reads the same on every day.
      - `forwarded` — number **(required)** — Conversations sent on before anyone answered them: forwarded by a user or a rule while the caller waited or rang. Not answered, not transferred, not lost. On days stored before this figure existed, a request answered from the stored days counts such conversations in unanswered and 0 here; a request read call by call counts them here on those days too.
      - `abandoned` — number **(required)** — Nobody answered and the disconnect reason is a hang-up: the caller hung up, or a rule took the call out of the queue.
      - `shortAbandoned` — number **(required)** — Of abandoned, the conversations whose wait, ring included, was at most 5 seconds: the caller hung up so soon that the service had no chance to answer, whether the conversation was still waiting or already ringing.
      - `unanswered` — number **(required)** — Nobody answered and the wait ended for any other reason: a timeout, no agent left to take calls while the caller waited (reason EMPTY; the same state at the entry, JOINEMPTY, makes the caller refused instead), the caller leaving by a keypad option, or a reason the classification does not name. A conversation sent on before anyone answered is in forwarded, a caller the service refused at the entry in refused.
      - `unknown` — number **(required)** — Conversations whose outcome could not be determined from their events.
      - `lost` — number **(required)** — Of abandoned and unanswered, those that were the last service conversation of their call: no later service took the caller. Refused callers are not in it: refusedLost counts them.
      - `lostAbandoned` — number **(required)** — Of lost, those that were abandoned.
      - `lostUnanswered` — number **(required)** — Of lost, those that ended unanswered. lostAbandoned + lostUnanswered = lost.
      - `lostRung` — number — Of lost, the callers for whom at least one agent's phone rang. lost - lostRung were lost before any phone rang. Absent from a row that adds up a stored day from before this figure existed, also when the row's other days are read call by call: never a partial count. A row read call by call alone has it, whatever its days.
      - `overflow` — number **(required)** — abandoned + unanswered - lost: a later service conversation of the call followed, also when that later service refused the caller.
      - `overflowAnswered` — number — Of overflow, those for which a later service conversation of the same call was answered, whatever happened after that answer. Later means any later service conversation of the call, in another service or in this one again. On a row that also holds that later service, the same call is counted there in answered too, so overflowAnswered is never to be added to answered. A call passed on by several services counts once in each of them. Counted with the same lookup of the call's later service conversations that overflow already makes, and stored in the daily rows. Absent from a row that adds up a stored day from before this figure existed, also when the row's other days are read call by call: never a partial count. A row read call by call alone has it, whatever its days.
      - `overflowLost` — number — Of overflow, those for which no later service conversation of the same call was answered and the call's last service conversation was lost there: abandoned or unanswered (that service counts it in lost) or refused (that service counts it in refusedLost). Later means any later service conversation of the call, in another service or in this one again. On a row that also holds that last service, the same call is counted there in lost or refusedLost too, so overflowLost is never to be added to lost. A call passed on by several services counts once in each of them. The rest of overflow, overflow - overflowAnswered - overflowLost, is in neither count: the call left the services by a forward before the answer, or its last service conversation has an unknown outcome. Counted with the same lookup of the call's later service conversations that overflow already makes, and stored in the daily rows. Absent from a row that adds up a stored day from before this figure existed, also when the row's other days are read call by call: never a partial count. A row read call by call alone has it, whatever its days.
      - `refused` — number **(required)** — Callers the service refused at the entry: no agent could take calls (reason JOINEMPTY), or the service already held its maximum of waiting callers (reason FULL). They never waited in the service and are in no other count, average, rate or service-level figure of this block. On days stored before refused callers were counted apart, a request answered from the stored days counts them in unanswered and 0 here; a request read call by call counts them here on those days too. 0 when filter.outcomes covers every offered conversation without naming refused or refusedLost (see ServiceConversationsFilter.outcomes).
      - `refusedLost` — number **(required)** — Of refused, those no later service conversation followed: with lost, the callers this service was the last to see and nobody answered. On days stored before refused callers were counted apart, a request answered from the stored days counts 0 here; a request read call by call counts them here on those days too. 0 when filter.outcomes covers every offered conversation without naming refused or refusedLost (see ServiceConversationsFilter.outcomes).
    - `sla` — ServiceConversationsSlaCounts **(required)** — The SLA counts. Over several services or periods, add the counts first and divide once; never average the rates.
      - `thresholdSeconds` — number **(required)** — The default threshold that applied; in a service bucket, that service's own threshold.
      - `answeredWithin` — number **(required)** — Completed or transferred conversations whose wait, ring included, is at most the threshold of their service.
      - `abandonedWithin` — number **(required)** — Abandoned conversations whose wait is at most the threshold of their service, without the short abandons.
      - `eligible` — number **(required)** — The conversations the service level counts: completed + transferred + forwarded + abandoned (minus the abandons within the first seconds) + unanswered. A conversation forwarded before the answer counts as not answered within the threshold. Refused callers and the unknown outcome are outside it.
      - `serviceSlaSeconds` — array — Present only when the request sent serviceSlaSeconds: the overrides that applied, i.e. for services with at least one conversation in the window.
        - _array of_ `ServiceSlaSeconds`
          - `serviceId` — string **(required)**
          - `slaSeconds` — number **(required)** — This service's SLA threshold, seconds; the same rules as filter.slaSeconds. _(min=5; max=120)_
    - `answeredRate` — number — counts.answered / counts.offered: the share of the conversations offered to the service that an agent answered. A conversation that left unanswered for a later service conversation stays in the base (see overflowRate). On a row over several services a call counts once in each service it entered, so this share falls with every service passed; answeredRateOfReceived does not. _(format=double)_
    - `forwardedRate` — number — counts.forwarded / counts.offered: the share of the offered conversations forwarded before anyone answered them. _(format=double)_
    - `abandonedRate` — number — counts.abandoned / counts.offered: the share of the offered conversations whose caller hung up before an answer. The short abandons are in it (abandonedWithinRate leaves them out). _(format=double)_
    - `unansweredRate` — number — counts.unanswered / counts.offered: the share of the offered conversations whose wait ended without an answer for a reason other than a hang-up. Abandoned conversations are not in it. _(format=double)_
    - `overflowRate` — number — counts.overflow / counts.offered: the share of the offered conversations that nobody answered here and that a later service conversation of the same call followed, in another service or in this one again, whatever happened there. A conversation forwarded before the answer is in forwardedRate; one that ended in voicemail, at an external number or at any destination that is not a service is in counts.lost. counts.overflow + counts.lost = counts.abandoned + counts.unanswered. _(format=double)_
    - `answeredRateOfReceived` — number — counts.answered / counts.received: of the conversations that ended in the service or were forwarded from it before the answer, the share an agent answered. On a row that holds the last service of its calls it is close to the share of callers answered; on a service that passes most callers on it is high over a small base, so read it with overflowRate. _(format=double)_
    - `lostRateOfReceived` — number — counts.lost / counts.received: of the conversations that ended in the service or were forwarded from it before the answer, the share that ended abandoned or unanswered here with no later service conversation of the call following it. Forwarded and unknown conversations are in the base but not in lost. A lost call is counted once, at its last service conversation, so the share does not change with the number of services the call passed through. Refused callers are in neither count (see counts.refusedLost). It describes the callers only when the selection holds the last service of their calls. _(format=double)_
    - `answeredWithinRate` — number — sla.answeredWithin / sla.eligible: the service level. _(format=double)_
    - `abandonedWithinRate` — number — sla.abandonedWithin / sla.eligible. The short abandons are outside both the numerator and the base, while abandonedRate counts them. _(format=double)_
    - `transferRate` — number — counts.transferred / counts.answered: the share of the answered conversations that were handed on. The same formula as the answered breakdown's transferRate and ListServiceUsersAggregations' transferRate. _(format=double)_
    - `heldRate` — number — heldConversations / conversationsWithHoldData: the share of the answered conversations with hold data that were put on hold. The same formula as ListServiceUsersAggregations' heldRate. _(format=double)_
    - `avgWaitMs` — number — Average wait, ring included, over the conversations whose outcome could be determined. Forwarded conversations are in it; refused callers are not. _(format=double)_
    - `maxWaitMs` — number — The longest wait over the same conversations as avgWaitMs.
    - `answeredAvgWaitMs` — number — Average wait over completed and transferred conversations. _(format=double)_
    - `answeredMaxWaitMs` — number — The longest wait over completed and transferred conversations.
    - `abandonedOrUnansweredAvgWaitMs` — number — Average wait over abandoned and unanswered conversations together. _(format=double)_
    - `abandonedOrUnansweredMaxWaitMs` — number — The longest wait over abandoned and unanswered conversations together.
    - `abandonedAvgWaitMs` — number — Average wait over abandoned conversations only: how long callers held before giving up. _(format=double)_
    - `answeredMedianWaitMs` — number — The median of the wait of the answered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service.
    - `answeredP90WaitMs` — number — The 90th percentile of the wait of the answered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service.
    - `abandonedOrUnansweredMedianWaitMs` — number — The median of the wait of the abandoned and unanswered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service. Over days stored before refused callers and forwards were counted apart, this side still holds those days' refused callers (wait 0) and forwards.
    - `abandonedOrUnansweredP90WaitMs` — number — The 90th percentile of the wait of the abandoned and unanswered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service. Over days stored before refused callers and forwards were counted apart, this side still holds those days' refused callers (wait 0) and forwards.
    - `avgTalkAndHoldMs` — number — Average talk and hold time over completed and transferred conversations. _(format=double)_
    - `totalTalkAndHoldMs` — number — Total talk and hold time over completed and transferred conversations.
    - `avgHoldMs` — number — Average hold time per conversation put on hold: total hold time over the answered conversations whose hold time is above 0. It leaves out the conversations never put on hold. _(format=double)_
    - `avgHoldPerAnsweredMs` — number — Average hold time per answered conversation: totalHoldMs / conversationsWithHoldData. Conversations never put on hold count with 0. _(format=double)_
    - `totalHoldMs` — number — Total hold time over the completed and transferred conversations counted in conversationsWithHoldData.
    - `conversationsWithHoldData` — number — Answered conversations for which the PBX reported a hold time, 0 included. The base of heldRate.
    - `heldConversations` — number — Completed and transferred conversations put on hold at least once.
    - `totalHoldCount` — number — Times the customers were put on hold, over the completed and transferred conversations whose hold count is known.
    - `avgHoldCount` — number — Average number of holds per conversation put on hold. _(format=double)_
    - `maxHoldMs` — number — The longest single hold over completed and transferred conversations.
    - `endedOnHold` — number — Answered conversations that ended while the caller was on hold: the caller hung up during the hold. A part of completed, not a lost call.
    - `avgTalkMs` — number — Average talk time without hold (talkAndHold minus hold) over the completed and transferred conversations counted in conversationsWithHoldData. _(format=double)_
    - `totalTalkMs` — number — Total talk time without hold over the completed and transferred conversations counted in conversationsWithHoldData.
    - `avgRingMs` — number — The service's ring time: from the first ring to any agent to the answer or the end, over the conversations of known outcome that rang an agent. _(format=double)_
    - `avgAnsweringAgentRingToAnswerMs` — number — From the first ring of the agent who answered to the answer, over completed and transferred conversations that carry one. _(format=double)_
    - `avgAnsweringAgentRingMs` — number — How long the answering agent's phone actually rang, over completed and transferred conversations that carry one. The same idea as ListServiceUsersAggregations' answeredRingSumMs / answeredRingCount (avgAnsweredRingSumMs), measured from different data. _(format=double)_
    - `abandonedAvgStartPosition` — number — Average queue position on entry, over abandoned conversations. _(format=double)_
    - `abandonedAvgFinalPosition` — number — Average queue position when the conversation ended, over abandoned conversations. _(format=double)_
    - `maxStartPosition` — number **(required)** — The highest place in line any caller had on joining, over every conversation; with several services, the busiest one's.
    - `maxStartPositionAnswered` — number **(required)** — The deepest place in line on joining, over completed and transferred conversations.
    - `maxStartPositionAbandonedOrUnanswered` — number **(required)** — The deepest place in line on joining, over abandoned and unanswered conversations.
    - `maxFinalPositionAbandoned` — number **(required)** — The deepest place in line when the caller hung up while waiting.
    - `maxFinalPositionUnanswered` — number **(required)** — The deepest place in line when the wait ended unanswered.
  - `total` — number — Set with a breakdown or a wait ladder (bucket figures answered, unanswered or waitBand): the conversations the buckets count together; a bucket's share of them is its count divided by total. A wait ladder over the base answered also gives each band's share of the conversations the service level counts: shareOfEligible, its count divided by eligible. With agent and user only conversations with a recorded answering agent are in a bucket, so total can be lower than the answered count.
  - `waitPercentiles` — ServiceConversationsWaitPercentiles — Percentiles of the wait, ring included, over the conversations of a wait ladder's base, with the bandSeconds ladder or with custom bands: the same figures for the same filter whichever bands are asked, since they come from the five-second wait histogram the bands are counted from and cover every conversation of the base, also one that lies outside custom bands that do not start at 0. A value is interpolated within its five seconds; a percentile that falls above 120 s, the histogram's last closed slot, is absent, as are both when the base has no conversation.
    - `medianWaitMs` — number — Half of the conversations waited at most this long.
    - `p90WaitMs` — number — Nine in ten of the conversations waited at most this long.
  - `eligible` — number — Set with groupBy waitTime over the base answered, with the bandSeconds ladder or custom bands: the conversations the service level counts, the sla.eligible of the same filter (it follows filter.outcomes as sla.eligible does; conversations forwarded before the answer are in it). The base of each band's shareOfEligible. Not set for the base unanswered.
  - `offered` — number — Set with groupBy disconnectReason, ignoring filter.outcomes and the lost and overflow narrowings it names: the offered conversations of the request's filter with every other restriction kept, counted with the buckets in the same read; the base of each bucket's shareOfOffered.
  - `buckets` — array — Set with groupBy: one bucket per value, in the order of the dimension (services and agents by id, periods by time, bands by band number, disconnect reasons by count, highest first). Bands and periods are dense: an empty one has zero counts.
    - _array of_ `ServiceConversationsBucket`
      - `key` — string **(required)** — Identifies the bucket within the response: the serviceId (service), the period key (period: HH:00, 1-7, YYYY-MM-DD, YYYY-Www or YYYY-MM), the agent's id (agent), the extension (user), outcome/disconnectReason (disconnectReason), or the band number from 1 (talkAndHoldTime, waitTime).
      - `group` — union **(required)** — What a bucket is: the member is the one of the request's groupBy.
        - _oneOf_ — exactly one of:
          - **`service`**
            - `service` — ServiceConversationsServiceGroup **(required)**
              - `serviceId` — string **(required)**
              - `serviceName` — string — The service's name as stored with its conversations. Absent when the PBX sent none.
          - **`period`**
            - `period` — ServiceConversationsPeriodGroup **(required)**
              - `sortKey` — number **(required)** — The bucket's place in the series, counted from 1; the buckets are returned in this order.
              - `bucketStart` — string — Set with granularity day, week or month: the bucket's local start. _(format=date-time)_
          - **`agent`**
            - `agent` — ServiceConversationsAgentGroup **(required)**
              - `agent` — ServiceConversationAgent **(required)** — Who a service agent is: a user as a member of one service.
                - _(nesting depth limit — see `ServiceConversationAgent` in the Schemas appendix)_
              - `serviceId` — string **(required)** — The service the agent is a member of.
              - `serviceName` — string
          - **`user`**
            - `user` — ServiceConversationsUserGroup **(required)** — A user across every service of the filter.
              - `userExtension` — string **(required)**
              - `name` — string — A non-empty name the conversations of the window carry for this user; resolve the display name from the PBX user list by extension and use this as the fallback.
          - **`disconnectReason`**
            - `disconnectReason` — ServiceConversationsDisconnectReasonGroup **(required)**
              - `outcome` — string **(required)** — The outcome value.
              - `disconnectReason` — string — The disconnect reason beside the outcome. Absent for the conversations without one.
          - **`talkAndHoldTime`**
            - `talkAndHoldTime` — ServiceConversationsTalkAndHoldBand **(required)** — A band of talk and hold time: bandNo from 1, fromSeconds and toSeconds inclusive, toSeconds absent on the open last band.
              - `bandNo` — number **(required)**
              - `fromSeconds` — number **(required)** — Lowest whole second in the band. Band 1 starts at 1 but also holds the conversations with under 1 s.
              - `toSeconds` — number — Highest whole second in the band. Absent on the last band.
          - **`waitTime`**
            - `waitTime` — ServiceConversationsWaitBandGroup **(required)**
              - `bandNo` — number **(required)**
              - `fromSeconds` — number — Set with custom bands: the band's lower bound, seconds, exclusive (a band from 0 also holds a zero wait).
              - `withinSeconds` — number — The band's upper bound, seconds. Absent on the open last band.
      - `figures` — union **(required)** — What a bucket counts. metrics: service without a base, and period. answered and unanswered: the breakdown of that base (agent, user, disconnectReason, talkAndHoldTime, and service with a base). waitBand: waitTime.
        - _oneOf_ — exactly one of:
          - **`metrics`**
            - `metrics` — ServiceConversationsMetrics **(required)** — The metrics of a set of conversations. Every figure is per service conversation: a call that went through several services counts in each with that service's own wait and ringing, and a call that enters the same service again is counted again. The rates are fractions from 0 to 1 and do not share one base; each description opens with its formula. Each rate that describes how a conversation ended is over counts.offered: answeredRate, forwardedRate, abandonedRate and unansweredRate add up to 1 with the unknown conversations, and overflowRate is the part of abandonedRate + unansweredRate that a later service conversation followed. answeredRateOfReceived and lostRateOfReceived are over counts.received, the conversations that ended in this service or were forwarded from it before the answer: they add up to 1 with the forwarded and unknown conversations. The bases follow the nature of the number: what happened during the visit is over offered, where the call's wait ended is over received. answeredWithinRate and abandonedWithinRate are over sla.eligible; transferRate is over the answered conversations, heldRate over those with hold data. So on a row over several services, or with a call that entered the same service again, answeredRate is not the share of calls answered. Over several services or periods add the counts and divide once; never average the rates. A conversation without a reported hold time is left out of every hold figure; a hold of 0 counts as not held. Over days stored before refused callers and forwards before the answer were counted apart, a request answered from the stored days reads those days as they were stored: their refused callers and their forwards are unanswered conversations in every figure, the counts, the rates, sla (eligible included), the waits and their percentiles alike, a refused caller with a wait of 0; the same holds for the wait ladder of groupBy waitTime, its eligible and its shareOfEligible. A request read call by call counts them apart on those days too. Where a member says that refused callers or forwards are outside or inside a figure, it describes the days stored since.
              - `counts` — ServiceConversationsCounts **(required)** — Conversation counts by outcome. completed + transferred + forwarded + abandoned + unanswered + unknown = offered. Refused callers are outside offered: offered + refused is every caller that reached the service. Over days stored before refused callers and forwards were counted apart, a request answered from the stored days counts them in unanswered, here and in every other figure (see ServiceConversationsMetrics); one read call by call counts them apart. Conversations whose outcome could not be determined stay in the total as a count of their own and are left out of every average and SLA figure.
                - _(nesting depth limit — see `ServiceConversationsCounts` in the Schemas appendix)_
              - `sla` — ServiceConversationsSlaCounts **(required)** — The SLA counts. Over several services or periods, add the counts first and divide once; never average the rates.
                - _(nesting depth limit — see `ServiceConversationsSlaCounts` in the Schemas appendix)_
              - `answeredRate` — number — counts.answered / counts.offered: the share of the conversations offered to the service that an agent answered. A conversation that left unanswered for a later service conversation stays in the base (see overflowRate). On a row over several services a call counts once in each service it entered, so this share falls with every service passed; answeredRateOfReceived does not. _(format=double)_
              - `forwardedRate` — number — counts.forwarded / counts.offered: the share of the offered conversations forwarded before anyone answered them. _(format=double)_
              - `abandonedRate` — number — counts.abandoned / counts.offered: the share of the offered conversations whose caller hung up before an answer. The short abandons are in it (abandonedWithinRate leaves them out). _(format=double)_
              - `unansweredRate` — number — counts.unanswered / counts.offered: the share of the offered conversations whose wait ended without an answer for a reason other than a hang-up. Abandoned conversations are not in it. _(format=double)_
              - `overflowRate` — number — counts.overflow / counts.offered: the share of the offered conversations that nobody answered here and that a later service conversation of the same call followed, in another service or in this one again, whatever happened there. A conversation forwarded before the answer is in forwardedRate; one that ended in voicemail, at an external number or at any destination that is not a service is in counts.lost. counts.overflow + counts.lost = counts.abandoned + counts.unanswered. _(format=double)_
              - `answeredRateOfReceived` — number — counts.answered / counts.received: of the conversations that ended in the service or were forwarded from it before the answer, the share an agent answered. On a row that holds the last service of its calls it is close to the share of callers answered; on a service that passes most callers on it is high over a small base, so read it with overflowRate. _(format=double)_
              - `lostRateOfReceived` — number — counts.lost / counts.received: of the conversations that ended in the service or were forwarded from it before the answer, the share that ended abandoned or unanswered here with no later service conversation of the call following it. Forwarded and unknown conversations are in the base but not in lost. A lost call is counted once, at its last service conversation, so the share does not change with the number of services the call passed through. Refused callers are in neither count (see counts.refusedLost). It describes the callers only when the selection holds the last service of their calls. _(format=double)_
              - `answeredWithinRate` — number — sla.answeredWithin / sla.eligible: the service level. _(format=double)_
              - `abandonedWithinRate` — number — sla.abandonedWithin / sla.eligible. The short abandons are outside both the numerator and the base, while abandonedRate counts them. _(format=double)_
              - `transferRate` — number — counts.transferred / counts.answered: the share of the answered conversations that were handed on. The same formula as the answered breakdown's transferRate and ListServiceUsersAggregations' transferRate. _(format=double)_
              - `heldRate` — number — heldConversations / conversationsWithHoldData: the share of the answered conversations with hold data that were put on hold. The same formula as ListServiceUsersAggregations' heldRate. _(format=double)_
              - `avgWaitMs` — number — Average wait, ring included, over the conversations whose outcome could be determined. Forwarded conversations are in it; refused callers are not. _(format=double)_
              - `maxWaitMs` — number — The longest wait over the same conversations as avgWaitMs.
              - `answeredAvgWaitMs` — number — Average wait over completed and transferred conversations. _(format=double)_
              - `answeredMaxWaitMs` — number — The longest wait over completed and transferred conversations.
              - `abandonedOrUnansweredAvgWaitMs` — number — Average wait over abandoned and unanswered conversations together. _(format=double)_
              - `abandonedOrUnansweredMaxWaitMs` — number — The longest wait over abandoned and unanswered conversations together.
              - `abandonedAvgWaitMs` — number — Average wait over abandoned conversations only: how long callers held before giving up. _(format=double)_
              - `answeredMedianWaitMs` — number — The median of the wait of the answered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service.
              - `answeredP90WaitMs` — number — The 90th percentile of the wait of the answered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service.
              - `abandonedOrUnansweredMedianWaitMs` — number — The median of the wait of the abandoned and unanswered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service. Over days stored before refused callers and forwards were counted apart, this side still holds those days' refused callers (wait 0) and forwards.
              - `abandonedOrUnansweredP90WaitMs` — number — The 90th percentile of the wait of the abandoned and unanswered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service. Over days stored before refused callers and forwards were counted apart, this side still holds those days' refused callers (wait 0) and forwards.
              - `avgTalkAndHoldMs` — number — Average talk and hold time over completed and transferred conversations. _(format=double)_
              - `totalTalkAndHoldMs` — number — Total talk and hold time over completed and transferred conversations.
              - `avgHoldMs` — number — Average hold time per conversation put on hold: total hold time over the answered conversations whose hold time is above 0. It leaves out the conversations never put on hold. _(format=double)_
              - `avgHoldPerAnsweredMs` — number — Average hold time per answered conversation: totalHoldMs / conversationsWithHoldData. Conversations never put on hold count with 0. _(format=double)_
              - `totalHoldMs` — number — Total hold time over the completed and transferred conversations counted in conversationsWithHoldData.
              - `conversationsWithHoldData` — number — Answered conversations for which the PBX reported a hold time, 0 included. The base of heldRate.
              - `heldConversations` — number — Completed and transferred conversations put on hold at least once.
              - `totalHoldCount` — number — Times the customers were put on hold, over the completed and transferred conversations whose hold count is known.
              - `avgHoldCount` — number — Average number of holds per conversation put on hold. _(format=double)_
              - `maxHoldMs` — number — The longest single hold over completed and transferred conversations.
              - `endedOnHold` — number — Answered conversations that ended while the caller was on hold: the caller hung up during the hold. A part of completed, not a lost call.
              - `avgTalkMs` — number — Average talk time without hold (talkAndHold minus hold) over the completed and transferred conversations counted in conversationsWithHoldData. _(format=double)_
              - `totalTalkMs` — number — Total talk time without hold over the completed and transferred conversations counted in conversationsWithHoldData.
              - `avgRingMs` — number — The service's ring time: from the first ring to any agent to the answer or the end, over the conversations of known outcome that rang an agent. _(format=double)_
              - `avgAnsweringAgentRingToAnswerMs` — number — From the first ring of the agent who answered to the answer, over completed and transferred conversations that carry one. _(format=double)_
              - `avgAnsweringAgentRingMs` — number — How long the answering agent's phone actually rang, over completed and transferred conversations that carry one. The same idea as ListServiceUsersAggregations' answeredRingSumMs / answeredRingCount (avgAnsweredRingSumMs), measured from different data. _(format=double)_
              - `abandonedAvgStartPosition` — number — Average queue position on entry, over abandoned conversations. _(format=double)_
              - `abandonedAvgFinalPosition` — number — Average queue position when the conversation ended, over abandoned conversations. _(format=double)_
              - `maxStartPosition` — number **(required)** — The highest place in line any caller had on joining, over every conversation; with several services, the busiest one's.
              - `maxStartPositionAnswered` — number **(required)** — The deepest place in line on joining, over completed and transferred conversations.
              - `maxStartPositionAbandonedOrUnanswered` — number **(required)** — The deepest place in line on joining, over abandoned and unanswered conversations.
              - `maxFinalPositionAbandoned` — number **(required)** — The deepest place in line when the caller hung up while waiting.
              - `maxFinalPositionUnanswered` — number **(required)** — The deepest place in line when the wait ended unanswered.
          - **`answered`**
            - `answered` — ServiceConversationsAnsweredFigures **(required)** — The breakdown figures of a bucket over answered conversations. A conversation without a reported hold time is left out of every hold figure; a hold of 0 counts as not held.
              - `conversations` — number **(required)** — Conversations in this bucket; summed over the buckets it is total.
              - `completed` — number **(required)** — The completed ones. completed + transferred = conversations.
              - `transferred` — number **(required)** — The transferred ones.
              - `avgWaitMs` — number — Average wait, ring included. _(format=double)_
              - `maxWaitMs` — number — The longest wait.
              - `totalWaitMs` — number — Sum of the waits; avgWaitMs times conversations.
              - `avgTalkAndHoldMs` — number — Average talk and hold time. _(format=double)_
              - `totalTalkAndHoldMs` — number — Total talk and hold time.
              - `avgHoldMs` — number — Average hold time per conversation put on hold: total hold time over the answered conversations whose hold time is above 0. It leaves out the conversations never put on hold. _(format=double)_
              - `avgHoldPerAnsweredMs` — number — Average hold time per answered conversation: totalHoldMs / conversationsWithHoldData. Conversations never put on hold count with 0. _(format=double)_
              - `heldRate` — number — heldConversations / conversationsWithHoldData: the share of this bucket's answered conversations with hold data that were put on hold; 0 to 1. The same formula as ListServiceUsersAggregations' heldRate; the same figure as the metrics' heldRate. _(format=double)_
              - `totalHoldMs` — number — Total hold time over the conversations counted in conversationsWithHoldData.
              - `conversationsWithHoldData` — number — Answered conversations for which the PBX reported a hold time, 0 included. The base of the held share.
              - `heldConversations` — number — Conversations put on hold at least once.
              - `totalHoldCount` — number — Times the customers were put on hold, over the conversations whose hold count is known.
              - `avgHoldCount` — number — Average number of holds per conversation put on hold. _(format=double)_
              - `maxHoldMs` — number — The longest single hold.
              - `endedOnHold` — number — Answered conversations that ended while the caller was on hold: the caller hung up during the hold. A part of completed, not a lost call.
              - `totalTalkMs` — number — Total talk time without hold (talkAndHold minus hold) over the conversations counted in conversationsWithHoldData.
              - `avgTalkMs` — number — Average talk time without hold (talkAndHold minus hold) over the conversations counted in conversationsWithHoldData. _(format=double)_
              - `totalAnsweringAgentRingToAnswerMs` — number — Sum of the ring-to-answer times of the answering agents, over the conversations that carry one.
              - `totalAnsweringAgentRingMs` — number — Sum of the times the answering agents' phones actually rang, over the conversations that carry one.
              - `avgAnsweringAgentRingToAnswerMs` — number — Average ring-to-answer time of the answering agents, over the conversations that carry one: the same conversations as totalAnsweringAgentRingToAnswerMs, which conversations can outnumber. _(format=double)_
              - `avgAnsweringAgentRingMs` — number — Average time the answering agents' phones actually rang, over the conversations that carry one: the same conversations as totalAnsweringAgentRingMs, which conversations can outnumber. The same idea as ListServiceUsersAggregations' answeredRingSumMs / answeredRingCount (avgAnsweredRingSumMs), measured from different data. _(format=double)_
              - `transferRate` — number — transferred / conversations: the share of this bucket's conversations that were handed on, over the bucket's own conversations (the answered ones, completed + transferred), 0 to 1. The base is the bucket, as ListServiceUsersAggregations' transferRate has the user's answered conversations. Set in every breakdown of the answered base; read per user with groupBy user. _(format=double)_
              - `avgFinalPosition` — number — With groupBy service: the average queue position at answer. _(format=double)_
              - `rungAbandonedOrUnanswered` — number — With groupBy user and includeRungUnanswered: the abandoned and unanswered conversations that rang this user, each once however often it rang the user, by the time the caller entered the service. A conversation that rang several users counts for each. A conversation a later service took (overflow) counts too; a conversation forwarded before the answer does not. filter.outcomes lostAbandoned and lostUnanswered keep only those no later service took. Only the conversations the filter selects: with filter.extensions, the users listed. rungAbandoned + rungUnanswered = rungAbandonedOrUnanswered. List them with ListServiceConversations, outcomes abandoned and unanswered and extensions this user; the bucket's own filter lists its answered conversations only.
              - `rungAbandoned` — number — With groupBy user and includeRungUnanswered: of rungAbandonedOrUnanswered, the abandoned ones: the caller hung up, or a rule took the call out of the service, at some moment after the user's phone rang; not necessarily while it rang.
              - `rungUnanswered` — number — With groupBy user and includeRungUnanswered: of rungAbandonedOrUnanswered, the unanswered ones: the service ended the conversation without an answer, also when it timed out to a later service (overflow); a conversation forwarded before the answer is not counted. The conversations do not tell whether the user's phone rang out or the user declined; ListServiceUsersAggregations (ringsFailed and ringsRejected) does.
          - **`unanswered`**
            - `unanswered` — ServiceConversationsUnansweredFigures **(required)** — The breakdown figures of a bucket over abandoned and unanswered conversations.
              - `conversations` — number **(required)** — Conversations in this bucket; summed over the buckets it is total.
              - `abandoned` — number — With groupBy service: the abandoned ones. abandoned + unanswered = conversations.
              - `unanswered` — number — With groupBy service: the unanswered ones.
              - `lost` — number — Those that were the last of their call.
              - `lostAbandoned` — number — Of lost, the abandoned ones.
              - `lostUnanswered` — number — Of lost, the unanswered ones.
              - `overflow` — number — Those a later service conversation followed. lost + overflow = conversations.
              - `avgWaitMs` — number — Average wait, ring included. _(format=double)_
              - `maxWaitMs` — number — The longest wait.
              - `totalWaitMs` — number — Sum of the waits; avgWaitMs times conversations.
              - `avgFinalPosition` — number — With groupBy service: the average queue position at exit, over abandoned conversations. _(format=double)_
          - **`waitBand`**
            - `waitBand` — ServiceConversationsWaitBandFigures **(required)** — The counts of one band of the cumulative wait ladder. count is cumulative (this band and every earlier one); delta is this band's own.
              - `count` — number **(required)**
              - `delta` — number **(required)**
              - `lost` — number — Base unanswered: of count, the lost conversations, cumulative.
              - `lostDelta` — number — Base unanswered: of delta, the lost conversations.
              - `overflow` — number — Base unanswered: of count, the overflow conversations, cumulative. lost + overflow = count.
              - `overflowDelta` — number — Base unanswered: of delta, the overflow conversations.
              - `shareOfEligible` — number — Base answered: count / eligible, the share of the conversations the service level counts; 0 to 1. With the band's withinSeconds as the threshold it equals answeredWithinRate when every service has that one threshold (the request sent no serviceSlaSeconds) and, with custom bands, the ladder starts at 0. Absent for the base unanswered, and when eligible is 0. _(format=double)_
      - `shareOfOffered` — number — Set with groupBy disconnectReason: this bucket's conversations / offered (the output's offered), 0 to 1. Absent in every other grouping. offered counts the offered conversations of the request's filter without its outcome selection (filter.outcomes, with the lost and overflow narrowings it names); every other restriction of the filter (window with toTime, services, extensions, hours, weekdays, wait and talk ranges, disconnect reasons) is kept. With an outcome selection the buckets count only the selected conversations, so their shares are of every offered conversation, not of the selection: a selection of lost conversations gives the share of the offered conversations that were lost for each reason. The base is not the answered or unanswered base the buckets are counted over, so the shares add up to less than 1 when conversations forwarded before the answer, conversations whose outcome is unknown, or those of the other base are left out of the breakdown (see ServiceConversationsGroupBy.disconnectReason). On days stored before refused callers were counted apart, offered and the buckets are counted call by call while counts.offered of the same filter is read from the stored days, so the shares may not add up to that tile. _(format=double)_
      - `filter` — ServiceConversationsFilter **(required)** — What the figures and the list are computed over: the window, the scope and the SLA thresholds. An omitted or empty list means no restriction. Members marked SLOW PATH cannot be answered from the daily pre-computed rows, so a request carrying one is computed from the individual conversations of the whole window; the list stays an index page.
        - `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
        - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day; toTime may end the last day early. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400. A period always starts at 00:00 of its first day, in the report's time zone; a start time within the first day is not supported. To report on part of a single day, use a one-day period with toTime.
          - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
          - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
          - `toTime` — string — Time of day the last day (to) ends at, exclusive, HH:MM in timeZone; the days before it stay whole. In the service-conversation reports a conversation of the last day counts only when it entered the service's queue before this time, the moment the window's dates are judged on; in the ListServiceUsers operations the period ends at this time (ServiceUsersFilter.date). Lets a window that includes today be compared with the same span of an earlier one: Monday 00:00 to Thursday 10:15 of this week against the same of the previous week. Omitted or 24:00: the last day is whole. 00:00 is rejected with 400 (send the day before as to), and so is a one-day window whose hourRange starts at or after toTime, which could hold no conversation. In the service-conversation reports, SLOW PATH for the last day only: the earlier days are still answered from the daily rows. _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
          - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
        - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted; a PBX of another company gives empty figures. Required with a service or API-key token.
        - `serviceIds` — array — Services (call groups, queues) to include, by id. _(maxItems=1000)_
          - _array of_ `string`
        - `extensions` — array — Users to include, by extension, across every service: the conversations one of them answered, and the conversations nobody answered that rang one of them. Only all-digit extensions are accepted. SLOW PATH. _(maxItems=1000)_
          - _array of_ `string`
        - `outcomes` — array — Keep the conversations of the counts named, combined with OR; each value selects the conversations of the ServiceConversationsCounts member of the same name (answered: completed + transferred). In ListServiceConversations every selection is a real filter: offered lists every conversation except the refused callers. In ListServiceConversationsAggregations a selection that covers every offered conversation and names neither refused nor refusedLost is no filter: offered itself, any list holding offered, received with overflow, or answered with forwarded, abandoned, unanswered and unknown. Such a request is answered as the request without outcomes, from the daily rows where that one is, with every figure the same except refused and refusedLost, which are 0; with groupBy service, a service whose callers were all refused is left out, since none of its conversations is selected. A selection of refused alone, or of refused with refusedLost, is answered from the daily rows in the metrics reads that use them (without groupBy, groupBy service without a base, groupBy period except granularity hour), when no day of the window was stored before refused callers were counted apart: refused and refusedLost are counted, and every other figure is that of no conversation. A window holding an older day is read call by call. lost, overflow, received and refusedLost are judged over the whole call, whatever services the request names. SLOW PATH, except a selection the aggregations answer as no filter, and a selection of refused callers answered from the daily rows or, in the wait ladder, without any read (see ServiceConversationsGroupByWaitTime). _(maxItems=1000)_
          - _array of_ `ServiceConversationsOutcome`
        - `hourRange` — ServiceConversationsHourRange — A time-of-day window: from inclusive, to exclusive, both HH:MM (24-hour); to may be 24:00; from must be before to.
          - `from` — string **(required)** _(pattern=^([01]\d|2[0-3]):[0-5]\d$)_
          - `to` — string **(required)** _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
        - `daysOfWeek` — array — ISO weekdays to include, 1 = Monday to 7 = Sunday, judged on the queue entry time in the window's timezone. SLOW PATH.
          - _array of_ `number`
        - `waitSecondsRange` — ServiceConversationsSecondsRange — A right-closed band of seconds, as the ladders cut them: more than from and at most to, except that a band from 0 includes a zero value; to omitted means no upper bound.
          - `from` — number **(required)** _(min=0; max=216000)_
          - `to` — number _(min=1; max=216000)_
        - `talkAndHoldSecondsRange` — ServiceConversationsSecondsRange — A right-closed band of seconds, as the ladders cut them: more than from and at most to, except that a band from 0 includes a zero value; to omitted means no upper bound.
          - `from` — number **(required)** _(min=0; max=216000)_
          - `to` — number _(min=1; max=216000)_
        - `disconnectReasons` — array — Keep only the conversations with these disconnect reasons (ServiceConversation.disconnectReason); an empty string keeps the conversations without one. SLOW PATH. _(maxItems=1000)_
          - _array of_ `string`
        - `slaSeconds` — number — SLA threshold in seconds, the default for every service not named in serviceSlaSeconds. A multiple of 5 from 5 to 120; 20 when omitted. _(default=20; min=5; max=120)_
        - `serviceSlaSeconds` — array — Per-service SLA thresholds overriding slaSeconds for the services named. A duplicate serviceId is rejected with 400. _(maxItems=1000)_
          - _array of_ `ServiceSlaSeconds`
            - `serviceId` — string **(required)**
            - `slaSeconds` — number **(required)** — This service's SLA threshold, seconds; the same rules as filter.slaSeconds. _(min=5; max=120)_
- Errors: `400`, `401`, `403`, `422`, `503`

#### `POST` `/v2/history/services/conversations/get`

One service conversation, looked up by key: its row, and with includeEvents also the steps of its life (INIT, WAIT, RING, REJECT, CANCEL, ANSWER, END) in time order, whole, never paged, with the agents they name. A step that concerns several agents is one event naming them all. Cheap. 404 when the conversation does not exist for the company. A user token needs a premium licence. A service token together with user is bound by that user's licence, as a user token is. 503 when the permission check could not be completed; the request may be repeated. The generated clients repeat it on their own: with their default settings they make up to three attempts in all, with a short back-off between them, before the error reaches the caller.

- operationId: `GetServiceConversation`
- **Scopes**: `history:GetServiceConversation`, `history:read`
- **Parameters**
  - `company` (query) — string — The unique identifier of the tenant when a service token is used. _(minLen=3; maxLen=30)_
  - `user` (query) — string — With a service token: the user on whose behalf the report is read; that user's company must equal `company`, and the user's licence (and, when added, rights and queue ACL) apply. Rejected with any other token. _(minLen=12; maxLen=12)_
- **Request body** (`application/json` — `GetServiceConversationRequestContent`) **(required)**
  - `target` — union **(required)** — Which service conversation: the member names the kind.
    - _oneOf_ — exactly one of:
      - **`call`**
        - `call` — ServiceConversationCallTarget **(required)** — The service conversation of one call flow.
          - `callId` — string **(required)** — The call's id, as in ServiceConversationCall.callId.
          - `flowIndex` — number **(required)** — The call flow, as in ServiceConversationCall.flowIndex. _(min=0)_
          - `serviceId` — string — The service, needed only in the rare case where one call flow entered two services. Absent: the service conversation that entered first.
  - `includeEvents` — boolean — True: the response also carries the conversation's lifecycle events. Absent or false: the row only.
- **Response 200** (`GetServiceConversationResponseContent`)
  - `conversation` — ServiceConversation **(required)** — One service conversation: the stay of one conversation in one service. The fields here hold for any kind of conversation; what is specific to a kind is in entity.
    - `entity` — union **(required)** — What is specific to a kind of conversation. A client must tolerate a member it does not know.
      - _oneOf_ — exactly one of:
        - **`call`**
          - `call` — ServiceConversationCall **(required)** — The call side of a service conversation: the call flow it belongs to, and what only a call has.
            - `callId` — string **(required)** — The call's id (its session id), shared by every flow of the call.
            - `flowIndex` — number **(required)** — The call flow, as in the call flow record: the PBX's step number within the call; not guaranteed to be consecutive.
            - `customer` — ServiceCustomer
              - `phone` — string **(required)**
              - `name` — string
            - `ringMs` — number — From the first ring to any agent to the answer or the end; inside waitMs. Absent when no agent was rung. The call flow record calls ringing connectTime.
            - `answeringAgentRingToAnswerMs` — number — From the first ring of the agent who answered to the answer. Absent when nobody answered or no ring was recorded for that agent.
            - `answeringAgentRingMs` — number — How long the answering agent's phone actually rang, its rings added up. Absent when nobody answered or no ring was recorded for that agent.
            - `totalQueueRingMs` — number **(required)** — The call's total ringing: ringMs summed over every service conversation of the call, services outside the filter included.
    - `serviceId` — string **(required)**
    - `serviceName` — string — The service's name as stored with the conversation. Absent when the PBX sent none.
    - `enteredAt` — string **(required)** — When the conversation joined the service's queue. _(format=date-time)_
    - `answeredAt` — string — When an agent answered. Absent when nobody did. _(format=date-time)_
    - `endedAt` — string **(required)** — When this conversation ended in the service. _(format=date-time)_
    - `waitMs` — number **(required)** — Time in the service's queue, from entering it to the answer or the exit. The call flow record calls this queueTime; its waitTime is the time in IVR.
    - `talkAndHoldMs` — number **(required)** — From the answer to the end, hold included; 0 when nobody answered. The call flow record's talkTime excludes hold.
    - `holdMs` — number — The part of talkAndHoldMs the caller spent on hold. Absent when nobody answered or the PBX did not send it.
    - `holdCount` — number — How many times the caller was put on hold. Absent when holdMs is.
    - `maxHoldMs` — number — The longest single hold. Absent when holdMs is.
    - `endedOnHold` — boolean — True when the caller hung up while on hold. False when the conversation left the service another way (a transfer, the agent hanging up), even with the caller on hold then. Absent when holdMs is.
    - `talkMs` — number — talkAndHoldMs minus holdMs: the talk without hold. Absent when holdMs is.
    - `durationMs` — number **(required)** — waitMs plus talkAndHoldMs.
    - `answered` — boolean **(required)** — True exactly when an agent of the service answered; an unknown row can have answered true.
    - `answeredBy` — ServiceConversationAgent — Who a service agent is: a user as a member of one service.
      - `id` — string **(required)** — The agent's id: the user as a member of this service.
      - `name` — string — The user's display name.
      - `userExtension` — string — The user's extension. An agent has no extension of its own; the same user has the same one in every service.
    - `agentsRung` — number **(required)** — How many different agents the service offered this conversation to.
    - `startPosition` — number — The place in line on joining, as the PBX sends it (1 = first).
    - `finalPosition` — number — The place in line when the wait ended, as the PBX sends it.
    - `outcome` — string **(required)** — completed | transferred | forwarded | refused | abandoned | unanswered | unknown. forwarded: sent on before anyone answered; an answered conversation that ended with the reason FORWARD is transferred. refused: the service refused the caller at the entry (reason JOINEMPTY or FULL). An open vocabulary: a client must tolerate a value not listed here.
    - `disconnectReason` — string — The reason the conversation left the service, as the PBX gave it on the END event, upper-cased: HANGUP, TRANSFER, FORWARD, PICKUP, TIMEOUT, EMPTY, EXITWITHKEY, JOINEMPTY, FULL, COMPATIBILITY, UNKNOWN. Absent when the END carried none.
    - `lost` — boolean — On abandoned, unanswered and refused rows: no later service conversation followed. Set on these rows only: true when this was the last service conversation of its conversation (lost; on a refused row, refusedLost), false when a later one followed (overflow on an abandoned or unanswered row).
    - `totalQueueWaitMs` — number **(required)** — The total queue wait: waitMs summed over every service conversation of the same conversation, services outside the filter included.
    - `serviceConversationsCount` — number **(required)** — How many service conversations the same conversation has, services outside the filter included.
  - `events` — array — Set when the request asked for them with includeEvents: the steps of its life in time order, whole; an empty list when there are none. The time to the next step is the next event's time.
    - _array of_ `ServiceConversationEvent`
      - `action` — string _(enum: `INIT`, `WAIT`, `RING`, `REJECT`, `CANCEL`, `ANSWER`, `END`)_
      - `reason` — string — The raw reason the PBX gave, upper-cased; on END it is the row's disconnectReason.
      - `queuePosition` — number — The place in line at this step, as the PBX sends it.
      - `relatedAgents` — array — The ids of the agents this step concerns: those offered the conversation, cancelled, or answering. Who they are is in the response's agents list. Absent on a step without an agent.
        - _array of_ `string`
      - `time` — string **(required)** — When the step happened. _(format=date-time)_
  - `agents` — array — Set with events: who the agents named in the events' relatedAgents are, each once.
    - _array of_ `ServiceConversationAgent`
      - `id` — string **(required)** — The agent's id: the user as a member of this service.
      - `name` — string — The user's display name.
      - `userExtension` — string — The user's extension. An agent has no extension of its own; the same user has the same one in every service.
- Errors: `400`, `401`, `403`, `404`, `422`, `503`

#### `POST` `/v2/history/services/users/aggregations`

Figures per user over the period: sessions, pauses, partial pauses, wrap-ups, talk and hold, idle time, answered conversations and the rings the user did not answer, with a totals block over the users of the request. A user here is a PBX user who works in the services (call groups, queues); an agent is that user in one service. Sessions and every time figure are computed on each request from the users' status changes with the two session timers of the filter, so the cost grows with the number of users and the length of the period, and a page should ask for the users it shows. figureGroups chooses what is computed: the ring figures alone are cheap, and can be split per day with groupBy. Unlike the buckets of ListServiceConversationsAggregations, the rows carry no ready-made filter. To list the rings behind a ring figure, call ListServiceUsersRings with the same filter and thresholds and the figure's name (a value of ServiceUserRingFigure) in figures; for one row, narrow filter.extensions to that row's user, and for one day's bucket, also set filter.date from and to to that day, keeping filter.date.toTime only when it is the period's last day. ringsMissed is listed with ringsFailed and ringsRejected together. A user token needs a premium licence. A service token together with `user` (the requesting user) is bound by that user's licence, the ACL right "Can use x-caracal" and the queue ACL, as a user token is. 503 when the permission check could not be completed; the request may be repeated. The generated clients repeat it on their own: with their default settings they make up to three attempts in all, with a short back-off between them, before the error reaches the caller. Figures without data: a count is always present where it applies, also where its type is optional; 0 means none was counted. A count that applies only to one grouping, base or requested option names it at the start of its description and is absent elsewhere. Any other figure the type requires is 0 when nothing happened. An optional average, share, percentile, longest or shortest value, or sum is absent when the conversations, rings or sessions it rests on are none, never 0 for that reason. A value the PBX did not report (a hold time, a ring length, a talk time) is left out of every figure and never counted as 0: a count says how many values a figure rests on (conversationsWithHoldData, answeredLastRingCount, answeredRingCount), and the averages and sums over them are absent when that count is 0. Where a member's description says otherwise, its description holds.

- operationId: `ListServiceUsersAggregations`
- **Scopes**: `history:ListServiceUsersAggregations`, `history:read`
- **Parameters**
  - `company` (query) — string — The unique identifier of the tenant when a service token is used. _(minLen=3; maxLen=30)_
  - `user` (query) — string — With a service token: the requesting user, on whose behalf the report is read; the users reported on are those of filter.extensions. The requesting user's company must equal `company`, and their licence, the ACL right "Can use x-caracal" and the queue ACL apply: a requesting user who may see no queue gets no figures from any queue; includeOtherServicesTalk with filter.serviceIds still adds each reported user's talk elsewhere as time. Rejected with any other token. _(minLen=12; maxLen=12)_
- **Request body** (`application/json` — `ListServiceUsersAggregationsRequestContent`) **(required)**
  - `filter` — ServiceUsersFilter **(required)** — What the ListServiceUsers operations are computed over: the kind of conversations, the period, the PBX, the users, the services and the two session timers.
    - `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
    - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day; toTime may end the last day early. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400. A period always starts at 00:00 of its first day, in the report's time zone; a start time within the first day is not supported. To report on part of a single day, use a one-day period with toTime.
      - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
      - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
      - `toTime` — string — Time of day the last day (to) ends at, exclusive, HH:MM in timeZone; the days before it stay whole. In the service-conversation reports a conversation of the last day counts only when it entered the service's queue before this time, the moment the window's dates are judged on; in the ListServiceUsers operations the period ends at this time (ServiceUsersFilter.date). Lets a window that includes today be compared with the same span of an earlier one: Monday 00:00 to Thursday 10:15 of this week against the same of the previous week. Omitted or 24:00: the last day is whole. 00:00 is rejected with 400 (send the day before as to), and so is a one-day window whose hourRange starts at or after toTime, which could hold no conversation. In the service-conversation reports, SLOW PATH for the last day only: the earlier days are still answered from the daily rows. _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
      - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
    - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted. Required with a service or API-key token.
    - `extensions` — array **(required)** — The users, by extension, digits only; a repeated extension counts once. Up to 50 users, and a period longer than 31 days takes 10 users or fewer (see date). ListServiceUsersAggregations with figureGroups rings alone, with or without include talkStats, takes up to 200 users for a period of up to 31 days, and up to 50 for a longer one. More users than the request allows is rejected with 400 naming the limit. The backend checks the company and limits the services to those the requesting user may see (see serviceIds), not the users: the client sends the users that the requesting user may see. A client that offers the PBX's current users cannot offer a user deleted since. _(minItems=1; maxItems=200)_
      - _array of_ `string`
    - `serviceIds` — array — Services (call groups, queues) to include, by id. With a list, every figure and row comes from the listed services only: sessions, pauses, partial pauses and wrap-ups from the user's status changes in them, merged over them by the same rules as without a list, and the conversations and rings of them. Nothing of the user's other services is returned, except their talk when includeOtherServicesTalk asks for it. Figures cover only the listed services: a user paused in every listed service counts as fully paused, and leaving them all ends the session, even if the user continues elsewhere. includeOtherServicesTalk adds talk elsewhere as time only. Absent or empty: every service of the user. A requesting user who may see only some services (the queue permissions of the services reports) gets the same rule over the services they may see: a listed service they may not see is left out, never refused, and without a list the report covers every service they may see. With none they may see, the report holds no figure, row or event of any service; the one exception is the talk in other services when a list was sent with includeOtherServicesTalk, which then counts every service as time only. _(maxItems=1000)_
      - _array of_ `string`
    - `sessionConnectionRecoverySeconds` — number — Connection recovery window, seconds, 0 to 7200; 120 when omitted: how long the user's phone may lose its connection before the session ends. A connection lost for longer ends the session at the moment of the loss (connectionLost); one back in time does not interrupt it. The PBX learns that a phone is gone only when it fails to ring it, and a paused user is not rung, so a phone lost during a pause leaves no trace. _(default=120; min=0; max=7200)_
    - `sessionInactivitySeconds` — number — Inactivity timeout, seconds, 300 to 43200; 7200 when omitted: after this long without an event the session ends at its last event. Events are joining or leaving a service; becoming reachable, paused in every service, unavailable or leaving all services; an answered conversation and its end. A ring is not an event, nor is a change of the pause reason, nor going from available to partially paused or back. The session never ends this way during an answered conversation. So waiting without events is not session time once the timeout has passed: against products that count all available time, this gives less session and idle time and more sessions. A user on a phone that stays registered, who never pauses and answers no conversation in the period, has no session. A pause in every service longer than the timeout ends the session at the pause's start (pauseOverInactivityTimeout), and that pause counts nothing; a partial pause never ends a session. _(default=7200; min=300; max=43200)_
  - `includeOtherServicesTalk` — boolean — A time figure option. With filter.serviceIds: also return ServiceUserTimeFigures.otherServicesTalkAndHoldMs, the user's talk in conversations of the services not listed, taken out of idle time. For a requesting user who may see only some services, the services not listed include those the user may not see. No effect without filter.serviceIds. Off when omitted.
  - `include` — array — Parts to add to each user's row, computed in the same request: pauseReasons adds ServiceUserTimeFigures.pauseReasons; sessionDays adds ServiceUserTimeFigures.sessionDays, the first and last session of each day, computed from the sessions the time figures build; talkStats adds the talk and hold percentiles, shortConversations and quickTransfers to each row and to the totals. pauseReasons and sessionDays need the time figures and talkStats the ring figures (see figureGroups): asked without them, the request is rejected with 400. talkStats reads the same ring rows as the ring figures and adds some work to them; ask for it only when the page shows it. A server that does not know a value yet rejects the request with 400, so a client built against a newer contract must expect a 400 from an older server. Absent or empty: the rows without them.
    - _array of_ `ServiceUsersAggregationsInclude`
  - `figureGroups` — array — Which figure groups to compute. rings: the figures counted from the user's rings, cheap: reads the ring rows only. time: the figures of the user's sessions, expensive: rebuilds every session of every listed user over the whole period. The time figures are the expensive part of this report: ask for rings alone when no time figure is shown, and for each part only what the page shows. Each is a group of ServiceUserFigures and ServiceUsersTotals (rings, time): a group not asked for is absent, a group returned is whole, so a missing figure is never shown as 0. include pauseReasons, include sessionDays and includeOtherServicesTalk need time, include talkStats needs rings: asked without it, the request is rejected with 400, not ignored. A server that does not know a value yet rejects the request with 400, so a client built against a newer contract must expect a 400 from an older server. Absent or empty: both. _(maxItems=2)_
    - _array of_ `ServiceUsersFigureGroup`
  - `groupBy` — union — How ListServiceUsersAggregations splits the period, in the words of ListServiceConversationsAggregations.groupBy. Only period with granularity day is accepted today; any other value is rejected with 400.
    - _oneOf_ — exactly one of:
      - **`period`**
        - `period` — ServiceConversationsGroupByPeriod **(required)**
          - `granularity` — string **(required)** — Time-bucketing axis. WEEK is ISO-8601, Monday-start. HOUR and DAY_OF_WEEK are recurring buckets (hour of day, ISO day 1-7) over the whole window. _(enum: `hour`, `day`, `week`, `month`, `dayOfWeek`)_
  - `shortConversationSeconds` — number — With include talkStats: an answered conversation with talk and hold under this many seconds is a short conversation (ServiceUserRingFigures.shortConversations). 1 to 600; 10 when omitted; anything else is rejected with 400. No effect without talkStats. _(default=10; min=1; max=600)_
  - `quickTransferSeconds` — number — With include talkStats: a transferred conversation with talk and hold under this many seconds is a quick transfer (ServiceUserRingFigures.quickTransfers). 1 to 600; 30 when omitted; anything else is rejected with 400. No effect without talkStats. _(default=30; min=1; max=600)_
  - `perUserMinimumAnswered` — number — The answered conversations a user needs to be counted in totals.perUser: a user with fewer is left out of every figure's statistics there except those of answered. 0 or more; 0 when omitted, every user; a negative value is rejected with 400. Needs the ring figures: above 0 without them, the request is rejected with 400. No effect with groupBy. A server that does not know this member ignores it and answers without perUser and without perUserMinimumAnswered, so an answer without the echoed perUserMinimumAnswered carries no perUser. _(default=0; min=0)_
- **Response 200** (`ListServiceUsersAggregationsResponseContent`)
  - `timeZone` — string **(required)** — The IANA timezone the dates and buckets of this response are in: the PBX's own zone unless the request named one of the zones that PBX has stamped.
  - `pbx` — string **(required)** — The PBX serial this response covers: from filter.pbx or from the caller's token.
  - `toTime` — string — The cut of the last day this response applied: filter.date.toTime, HH:MM. Absent when the request sent none or 24:00 (the whole last day). A response without it to a request that sent a cut was answered over the whole last day by a version that does not know toTime: a client must not compare it with a cut period. _(pattern=^([01]\d|2[0-3]):[0-5]\d$)_
  - `sessionConnectionRecoverySeconds` — number **(required)** — The connection recovery window that applied, seconds: filter.sessionConnectionRecoverySeconds, or its default.
  - `sessionInactivitySeconds` — number **(required)** — The inactivity timeout that applied, seconds: filter.sessionInactivitySeconds, or its default.
  - `serviceIds` — array — filter.serviceIds as the request sent it, each once. Absent when the request listed none. For a requesting user who may see only some services, the report was computed from the listed services they may see (see ServiceUsersFilter.serviceIds); the list echoed is still the one sent.
    - _array of_ `string`
  - `items` — array **(required)** — One row per user of the request, in the order of filter.extensions; a user with no activity in the period has a row of zeros.
    - _array of_ `ServiceUserFigures`
      - `userExtension` — string **(required)**
      - `rings` — ServiceUserRingFigures — The figures counted from a user's rings: the user's answered conversations and the rings the user did not answer, by the time the ring ended. Cheap: read from the ring rows only. In ServiceUsersTotals, the sums over the users, except the talk and hold percentiles, which are taken over the conversations of every user together (not a percentile of the users' figures), and the averages and rates, which divide the totals' own sums. A conversation without a reported hold time is left out of every hold figure; a hold of 0 counts as not held.
        - `answered` — number **(required)** — Conversations the user answered, by the time of the answer inside the period. A conversation whose end never reached the cloud is not stored at all, and is not counted. ListServiceUsersRings with figures answered and the same filter lists them.
        - `completed` — number **(required)** — Of answered, the conversations not handed on: answered - transferred. ListServiceUsersRings with figures completed and the same filter lists them.
        - `transferred` — number **(required)** — Of answered, the conversations that were handed on: those that ended with the disconnect reason TRANSFER or FORWARD. An answered conversation that ends with FORWARD is counted here: a forward exists only before the answer. ListServiceUsersRings with figures transferred and the same filter lists them.
        - `totalTalkAndHoldMs` — number **(required)** — Talk and hold time of the conversations counted in answered, each whole, from the answer to the end of the service conversation, hold included. Averages per conversation use this figure. Being whole, it does not add up with the time figures to sessionMs when a conversation crosses the period's start or end, or outlives its session; ServiceUserTimeFigures.talkAndHoldInSessionsMs is the part that does.
        - `ringsFailed` — number **(required)** — The user's rings that ended unanswered on the user's side, and those the service ended by giving up on the call (serviceTimedOut), by the time the ring ended. A conversation the user answered on a later ring of the same service visit still leaves its earlier unanswered rings in this count. A ring the user declined is in ringsRejected instead. A ring that ended within about a second of the caller hanging up can be counted as abandoned instead, and two rings in that second as one. ListServiceUsersRings with figures ringsFailed and the same filter lists these rings.
        - `ringsRejected` — number **(required)** — Rings the user declined, by the time the ring ended: the phone declined the ring or answered busy, also a busy the phone sent by its own setting while the user was on another call. A ring declined within about a second before the caller hung up is counted in ringsAbandoned instead, and one declined within about a second before the service gave up on the call in ringsFailed. ListServiceUsersRings with figures ringsRejected and the same filter lists these rings.
        - `ringsAnsweredElsewhere` — number **(required)** — Rings that ended because someone else answered the conversation (answeredElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsAnsweredElsewhere and the same filter lists these rings.
        - `ringsMovedElsewhere` — number **(required)** — Rings that ended because the conversation was transferred or forwarded elsewhere (movedElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsMovedElsewhere and the same filter lists these rings.
        - `ringsAbandoned` — number **(required)** — Rings that ended because the caller left the service (abandoned), by the time the ring ended. ListServiceUsersRings with figures ringsAbandoned and the same filter lists these rings.
        - `answeredLastRingMs` — number — Of answered, the length of the ring the user answered, summed: the stored length of each answered ring, from its start to its end, which for an answered ring is the answer. Only the rings counted in answeredLastRingCount; answeredLastRingMs / answeredLastRingCount is the average ring before an answer.
        - `answeredLastRingCount` — number **(required)** — Of answered, the conversations whose ring has a stored length: the rings answeredLastRingMs adds up. A ring has none when the PBX did not report when it started.
        - `answeredRingSumMs` — number — Of answered, every ring of the user for the conversation up to the answer, summed: the user's phone may have rung several times for the same conversation in the same service visit; this adds those rings up to the answer, the pauses between them not counted. Only the conversations counted in answeredRingCount; answeredRingSumMs / answeredRingCount is the average ring time before an answer, every ring counted. Equal to answeredLastRingMs for a user rung once per visit. The same idea as the queue report's answering-agent ring (ListServiceConversationsAggregations totalAnsweringAgentRingMs and avgAnsweringAgentRingMs), measured from different data.
        - `answeredRingCount` — number **(required)** — Of answered, the conversations whose ring sum is stored: the ones answeredRingSumMs adds up. It is not stored when one of the user's rings for that visit has no stored length (see answeredLastRingCount).
        - `totalHoldMs` — number — Of answered, the hold time of the conversations counted in conversationsWithHoldData, summed: the time the customer was on hold from the answer to the end of the service conversation, as ListServiceConversationsAggregations counts the same conversations' totalHoldMs. Part of totalTalkAndHoldMs. totalHoldMs / heldConversations is the average hold of a held conversation; totalHoldMs / conversationsWithHoldData the average over the conversations with hold data.
        - `conversationsWithHoldData` — number **(required)** — Of answered, the conversations for which the PBX reported a hold time, 0 included: the base of the hold figures. None is reported when the user answered the conversation again later in the same service visit (only the first answer carries it).
        - `heldConversations` — number **(required)** — Of conversationsWithHoldData, those put on hold at least once.
        - `totalTalkMs` — number — Of answered, the talk time without hold (talk and hold minus hold) of the conversations counted in conversationsWithHoldData, summed. totalTalkMs / conversationsWithHoldData is the average talk without hold. Short conversations and quick transfers still measure talk and hold.
        - `ringsMissed` — number **(required)** — ringsFailed + ringsRejected: the user's missed rings, those that ended unanswered on the user's side, those the service ended by giving up on the call (serviceTimedOut) and those the user declined. The rings someone else ended (ringsAnsweredElsewhere, ringsMovedElsewhere, ringsAbandoned) are not the user's and are not in it. In the totals, the sum over the users.
        - `avgHoldMs` — number — Average hold time per conversation put on hold: totalHoldMs / heldConversations. It leaves out the conversations never put on hold. _(format=double)_
        - `avgHoldPerAnsweredMs` — number — Average hold time per answered conversation: totalHoldMs / conversationsWithHoldData. Conversations never put on hold count with 0. _(format=double)_
        - `heldRate` — number — heldConversations / conversationsWithHoldData: the share of the answered conversations with hold data that were put on hold; 0 to 1. _(format=double)_
        - `avgTalkMs` — number — Average talk time without hold per answered conversation: totalTalkMs / conversationsWithHoldData. _(format=double)_
        - `avgAnsweredLastRingMs` — number — Average length of the ring the user answered: answeredLastRingMs / answeredLastRingCount. _(format=double)_
        - `avgAnsweredRingSumMs` — number — Average of the user's rings for a conversation up to the answer, every ring counted: answeredRingSumMs / answeredRingCount. _(format=double)_
        - `ringsAnsweredRate` — number — answered / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user answered; 0 to 1. Over rings, unlike the queue report's answeredRate, which is over service conversations. _(format=double)_
        - `ringsRejectedRate` — number — ringsRejected / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user declined, over the same denominator as ringsAnsweredRate; 0 to 1. In the totals, the totals' own ringsRejected over their own denominator, never an average of the users' rates; also per period. _(format=double)_
        - `transferRate` — number — transferred / answered: the share of the answered conversations that were handed on; 0 to 1. In the totals, the totals' own transferred over their own answered; also per period. _(format=double)_
        - `avgTalkAndHoldMs` — number — Average talk and hold time per answered conversation, each whole as in totalTalkAndHoldMs: totalTalkAndHoldMs / answered. In the totals, the totals' own sums; also per period. _(format=double)_
        - `medianTalkAndHoldMs` — number — Present when the request's include has talkStats: the median talk and hold time of the conversations counted in answered, each whole as in totalTalkAndHoldMs, interpolated between the two middle ones and rounded to the millisecond.
        - `p90TalkAndHoldMs` — number — Present when the request's include has talkStats: the 90th percentile of the same talk and hold times, interpolated and rounded as medianTalkAndHoldMs.
        - `maxTalkAndHoldMs` — number — Present when the request's include has talkStats: the longest of the same talk and hold times.
        - `shortConversations` — number — Present when the request's include has talkStats: of answered, the conversations with talk and hold under shortConversationSeconds. A transferred conversation under both thresholds counts here and in quickTransfers. ListServiceUsersRings with figures shortConversations, the same threshold and the same filter lists them.
        - `quickTransfers` — number — Present when the request's include has talkStats: of transferred, the conversations with talk and hold under quickTransferSeconds; exactly the threshold is not under it. A conversation under both thresholds counts here and in shortConversations. ListServiceUsersRings with figures quickTransfers, the same threshold and the same filter lists them.
        - `shortConversationRate` — number — Present when the request's include has talkStats: shortConversations / answered, the share of the answered conversations that were short, for the shortConversationSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_
        - `quickTransferRate` — number — Present when the request's include has talkStats: quickTransfers / transferred, the share of the transferred conversations that were quick, for the quickTransferSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_
      - `time` — ServiceUserTimeFigures — The figures of a user's sessions, computed on each request from the user's status changes with the two session timers of the filter. Inside the sessions each moment is counted once, in this order: talk and hold, wrap-up, pause, partial pause, talk in other services (when asked for), idle. A moment of a pause that overlaps a conversation is talk, not pause; counts are not changed by this.
        - `sessions` — number **(required)** — Sessions with time inside the period. A session of no length is not counted.
        - `sessionMs` — number **(required)** — Time in session inside the period. Sessions are per user, whatever the number of services, so they never overlap. See filter.sessionInactivitySeconds for what keeps a session open.
        - `inactiveMs` — number **(required)** — Time of the period outside the user's sessions: the period's length, up to now for a period that has not ended, minus sessionMs.
        - `pauses` — number **(required)** — Stretches during which the user was paused in every service, inside a session; a change of the pause reason does not split a stretch, except the end of a wrap-up. A stretch that began as a wrap-up is not a pause: it is wrap-up time while the wrap-up reason holds, and a pause set during the wrap-up is a pause of its own from the wrap-up's end, under its reason.
        - `pauseMs` — number **(required)** — Time paused in every service, inside sessions, all reasons together, wrap-up excluded and the moments of a conversation excluded. A pause longer than the inactivity timeout ends the session at its start and counts nothing.
        - `partialPauseMs` — number **(required)** — Time partially paused, inside sessions: paused in some services, with the phone available in the others. Wrap-up and conversation moments excluded: a wrap-up in one service of a user in several is wrap-up time.
        - `wrapUpMs` — number **(required)** — Time a service of the user was paused with the PBX's wrap-up reason, inside sessions, counted once where wrap-ups in several services overlap, conversation moments excluded. Not pause time, also for a user in one service, whom a wrap-up pauses fully. A pause whose reason was typed by hand as "Wrap-up time" counts here too.
        - `wrapUps` — number **(required)** — Wrap-ups with time inside a session in the period: the stretches in which a service of the user was paused with the PBX's wrap-up reason, wrap-ups in several services that overlap counted once. A wrap-up set by hand, and the wrap-up of a conversation answered before the period, count too. A wrap-up longer than the inactivity timeout that pauses the user in every service ends the session at its start: it is on the timeline and counts nothing here.
        - `talkAndHoldInSessionsMs` — number **(required)** — The moments of talk and hold inside the user's sessions and the period: ServiceUserRingFigures.totalTalkAndHoldMs cut to both, so computed from the rings and the sessions together. The part of a conversation after its session ended is in no session and not here. With wrapUpMs, pauseMs, partialPauseMs, otherServicesTalkAndHoldMs and idleMs it adds up to sessionMs.
        - `otherServicesTalkAndHoldMs` — number — Present when the request set includeOtherServicesTalk: the moments inside the sessions and the period in which the user talked in an answered conversation of a service outside filter.serviceIds, taken out of idleMs. A moment that is talk in a listed service, wrap-up, pause or partial pause counts there instead. 0 without filter.serviceIds.
        - `idleMs` — number **(required)** — Session time in which the user was in none of the states above.
        - `avgWrapUpMs` — number — Average wrap-up: wrapUpMs / wrapUps. Present with the time figures; not per period. _(format=double)_
        - `avgHandleMs` — number — Average handle time per answered conversation: talk and hold plus wrap-up, over answered: (ServiceUserRingFigures.totalTalkAndHoldMs + wrapUpMs) / ServiceUserRingFigures.answered. Present when both the ring and the time figures are asked; not per period. _(format=double)_
        - `occupancyRate` — number — Occupancy: (talkAndHoldInSessionsMs + wrapUpMs) / (sessionMs - pauseMs), the share of the session time outside full pauses that the user spent in talk and hold or in wrap-up; 0 to 1. talkAndHoldInSessionsMs is the talk and hold inside the sessions, not the whole conversations of ServiceUserRingFigures.totalTalkAndHoldMs. Present with the time figures; not per period. Absent when sessionMs - pauseMs is 0 or less. _(format=double)_
        - `pauseReasons` — array — Present when the request's include has pauseReasons: the user's pauses per pause reason, as ListServiceUsersPauses returns them without the messages, by reason; an empty list for a user without a pause. Their pauses and pauseMs add up to the user's pauses and pauseMs.
          - _array of_ `ServiceUserPauseReasonFigures`
            - `pauseReason` — string — The pause reason, as in ServiceUserPauseReason.pauseReason. Absent when the rows carry no reason.
            - `pauses` — number **(required)** — Pauses with this reason, counted as in ServiceUserTimeFigures.pauses.
            - `pauseMs` — number **(required)** — Their time, as in ServiceUserTimeFigures.pauseMs.
        - `sessionDays` — array — Present when the request's include has sessionDays: the user's first and last session of each day with session time inside the period, in day order; a day without session time has no entry, and a user without a session gets an empty list. Each day is cut as a one-day period: a session over midnight is on both days, so the days' sessions can add up to more than sessions. With lookBackInconclusive true, the user's first session in the period may have begun before the period, earlier than the activity the reports read, unless between that activity and the session's start the user left every service, lost the connection for longer than the connection recovery window, or went without an event for longer than the inactivity timeout. Such a session's start is not known, and firstSessionStartedAt is absent on each day it is the first session of. The start of every later session is known.
          - _array of_ `ServiceUserSessionDay`
            - `day` — string **(required)** — The day, YYYY-MM-DD in the response's timeZone. _(pattern=^\d{4}-\d{2}-\d{2}$)_
            - `firstSessionStartedAt` — string — When the day's first session started. Absent when that session was already open at the day's start or at the period's start, and, when lookBackInconclusive is true, when it may have begun before the period, earlier than the reports read (see ServiceUserTimeFigures.sessionDays). _(format=date-time)_
            - `lastSessionEndedAt` — string — When the day's last session ended. Absent when that session was still open at the day's end, at the period's end (toTime) or now. _(format=date-time)_
            - `sessions` — number **(required)** — Sessions with time inside that day.
        - `lookBackInconclusive` — boolean **(required)** — True when the activity read before the period shows neither a session start nor a session end: a session open at the period's start may have begun earlier than the reports read, and its start is then missed.
      - `buckets` — array — Present with groupBy: the user's ring figures per period, one bucket for every period of the request's window in time order, a period without a ring with zero counts.
        - _array of_ `ServiceUsersBucket`
          - `key` — string **(required)** — The period key: YYYY-MM-DD for granularity day, in the response's timeZone.
          - `group` — union **(required)** — What a bucket is: the member is the one of the request's groupBy.
            - _oneOf_ — exactly one of:
              - **`period`**
                - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
          - `rings` — ServiceUserRingFigures **(required)** — The figures counted from a user's rings: the user's answered conversations and the rings the user did not answer, by the time the ring ended. Cheap: read from the ring rows only. In ServiceUsersTotals, the sums over the users, except the talk and hold percentiles, which are taken over the conversations of every user together (not a percentile of the users' figures), and the averages and rates, which divide the totals' own sums. A conversation without a reported hold time is left out of every hold figure; a hold of 0 counts as not held.
            - `answered` — number **(required)** — Conversations the user answered, by the time of the answer inside the period. A conversation whose end never reached the cloud is not stored at all, and is not counted. ListServiceUsersRings with figures answered and the same filter lists them.
            - `completed` — number **(required)** — Of answered, the conversations not handed on: answered - transferred. ListServiceUsersRings with figures completed and the same filter lists them.
            - `transferred` — number **(required)** — Of answered, the conversations that were handed on: those that ended with the disconnect reason TRANSFER or FORWARD. An answered conversation that ends with FORWARD is counted here: a forward exists only before the answer. ListServiceUsersRings with figures transferred and the same filter lists them.
            - `totalTalkAndHoldMs` — number **(required)** — Talk and hold time of the conversations counted in answered, each whole, from the answer to the end of the service conversation, hold included. Averages per conversation use this figure. Being whole, it does not add up with the time figures to sessionMs when a conversation crosses the period's start or end, or outlives its session; ServiceUserTimeFigures.talkAndHoldInSessionsMs is the part that does.
            - `ringsFailed` — number **(required)** — The user's rings that ended unanswered on the user's side, and those the service ended by giving up on the call (serviceTimedOut), by the time the ring ended. A conversation the user answered on a later ring of the same service visit still leaves its earlier unanswered rings in this count. A ring the user declined is in ringsRejected instead. A ring that ended within about a second of the caller hanging up can be counted as abandoned instead, and two rings in that second as one. ListServiceUsersRings with figures ringsFailed and the same filter lists these rings.
            - `ringsRejected` — number **(required)** — Rings the user declined, by the time the ring ended: the phone declined the ring or answered busy, also a busy the phone sent by its own setting while the user was on another call. A ring declined within about a second before the caller hung up is counted in ringsAbandoned instead, and one declined within about a second before the service gave up on the call in ringsFailed. ListServiceUsersRings with figures ringsRejected and the same filter lists these rings.
            - `ringsAnsweredElsewhere` — number **(required)** — Rings that ended because someone else answered the conversation (answeredElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsAnsweredElsewhere and the same filter lists these rings.
            - `ringsMovedElsewhere` — number **(required)** — Rings that ended because the conversation was transferred or forwarded elsewhere (movedElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsMovedElsewhere and the same filter lists these rings.
            - `ringsAbandoned` — number **(required)** — Rings that ended because the caller left the service (abandoned), by the time the ring ended. ListServiceUsersRings with figures ringsAbandoned and the same filter lists these rings.
            - `answeredLastRingMs` — number — Of answered, the length of the ring the user answered, summed: the stored length of each answered ring, from its start to its end, which for an answered ring is the answer. Only the rings counted in answeredLastRingCount; answeredLastRingMs / answeredLastRingCount is the average ring before an answer.
            - `answeredLastRingCount` — number **(required)** — Of answered, the conversations whose ring has a stored length: the rings answeredLastRingMs adds up. A ring has none when the PBX did not report when it started.
            - `answeredRingSumMs` — number — Of answered, every ring of the user for the conversation up to the answer, summed: the user's phone may have rung several times for the same conversation in the same service visit; this adds those rings up to the answer, the pauses between them not counted. Only the conversations counted in answeredRingCount; answeredRingSumMs / answeredRingCount is the average ring time before an answer, every ring counted. Equal to answeredLastRingMs for a user rung once per visit. The same idea as the queue report's answering-agent ring (ListServiceConversationsAggregations totalAnsweringAgentRingMs and avgAnsweringAgentRingMs), measured from different data.
            - `answeredRingCount` — number **(required)** — Of answered, the conversations whose ring sum is stored: the ones answeredRingSumMs adds up. It is not stored when one of the user's rings for that visit has no stored length (see answeredLastRingCount).
            - `totalHoldMs` — number — Of answered, the hold time of the conversations counted in conversationsWithHoldData, summed: the time the customer was on hold from the answer to the end of the service conversation, as ListServiceConversationsAggregations counts the same conversations' totalHoldMs. Part of totalTalkAndHoldMs. totalHoldMs / heldConversations is the average hold of a held conversation; totalHoldMs / conversationsWithHoldData the average over the conversations with hold data.
            - `conversationsWithHoldData` — number **(required)** — Of answered, the conversations for which the PBX reported a hold time, 0 included: the base of the hold figures. None is reported when the user answered the conversation again later in the same service visit (only the first answer carries it).
            - `heldConversations` — number **(required)** — Of conversationsWithHoldData, those put on hold at least once.
            - `totalTalkMs` — number — Of answered, the talk time without hold (talk and hold minus hold) of the conversations counted in conversationsWithHoldData, summed. totalTalkMs / conversationsWithHoldData is the average talk without hold. Short conversations and quick transfers still measure talk and hold.
            - `ringsMissed` — number **(required)** — ringsFailed + ringsRejected: the user's missed rings, those that ended unanswered on the user's side, those the service ended by giving up on the call (serviceTimedOut) and those the user declined. The rings someone else ended (ringsAnsweredElsewhere, ringsMovedElsewhere, ringsAbandoned) are not the user's and are not in it. In the totals, the sum over the users.
            - `avgHoldMs` — number — Average hold time per conversation put on hold: totalHoldMs / heldConversations. It leaves out the conversations never put on hold. _(format=double)_
            - `avgHoldPerAnsweredMs` — number — Average hold time per answered conversation: totalHoldMs / conversationsWithHoldData. Conversations never put on hold count with 0. _(format=double)_
            - `heldRate` — number — heldConversations / conversationsWithHoldData: the share of the answered conversations with hold data that were put on hold; 0 to 1. _(format=double)_
            - `avgTalkMs` — number — Average talk time without hold per answered conversation: totalTalkMs / conversationsWithHoldData. _(format=double)_
            - `avgAnsweredLastRingMs` — number — Average length of the ring the user answered: answeredLastRingMs / answeredLastRingCount. _(format=double)_
            - `avgAnsweredRingSumMs` — number — Average of the user's rings for a conversation up to the answer, every ring counted: answeredRingSumMs / answeredRingCount. _(format=double)_
            - `ringsAnsweredRate` — number — answered / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user answered; 0 to 1. Over rings, unlike the queue report's answeredRate, which is over service conversations. _(format=double)_
            - `ringsRejectedRate` — number — ringsRejected / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user declined, over the same denominator as ringsAnsweredRate; 0 to 1. In the totals, the totals' own ringsRejected over their own denominator, never an average of the users' rates; also per period. _(format=double)_
            - `transferRate` — number — transferred / answered: the share of the answered conversations that were handed on; 0 to 1. In the totals, the totals' own transferred over their own answered; also per period. _(format=double)_
            - `avgTalkAndHoldMs` — number — Average talk and hold time per answered conversation, each whole as in totalTalkAndHoldMs: totalTalkAndHoldMs / answered. In the totals, the totals' own sums; also per period. _(format=double)_
            - `medianTalkAndHoldMs` — number — Present when the request's include has talkStats: the median talk and hold time of the conversations counted in answered, each whole as in totalTalkAndHoldMs, interpolated between the two middle ones and rounded to the millisecond.
            - `p90TalkAndHoldMs` — number — Present when the request's include has talkStats: the 90th percentile of the same talk and hold times, interpolated and rounded as medianTalkAndHoldMs.
            - `maxTalkAndHoldMs` — number — Present when the request's include has talkStats: the longest of the same talk and hold times.
            - `shortConversations` — number — Present when the request's include has talkStats: of answered, the conversations with talk and hold under shortConversationSeconds. A transferred conversation under both thresholds counts here and in quickTransfers. ListServiceUsersRings with figures shortConversations, the same threshold and the same filter lists them.
            - `quickTransfers` — number — Present when the request's include has talkStats: of transferred, the conversations with talk and hold under quickTransferSeconds; exactly the threshold is not under it. A conversation under both thresholds counts here and in shortConversations. ListServiceUsersRings with figures quickTransfers, the same threshold and the same filter lists them.
            - `shortConversationRate` — number — Present when the request's include has talkStats: shortConversations / answered, the share of the answered conversations that were short, for the shortConversationSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_
            - `quickTransferRate` — number — Present when the request's include has talkStats: quickTransfers / transferred, the share of the transferred conversations that were quick, for the quickTransferSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_
  - `totals` — ServiceUsersTotals **(required)** — Totals over the users of the request only, not over every user of the PBX or of the client's selection: a client that pages its users gets the totals of one page. The groups follow ServiceUserFigures: a group is present when the users' rows carry it.
    - `users` — number **(required)** — How many users the request named, each extension once.
    - `rings` — ServiceUserRingFigures — The figures counted from a user's rings: the user's answered conversations and the rings the user did not answer, by the time the ring ended. Cheap: read from the ring rows only. In ServiceUsersTotals, the sums over the users, except the talk and hold percentiles, which are taken over the conversations of every user together (not a percentile of the users' figures), and the averages and rates, which divide the totals' own sums. A conversation without a reported hold time is left out of every hold figure; a hold of 0 counts as not held.
      - `answered` — number **(required)** — Conversations the user answered, by the time of the answer inside the period. A conversation whose end never reached the cloud is not stored at all, and is not counted. ListServiceUsersRings with figures answered and the same filter lists them.
      - `completed` — number **(required)** — Of answered, the conversations not handed on: answered - transferred. ListServiceUsersRings with figures completed and the same filter lists them.
      - `transferred` — number **(required)** — Of answered, the conversations that were handed on: those that ended with the disconnect reason TRANSFER or FORWARD. An answered conversation that ends with FORWARD is counted here: a forward exists only before the answer. ListServiceUsersRings with figures transferred and the same filter lists them.
      - `totalTalkAndHoldMs` — number **(required)** — Talk and hold time of the conversations counted in answered, each whole, from the answer to the end of the service conversation, hold included. Averages per conversation use this figure. Being whole, it does not add up with the time figures to sessionMs when a conversation crosses the period's start or end, or outlives its session; ServiceUserTimeFigures.talkAndHoldInSessionsMs is the part that does.
      - `ringsFailed` — number **(required)** — The user's rings that ended unanswered on the user's side, and those the service ended by giving up on the call (serviceTimedOut), by the time the ring ended. A conversation the user answered on a later ring of the same service visit still leaves its earlier unanswered rings in this count. A ring the user declined is in ringsRejected instead. A ring that ended within about a second of the caller hanging up can be counted as abandoned instead, and two rings in that second as one. ListServiceUsersRings with figures ringsFailed and the same filter lists these rings.
      - `ringsRejected` — number **(required)** — Rings the user declined, by the time the ring ended: the phone declined the ring or answered busy, also a busy the phone sent by its own setting while the user was on another call. A ring declined within about a second before the caller hung up is counted in ringsAbandoned instead, and one declined within about a second before the service gave up on the call in ringsFailed. ListServiceUsersRings with figures ringsRejected and the same filter lists these rings.
      - `ringsAnsweredElsewhere` — number **(required)** — Rings that ended because someone else answered the conversation (answeredElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsAnsweredElsewhere and the same filter lists these rings.
      - `ringsMovedElsewhere` — number **(required)** — Rings that ended because the conversation was transferred or forwarded elsewhere (movedElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsMovedElsewhere and the same filter lists these rings.
      - `ringsAbandoned` — number **(required)** — Rings that ended because the caller left the service (abandoned), by the time the ring ended. ListServiceUsersRings with figures ringsAbandoned and the same filter lists these rings.
      - `answeredLastRingMs` — number — Of answered, the length of the ring the user answered, summed: the stored length of each answered ring, from its start to its end, which for an answered ring is the answer. Only the rings counted in answeredLastRingCount; answeredLastRingMs / answeredLastRingCount is the average ring before an answer.
      - `answeredLastRingCount` — number **(required)** — Of answered, the conversations whose ring has a stored length: the rings answeredLastRingMs adds up. A ring has none when the PBX did not report when it started.
      - `answeredRingSumMs` — number — Of answered, every ring of the user for the conversation up to the answer, summed: the user's phone may have rung several times for the same conversation in the same service visit; this adds those rings up to the answer, the pauses between them not counted. Only the conversations counted in answeredRingCount; answeredRingSumMs / answeredRingCount is the average ring time before an answer, every ring counted. Equal to answeredLastRingMs for a user rung once per visit. The same idea as the queue report's answering-agent ring (ListServiceConversationsAggregations totalAnsweringAgentRingMs and avgAnsweringAgentRingMs), measured from different data.
      - `answeredRingCount` — number **(required)** — Of answered, the conversations whose ring sum is stored: the ones answeredRingSumMs adds up. It is not stored when one of the user's rings for that visit has no stored length (see answeredLastRingCount).
      - `totalHoldMs` — number — Of answered, the hold time of the conversations counted in conversationsWithHoldData, summed: the time the customer was on hold from the answer to the end of the service conversation, as ListServiceConversationsAggregations counts the same conversations' totalHoldMs. Part of totalTalkAndHoldMs. totalHoldMs / heldConversations is the average hold of a held conversation; totalHoldMs / conversationsWithHoldData the average over the conversations with hold data.
      - `conversationsWithHoldData` — number **(required)** — Of answered, the conversations for which the PBX reported a hold time, 0 included: the base of the hold figures. None is reported when the user answered the conversation again later in the same service visit (only the first answer carries it).
      - `heldConversations` — number **(required)** — Of conversationsWithHoldData, those put on hold at least once.
      - `totalTalkMs` — number — Of answered, the talk time without hold (talk and hold minus hold) of the conversations counted in conversationsWithHoldData, summed. totalTalkMs / conversationsWithHoldData is the average talk without hold. Short conversations and quick transfers still measure talk and hold.
      - `ringsMissed` — number **(required)** — ringsFailed + ringsRejected: the user's missed rings, those that ended unanswered on the user's side, those the service ended by giving up on the call (serviceTimedOut) and those the user declined. The rings someone else ended (ringsAnsweredElsewhere, ringsMovedElsewhere, ringsAbandoned) are not the user's and are not in it. In the totals, the sum over the users.
      - `avgHoldMs` — number — Average hold time per conversation put on hold: totalHoldMs / heldConversations. It leaves out the conversations never put on hold. _(format=double)_
      - `avgHoldPerAnsweredMs` — number — Average hold time per answered conversation: totalHoldMs / conversationsWithHoldData. Conversations never put on hold count with 0. _(format=double)_
      - `heldRate` — number — heldConversations / conversationsWithHoldData: the share of the answered conversations with hold data that were put on hold; 0 to 1. _(format=double)_
      - `avgTalkMs` — number — Average talk time without hold per answered conversation: totalTalkMs / conversationsWithHoldData. _(format=double)_
      - `avgAnsweredLastRingMs` — number — Average length of the ring the user answered: answeredLastRingMs / answeredLastRingCount. _(format=double)_
      - `avgAnsweredRingSumMs` — number — Average of the user's rings for a conversation up to the answer, every ring counted: answeredRingSumMs / answeredRingCount. _(format=double)_
      - `ringsAnsweredRate` — number — answered / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user answered; 0 to 1. Over rings, unlike the queue report's answeredRate, which is over service conversations. _(format=double)_
      - `ringsRejectedRate` — number — ringsRejected / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user declined, over the same denominator as ringsAnsweredRate; 0 to 1. In the totals, the totals' own ringsRejected over their own denominator, never an average of the users' rates; also per period. _(format=double)_
      - `transferRate` — number — transferred / answered: the share of the answered conversations that were handed on; 0 to 1. In the totals, the totals' own transferred over their own answered; also per period. _(format=double)_
      - `avgTalkAndHoldMs` — number — Average talk and hold time per answered conversation, each whole as in totalTalkAndHoldMs: totalTalkAndHoldMs / answered. In the totals, the totals' own sums; also per period. _(format=double)_
      - `medianTalkAndHoldMs` — number — Present when the request's include has talkStats: the median talk and hold time of the conversations counted in answered, each whole as in totalTalkAndHoldMs, interpolated between the two middle ones and rounded to the millisecond.
      - `p90TalkAndHoldMs` — number — Present when the request's include has talkStats: the 90th percentile of the same talk and hold times, interpolated and rounded as medianTalkAndHoldMs.
      - `maxTalkAndHoldMs` — number — Present when the request's include has talkStats: the longest of the same talk and hold times.
      - `shortConversations` — number — Present when the request's include has talkStats: of answered, the conversations with talk and hold under shortConversationSeconds. A transferred conversation under both thresholds counts here and in quickTransfers. ListServiceUsersRings with figures shortConversations, the same threshold and the same filter lists them.
      - `quickTransfers` — number — Present when the request's include has talkStats: of transferred, the conversations with talk and hold under quickTransferSeconds; exactly the threshold is not under it. A conversation under both thresholds counts here and in shortConversations. ListServiceUsersRings with figures quickTransfers, the same threshold and the same filter lists them.
      - `shortConversationRate` — number — Present when the request's include has talkStats: shortConversations / answered, the share of the answered conversations that were short, for the shortConversationSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_
      - `quickTransferRate` — number — Present when the request's include has talkStats: quickTransfers / transferred, the share of the transferred conversations that were quick, for the quickTransferSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_
    - `time` — ServiceUsersTimeTotals — The time figures over the users of the request: sums of ServiceUserTimeFigures, and the extremes of the sessions.
      - `usersWithSession` — number **(required)** — Of the users, those with a session in the period.
      - `sessions` — number **(required)**
      - `sessionMs` — number **(required)**
      - `inactiveMs` — number **(required)**
      - `pauses` — number **(required)**
      - `pauseMs` — number **(required)**
      - `partialPauseMs` — number **(required)**
      - `wrapUpMs` — number **(required)**
      - `wrapUps` — number **(required)**
      - `talkAndHoldInSessionsMs` — number **(required)**
      - `otherServicesTalkAndHoldMs` — number — Present when the request set includeOtherServicesTalk.
      - `idleMs` — number **(required)**
      - `avgWrapUpMs` — number — Average wrap-up over the users: the totals' own wrapUpMs / wrapUps, never an average of the users' averages. Not per period. _(format=double)_
      - `avgHandleMs` — number — Average handle time per answered conversation: talk and hold plus wrap-up, over answered: (ServiceUsersTotals.rings.totalTalkAndHoldMs + wrapUpMs) / ServiceUsersTotals.rings.answered. Present when both the ring and the time figures are asked; not per period. _(format=double)_
      - `occupancyRate` — number — Occupancy: (talkAndHoldInSessionsMs + wrapUpMs) / (sessionMs - pauseMs), the share of the users' session time outside full pauses that they spent in talk and hold or in wrap-up, over the users of the request; 0 to 1. talkAndHoldInSessionsMs is the talk and hold inside the sessions, not the whole conversations of ServiceUserRingFigures.totalTalkAndHoldMs. Present with the time figures; not per period. Absent when sessionMs - pauseMs is 0 or less. _(format=double)_
      - `shortestSessionMs` — number — The shortest single session, its part inside the period.
      - `longestSessionMs` — number — The longest single session, its part inside the period.
      - `smallestUserSessionMs` — number — The smallest per-user sessionMs, over the users with a session.
      - `largestUserSessionMs` — number — The largest per-user sessionMs, over the users with a session.
    - `buckets` — array — Present with groupBy: the ring figures of every user per period, summed as rings is.
      - _array of_ `ServiceUsersBucket`
        - `key` — string **(required)** — The period key: YYYY-MM-DD for granularity day, in the response's timeZone.
        - `group` — union **(required)** — What a bucket is: the member is the one of the request's groupBy.
          - _oneOf_ — exactly one of:
            - **`period`**
              - `period` — ServiceConversationsPeriodGroup **(required)**
                - _(nesting depth limit — see `ServiceConversationsPeriodGroup` in the Schemas appendix)_
        - `rings` — ServiceUserRingFigures **(required)** — The figures counted from a user's rings: the user's answered conversations and the rings the user did not answer, by the time the ring ended. Cheap: read from the ring rows only. In ServiceUsersTotals, the sums over the users, except the talk and hold percentiles, which are taken over the conversations of every user together (not a percentile of the users' figures), and the averages and rates, which divide the totals' own sums. A conversation without a reported hold time is left out of every hold figure; a hold of 0 counts as not held.
          - `answered` — number **(required)** — Conversations the user answered, by the time of the answer inside the period. A conversation whose end never reached the cloud is not stored at all, and is not counted. ListServiceUsersRings with figures answered and the same filter lists them.
          - `completed` — number **(required)** — Of answered, the conversations not handed on: answered - transferred. ListServiceUsersRings with figures completed and the same filter lists them.
          - `transferred` — number **(required)** — Of answered, the conversations that were handed on: those that ended with the disconnect reason TRANSFER or FORWARD. An answered conversation that ends with FORWARD is counted here: a forward exists only before the answer. ListServiceUsersRings with figures transferred and the same filter lists them.
          - `totalTalkAndHoldMs` — number **(required)** — Talk and hold time of the conversations counted in answered, each whole, from the answer to the end of the service conversation, hold included. Averages per conversation use this figure. Being whole, it does not add up with the time figures to sessionMs when a conversation crosses the period's start or end, or outlives its session; ServiceUserTimeFigures.talkAndHoldInSessionsMs is the part that does.
          - `ringsFailed` — number **(required)** — The user's rings that ended unanswered on the user's side, and those the service ended by giving up on the call (serviceTimedOut), by the time the ring ended. A conversation the user answered on a later ring of the same service visit still leaves its earlier unanswered rings in this count. A ring the user declined is in ringsRejected instead. A ring that ended within about a second of the caller hanging up can be counted as abandoned instead, and two rings in that second as one. ListServiceUsersRings with figures ringsFailed and the same filter lists these rings.
          - `ringsRejected` — number **(required)** — Rings the user declined, by the time the ring ended: the phone declined the ring or answered busy, also a busy the phone sent by its own setting while the user was on another call. A ring declined within about a second before the caller hung up is counted in ringsAbandoned instead, and one declined within about a second before the service gave up on the call in ringsFailed. ListServiceUsersRings with figures ringsRejected and the same filter lists these rings.
          - `ringsAnsweredElsewhere` — number **(required)** — Rings that ended because someone else answered the conversation (answeredElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsAnsweredElsewhere and the same filter lists these rings.
          - `ringsMovedElsewhere` — number **(required)** — Rings that ended because the conversation was transferred or forwarded elsewhere (movedElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsMovedElsewhere and the same filter lists these rings.
          - `ringsAbandoned` — number **(required)** — Rings that ended because the caller left the service (abandoned), by the time the ring ended. ListServiceUsersRings with figures ringsAbandoned and the same filter lists these rings.
          - `answeredLastRingMs` — number — Of answered, the length of the ring the user answered, summed: the stored length of each answered ring, from its start to its end, which for an answered ring is the answer. Only the rings counted in answeredLastRingCount; answeredLastRingMs / answeredLastRingCount is the average ring before an answer.
          - `answeredLastRingCount` — number **(required)** — Of answered, the conversations whose ring has a stored length: the rings answeredLastRingMs adds up. A ring has none when the PBX did not report when it started.
          - `answeredRingSumMs` — number — Of answered, every ring of the user for the conversation up to the answer, summed: the user's phone may have rung several times for the same conversation in the same service visit; this adds those rings up to the answer, the pauses between them not counted. Only the conversations counted in answeredRingCount; answeredRingSumMs / answeredRingCount is the average ring time before an answer, every ring counted. Equal to answeredLastRingMs for a user rung once per visit. The same idea as the queue report's answering-agent ring (ListServiceConversationsAggregations totalAnsweringAgentRingMs and avgAnsweringAgentRingMs), measured from different data.
          - `answeredRingCount` — number **(required)** — Of answered, the conversations whose ring sum is stored: the ones answeredRingSumMs adds up. It is not stored when one of the user's rings for that visit has no stored length (see answeredLastRingCount).
          - `totalHoldMs` — number — Of answered, the hold time of the conversations counted in conversationsWithHoldData, summed: the time the customer was on hold from the answer to the end of the service conversation, as ListServiceConversationsAggregations counts the same conversations' totalHoldMs. Part of totalTalkAndHoldMs. totalHoldMs / heldConversations is the average hold of a held conversation; totalHoldMs / conversationsWithHoldData the average over the conversations with hold data.
          - `conversationsWithHoldData` — number **(required)** — Of answered, the conversations for which the PBX reported a hold time, 0 included: the base of the hold figures. None is reported when the user answered the conversation again later in the same service visit (only the first answer carries it).
          - `heldConversations` — number **(required)** — Of conversationsWithHoldData, those put on hold at least once.
          - `totalTalkMs` — number — Of answered, the talk time without hold (talk and hold minus hold) of the conversations counted in conversationsWithHoldData, summed. totalTalkMs / conversationsWithHoldData is the average talk without hold. Short conversations and quick transfers still measure talk and hold.
          - `ringsMissed` — number **(required)** — ringsFailed + ringsRejected: the user's missed rings, those that ended unanswered on the user's side, those the service ended by giving up on the call (serviceTimedOut) and those the user declined. The rings someone else ended (ringsAnsweredElsewhere, ringsMovedElsewhere, ringsAbandoned) are not the user's and are not in it. In the totals, the sum over the users.
          - `avgHoldMs` — number — Average hold time per conversation put on hold: totalHoldMs / heldConversations. It leaves out the conversations never put on hold. _(format=double)_
          - `avgHoldPerAnsweredMs` — number — Average hold time per answered conversation: totalHoldMs / conversationsWithHoldData. Conversations never put on hold count with 0. _(format=double)_
          - `heldRate` — number — heldConversations / conversationsWithHoldData: the share of the answered conversations with hold data that were put on hold; 0 to 1. _(format=double)_
          - `avgTalkMs` — number — Average talk time without hold per answered conversation: totalTalkMs / conversationsWithHoldData. _(format=double)_
          - `avgAnsweredLastRingMs` — number — Average length of the ring the user answered: answeredLastRingMs / answeredLastRingCount. _(format=double)_
          - `avgAnsweredRingSumMs` — number — Average of the user's rings for a conversation up to the answer, every ring counted: answeredRingSumMs / answeredRingCount. _(format=double)_
          - `ringsAnsweredRate` — number — answered / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user answered; 0 to 1. Over rings, unlike the queue report's answeredRate, which is over service conversations. _(format=double)_
          - `ringsRejectedRate` — number — ringsRejected / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user declined, over the same denominator as ringsAnsweredRate; 0 to 1. In the totals, the totals' own ringsRejected over their own denominator, never an average of the users' rates; also per period. _(format=double)_
          - `transferRate` — number — transferred / answered: the share of the answered conversations that were handed on; 0 to 1. In the totals, the totals' own transferred over their own answered; also per period. _(format=double)_
          - `avgTalkAndHoldMs` — number — Average talk and hold time per answered conversation, each whole as in totalTalkAndHoldMs: totalTalkAndHoldMs / answered. In the totals, the totals' own sums; also per period. _(format=double)_
          - `medianTalkAndHoldMs` — number — Present when the request's include has talkStats: the median talk and hold time of the conversations counted in answered, each whole as in totalTalkAndHoldMs, interpolated between the two middle ones and rounded to the millisecond.
          - `p90TalkAndHoldMs` — number — Present when the request's include has talkStats: the 90th percentile of the same talk and hold times, interpolated and rounded as medianTalkAndHoldMs.
          - `maxTalkAndHoldMs` — number — Present when the request's include has talkStats: the longest of the same talk and hold times.
          - `shortConversations` — number — Present when the request's include has talkStats: of answered, the conversations with talk and hold under shortConversationSeconds. A transferred conversation under both thresholds counts here and in quickTransfers. ListServiceUsersRings with figures shortConversations, the same threshold and the same filter lists them.
          - `quickTransfers` — number — Present when the request's include has talkStats: of transferred, the conversations with talk and hold under quickTransferSeconds; exactly the threshold is not under it. A conversation under both thresholds counts here and in shortConversations. ListServiceUsersRings with figures quickTransfers, the same threshold and the same filter lists them.
          - `shortConversationRate` — number — Present when the request's include has talkStats: shortConversations / answered, the share of the answered conversations that were short, for the shortConversationSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_
          - `quickTransferRate` — number — Present when the request's include has talkStats: quickTransfers / transferred, the share of the transferred conversations that were quick, for the quickTransferSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_
    - `perUser` — ServiceUsersPerUserStatistics — The spread of the users' own figures over the users of the request. A figure is counted over the users that have it, a rate or an average being absent for a user with nothing to divide by, and whose answered is at least the response's perUserMinimumAnswered; answered itself is counted over every user of the request. A user whose conversations have hold data and none was put on hold has no avgHoldMs, and counts as 0 in it. A figure of a group the request did not compute is absent, as are quickTransferRate and shortConversationRate without include talkStats.
      - `users` — ServiceUsersPerUserCounts **(required)** — How many users a figure's statistics are over, each named as in ServiceUsersPerUserFigures.
        - `answered` — number
        - `ringsMissed` — number
        - `ringsAnsweredRate` — number
        - `ringsRejectedRate` — number
        - `transferRate` — number
        - `quickTransferRate` — number
        - `shortConversationRate` — number
        - `avgAnsweredRingSumMs` — number
        - `avgTalkMs` — number
        - `avgHoldMs` — number
        - `avgWrapUpMs` — number
      - `smallest` — ServiceUsersPerUserFigures **(required)** — One statistic of the users' own figures, each named as in ServiceUserRingFigures and ServiceUserTimeFigures. Each is a value of the users' own figures or between two of them, not rounded.
        - `answered` — number _(format=double)_
        - `ringsMissed` — number _(format=double)_
        - `ringsAnsweredRate` — number _(format=double)_
        - `ringsRejectedRate` — number _(format=double)_
        - `transferRate` — number _(format=double)_
        - `quickTransferRate` — number _(format=double)_
        - `shortConversationRate` — number _(format=double)_
        - `avgAnsweredRingSumMs` — number _(format=double)_
        - `avgTalkMs` — number _(format=double)_
        - `avgHoldMs` — number _(format=double)_
        - `avgWrapUpMs` — number _(format=double)_
      - `p25` — ServiceUsersPerUserFigures **(required)** — One statistic of the users' own figures, each named as in ServiceUserRingFigures and ServiceUserTimeFigures. Each is a value of the users' own figures or between two of them, not rounded.
        - `answered` — number _(format=double)_
        - `ringsMissed` — number _(format=double)_
        - `ringsAnsweredRate` — number _(format=double)_
        - `ringsRejectedRate` — number _(format=double)_
        - `transferRate` — number _(format=double)_
        - `quickTransferRate` — number _(format=double)_
        - `shortConversationRate` — number _(format=double)_
        - `avgAnsweredRingSumMs` — number _(format=double)_
        - `avgTalkMs` — number _(format=double)_
        - `avgHoldMs` — number _(format=double)_
        - `avgWrapUpMs` — number _(format=double)_
      - `median` — ServiceUsersPerUserFigures **(required)** — One statistic of the users' own figures, each named as in ServiceUserRingFigures and ServiceUserTimeFigures. Each is a value of the users' own figures or between two of them, not rounded.
        - `answered` — number _(format=double)_
        - `ringsMissed` — number _(format=double)_
        - `ringsAnsweredRate` — number _(format=double)_
        - `ringsRejectedRate` — number _(format=double)_
        - `transferRate` — number _(format=double)_
        - `quickTransferRate` — number _(format=double)_
        - `shortConversationRate` — number _(format=double)_
        - `avgAnsweredRingSumMs` — number _(format=double)_
        - `avgTalkMs` — number _(format=double)_
        - `avgHoldMs` — number _(format=double)_
        - `avgWrapUpMs` — number _(format=double)_
      - `p75` — ServiceUsersPerUserFigures **(required)** — One statistic of the users' own figures, each named as in ServiceUserRingFigures and ServiceUserTimeFigures. Each is a value of the users' own figures or between two of them, not rounded.
        - `answered` — number _(format=double)_
        - `ringsMissed` — number _(format=double)_
        - `ringsAnsweredRate` — number _(format=double)_
        - `ringsRejectedRate` — number _(format=double)_
        - `transferRate` — number _(format=double)_
        - `quickTransferRate` — number _(format=double)_
        - `shortConversationRate` — number _(format=double)_
        - `avgAnsweredRingSumMs` — number _(format=double)_
        - `avgTalkMs` — number _(format=double)_
        - `avgHoldMs` — number _(format=double)_
        - `avgWrapUpMs` — number _(format=double)_
      - `largest` — ServiceUsersPerUserFigures **(required)** — One statistic of the users' own figures, each named as in ServiceUserRingFigures and ServiceUserTimeFigures. Each is a value of the users' own figures or between two of them, not rounded.
        - `answered` — number _(format=double)_
        - `ringsMissed` — number _(format=double)_
        - `ringsAnsweredRate` — number _(format=double)_
        - `ringsRejectedRate` — number _(format=double)_
        - `transferRate` — number _(format=double)_
        - `quickTransferRate` — number _(format=double)_
        - `shortConversationRate` — number _(format=double)_
        - `avgAnsweredRingSumMs` — number _(format=double)_
        - `avgTalkMs` — number _(format=double)_
        - `avgHoldMs` — number _(format=double)_
        - `avgWrapUpMs` — number _(format=double)_
  - `figureGroups` — array **(required)** — The figure groups computed: the request's figureGroups, each once, or rings and time when it was absent or empty.
    - _array of_ `ServiceUsersFigureGroup`
  - `groupBy` — union — How ListServiceUsersAggregations splits the period, in the words of ListServiceConversationsAggregations.groupBy. Only period with granularity day is accepted today; any other value is rejected with 400.
    - _oneOf_ — exactly one of:
      - **`period`**
        - `period` — ServiceConversationsGroupByPeriod **(required)**
          - `granularity` — string **(required)** — Time-bucketing axis. WEEK is ISO-8601, Monday-start. HOUR and DAY_OF_WEEK are recurring buckets (hour of day, ISO day 1-7) over the whole window. _(enum: `hour`, `day`, `week`, `month`, `dayOfWeek`)_
  - `shortConversationSeconds` — number — Present when the request's include has talkStats: the short-conversation threshold that applied, seconds: shortConversationSeconds, or its default.
  - `quickTransferSeconds` — number — Present when the request's include has talkStats: the quick-transfer threshold that applied, seconds: quickTransferSeconds, or its default.
  - `perUserMinimumAnswered` — number — Present with totals.perUser: the minimum of answered conversations that applied: perUserMinimumAnswered, or its default.
- Errors: `400`, `401`, `403`, `422`, `503`

#### `POST` `/v2/history/services/users/events`

The users' timeline over the period: session starts and ends, pause, partial pause and wrap-up starts and ends, answered conversations with their ends, and the rings the user did not answer, in time order, keyset-paginated. One user gives the drill-down of that user; several give one list in time order, each row naming its user. A user here is a PBX user who works in the services (call groups, queues); an agent is that user in one service. Every page computes the period again, so a deep page costs what the first one does. A user token needs a premium licence. A service token together with `user` (the requesting user) is bound by that user's licence, the ACL right "Can use x-caracal" and the queue ACL, as a user token is. 503 when the permission check could not be completed; the request may be repeated. The generated clients repeat it on their own: with their default settings they make up to three attempts in all, with a short back-off between them, before the error reaches the caller.

- operationId: `ListServiceUsersEvents`
- **Scopes**: `history:ListServiceUsersEvents`, `history:read`
- **Parameters**
  - `company` (query) — string — The unique identifier of the tenant when a service token is used. _(minLen=3; maxLen=30)_
  - `user` (query) — string — With a service token: the requesting user, on whose behalf the report is read; the users reported on are those of filter.extensions. The requesting user's company must equal `company`, and their licence, the ACL right "Can use x-caracal" and the queue ACL apply: a requesting user who may see no queue gets no figures from any queue; includeOtherServicesTalk with filter.serviceIds still lists each reported user's talk elsewhere. Rejected with any other token. _(minLen=12; maxLen=12)_
- **Request body** (`application/json` — `ListServiceUsersEventsRequestContent`) **(required)**
  - `filter` — ServiceUsersFilter **(required)** — What the ListServiceUsers operations are computed over: the kind of conversations, the period, the PBX, the users, the services and the two session timers.
    - `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
    - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day; toTime may end the last day early. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400. A period always starts at 00:00 of its first day, in the report's time zone; a start time within the first day is not supported. To report on part of a single day, use a one-day period with toTime.
      - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
      - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
      - `toTime` — string — Time of day the last day (to) ends at, exclusive, HH:MM in timeZone; the days before it stay whole. In the service-conversation reports a conversation of the last day counts only when it entered the service's queue before this time, the moment the window's dates are judged on; in the ListServiceUsers operations the period ends at this time (ServiceUsersFilter.date). Lets a window that includes today be compared with the same span of an earlier one: Monday 00:00 to Thursday 10:15 of this week against the same of the previous week. Omitted or 24:00: the last day is whole. 00:00 is rejected with 400 (send the day before as to), and so is a one-day window whose hourRange starts at or after toTime, which could hold no conversation. In the service-conversation reports, SLOW PATH for the last day only: the earlier days are still answered from the daily rows. _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
      - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
    - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted. Required with a service or API-key token.
    - `extensions` — array **(required)** — The users, by extension, digits only; a repeated extension counts once. Up to 50 users, and a period longer than 31 days takes 10 users or fewer (see date). ListServiceUsersAggregations with figureGroups rings alone, with or without include talkStats, takes up to 200 users for a period of up to 31 days, and up to 50 for a longer one. More users than the request allows is rejected with 400 naming the limit. The backend checks the company and limits the services to those the requesting user may see (see serviceIds), not the users: the client sends the users that the requesting user may see. A client that offers the PBX's current users cannot offer a user deleted since. _(minItems=1; maxItems=200)_
      - _array of_ `string`
    - `serviceIds` — array — Services (call groups, queues) to include, by id. With a list, every figure and row comes from the listed services only: sessions, pauses, partial pauses and wrap-ups from the user's status changes in them, merged over them by the same rules as without a list, and the conversations and rings of them. Nothing of the user's other services is returned, except their talk when includeOtherServicesTalk asks for it. Figures cover only the listed services: a user paused in every listed service counts as fully paused, and leaving them all ends the session, even if the user continues elsewhere. includeOtherServicesTalk adds talk elsewhere as time only. Absent or empty: every service of the user. A requesting user who may see only some services (the queue permissions of the services reports) gets the same rule over the services they may see: a listed service they may not see is left out, never refused, and without a list the report covers every service they may see. With none they may see, the report holds no figure, row or event of any service; the one exception is the talk in other services when a list was sent with includeOtherServicesTalk, which then counts every service as time only. _(maxItems=1000)_
      - _array of_ `string`
    - `sessionConnectionRecoverySeconds` — number — Connection recovery window, seconds, 0 to 7200; 120 when omitted: how long the user's phone may lose its connection before the session ends. A connection lost for longer ends the session at the moment of the loss (connectionLost); one back in time does not interrupt it. The PBX learns that a phone is gone only when it fails to ring it, and a paused user is not rung, so a phone lost during a pause leaves no trace. _(default=120; min=0; max=7200)_
    - `sessionInactivitySeconds` — number — Inactivity timeout, seconds, 300 to 43200; 7200 when omitted: after this long without an event the session ends at its last event. Events are joining or leaving a service; becoming reachable, paused in every service, unavailable or leaving all services; an answered conversation and its end. A ring is not an event, nor is a change of the pause reason, nor going from available to partially paused or back. The session never ends this way during an answered conversation. So waiting without events is not session time once the timeout has passed: against products that count all available time, this gives less session and idle time and more sessions. A user on a phone that stays registered, who never pauses and answers no conversation in the period, has no session. A pause in every service longer than the timeout ends the session at the pause's start (pauseOverInactivityTimeout), and that pause counts nothing; a partial pause never ends a session. _(default=7200; min=300; max=43200)_
  - `order` — object
  - `includeOtherServicesTalk` — boolean — With filter.serviceIds: also list otherServicesTalkStart and otherServicesTalkEnd, the user's talk in conversations of the services not listed, without caller or service. For a requesting user who may see only some services, the services not listed include those the user may not see. No effect without filter.serviceIds. Off when omitted.
  - `ringOutcomes` — array — Keep only the rings and conversations whose ring ended with one of these outcomes (ServiceUserRingOutcome: answered, answeredElsewhere, failed, serviceTimedOut, rejected, movedElsewhere, abandoned); answered keeps the conversations the user answered. Every other kind of event stays. Absent or empty: every ring and conversation. _(maxItems=7)_
    - _array of_ `ServiceUserRingOutcome`
  - `cursor` — string — The previous page's nextCursor, passed back unchanged with the same filter and order; omit it, or send it empty, for the first page. A malformed cursor is rejected with 400. _(maxLen=2048)_
  - `limit` — number — Rows per page, 1 to 200; 50 when omitted. Every page is computed from the whole requested period, so a small page is not cheaper than a large one. _(default=50; min=1; max=200)_
- **Response 200** (`ListServiceUsersEventsResponseContent`)
  - `timeZone` — string **(required)** — The IANA timezone the dates and buckets of this response are in: the PBX's own zone unless the request named one of the zones that PBX has stamped.
  - `pbx` — string **(required)** — The PBX serial this response covers: from filter.pbx or from the caller's token.
  - `toTime` — string — The cut of the last day this response applied: filter.date.toTime, HH:MM. Absent when the request sent none or 24:00 (the whole last day). A response without it to a request that sent a cut was answered over the whole last day by a version that does not know toTime: a client must not compare it with a cut period. _(pattern=^([01]\d|2[0-3]):[0-5]\d$)_
  - `sessionConnectionRecoverySeconds` — number **(required)** — The connection recovery window that applied, seconds: filter.sessionConnectionRecoverySeconds, or its default.
  - `sessionInactivitySeconds` — number **(required)** — The inactivity timeout that applied, seconds: filter.sessionInactivitySeconds, or its default.
  - `serviceIds` — array — filter.serviceIds as the request sent it, each once. Absent when the request listed none. For a requesting user who may see only some services, the report was computed from the listed services they may see (see ServiceUsersFilter.serviceIds); the list echoed is still the one sent.
    - _array of_ `string`
  - `items` — array **(required)**
    - _array of_ `ServiceUserEvent`
      - `time` — string **(required)** — When it happened. A session or a pause that began before the period starts at the period's start here; one still going at the period's end has no end event. _(format=date-time)_
      - `userExtension` — string **(required)**
      - `kind` — string **(required)** — The kinds of events on a user's timeline. _(enum: `sessionStart`, `sessionEnd`, `pauseStart`, `pauseEnd`, `partialPauseStart`, `partialPauseEnd`, `wrapUpStart`, `wrapUpEnd`, `otherServicesTalkStart`, `otherServicesTalkEnd`, `conversationAnswer`, `conversationEnd`, … (+1))_
      - `services` — array **(required)** — The service of a conversation or a ring; for a session event the services the user was in, for a pause or partial pause event those the user was paused in, for a wrap-up event those in wrap-up, at that moment (just before it for an end).
        - _array of_ `ServiceUserEventService`
          - `serviceId` — string **(required)**
          - `serviceName` — string — The service's name as stored with the agent's latest row in that service. Absent when the PBX sent none.
      - `sessionStartReason` — string — How a session started. _(enum: `register`, `join`, `unpause`, `conversationAnswer`)_
      - `openAtPeriodStart` — boolean — sessionStart only: true when the session was already open at the period's start; the row is then placed at the period's start.
      - `sessionEndReason` — string — How a session ended. _(enum: `leaveAllServices`, `connectionLost`, `inactivity`, `pauseOverInactivityTimeout`)_
      - `pauseReason` — string — pauseStart and pauseEnd: the pause's reason, as in ServiceUserPauseReason.pauseReason. Absent when the rows carry none.
      - `pauseMessage` — string — pauseStart and pauseEnd: the pause's message as the PBX sent it, such as the text the user gave with DND or AWAY. Absent when there is none.
      - `entity` — union — What is specific to a kind of conversation on a timeline row. A client must tolerate a member it does not know.
        - _oneOf_ — exactly one of:
          - **`call`**
            - `call` — ServiceUserEventCall **(required)** — The call of a timeline row.
              - `callId` — string **(required)** — The call's id (its session id), as in ServiceConversationCall.callId.
              - `flowIndex` — number — The call flow the service conversation belongs to, as in ServiceConversationCall.flowIndex: with callId it opens the call's record (GetCall).
              - `customer` — ServiceCustomer
                - _(nesting depth limit — see `ServiceCustomer` in the Schemas appendix)_
      - `ringOutcome` — string — How one ring of an agent ended. _(enum: `answered`, `answeredElsewhere`, `failed`, `serviceTimedOut`, `rejected`, `movedElsewhere`, `abandoned`)_
      - `talkAndHoldMs` — number — conversationEnd only: the conversation's talk and hold time, from the answer to the end.
      - `disconnectReason` — string — conversationEnd only: the reason the conversation left the service, as in ServiceConversation.disconnectReason: HANGUP, TRANSFER, FORWARD, PICKUP and the others listed there. Absent when the end carried none.
      - `durationMs` — number — sessionEnd, pauseEnd, partialPauseEnd, wrapUpEnd and otherServicesTalkEnd: the length of what ended, its part inside the period. On pauseEnd, partialPauseEnd and wrapUpEnd it is the whole stretch, the moments of a conversation included, so these durations do not add up to pauseMs or partialPauseMs when a conversation overlaps a pause, nor for a pause that outlasted the inactivity timeout. On ring: the ring's length, from its start to its end; absent when its start is not reported. Absent on the other events.
  - `nextCursor` — string — Cursor for the next page; absent on the last page.
- Errors: `400`, `401`, `403`, `422`, `503`

#### `POST` `/v2/history/services/users/pauses`

The users' pauses per pause reason over the period: how many and how long. The same pauses as the pauses and pauseMs of ListServiceUsersAggregations, split by reason, so the rows of a user add up to the user's figures. A user here is a PBX user who works in the services (call groups, queues); an agent is that user in one service. Each row is split again by the pause's message (messages). Computed on each request, like ListServiceUsersAggregations. A user token needs a premium licence. A service token together with `user` (the requesting user) is bound by that user's licence, the ACL right "Can use x-caracal" and the queue ACL, as a user token is. 503 when the permission check could not be completed; the request may be repeated. The generated clients repeat it on their own: with their default settings they make up to three attempts in all, with a short back-off between them, before the error reaches the caller.

- operationId: `ListServiceUsersPauses`
- **Scopes**: `history:ListServiceUsersPauses`, `history:read`
- **Parameters**
  - `company` (query) — string — The unique identifier of the tenant when a service token is used. _(minLen=3; maxLen=30)_
  - `user` (query) — string — With a service token: the requesting user, on whose behalf the report is read; the users reported on are those of filter.extensions. The requesting user's company must equal `company`, and their licence, the ACL right "Can use x-caracal" and the queue ACL apply: a requesting user who may see no queue gets no figures from any queue. Rejected with any other token. _(minLen=12; maxLen=12)_
- **Request body** (`application/json` — `ListServiceUsersPausesRequestContent`) **(required)**
  - `filter` — ServiceUsersFilter **(required)** — What the ListServiceUsers operations are computed over: the kind of conversations, the period, the PBX, the users, the services and the two session timers.
    - `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
    - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day; toTime may end the last day early. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400. A period always starts at 00:00 of its first day, in the report's time zone; a start time within the first day is not supported. To report on part of a single day, use a one-day period with toTime.
      - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
      - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
      - `toTime` — string — Time of day the last day (to) ends at, exclusive, HH:MM in timeZone; the days before it stay whole. In the service-conversation reports a conversation of the last day counts only when it entered the service's queue before this time, the moment the window's dates are judged on; in the ListServiceUsers operations the period ends at this time (ServiceUsersFilter.date). Lets a window that includes today be compared with the same span of an earlier one: Monday 00:00 to Thursday 10:15 of this week against the same of the previous week. Omitted or 24:00: the last day is whole. 00:00 is rejected with 400 (send the day before as to), and so is a one-day window whose hourRange starts at or after toTime, which could hold no conversation. In the service-conversation reports, SLOW PATH for the last day only: the earlier days are still answered from the daily rows. _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
      - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
    - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted. Required with a service or API-key token.
    - `extensions` — array **(required)** — The users, by extension, digits only; a repeated extension counts once. Up to 50 users, and a period longer than 31 days takes 10 users or fewer (see date). ListServiceUsersAggregations with figureGroups rings alone, with or without include talkStats, takes up to 200 users for a period of up to 31 days, and up to 50 for a longer one. More users than the request allows is rejected with 400 naming the limit. The backend checks the company and limits the services to those the requesting user may see (see serviceIds), not the users: the client sends the users that the requesting user may see. A client that offers the PBX's current users cannot offer a user deleted since. _(minItems=1; maxItems=200)_
      - _array of_ `string`
    - `serviceIds` — array — Services (call groups, queues) to include, by id. With a list, every figure and row comes from the listed services only: sessions, pauses, partial pauses and wrap-ups from the user's status changes in them, merged over them by the same rules as without a list, and the conversations and rings of them. Nothing of the user's other services is returned, except their talk when includeOtherServicesTalk asks for it. Figures cover only the listed services: a user paused in every listed service counts as fully paused, and leaving them all ends the session, even if the user continues elsewhere. includeOtherServicesTalk adds talk elsewhere as time only. Absent or empty: every service of the user. A requesting user who may see only some services (the queue permissions of the services reports) gets the same rule over the services they may see: a listed service they may not see is left out, never refused, and without a list the report covers every service they may see. With none they may see, the report holds no figure, row or event of any service; the one exception is the talk in other services when a list was sent with includeOtherServicesTalk, which then counts every service as time only. _(maxItems=1000)_
      - _array of_ `string`
    - `sessionConnectionRecoverySeconds` — number — Connection recovery window, seconds, 0 to 7200; 120 when omitted: how long the user's phone may lose its connection before the session ends. A connection lost for longer ends the session at the moment of the loss (connectionLost); one back in time does not interrupt it. The PBX learns that a phone is gone only when it fails to ring it, and a paused user is not rung, so a phone lost during a pause leaves no trace. _(default=120; min=0; max=7200)_
    - `sessionInactivitySeconds` — number — Inactivity timeout, seconds, 300 to 43200; 7200 when omitted: after this long without an event the session ends at its last event. Events are joining or leaving a service; becoming reachable, paused in every service, unavailable or leaving all services; an answered conversation and its end. A ring is not an event, nor is a change of the pause reason, nor going from available to partially paused or back. The session never ends this way during an answered conversation. So waiting without events is not session time once the timeout has passed: against products that count all available time, this gives less session and idle time and more sessions. A user on a phone that stays registered, who never pauses and answers no conversation in the period, has no session. A pause in every service longer than the timeout ends the session at the pause's start (pauseOverInactivityTimeout), and that pause counts nothing; a partial pause never ends a session. _(default=7200; min=300; max=43200)_
- **Response 200** (`ListServiceUsersPausesResponseContent`)
  - `timeZone` — string **(required)** — The IANA timezone the dates and buckets of this response are in: the PBX's own zone unless the request named one of the zones that PBX has stamped.
  - `pbx` — string **(required)** — The PBX serial this response covers: from filter.pbx or from the caller's token.
  - `toTime` — string — The cut of the last day this response applied: filter.date.toTime, HH:MM. Absent when the request sent none or 24:00 (the whole last day). A response without it to a request that sent a cut was answered over the whole last day by a version that does not know toTime: a client must not compare it with a cut period. _(pattern=^([01]\d|2[0-3]):[0-5]\d$)_
  - `sessionConnectionRecoverySeconds` — number **(required)** — The connection recovery window that applied, seconds: filter.sessionConnectionRecoverySeconds, or its default.
  - `sessionInactivitySeconds` — number **(required)** — The inactivity timeout that applied, seconds: filter.sessionInactivitySeconds, or its default.
  - `serviceIds` — array — filter.serviceIds as the request sent it, each once. Absent when the request listed none. For a requesting user who may see only some services, the report was computed from the listed services they may see (see ServiceUsersFilter.serviceIds); the list echoed is still the one sent.
    - _array of_ `string`
  - `items` — array **(required)** — One row per user and pause reason, by extension then reason; a user without a pause in the period has no row.
    - _array of_ `ServiceUserPauseReason`
      - `userExtension` — string **(required)**
      - `pauseReason` — string — The pause reason as the PBX sent it: AWAY or DND (the user's status), Manual change (a pause made in the service with no reason given), Auto-Pause on no answer (the service paused the agent after a ring the agent did not answer), or any other reason the PBX was given with the pause. The wrap-up reason is not here: it is wrapUpMs. A pause whose reason changed counts under the reason it began with; a pause set during a wrap-up counts under its own reason. Absent when the rows carry no reason.
      - `pauses` — number **(required)** — Pauses with this reason, counted as in ServiceUserTimeFigures.pauses.
      - `pauseMs` — number **(required)** — Their time, as in ServiceUserTimeFigures.pauseMs.
      - `messages` — array **(required)** — The same pauses by their message, most pauses first: at most 10 entries with a message of their own, one entry for the pauses without a message (never folded into the rest), and the remaining messages together in one last entry (otherMessages). Their pauses and pauseMs add up to the row's.
        - _array of_ `ServiceUserPauseMessage`
          - `pauseMessage` — string — The message the pause began with, such as the text the user gave with DND or AWAY, trimmed. Messages that differ only in letter case or in spaces around them are one entry, shown as one of their spellings. Absent for the pauses without a message, and on the otherMessages entry.
          - `otherMessages` — boolean **(required)** — True on the one entry that gathers the messages beyond the first 10.
          - `pauses` — number **(required)** — Pauses with this message, counted as in ServiceUserTimeFigures.pauses.
          - `pauseMs` — number **(required)** — Their time, as in ServiceUserTimeFigures.pauseMs.
- Errors: `400`, `401`, `403`, `422`, `503`

#### `POST` `/v2/history/services/users/rings`

The users' rings one at a time: one row per ring, newest first by the time the ring ended, keyset-paginated. One figure of ListServiceUsersAggregations named alone in figures, with the same filter and thresholds, lists exactly the rings that figure counts, so the list's length equals the figure; the one exception is a ring stored between the two requests while the period reaches today. Cheap for one user: read from the stored rings alone, without computing sessions, newest first through an index until the page is full. The cost grows with the number of users, each read up to a page, and, for a figure that matches few rings, with the length of the period. A user here is a PBX user who works in the services (call groups, queues); an agent is that user in one service. Each row carries the call, the flow and the service that open its queue visit with GetServiceConversation. A user token needs a premium licence. A service token together with `user` (the requesting user) is bound by that user's licence, the ACL right "Can use x-caracal" and the queue ACL, as a user token is. 503 when the permission check could not be completed; the request may be repeated. The generated clients repeat it on their own: with their default settings they make up to three attempts in all, with a short back-off between them, before the error reaches the caller.

- operationId: `ListServiceUsersRings`
- **Scopes**: `history:ListServiceUsersRings`, `history:read`
- **Parameters**
  - `company` (query) — string — The unique identifier of the tenant when a service token is used. _(minLen=3; maxLen=30)_
  - `user` (query) — string — With a service token: the requesting user, on whose behalf the report is read; the users reported on are those of filter.extensions. The requesting user's company must equal `company`, and their licence, the ACL right "Can use x-caracal" and the queue ACL apply: a requesting user who may see no queue gets no figures from any queue. Rejected with any other token. _(minLen=12; maxLen=12)_
- **Request body** (`application/json` — `ListServiceUsersRingsRequestContent`) **(required)**
  - `filter` — ServiceUsersFilter **(required)** — What the ListServiceUsers operations are computed over: the kind of conversations, the period, the PBX, the users, the services and the two session timers.
    - `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
    - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day; toTime may end the last day early. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400. A period always starts at 00:00 of its first day, in the report's time zone; a start time within the first day is not supported. To report on part of a single day, use a one-day period with toTime.
      - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
      - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
      - `toTime` — string — Time of day the last day (to) ends at, exclusive, HH:MM in timeZone; the days before it stay whole. In the service-conversation reports a conversation of the last day counts only when it entered the service's queue before this time, the moment the window's dates are judged on; in the ListServiceUsers operations the period ends at this time (ServiceUsersFilter.date). Lets a window that includes today be compared with the same span of an earlier one: Monday 00:00 to Thursday 10:15 of this week against the same of the previous week. Omitted or 24:00: the last day is whole. 00:00 is rejected with 400 (send the day before as to), and so is a one-day window whose hourRange starts at or after toTime, which could hold no conversation. In the service-conversation reports, SLOW PATH for the last day only: the earlier days are still answered from the daily rows. _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
      - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
    - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted. Required with a service or API-key token.
    - `extensions` — array **(required)** — The users, by extension, digits only; a repeated extension counts once. Up to 50 users, and a period longer than 31 days takes 10 users or fewer (see date). ListServiceUsersAggregations with figureGroups rings alone, with or without include talkStats, takes up to 200 users for a period of up to 31 days, and up to 50 for a longer one. More users than the request allows is rejected with 400 naming the limit. The backend checks the company and limits the services to those the requesting user may see (see serviceIds), not the users: the client sends the users that the requesting user may see. A client that offers the PBX's current users cannot offer a user deleted since. _(minItems=1; maxItems=200)_
      - _array of_ `string`
    - `serviceIds` — array — Services (call groups, queues) to include, by id. With a list, every figure and row comes from the listed services only: sessions, pauses, partial pauses and wrap-ups from the user's status changes in them, merged over them by the same rules as without a list, and the conversations and rings of them. Nothing of the user's other services is returned, except their talk when includeOtherServicesTalk asks for it. Figures cover only the listed services: a user paused in every listed service counts as fully paused, and leaving them all ends the session, even if the user continues elsewhere. includeOtherServicesTalk adds talk elsewhere as time only. Absent or empty: every service of the user. A requesting user who may see only some services (the queue permissions of the services reports) gets the same rule over the services they may see: a listed service they may not see is left out, never refused, and without a list the report covers every service they may see. With none they may see, the report holds no figure, row or event of any service; the one exception is the talk in other services when a list was sent with includeOtherServicesTalk, which then counts every service as time only. _(maxItems=1000)_
      - _array of_ `string`
    - `sessionConnectionRecoverySeconds` — number — Connection recovery window, seconds, 0 to 7200; 120 when omitted: how long the user's phone may lose its connection before the session ends. A connection lost for longer ends the session at the moment of the loss (connectionLost); one back in time does not interrupt it. The PBX learns that a phone is gone only when it fails to ring it, and a paused user is not rung, so a phone lost during a pause leaves no trace. _(default=120; min=0; max=7200)_
    - `sessionInactivitySeconds` — number — Inactivity timeout, seconds, 300 to 43200; 7200 when omitted: after this long without an event the session ends at its last event. Events are joining or leaving a service; becoming reachable, paused in every service, unavailable or leaving all services; an answered conversation and its end. A ring is not an event, nor is a change of the pause reason, nor going from available to partially paused or back. The session never ends this way during an answered conversation. So waiting without events is not session time once the timeout has passed: against products that count all available time, this gives less session and idle time and more sessions. A user on a phone that stays registered, who never pauses and answers no conversation in the period, has no session. A pause in every service longer than the timeout ends the session at the pause's start (pauseOverInactivityTimeout), and that pause counts nothing; a partial pause never ends a session. _(default=7200; min=300; max=43200)_
  - `figures` — array — Keep only the rings counted in these figures of ListServiceUsersAggregations, the members of ServiceUserRingFigures of the same names. One value alone lists exactly the rings of that figure. Several values list each ring counted in any of them once, and the length then equals no sum of figures, because the figures overlap: answered contains completed, transferred and short conversations, and quick transfers are transferred. Absent or empty: every ring of the users in the period. A server that does not know a value yet rejects the request with 400, so a client built against a newer contract must expect a 400 from an older server. _(maxItems=10)_
    - _array of_ `ServiceUserRingFigure`
  - `shortConversationSeconds` — number — With figures shortConversations: the threshold, as ListServiceUsersAggregations.shortConversationSeconds: 1 to 600; 10 when omitted; anything else is rejected with 400. No effect without shortConversations. The figures request and this list default the threshold each on their own: a caller that sent another value to one must send the same value to the other, or the list does not match the figure. _(default=10; min=1; max=600)_
  - `quickTransferSeconds` — number — With figures quickTransfers: the threshold, as ListServiceUsersAggregations.quickTransferSeconds: 1 to 600; 30 when omitted; anything else is rejected with 400. No effect without quickTransfers. The figures request and this list default the threshold each on their own: a caller that sent another value to one must send the same value to the other, or the list does not match the figure. _(default=30; min=1; max=600)_
  - `cursor` — string — The previous page's nextCursor, passed back unchanged with the same filter and figures; omit it, or send it empty, for the first page. A malformed cursor is rejected with 400. _(maxLen=2048)_
  - `limit` — number — Rows per page, 1 to 200; 50 when omitted. _(default=50; min=1; max=200)_
- **Response 200** (`ListServiceUsersRingsResponseContent`)
  - `timeZone` — string **(required)** — The IANA timezone the dates and buckets of this response are in: the PBX's own zone unless the request named one of the zones that PBX has stamped.
  - `pbx` — string **(required)** — The PBX serial this response covers: from filter.pbx or from the caller's token.
  - `toTime` — string — The cut of the last day this response applied: filter.date.toTime, HH:MM. Absent when the request sent none or 24:00 (the whole last day). A response without it to a request that sent a cut was answered over the whole last day by a version that does not know toTime: a client must not compare it with a cut period. _(pattern=^([01]\d|2[0-3]):[0-5]\d$)_
  - `items` — array **(required)**
    - _array of_ `ServiceUserRing`
      - `ringEndedAt` — string **(required)** — When the ring ended, the time the figures count it by; for an answered ring, about the answer. _(format=date-time)_
      - `userExtension` — string **(required)**
      - `serviceId` — string **(required)** — The service (call group, queue) the ring was for.
      - `entity` — union **(required)** — What is specific to a kind of conversation on a timeline row. A client must tolerate a member it does not know.
        - _oneOf_ — exactly one of:
          - **`call`**
            - `call` — ServiceUserEventCall **(required)** — The call of a timeline row.
              - `callId` — string **(required)** — The call's id (its session id), as in ServiceConversationCall.callId.
              - `flowIndex` — number — The call flow the service conversation belongs to, as in ServiceConversationCall.flowIndex: with callId it opens the call's record (GetCall).
              - `customer` — ServiceCustomer
                - _(nesting depth limit — see `ServiceCustomer` in the Schemas appendix)_
      - `ringOutcome` — string **(required)** — How one ring of an agent ended. _(enum: `answered`, `answeredElsewhere`, `failed`, `serviceTimedOut`, `rejected`, `movedElsewhere`, `abandoned`)_
      - `ringStartedAt` — string — When the agent's phone began to ring. Absent when it is not reported. _(format=date-time)_
      - `ringMs` — number — This ring's length, from its start to its end. Absent when the start is not reported.
      - `agentRingMs` — number — The agent's ring time in this queue visit up to and including this ring: the agent's phone may have rung several times for the same conversation in the visit; this adds those rings up, the pauses between them not counted. On an answered ring it is the ring sum that ServiceUserRingFigures.answeredRingSumMs adds up. Absent when this ring or an earlier ring of the agent in the visit has no length.
      - `answeredAt` — string — Answered rings only: the answer. _(format=date-time)_
      - `conversationEndedAt` — string — Answered rings only: the end of the service conversation. _(format=date-time)_
      - `talkAndHoldMs` — number — Answered rings only: the conversation's talk and hold time, from the answer to the end, as ServiceUserRingFigures.totalTalkAndHoldMs counts it.
      - `disconnectReason` — string — Answered rings only: the reason the conversation left the service, as in ServiceUserEvent.disconnectReason. Absent when the end carried none.
  - `nextCursor` — string — Cursor for the next page; absent on the last page.
  - `serviceIds` — array — filter.serviceIds as the request sent it, each once. Absent when the request listed none. For a requesting user who may see only some services, the list was read from the listed services they may see (see ServiceUsersFilter.serviceIds); the list echoed is still the one sent.
    - _array of_ `string`
  - `shortConversationSeconds` — number — Present when figures has shortConversations: the short-conversation threshold that applied, seconds, sent or defaulted.
  - `quickTransferSeconds` — number — Present when figures has quickTransfers: the quick-transfer threshold that applied, seconds, sent or defaulted.
- Errors: `400`, `401`, `403`, `422`, `503`

#### `POST` `/v2/history/services/users/sessions`

The users' sessions with time inside the period, each with how it started and ended, oldest first, keyset-paginated. A session is the user's working time in the services, not a login. A user here is a PBX user who works in the services (call groups, queues); an agent is that user in one service. Every page computes the sessions of the whole period again, so a deep page costs what the first one does. A user token needs a premium licence. A service token together with `user` (the requesting user) is bound by that user's licence, the ACL right "Can use x-caracal" and the queue ACL, as a user token is. 503 when the permission check could not be completed; the request may be repeated. The generated clients repeat it on their own: with their default settings they make up to three attempts in all, with a short back-off between them, before the error reaches the caller.

- operationId: `ListServiceUsersSessions`
- **Scopes**: `history:ListServiceUsersSessions`, `history:read`
- **Parameters**
  - `company` (query) — string — The unique identifier of the tenant when a service token is used. _(minLen=3; maxLen=30)_
  - `user` (query) — string — With a service token: the requesting user, on whose behalf the report is read; the users reported on are those of filter.extensions. The requesting user's company must equal `company`, and their licence, the ACL right "Can use x-caracal" and the queue ACL apply: a requesting user who may see no queue gets no figures from any queue. Rejected with any other token. _(minLen=12; maxLen=12)_
- **Request body** (`application/json` — `ListServiceUsersSessionsRequestContent`) **(required)**
  - `filter` — ServiceUsersFilter **(required)** — What the ListServiceUsers operations are computed over: the kind of conversations, the period, the PBX, the users, the services and the two session timers.
    - `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
    - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day; toTime may end the last day early. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400. A period always starts at 00:00 of its first day, in the report's time zone; a start time within the first day is not supported. To report on part of a single day, use a one-day period with toTime.
      - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
      - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
      - `toTime` — string — Time of day the last day (to) ends at, exclusive, HH:MM in timeZone; the days before it stay whole. In the service-conversation reports a conversation of the last day counts only when it entered the service's queue before this time, the moment the window's dates are judged on; in the ListServiceUsers operations the period ends at this time (ServiceUsersFilter.date). Lets a window that includes today be compared with the same span of an earlier one: Monday 00:00 to Thursday 10:15 of this week against the same of the previous week. Omitted or 24:00: the last day is whole. 00:00 is rejected with 400 (send the day before as to), and so is a one-day window whose hourRange starts at or after toTime, which could hold no conversation. In the service-conversation reports, SLOW PATH for the last day only: the earlier days are still answered from the daily rows. _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
      - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
    - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted. Required with a service or API-key token.
    - `extensions` — array **(required)** — The users, by extension, digits only; a repeated extension counts once. Up to 50 users, and a period longer than 31 days takes 10 users or fewer (see date). ListServiceUsersAggregations with figureGroups rings alone, with or without include talkStats, takes up to 200 users for a period of up to 31 days, and up to 50 for a longer one. More users than the request allows is rejected with 400 naming the limit. The backend checks the company and limits the services to those the requesting user may see (see serviceIds), not the users: the client sends the users that the requesting user may see. A client that offers the PBX's current users cannot offer a user deleted since. _(minItems=1; maxItems=200)_
      - _array of_ `string`
    - `serviceIds` — array — Services (call groups, queues) to include, by id. With a list, every figure and row comes from the listed services only: sessions, pauses, partial pauses and wrap-ups from the user's status changes in them, merged over them by the same rules as without a list, and the conversations and rings of them. Nothing of the user's other services is returned, except their talk when includeOtherServicesTalk asks for it. Figures cover only the listed services: a user paused in every listed service counts as fully paused, and leaving them all ends the session, even if the user continues elsewhere. includeOtherServicesTalk adds talk elsewhere as time only. Absent or empty: every service of the user. A requesting user who may see only some services (the queue permissions of the services reports) gets the same rule over the services they may see: a listed service they may not see is left out, never refused, and without a list the report covers every service they may see. With none they may see, the report holds no figure, row or event of any service; the one exception is the talk in other services when a list was sent with includeOtherServicesTalk, which then counts every service as time only. _(maxItems=1000)_
      - _array of_ `string`
    - `sessionConnectionRecoverySeconds` — number — Connection recovery window, seconds, 0 to 7200; 120 when omitted: how long the user's phone may lose its connection before the session ends. A connection lost for longer ends the session at the moment of the loss (connectionLost); one back in time does not interrupt it. The PBX learns that a phone is gone only when it fails to ring it, and a paused user is not rung, so a phone lost during a pause leaves no trace. _(default=120; min=0; max=7200)_
    - `sessionInactivitySeconds` — number — Inactivity timeout, seconds, 300 to 43200; 7200 when omitted: after this long without an event the session ends at its last event. Events are joining or leaving a service; becoming reachable, paused in every service, unavailable or leaving all services; an answered conversation and its end. A ring is not an event, nor is a change of the pause reason, nor going from available to partially paused or back. The session never ends this way during an answered conversation. So waiting without events is not session time once the timeout has passed: against products that count all available time, this gives less session and idle time and more sessions. A user on a phone that stays registered, who never pauses and answers no conversation in the period, has no session. A pause in every service longer than the timeout ends the session at the pause's start (pauseOverInactivityTimeout), and that pause counts nothing; a partial pause never ends a session. _(default=7200; min=300; max=43200)_
  - `cursor` — string — The previous page's nextCursor, passed back unchanged; omit it, or send it empty, for the first page. A malformed cursor is rejected with 400. _(maxLen=2048)_
  - `limit` — number — Rows per page, 1 to 200; 50 when omitted. _(default=50; min=1; max=200)_
- **Response 200** (`ListServiceUsersSessionsResponseContent`)
  - `timeZone` — string **(required)** — The IANA timezone the dates and buckets of this response are in: the PBX's own zone unless the request named one of the zones that PBX has stamped.
  - `pbx` — string **(required)** — The PBX serial this response covers: from filter.pbx or from the caller's token.
  - `toTime` — string — The cut of the last day this response applied: filter.date.toTime, HH:MM. Absent when the request sent none or 24:00 (the whole last day). A response without it to a request that sent a cut was answered over the whole last day by a version that does not know toTime: a client must not compare it with a cut period. _(pattern=^([01]\d|2[0-3]):[0-5]\d$)_
  - `sessionConnectionRecoverySeconds` — number **(required)** — The connection recovery window that applied, seconds: filter.sessionConnectionRecoverySeconds, or its default.
  - `sessionInactivitySeconds` — number **(required)** — The inactivity timeout that applied, seconds: filter.sessionInactivitySeconds, or its default.
  - `serviceIds` — array — filter.serviceIds as the request sent it, each once. Absent when the request listed none. For a requesting user who may see only some services, the report was computed from the listed services they may see (see ServiceUsersFilter.serviceIds); the list echoed is still the one sent.
    - _array of_ `string`
  - `items` — array **(required)**
    - _array of_ `ServiceUserSession`
      - `userExtension` — string **(required)**
      - `startedAt` — string **(required)** — The start, or the period's start for a session open then (openAtPeriodStart). _(format=date-time)_
      - `endedAt` — string **(required)** — The end, or the period's end (or now) for a session still open then (openAtPeriodEnd). _(format=date-time)_
      - `startReason` — string — How a session started. _(enum: `register`, `join`, `unpause`, `conversationAnswer`)_
      - `openAtPeriodStart` — boolean **(required)** — True when the session was already open at the period's start; startedAt is then the period's start.
      - `endReason` — string — How a session ended. _(enum: `leaveAllServices`, `connectionLost`, `inactivity`, `pauseOverInactivityTimeout`)_
      - `openAtPeriodEnd` — boolean **(required)** — True when the session was still open at the period's end, or now; endedAt is then that moment.
      - `durationMs` — number **(required)** — endedAt - startedAt.
      - `pauseMs` — number **(required)** — Time paused in every service inside this session, as in ServiceUserTimeFigures.pauseMs.
  - `nextCursor` — string — Cursor for the next page; absent on the last page.
- Errors: `400`, `401`, `403`, `422`, `503`

#### `POST` `/v2/history/user/calls`

Retrieves list of user calls using filters.

- operationId: `QueryUserCalls`
- **Scopes**: `history:QueryUserCalls`, `history:read`
- **Parameters**
  - `company` (query) — string — Company id. eg. it_w123123. Required for s2s auth.
  - `user` (query) — string — PBX user id. eg. 123123123. Can be applied only for s2s and pbx authorization.
- **Request body** (`application/json` — `QueryUserCallsRequestContent`)
  - `limit` — number — The maximum number of rows to return. _(default=50; min=1; max=100)_
  - `offset` — number — The offset from which to start. _(default=0; min=0)_
  - `filter` — QueryUserCallsFilter
    - `direction` — string _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`)_
    - `flags` — array
      - _array of_ `ConversationFlag`
    - `status` — string _(enum: `COMPLETED`, `MISSED`)_
    - `from` — string _(format=date-time)_
    - `to` — string _(format=date-time)_
    - `tags` — array
      - _array of_ `string`
    - `search` — string _(maxLen=64)_
    - `hasAttachment` — boolean
    - `userDirection` — string _(enum: `INCOMING`, `OUTGOING`)_
    - `archived` — string — How QueryUserCalls treats the calls the user archived. _(enum: `exclude`, `only`, `all`)_
- **Response 200** (`QueryUserCallsResponseContent`)
  - `calls` — array **(required)**
    - _array of_ `CallRecord`
      - `flowIndex` — number **(required)**
      - `startTime` — number **(required)**
      - `endTime` — number **(required)**
      - `connectTime` — number — Duration when the called party's phone rang (Ring Time in UI)
      - `talkTime` — number — Duration of conversation from the moment the call is answered until it ends, excluding hold time
      - `waitTime` — number — Duration spent on IVR, dialplan applications, playback, etc. before the call is answered
      - `queueTime` — number — Duration of call waiting in queue
      - `holdTime` — number — Duration the call was on hold after being answered
      - `duration` — number **(required)** — Total duration = connectTime + waitTime + queueTime + talkTime + holdTime
      - `caller` — CallParticipant
        - `type` — string **(required)** _(enum: `REMOTE`, `LOCAL`)_
        - `phone` — string
        - `name` — string
        - `company` — string _(minLen=3; maxLen=30)_
        - `email` — string
        - `userId` — string
        - `userExtension` — string
        - `userDepartment` — string
        - `groupId` — string
        - `groupName` — string
        - `userAgent` — string
        - `userDevice` — string _(enum: `COLLABORATION_WEB`, `COLLABORATION_IOS`, `COLLABORATION_ANDROID`, `XBEES_WEB`, `XBEES_IOS`, `XBEES_ANDROID`, `WILDIX_PHONE`, `WILDIX_DEVICE`, `VOICEBOT`, `UNKNOWN`, `COLLABORATION7_WEB`, `COLLABORATION7_IOS`, … (+5))_
        - `role` — string **(required)** _(enum: `CLIENT`, `AGENT`)_
        - `license` — string
        - `sipCallId` — string — A unique identifier for the SIP call session used to control the call e.g., answer, hold, transfer, hang up.
        - `publicAddress` — string — Represents a network endpoint consisting of a public IP address and a port number. Example: '123.45.67.89:59317'
        - `privateAddress` — string — Represents a network endpoint consisting of a private IP address and a port number. Example: '172.16.1.2:54003'
        - `location` — string — The location specifies a geographic point using latitude and longitude coordinates. Example 'lat=29.3008&lon=1.7002'
      - `callee` — CallParticipant
        - `type` — string **(required)** _(enum: `REMOTE`, `LOCAL`)_
        - `phone` — string
        - `name` — string
        - `company` — string _(minLen=3; maxLen=30)_
        - `email` — string
        - `userId` — string
        - `userExtension` — string
        - `userDepartment` — string
        - `groupId` — string
        - `groupName` — string
        - `userAgent` — string
        - `userDevice` — string _(enum: `COLLABORATION_WEB`, `COLLABORATION_IOS`, `COLLABORATION_ANDROID`, `XBEES_WEB`, `XBEES_IOS`, `XBEES_ANDROID`, `WILDIX_PHONE`, `WILDIX_DEVICE`, `VOICEBOT`, `UNKNOWN`, `COLLABORATION7_WEB`, `COLLABORATION7_IOS`, … (+5))_
        - `role` — string **(required)** _(enum: `CLIENT`, `AGENT`)_
        - `license` — string
        - `sipCallId` — string — A unique identifier for the SIP call session used to control the call e.g., answer, hold, transfer, hang up.
        - `publicAddress` — string — Represents a network endpoint consisting of a public IP address and a port number. Example: '123.45.67.89:59317'
        - `privateAddress` — string — Represents a network endpoint consisting of a private IP address and a port number. Example: '172.16.1.2:54003'
        - `location` — string — The location specifies a geographic point using latitude and longitude coordinates. Example 'lat=29.3008&lon=1.7002'
      - `service` — string
      - `serviceNumber` — string
      - `destination` — string
      - `direction` — string _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`, `UNDEFINED`)_
      - `trunkName` — string
      - `trunkDirection` — string
      - `queueName` — string
      - `queueId` — string
      - `queuePosition` — number — Position of the call in the queue (1-based). Updated from consume events and emitted on live progress and record flows.
      - `tags` — array
        - _array of_ `string`
      - `flags` — array
        - _array of_ `string`
      - `callerMos` — string
      - `calleeMos` — string
      - `xhoppersConfId` — string
      - `recordings` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
        - _array of_ `string`
      - `recordingsData` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
        - _array of_ `CallFlowRecording`
          - `fileName` — string **(required)**
          - `start` — number **(required)**
          - `end` — number **(required)**
          - `owner` — string **(required)** _(enum: `callee`, `caller`, `system`)_
          - `url` — string **(required)**
          - `pauses` — array **(required)**
            - _array of_ `CallRecordPause`
              - _(nesting depth limit — see `CallRecordPause` in the Schemas appendix)_
      - `mergeWith` — string
      - `splitReason` — string
      - `splitTransferType` — string
      - `consultationOf` — string — The call that this call is a consultation for, as a PBX LinkedID without the company prefix. Present on the flow that rings the target of an attended transfer; absent on other flows and other calls.
      - `remotePhone` — string
      - `remotePhoneCountryCode` — number
      - `remotePhoneCountryCodeStr` — string
      - `remotePhoneLocation` — string
      - `callStatus` — string _(enum: `COMPLETED`, `MISSED`)_
      - `transcriptionStatus` — string _(enum: `AVAILABLE`, `POST_TRANSCRIPTION`, `UNAVAILABLE`)_
      - `transcriptionLanguage` — string
      - `transcriptionSeconds` — number
      - `annotationsStatus` — string _(enum: `AVAILABLE`, `UNAVAILABLE`)_
      - `annotationsByKey` — AnnotationsMap — The newest annotation per `AnnotationKey`: the current value of everything the conversation tracks, without reading the history. Keyed annotations only — a one-off annotation appears solely in `annotations`.
        - _map of_ `Annotation`
          - `id` — string **(required)** — Identity of this emission. Annotations are applied once per id: re-sending one already recorded on the conversation is ignored.
          - `time` — number **(required)**
          - `key` — string — Identity of the value, when the annotation is one reading of something that changes over the conversation. See AnnotationKey. _(pattern=^[a-z0-9][a-z0-9_.-]*$; maxLen=100)_
          - `payload` — union **(required)**
            - _oneOf_ — exactly one of:
              - **`tag`**
                - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
              - **`text`**
                - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
              - **`variables`**
                - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
              - **`result`**
                - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
              - **`metric`**
                - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
          - `source` — AnnotationSource **(required)** — Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape.
            - `type` — string **(required)** _(enum: `chatbot`, `voicebot`, `user`, `system`, `copilot`)_
            - `id` — string — Stable identifier of the producer (e.g. tool id, user id, copilot session id).
            - `name` — string — Human-readable name of the producer (e.g. tool name, user display name).
      - `attachment` — string — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
      - `attachmentType` — string _(enum: `VOICEMAIL`, `FAX`)_
      - `attachmentDestinations` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
        - _array of_ `CallFlowAttachmentDestination`
          - `phone` — string
          - `name` — string
          - `email` — string
          - `userId` — string
          - `userExtension` — string
          - `userDepartment` — string
          - `groupId` — string
          - `groupName` — string
      - `attachments` — array
        - _array of_ `CallFlowAttachment`
          - _oneOf_ — exactly one of:
            - **`recording`**
              - `recording` — CallFlowRecording **(required)**
                - _(nesting depth limit — see `CallFlowRecording` in the Schemas appendix)_
            - **`fax`**
              - `fax` — CallFlowFax **(required)**
                - _(nesting depth limit — see `CallFlowFax` in the Schemas appendix)_
            - **`voicemail`**
              - `voicemail` — CallFlowVoicemail **(required)**
                - _(nesting depth limit — see `CallFlowVoicemail` in the Schemas appendix)_
      - `notifications` — CallFlowNotifications
        - `destinations` — array
          - _array of_ `CallFlowAttachmentDestination`
            - `phone` — string
            - `name` — string
            - `email` — string
            - `userId` — string
            - `userExtension` — string
            - `userDepartment` — string
            - `groupId` — string
            - `groupName` — string
        - `type` — array
          - _array of_ `string`
      - `id` — string **(required)**
      - `pbx` — string **(required)**
      - `time` — number **(required)**
      - `company` — string **(required)** _(minLen=3; maxLen=30)_
      - `licenses` — array **(required)**
        - _array of_ `License`
      - `type` — object **(required)**
      - `callStatusForCallee` — string _(enum: `ANSWERED`, `ANSWERED_LATER`, `MISSED`, `MISSED_LATER`, `VOICEMAIL_DUPLICATE`, `PENDING`)_
- Errors: `400`, `401`

#### `POST` `/v2/history/user/calls/archive`

Archives or unarchives whole calls in the requesting user's own call history. Archive hides a call only for this user and can be undone; nothing else changes. Calls that are not in the user's own call history are skipped silently and are not listed in the output. Only x-bees user tokens may call it; service, pbx and API key tokens are refused with 403.

- operationId: `ArchiveUserCalls`
- **Scopes**: `history:ArchiveUserCalls`
- **Parameters**
  - `company` (query) — string — Company id. Not accepted: the company comes from the x-bees token, and a value here is refused with 400.
  - `user` (query) — string — User id. Optional: the user comes from the x-bees token, and a different value is refused with 403.
- **Request body** (`application/json` — `ArchiveUserCallsRequestContent`) **(required)**
  - `archived` — boolean **(required)** — true archives the calls, false unarchives them.
  - `calls` — array **(required)** — Call ids (conversations.session_id) of whole calls, every flow included. 1 to 100 per request. _(minItems=1; maxItems=100)_
    - _array of_ `string`
- **Response 200** (`ArchiveUserCallsResponseContent`)
  - `calls` — array **(required)** — Call ids that are now in the requested state for this user, including calls that already were. Skipped calls are not listed.
    - _array of_ `string`
- Errors: `400`, `401`, `403`

### Schemas appendix — History API

<details><summary>254 component schemas</summary>

**`ActionElement`**

- _oneOf_ — exactly one of:
  - **`button`**
    - `button` — ButtonElement **(required)**
      - `text` — string **(required)** _(minLen=1; maxLen=96)_
      - `handler` — union **(required)**
        - _oneOf_ — exactly one of:
          - **`link`**
            - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
          - **`reply`**
            - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
          - **`action`**
            - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
      - `variant` — string _(enum: `contained`, `outlined`)_
      - `disabled` — boolean

**`Annotation`**

- `id` — string **(required)** — Identity of this emission. Annotations are applied once per id: re-sending one already recorded on the conversation is ignored.
- `time` — number **(required)**
- `key` — string — Identity of the value, when the annotation is one reading of something that changes over the conversation. See AnnotationKey. _(pattern=^[a-z0-9][a-z0-9_.-]*$; maxLen=100)_
- `payload` — union **(required)**
  - _oneOf_ — exactly one of:
    - **`tag`**
      - `tag` — string **(required)** _(maxLen=50)_
    - **`text`**
      - `text` — string **(required)** _(maxLen=4096)_
    - **`variables`**
      - `variables` — AnnotationVariablesValue **(required)** — Capability variable values captured for an annotation. Runtime services enforce serialized payload size limits.
        - `value` — any **(required)**
    - **`result`**
      - `result` — AnnotationResultValue **(required)** — Tool result captured for an annotation. Runtime services enforce serialized payload size limits.
        - `value` — any **(required)**
    - **`metric`**
      - `metric` — AnnotationMetricValue **(required)** — A named value observed during the conversation, and the reading it replaces — a CSAT score, a talk ratio, the outcome of an evaluation. Emitted with an `AnnotationKey`, which is what makes the newest reading addressable in `annotationsByKey` while the series stays in `annotations`. Runtime services enforce serialized payload size limits.
        - `value` — any **(required)** — The reading, as its producer models it: a score, a label, a number, or an object such as `{"customerRatio": 0.42, "agentRatio": 0.58}`.
        - `previous` — any — The reading this one replaces, so a consumer can render the change without loading the history. Absent on the first reading.
        - `label` — string — Human-readable name of the value, e.g. 'CSAT' or 'Talk ratio'. _(maxLen=100)_
- `source` — AnnotationSource **(required)** — Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape.
  - `type` — string **(required)** _(enum: `chatbot`, `voicebot`, `user`, `system`, `copilot`)_
  - `id` — string — Stable identifier of the producer (e.g. tool id, user id, copilot session id).
  - `name` — string — Human-readable name of the producer (e.g. tool name, user display name).

**`AnnotationMetricValue`**

_A named value observed during the conversation, and the reading it replaces — a CSAT score, a talk ratio, the outcome of an evaluation. Emitted with an `AnnotationKey`, which is what makes the newest reading addressable in `annotationsByKey` while the series stays in `annotations`. Runtime services enforce serialized payload size limits._

- `value` — any **(required)** — The reading, as its producer models it: a score, a label, a number, or an object such as `{"customerRatio": 0.42, "agentRatio": 0.58}`.
- `previous` — any — The reading this one replaces, so a consumer can render the change without loading the history. Absent on the first reading.
- `label` — string — Human-readable name of the value, e.g. 'CSAT' or 'Talk ratio'. _(maxLen=100)_

**`AnnotationPayload`**

- _oneOf_ — exactly one of:
  - **`tag`**
    - `tag` — string **(required)** _(maxLen=50)_
  - **`text`**
    - `text` — string **(required)** _(maxLen=4096)_
  - **`variables`**
    - `variables` — AnnotationVariablesValue **(required)** — Capability variable values captured for an annotation. Runtime services enforce serialized payload size limits.
      - `value` — any **(required)**
  - **`result`**
    - `result` — AnnotationResultValue **(required)** — Tool result captured for an annotation. Runtime services enforce serialized payload size limits.
      - `value` — any **(required)**
  - **`metric`**
    - `metric` — AnnotationMetricValue **(required)** — A named value observed during the conversation, and the reading it replaces — a CSAT score, a talk ratio, the outcome of an evaluation. Emitted with an `AnnotationKey`, which is what makes the newest reading addressable in `annotationsByKey` while the series stays in `annotations`. Runtime services enforce serialized payload size limits.
      - `value` — any **(required)** — The reading, as its producer models it: a score, a label, a number, or an object such as `{"customerRatio": 0.42, "agentRatio": 0.58}`.
      - `previous` — any — The reading this one replaces, so a consumer can render the change without loading the history. Absent on the first reading.
      - `label` — string — Human-readable name of the value, e.g. 'CSAT' or 'Talk ratio'. _(maxLen=100)_

**`AnnotationResultValue`**

_Tool result captured for an annotation. Runtime services enforce serialized payload size limits._

- `value` — any **(required)**

**`AnnotationSource`**

_Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape._

- `type` — string **(required)** _(enum: `chatbot`, `voicebot`, `user`, `system`, `copilot`)_
- `id` — string — Stable identifier of the producer (e.g. tool id, user id, copilot session id).
- `name` — string — Human-readable name of the producer (e.g. tool name, user display name).

**`AnnotationSourceType`**

- string _(enum: `chatbot`, `voicebot`, `user`, `system`, `copilot`)_

**`AnnotationVariablesValue`**

_Capability variable values captured for an annotation. Runtime services enforce serialized payload size limits._

- `value` — any **(required)**

**`AnnotationsMap`**

_The newest annotation per `AnnotationKey`: the current value of everything the conversation tracks, without reading the history. Keyed annotations only — a one-off annotation appears solely in `annotations`._

- _map of_ `Annotation`
  - `id` — string **(required)** — Identity of this emission. Annotations are applied once per id: re-sending one already recorded on the conversation is ignored.
  - `time` — number **(required)**
  - `key` — string — Identity of the value, when the annotation is one reading of something that changes over the conversation. See AnnotationKey. _(pattern=^[a-z0-9][a-z0-9_.-]*$; maxLen=100)_
  - `payload` — union **(required)**
    - _oneOf_ — exactly one of:
      - **`tag`**
        - `tag` — string **(required)** _(maxLen=50)_
      - **`text`**
        - `text` — string **(required)** _(maxLen=4096)_
      - **`variables`**
        - `variables` — AnnotationVariablesValue **(required)** — Capability variable values captured for an annotation. Runtime services enforce serialized payload size limits.
          - _(nesting depth limit — see `AnnotationVariablesValue` in the Schemas appendix)_
      - **`result`**
        - `result` — AnnotationResultValue **(required)** — Tool result captured for an annotation. Runtime services enforce serialized payload size limits.
          - _(nesting depth limit — see `AnnotationResultValue` in the Schemas appendix)_
      - **`metric`**
        - `metric` — AnnotationMetricValue **(required)** — A named value observed during the conversation, and the reading it replaces — a CSAT score, a talk ratio, the outcome of an evaluation. Emitted with an `AnnotationKey`, which is what makes the newest reading addressable in `annotationsByKey` while the series stays in `annotations`. Runtime services enforce serialized payload size limits.
          - _(nesting depth limit — see `AnnotationMetricValue` in the Schemas appendix)_
  - `source` — AnnotationSource **(required)** — Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape.
    - `type` — string **(required)** _(enum: `chatbot`, `voicebot`, `user`, `system`, `copilot`)_
    - `id` — string — Stable identifier of the producer (e.g. tool id, user id, copilot session id).
    - `name` — string — Human-readable name of the producer (e.g. tool name, user display name).

**`AnnotationsStatus`**

- string _(enum: `AVAILABLE`, `UNAVAILABLE`)_

**`ArchiveUserCallsRequestContent`**

- `archived` — boolean **(required)** — true archives the calls, false unarchives them.
- `calls` — array **(required)** — Call ids (conversations.session_id) of whole calls, every flow included. 1 to 100 per request. _(minItems=1; maxItems=100)_
  - _array of_ `string`

**`ArchiveUserCallsResponseContent`**

- `calls` — array **(required)** — Call ids that are now in the requested state for this user, including calls that already were. Skipped calls are not listed.
  - _array of_ `string`

**`ArchivedCallsFilter`**

_How QueryUserCalls treats the calls the user archived._

- string _(enum: `exclude`, `only`, `all`)_

**`BroadcastNotFoundExceptionResponseContent`**

- `message` — string

**`BroadcastRecord`**

- `id` — string **(required)** — The day of the broadcast: a session id made by wda-flink, the same for every event of the day.
- `broadcastId` — string **(required)** — The broadcast itself, as the channel of a chat: every day of one broadcast carries the same id.
- `time` — number **(required)**
- `company` — string **(required)** _(minLen=3; maxLen=30)_
- `subject` — string **(required)** — The broadcast's name in the PBX broadcast list.
- `date` — string **(required)** — The store's date of the day, `yyyy-MM-dd`, in `timeZone`.
- `timeZone` — string **(required)** — IANA time zone the day was cut by: the zone of the PBX when the day opened. It describes this day and does not change within it.
- `transcriptionLanguage` — string
- `pbx` — string
- `startTime` — number **(required)** — The start of the day's first line; on a day without speech (`hasSpeech` false), the first join counted in the day.
- `endTime` — number **(required)** — The end of the day's last phrase or announcement. On a day without speech (`hasSpeech` false), the last LEAVE, or the day's close when someone was still in the broadcast then.
- `duration` — number **(required)**
- `participants` — array **(required)** — Everyone who was in the broadcast during the day, with the time in it and the time speaking. A member's time in the day is counted up to the day's end.
  - _array of_ `ConferenceAnalyticsRecordParticipant`
    - `jid` — string **(required)**
    - `info` — ConferenceParticipant **(required)**
      - `type` — string **(required)** _(enum: `EXTERNAL`, `EXTERNAL_DIAL_IN`, `PBX`, `PBX_SIP`, `XBS`)_
      - `role` — string _(enum: `CLIENT`, `AGENT`)_
      - `jid` — string — A unique identifier to avoid duplicates if user re-connect from different devices.
      - `name` — string
      - `email` — string
      - `phone` — string
      - `department` — string
      - `company` — string _(minLen=3; maxLen=30)_
      - `pbxSerial` — string
      - `pbxExtension` — string
      - `pbxGroupId` — string
      - `xbsId` — string
      - `license` — string _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
    - `totalDuration` — number **(required)**
    - `totalSpeakDuration` — number **(required)**
    - `joinTime` — number **(required)**
- `hasSpeech` — boolean — False when nobody on the team spoke during the day, so its lines, if any, are announcements; absent on days stored before it existed, which all had speech.
- `type` — object **(required)**

**`BroadcastTranscriptionNotFoundExceptionResponseContent`**

- `message` — string

**`BroadcastTranscriptionRecord`**

- `id` — string **(required)** — The day of the broadcast: a session id made by wda-flink, the same for every event of the day.
- `broadcastId` — string **(required)** — The broadcast itself, as the channel of a chat: every day of one broadcast carries the same id.
- `time` — number **(required)**
- `company` — string **(required)** _(minLen=3; maxLen=30)_
- `type` — object **(required)**
- `transcriptions` — array **(required)** — The words of the day, in the shape of a conference transcription.
  - _array of_ `ConferenceTranscription`
    - `start` — number **(required)**
    - `end` — number **(required)**
    - `chunks` — array **(required)**
      - _array of_ `ConferenceTranscriptionChunk`
        - _(nesting depth limit — see `ConferenceTranscriptionChunk` in the Schemas appendix)_

**`ButtonActionHandler`**

- `id` — string **(required)** — A unique ID of the action within the message. _(minLen=1; maxLen=32)_

**`ButtonElement`**

- `text` — string **(required)** _(minLen=1; maxLen=96)_
- `handler` — union **(required)**
  - _oneOf_ — exactly one of:
    - **`link`**
      - `link` — ButtonLinkHandler **(required)**
        - `url` — string **(required)** — A URL that a client opens for the user from a button or an action result. Allowed schemes, case-insensitive: http, https (absolute URL with a host), sip, sips, tel, callto, mailto, wildix, x-bees, xbees. Any other scheme (javascript:, data:, vbscript:, file:, blob:, ...), relative and protocol-relative URLs and leading whitespace are rejected. _(pattern=^(?:[Hh][Tt][Tt][Pp][Ss]?://[^\s/$.?#][^\s]*|(?:[Ss][Ii][Pp][Ss]?|[Tt][Ee][Ll]|[Cc][Aa][Ll][Ll][Tt][Oo]|[Mm][Aa][Ii][Ll][Tt][Oo]|[Ww][Ii][Ll][Dd][Ii][Xx]|[Xx]-?[Bb][Ee][Ee][Ss]):[^\s]+)$; minLen=3; maxLen=2048)_
    - **`reply`**
      - `reply` — ButtonReplyHandler **(required)**
        - `text` — string _(minLen=1; maxLen=128)_
    - **`action`**
      - `action` — ButtonActionHandler **(required)**
        - `id` — string **(required)** — A unique ID of the action within the message. _(minLen=1; maxLen=32)_
- `variant` — string _(enum: `contained`, `outlined`)_
- `disabled` — boolean

**`ButtonHandler`**

- _oneOf_ — exactly one of:
  - **`link`**
    - `link` — ButtonLinkHandler **(required)**
      - `url` — string **(required)** — A URL that a client opens for the user from a button or an action result. Allowed schemes, case-insensitive: http, https (absolute URL with a host), sip, sips, tel, callto, mailto, wildix, x-bees, xbees. Any other scheme (javascript:, data:, vbscript:, file:, blob:, ...), relative and protocol-relative URLs and leading whitespace are rejected. _(pattern=^(?:[Hh][Tt][Tt][Pp][Ss]?://[^\s/$.?#][^\s]*|(?:[Ss][Ii][Pp][Ss]?|[Tt][Ee][Ll]|[Cc][Aa][Ll][Ll][Tt][Oo]|[Mm][Aa][Ii][Ll][Tt][Oo]|[Ww][Ii][Ll][Dd][Ii][Xx]|[Xx]-?[Bb][Ee][Ee][Ss]):[^\s]+)$; minLen=3; maxLen=2048)_
  - **`reply`**
    - `reply` — ButtonReplyHandler **(required)**
      - `text` — string _(minLen=1; maxLen=128)_
  - **`action`**
    - `action` — ButtonActionHandler **(required)**
      - `id` — string **(required)** — A unique ID of the action within the message. _(minLen=1; maxLen=32)_

**`ButtonLinkHandler`**

- `url` — string **(required)** — A URL that a client opens for the user from a button or an action result. Allowed schemes, case-insensitive: http, https (absolute URL with a host), sip, sips, tel, callto, mailto, wildix, x-bees, xbees. Any other scheme (javascript:, data:, vbscript:, file:, blob:, ...), relative and protocol-relative URLs and leading whitespace are rejected. _(pattern=^(?:[Hh][Tt][Tt][Pp][Ss]?://[^\s/$.?#][^\s]*|(?:[Ss][Ii][Pp][Ss]?|[Tt][Ee][Ll]|[Cc][Aa][Ll][Ll][Tt][Oo]|[Mm][Aa][Ii][Ll][Tt][Oo]|[Ww][Ii][Ll][Dd][Ii][Xx]|[Xx]-?[Bb][Ee][Ee][Ss]):[^\s]+)$; minLen=3; maxLen=2048)_

**`ButtonReplyHandler`**

- `text` — string _(minLen=1; maxLen=128)_

**`ButtonVariant`**

- string _(enum: `contained`, `outlined`)_

**`CallAnnotationsNotFoundExceptionResponseContent`**

- `message` — string

**`CallAnnotationsRecord`**

- `id` — string **(required)**
- `pbx` — string **(required)**
- `time` — number **(required)**
- `company` — string **(required)** _(minLen=3; maxLen=30)_
- `licenses` — array **(required)**
  - _array of_ `License`
- `type` — object **(required)**
- `flowIndex` — number **(required)**
- `flowStartTime` — number **(required)**
- `callStartTime` — number **(required)**
- `annotations` — array **(required)** — Every annotation recorded on the conversation, oldest first — the history of what was observed, superseded readings of a keyed value included. _(maxItems=250)_
  - _array of_ `Annotation`
    - `id` — string **(required)** — Identity of this emission. Annotations are applied once per id: re-sending one already recorded on the conversation is ignored.
    - `time` — number **(required)**
    - `key` — string — Identity of the value, when the annotation is one reading of something that changes over the conversation. See AnnotationKey. _(pattern=^[a-z0-9][a-z0-9_.-]*$; maxLen=100)_
    - `payload` — union **(required)**
      - _oneOf_ — exactly one of:
        - **`tag`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`text`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`variables`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`result`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`metric`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
    - `source` — AnnotationSource **(required)** — Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape.
      - `type` — string **(required)** _(enum: `chatbot`, `voicebot`, `user`, `system`, `copilot`)_
      - `id` — string — Stable identifier of the producer (e.g. tool id, user id, copilot session id).
      - `name` — string — Human-readable name of the producer (e.g. tool name, user display name).

**`CallDevice`**

- string _(enum: `COLLABORATION_WEB`, `COLLABORATION_IOS`, `COLLABORATION_ANDROID`, `XBEES_WEB`, `XBEES_IOS`, `XBEES_ANDROID`, `WILDIX_PHONE`, `WILDIX_DEVICE`, `VOICEBOT`, `UNKNOWN`, `COLLABORATION7_WEB`, `COLLABORATION7_IOS`, … (+5))_

**`CallDirection`**

- string _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`, `UNDEFINED`)_

**`CallFlowAttachment`**

- _oneOf_ — exactly one of:
  - **`recording`**
    - `recording` — CallFlowRecording **(required)**
      - `fileName` — string **(required)**
      - `start` — number **(required)**
      - `end` — number **(required)**
      - `owner` — string **(required)** _(enum: `callee`, `caller`, `system`)_
      - `url` — string **(required)**
      - `pauses` — array **(required)**
        - _array of_ `CallRecordPause`
          - _(nesting depth limit — see `CallRecordPause` in the Schemas appendix)_
  - **`fax`**
    - `fax` — CallFlowFax **(required)**
      - `url` — string **(required)**
      - `status` — string _(enum: `ok`, `error`)_
      - `destinations` — array
        - _array of_ `CallFlowAttachmentDestination`
          - _(nesting depth limit — see `CallFlowAttachmentDestination` in the Schemas appendix)_
      - `owner` — string _(enum: `callee`, `caller`, `system`)_
      - `error` — string — Text with the reason for the error in case of unsuccessful fax delivery
  - **`voicemail`**
    - `voicemail` — CallFlowVoicemail **(required)**
      - `url` — string **(required)**
      - `destinations` — array
        - _array of_ `CallFlowAttachmentDestination`
          - _(nesting depth limit — see `CallFlowAttachmentDestination` in the Schemas appendix)_
      - `owner` — string _(enum: `callee`, `caller`, `system`)_

**`CallFlowAttachmentDestination`**

- `phone` — string
- `name` — string
- `email` — string
- `userId` — string
- `userExtension` — string
- `userDepartment` — string
- `groupId` — string
- `groupName` — string

**`CallFlowAttachmentStatus`**

- string _(enum: `ok`, `error`)_

**`CallFlowAttachmentType`**

- string _(enum: `VOICEMAIL`, `FAX`)_

**`CallFlowFax`**

- `url` — string **(required)**
- `status` — string _(enum: `ok`, `error`)_
- `destinations` — array
  - _array of_ `CallFlowAttachmentDestination`
    - `phone` — string
    - `name` — string
    - `email` — string
    - `userId` — string
    - `userExtension` — string
    - `userDepartment` — string
    - `groupId` — string
    - `groupName` — string
- `owner` — string _(enum: `callee`, `caller`, `system`)_
- `error` — string — Text with the reason for the error in case of unsuccessful fax delivery

**`CallFlowNotifications`**

- `destinations` — array
  - _array of_ `CallFlowAttachmentDestination`
    - `phone` — string
    - `name` — string
    - `email` — string
    - `userId` — string
    - `userExtension` — string
    - `userDepartment` — string
    - `groupId` — string
    - `groupName` — string
- `type` — array
  - _array of_ `string`

**`CallFlowRecording`**

- `fileName` — string **(required)**
- `start` — number **(required)**
- `end` — number **(required)**
- `owner` — string **(required)** _(enum: `callee`, `caller`, `system`)_
- `url` — string **(required)**
- `pauses` — array **(required)**
  - _array of_ `CallRecordPause`
    - `start` — number
    - `end` — number
    - `reason` — string _(enum: `pause`, `hold`)_

**`CallFlowTranscriptionStatus`**

- string _(enum: `AVAILABLE`, `POST_TRANSCRIPTION`, `UNAVAILABLE`)_

**`CallFlowVoicemail`**

- `url` — string **(required)**
- `destinations` — array
  - _array of_ `CallFlowAttachmentDestination`
    - `phone` — string
    - `name` — string
    - `email` — string
    - `userId` — string
    - `userExtension` — string
    - `userDepartment` — string
    - `groupId` — string
    - `groupName` — string
- `owner` — string _(enum: `callee`, `caller`, `system`)_

**`CallNotFoundExceptionResponseContent`**

- `message` — string

**`CallParticipant`**

- `type` — string **(required)** _(enum: `REMOTE`, `LOCAL`)_
- `phone` — string
- `name` — string
- `company` — string _(minLen=3; maxLen=30)_
- `email` — string
- `userId` — string
- `userExtension` — string
- `userDepartment` — string
- `groupId` — string
- `groupName` — string
- `userAgent` — string
- `userDevice` — string _(enum: `COLLABORATION_WEB`, `COLLABORATION_IOS`, `COLLABORATION_ANDROID`, `XBEES_WEB`, `XBEES_IOS`, `XBEES_ANDROID`, `WILDIX_PHONE`, `WILDIX_DEVICE`, `VOICEBOT`, `UNKNOWN`, `COLLABORATION7_WEB`, `COLLABORATION7_IOS`, … (+5))_
- `role` — string **(required)** _(enum: `CLIENT`, `AGENT`)_
- `license` — string
- `sipCallId` — string — A unique identifier for the SIP call session used to control the call e.g., answer, hold, transfer, hang up.
- `publicAddress` — string — Represents a network endpoint consisting of a public IP address and a port number. Example: '123.45.67.89:59317'
- `privateAddress` — string — Represents a network endpoint consisting of a private IP address and a port number. Example: '172.16.1.2:54003'
- `location` — string — The location specifies a geographic point using latitude and longitude coordinates. Example 'lat=29.3008&lon=1.7002'

**`CallParticipantRole`**

- string _(enum: `CLIENT`, `AGENT`)_

**`CallParticipantType`**

- string _(enum: `REMOTE`, `LOCAL`)_

**`CallRecord`**

- `flowIndex` — number **(required)**
- `startTime` — number **(required)**
- `endTime` — number **(required)**
- `connectTime` — number — Duration when the called party's phone rang (Ring Time in UI)
- `talkTime` — number — Duration of conversation from the moment the call is answered until it ends, excluding hold time
- `waitTime` — number — Duration spent on IVR, dialplan applications, playback, etc. before the call is answered
- `queueTime` — number — Duration of call waiting in queue
- `holdTime` — number — Duration the call was on hold after being answered
- `duration` — number **(required)** — Total duration = connectTime + waitTime + queueTime + talkTime + holdTime
- `caller` — CallParticipant
  - `type` — string **(required)** _(enum: `REMOTE`, `LOCAL`)_
  - `phone` — string
  - `name` — string
  - `company` — string _(minLen=3; maxLen=30)_
  - `email` — string
  - `userId` — string
  - `userExtension` — string
  - `userDepartment` — string
  - `groupId` — string
  - `groupName` — string
  - `userAgent` — string
  - `userDevice` — string _(enum: `COLLABORATION_WEB`, `COLLABORATION_IOS`, `COLLABORATION_ANDROID`, `XBEES_WEB`, `XBEES_IOS`, `XBEES_ANDROID`, `WILDIX_PHONE`, `WILDIX_DEVICE`, `VOICEBOT`, `UNKNOWN`, `COLLABORATION7_WEB`, `COLLABORATION7_IOS`, … (+5))_
  - `role` — string **(required)** _(enum: `CLIENT`, `AGENT`)_
  - `license` — string
  - `sipCallId` — string — A unique identifier for the SIP call session used to control the call e.g., answer, hold, transfer, hang up.
  - `publicAddress` — string — Represents a network endpoint consisting of a public IP address and a port number. Example: '123.45.67.89:59317'
  - `privateAddress` — string — Represents a network endpoint consisting of a private IP address and a port number. Example: '172.16.1.2:54003'
  - `location` — string — The location specifies a geographic point using latitude and longitude coordinates. Example 'lat=29.3008&lon=1.7002'
- `callee` — CallParticipant
  - `type` — string **(required)** _(enum: `REMOTE`, `LOCAL`)_
  - `phone` — string
  - `name` — string
  - `company` — string _(minLen=3; maxLen=30)_
  - `email` — string
  - `userId` — string
  - `userExtension` — string
  - `userDepartment` — string
  - `groupId` — string
  - `groupName` — string
  - `userAgent` — string
  - `userDevice` — string _(enum: `COLLABORATION_WEB`, `COLLABORATION_IOS`, `COLLABORATION_ANDROID`, `XBEES_WEB`, `XBEES_IOS`, `XBEES_ANDROID`, `WILDIX_PHONE`, `WILDIX_DEVICE`, `VOICEBOT`, `UNKNOWN`, `COLLABORATION7_WEB`, `COLLABORATION7_IOS`, … (+5))_
  - `role` — string **(required)** _(enum: `CLIENT`, `AGENT`)_
  - `license` — string
  - `sipCallId` — string — A unique identifier for the SIP call session used to control the call e.g., answer, hold, transfer, hang up.
  - `publicAddress` — string — Represents a network endpoint consisting of a public IP address and a port number. Example: '123.45.67.89:59317'
  - `privateAddress` — string — Represents a network endpoint consisting of a private IP address and a port number. Example: '172.16.1.2:54003'
  - `location` — string — The location specifies a geographic point using latitude and longitude coordinates. Example 'lat=29.3008&lon=1.7002'
- `service` — string
- `serviceNumber` — string
- `destination` — string
- `direction` — string _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`, `UNDEFINED`)_
- `trunkName` — string
- `trunkDirection` — string
- `queueName` — string
- `queueId` — string
- `queuePosition` — number — Position of the call in the queue (1-based). Updated from consume events and emitted on live progress and record flows.
- `tags` — array
  - _array of_ `string`
- `flags` — array
  - _array of_ `string`
- `callerMos` — string
- `calleeMos` — string
- `xhoppersConfId` — string
- `recordings` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
  - _array of_ `string`
- `recordingsData` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
  - _array of_ `CallFlowRecording`
    - `fileName` — string **(required)**
    - `start` — number **(required)**
    - `end` — number **(required)**
    - `owner` — string **(required)** _(enum: `callee`, `caller`, `system`)_
    - `url` — string **(required)**
    - `pauses` — array **(required)**
      - _array of_ `CallRecordPause`
        - _(nesting depth limit — see `CallRecordPause` in the Schemas appendix)_
- `mergeWith` — string
- `splitReason` — string
- `splitTransferType` — string
- `consultationOf` — string — The call that this call is a consultation for, as a PBX LinkedID without the company prefix. Present on the flow that rings the target of an attended transfer; absent on other flows and other calls.
- `remotePhone` — string
- `remotePhoneCountryCode` — number
- `remotePhoneCountryCodeStr` — string
- `remotePhoneLocation` — string
- `callStatus` — string _(enum: `COMPLETED`, `MISSED`)_
- `transcriptionStatus` — string _(enum: `AVAILABLE`, `POST_TRANSCRIPTION`, `UNAVAILABLE`)_
- `transcriptionLanguage` — string
- `transcriptionSeconds` — number
- `annotationsStatus` — string _(enum: `AVAILABLE`, `UNAVAILABLE`)_
- `annotationsByKey` — AnnotationsMap — The newest annotation per `AnnotationKey`: the current value of everything the conversation tracks, without reading the history. Keyed annotations only — a one-off annotation appears solely in `annotations`.
  - _map of_ `Annotation`
    - `id` — string **(required)** — Identity of this emission. Annotations are applied once per id: re-sending one already recorded on the conversation is ignored.
    - `time` — number **(required)**
    - `key` — string — Identity of the value, when the annotation is one reading of something that changes over the conversation. See AnnotationKey. _(pattern=^[a-z0-9][a-z0-9_.-]*$; maxLen=100)_
    - `payload` — union **(required)**
      - _oneOf_ — exactly one of:
        - **`tag`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`text`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`variables`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`result`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`metric`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
    - `source` — AnnotationSource **(required)** — Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape.
      - `type` — string **(required)** _(enum: `chatbot`, `voicebot`, `user`, `system`, `copilot`)_
      - `id` — string — Stable identifier of the producer (e.g. tool id, user id, copilot session id).
      - `name` — string — Human-readable name of the producer (e.g. tool name, user display name).
- `attachment` — string — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
- `attachmentType` — string _(enum: `VOICEMAIL`, `FAX`)_
- `attachmentDestinations` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
  - _array of_ `CallFlowAttachmentDestination`
    - `phone` — string
    - `name` — string
    - `email` — string
    - `userId` — string
    - `userExtension` — string
    - `userDepartment` — string
    - `groupId` — string
    - `groupName` — string
- `attachments` — array
  - _array of_ `CallFlowAttachment`
    - _oneOf_ — exactly one of:
      - **`recording`**
        - `recording` — CallFlowRecording **(required)**
          - _(nesting depth limit — see `CallFlowRecording` in the Schemas appendix)_
      - **`fax`**
        - `fax` — CallFlowFax **(required)**
          - _(nesting depth limit — see `CallFlowFax` in the Schemas appendix)_
      - **`voicemail`**
        - `voicemail` — CallFlowVoicemail **(required)**
          - _(nesting depth limit — see `CallFlowVoicemail` in the Schemas appendix)_
- `notifications` — CallFlowNotifications
  - `destinations` — array
    - _array of_ `CallFlowAttachmentDestination`
      - `phone` — string
      - `name` — string
      - `email` — string
      - `userId` — string
      - `userExtension` — string
      - `userDepartment` — string
      - `groupId` — string
      - `groupName` — string
  - `type` — array
    - _array of_ `string`
- `id` — string **(required)**
- `pbx` — string **(required)**
- `time` — number **(required)**
- `company` — string **(required)** _(minLen=3; maxLen=30)_
- `licenses` — array **(required)**
  - _array of_ `License`
- `type` — object **(required)**
- `callStatusForCallee` — string _(enum: `ANSWERED`, `ANSWERED_LATER`, `MISSED`, `MISSED_LATER`, `VOICEMAIL_DUPLICATE`, `PENDING`)_

**`CallRecordOwner`**

- string _(enum: `callee`, `caller`, `system`)_

**`CallRecordPause`**

- `start` — number
- `end` — number
- `reason` — string _(enum: `pause`, `hold`)_

**`CallRecordPauseReason`**

- string _(enum: `pause`, `hold`)_

**`CallStatus`**

_The status of a whole call: COMPLETED when a flow was answered, else CORRUPTED when a flow has timings that could not be stored, else MISSED._

- string _(enum: `COMPLETED`, `MISSED`, `CORRUPTED`)_

**`CallStatusCounts`**

- `calls` — number **(required)** — Every call. A call stored without a status counts here, and in none of the three others.
- `completed` — number **(required)**
- `missed` — number **(required)**
- `corrupted` — number **(required)**

**`CallStatusForCallee`**

- string _(enum: `ANSWERED`, `ANSWERED_LATER`, `MISSED`, `MISSED_LATER`, `VOICEMAIL_DUPLICATE`, `PENDING`)_

**`CallTranscriptionChunk`**

- `id` — string **(required)**
- `time` — number **(required)**
- `speaker` — string **(required)** _(enum: `callee`, `caller`)_
- `text` — string **(required)**
- `language` — string
- `isFinal` — boolean **(required)**
- `start` — number **(required)**
- `end` — number **(required)**
- `confidence` — number — Transcription confidence score (accuracy level) in range from 0.0 to 1.0. Value -1.0 indicates confidence is unavailable. _(format=double; min=-1; max=1)_
- `sentiment` — string — Sentiment label for a transcription chunk. Shared between calls and conferences. _(enum: `POSITIVE`, `NEGATIVE`, `MIXED`, `NEUTRAL`)_

**`CallTranscriptionInteractionParticipantRecord`**

- `speaker` — string **(required)** _(enum: `callee`, `caller`)_
- `wordsPerMinute` — number — Average words per minute spoken by the participant during the call.
- `talkRatio` — number — Percentage of the call duration during which the participant was speaking.
- `interruptions` — array — List of interruptions where this participant was interrupted during the conversation.
  - _array of_ `CallTranscriptionInterruption`
    - `time` — number **(required)** — Time in milliseconds from the start of the call (e.g., flowStartTime) when the interruption occurred.
    - `chunks` — array **(required)** — IDs of the chunks involved in the interruption — including the interrupting speaker and the chunk that was interrupted.
      - _array of_ `string`

**`CallTranscriptionInteractionRecord`**

- `talkRatio` — number — Percentage of the call duration during which the agent was speaking.
- `wordsPerMinute` — number — Average words per minute spoken by the agent during their speaking time.
- `interruptions` — number — Number of times the agent interrupted another participant during the conversation.
- `patience` — number — Average time in seconds the agent waited after another participant finished speaking before responding. _(format=float)_
- `longestMonologue` — number — Duration in seconds of the agent's longest uninterrupted monologue.
- `longestCustomerStory` — number — Duration in seconds of another participant’s longest uninterrupted story or response.
- `participants` — array — Detailed statistics for each call participant.
  - _array of_ `CallTranscriptionInteractionParticipantRecord`
    - `speaker` — string **(required)** _(enum: `callee`, `caller`)_
    - `wordsPerMinute` — number — Average words per minute spoken by the participant during the call.
    - `talkRatio` — number — Percentage of the call duration during which the participant was speaking.
    - `interruptions` — array — List of interruptions where this participant was interrupted during the conversation.
      - _array of_ `CallTranscriptionInterruption`
        - _(nesting depth limit — see `CallTranscriptionInterruption` in the Schemas appendix)_

**`CallTranscriptionInterruption`**

- `time` — number **(required)** — Time in milliseconds from the start of the call (e.g., flowStartTime) when the interruption occurred.
- `chunks` — array **(required)** — IDs of the chunks involved in the interruption — including the interrupting speaker and the chunk that was interrupted.
  - _array of_ `string`

**`CallTranscriptionNotFoundExceptionResponseContent`**

- `message` — string

**`CallTranscriptionRecord`**

- `id` — string **(required)**
- `pbx` — string **(required)**
- `time` — number **(required)**
- `company` — string **(required)** _(minLen=3; maxLen=30)_
- `licenses` — array **(required)**
  - _array of_ `License`
- `type` — object **(required)**
- `flowIndex` — number **(required)**
- `flowStartTime` — number **(required)**
- `callStartTime` — number **(required)**
- `chunks` — array **(required)**
  - _array of_ `CallTranscriptionChunk`
    - `id` — string **(required)**
    - `time` — number **(required)**
    - `speaker` — string **(required)** _(enum: `callee`, `caller`)_
    - `text` — string **(required)**
    - `language` — string
    - `isFinal` — boolean **(required)**
    - `start` — number **(required)**
    - `end` — number **(required)**
    - `confidence` — number — Transcription confidence score (accuracy level) in range from 0.0 to 1.0. Value -1.0 indicates confidence is unavailable. _(format=double; min=-1; max=1)_
    - `sentiment` — string — Sentiment label for a transcription chunk. Shared between calls and conferences. _(enum: `POSITIVE`, `NEGATIVE`, `MIXED`, `NEUTRAL`)_

**`CallTranscriptionSpeaker`**

- string _(enum: `callee`, `caller`)_

**`CallsBucket`**

- `key` — string **(required)** — The department name, extension or direction; for a period, its local start as YYYY-MM-DD.
- `label` — string — The user name of an extension bucket.
- `counts` — CallStatusCounts **(required)**
  - `calls` — number **(required)** — Every call. A call stored without a status counts here, and in none of the three others.
  - `completed` — number **(required)**
  - `missed` — number **(required)**
  - `corrupted` — number **(required)**

**`CallsFilter`**

_Which calls are counted. A call is in the window when its first flow starts in it. The department and extension of a call are the ones of its last flow. An omitted list means no restriction; an empty list is refused._

- `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day; toTime may end the last day early. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400. A period always starts at 00:00 of its first day, in the report's time zone; a start time within the first day is not supported. To report on part of a single day, use a one-day period with toTime.
  - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
  - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
  - `toTime` — string — Time of day the last day (to) ends at, exclusive, HH:MM in timeZone; the days before it stay whole. In the service-conversation reports a conversation of the last day counts only when it entered the service's queue before this time, the moment the window's dates are judged on; in the ListServiceUsers operations the period ends at this time (ServiceUsersFilter.date). Lets a window that includes today be compared with the same span of an earlier one: Monday 00:00 to Thursday 10:15 of this week against the same of the previous week. Omitted or 24:00: the last day is whole. 00:00 is rejected with 400 (send the day before as to), and so is a one-day window whose hourRange starts at or after toTime, which could hold no conversation. In the service-conversation reports, SLOW PATH for the last day only: the earlier days are still answered from the daily rows. _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
  - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
- `pbx` — string — Serial of the PBX. Absent: every PBX of the company. _(minLen=1)_
- `directions` — array — Direction of the call: the direction of its first flow. _(minItems=1; maxItems=3)_
  - _array of_ `ConversationDirection`
- `callStatuses` — array _(minItems=1; maxItems=3)_
  - _array of_ `CallStatus`
- `departments` — array — Departments, by name: the department of the user that the last flow rang (an inbound or internal flow) or that made it (an outbound flow). "" selects the calls of the "" bucket of groupBy department. _(minItems=1; maxItems=100)_
  - _array of_ `string`
- `extensions` — array — Users, by extension: the user of the last flow, the same as for departments. "" selects the calls of the "" bucket of groupBy extension. _(minItems=1; maxItems=100)_
  - _array of_ `string`

**`CallsGroupBy`**

_The dimension of the buckets._

- _oneOf_ — exactly one of:
  - **`department`**
    - `department` — Unit **(required)**
  - **`extension`**
    - `extension` — Unit **(required)**
  - **`direction`**
    - `direction` — Unit **(required)**
  - **`period`**
    - `period` — string **(required)** _(enum: `day`, `week`, `month`)_

**`CallsPeriod`**

- string _(enum: `day`, `week`, `month`)_

**`Channel`**

- `subject` — string
- `description` — string
- `picture` — string — Picture URL
- `pictureColor` — string — Picture dominant color represented by a hex value.
- `access` — string _(enum: `private`, `company`, `public`)_
- `company` — string
- `context` — ChannelContext
  - `source` — string _(enum: `kite`)_
  - `target` — string
  - `events` — array
    - _array of_ `ChannelContextEvent`
      - `id` — string
      - `owner` — string
      - `start` — string
      - `end` — string
      - `summary` — string
      - `attendees` — array
        - _(nesting depth limit — see `ChannelContextEventAttendee` in the Schemas appendix)_
  - `ptt` — ChannelContextPushToTalk
    - `broadcastId` — string — A unique identifier of x-hoppers broadcast conference. If present x-hoppers application will use broadcast and push-to-talk functionality for the channel.
- `kite` — boolean
- `kiteTarget` — string
- `kiteVariant` — string
- `kiteAssign` — string
- `kiteServiceName` — string
- `kiteDefaultSubject` — string
- `service` — string
- `serviceTitle` — string
- `serviceRecipient` — string
- `assignee` — User
  - `id` — string **(required)** _(minLen=12; maxLen=12)_
  - `name` — string
  - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
  - `phone` — string
  - `picture` — string
  - `locale` — string
  - `timeZone` — string
  - `company` — string
  - `bot` — boolean
  - `pbxDomain` — string
  - `pbxPort` — string
  - `pbxExtension` — string
  - `pbxSerial` — string
  - `pbxUserId` — string
  - `pbxGroupId` — string
  - `createdAt` — string
  - `updatedAt` — string
- `telephony` — boolean
- `sms` — boolean
- `mms` — boolean
- `whatsapp` — boolean
- `whatsappStatus` — string _(enum: `24h_channel_closed`)_
- `messagingChannel` — string — A customer messaging channel that reaches x-bees through classound and is not SMS or WhatsApp. One discriminator instead of a boolean per channel, so a new channel adds a member here and not a set of channel fields. An Instagram conversation, like a Messenger one, is not a telephony channel, and its customer id is the Instagram Scoped ID. An RCS conversation is not a telephony channel, and its customer id is the person's phone number. _(enum: `messenger`, `instagram`, `rcs`)_
- `messagingStatus` — string — Set when classound refused a reply because the person's messaging window is closed (a 409 on the send). Unset by the next inbound message, which is the only thing that reopens the window. _(enum: `window_closed`)_
- `messagingSenderId` — string
- `messagingReplyUntil` — number
- `broadcast` — boolean
- `external` — boolean
- `autoRecord` — boolean
- `autoTranscribe` — boolean — Indicates if a conference in the channel starts transcription automatically. When absent, clients follow autoRecord, which used to start both recording and transcription.
- `transcriptionLanguage` — string
- `wizyGuestViewOnly` — boolean
- `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
- `channelType` — string **(required)** _(enum: `direct`, `group`)_
- `memberCount` — number **(required)**
- `createdAt` — string **(required)**
- `createdBy` — string **(required)**
- `updatedAt` — string

**`ChannelAccess`**

- string _(enum: `private`, `company`, `public`)_

**`ChannelContext`**

- `source` — string _(enum: `kite`)_
- `target` — string
- `events` — array
  - _array of_ `ChannelContextEvent`
    - `id` — string
    - `owner` — string
    - `start` — string
    - `end` — string
    - `summary` — string
    - `attendees` — array
      - _array of_ `ChannelContextEventAttendee`
        - _(nesting depth limit — see `ChannelContextEventAttendee` in the Schemas appendix)_
- `ptt` — ChannelContextPushToTalk
  - `broadcastId` — string — A unique identifier of x-hoppers broadcast conference. If present x-hoppers application will use broadcast and push-to-talk functionality for the channel.

**`ChannelContextEvent`**

- `id` — string
- `owner` — string
- `start` — string
- `end` — string
- `summary` — string
- `attendees` — array
  - _array of_ `ChannelContextEventAttendee`
    - `email` — string **(required)**
    - `name` — string
    - `status` — string **(required)** _(enum: `accepted`, `tentative`, `declined`, `none`)_

**`ChannelContextEventAttendee`**

- `email` — string **(required)**
- `name` — string
- `status` — string **(required)** _(enum: `accepted`, `tentative`, `declined`, `none`)_

**`ChannelContextEventAttendeeStatus`**

- string _(enum: `accepted`, `tentative`, `declined`, `none`)_

**`ChannelContextPushToTalk`**

- `broadcastId` — string — A unique identifier of x-hoppers broadcast conference. If present x-hoppers application will use broadcast and push-to-talk functionality for the channel.

**`ChannelContextSource`**

- string _(enum: `kite`)_

**`ChannelMessagingStatus`**

_Set when classound refused a reply because the person's messaging window is closed (a 409 on the send). Unset by the next inbound message, which is the only thing that reopens the window._

- string _(enum: `window_closed`)_

**`ChannelType`**

- string _(enum: `direct`, `group`)_

**`ChannelWhatsAppStatus`**

- string _(enum: `24h_channel_closed`)_

**`ChatAnnotationsNotFoundExceptionResponseContent`**

- `message` — string

**`ChatAnnotationsRecord`**

- `id` — string — A unique identifier of the chat session (a WDA chat-session id, not an x-bees Stream channel id). For chats started by a message it is a UUID derived from the channel and the session start time; for a session started by CHAT.NEW it is the source event id, `<type>:<channelId>`.
- `chatId` — string — A unique identifier that distinguishes each chat session within a channel. Equal to `id` for sessions started by a message.
- `time` — number **(required)**
- `company` — string **(required)** _(minLen=3; maxLen=30)_
- `type` — object **(required)**
- `annotations` — array **(required)** — Every annotation recorded on the conversation, oldest first — the history of what was observed, superseded readings of a keyed value included. _(maxItems=250)_
  - _array of_ `Annotation`
    - `id` — string **(required)** — Identity of this emission. Annotations are applied once per id: re-sending one already recorded on the conversation is ignored.
    - `time` — number **(required)**
    - `key` — string — Identity of the value, when the annotation is one reading of something that changes over the conversation. See AnnotationKey. _(pattern=^[a-z0-9][a-z0-9_.-]*$; maxLen=100)_
    - `payload` — union **(required)**
      - _oneOf_ — exactly one of:
        - **`tag`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`text`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`variables`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`result`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`metric`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
    - `source` — AnnotationSource **(required)** — Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape.
      - `type` — string **(required)** _(enum: `chatbot`, `voicebot`, `user`, `system`, `copilot`)_
      - `id` — string — Stable identifier of the producer (e.g. tool id, user id, copilot session id).
      - `name` — string — Human-readable name of the producer (e.g. tool name, user display name).

**`ChatDirection`**

- string _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`)_

**`ChatNotFoundExceptionResponseContent`**

- `message` — string

**`ChatParticipant`**

- `id` — string **(required)**
- `info` — ChatParticipantInfo **(required)**
  - `id` — string **(required)** _(minLen=12; maxLen=12)_
  - `name` — string
  - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
  - `phone` — string
  - `picture` — string
  - `locale` — string
  - `timeZone` — string
  - `company` — string
  - `bot` — boolean
  - `pbxDomain` — string
  - `pbxPort` — string
  - `pbxExtension` — string
  - `pbxSerial` — string
  - `pbxUserId` — string
  - `pbxGroupId` — string
  - `createdAt` — string
  - `updatedAt` — string
  - `type` — string **(required)** _(enum: `REMOTE`, `LOCAL`)_
  - `role` — string **(required)** _(enum: `CLIENT`, `AGENT`)_

**`ChatParticipantInfo`**

- `id` — string **(required)** _(minLen=12; maxLen=12)_
- `name` — string
- `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
- `phone` — string
- `picture` — string
- `locale` — string
- `timeZone` — string
- `company` — string
- `bot` — boolean
- `pbxDomain` — string
- `pbxPort` — string
- `pbxExtension` — string
- `pbxSerial` — string
- `pbxUserId` — string
- `pbxGroupId` — string
- `createdAt` — string
- `updatedAt` — string
- `type` — string **(required)** _(enum: `REMOTE`, `LOCAL`)_
- `role` — string **(required)** _(enum: `CLIENT`, `AGENT`)_

**`ChatParticipantRole`**

- string _(enum: `CLIENT`, `AGENT`)_

**`ChatParticipantType`**

- string _(enum: `REMOTE`, `LOCAL`)_

**`ChatRecord`**

- `id` — string — A unique identifier of the chat session (a WDA chat-session id, not an x-bees Stream channel id). For chats started by a message it is a UUID derived from the channel and the session start time; for a session started by CHAT.NEW it is the source event id, `<type>:<channelId>`.
- `chatId` — string — A unique identifier that distinguishes each chat session within a channel. Equal to `id` for sessions started by a message.
- `time` — number **(required)**
- `company` — string **(required)** _(minLen=3; maxLen=30)_
- `pbx` — string
- `startTime` — number **(required)**
- `endTime` — number **(required)**
- `waitTime` — number
- `duration` — number **(required)**
- `direction` — string **(required)** _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`)_
- `subject` — string
- `service` — string
- `serviceTitle` — string
- `tags` — array
  - _array of_ `ChatTag`
- `channel` — Channel **(required)**
  - `subject` — string
  - `description` — string
  - `picture` — string — Picture URL
  - `pictureColor` — string — Picture dominant color represented by a hex value.
  - `access` — string _(enum: `private`, `company`, `public`)_
  - `company` — string
  - `context` — ChannelContext
    - `source` — string _(enum: `kite`)_
    - `target` — string
    - `events` — array
      - _array of_ `ChannelContextEvent`
        - _(nesting depth limit — see `ChannelContextEvent` in the Schemas appendix)_
    - `ptt` — ChannelContextPushToTalk
      - `broadcastId` — string — A unique identifier of x-hoppers broadcast conference. If present x-hoppers application will use broadcast and push-to-talk functionality for the channel.
  - `kite` — boolean
  - `kiteTarget` — string
  - `kiteVariant` — string
  - `kiteAssign` — string
  - `kiteServiceName` — string
  - `kiteDefaultSubject` — string
  - `service` — string
  - `serviceTitle` — string
  - `serviceRecipient` — string
  - `assignee` — User
    - `id` — string **(required)** _(minLen=12; maxLen=12)_
    - `name` — string
    - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
    - `phone` — string
    - `picture` — string
    - `locale` — string
    - `timeZone` — string
    - `company` — string
    - `bot` — boolean
    - `pbxDomain` — string
    - `pbxPort` — string
    - `pbxExtension` — string
    - `pbxSerial` — string
    - `pbxUserId` — string
    - `pbxGroupId` — string
    - `createdAt` — string
    - `updatedAt` — string
  - `telephony` — boolean
  - `sms` — boolean
  - `mms` — boolean
  - `whatsapp` — boolean
  - `whatsappStatus` — string _(enum: `24h_channel_closed`)_
  - `messagingChannel` — string — A customer messaging channel that reaches x-bees through classound and is not SMS or WhatsApp. One discriminator instead of a boolean per channel, so a new channel adds a member here and not a set of channel fields. An Instagram conversation, like a Messenger one, is not a telephony channel, and its customer id is the Instagram Scoped ID. An RCS conversation is not a telephony channel, and its customer id is the person's phone number. _(enum: `messenger`, `instagram`, `rcs`)_
  - `messagingStatus` — string — Set when classound refused a reply because the person's messaging window is closed (a 409 on the send). Unset by the next inbound message, which is the only thing that reopens the window. _(enum: `window_closed`)_
  - `messagingSenderId` — string
  - `messagingReplyUntil` — number
  - `broadcast` — boolean
  - `external` — boolean
  - `autoRecord` — boolean
  - `autoTranscribe` — boolean — Indicates if a conference in the channel starts transcription automatically. When absent, clients follow autoRecord, which used to start both recording and transcription.
  - `transcriptionLanguage` — string
  - `wizyGuestViewOnly` — boolean
  - `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
  - `channelType` — string **(required)** _(enum: `direct`, `group`)_
  - `memberCount` — number **(required)**
  - `createdAt` — string **(required)**
  - `createdBy` — string **(required)**
  - `updatedAt` — string
- `status` — string _(enum: `WAITFIRSTREPLY`, `WAITREPLYFROMGUEST`, `WAITREPLYFROMAGENT`, `COMPLETED`, `MISSED`)_
- `participants` — array **(required)**
  - _array of_ `ChatParticipant`
    - `id` — string **(required)**
    - `info` — ChatParticipantInfo **(required)**
      - `id` — string **(required)** _(minLen=12; maxLen=12)_
      - `name` — string
      - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
      - `phone` — string
      - `picture` — string
      - `locale` — string
      - `timeZone` — string
      - `company` — string
      - `bot` — boolean
      - `pbxDomain` — string
      - `pbxPort` — string
      - `pbxExtension` — string
      - `pbxSerial` — string
      - `pbxUserId` — string
      - `pbxGroupId` — string
      - `createdAt` — string
      - `updatedAt` — string
      - `type` — string **(required)** _(enum: `REMOTE`, `LOCAL`)_
      - `role` — string **(required)** _(enum: `CLIENT`, `AGENT`)_
- `annotationsStatus` — string _(enum: `AVAILABLE`, `UNAVAILABLE`)_
- `annotationsByKey` — AnnotationsMap — The newest annotation per `AnnotationKey`: the current value of everything the conversation tracks, without reading the history. Keyed annotations only — a one-off annotation appears solely in `annotations`.
  - _map of_ `Annotation`
    - `id` — string **(required)** — Identity of this emission. Annotations are applied once per id: re-sending one already recorded on the conversation is ignored.
    - `time` — number **(required)**
    - `key` — string — Identity of the value, when the annotation is one reading of something that changes over the conversation. See AnnotationKey. _(pattern=^[a-z0-9][a-z0-9_.-]*$; maxLen=100)_
    - `payload` — union **(required)**
      - _oneOf_ — exactly one of:
        - **`tag`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`text`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`variables`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`result`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`metric`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
    - `source` — AnnotationSource **(required)** — Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape.
      - `type` — string **(required)** _(enum: `chatbot`, `voicebot`, `user`, `system`, `copilot`)_
      - `id` — string — Stable identifier of the producer (e.g. tool id, user id, copilot session id).
      - `name` — string — Human-readable name of the producer (e.g. tool name, user display name).
- `type` — object **(required)**

**`ChatStatus`**

- string _(enum: `WAITFIRSTREPLY`, `WAITREPLYFROMGUEST`, `WAITREPLYFROMAGENT`, `COMPLETED`, `MISSED`)_

**`ChatTag`**

- string _(enum: `sms`, `telephony`, `whatsapp`)_

**`ChatTranscriptionNotFoundExceptionResponseContent`**

- `message` — string

**`ChatTranscriptionRecord`**

- `id` — string — A unique identifier of the chat session (a WDA chat-session id, not an x-bees Stream channel id). For chats started by a message it is a UUID derived from the channel and the session start time; for a session started by CHAT.NEW it is the source event id, `<type>:<channelId>`.
- `chatId` — string — A unique identifier that distinguishes each chat session within a channel. Equal to `id` for sessions started by a message.
- `time` — number **(required)**
- `company` — string **(required)** _(minLen=3; maxLen=30)_
- `type` — object **(required)**
- `messages` — array **(required)**
  - _array of_ `Message`
    - `text` — string _(minLen=1; maxLen=5000)_
    - `elements` — array
      - _array of_ `Element`
        - _(nesting depth limit — see `Element` in the Schemas appendix)_
    - `attachments` — array
      - _array of_ `MessageAttachment`
        - _(nesting depth limit — see `MessageAttachment` in the Schemas appendix)_
    - `quote` — MessageQuote
      - `messageId` — string **(required)** _(minLen=32; maxLen=32)_
      - `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
      - `user` — User **(required)**
        - _(nesting depth limit — see `User` in the Schemas appendix)_
      - `text` — string _(minLen=1; maxLen=5000)_
      - `attachments` — array
        - _(nesting depth limit — see `MessageAttachment` in the Schemas appendix)_
      - `forward` — MessageForward
        - _(nesting depth limit — see `MessageForward` in the Schemas appendix)_
      - `mentions` — array
        - _(nesting depth limit — see `User` in the Schemas appendix)_
      - `giphy` — MessageGiphy
        - _(nesting depth limit — see `MessageGiphy` in the Schemas appendix)_
      - `createdAt` — string **(required)**
      - `updatedAt` — string
    - `forward` — MessageForward
      - `forwardCompany` — string
      - `forwardDate` — string **(required)**
      - `forwardEmail` — string
      - `forwardName` — string
      - `messageId` — string **(required)** _(minLen=32; maxLen=32)_
      - `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
    - `whatsapp` — boolean
    - `whatsappStatus` — string _(enum: `trying`, `sent`, `delivered`, `error`)_
    - `messagingChannel` — string — A customer messaging channel that reaches x-bees through classound and is not SMS or WhatsApp. One discriminator instead of a boolean per channel, so a new channel adds a member here and not a set of channel fields. An Instagram conversation, like a Messenger one, is not a telephony channel, and its customer id is the Instagram Scoped ID. An RCS conversation is not a telephony channel, and its customer id is the person's phone number. _(enum: `messenger`, `instagram`, `rcs`)_
    - `messagingStatus` — string — The delivery state of a message an x-bees user sent over a customer messaging channel (see MessagingChannel), the same four states as WhatsApp. TRYING, SENT and ERROR are written by kite around the send; DELIVERED and a late ERROR arrive through the channel's status stream event (MESSENGER.STATUS, INSTAGRAM.STATUS, RCS.STATUS). A READ report is recorded as DELIVERED, as the WhatsApp producer does one hop earlier. _(enum: `trying`, `sent`, `error`, `delivered`)_
    - `sms` — boolean
    - `smsStatus` — string _(enum: `sent`, `delivered`, `trying`, `error`)_
    - `markdown` — boolean
    - `type` — string **(required)** _(enum: `regular`, `system`, `deleted`)_
    - `giphy` — MessageGiphy
      - `id` — string **(required)** _(minLen=1)_
      - `size` — string **(required)** _(pattern=^\d+$)_
      - `url` — string **(required)** _(minLen=1)_
      - `height` — string **(required)** _(pattern=^\d+$)_
      - `width` — string **(required)** _(pattern=^\d+$)_
    - `silent` — boolean
    - `event` — string
    - `messageId` — string **(required)** _(minLen=32; maxLen=32)_
    - `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
    - `user` — User **(required)**
      - `id` — string **(required)** _(minLen=12; maxLen=12)_
      - `name` — string
      - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
      - `phone` — string
      - `picture` — string
      - `locale` — string
      - `timeZone` — string
      - `company` — string
      - `bot` — boolean
      - `pbxDomain` — string
      - `pbxPort` — string
      - `pbxExtension` — string
      - `pbxSerial` — string
      - `pbxUserId` — string
      - `pbxGroupId` — string
      - `createdAt` — string
      - `updatedAt` — string
    - `edit` — boolean
    - `mentions` — array
      - _array of_ `User`
        - _(nesting depth limit — see `User` in the Schemas appendix)_
    - `latestReactions` — array
      - _array of_ `Reaction`
        - _(nesting depth limit — see `Reaction` in the Schemas appendix)_
    - `reactionCounts` — ReactionCounts
      - _map of_ `number`
    - `createdAt` — string **(required)**
    - `updatedAt` — string

**`ChatVerbosity`**

_How much of a chat turn x-bees shows while the agent works. SMS and WhatsApp always send one final text._

- string _(enum: `none`, `simple`, `full`)_

**`ConferenceAnalyticsRecordParticipant`**

- `jid` — string **(required)**
- `info` — ConferenceParticipant **(required)**
  - `type` — string **(required)** _(enum: `EXTERNAL`, `EXTERNAL_DIAL_IN`, `PBX`, `PBX_SIP`, `XBS`)_
  - `role` — string _(enum: `CLIENT`, `AGENT`)_
  - `jid` — string — A unique identifier to avoid duplicates if user re-connect from different devices.
  - `name` — string
  - `email` — string
  - `phone` — string
  - `department` — string
  - `company` — string _(minLen=3; maxLen=30)_
  - `pbxSerial` — string
  - `pbxExtension` — string
  - `pbxGroupId` — string
  - `xbsId` — string
  - `license` — string _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
- `totalDuration` — number **(required)**
- `totalSpeakDuration` — number **(required)**
- `joinTime` — number **(required)**

**`ConferenceAnnotationsNotFoundExceptionResponseContent`**

- `message` — string

**`ConferenceAnnotationsRecord`**

- `id` — string **(required)**
- `time` — number **(required)**
- `company` — string **(required)** _(minLen=3; maxLen=30)_
- `type` — object **(required)**
- `annotations` — array **(required)** — Every annotation recorded on the conversation, oldest first — the history of what was observed, superseded readings of a keyed value included. _(maxItems=250)_
  - _array of_ `Annotation`
    - `id` — string **(required)** — Identity of this emission. Annotations are applied once per id: re-sending one already recorded on the conversation is ignored.
    - `time` — number **(required)**
    - `key` — string — Identity of the value, when the annotation is one reading of something that changes over the conversation. See AnnotationKey. _(pattern=^[a-z0-9][a-z0-9_.-]*$; maxLen=100)_
    - `payload` — union **(required)**
      - _oneOf_ — exactly one of:
        - **`tag`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`text`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`variables`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`result`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`metric`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
    - `source` — AnnotationSource **(required)** — Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape.
      - `type` — string **(required)** _(enum: `chatbot`, `voicebot`, `user`, `system`, `copilot`)_
      - `id` — string — Stable identifier of the producer (e.g. tool id, user id, copilot session id).
      - `name` — string — Human-readable name of the producer (e.g. tool name, user display name).

**`ConferenceDirection`**

- string _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`)_

**`ConferenceNotFoundExceptionResponseContent`**

- `message` — string

**`ConferenceParticipant`**

- `type` — string **(required)** _(enum: `EXTERNAL`, `EXTERNAL_DIAL_IN`, `PBX`, `PBX_SIP`, `XBS`)_
- `role` — string _(enum: `CLIENT`, `AGENT`)_
- `jid` — string — A unique identifier to avoid duplicates if user re-connect from different devices.
- `name` — string
- `email` — string
- `phone` — string
- `department` — string
- `company` — string _(minLen=3; maxLen=30)_
- `pbxSerial` — string
- `pbxExtension` — string
- `pbxGroupId` — string
- `xbsId` — string
- `license` — string _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_

**`ConferenceParticipantRole`**

- string _(enum: `CLIENT`, `AGENT`)_

**`ConferenceParticipantType`**

- string _(enum: `EXTERNAL`, `EXTERNAL_DIAL_IN`, `PBX`, `PBX_SIP`, `XBS`)_

**`ConferenceRecord`**

- `id` — string **(required)**
- `time` — number **(required)**
- `company` — string **(required)** _(minLen=3; maxLen=30)_
- `pbx` — string
- `startTime` — number **(required)**
- `endTime` — number **(required)**
- `duration` — number **(required)**
- `waitTime` — number
- `subject` — string
- `direction` — string **(required)** _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`)_
- `service` — string
- `status` — string _(enum: `COMPLETED`, `MISSED`)_
- `participants` — array **(required)**
  - _array of_ `ConferenceAnalyticsRecordParticipant`
    - `jid` — string **(required)**
    - `info` — ConferenceParticipant **(required)**
      - `type` — string **(required)** _(enum: `EXTERNAL`, `EXTERNAL_DIAL_IN`, `PBX`, `PBX_SIP`, `XBS`)_
      - `role` — string _(enum: `CLIENT`, `AGENT`)_
      - `jid` — string — A unique identifier to avoid duplicates if user re-connect from different devices.
      - `name` — string
      - `email` — string
      - `phone` — string
      - `department` — string
      - `company` — string _(minLen=3; maxLen=30)_
      - `pbxSerial` — string
      - `pbxExtension` — string
      - `pbxGroupId` — string
      - `xbsId` — string
      - `license` — string _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
    - `totalDuration` — number **(required)**
    - `totalSpeakDuration` — number **(required)**
    - `joinTime` — number **(required)**
- `recordings` — array
  - _array of_ `ConferenceRecording`
    - `url` — string **(required)**
    - `start` — number **(required)**
    - `end` — number **(required)**
- `transcriptionStatus` — string **(required)** _(enum: `AVAILABLE`, `POST_TRANSCRIPTION`, `UNAVAILABLE`)_
- `transcriptionLanguage` — string
- `transcriptionSeconds` — number
- `annotationsStatus` — string _(enum: `AVAILABLE`, `UNAVAILABLE`)_
- `annotationsByKey` — AnnotationsMap — The newest annotation per `AnnotationKey`: the current value of everything the conversation tracks, without reading the history. Keyed annotations only — a one-off annotation appears solely in `annotations`.
  - _map of_ `Annotation`
    - `id` — string **(required)** — Identity of this emission. Annotations are applied once per id: re-sending one already recorded on the conversation is ignored.
    - `time` — number **(required)**
    - `key` — string — Identity of the value, when the annotation is one reading of something that changes over the conversation. See AnnotationKey. _(pattern=^[a-z0-9][a-z0-9_.-]*$; maxLen=100)_
    - `payload` — union **(required)**
      - _oneOf_ — exactly one of:
        - **`tag`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`text`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`variables`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`result`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`metric`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
    - `source` — AnnotationSource **(required)** — Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape.
      - `type` — string **(required)** _(enum: `chatbot`, `voicebot`, `user`, `system`, `copilot`)_
      - `id` — string — Stable identifier of the producer (e.g. tool id, user id, copilot session id).
      - `name` — string — Human-readable name of the producer (e.g. tool name, user display name).
- `type` — object **(required)**

**`ConferenceRecording`**

- `url` — string **(required)**
- `start` — number **(required)**
- `end` — number **(required)**

**`ConferenceTranscription`**

- `start` — number **(required)**
- `end` — number **(required)**
- `chunks` — array **(required)**
  - _array of_ `ConferenceTranscriptionChunk`
    - `id` — string **(required)**
    - `time` — number **(required)**
    - `jid` — string **(required)**
    - `text` — string **(required)**
    - `language` — string
    - `isFinal` — boolean **(required)**
    - `start` — number **(required)**
    - `end` — number **(required)**
    - `sentiment` — string — Sentiment label for a transcription chunk. Shared between calls and conferences. _(enum: `POSITIVE`, `NEGATIVE`, `MIXED`, `NEUTRAL`)_

**`ConferenceTranscriptionChunk`**

- `id` — string **(required)**
- `time` — number **(required)**
- `jid` — string **(required)**
- `text` — string **(required)**
- `language` — string
- `isFinal` — boolean **(required)**
- `start` — number **(required)**
- `end` — number **(required)**
- `sentiment` — string — Sentiment label for a transcription chunk. Shared between calls and conferences. _(enum: `POSITIVE`, `NEGATIVE`, `MIXED`, `NEUTRAL`)_

**`ConferenceTranscriptionInteractionParticipantRecord`**

- `jid` — string **(required)** — Unique identifier (JID) of the participant.
- `wordsPerMinute` — number — Average words per minute spoken by the participant during the call.
- `talkRatio` — number — Percentage of the call duration during which the participant was speaking.
- `interruptions` — array — List of interruptions where this participant interrupted or was interrupted during the conversation.
  - _array of_ `ConferenceTranscriptionInterruption`
    - `time` — number **(required)** — Time in milliseconds from the start of the call (e.g., flowStartTime) when the interruption occurred.
    - `chunks` — array **(required)** — IDs of the conversation chunks involved in the interruption, including both the interrupting and interrupted speakers.
      - _array of_ `string`

**`ConferenceTranscriptionInteractionRecord`**

- `talkRatio` — number — Percentage of the call duration during which the agent was speaking.
- `wordsPerMinute` — number — Average words per minute spoken by the agent during their speaking time.
- `interruptions` — number — Number of times the agent interrupted another participant during the conversation.
- `patience` — number — Average time in seconds the agent waited after another participant finished speaking before responding. _(format=float)_
- `longestMonologue` — number — Duration in seconds of the agent's longest uninterrupted monologue.
- `longestCustomerStory` — number — Duration in seconds of another participant’s longest uninterrupted story or response.
- `participants` — array — Detailed statistics for each participant in the call.
  - _array of_ `ConferenceTranscriptionInteractionParticipantRecord`
    - `jid` — string **(required)** — Unique identifier (JID) of the participant.
    - `wordsPerMinute` — number — Average words per minute spoken by the participant during the call.
    - `talkRatio` — number — Percentage of the call duration during which the participant was speaking.
    - `interruptions` — array — List of interruptions where this participant interrupted or was interrupted during the conversation.
      - _array of_ `ConferenceTranscriptionInterruption`
        - _(nesting depth limit — see `ConferenceTranscriptionInterruption` in the Schemas appendix)_

**`ConferenceTranscriptionInterruption`**

- `time` — number **(required)** — Time in milliseconds from the start of the call (e.g., flowStartTime) when the interruption occurred.
- `chunks` — array **(required)** — IDs of the conversation chunks involved in the interruption, including both the interrupting and interrupted speakers.
  - _array of_ `string`

**`ConferenceTranscriptionNotFoundExceptionResponseContent`**

- `message` — string

**`ConferenceTranscriptionRecord`**

- `id` — string **(required)**
- `time` — number **(required)**
- `company` — string **(required)** _(minLen=3; maxLen=30)_
- `type` — object **(required)**
- `transcriptions` — array **(required)**
  - _array of_ `ConferenceTranscription`
    - `start` — number **(required)**
    - `end` — number **(required)**
    - `chunks` — array **(required)**
      - _array of_ `ConferenceTranscriptionChunk`
        - _(nesting depth limit — see `ConferenceTranscriptionChunk` in the Schemas appendix)_

**`ConferenceTranscriptionStatus`**

- string _(enum: `AVAILABLE`, `POST_TRANSCRIPTION`, `UNAVAILABLE`)_

**`Conversation`**

- _oneOf_ — exactly one of:
  - **`call`**
    - `call` — CallRecord **(required)**
      - `flowIndex` — number **(required)**
      - `startTime` — number **(required)**
      - `endTime` — number **(required)**
      - `connectTime` — number — Duration when the called party's phone rang (Ring Time in UI)
      - `talkTime` — number — Duration of conversation from the moment the call is answered until it ends, excluding hold time
      - `waitTime` — number — Duration spent on IVR, dialplan applications, playback, etc. before the call is answered
      - `queueTime` — number — Duration of call waiting in queue
      - `holdTime` — number — Duration the call was on hold after being answered
      - `duration` — number **(required)** — Total duration = connectTime + waitTime + queueTime + talkTime + holdTime
      - `caller` — CallParticipant
        - `type` — string **(required)** _(enum: `REMOTE`, `LOCAL`)_
        - `phone` — string
        - `name` — string
        - `company` — string _(minLen=3; maxLen=30)_
        - `email` — string
        - `userId` — string
        - `userExtension` — string
        - `userDepartment` — string
        - `groupId` — string
        - `groupName` — string
        - `userAgent` — string
        - `userDevice` — string _(enum: `COLLABORATION_WEB`, `COLLABORATION_IOS`, `COLLABORATION_ANDROID`, `XBEES_WEB`, `XBEES_IOS`, `XBEES_ANDROID`, `WILDIX_PHONE`, `WILDIX_DEVICE`, `VOICEBOT`, `UNKNOWN`, `COLLABORATION7_WEB`, `COLLABORATION7_IOS`, … (+5))_
        - `role` — string **(required)** _(enum: `CLIENT`, `AGENT`)_
        - `license` — string
        - `sipCallId` — string — A unique identifier for the SIP call session used to control the call e.g., answer, hold, transfer, hang up.
        - `publicAddress` — string — Represents a network endpoint consisting of a public IP address and a port number. Example: '123.45.67.89:59317'
        - `privateAddress` — string — Represents a network endpoint consisting of a private IP address and a port number. Example: '172.16.1.2:54003'
        - `location` — string — The location specifies a geographic point using latitude and longitude coordinates. Example 'lat=29.3008&lon=1.7002'
      - `callee` — CallParticipant
        - `type` — string **(required)** _(enum: `REMOTE`, `LOCAL`)_
        - `phone` — string
        - `name` — string
        - `company` — string _(minLen=3; maxLen=30)_
        - `email` — string
        - `userId` — string
        - `userExtension` — string
        - `userDepartment` — string
        - `groupId` — string
        - `groupName` — string
        - `userAgent` — string
        - `userDevice` — string _(enum: `COLLABORATION_WEB`, `COLLABORATION_IOS`, `COLLABORATION_ANDROID`, `XBEES_WEB`, `XBEES_IOS`, `XBEES_ANDROID`, `WILDIX_PHONE`, `WILDIX_DEVICE`, `VOICEBOT`, `UNKNOWN`, `COLLABORATION7_WEB`, `COLLABORATION7_IOS`, … (+5))_
        - `role` — string **(required)** _(enum: `CLIENT`, `AGENT`)_
        - `license` — string
        - `sipCallId` — string — A unique identifier for the SIP call session used to control the call e.g., answer, hold, transfer, hang up.
        - `publicAddress` — string — Represents a network endpoint consisting of a public IP address and a port number. Example: '123.45.67.89:59317'
        - `privateAddress` — string — Represents a network endpoint consisting of a private IP address and a port number. Example: '172.16.1.2:54003'
        - `location` — string — The location specifies a geographic point using latitude and longitude coordinates. Example 'lat=29.3008&lon=1.7002'
      - `service` — string
      - `serviceNumber` — string
      - `destination` — string
      - `direction` — string _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`, `UNDEFINED`)_
      - `trunkName` — string
      - `trunkDirection` — string
      - `queueName` — string
      - `queueId` — string
      - `queuePosition` — number — Position of the call in the queue (1-based). Updated from consume events and emitted on live progress and record flows.
      - `tags` — array
        - _array of_ `string`
      - `flags` — array
        - _array of_ `string`
      - `callerMos` — string
      - `calleeMos` — string
      - `xhoppersConfId` — string
      - `recordings` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
        - _array of_ `string`
      - `recordingsData` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
        - _array of_ `CallFlowRecording`
          - _(nesting depth limit — see `CallFlowRecording` in the Schemas appendix)_
      - `mergeWith` — string
      - `splitReason` — string
      - `splitTransferType` — string
      - `consultationOf` — string — The call that this call is a consultation for, as a PBX LinkedID without the company prefix. Present on the flow that rings the target of an attended transfer; absent on other flows and other calls.
      - `remotePhone` — string
      - `remotePhoneCountryCode` — number
      - `remotePhoneCountryCodeStr` — string
      - `remotePhoneLocation` — string
      - `callStatus` — string _(enum: `COMPLETED`, `MISSED`)_
      - `transcriptionStatus` — string _(enum: `AVAILABLE`, `POST_TRANSCRIPTION`, `UNAVAILABLE`)_
      - `transcriptionLanguage` — string
      - `transcriptionSeconds` — number
      - `annotationsStatus` — string _(enum: `AVAILABLE`, `UNAVAILABLE`)_
      - `annotationsByKey` — AnnotationsMap — The newest annotation per `AnnotationKey`: the current value of everything the conversation tracks, without reading the history. Keyed annotations only — a one-off annotation appears solely in `annotations`.
        - _map of_ `Annotation`
          - _(nesting depth limit — see `Annotation` in the Schemas appendix)_
      - `attachment` — string — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
      - `attachmentType` — string _(enum: `VOICEMAIL`, `FAX`)_
      - `attachmentDestinations` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
        - _array of_ `CallFlowAttachmentDestination`
          - _(nesting depth limit — see `CallFlowAttachmentDestination` in the Schemas appendix)_
      - `attachments` — array
        - _array of_ `CallFlowAttachment`
          - _(nesting depth limit — see `CallFlowAttachment` in the Schemas appendix)_
      - `notifications` — CallFlowNotifications
        - `destinations` — array
          - _(nesting depth limit — see `CallFlowAttachmentDestination` in the Schemas appendix)_
        - `type` — array
          - _array of_ `string`
      - `id` — string **(required)**
      - `pbx` — string **(required)**
      - `time` — number **(required)**
      - `company` — string **(required)** _(minLen=3; maxLen=30)_
      - `licenses` — array **(required)**
        - _array of_ `License`
      - `type` — object **(required)**
      - `callStatusForCallee` — string _(enum: `ANSWERED`, `ANSWERED_LATER`, `MISSED`, `MISSED_LATER`, `VOICEMAIL_DUPLICATE`, `PENDING`)_
  - **`conference`**
    - `conference` — ConferenceRecord **(required)**
      - `id` — string **(required)**
      - `time` — number **(required)**
      - `company` — string **(required)** _(minLen=3; maxLen=30)_
      - `pbx` — string
      - `startTime` — number **(required)**
      - `endTime` — number **(required)**
      - `duration` — number **(required)**
      - `waitTime` — number
      - `subject` — string
      - `direction` — string **(required)** _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`)_
      - `service` — string
      - `status` — string _(enum: `COMPLETED`, `MISSED`)_
      - `participants` — array **(required)**
        - _array of_ `ConferenceAnalyticsRecordParticipant`
          - _(nesting depth limit — see `ConferenceAnalyticsRecordParticipant` in the Schemas appendix)_
      - `recordings` — array
        - _array of_ `ConferenceRecording`
          - _(nesting depth limit — see `ConferenceRecording` in the Schemas appendix)_
      - `transcriptionStatus` — string **(required)** _(enum: `AVAILABLE`, `POST_TRANSCRIPTION`, `UNAVAILABLE`)_
      - `transcriptionLanguage` — string
      - `transcriptionSeconds` — number
      - `annotationsStatus` — string _(enum: `AVAILABLE`, `UNAVAILABLE`)_
      - `annotationsByKey` — AnnotationsMap — The newest annotation per `AnnotationKey`: the current value of everything the conversation tracks, without reading the history. Keyed annotations only — a one-off annotation appears solely in `annotations`.
        - _map of_ `Annotation`
          - _(nesting depth limit — see `Annotation` in the Schemas appendix)_
      - `type` — object **(required)**

**`ConversationDirection`**

- string _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`)_

**`ConversationFlag`**

- string _(enum: `FAX`, `VOICEMAIL`)_

**`ConversationStatus`**

- string _(enum: `COMPLETED`, `MISSED`)_

**`ConversationUserDirection`**

- string _(enum: `INCOMING`, `OUTGOING`)_

**`Element`**

- _oneOf_ — exactly one of:
  - **`template`**
    - `template` — MessageTemplateConfig **(required)**
      - `whatsapp` — TemplateWithParameters
        - `name` — string **(required)**
        - `parameters` — array
          - _(nesting depth limit — see `TemplateParameter` in the Schemas appendix)_
  - **`actions`**
    - `actions` — array **(required)**
      - _array of_ `ActionElement`
        - _oneOf_ — exactly one of:
          - **`button`**
            - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
  - **`wilma`**
    - `wilma` — WilmaChatElement **(required)** — On every agent reply of a Wilma chat on the stream transport: the session and turn that produced it, how the turn went and what it shared. `verbosity` is the agent's setting when the session started; clients decide from it what to show. The turn's events are `startIndex`..`endIndex` of the session log: read them with GetSessionEvents(sessionId, startIndex).
      - `sessionId` — string **(required)** _(minLen=1; maxLen=64)_
      - `verbosity` — string **(required)** — How much of a chat turn x-bees shows while the agent works. SMS and WhatsApp always send one final text. _(enum: `none`, `simple`, `full`)_
      - `turn` — number **(required)** — The turn of the session that produced this message. A steer that joins a running turn shares it. _(min=1)_
      - `startIndex` — number **(required)** — Index of the turn's first event (`turnStarted`) in the session log. _(min=0)_
      - `endIndex` — number — Index of the turn's last event (completed, failed or stopped). Absent when the message was written before the turn ended. _(min=0)_
      - `summary` — WilmaChatTurnSummary **(required)** — How the turn went. The calls themselves (input, output) are not stored here: they are the turn's events in the session log.
        - `outcome` — string **(required)** — How the turn ended. _(enum: `done`, `stopped`, `failed`)_
        - `durationMs` — number — From the turn's start to its end. Absent when the turn had not ended.
        - `toolCount` — number **(required)** — Steps the turn took, counted as the Wilma assistant counts its work steps: each tool call and each sandbox step (`SandboxStartedEvent`, `SandboxFailedEvent`).
        - `failedCount` — number **(required)** — Steps that failed: calls that failed, including those the stop or failure cut off, and sandbox steps that failed.
      - `artifacts` — array
        - _array of_ `WilmaChatArtifact`
          - _(nesting depth limit — see `WilmaChatArtifact` in the Schemas appendix)_

**`ForbiddenExceptionResponseContent`**

- `message` — string **(required)**

**`GetBroadcastDayResponseContent`**

- `broadcast` — BroadcastRecord **(required)**
  - `id` — string **(required)** — The day of the broadcast: a session id made by wda-flink, the same for every event of the day.
  - `broadcastId` — string **(required)** — The broadcast itself, as the channel of a chat: every day of one broadcast carries the same id.
  - `time` — number **(required)**
  - `company` — string **(required)** _(minLen=3; maxLen=30)_
  - `subject` — string **(required)** — The broadcast's name in the PBX broadcast list.
  - `date` — string **(required)** — The store's date of the day, `yyyy-MM-dd`, in `timeZone`.
  - `timeZone` — string **(required)** — IANA time zone the day was cut by: the zone of the PBX when the day opened. It describes this day and does not change within it.
  - `transcriptionLanguage` — string
  - `pbx` — string
  - `startTime` — number **(required)** — The start of the day's first line; on a day without speech (`hasSpeech` false), the first join counted in the day.
  - `endTime` — number **(required)** — The end of the day's last phrase or announcement. On a day without speech (`hasSpeech` false), the last LEAVE, or the day's close when someone was still in the broadcast then.
  - `duration` — number **(required)**
  - `participants` — array **(required)** — Everyone who was in the broadcast during the day, with the time in it and the time speaking. A member's time in the day is counted up to the day's end.
    - _array of_ `ConferenceAnalyticsRecordParticipant`
      - `jid` — string **(required)**
      - `info` — ConferenceParticipant **(required)**
        - _(nesting depth limit — see `ConferenceParticipant` in the Schemas appendix)_
      - `totalDuration` — number **(required)**
      - `totalSpeakDuration` — number **(required)**
      - `joinTime` — number **(required)**
  - `hasSpeech` — boolean — False when nobody on the team spoke during the day, so its lines, if any, are announcements; absent on days stored before it existed, which all had speech.
  - `type` — object **(required)**

**`GetBroadcastDayTranscriptionResponseContent`**

- `transcription` — BroadcastTranscriptionRecord **(required)**
  - `id` — string **(required)** — The day of the broadcast: a session id made by wda-flink, the same for every event of the day.
  - `broadcastId` — string **(required)** — The broadcast itself, as the channel of a chat: every day of one broadcast carries the same id.
  - `time` — number **(required)**
  - `company` — string **(required)** _(minLen=3; maxLen=30)_
  - `type` — object **(required)**
  - `transcriptions` — array **(required)** — The words of the day, in the shape of a conference transcription.
    - _array of_ `ConferenceTranscription`
      - `start` — number **(required)**
      - `end` — number **(required)**
      - `chunks` — array **(required)**
        - _(nesting depth limit — see `ConferenceTranscriptionChunk` in the Schemas appendix)_

**`GetBroadcastDayTranscriptionTextResponseContent`**

- `filename` — string **(required)**
- `text` — string **(required)**
- `chunks` — array **(required)**
  - _array of_ `TranscriptionTextChunk`
    - `id` — string **(required)**
    - `name` — string **(required)**
    - `text` — string **(required)**
    - `time` — string **(required)**
    - `offset` — number **(required)**

**`GetCallAnnotationsResponseContent`**

- `annotations` — CallAnnotationsRecord **(required)**
  - `id` — string **(required)**
  - `pbx` — string **(required)**
  - `time` — number **(required)**
  - `company` — string **(required)** _(minLen=3; maxLen=30)_
  - `licenses` — array **(required)**
    - _array of_ `License`
  - `type` — object **(required)**
  - `flowIndex` — number **(required)**
  - `flowStartTime` — number **(required)**
  - `callStartTime` — number **(required)**
  - `annotations` — array **(required)** — Every annotation recorded on the conversation, oldest first — the history of what was observed, superseded readings of a keyed value included. _(maxItems=250)_
    - _array of_ `Annotation`
      - `id` — string **(required)** — Identity of this emission. Annotations are applied once per id: re-sending one already recorded on the conversation is ignored.
      - `time` — number **(required)**
      - `key` — string — Identity of the value, when the annotation is one reading of something that changes over the conversation. See AnnotationKey. _(pattern=^[a-z0-9][a-z0-9_.-]*$; maxLen=100)_
      - `payload` — union **(required)**
        - _(nesting depth limit — see `AnnotationPayload` in the Schemas appendix)_
      - `source` — AnnotationSource **(required)** — Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape.
        - _(nesting depth limit — see `AnnotationSource` in the Schemas appendix)_

**`GetCallResponseContent`**

- `call` — CallRecord **(required)**
  - `flowIndex` — number **(required)**
  - `startTime` — number **(required)**
  - `endTime` — number **(required)**
  - `connectTime` — number — Duration when the called party's phone rang (Ring Time in UI)
  - `talkTime` — number — Duration of conversation from the moment the call is answered until it ends, excluding hold time
  - `waitTime` — number — Duration spent on IVR, dialplan applications, playback, etc. before the call is answered
  - `queueTime` — number — Duration of call waiting in queue
  - `holdTime` — number — Duration the call was on hold after being answered
  - `duration` — number **(required)** — Total duration = connectTime + waitTime + queueTime + talkTime + holdTime
  - `caller` — CallParticipant
    - `type` — string **(required)** _(enum: `REMOTE`, `LOCAL`)_
    - `phone` — string
    - `name` — string
    - `company` — string _(minLen=3; maxLen=30)_
    - `email` — string
    - `userId` — string
    - `userExtension` — string
    - `userDepartment` — string
    - `groupId` — string
    - `groupName` — string
    - `userAgent` — string
    - `userDevice` — string _(enum: `COLLABORATION_WEB`, `COLLABORATION_IOS`, `COLLABORATION_ANDROID`, `XBEES_WEB`, `XBEES_IOS`, `XBEES_ANDROID`, `WILDIX_PHONE`, `WILDIX_DEVICE`, `VOICEBOT`, `UNKNOWN`, `COLLABORATION7_WEB`, `COLLABORATION7_IOS`, … (+5))_
    - `role` — string **(required)** _(enum: `CLIENT`, `AGENT`)_
    - `license` — string
    - `sipCallId` — string — A unique identifier for the SIP call session used to control the call e.g., answer, hold, transfer, hang up.
    - `publicAddress` — string — Represents a network endpoint consisting of a public IP address and a port number. Example: '123.45.67.89:59317'
    - `privateAddress` — string — Represents a network endpoint consisting of a private IP address and a port number. Example: '172.16.1.2:54003'
    - `location` — string — The location specifies a geographic point using latitude and longitude coordinates. Example 'lat=29.3008&lon=1.7002'
  - `callee` — CallParticipant
    - `type` — string **(required)** _(enum: `REMOTE`, `LOCAL`)_
    - `phone` — string
    - `name` — string
    - `company` — string _(minLen=3; maxLen=30)_
    - `email` — string
    - `userId` — string
    - `userExtension` — string
    - `userDepartment` — string
    - `groupId` — string
    - `groupName` — string
    - `userAgent` — string
    - `userDevice` — string _(enum: `COLLABORATION_WEB`, `COLLABORATION_IOS`, `COLLABORATION_ANDROID`, `XBEES_WEB`, `XBEES_IOS`, `XBEES_ANDROID`, `WILDIX_PHONE`, `WILDIX_DEVICE`, `VOICEBOT`, `UNKNOWN`, `COLLABORATION7_WEB`, `COLLABORATION7_IOS`, … (+5))_
    - `role` — string **(required)** _(enum: `CLIENT`, `AGENT`)_
    - `license` — string
    - `sipCallId` — string — A unique identifier for the SIP call session used to control the call e.g., answer, hold, transfer, hang up.
    - `publicAddress` — string — Represents a network endpoint consisting of a public IP address and a port number. Example: '123.45.67.89:59317'
    - `privateAddress` — string — Represents a network endpoint consisting of a private IP address and a port number. Example: '172.16.1.2:54003'
    - `location` — string — The location specifies a geographic point using latitude and longitude coordinates. Example 'lat=29.3008&lon=1.7002'
  - `service` — string
  - `serviceNumber` — string
  - `destination` — string
  - `direction` — string _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`, `UNDEFINED`)_
  - `trunkName` — string
  - `trunkDirection` — string
  - `queueName` — string
  - `queueId` — string
  - `queuePosition` — number — Position of the call in the queue (1-based). Updated from consume events and emitted on live progress and record flows.
  - `tags` — array
    - _array of_ `string`
  - `flags` — array
    - _array of_ `string`
  - `callerMos` — string
  - `calleeMos` — string
  - `xhoppersConfId` — string
  - `recordings` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
    - _array of_ `string`
  - `recordingsData` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
    - _array of_ `CallFlowRecording`
      - `fileName` — string **(required)**
      - `start` — number **(required)**
      - `end` — number **(required)**
      - `owner` — string **(required)** _(enum: `callee`, `caller`, `system`)_
      - `url` — string **(required)**
      - `pauses` — array **(required)**
        - _(nesting depth limit — see `CallRecordPause` in the Schemas appendix)_
  - `mergeWith` — string
  - `splitReason` — string
  - `splitTransferType` — string
  - `consultationOf` — string — The call that this call is a consultation for, as a PBX LinkedID without the company prefix. Present on the flow that rings the target of an attended transfer; absent on other flows and other calls.
  - `remotePhone` — string
  - `remotePhoneCountryCode` — number
  - `remotePhoneCountryCodeStr` — string
  - `remotePhoneLocation` — string
  - `callStatus` — string _(enum: `COMPLETED`, `MISSED`)_
  - `transcriptionStatus` — string _(enum: `AVAILABLE`, `POST_TRANSCRIPTION`, `UNAVAILABLE`)_
  - `transcriptionLanguage` — string
  - `transcriptionSeconds` — number
  - `annotationsStatus` — string _(enum: `AVAILABLE`, `UNAVAILABLE`)_
  - `annotationsByKey` — AnnotationsMap — The newest annotation per `AnnotationKey`: the current value of everything the conversation tracks, without reading the history. Keyed annotations only — a one-off annotation appears solely in `annotations`.
    - _map of_ `Annotation`
      - `id` — string **(required)** — Identity of this emission. Annotations are applied once per id: re-sending one already recorded on the conversation is ignored.
      - `time` — number **(required)**
      - `key` — string — Identity of the value, when the annotation is one reading of something that changes over the conversation. See AnnotationKey. _(pattern=^[a-z0-9][a-z0-9_.-]*$; maxLen=100)_
      - `payload` — union **(required)**
        - _(nesting depth limit — see `AnnotationPayload` in the Schemas appendix)_
      - `source` — AnnotationSource **(required)** — Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape.
        - _(nesting depth limit — see `AnnotationSource` in the Schemas appendix)_
  - `attachment` — string — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
  - `attachmentType` — string _(enum: `VOICEMAIL`, `FAX`)_
  - `attachmentDestinations` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
    - _array of_ `CallFlowAttachmentDestination`
      - `phone` — string
      - `name` — string
      - `email` — string
      - `userId` — string
      - `userExtension` — string
      - `userDepartment` — string
      - `groupId` — string
      - `groupName` — string
  - `attachments` — array
    - _array of_ `CallFlowAttachment`
      - _oneOf_ — exactly one of:
        - **`recording`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`fax`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`voicemail`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
  - `notifications` — CallFlowNotifications
    - `destinations` — array
      - _array of_ `CallFlowAttachmentDestination`
        - _(nesting depth limit — see `CallFlowAttachmentDestination` in the Schemas appendix)_
    - `type` — array
      - _array of_ `string`
  - `id` — string **(required)**
  - `pbx` — string **(required)**
  - `time` — number **(required)**
  - `company` — string **(required)** _(minLen=3; maxLen=30)_
  - `licenses` — array **(required)**
    - _array of_ `License`
  - `type` — object **(required)**
  - `callStatusForCallee` — string _(enum: `ANSWERED`, `ANSWERED_LATER`, `MISSED`, `MISSED_LATER`, `VOICEMAIL_DUPLICATE`, `PENDING`)_

**`GetCallTranscriptionResponseContent`**

- `transcription` — CallTranscriptionRecord **(required)**
  - `id` — string **(required)**
  - `pbx` — string **(required)**
  - `time` — number **(required)**
  - `company` — string **(required)** _(minLen=3; maxLen=30)_
  - `licenses` — array **(required)**
    - _array of_ `License`
  - `type` — object **(required)**
  - `flowIndex` — number **(required)**
  - `flowStartTime` — number **(required)**
  - `callStartTime` — number **(required)**
  - `chunks` — array **(required)**
    - _array of_ `CallTranscriptionChunk`
      - `id` — string **(required)**
      - `time` — number **(required)**
      - `speaker` — string **(required)** _(enum: `callee`, `caller`)_
      - `text` — string **(required)**
      - `language` — string
      - `isFinal` — boolean **(required)**
      - `start` — number **(required)**
      - `end` — number **(required)**
      - `confidence` — number — Transcription confidence score (accuracy level) in range from 0.0 to 1.0. Value -1.0 indicates confidence is unavailable. _(format=double; min=-1; max=1)_
      - `sentiment` — string — Sentiment label for a transcription chunk. Shared between calls and conferences. _(enum: `POSITIVE`, `NEGATIVE`, `MIXED`, `NEUTRAL`)_
- `interaction` — CallTranscriptionInteractionRecord
  - `talkRatio` — number — Percentage of the call duration during which the agent was speaking.
  - `wordsPerMinute` — number — Average words per minute spoken by the agent during their speaking time.
  - `interruptions` — number — Number of times the agent interrupted another participant during the conversation.
  - `patience` — number — Average time in seconds the agent waited after another participant finished speaking before responding. _(format=float)_
  - `longestMonologue` — number — Duration in seconds of the agent's longest uninterrupted monologue.
  - `longestCustomerStory` — number — Duration in seconds of another participant’s longest uninterrupted story or response.
  - `participants` — array — Detailed statistics for each call participant.
    - _array of_ `CallTranscriptionInteractionParticipantRecord`
      - `speaker` — string **(required)** _(enum: `callee`, `caller`)_
      - `wordsPerMinute` — number — Average words per minute spoken by the participant during the call.
      - `talkRatio` — number — Percentage of the call duration during which the participant was speaking.
      - `interruptions` — array — List of interruptions where this participant was interrupted during the conversation.
        - _(nesting depth limit — see `CallTranscriptionInterruption` in the Schemas appendix)_

**`GetCallTranscriptionTextResponseContent`**

- `filename` — string **(required)**
- `text` — string **(required)**
- `chunks` — array **(required)**
  - _array of_ `TranscriptionTextChunk`
    - `id` — string **(required)**
    - `name` — string **(required)**
    - `text` — string **(required)**
    - `time` — string **(required)**
    - `offset` — number **(required)**

**`GetChatAnnotationsResponseContent`**

- `annotations` — ChatAnnotationsRecord **(required)**
  - `id` — string — A unique identifier of the chat session (a WDA chat-session id, not an x-bees Stream channel id). For chats started by a message it is a UUID derived from the channel and the session start time; for a session started by CHAT.NEW it is the source event id, `<type>:<channelId>`.
  - `chatId` — string — A unique identifier that distinguishes each chat session within a channel. Equal to `id` for sessions started by a message.
  - `time` — number **(required)**
  - `company` — string **(required)** _(minLen=3; maxLen=30)_
  - `type` — object **(required)**
  - `annotations` — array **(required)** — Every annotation recorded on the conversation, oldest first — the history of what was observed, superseded readings of a keyed value included. _(maxItems=250)_
    - _array of_ `Annotation`
      - `id` — string **(required)** — Identity of this emission. Annotations are applied once per id: re-sending one already recorded on the conversation is ignored.
      - `time` — number **(required)**
      - `key` — string — Identity of the value, when the annotation is one reading of something that changes over the conversation. See AnnotationKey. _(pattern=^[a-z0-9][a-z0-9_.-]*$; maxLen=100)_
      - `payload` — union **(required)**
        - _(nesting depth limit — see `AnnotationPayload` in the Schemas appendix)_
      - `source` — AnnotationSource **(required)** — Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape.
        - _(nesting depth limit — see `AnnotationSource` in the Schemas appendix)_

**`GetChatResponseContent`**

- `chat` — ChatRecord **(required)**
  - `id` — string — A unique identifier of the chat session (a WDA chat-session id, not an x-bees Stream channel id). For chats started by a message it is a UUID derived from the channel and the session start time; for a session started by CHAT.NEW it is the source event id, `<type>:<channelId>`.
  - `chatId` — string — A unique identifier that distinguishes each chat session within a channel. Equal to `id` for sessions started by a message.
  - `time` — number **(required)**
  - `company` — string **(required)** _(minLen=3; maxLen=30)_
  - `pbx` — string
  - `startTime` — number **(required)**
  - `endTime` — number **(required)**
  - `waitTime` — number
  - `duration` — number **(required)**
  - `direction` — string **(required)** _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`)_
  - `subject` — string
  - `service` — string
  - `serviceTitle` — string
  - `tags` — array
    - _array of_ `ChatTag`
  - `channel` — Channel **(required)**
    - `subject` — string
    - `description` — string
    - `picture` — string — Picture URL
    - `pictureColor` — string — Picture dominant color represented by a hex value.
    - `access` — string _(enum: `private`, `company`, `public`)_
    - `company` — string
    - `context` — ChannelContext
      - `source` — string _(enum: `kite`)_
      - `target` — string
      - `events` — array
        - _(nesting depth limit — see `ChannelContextEvent` in the Schemas appendix)_
      - `ptt` — ChannelContextPushToTalk
        - _(nesting depth limit — see `ChannelContextPushToTalk` in the Schemas appendix)_
    - `kite` — boolean
    - `kiteTarget` — string
    - `kiteVariant` — string
    - `kiteAssign` — string
    - `kiteServiceName` — string
    - `kiteDefaultSubject` — string
    - `service` — string
    - `serviceTitle` — string
    - `serviceRecipient` — string
    - `assignee` — User
      - `id` — string **(required)** _(minLen=12; maxLen=12)_
      - `name` — string
      - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
      - `phone` — string
      - `picture` — string
      - `locale` — string
      - `timeZone` — string
      - `company` — string
      - `bot` — boolean
      - `pbxDomain` — string
      - `pbxPort` — string
      - `pbxExtension` — string
      - `pbxSerial` — string
      - `pbxUserId` — string
      - `pbxGroupId` — string
      - `createdAt` — string
      - `updatedAt` — string
    - `telephony` — boolean
    - `sms` — boolean
    - `mms` — boolean
    - `whatsapp` — boolean
    - `whatsappStatus` — string _(enum: `24h_channel_closed`)_
    - `messagingChannel` — string — A customer messaging channel that reaches x-bees through classound and is not SMS or WhatsApp. One discriminator instead of a boolean per channel, so a new channel adds a member here and not a set of channel fields. An Instagram conversation, like a Messenger one, is not a telephony channel, and its customer id is the Instagram Scoped ID. An RCS conversation is not a telephony channel, and its customer id is the person's phone number. _(enum: `messenger`, `instagram`, `rcs`)_
    - `messagingStatus` — string — Set when classound refused a reply because the person's messaging window is closed (a 409 on the send). Unset by the next inbound message, which is the only thing that reopens the window. _(enum: `window_closed`)_
    - `messagingSenderId` — string
    - `messagingReplyUntil` — number
    - `broadcast` — boolean
    - `external` — boolean
    - `autoRecord` — boolean
    - `autoTranscribe` — boolean — Indicates if a conference in the channel starts transcription automatically. When absent, clients follow autoRecord, which used to start both recording and transcription.
    - `transcriptionLanguage` — string
    - `wizyGuestViewOnly` — boolean
    - `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
    - `channelType` — string **(required)** _(enum: `direct`, `group`)_
    - `memberCount` — number **(required)**
    - `createdAt` — string **(required)**
    - `createdBy` — string **(required)**
    - `updatedAt` — string
  - `status` — string _(enum: `WAITFIRSTREPLY`, `WAITREPLYFROMGUEST`, `WAITREPLYFROMAGENT`, `COMPLETED`, `MISSED`)_
  - `participants` — array **(required)**
    - _array of_ `ChatParticipant`
      - `id` — string **(required)**
      - `info` — ChatParticipantInfo **(required)**
        - _(nesting depth limit — see `ChatParticipantInfo` in the Schemas appendix)_
  - `annotationsStatus` — string _(enum: `AVAILABLE`, `UNAVAILABLE`)_
  - `annotationsByKey` — AnnotationsMap — The newest annotation per `AnnotationKey`: the current value of everything the conversation tracks, without reading the history. Keyed annotations only — a one-off annotation appears solely in `annotations`.
    - _map of_ `Annotation`
      - `id` — string **(required)** — Identity of this emission. Annotations are applied once per id: re-sending one already recorded on the conversation is ignored.
      - `time` — number **(required)**
      - `key` — string — Identity of the value, when the annotation is one reading of something that changes over the conversation. See AnnotationKey. _(pattern=^[a-z0-9][a-z0-9_.-]*$; maxLen=100)_
      - `payload` — union **(required)**
        - _(nesting depth limit — see `AnnotationPayload` in the Schemas appendix)_
      - `source` — AnnotationSource **(required)** — Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape.
        - _(nesting depth limit — see `AnnotationSource` in the Schemas appendix)_
  - `type` — object **(required)**

**`GetChatTranscriptionResponseContent`**

- `transcription` — ChatTranscriptionRecord **(required)**
  - `id` — string — A unique identifier of the chat session (a WDA chat-session id, not an x-bees Stream channel id). For chats started by a message it is a UUID derived from the channel and the session start time; for a session started by CHAT.NEW it is the source event id, `<type>:<channelId>`.
  - `chatId` — string — A unique identifier that distinguishes each chat session within a channel. Equal to `id` for sessions started by a message.
  - `time` — number **(required)**
  - `company` — string **(required)** _(minLen=3; maxLen=30)_
  - `type` — object **(required)**
  - `messages` — array **(required)**
    - _array of_ `Message`
      - `text` — string _(minLen=1; maxLen=5000)_
      - `elements` — array
        - _(nesting depth limit — see `Element` in the Schemas appendix)_
      - `attachments` — array
        - _(nesting depth limit — see `MessageAttachment` in the Schemas appendix)_
      - `quote` — MessageQuote
        - _(nesting depth limit — see `MessageQuote` in the Schemas appendix)_
      - `forward` — MessageForward
        - _(nesting depth limit — see `MessageForward` in the Schemas appendix)_
      - `whatsapp` — boolean
      - `whatsappStatus` — string _(enum: `trying`, `sent`, `delivered`, `error`)_
      - `messagingChannel` — string — A customer messaging channel that reaches x-bees through classound and is not SMS or WhatsApp. One discriminator instead of a boolean per channel, so a new channel adds a member here and not a set of channel fields. An Instagram conversation, like a Messenger one, is not a telephony channel, and its customer id is the Instagram Scoped ID. An RCS conversation is not a telephony channel, and its customer id is the person's phone number. _(enum: `messenger`, `instagram`, `rcs`)_
      - `messagingStatus` — string — The delivery state of a message an x-bees user sent over a customer messaging channel (see MessagingChannel), the same four states as WhatsApp. TRYING, SENT and ERROR are written by kite around the send; DELIVERED and a late ERROR arrive through the channel's status stream event (MESSENGER.STATUS, INSTAGRAM.STATUS, RCS.STATUS). A READ report is recorded as DELIVERED, as the WhatsApp producer does one hop earlier. _(enum: `trying`, `sent`, `error`, `delivered`)_
      - `sms` — boolean
      - `smsStatus` — string _(enum: `sent`, `delivered`, `trying`, `error`)_
      - `markdown` — boolean
      - `type` — string **(required)** _(enum: `regular`, `system`, `deleted`)_
      - `giphy` — MessageGiphy
        - _(nesting depth limit — see `MessageGiphy` in the Schemas appendix)_
      - `silent` — boolean
      - `event` — string
      - `messageId` — string **(required)** _(minLen=32; maxLen=32)_
      - `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
      - `user` — User **(required)**
        - _(nesting depth limit — see `User` in the Schemas appendix)_
      - `edit` — boolean
      - `mentions` — array
        - _(nesting depth limit — see `User` in the Schemas appendix)_
      - `latestReactions` — array
        - _(nesting depth limit — see `Reaction` in the Schemas appendix)_
      - `reactionCounts` — ReactionCounts
        - _(nesting depth limit — see `ReactionCounts` in the Schemas appendix)_
      - `createdAt` — string **(required)**
      - `updatedAt` — string

**`GetChatTranscriptionTextResponseContent`**

- `filename` — string **(required)**
- `text` — string **(required)**
- `messages` — array **(required)**
  - _array of_ `Message`
    - `text` — string _(minLen=1; maxLen=5000)_
    - `elements` — array
      - _array of_ `Element`
        - _(nesting depth limit — see `Element` in the Schemas appendix)_
    - `attachments` — array
      - _array of_ `MessageAttachment`
        - _(nesting depth limit — see `MessageAttachment` in the Schemas appendix)_
    - `quote` — MessageQuote
      - `messageId` — string **(required)** _(minLen=32; maxLen=32)_
      - `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
      - `user` — User **(required)**
        - _(nesting depth limit — see `User` in the Schemas appendix)_
      - `text` — string _(minLen=1; maxLen=5000)_
      - `attachments` — array
        - _(nesting depth limit — see `MessageAttachment` in the Schemas appendix)_
      - `forward` — MessageForward
        - _(nesting depth limit — see `MessageForward` in the Schemas appendix)_
      - `mentions` — array
        - _(nesting depth limit — see `User` in the Schemas appendix)_
      - `giphy` — MessageGiphy
        - _(nesting depth limit — see `MessageGiphy` in the Schemas appendix)_
      - `createdAt` — string **(required)**
      - `updatedAt` — string
    - `forward` — MessageForward
      - `forwardCompany` — string
      - `forwardDate` — string **(required)**
      - `forwardEmail` — string
      - `forwardName` — string
      - `messageId` — string **(required)** _(minLen=32; maxLen=32)_
      - `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
    - `whatsapp` — boolean
    - `whatsappStatus` — string _(enum: `trying`, `sent`, `delivered`, `error`)_
    - `messagingChannel` — string — A customer messaging channel that reaches x-bees through classound and is not SMS or WhatsApp. One discriminator instead of a boolean per channel, so a new channel adds a member here and not a set of channel fields. An Instagram conversation, like a Messenger one, is not a telephony channel, and its customer id is the Instagram Scoped ID. An RCS conversation is not a telephony channel, and its customer id is the person's phone number. _(enum: `messenger`, `instagram`, `rcs`)_
    - `messagingStatus` — string — The delivery state of a message an x-bees user sent over a customer messaging channel (see MessagingChannel), the same four states as WhatsApp. TRYING, SENT and ERROR are written by kite around the send; DELIVERED and a late ERROR arrive through the channel's status stream event (MESSENGER.STATUS, INSTAGRAM.STATUS, RCS.STATUS). A READ report is recorded as DELIVERED, as the WhatsApp producer does one hop earlier. _(enum: `trying`, `sent`, `error`, `delivered`)_
    - `sms` — boolean
    - `smsStatus` — string _(enum: `sent`, `delivered`, `trying`, `error`)_
    - `markdown` — boolean
    - `type` — string **(required)** _(enum: `regular`, `system`, `deleted`)_
    - `giphy` — MessageGiphy
      - `id` — string **(required)** _(minLen=1)_
      - `size` — string **(required)** _(pattern=^\d+$)_
      - `url` — string **(required)** _(minLen=1)_
      - `height` — string **(required)** _(pattern=^\d+$)_
      - `width` — string **(required)** _(pattern=^\d+$)_
    - `silent` — boolean
    - `event` — string
    - `messageId` — string **(required)** _(minLen=32; maxLen=32)_
    - `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
    - `user` — User **(required)**
      - `id` — string **(required)** _(minLen=12; maxLen=12)_
      - `name` — string
      - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
      - `phone` — string
      - `picture` — string
      - `locale` — string
      - `timeZone` — string
      - `company` — string
      - `bot` — boolean
      - `pbxDomain` — string
      - `pbxPort` — string
      - `pbxExtension` — string
      - `pbxSerial` — string
      - `pbxUserId` — string
      - `pbxGroupId` — string
      - `createdAt` — string
      - `updatedAt` — string
    - `edit` — boolean
    - `mentions` — array
      - _array of_ `User`
        - _(nesting depth limit — see `User` in the Schemas appendix)_
    - `latestReactions` — array
      - _array of_ `Reaction`
        - _(nesting depth limit — see `Reaction` in the Schemas appendix)_
    - `reactionCounts` — ReactionCounts
      - _map of_ `number`
    - `createdAt` — string **(required)**
    - `updatedAt` — string

**`GetConferenceAnnotationsResponseContent`**

- `annotations` — ConferenceAnnotationsRecord **(required)**
  - `id` — string **(required)**
  - `time` — number **(required)**
  - `company` — string **(required)** _(minLen=3; maxLen=30)_
  - `type` — object **(required)**
  - `annotations` — array **(required)** — Every annotation recorded on the conversation, oldest first — the history of what was observed, superseded readings of a keyed value included. _(maxItems=250)_
    - _array of_ `Annotation`
      - `id` — string **(required)** — Identity of this emission. Annotations are applied once per id: re-sending one already recorded on the conversation is ignored.
      - `time` — number **(required)**
      - `key` — string — Identity of the value, when the annotation is one reading of something that changes over the conversation. See AnnotationKey. _(pattern=^[a-z0-9][a-z0-9_.-]*$; maxLen=100)_
      - `payload` — union **(required)**
        - _(nesting depth limit — see `AnnotationPayload` in the Schemas appendix)_
      - `source` — AnnotationSource **(required)** — Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape.
        - _(nesting depth limit — see `AnnotationSource` in the Schemas appendix)_

**`GetConferenceResponseContent`**

- `conference` — ConferenceRecord **(required)**
  - `id` — string **(required)**
  - `time` — number **(required)**
  - `company` — string **(required)** _(minLen=3; maxLen=30)_
  - `pbx` — string
  - `startTime` — number **(required)**
  - `endTime` — number **(required)**
  - `duration` — number **(required)**
  - `waitTime` — number
  - `subject` — string
  - `direction` — string **(required)** _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`)_
  - `service` — string
  - `status` — string _(enum: `COMPLETED`, `MISSED`)_
  - `participants` — array **(required)**
    - _array of_ `ConferenceAnalyticsRecordParticipant`
      - `jid` — string **(required)**
      - `info` — ConferenceParticipant **(required)**
        - _(nesting depth limit — see `ConferenceParticipant` in the Schemas appendix)_
      - `totalDuration` — number **(required)**
      - `totalSpeakDuration` — number **(required)**
      - `joinTime` — number **(required)**
  - `recordings` — array
    - _array of_ `ConferenceRecording`
      - `url` — string **(required)**
      - `start` — number **(required)**
      - `end` — number **(required)**
  - `transcriptionStatus` — string **(required)** _(enum: `AVAILABLE`, `POST_TRANSCRIPTION`, `UNAVAILABLE`)_
  - `transcriptionLanguage` — string
  - `transcriptionSeconds` — number
  - `annotationsStatus` — string _(enum: `AVAILABLE`, `UNAVAILABLE`)_
  - `annotationsByKey` — AnnotationsMap — The newest annotation per `AnnotationKey`: the current value of everything the conversation tracks, without reading the history. Keyed annotations only — a one-off annotation appears solely in `annotations`.
    - _map of_ `Annotation`
      - `id` — string **(required)** — Identity of this emission. Annotations are applied once per id: re-sending one already recorded on the conversation is ignored.
      - `time` — number **(required)**
      - `key` — string — Identity of the value, when the annotation is one reading of something that changes over the conversation. See AnnotationKey. _(pattern=^[a-z0-9][a-z0-9_.-]*$; maxLen=100)_
      - `payload` — union **(required)**
        - _(nesting depth limit — see `AnnotationPayload` in the Schemas appendix)_
      - `source` — AnnotationSource **(required)** — Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape.
        - _(nesting depth limit — see `AnnotationSource` in the Schemas appendix)_
  - `type` — object **(required)**

**`GetConferenceTranscriptionResponseContent`**

- `transcription` — ConferenceTranscriptionRecord **(required)**
  - `id` — string **(required)**
  - `time` — number **(required)**
  - `company` — string **(required)** _(minLen=3; maxLen=30)_
  - `type` — object **(required)**
  - `transcriptions` — array **(required)**
    - _array of_ `ConferenceTranscription`
      - `start` — number **(required)**
      - `end` — number **(required)**
      - `chunks` — array **(required)**
        - _(nesting depth limit — see `ConferenceTranscriptionChunk` in the Schemas appendix)_
- `interaction` — ConferenceTranscriptionInteractionRecord
  - `talkRatio` — number — Percentage of the call duration during which the agent was speaking.
  - `wordsPerMinute` — number — Average words per minute spoken by the agent during their speaking time.
  - `interruptions` — number — Number of times the agent interrupted another participant during the conversation.
  - `patience` — number — Average time in seconds the agent waited after another participant finished speaking before responding. _(format=float)_
  - `longestMonologue` — number — Duration in seconds of the agent's longest uninterrupted monologue.
  - `longestCustomerStory` — number — Duration in seconds of another participant’s longest uninterrupted story or response.
  - `participants` — array — Detailed statistics for each participant in the call.
    - _array of_ `ConferenceTranscriptionInteractionParticipantRecord`
      - `jid` — string **(required)** — Unique identifier (JID) of the participant.
      - `wordsPerMinute` — number — Average words per minute spoken by the participant during the call.
      - `talkRatio` — number — Percentage of the call duration during which the participant was speaking.
      - `interruptions` — array — List of interruptions where this participant interrupted or was interrupted during the conversation.
        - _(nesting depth limit — see `ConferenceTranscriptionInterruption` in the Schemas appendix)_

**`GetConferenceTranscriptionTextResponseContent`**

- `filename` — string **(required)**
- `text` — string **(required)**
- `chunks` — array **(required)**
  - _array of_ `TranscriptionTextChunk`
    - `id` — string **(required)**
    - `name` — string **(required)**
    - `text` — string **(required)**
    - `time` — string **(required)**
    - `offset` — number **(required)**

**`GetServiceConversationRequestContent`**

- `target` — union **(required)** — Which service conversation: the member names the kind.
  - _oneOf_ — exactly one of:
    - **`call`**
      - `call` — ServiceConversationCallTarget **(required)** — The service conversation of one call flow.
        - `callId` — string **(required)** — The call's id, as in ServiceConversationCall.callId.
        - `flowIndex` — number **(required)** — The call flow, as in ServiceConversationCall.flowIndex. _(min=0)_
        - `serviceId` — string — The service, needed only in the rare case where one call flow entered two services. Absent: the service conversation that entered first.
- `includeEvents` — boolean — True: the response also carries the conversation's lifecycle events. Absent or false: the row only.

**`GetServiceConversationResponseContent`**

- `conversation` — ServiceConversation **(required)** — One service conversation: the stay of one conversation in one service. The fields here hold for any kind of conversation; what is specific to a kind is in entity.
  - `entity` — union **(required)** — What is specific to a kind of conversation. A client must tolerate a member it does not know.
    - _oneOf_ — exactly one of:
      - **`call`**
        - `call` — ServiceConversationCall **(required)** — The call side of a service conversation: the call flow it belongs to, and what only a call has.
          - _(nesting depth limit — see `ServiceConversationCall` in the Schemas appendix)_
  - `serviceId` — string **(required)**
  - `serviceName` — string — The service's name as stored with the conversation. Absent when the PBX sent none.
  - `enteredAt` — string **(required)** — When the conversation joined the service's queue. _(format=date-time)_
  - `answeredAt` — string — When an agent answered. Absent when nobody did. _(format=date-time)_
  - `endedAt` — string **(required)** — When this conversation ended in the service. _(format=date-time)_
  - `waitMs` — number **(required)** — Time in the service's queue, from entering it to the answer or the exit. The call flow record calls this queueTime; its waitTime is the time in IVR.
  - `talkAndHoldMs` — number **(required)** — From the answer to the end, hold included; 0 when nobody answered. The call flow record's talkTime excludes hold.
  - `holdMs` — number — The part of talkAndHoldMs the caller spent on hold. Absent when nobody answered or the PBX did not send it.
  - `holdCount` — number — How many times the caller was put on hold. Absent when holdMs is.
  - `maxHoldMs` — number — The longest single hold. Absent when holdMs is.
  - `endedOnHold` — boolean — True when the caller hung up while on hold. False when the conversation left the service another way (a transfer, the agent hanging up), even with the caller on hold then. Absent when holdMs is.
  - `talkMs` — number — talkAndHoldMs minus holdMs: the talk without hold. Absent when holdMs is.
  - `durationMs` — number **(required)** — waitMs plus talkAndHoldMs.
  - `answered` — boolean **(required)** — True exactly when an agent of the service answered; an unknown row can have answered true.
  - `answeredBy` — ServiceConversationAgent — Who a service agent is: a user as a member of one service.
    - `id` — string **(required)** — The agent's id: the user as a member of this service.
    - `name` — string — The user's display name.
    - `userExtension` — string — The user's extension. An agent has no extension of its own; the same user has the same one in every service.
  - `agentsRung` — number **(required)** — How many different agents the service offered this conversation to.
  - `startPosition` — number — The place in line on joining, as the PBX sends it (1 = first).
  - `finalPosition` — number — The place in line when the wait ended, as the PBX sends it.
  - `outcome` — string **(required)** — completed | transferred | forwarded | refused | abandoned | unanswered | unknown. forwarded: sent on before anyone answered; an answered conversation that ended with the reason FORWARD is transferred. refused: the service refused the caller at the entry (reason JOINEMPTY or FULL). An open vocabulary: a client must tolerate a value not listed here.
  - `disconnectReason` — string — The reason the conversation left the service, as the PBX gave it on the END event, upper-cased: HANGUP, TRANSFER, FORWARD, PICKUP, TIMEOUT, EMPTY, EXITWITHKEY, JOINEMPTY, FULL, COMPATIBILITY, UNKNOWN. Absent when the END carried none.
  - `lost` — boolean — On abandoned, unanswered and refused rows: no later service conversation followed. Set on these rows only: true when this was the last service conversation of its conversation (lost; on a refused row, refusedLost), false when a later one followed (overflow on an abandoned or unanswered row).
  - `totalQueueWaitMs` — number **(required)** — The total queue wait: waitMs summed over every service conversation of the same conversation, services outside the filter included.
  - `serviceConversationsCount` — number **(required)** — How many service conversations the same conversation has, services outside the filter included.
- `events` — array — Set when the request asked for them with includeEvents: the steps of its life in time order, whole; an empty list when there are none. The time to the next step is the next event's time.
  - _array of_ `ServiceConversationEvent`
    - `action` — string _(enum: `INIT`, `WAIT`, `RING`, `REJECT`, `CANCEL`, `ANSWER`, `END`)_
    - `reason` — string — The raw reason the PBX gave, upper-cased; on END it is the row's disconnectReason.
    - `queuePosition` — number — The place in line at this step, as the PBX sends it.
    - `relatedAgents` — array — The ids of the agents this step concerns: those offered the conversation, cancelled, or answering. Who they are is in the response's agents list. Absent on a step without an agent.
      - _array of_ `string`
    - `time` — string **(required)** — When the step happened. _(format=date-time)_
- `agents` — array — Set with events: who the agents named in the events' relatedAgents are, each once.
  - _array of_ `ServiceConversationAgent`
    - `id` — string **(required)** — The agent's id: the user as a member of this service.
    - `name` — string — The user's display name.
    - `userExtension` — string — The user's extension. An agent has no extension of its own; the same user has the same one in every service.

**`License`**

- string _(enum: `x-bees`, `uc`)_

**`ListCallsAggregationsRequestContent`**

- `filter` — CallsFilter **(required)** — Which calls are counted. A call is in the window when its first flow starts in it. The department and extension of a call are the ones of its last flow. An omitted list means no restriction; an empty list is refused.
  - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day; toTime may end the last day early. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400. A period always starts at 00:00 of its first day, in the report's time zone; a start time within the first day is not supported. To report on part of a single day, use a one-day period with toTime.
    - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `toTime` — string — Time of day the last day (to) ends at, exclusive, HH:MM in timeZone; the days before it stay whole. In the service-conversation reports a conversation of the last day counts only when it entered the service's queue before this time, the moment the window's dates are judged on; in the ListServiceUsers operations the period ends at this time (ServiceUsersFilter.date). Lets a window that includes today be compared with the same span of an earlier one: Monday 00:00 to Thursday 10:15 of this week against the same of the previous week. Omitted or 24:00: the last day is whole. 00:00 is rejected with 400 (send the day before as to), and so is a one-day window whose hourRange starts at or after toTime, which could hold no conversation. In the service-conversation reports, SLOW PATH for the last day only: the earlier days are still answered from the daily rows. _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
    - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
  - `pbx` — string — Serial of the PBX. Absent: every PBX of the company. _(minLen=1)_
  - `directions` — array — Direction of the call: the direction of its first flow. _(minItems=1; maxItems=3)_
    - _array of_ `ConversationDirection`
  - `callStatuses` — array _(minItems=1; maxItems=3)_
    - _array of_ `CallStatus`
  - `departments` — array — Departments, by name: the department of the user that the last flow rang (an inbound or internal flow) or that made it (an outbound flow). "" selects the calls of the "" bucket of groupBy department. _(minItems=1; maxItems=100)_
    - _array of_ `string`
  - `extensions` — array — Users, by extension: the user of the last flow, the same as for departments. "" selects the calls of the "" bucket of groupBy extension. _(minItems=1; maxItems=100)_
    - _array of_ `string`
- `groupBy` — union — The dimension of the buckets.
  - _oneOf_ — exactly one of:
    - **`department`**
      - `department` — Unit **(required)**
    - **`extension`**
      - `extension` — Unit **(required)**
    - **`direction`**
      - `direction` — Unit **(required)**
    - **`period`**
      - `period` — string **(required)** _(enum: `day`, `week`, `month`)_

**`ListCallsAggregationsResponseContent`**

- `counts` — CallStatusCounts **(required)**
  - `calls` — number **(required)** — Every call. A call stored without a status counts here, and in none of the three others.
  - `completed` — number **(required)**
  - `missed` — number **(required)**
  - `corrupted` — number **(required)**
- `buckets` — array — Set with groupBy: one bucket per value, the largest first. Period buckets come in time order; a period without calls has no bucket.
  - _array of_ `CallsBucket`
    - `key` — string **(required)** — The department name, extension or direction; for a period, its local start as YYYY-MM-DD.
    - `label` — string — The user name of an extension bucket.
    - `counts` — CallStatusCounts **(required)**
      - `calls` — number **(required)** — Every call. A call stored without a status counts here, and in none of the three others.
      - `completed` — number **(required)**
      - `missed` — number **(required)**
      - `corrupted` — number **(required)**
- `truncated` — boolean — True when there were more than 1000 buckets: the smallest are left out of buckets, but not out of counts.
- `toTime` — string — The cut of the last day this response applied: filter.date.toTime, HH:MM. Absent when the request sent none or 24:00.

**`ListServiceConversationsAggregationsRequestContent`**

- `filter` — ServiceConversationsFilter **(required)** — What the figures and the list are computed over: the window, the scope and the SLA thresholds. An omitted or empty list means no restriction. Members marked SLOW PATH cannot be answered from the daily pre-computed rows, so a request carrying one is computed from the individual conversations of the whole window; the list stays an index page.
  - `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
  - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day; toTime may end the last day early. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400. A period always starts at 00:00 of its first day, in the report's time zone; a start time within the first day is not supported. To report on part of a single day, use a one-day period with toTime.
    - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `toTime` — string — Time of day the last day (to) ends at, exclusive, HH:MM in timeZone; the days before it stay whole. In the service-conversation reports a conversation of the last day counts only when it entered the service's queue before this time, the moment the window's dates are judged on; in the ListServiceUsers operations the period ends at this time (ServiceUsersFilter.date). Lets a window that includes today be compared with the same span of an earlier one: Monday 00:00 to Thursday 10:15 of this week against the same of the previous week. Omitted or 24:00: the last day is whole. 00:00 is rejected with 400 (send the day before as to), and so is a one-day window whose hourRange starts at or after toTime, which could hold no conversation. In the service-conversation reports, SLOW PATH for the last day only: the earlier days are still answered from the daily rows. _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
    - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
  - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted; a PBX of another company gives empty figures. Required with a service or API-key token.
  - `serviceIds` — array — Services (call groups, queues) to include, by id. _(maxItems=1000)_
    - _array of_ `string`
  - `extensions` — array — Users to include, by extension, across every service: the conversations one of them answered, and the conversations nobody answered that rang one of them. Only all-digit extensions are accepted. SLOW PATH. _(maxItems=1000)_
    - _array of_ `string`
  - `outcomes` — array — Keep the conversations of the counts named, combined with OR; each value selects the conversations of the ServiceConversationsCounts member of the same name (answered: completed + transferred). In ListServiceConversations every selection is a real filter: offered lists every conversation except the refused callers. In ListServiceConversationsAggregations a selection that covers every offered conversation and names neither refused nor refusedLost is no filter: offered itself, any list holding offered, received with overflow, or answered with forwarded, abandoned, unanswered and unknown. Such a request is answered as the request without outcomes, from the daily rows where that one is, with every figure the same except refused and refusedLost, which are 0; with groupBy service, a service whose callers were all refused is left out, since none of its conversations is selected. A selection of refused alone, or of refused with refusedLost, is answered from the daily rows in the metrics reads that use them (without groupBy, groupBy service without a base, groupBy period except granularity hour), when no day of the window was stored before refused callers were counted apart: refused and refusedLost are counted, and every other figure is that of no conversation. A window holding an older day is read call by call. lost, overflow, received and refusedLost are judged over the whole call, whatever services the request names. SLOW PATH, except a selection the aggregations answer as no filter, and a selection of refused callers answered from the daily rows or, in the wait ladder, without any read (see ServiceConversationsGroupByWaitTime). _(maxItems=1000)_
    - _array of_ `ServiceConversationsOutcome`
  - `hourRange` — ServiceConversationsHourRange — A time-of-day window: from inclusive, to exclusive, both HH:MM (24-hour); to may be 24:00; from must be before to.
    - `from` — string **(required)** _(pattern=^([01]\d|2[0-3]):[0-5]\d$)_
    - `to` — string **(required)** _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
  - `daysOfWeek` — array — ISO weekdays to include, 1 = Monday to 7 = Sunday, judged on the queue entry time in the window's timezone. SLOW PATH.
    - _array of_ `number`
  - `waitSecondsRange` — ServiceConversationsSecondsRange — A right-closed band of seconds, as the ladders cut them: more than from and at most to, except that a band from 0 includes a zero value; to omitted means no upper bound.
    - `from` — number **(required)** _(min=0; max=216000)_
    - `to` — number _(min=1; max=216000)_
  - `talkAndHoldSecondsRange` — ServiceConversationsSecondsRange — A right-closed band of seconds, as the ladders cut them: more than from and at most to, except that a band from 0 includes a zero value; to omitted means no upper bound.
    - `from` — number **(required)** _(min=0; max=216000)_
    - `to` — number _(min=1; max=216000)_
  - `disconnectReasons` — array — Keep only the conversations with these disconnect reasons (ServiceConversation.disconnectReason); an empty string keeps the conversations without one. SLOW PATH. _(maxItems=1000)_
    - _array of_ `string`
  - `slaSeconds` — number — SLA threshold in seconds, the default for every service not named in serviceSlaSeconds. A multiple of 5 from 5 to 120; 20 when omitted. _(default=20; min=5; max=120)_
  - `serviceSlaSeconds` — array — Per-service SLA thresholds overriding slaSeconds for the services named. A duplicate serviceId is rejected with 400. _(maxItems=1000)_
    - _array of_ `ServiceSlaSeconds`
      - `serviceId` — string **(required)**
      - `slaSeconds` — number **(required)** — This service's SLA threshold, seconds; the same rules as filter.slaSeconds. _(min=5; max=120)_
- `groupBy` — union — The dimension of the aggregation buckets. Each member carries the settings of its grouping and no others.
  - _oneOf_ — exactly one of:
    - **`service`**
      - `service` — ServiceConversationsGroupByService **(required)**
        - `base` — string — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
    - **`period`**
      - `period` — ServiceConversationsGroupByPeriod **(required)**
        - `granularity` — string **(required)** — Time-bucketing axis. WEEK is ISO-8601, Monday-start. HOUR and DAY_OF_WEEK are recurring buckets (hour of day, ISO day 1-7) over the whole window. _(enum: `hour`, `day`, `week`, `month`, `dayOfWeek`)_
    - **`agent`**
      - `agent` — ServiceConversationsGroupByNoSettings **(required)** — A grouping without settings.
    - **`user`**
      - `user` — ServiceConversationsGroupByUser **(required)**
        - `includeRungUnanswered` — boolean — Also count, per user, the abandoned and unanswered conversations that rang the user (rungAbandonedOrUnanswered, rungAbandoned, rungUnanswered in the answered figures), and return a bucket for a user they rang who answered none: its answered counts are 0. Such buckets count toward the limit of 1000 buckets. Such a bucket's filter lists the user's answered conversations, so it matches none: list those conversations with outcomes abandoned and unanswered and extensions the user. Read in the same request and the same read of the window as the answered conversations. Off when omitted.
    - **`disconnectReason`**
      - `disconnectReason` — ServiceConversationsGroupByDisconnectReason **(required)**
        - `base` — string **(required)** — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
    - **`talkAndHoldTime`**
      - `talkAndHoldTime` — ServiceConversationsGroupByTalkAndHoldTime **(required)** — The ladder of talk and hold time: bandSteps bands of bandSeconds seconds, the last one open-ended; 20 x 7 by default.
        - `bandSeconds` — number _(default=20; min=1; max=3600)_
        - `bandSteps` — number _(default=7; min=1; max=60)_
    - **`waitTime`**
      - `waitTime` — ServiceConversationsGroupByWaitTime **(required)** — The wait ladder: bandSteps bands of bandSeconds seconds, the last one open-ended; 20 x 7 by default. bandSeconds must be a multiple of 5 and the closed bands must end at or under 120 s, else 400. With bands, the custom bands are counted instead and bandSeconds and bandSteps are ignored. With a selection of refused callers alone (filter.outcomes that selects refused callers only), the ladder has zero in every band, total 0 and, on the base answered, eligible 0, without reading the conversations: a refused caller never waited.
        - `base` — string **(required)** — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
        - `bandSeconds` — number _(default=20; min=5; max=120)_
        - `bandSteps` — number _(default=7; min=1; max=60)_
        - `bands` — array — Custom bands with uneven edges: in ascending order and contiguous, each band starting where the previous one ends (its fromSeconds equal to the previous band's toSeconds); only the last may leave toSeconds out. Anything else is rejected with 400. The buckets are one per band, in this order, count cumulative from the first band, and total is the conversations of the base within the bands. Every edge must be a multiple of 5 s at or under 120 s (an open last band may start at 120), else 400: the bands are served from the daily rows like the ladder. waitPercentiles is returned with custom bands too, over the whole base and not only the conversations inside the bands (see ListServiceConversationsAggregationsOutput.waitPercentiles). _(minItems=1; maxItems=20)_
          - _(nesting depth limit — see `ServiceConversationsWaitBand` in the Schemas appendix)_

**`ListServiceConversationsAggregationsResponseContent`**

_Fields every response over a window carries besides its figures. Figures lag the live system by up to about a minute._

- `timeZone` — string **(required)** — The IANA timezone the dates and buckets of this response are in: the PBX's own zone unless the request named one of the zones that PBX has stamped.
- `pbx` — string **(required)** — The PBX serial this response covers: from filter.pbx or from the caller's token.
- `toTime` — string — The cut of the last day this response applied: filter.date.toTime, HH:MM. Absent when the request sent none or 24:00 (the whole last day). A response without it to a request that sent a cut was answered over the whole last day by a version that does not know toTime: a client must not compare it with a cut period. _(pattern=^([01]\d|2[0-3]):[0-5]\d$)_
- `groupBy` — union — The dimension of the aggregation buckets. Each member carries the settings of its grouping and no others.
  - _oneOf_ — exactly one of:
    - **`service`**
      - `service` — ServiceConversationsGroupByService **(required)**
        - `base` — string — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
    - **`period`**
      - `period` — ServiceConversationsGroupByPeriod **(required)**
        - `granularity` — string **(required)** — Time-bucketing axis. WEEK is ISO-8601, Monday-start. HOUR and DAY_OF_WEEK are recurring buckets (hour of day, ISO day 1-7) over the whole window. _(enum: `hour`, `day`, `week`, `month`, `dayOfWeek`)_
    - **`agent`**
      - `agent` — ServiceConversationsGroupByNoSettings **(required)** — A grouping without settings.
    - **`user`**
      - `user` — ServiceConversationsGroupByUser **(required)**
        - `includeRungUnanswered` — boolean — Also count, per user, the abandoned and unanswered conversations that rang the user (rungAbandonedOrUnanswered, rungAbandoned, rungUnanswered in the answered figures), and return a bucket for a user they rang who answered none: its answered counts are 0. Such buckets count toward the limit of 1000 buckets. Such a bucket's filter lists the user's answered conversations, so it matches none: list those conversations with outcomes abandoned and unanswered and extensions the user. Read in the same request and the same read of the window as the answered conversations. Off when omitted.
    - **`disconnectReason`**
      - `disconnectReason` — ServiceConversationsGroupByDisconnectReason **(required)**
        - `base` — string **(required)** — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
    - **`talkAndHoldTime`**
      - `talkAndHoldTime` — ServiceConversationsGroupByTalkAndHoldTime **(required)** — The ladder of talk and hold time: bandSteps bands of bandSeconds seconds, the last one open-ended; 20 x 7 by default.
        - `bandSeconds` — number _(default=20; min=1; max=3600)_
        - `bandSteps` — number _(default=7; min=1; max=60)_
    - **`waitTime`**
      - `waitTime` — ServiceConversationsGroupByWaitTime **(required)** — The wait ladder: bandSteps bands of bandSeconds seconds, the last one open-ended; 20 x 7 by default. bandSeconds must be a multiple of 5 and the closed bands must end at or under 120 s, else 400. With bands, the custom bands are counted instead and bandSeconds and bandSteps are ignored. With a selection of refused callers alone (filter.outcomes that selects refused callers only), the ladder has zero in every band, total 0 and, on the base answered, eligible 0, without reading the conversations: a refused caller never waited.
        - `base` — string **(required)** — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
        - `bandSeconds` — number _(default=20; min=5; max=120)_
        - `bandSteps` — number _(default=7; min=1; max=60)_
        - `bands` — array — Custom bands with uneven edges: in ascending order and contiguous, each band starting where the previous one ends (its fromSeconds equal to the previous band's toSeconds); only the last may leave toSeconds out. Anything else is rejected with 400. The buckets are one per band, in this order, count cumulative from the first band, and total is the conversations of the base within the bands. Every edge must be a multiple of 5 s at or under 120 s (an open last band may start at 120), else 400: the bands are served from the daily rows like the ladder. waitPercentiles is returned with custom bands too, over the whole base and not only the conversations inside the bands (see ListServiceConversationsAggregationsOutput.waitPercentiles). _(minItems=1; maxItems=20)_
          - _(nesting depth limit — see `ServiceConversationsWaitBand` in the Schemas appendix)_
- `metrics` — ServiceConversationsMetrics — The metrics of a set of conversations. Every figure is per service conversation: a call that went through several services counts in each with that service's own wait and ringing, and a call that enters the same service again is counted again. The rates are fractions from 0 to 1 and do not share one base; each description opens with its formula. Each rate that describes how a conversation ended is over counts.offered: answeredRate, forwardedRate, abandonedRate and unansweredRate add up to 1 with the unknown conversations, and overflowRate is the part of abandonedRate + unansweredRate that a later service conversation followed. answeredRateOfReceived and lostRateOfReceived are over counts.received, the conversations that ended in this service or were forwarded from it before the answer: they add up to 1 with the forwarded and unknown conversations. The bases follow the nature of the number: what happened during the visit is over offered, where the call's wait ended is over received. answeredWithinRate and abandonedWithinRate are over sla.eligible; transferRate is over the answered conversations, heldRate over those with hold data. So on a row over several services, or with a call that entered the same service again, answeredRate is not the share of calls answered. Over several services or periods add the counts and divide once; never average the rates. A conversation without a reported hold time is left out of every hold figure; a hold of 0 counts as not held. Over days stored before refused callers and forwards before the answer were counted apart, a request answered from the stored days reads those days as they were stored: their refused callers and their forwards are unanswered conversations in every figure, the counts, the rates, sla (eligible included), the waits and their percentiles alike, a refused caller with a wait of 0; the same holds for the wait ladder of groupBy waitTime, its eligible and its shareOfEligible. A request read call by call counts them apart on those days too. Where a member says that refused callers or forwards are outside or inside a figure, it describes the days stored since.
  - `counts` — ServiceConversationsCounts **(required)** — Conversation counts by outcome. completed + transferred + forwarded + abandoned + unanswered + unknown = offered. Refused callers are outside offered: offered + refused is every caller that reached the service. Over days stored before refused callers and forwards were counted apart, a request answered from the stored days counts them in unanswered, here and in every other figure (see ServiceConversationsMetrics); one read call by call counts them apart. Conversations whose outcome could not be determined stay in the total as a count of their own and are left out of every average and SLA figure.
    - `offered` — number **(required)** — Every conversation, all outcomes, unknown included, refused callers not. offered + refused is every caller that reached the service.
    - `received` — number **(required)** — The conversations that ended in this service or were forwarded from it before the answer: offered - overflow = completed + transferred + forwarded + lost + unknown.
    - `completed` — number **(required)** — Answered by an agent and kept: the disconnect reason is neither TRANSFER nor FORWARD.
    - `transferred` — number **(required)** — Answered conversations that were handed on: transferred or parked. An answered conversation that ends with the reason FORWARD is counted here: a forward exists only before the answer.
    - `answered` — number **(required)** — Conversations an agent answered: completed + transferred, the conversations that filter.outcomes answered selects. A conversation forwarded before the answer is not answered (see forwarded), nor is a refused caller. Over days stored before refused callers and forwards were counted apart it adds the stored completed and transferred counts of those days, as for every other count, so the figure reads the same on every day.
    - `forwarded` — number **(required)** — Conversations sent on before anyone answered them: forwarded by a user or a rule while the caller waited or rang. Not answered, not transferred, not lost. On days stored before this figure existed, a request answered from the stored days counts such conversations in unanswered and 0 here; a request read call by call counts them here on those days too.
    - `abandoned` — number **(required)** — Nobody answered and the disconnect reason is a hang-up: the caller hung up, or a rule took the call out of the queue.
    - `shortAbandoned` — number **(required)** — Of abandoned, the conversations whose wait, ring included, was at most 5 seconds: the caller hung up so soon that the service had no chance to answer, whether the conversation was still waiting or already ringing.
    - `unanswered` — number **(required)** — Nobody answered and the wait ended for any other reason: a timeout, no agent left to take calls while the caller waited (reason EMPTY; the same state at the entry, JOINEMPTY, makes the caller refused instead), the caller leaving by a keypad option, or a reason the classification does not name. A conversation sent on before anyone answered is in forwarded, a caller the service refused at the entry in refused.
    - `unknown` — number **(required)** — Conversations whose outcome could not be determined from their events.
    - `lost` — number **(required)** — Of abandoned and unanswered, those that were the last service conversation of their call: no later service took the caller. Refused callers are not in it: refusedLost counts them.
    - `lostAbandoned` — number **(required)** — Of lost, those that were abandoned.
    - `lostUnanswered` — number **(required)** — Of lost, those that ended unanswered. lostAbandoned + lostUnanswered = lost.
    - `lostRung` — number — Of lost, the callers for whom at least one agent's phone rang. lost - lostRung were lost before any phone rang. Absent from a row that adds up a stored day from before this figure existed, also when the row's other days are read call by call: never a partial count. A row read call by call alone has it, whatever its days.
    - `overflow` — number **(required)** — abandoned + unanswered - lost: a later service conversation of the call followed, also when that later service refused the caller.
    - `overflowAnswered` — number — Of overflow, those for which a later service conversation of the same call was answered, whatever happened after that answer. Later means any later service conversation of the call, in another service or in this one again. On a row that also holds that later service, the same call is counted there in answered too, so overflowAnswered is never to be added to answered. A call passed on by several services counts once in each of them. Counted with the same lookup of the call's later service conversations that overflow already makes, and stored in the daily rows. Absent from a row that adds up a stored day from before this figure existed, also when the row's other days are read call by call: never a partial count. A row read call by call alone has it, whatever its days.
    - `overflowLost` — number — Of overflow, those for which no later service conversation of the same call was answered and the call's last service conversation was lost there: abandoned or unanswered (that service counts it in lost) or refused (that service counts it in refusedLost). Later means any later service conversation of the call, in another service or in this one again. On a row that also holds that last service, the same call is counted there in lost or refusedLost too, so overflowLost is never to be added to lost. A call passed on by several services counts once in each of them. The rest of overflow, overflow - overflowAnswered - overflowLost, is in neither count: the call left the services by a forward before the answer, or its last service conversation has an unknown outcome. Counted with the same lookup of the call's later service conversations that overflow already makes, and stored in the daily rows. Absent from a row that adds up a stored day from before this figure existed, also when the row's other days are read call by call: never a partial count. A row read call by call alone has it, whatever its days.
    - `refused` — number **(required)** — Callers the service refused at the entry: no agent could take calls (reason JOINEMPTY), or the service already held its maximum of waiting callers (reason FULL). They never waited in the service and are in no other count, average, rate or service-level figure of this block. On days stored before refused callers were counted apart, a request answered from the stored days counts them in unanswered and 0 here; a request read call by call counts them here on those days too. 0 when filter.outcomes covers every offered conversation without naming refused or refusedLost (see ServiceConversationsFilter.outcomes).
    - `refusedLost` — number **(required)** — Of refused, those no later service conversation followed: with lost, the callers this service was the last to see and nobody answered. On days stored before refused callers were counted apart, a request answered from the stored days counts 0 here; a request read call by call counts them here on those days too. 0 when filter.outcomes covers every offered conversation without naming refused or refusedLost (see ServiceConversationsFilter.outcomes).
  - `sla` — ServiceConversationsSlaCounts **(required)** — The SLA counts. Over several services or periods, add the counts first and divide once; never average the rates.
    - `thresholdSeconds` — number **(required)** — The default threshold that applied; in a service bucket, that service's own threshold.
    - `answeredWithin` — number **(required)** — Completed or transferred conversations whose wait, ring included, is at most the threshold of their service.
    - `abandonedWithin` — number **(required)** — Abandoned conversations whose wait is at most the threshold of their service, without the short abandons.
    - `eligible` — number **(required)** — The conversations the service level counts: completed + transferred + forwarded + abandoned (minus the abandons within the first seconds) + unanswered. A conversation forwarded before the answer counts as not answered within the threshold. Refused callers and the unknown outcome are outside it.
    - `serviceSlaSeconds` — array — Present only when the request sent serviceSlaSeconds: the overrides that applied, i.e. for services with at least one conversation in the window.
      - _array of_ `ServiceSlaSeconds`
        - _(nesting depth limit — see `ServiceSlaSeconds` in the Schemas appendix)_
  - `answeredRate` — number — counts.answered / counts.offered: the share of the conversations offered to the service that an agent answered. A conversation that left unanswered for a later service conversation stays in the base (see overflowRate). On a row over several services a call counts once in each service it entered, so this share falls with every service passed; answeredRateOfReceived does not. _(format=double)_
  - `forwardedRate` — number — counts.forwarded / counts.offered: the share of the offered conversations forwarded before anyone answered them. _(format=double)_
  - `abandonedRate` — number — counts.abandoned / counts.offered: the share of the offered conversations whose caller hung up before an answer. The short abandons are in it (abandonedWithinRate leaves them out). _(format=double)_
  - `unansweredRate` — number — counts.unanswered / counts.offered: the share of the offered conversations whose wait ended without an answer for a reason other than a hang-up. Abandoned conversations are not in it. _(format=double)_
  - `overflowRate` — number — counts.overflow / counts.offered: the share of the offered conversations that nobody answered here and that a later service conversation of the same call followed, in another service or in this one again, whatever happened there. A conversation forwarded before the answer is in forwardedRate; one that ended in voicemail, at an external number or at any destination that is not a service is in counts.lost. counts.overflow + counts.lost = counts.abandoned + counts.unanswered. _(format=double)_
  - `answeredRateOfReceived` — number — counts.answered / counts.received: of the conversations that ended in the service or were forwarded from it before the answer, the share an agent answered. On a row that holds the last service of its calls it is close to the share of callers answered; on a service that passes most callers on it is high over a small base, so read it with overflowRate. _(format=double)_
  - `lostRateOfReceived` — number — counts.lost / counts.received: of the conversations that ended in the service or were forwarded from it before the answer, the share that ended abandoned or unanswered here with no later service conversation of the call following it. Forwarded and unknown conversations are in the base but not in lost. A lost call is counted once, at its last service conversation, so the share does not change with the number of services the call passed through. Refused callers are in neither count (see counts.refusedLost). It describes the callers only when the selection holds the last service of their calls. _(format=double)_
  - `answeredWithinRate` — number — sla.answeredWithin / sla.eligible: the service level. _(format=double)_
  - `abandonedWithinRate` — number — sla.abandonedWithin / sla.eligible. The short abandons are outside both the numerator and the base, while abandonedRate counts them. _(format=double)_
  - `transferRate` — number — counts.transferred / counts.answered: the share of the answered conversations that were handed on. The same formula as the answered breakdown's transferRate and ListServiceUsersAggregations' transferRate. _(format=double)_
  - `heldRate` — number — heldConversations / conversationsWithHoldData: the share of the answered conversations with hold data that were put on hold. The same formula as ListServiceUsersAggregations' heldRate. _(format=double)_
  - `avgWaitMs` — number — Average wait, ring included, over the conversations whose outcome could be determined. Forwarded conversations are in it; refused callers are not. _(format=double)_
  - `maxWaitMs` — number — The longest wait over the same conversations as avgWaitMs.
  - `answeredAvgWaitMs` — number — Average wait over completed and transferred conversations. _(format=double)_
  - `answeredMaxWaitMs` — number — The longest wait over completed and transferred conversations.
  - `abandonedOrUnansweredAvgWaitMs` — number — Average wait over abandoned and unanswered conversations together. _(format=double)_
  - `abandonedOrUnansweredMaxWaitMs` — number — The longest wait over abandoned and unanswered conversations together.
  - `abandonedAvgWaitMs` — number — Average wait over abandoned conversations only: how long callers held before giving up. _(format=double)_
  - `answeredMedianWaitMs` — number — The median of the wait of the answered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service.
  - `answeredP90WaitMs` — number — The 90th percentile of the wait of the answered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service.
  - `abandonedOrUnansweredMedianWaitMs` — number — The median of the wait of the abandoned and unanswered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service. Over days stored before refused callers and forwards were counted apart, this side still holds those days' refused callers (wait 0) and forwards.
  - `abandonedOrUnansweredP90WaitMs` — number — The 90th percentile of the wait of the abandoned and unanswered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service. Over days stored before refused callers and forwards were counted apart, this side still holds those days' refused callers (wait 0) and forwards.
  - `avgTalkAndHoldMs` — number — Average talk and hold time over completed and transferred conversations. _(format=double)_
  - `totalTalkAndHoldMs` — number — Total talk and hold time over completed and transferred conversations.
  - `avgHoldMs` — number — Average hold time per conversation put on hold: total hold time over the answered conversations whose hold time is above 0. It leaves out the conversations never put on hold. _(format=double)_
  - `avgHoldPerAnsweredMs` — number — Average hold time per answered conversation: totalHoldMs / conversationsWithHoldData. Conversations never put on hold count with 0. _(format=double)_
  - `totalHoldMs` — number — Total hold time over the completed and transferred conversations counted in conversationsWithHoldData.
  - `conversationsWithHoldData` — number — Answered conversations for which the PBX reported a hold time, 0 included. The base of heldRate.
  - `heldConversations` — number — Completed and transferred conversations put on hold at least once.
  - `totalHoldCount` — number — Times the customers were put on hold, over the completed and transferred conversations whose hold count is known.
  - `avgHoldCount` — number — Average number of holds per conversation put on hold. _(format=double)_
  - `maxHoldMs` — number — The longest single hold over completed and transferred conversations.
  - `endedOnHold` — number — Answered conversations that ended while the caller was on hold: the caller hung up during the hold. A part of completed, not a lost call.
  - `avgTalkMs` — number — Average talk time without hold (talkAndHold minus hold) over the completed and transferred conversations counted in conversationsWithHoldData. _(format=double)_
  - `totalTalkMs` — number — Total talk time without hold over the completed and transferred conversations counted in conversationsWithHoldData.
  - `avgRingMs` — number — The service's ring time: from the first ring to any agent to the answer or the end, over the conversations of known outcome that rang an agent. _(format=double)_
  - `avgAnsweringAgentRingToAnswerMs` — number — From the first ring of the agent who answered to the answer, over completed and transferred conversations that carry one. _(format=double)_
  - `avgAnsweringAgentRingMs` — number — How long the answering agent's phone actually rang, over completed and transferred conversations that carry one. The same idea as ListServiceUsersAggregations' answeredRingSumMs / answeredRingCount (avgAnsweredRingSumMs), measured from different data. _(format=double)_
  - `abandonedAvgStartPosition` — number — Average queue position on entry, over abandoned conversations. _(format=double)_
  - `abandonedAvgFinalPosition` — number — Average queue position when the conversation ended, over abandoned conversations. _(format=double)_
  - `maxStartPosition` — number **(required)** — The highest place in line any caller had on joining, over every conversation; with several services, the busiest one's.
  - `maxStartPositionAnswered` — number **(required)** — The deepest place in line on joining, over completed and transferred conversations.
  - `maxStartPositionAbandonedOrUnanswered` — number **(required)** — The deepest place in line on joining, over abandoned and unanswered conversations.
  - `maxFinalPositionAbandoned` — number **(required)** — The deepest place in line when the caller hung up while waiting.
  - `maxFinalPositionUnanswered` — number **(required)** — The deepest place in line when the wait ended unanswered.
- `total` — number — Set with a breakdown or a wait ladder (bucket figures answered, unanswered or waitBand): the conversations the buckets count together; a bucket's share of them is its count divided by total. A wait ladder over the base answered also gives each band's share of the conversations the service level counts: shareOfEligible, its count divided by eligible. With agent and user only conversations with a recorded answering agent are in a bucket, so total can be lower than the answered count.
- `waitPercentiles` — ServiceConversationsWaitPercentiles — Percentiles of the wait, ring included, over the conversations of a wait ladder's base, with the bandSeconds ladder or with custom bands: the same figures for the same filter whichever bands are asked, since they come from the five-second wait histogram the bands are counted from and cover every conversation of the base, also one that lies outside custom bands that do not start at 0. A value is interpolated within its five seconds; a percentile that falls above 120 s, the histogram's last closed slot, is absent, as are both when the base has no conversation.
  - `medianWaitMs` — number — Half of the conversations waited at most this long.
  - `p90WaitMs` — number — Nine in ten of the conversations waited at most this long.
- `eligible` — number — Set with groupBy waitTime over the base answered, with the bandSeconds ladder or custom bands: the conversations the service level counts, the sla.eligible of the same filter (it follows filter.outcomes as sla.eligible does; conversations forwarded before the answer are in it). The base of each band's shareOfEligible. Not set for the base unanswered.
- `offered` — number — Set with groupBy disconnectReason, ignoring filter.outcomes and the lost and overflow narrowings it names: the offered conversations of the request's filter with every other restriction kept, counted with the buckets in the same read; the base of each bucket's shareOfOffered.
- `buckets` — array — Set with groupBy: one bucket per value, in the order of the dimension (services and agents by id, periods by time, bands by band number, disconnect reasons by count, highest first). Bands and periods are dense: an empty one has zero counts.
  - _array of_ `ServiceConversationsBucket`
    - `key` — string **(required)** — Identifies the bucket within the response: the serviceId (service), the period key (period: HH:00, 1-7, YYYY-MM-DD, YYYY-Www or YYYY-MM), the agent's id (agent), the extension (user), outcome/disconnectReason (disconnectReason), or the band number from 1 (talkAndHoldTime, waitTime).
    - `group` — union **(required)** — What a bucket is: the member is the one of the request's groupBy.
      - _oneOf_ — exactly one of:
        - **`service`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`period`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`agent`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`user`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`disconnectReason`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`talkAndHoldTime`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`waitTime`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
    - `figures` — union **(required)** — What a bucket counts. metrics: service without a base, and period. answered and unanswered: the breakdown of that base (agent, user, disconnectReason, talkAndHoldTime, and service with a base). waitBand: waitTime.
      - _oneOf_ — exactly one of:
        - **`metrics`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`answered`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`unanswered`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`waitBand`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
    - `shareOfOffered` — number — Set with groupBy disconnectReason: this bucket's conversations / offered (the output's offered), 0 to 1. Absent in every other grouping. offered counts the offered conversations of the request's filter without its outcome selection (filter.outcomes, with the lost and overflow narrowings it names); every other restriction of the filter (window with toTime, services, extensions, hours, weekdays, wait and talk ranges, disconnect reasons) is kept. With an outcome selection the buckets count only the selected conversations, so their shares are of every offered conversation, not of the selection: a selection of lost conversations gives the share of the offered conversations that were lost for each reason. The base is not the answered or unanswered base the buckets are counted over, so the shares add up to less than 1 when conversations forwarded before the answer, conversations whose outcome is unknown, or those of the other base are left out of the breakdown (see ServiceConversationsGroupBy.disconnectReason). On days stored before refused callers were counted apart, offered and the buckets are counted call by call while counts.offered of the same filter is read from the stored days, so the shares may not add up to that tile. _(format=double)_
    - `filter` — ServiceConversationsFilter **(required)** — What the figures and the list are computed over: the window, the scope and the SLA thresholds. An omitted or empty list means no restriction. Members marked SLOW PATH cannot be answered from the daily pre-computed rows, so a request carrying one is computed from the individual conversations of the whole window; the list stays an index page.
      - `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
      - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day; toTime may end the last day early. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400. A period always starts at 00:00 of its first day, in the report's time zone; a start time within the first day is not supported. To report on part of a single day, use a one-day period with toTime.
        - _(nesting depth limit — see `ServiceConversationsDate` in the Schemas appendix)_
      - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted; a PBX of another company gives empty figures. Required with a service or API-key token.
      - `serviceIds` — array — Services (call groups, queues) to include, by id. _(maxItems=1000)_
        - _array of_ `string`
      - `extensions` — array — Users to include, by extension, across every service: the conversations one of them answered, and the conversations nobody answered that rang one of them. Only all-digit extensions are accepted. SLOW PATH. _(maxItems=1000)_
        - _array of_ `string`
      - `outcomes` — array — Keep the conversations of the counts named, combined with OR; each value selects the conversations of the ServiceConversationsCounts member of the same name (answered: completed + transferred). In ListServiceConversations every selection is a real filter: offered lists every conversation except the refused callers. In ListServiceConversationsAggregations a selection that covers every offered conversation and names neither refused nor refusedLost is no filter: offered itself, any list holding offered, received with overflow, or answered with forwarded, abandoned, unanswered and unknown. Such a request is answered as the request without outcomes, from the daily rows where that one is, with every figure the same except refused and refusedLost, which are 0; with groupBy service, a service whose callers were all refused is left out, since none of its conversations is selected. A selection of refused alone, or of refused with refusedLost, is answered from the daily rows in the metrics reads that use them (without groupBy, groupBy service without a base, groupBy period except granularity hour), when no day of the window was stored before refused callers were counted apart: refused and refusedLost are counted, and every other figure is that of no conversation. A window holding an older day is read call by call. lost, overflow, received and refusedLost are judged over the whole call, whatever services the request names. SLOW PATH, except a selection the aggregations answer as no filter, and a selection of refused callers answered from the daily rows or, in the wait ladder, without any read (see ServiceConversationsGroupByWaitTime). _(maxItems=1000)_
        - _(nesting depth limit — see `ServiceConversationsOutcome` in the Schemas appendix)_
      - `hourRange` — ServiceConversationsHourRange — A time-of-day window: from inclusive, to exclusive, both HH:MM (24-hour); to may be 24:00; from must be before to.
        - _(nesting depth limit — see `ServiceConversationsHourRange` in the Schemas appendix)_
      - `daysOfWeek` — array — ISO weekdays to include, 1 = Monday to 7 = Sunday, judged on the queue entry time in the window's timezone. SLOW PATH.
        - _array of_ `number`
      - `waitSecondsRange` — ServiceConversationsSecondsRange — A right-closed band of seconds, as the ladders cut them: more than from and at most to, except that a band from 0 includes a zero value; to omitted means no upper bound.
        - _(nesting depth limit — see `ServiceConversationsSecondsRange` in the Schemas appendix)_
      - `talkAndHoldSecondsRange` — ServiceConversationsSecondsRange — A right-closed band of seconds, as the ladders cut them: more than from and at most to, except that a band from 0 includes a zero value; to omitted means no upper bound.
        - _(nesting depth limit — see `ServiceConversationsSecondsRange` in the Schemas appendix)_
      - `disconnectReasons` — array — Keep only the conversations with these disconnect reasons (ServiceConversation.disconnectReason); an empty string keeps the conversations without one. SLOW PATH. _(maxItems=1000)_
        - _array of_ `string`
      - `slaSeconds` — number — SLA threshold in seconds, the default for every service not named in serviceSlaSeconds. A multiple of 5 from 5 to 120; 20 when omitted. _(default=20; min=5; max=120)_
      - `serviceSlaSeconds` — array — Per-service SLA thresholds overriding slaSeconds for the services named. A duplicate serviceId is rejected with 400. _(maxItems=1000)_
        - _(nesting depth limit — see `ServiceSlaSeconds` in the Schemas appendix)_

**`ListServiceConversationsRequestContent`**

- `filter` — ServiceConversationsFilter **(required)** — What the figures and the list are computed over: the window, the scope and the SLA thresholds. An omitted or empty list means no restriction. Members marked SLOW PATH cannot be answered from the daily pre-computed rows, so a request carrying one is computed from the individual conversations of the whole window; the list stays an index page.
  - `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
  - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day; toTime may end the last day early. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400. A period always starts at 00:00 of its first day, in the report's time zone; a start time within the first day is not supported. To report on part of a single day, use a one-day period with toTime.
    - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `toTime` — string — Time of day the last day (to) ends at, exclusive, HH:MM in timeZone; the days before it stay whole. In the service-conversation reports a conversation of the last day counts only when it entered the service's queue before this time, the moment the window's dates are judged on; in the ListServiceUsers operations the period ends at this time (ServiceUsersFilter.date). Lets a window that includes today be compared with the same span of an earlier one: Monday 00:00 to Thursday 10:15 of this week against the same of the previous week. Omitted or 24:00: the last day is whole. 00:00 is rejected with 400 (send the day before as to), and so is a one-day window whose hourRange starts at or after toTime, which could hold no conversation. In the service-conversation reports, SLOW PATH for the last day only: the earlier days are still answered from the daily rows. _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
    - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
  - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted; a PBX of another company gives empty figures. Required with a service or API-key token.
  - `serviceIds` — array — Services (call groups, queues) to include, by id. _(maxItems=1000)_
    - _array of_ `string`
  - `extensions` — array — Users to include, by extension, across every service: the conversations one of them answered, and the conversations nobody answered that rang one of them. Only all-digit extensions are accepted. SLOW PATH. _(maxItems=1000)_
    - _array of_ `string`
  - `outcomes` — array — Keep the conversations of the counts named, combined with OR; each value selects the conversations of the ServiceConversationsCounts member of the same name (answered: completed + transferred). In ListServiceConversations every selection is a real filter: offered lists every conversation except the refused callers. In ListServiceConversationsAggregations a selection that covers every offered conversation and names neither refused nor refusedLost is no filter: offered itself, any list holding offered, received with overflow, or answered with forwarded, abandoned, unanswered and unknown. Such a request is answered as the request without outcomes, from the daily rows where that one is, with every figure the same except refused and refusedLost, which are 0; with groupBy service, a service whose callers were all refused is left out, since none of its conversations is selected. A selection of refused alone, or of refused with refusedLost, is answered from the daily rows in the metrics reads that use them (without groupBy, groupBy service without a base, groupBy period except granularity hour), when no day of the window was stored before refused callers were counted apart: refused and refusedLost are counted, and every other figure is that of no conversation. A window holding an older day is read call by call. lost, overflow, received and refusedLost are judged over the whole call, whatever services the request names. SLOW PATH, except a selection the aggregations answer as no filter, and a selection of refused callers answered from the daily rows or, in the wait ladder, without any read (see ServiceConversationsGroupByWaitTime). _(maxItems=1000)_
    - _array of_ `ServiceConversationsOutcome`
  - `hourRange` — ServiceConversationsHourRange — A time-of-day window: from inclusive, to exclusive, both HH:MM (24-hour); to may be 24:00; from must be before to.
    - `from` — string **(required)** _(pattern=^([01]\d|2[0-3]):[0-5]\d$)_
    - `to` — string **(required)** _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
  - `daysOfWeek` — array — ISO weekdays to include, 1 = Monday to 7 = Sunday, judged on the queue entry time in the window's timezone. SLOW PATH.
    - _array of_ `number`
  - `waitSecondsRange` — ServiceConversationsSecondsRange — A right-closed band of seconds, as the ladders cut them: more than from and at most to, except that a band from 0 includes a zero value; to omitted means no upper bound.
    - `from` — number **(required)** _(min=0; max=216000)_
    - `to` — number _(min=1; max=216000)_
  - `talkAndHoldSecondsRange` — ServiceConversationsSecondsRange — A right-closed band of seconds, as the ladders cut them: more than from and at most to, except that a band from 0 includes a zero value; to omitted means no upper bound.
    - `from` — number **(required)** _(min=0; max=216000)_
    - `to` — number _(min=1; max=216000)_
  - `disconnectReasons` — array — Keep only the conversations with these disconnect reasons (ServiceConversation.disconnectReason); an empty string keeps the conversations without one. SLOW PATH. _(maxItems=1000)_
    - _array of_ `string`
  - `slaSeconds` — number — SLA threshold in seconds, the default for every service not named in serviceSlaSeconds. A multiple of 5 from 5 to 120; 20 when omitted. _(default=20; min=5; max=120)_
  - `serviceSlaSeconds` — array — Per-service SLA thresholds overriding slaSeconds for the services named. A duplicate serviceId is rejected with 400. _(maxItems=1000)_
    - _array of_ `ServiceSlaSeconds`
      - `serviceId` — string **(required)**
      - `slaSeconds` — number **(required)** — This service's SLA threshold, seconds; the same rules as filter.slaSeconds. _(min=5; max=120)_
- `conversationId` — string — Only the service conversations of this one conversation, by its id: with filter.entity call, the call's id (its session id, shared by all its flows, as in ServiceConversationCall.callId). A drill-down uses it to show every service a call went through. The filter still applies; a key lookup, however long the window.
- `cursor` — string — The previous page's nextCursor, passed back unchanged; omit it, or send it empty, for the first page. A malformed cursor is rejected with 400. _(maxLen=2048)_
- `limit` — number — Rows per page, 1 to 200; 50 when omitted. _(default=50; min=1; max=200)_

**`ListServiceConversationsResponseContent`**

_Fields every response over a window carries besides its figures. Figures lag the live system by up to about a minute._

- `timeZone` — string **(required)** — The IANA timezone the dates and buckets of this response are in: the PBX's own zone unless the request named one of the zones that PBX has stamped.
- `pbx` — string **(required)** — The PBX serial this response covers: from filter.pbx or from the caller's token.
- `toTime` — string — The cut of the last day this response applied: filter.date.toTime, HH:MM. Absent when the request sent none or 24:00 (the whole last day). A response without it to a request that sent a cut was answered over the whole last day by a version that does not know toTime: a client must not compare it with a cut period. _(pattern=^([01]\d|2[0-3]):[0-5]\d$)_
- `items` — array **(required)**
  - _array of_ `ServiceConversation`
    - `entity` — union **(required)** — What is specific to a kind of conversation. A client must tolerate a member it does not know.
      - _oneOf_ — exactly one of:
        - **`call`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
    - `serviceId` — string **(required)**
    - `serviceName` — string — The service's name as stored with the conversation. Absent when the PBX sent none.
    - `enteredAt` — string **(required)** — When the conversation joined the service's queue. _(format=date-time)_
    - `answeredAt` — string — When an agent answered. Absent when nobody did. _(format=date-time)_
    - `endedAt` — string **(required)** — When this conversation ended in the service. _(format=date-time)_
    - `waitMs` — number **(required)** — Time in the service's queue, from entering it to the answer or the exit. The call flow record calls this queueTime; its waitTime is the time in IVR.
    - `talkAndHoldMs` — number **(required)** — From the answer to the end, hold included; 0 when nobody answered. The call flow record's talkTime excludes hold.
    - `holdMs` — number — The part of talkAndHoldMs the caller spent on hold. Absent when nobody answered or the PBX did not send it.
    - `holdCount` — number — How many times the caller was put on hold. Absent when holdMs is.
    - `maxHoldMs` — number — The longest single hold. Absent when holdMs is.
    - `endedOnHold` — boolean — True when the caller hung up while on hold. False when the conversation left the service another way (a transfer, the agent hanging up), even with the caller on hold then. Absent when holdMs is.
    - `talkMs` — number — talkAndHoldMs minus holdMs: the talk without hold. Absent when holdMs is.
    - `durationMs` — number **(required)** — waitMs plus talkAndHoldMs.
    - `answered` — boolean **(required)** — True exactly when an agent of the service answered; an unknown row can have answered true.
    - `answeredBy` — ServiceConversationAgent — Who a service agent is: a user as a member of one service.
      - `id` — string **(required)** — The agent's id: the user as a member of this service.
      - `name` — string — The user's display name.
      - `userExtension` — string — The user's extension. An agent has no extension of its own; the same user has the same one in every service.
    - `agentsRung` — number **(required)** — How many different agents the service offered this conversation to.
    - `startPosition` — number — The place in line on joining, as the PBX sends it (1 = first).
    - `finalPosition` — number — The place in line when the wait ended, as the PBX sends it.
    - `outcome` — string **(required)** — completed | transferred | forwarded | refused | abandoned | unanswered | unknown. forwarded: sent on before anyone answered; an answered conversation that ended with the reason FORWARD is transferred. refused: the service refused the caller at the entry (reason JOINEMPTY or FULL). An open vocabulary: a client must tolerate a value not listed here.
    - `disconnectReason` — string — The reason the conversation left the service, as the PBX gave it on the END event, upper-cased: HANGUP, TRANSFER, FORWARD, PICKUP, TIMEOUT, EMPTY, EXITWITHKEY, JOINEMPTY, FULL, COMPATIBILITY, UNKNOWN. Absent when the END carried none.
    - `lost` — boolean — On abandoned, unanswered and refused rows: no later service conversation followed. Set on these rows only: true when this was the last service conversation of its conversation (lost; on a refused row, refusedLost), false when a later one followed (overflow on an abandoned or unanswered row).
    - `totalQueueWaitMs` — number **(required)** — The total queue wait: waitMs summed over every service conversation of the same conversation, services outside the filter included.
    - `serviceConversationsCount` — number **(required)** — How many service conversations the same conversation has, services outside the filter included.
- `nextCursor` — string — Cursor for the next page; absent on the last page.
- `scannedUntil` — string — How far a page read when its scan budget cut it: the enteredAt of the last conversation it read, whether or not the filter kept it. Such a page may hold fewer items than the limit, or none, and still carry a nextCursor; the next page goes on from there. Absent when the page was not cut. _(format=date-time)_

**`ListServiceUsersAggregationsRequestContent`**

- `filter` — ServiceUsersFilter **(required)** — What the ListServiceUsers operations are computed over: the kind of conversations, the period, the PBX, the users, the services and the two session timers.
  - `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
  - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day; toTime may end the last day early. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400. A period always starts at 00:00 of its first day, in the report's time zone; a start time within the first day is not supported. To report on part of a single day, use a one-day period with toTime.
    - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `toTime` — string — Time of day the last day (to) ends at, exclusive, HH:MM in timeZone; the days before it stay whole. In the service-conversation reports a conversation of the last day counts only when it entered the service's queue before this time, the moment the window's dates are judged on; in the ListServiceUsers operations the period ends at this time (ServiceUsersFilter.date). Lets a window that includes today be compared with the same span of an earlier one: Monday 00:00 to Thursday 10:15 of this week against the same of the previous week. Omitted or 24:00: the last day is whole. 00:00 is rejected with 400 (send the day before as to), and so is a one-day window whose hourRange starts at or after toTime, which could hold no conversation. In the service-conversation reports, SLOW PATH for the last day only: the earlier days are still answered from the daily rows. _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
    - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
  - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted. Required with a service or API-key token.
  - `extensions` — array **(required)** — The users, by extension, digits only; a repeated extension counts once. Up to 50 users, and a period longer than 31 days takes 10 users or fewer (see date). ListServiceUsersAggregations with figureGroups rings alone, with or without include talkStats, takes up to 200 users for a period of up to 31 days, and up to 50 for a longer one. More users than the request allows is rejected with 400 naming the limit. The backend checks the company and limits the services to those the requesting user may see (see serviceIds), not the users: the client sends the users that the requesting user may see. A client that offers the PBX's current users cannot offer a user deleted since. _(minItems=1; maxItems=200)_
    - _array of_ `string`
  - `serviceIds` — array — Services (call groups, queues) to include, by id. With a list, every figure and row comes from the listed services only: sessions, pauses, partial pauses and wrap-ups from the user's status changes in them, merged over them by the same rules as without a list, and the conversations and rings of them. Nothing of the user's other services is returned, except their talk when includeOtherServicesTalk asks for it. Figures cover only the listed services: a user paused in every listed service counts as fully paused, and leaving them all ends the session, even if the user continues elsewhere. includeOtherServicesTalk adds talk elsewhere as time only. Absent or empty: every service of the user. A requesting user who may see only some services (the queue permissions of the services reports) gets the same rule over the services they may see: a listed service they may not see is left out, never refused, and without a list the report covers every service they may see. With none they may see, the report holds no figure, row or event of any service; the one exception is the talk in other services when a list was sent with includeOtherServicesTalk, which then counts every service as time only. _(maxItems=1000)_
    - _array of_ `string`
  - `sessionConnectionRecoverySeconds` — number — Connection recovery window, seconds, 0 to 7200; 120 when omitted: how long the user's phone may lose its connection before the session ends. A connection lost for longer ends the session at the moment of the loss (connectionLost); one back in time does not interrupt it. The PBX learns that a phone is gone only when it fails to ring it, and a paused user is not rung, so a phone lost during a pause leaves no trace. _(default=120; min=0; max=7200)_
  - `sessionInactivitySeconds` — number — Inactivity timeout, seconds, 300 to 43200; 7200 when omitted: after this long without an event the session ends at its last event. Events are joining or leaving a service; becoming reachable, paused in every service, unavailable or leaving all services; an answered conversation and its end. A ring is not an event, nor is a change of the pause reason, nor going from available to partially paused or back. The session never ends this way during an answered conversation. So waiting without events is not session time once the timeout has passed: against products that count all available time, this gives less session and idle time and more sessions. A user on a phone that stays registered, who never pauses and answers no conversation in the period, has no session. A pause in every service longer than the timeout ends the session at the pause's start (pauseOverInactivityTimeout), and that pause counts nothing; a partial pause never ends a session. _(default=7200; min=300; max=43200)_
- `includeOtherServicesTalk` — boolean — A time figure option. With filter.serviceIds: also return ServiceUserTimeFigures.otherServicesTalkAndHoldMs, the user's talk in conversations of the services not listed, taken out of idle time. For a requesting user who may see only some services, the services not listed include those the user may not see. No effect without filter.serviceIds. Off when omitted.
- `include` — array — Parts to add to each user's row, computed in the same request: pauseReasons adds ServiceUserTimeFigures.pauseReasons; sessionDays adds ServiceUserTimeFigures.sessionDays, the first and last session of each day, computed from the sessions the time figures build; talkStats adds the talk and hold percentiles, shortConversations and quickTransfers to each row and to the totals. pauseReasons and sessionDays need the time figures and talkStats the ring figures (see figureGroups): asked without them, the request is rejected with 400. talkStats reads the same ring rows as the ring figures and adds some work to them; ask for it only when the page shows it. A server that does not know a value yet rejects the request with 400, so a client built against a newer contract must expect a 400 from an older server. Absent or empty: the rows without them.
  - _array of_ `ServiceUsersAggregationsInclude`
- `figureGroups` — array — Which figure groups to compute. rings: the figures counted from the user's rings, cheap: reads the ring rows only. time: the figures of the user's sessions, expensive: rebuilds every session of every listed user over the whole period. The time figures are the expensive part of this report: ask for rings alone when no time figure is shown, and for each part only what the page shows. Each is a group of ServiceUserFigures and ServiceUsersTotals (rings, time): a group not asked for is absent, a group returned is whole, so a missing figure is never shown as 0. include pauseReasons, include sessionDays and includeOtherServicesTalk need time, include talkStats needs rings: asked without it, the request is rejected with 400, not ignored. A server that does not know a value yet rejects the request with 400, so a client built against a newer contract must expect a 400 from an older server. Absent or empty: both. _(maxItems=2)_
  - _array of_ `ServiceUsersFigureGroup`
- `groupBy` — union — How ListServiceUsersAggregations splits the period, in the words of ListServiceConversationsAggregations.groupBy. Only period with granularity day is accepted today; any other value is rejected with 400.
  - _oneOf_ — exactly one of:
    - **`period`**
      - `period` — ServiceConversationsGroupByPeriod **(required)**
        - `granularity` — string **(required)** — Time-bucketing axis. WEEK is ISO-8601, Monday-start. HOUR and DAY_OF_WEEK are recurring buckets (hour of day, ISO day 1-7) over the whole window. _(enum: `hour`, `day`, `week`, `month`, `dayOfWeek`)_
- `shortConversationSeconds` — number — With include talkStats: an answered conversation with talk and hold under this many seconds is a short conversation (ServiceUserRingFigures.shortConversations). 1 to 600; 10 when omitted; anything else is rejected with 400. No effect without talkStats. _(default=10; min=1; max=600)_
- `quickTransferSeconds` — number — With include talkStats: a transferred conversation with talk and hold under this many seconds is a quick transfer (ServiceUserRingFigures.quickTransfers). 1 to 600; 30 when omitted; anything else is rejected with 400. No effect without talkStats. _(default=30; min=1; max=600)_
- `perUserMinimumAnswered` — number — The answered conversations a user needs to be counted in totals.perUser: a user with fewer is left out of every figure's statistics there except those of answered. 0 or more; 0 when omitted, every user; a negative value is rejected with 400. Needs the ring figures: above 0 without them, the request is rejected with 400. No effect with groupBy. A server that does not know this member ignores it and answers without perUser and without perUserMinimumAnswered, so an answer without the echoed perUserMinimumAnswered carries no perUser. _(default=0; min=0)_

**`ListServiceUsersAggregationsResponseContent`**

_Fields every response over a window carries besides its figures. Figures lag the live system by up to about a minute._

- `timeZone` — string **(required)** — The IANA timezone the dates and buckets of this response are in: the PBX's own zone unless the request named one of the zones that PBX has stamped.
- `pbx` — string **(required)** — The PBX serial this response covers: from filter.pbx or from the caller's token.
- `toTime` — string — The cut of the last day this response applied: filter.date.toTime, HH:MM. Absent when the request sent none or 24:00 (the whole last day). A response without it to a request that sent a cut was answered over the whole last day by a version that does not know toTime: a client must not compare it with a cut period. _(pattern=^([01]\d|2[0-3]):[0-5]\d$)_
- `sessionConnectionRecoverySeconds` — number **(required)** — The connection recovery window that applied, seconds: filter.sessionConnectionRecoverySeconds, or its default.
- `sessionInactivitySeconds` — number **(required)** — The inactivity timeout that applied, seconds: filter.sessionInactivitySeconds, or its default.
- `serviceIds` — array — filter.serviceIds as the request sent it, each once. Absent when the request listed none. For a requesting user who may see only some services, the report was computed from the listed services they may see (see ServiceUsersFilter.serviceIds); the list echoed is still the one sent.
  - _array of_ `string`
- `items` — array **(required)** — One row per user of the request, in the order of filter.extensions; a user with no activity in the period has a row of zeros.
  - _array of_ `ServiceUserFigures`
    - `userExtension` — string **(required)**
    - `rings` — ServiceUserRingFigures — The figures counted from a user's rings: the user's answered conversations and the rings the user did not answer, by the time the ring ended. Cheap: read from the ring rows only. In ServiceUsersTotals, the sums over the users, except the talk and hold percentiles, which are taken over the conversations of every user together (not a percentile of the users' figures), and the averages and rates, which divide the totals' own sums. A conversation without a reported hold time is left out of every hold figure; a hold of 0 counts as not held.
      - `answered` — number **(required)** — Conversations the user answered, by the time of the answer inside the period. A conversation whose end never reached the cloud is not stored at all, and is not counted. ListServiceUsersRings with figures answered and the same filter lists them.
      - `completed` — number **(required)** — Of answered, the conversations not handed on: answered - transferred. ListServiceUsersRings with figures completed and the same filter lists them.
      - `transferred` — number **(required)** — Of answered, the conversations that were handed on: those that ended with the disconnect reason TRANSFER or FORWARD. An answered conversation that ends with FORWARD is counted here: a forward exists only before the answer. ListServiceUsersRings with figures transferred and the same filter lists them.
      - `totalTalkAndHoldMs` — number **(required)** — Talk and hold time of the conversations counted in answered, each whole, from the answer to the end of the service conversation, hold included. Averages per conversation use this figure. Being whole, it does not add up with the time figures to sessionMs when a conversation crosses the period's start or end, or outlives its session; ServiceUserTimeFigures.talkAndHoldInSessionsMs is the part that does.
      - `ringsFailed` — number **(required)** — The user's rings that ended unanswered on the user's side, and those the service ended by giving up on the call (serviceTimedOut), by the time the ring ended. A conversation the user answered on a later ring of the same service visit still leaves its earlier unanswered rings in this count. A ring the user declined is in ringsRejected instead. A ring that ended within about a second of the caller hanging up can be counted as abandoned instead, and two rings in that second as one. ListServiceUsersRings with figures ringsFailed and the same filter lists these rings.
      - `ringsRejected` — number **(required)** — Rings the user declined, by the time the ring ended: the phone declined the ring or answered busy, also a busy the phone sent by its own setting while the user was on another call. A ring declined within about a second before the caller hung up is counted in ringsAbandoned instead, and one declined within about a second before the service gave up on the call in ringsFailed. ListServiceUsersRings with figures ringsRejected and the same filter lists these rings.
      - `ringsAnsweredElsewhere` — number **(required)** — Rings that ended because someone else answered the conversation (answeredElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsAnsweredElsewhere and the same filter lists these rings.
      - `ringsMovedElsewhere` — number **(required)** — Rings that ended because the conversation was transferred or forwarded elsewhere (movedElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsMovedElsewhere and the same filter lists these rings.
      - `ringsAbandoned` — number **(required)** — Rings that ended because the caller left the service (abandoned), by the time the ring ended. ListServiceUsersRings with figures ringsAbandoned and the same filter lists these rings.
      - `answeredLastRingMs` — number — Of answered, the length of the ring the user answered, summed: the stored length of each answered ring, from its start to its end, which for an answered ring is the answer. Only the rings counted in answeredLastRingCount; answeredLastRingMs / answeredLastRingCount is the average ring before an answer.
      - `answeredLastRingCount` — number **(required)** — Of answered, the conversations whose ring has a stored length: the rings answeredLastRingMs adds up. A ring has none when the PBX did not report when it started.
      - `answeredRingSumMs` — number — Of answered, every ring of the user for the conversation up to the answer, summed: the user's phone may have rung several times for the same conversation in the same service visit; this adds those rings up to the answer, the pauses between them not counted. Only the conversations counted in answeredRingCount; answeredRingSumMs / answeredRingCount is the average ring time before an answer, every ring counted. Equal to answeredLastRingMs for a user rung once per visit. The same idea as the queue report's answering-agent ring (ListServiceConversationsAggregations totalAnsweringAgentRingMs and avgAnsweringAgentRingMs), measured from different data.
      - `answeredRingCount` — number **(required)** — Of answered, the conversations whose ring sum is stored: the ones answeredRingSumMs adds up. It is not stored when one of the user's rings for that visit has no stored length (see answeredLastRingCount).
      - `totalHoldMs` — number — Of answered, the hold time of the conversations counted in conversationsWithHoldData, summed: the time the customer was on hold from the answer to the end of the service conversation, as ListServiceConversationsAggregations counts the same conversations' totalHoldMs. Part of totalTalkAndHoldMs. totalHoldMs / heldConversations is the average hold of a held conversation; totalHoldMs / conversationsWithHoldData the average over the conversations with hold data.
      - `conversationsWithHoldData` — number **(required)** — Of answered, the conversations for which the PBX reported a hold time, 0 included: the base of the hold figures. None is reported when the user answered the conversation again later in the same service visit (only the first answer carries it).
      - `heldConversations` — number **(required)** — Of conversationsWithHoldData, those put on hold at least once.
      - `totalTalkMs` — number — Of answered, the talk time without hold (talk and hold minus hold) of the conversations counted in conversationsWithHoldData, summed. totalTalkMs / conversationsWithHoldData is the average talk without hold. Short conversations and quick transfers still measure talk and hold.
      - `ringsMissed` — number **(required)** — ringsFailed + ringsRejected: the user's missed rings, those that ended unanswered on the user's side, those the service ended by giving up on the call (serviceTimedOut) and those the user declined. The rings someone else ended (ringsAnsweredElsewhere, ringsMovedElsewhere, ringsAbandoned) are not the user's and are not in it. In the totals, the sum over the users.
      - `avgHoldMs` — number — Average hold time per conversation put on hold: totalHoldMs / heldConversations. It leaves out the conversations never put on hold. _(format=double)_
      - `avgHoldPerAnsweredMs` — number — Average hold time per answered conversation: totalHoldMs / conversationsWithHoldData. Conversations never put on hold count with 0. _(format=double)_
      - `heldRate` — number — heldConversations / conversationsWithHoldData: the share of the answered conversations with hold data that were put on hold; 0 to 1. _(format=double)_
      - `avgTalkMs` — number — Average talk time without hold per answered conversation: totalTalkMs / conversationsWithHoldData. _(format=double)_
      - `avgAnsweredLastRingMs` — number — Average length of the ring the user answered: answeredLastRingMs / answeredLastRingCount. _(format=double)_
      - `avgAnsweredRingSumMs` — number — Average of the user's rings for a conversation up to the answer, every ring counted: answeredRingSumMs / answeredRingCount. _(format=double)_
      - `ringsAnsweredRate` — number — answered / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user answered; 0 to 1. Over rings, unlike the queue report's answeredRate, which is over service conversations. _(format=double)_
      - `ringsRejectedRate` — number — ringsRejected / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user declined, over the same denominator as ringsAnsweredRate; 0 to 1. In the totals, the totals' own ringsRejected over their own denominator, never an average of the users' rates; also per period. _(format=double)_
      - `transferRate` — number — transferred / answered: the share of the answered conversations that were handed on; 0 to 1. In the totals, the totals' own transferred over their own answered; also per period. _(format=double)_
      - `avgTalkAndHoldMs` — number — Average talk and hold time per answered conversation, each whole as in totalTalkAndHoldMs: totalTalkAndHoldMs / answered. In the totals, the totals' own sums; also per period. _(format=double)_
      - `medianTalkAndHoldMs` — number — Present when the request's include has talkStats: the median talk and hold time of the conversations counted in answered, each whole as in totalTalkAndHoldMs, interpolated between the two middle ones and rounded to the millisecond.
      - `p90TalkAndHoldMs` — number — Present when the request's include has talkStats: the 90th percentile of the same talk and hold times, interpolated and rounded as medianTalkAndHoldMs.
      - `maxTalkAndHoldMs` — number — Present when the request's include has talkStats: the longest of the same talk and hold times.
      - `shortConversations` — number — Present when the request's include has talkStats: of answered, the conversations with talk and hold under shortConversationSeconds. A transferred conversation under both thresholds counts here and in quickTransfers. ListServiceUsersRings with figures shortConversations, the same threshold and the same filter lists them.
      - `quickTransfers` — number — Present when the request's include has talkStats: of transferred, the conversations with talk and hold under quickTransferSeconds; exactly the threshold is not under it. A conversation under both thresholds counts here and in shortConversations. ListServiceUsersRings with figures quickTransfers, the same threshold and the same filter lists them.
      - `shortConversationRate` — number — Present when the request's include has talkStats: shortConversations / answered, the share of the answered conversations that were short, for the shortConversationSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_
      - `quickTransferRate` — number — Present when the request's include has talkStats: quickTransfers / transferred, the share of the transferred conversations that were quick, for the quickTransferSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_
    - `time` — ServiceUserTimeFigures — The figures of a user's sessions, computed on each request from the user's status changes with the two session timers of the filter. Inside the sessions each moment is counted once, in this order: talk and hold, wrap-up, pause, partial pause, talk in other services (when asked for), idle. A moment of a pause that overlaps a conversation is talk, not pause; counts are not changed by this.
      - `sessions` — number **(required)** — Sessions with time inside the period. A session of no length is not counted.
      - `sessionMs` — number **(required)** — Time in session inside the period. Sessions are per user, whatever the number of services, so they never overlap. See filter.sessionInactivitySeconds for what keeps a session open.
      - `inactiveMs` — number **(required)** — Time of the period outside the user's sessions: the period's length, up to now for a period that has not ended, minus sessionMs.
      - `pauses` — number **(required)** — Stretches during which the user was paused in every service, inside a session; a change of the pause reason does not split a stretch, except the end of a wrap-up. A stretch that began as a wrap-up is not a pause: it is wrap-up time while the wrap-up reason holds, and a pause set during the wrap-up is a pause of its own from the wrap-up's end, under its reason.
      - `pauseMs` — number **(required)** — Time paused in every service, inside sessions, all reasons together, wrap-up excluded and the moments of a conversation excluded. A pause longer than the inactivity timeout ends the session at its start and counts nothing.
      - `partialPauseMs` — number **(required)** — Time partially paused, inside sessions: paused in some services, with the phone available in the others. Wrap-up and conversation moments excluded: a wrap-up in one service of a user in several is wrap-up time.
      - `wrapUpMs` — number **(required)** — Time a service of the user was paused with the PBX's wrap-up reason, inside sessions, counted once where wrap-ups in several services overlap, conversation moments excluded. Not pause time, also for a user in one service, whom a wrap-up pauses fully. A pause whose reason was typed by hand as "Wrap-up time" counts here too.
      - `wrapUps` — number **(required)** — Wrap-ups with time inside a session in the period: the stretches in which a service of the user was paused with the PBX's wrap-up reason, wrap-ups in several services that overlap counted once. A wrap-up set by hand, and the wrap-up of a conversation answered before the period, count too. A wrap-up longer than the inactivity timeout that pauses the user in every service ends the session at its start: it is on the timeline and counts nothing here.
      - `talkAndHoldInSessionsMs` — number **(required)** — The moments of talk and hold inside the user's sessions and the period: ServiceUserRingFigures.totalTalkAndHoldMs cut to both, so computed from the rings and the sessions together. The part of a conversation after its session ended is in no session and not here. With wrapUpMs, pauseMs, partialPauseMs, otherServicesTalkAndHoldMs and idleMs it adds up to sessionMs.
      - `otherServicesTalkAndHoldMs` — number — Present when the request set includeOtherServicesTalk: the moments inside the sessions and the period in which the user talked in an answered conversation of a service outside filter.serviceIds, taken out of idleMs. A moment that is talk in a listed service, wrap-up, pause or partial pause counts there instead. 0 without filter.serviceIds.
      - `idleMs` — number **(required)** — Session time in which the user was in none of the states above.
      - `avgWrapUpMs` — number — Average wrap-up: wrapUpMs / wrapUps. Present with the time figures; not per period. _(format=double)_
      - `avgHandleMs` — number — Average handle time per answered conversation: talk and hold plus wrap-up, over answered: (ServiceUserRingFigures.totalTalkAndHoldMs + wrapUpMs) / ServiceUserRingFigures.answered. Present when both the ring and the time figures are asked; not per period. _(format=double)_
      - `occupancyRate` — number — Occupancy: (talkAndHoldInSessionsMs + wrapUpMs) / (sessionMs - pauseMs), the share of the session time outside full pauses that the user spent in talk and hold or in wrap-up; 0 to 1. talkAndHoldInSessionsMs is the talk and hold inside the sessions, not the whole conversations of ServiceUserRingFigures.totalTalkAndHoldMs. Present with the time figures; not per period. Absent when sessionMs - pauseMs is 0 or less. _(format=double)_
      - `pauseReasons` — array — Present when the request's include has pauseReasons: the user's pauses per pause reason, as ListServiceUsersPauses returns them without the messages, by reason; an empty list for a user without a pause. Their pauses and pauseMs add up to the user's pauses and pauseMs.
        - _(nesting depth limit — see `ServiceUserPauseReasonFigures` in the Schemas appendix)_
      - `sessionDays` — array — Present when the request's include has sessionDays: the user's first and last session of each day with session time inside the period, in day order; a day without session time has no entry, and a user without a session gets an empty list. Each day is cut as a one-day period: a session over midnight is on both days, so the days' sessions can add up to more than sessions. With lookBackInconclusive true, the user's first session in the period may have begun before the period, earlier than the activity the reports read, unless between that activity and the session's start the user left every service, lost the connection for longer than the connection recovery window, or went without an event for longer than the inactivity timeout. Such a session's start is not known, and firstSessionStartedAt is absent on each day it is the first session of. The start of every later session is known.
        - _(nesting depth limit — see `ServiceUserSessionDay` in the Schemas appendix)_
      - `lookBackInconclusive` — boolean **(required)** — True when the activity read before the period shows neither a session start nor a session end: a session open at the period's start may have begun earlier than the reports read, and its start is then missed.
    - `buckets` — array — Present with groupBy: the user's ring figures per period, one bucket for every period of the request's window in time order, a period without a ring with zero counts.
      - _array of_ `ServiceUsersBucket`
        - _(nesting depth limit — see `ServiceUsersBucket` in the Schemas appendix)_
- `totals` — ServiceUsersTotals **(required)** — Totals over the users of the request only, not over every user of the PBX or of the client's selection: a client that pages its users gets the totals of one page. The groups follow ServiceUserFigures: a group is present when the users' rows carry it.
  - `users` — number **(required)** — How many users the request named, each extension once.
  - `rings` — ServiceUserRingFigures — The figures counted from a user's rings: the user's answered conversations and the rings the user did not answer, by the time the ring ended. Cheap: read from the ring rows only. In ServiceUsersTotals, the sums over the users, except the talk and hold percentiles, which are taken over the conversations of every user together (not a percentile of the users' figures), and the averages and rates, which divide the totals' own sums. A conversation without a reported hold time is left out of every hold figure; a hold of 0 counts as not held.
    - `answered` — number **(required)** — Conversations the user answered, by the time of the answer inside the period. A conversation whose end never reached the cloud is not stored at all, and is not counted. ListServiceUsersRings with figures answered and the same filter lists them.
    - `completed` — number **(required)** — Of answered, the conversations not handed on: answered - transferred. ListServiceUsersRings with figures completed and the same filter lists them.
    - `transferred` — number **(required)** — Of answered, the conversations that were handed on: those that ended with the disconnect reason TRANSFER or FORWARD. An answered conversation that ends with FORWARD is counted here: a forward exists only before the answer. ListServiceUsersRings with figures transferred and the same filter lists them.
    - `totalTalkAndHoldMs` — number **(required)** — Talk and hold time of the conversations counted in answered, each whole, from the answer to the end of the service conversation, hold included. Averages per conversation use this figure. Being whole, it does not add up with the time figures to sessionMs when a conversation crosses the period's start or end, or outlives its session; ServiceUserTimeFigures.talkAndHoldInSessionsMs is the part that does.
    - `ringsFailed` — number **(required)** — The user's rings that ended unanswered on the user's side, and those the service ended by giving up on the call (serviceTimedOut), by the time the ring ended. A conversation the user answered on a later ring of the same service visit still leaves its earlier unanswered rings in this count. A ring the user declined is in ringsRejected instead. A ring that ended within about a second of the caller hanging up can be counted as abandoned instead, and two rings in that second as one. ListServiceUsersRings with figures ringsFailed and the same filter lists these rings.
    - `ringsRejected` — number **(required)** — Rings the user declined, by the time the ring ended: the phone declined the ring or answered busy, also a busy the phone sent by its own setting while the user was on another call. A ring declined within about a second before the caller hung up is counted in ringsAbandoned instead, and one declined within about a second before the service gave up on the call in ringsFailed. ListServiceUsersRings with figures ringsRejected and the same filter lists these rings.
    - `ringsAnsweredElsewhere` — number **(required)** — Rings that ended because someone else answered the conversation (answeredElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsAnsweredElsewhere and the same filter lists these rings.
    - `ringsMovedElsewhere` — number **(required)** — Rings that ended because the conversation was transferred or forwarded elsewhere (movedElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsMovedElsewhere and the same filter lists these rings.
    - `ringsAbandoned` — number **(required)** — Rings that ended because the caller left the service (abandoned), by the time the ring ended. ListServiceUsersRings with figures ringsAbandoned and the same filter lists these rings.
    - `answeredLastRingMs` — number — Of answered, the length of the ring the user answered, summed: the stored length of each answered ring, from its start to its end, which for an answered ring is the answer. Only the rings counted in answeredLastRingCount; answeredLastRingMs / answeredLastRingCount is the average ring before an answer.
    - `answeredLastRingCount` — number **(required)** — Of answered, the conversations whose ring has a stored length: the rings answeredLastRingMs adds up. A ring has none when the PBX did not report when it started.
    - `answeredRingSumMs` — number — Of answered, every ring of the user for the conversation up to the answer, summed: the user's phone may have rung several times for the same conversation in the same service visit; this adds those rings up to the answer, the pauses between them not counted. Only the conversations counted in answeredRingCount; answeredRingSumMs / answeredRingCount is the average ring time before an answer, every ring counted. Equal to answeredLastRingMs for a user rung once per visit. The same idea as the queue report's answering-agent ring (ListServiceConversationsAggregations totalAnsweringAgentRingMs and avgAnsweringAgentRingMs), measured from different data.
    - `answeredRingCount` — number **(required)** — Of answered, the conversations whose ring sum is stored: the ones answeredRingSumMs adds up. It is not stored when one of the user's rings for that visit has no stored length (see answeredLastRingCount).
    - `totalHoldMs` — number — Of answered, the hold time of the conversations counted in conversationsWithHoldData, summed: the time the customer was on hold from the answer to the end of the service conversation, as ListServiceConversationsAggregations counts the same conversations' totalHoldMs. Part of totalTalkAndHoldMs. totalHoldMs / heldConversations is the average hold of a held conversation; totalHoldMs / conversationsWithHoldData the average over the conversations with hold data.
    - `conversationsWithHoldData` — number **(required)** — Of answered, the conversations for which the PBX reported a hold time, 0 included: the base of the hold figures. None is reported when the user answered the conversation again later in the same service visit (only the first answer carries it).
    - `heldConversations` — number **(required)** — Of conversationsWithHoldData, those put on hold at least once.
    - `totalTalkMs` — number — Of answered, the talk time without hold (talk and hold minus hold) of the conversations counted in conversationsWithHoldData, summed. totalTalkMs / conversationsWithHoldData is the average talk without hold. Short conversations and quick transfers still measure talk and hold.
    - `ringsMissed` — number **(required)** — ringsFailed + ringsRejected: the user's missed rings, those that ended unanswered on the user's side, those the service ended by giving up on the call (serviceTimedOut) and those the user declined. The rings someone else ended (ringsAnsweredElsewhere, ringsMovedElsewhere, ringsAbandoned) are not the user's and are not in it. In the totals, the sum over the users.
    - `avgHoldMs` — number — Average hold time per conversation put on hold: totalHoldMs / heldConversations. It leaves out the conversations never put on hold. _(format=double)_
    - `avgHoldPerAnsweredMs` — number — Average hold time per answered conversation: totalHoldMs / conversationsWithHoldData. Conversations never put on hold count with 0. _(format=double)_
    - `heldRate` — number — heldConversations / conversationsWithHoldData: the share of the answered conversations with hold data that were put on hold; 0 to 1. _(format=double)_
    - `avgTalkMs` — number — Average talk time without hold per answered conversation: totalTalkMs / conversationsWithHoldData. _(format=double)_
    - `avgAnsweredLastRingMs` — number — Average length of the ring the user answered: answeredLastRingMs / answeredLastRingCount. _(format=double)_
    - `avgAnsweredRingSumMs` — number — Average of the user's rings for a conversation up to the answer, every ring counted: answeredRingSumMs / answeredRingCount. _(format=double)_
    - `ringsAnsweredRate` — number — answered / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user answered; 0 to 1. Over rings, unlike the queue report's answeredRate, which is over service conversations. _(format=double)_
    - `ringsRejectedRate` — number — ringsRejected / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user declined, over the same denominator as ringsAnsweredRate; 0 to 1. In the totals, the totals' own ringsRejected over their own denominator, never an average of the users' rates; also per period. _(format=double)_
    - `transferRate` — number — transferred / answered: the share of the answered conversations that were handed on; 0 to 1. In the totals, the totals' own transferred over their own answered; also per period. _(format=double)_
    - `avgTalkAndHoldMs` — number — Average talk and hold time per answered conversation, each whole as in totalTalkAndHoldMs: totalTalkAndHoldMs / answered. In the totals, the totals' own sums; also per period. _(format=double)_
    - `medianTalkAndHoldMs` — number — Present when the request's include has talkStats: the median talk and hold time of the conversations counted in answered, each whole as in totalTalkAndHoldMs, interpolated between the two middle ones and rounded to the millisecond.
    - `p90TalkAndHoldMs` — number — Present when the request's include has talkStats: the 90th percentile of the same talk and hold times, interpolated and rounded as medianTalkAndHoldMs.
    - `maxTalkAndHoldMs` — number — Present when the request's include has talkStats: the longest of the same talk and hold times.
    - `shortConversations` — number — Present when the request's include has talkStats: of answered, the conversations with talk and hold under shortConversationSeconds. A transferred conversation under both thresholds counts here and in quickTransfers. ListServiceUsersRings with figures shortConversations, the same threshold and the same filter lists them.
    - `quickTransfers` — number — Present when the request's include has talkStats: of transferred, the conversations with talk and hold under quickTransferSeconds; exactly the threshold is not under it. A conversation under both thresholds counts here and in shortConversations. ListServiceUsersRings with figures quickTransfers, the same threshold and the same filter lists them.
    - `shortConversationRate` — number — Present when the request's include has talkStats: shortConversations / answered, the share of the answered conversations that were short, for the shortConversationSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_
    - `quickTransferRate` — number — Present when the request's include has talkStats: quickTransfers / transferred, the share of the transferred conversations that were quick, for the quickTransferSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_
  - `time` — ServiceUsersTimeTotals — The time figures over the users of the request: sums of ServiceUserTimeFigures, and the extremes of the sessions.
    - `usersWithSession` — number **(required)** — Of the users, those with a session in the period.
    - `sessions` — number **(required)**
    - `sessionMs` — number **(required)**
    - `inactiveMs` — number **(required)**
    - `pauses` — number **(required)**
    - `pauseMs` — number **(required)**
    - `partialPauseMs` — number **(required)**
    - `wrapUpMs` — number **(required)**
    - `wrapUps` — number **(required)**
    - `talkAndHoldInSessionsMs` — number **(required)**
    - `otherServicesTalkAndHoldMs` — number — Present when the request set includeOtherServicesTalk.
    - `idleMs` — number **(required)**
    - `avgWrapUpMs` — number — Average wrap-up over the users: the totals' own wrapUpMs / wrapUps, never an average of the users' averages. Not per period. _(format=double)_
    - `avgHandleMs` — number — Average handle time per answered conversation: talk and hold plus wrap-up, over answered: (ServiceUsersTotals.rings.totalTalkAndHoldMs + wrapUpMs) / ServiceUsersTotals.rings.answered. Present when both the ring and the time figures are asked; not per period. _(format=double)_
    - `occupancyRate` — number — Occupancy: (talkAndHoldInSessionsMs + wrapUpMs) / (sessionMs - pauseMs), the share of the users' session time outside full pauses that they spent in talk and hold or in wrap-up, over the users of the request; 0 to 1. talkAndHoldInSessionsMs is the talk and hold inside the sessions, not the whole conversations of ServiceUserRingFigures.totalTalkAndHoldMs. Present with the time figures; not per period. Absent when sessionMs - pauseMs is 0 or less. _(format=double)_
    - `shortestSessionMs` — number — The shortest single session, its part inside the period.
    - `longestSessionMs` — number — The longest single session, its part inside the period.
    - `smallestUserSessionMs` — number — The smallest per-user sessionMs, over the users with a session.
    - `largestUserSessionMs` — number — The largest per-user sessionMs, over the users with a session.
  - `buckets` — array — Present with groupBy: the ring figures of every user per period, summed as rings is.
    - _array of_ `ServiceUsersBucket`
      - `key` — string **(required)** — The period key: YYYY-MM-DD for granularity day, in the response's timeZone.
      - `group` — union **(required)** — What a bucket is: the member is the one of the request's groupBy.
        - _(nesting depth limit — see `ServiceUsersBucketGroup` in the Schemas appendix)_
      - `rings` — ServiceUserRingFigures **(required)** — The figures counted from a user's rings: the user's answered conversations and the rings the user did not answer, by the time the ring ended. Cheap: read from the ring rows only. In ServiceUsersTotals, the sums over the users, except the talk and hold percentiles, which are taken over the conversations of every user together (not a percentile of the users' figures), and the averages and rates, which divide the totals' own sums. A conversation without a reported hold time is left out of every hold figure; a hold of 0 counts as not held.
        - _(nesting depth limit — see `ServiceUserRingFigures` in the Schemas appendix)_
  - `perUser` — ServiceUsersPerUserStatistics — The spread of the users' own figures over the users of the request. A figure is counted over the users that have it, a rate or an average being absent for a user with nothing to divide by, and whose answered is at least the response's perUserMinimumAnswered; answered itself is counted over every user of the request. A user whose conversations have hold data and none was put on hold has no avgHoldMs, and counts as 0 in it. A figure of a group the request did not compute is absent, as are quickTransferRate and shortConversationRate without include talkStats.
    - `users` — ServiceUsersPerUserCounts **(required)** — How many users a figure's statistics are over, each named as in ServiceUsersPerUserFigures.
      - `answered` — number
      - `ringsMissed` — number
      - `ringsAnsweredRate` — number
      - `ringsRejectedRate` — number
      - `transferRate` — number
      - `quickTransferRate` — number
      - `shortConversationRate` — number
      - `avgAnsweredRingSumMs` — number
      - `avgTalkMs` — number
      - `avgHoldMs` — number
      - `avgWrapUpMs` — number
    - `smallest` — ServiceUsersPerUserFigures **(required)** — One statistic of the users' own figures, each named as in ServiceUserRingFigures and ServiceUserTimeFigures. Each is a value of the users' own figures or between two of them, not rounded.
      - `answered` — number _(format=double)_
      - `ringsMissed` — number _(format=double)_
      - `ringsAnsweredRate` — number _(format=double)_
      - `ringsRejectedRate` — number _(format=double)_
      - `transferRate` — number _(format=double)_
      - `quickTransferRate` — number _(format=double)_
      - `shortConversationRate` — number _(format=double)_
      - `avgAnsweredRingSumMs` — number _(format=double)_
      - `avgTalkMs` — number _(format=double)_
      - `avgHoldMs` — number _(format=double)_
      - `avgWrapUpMs` — number _(format=double)_
    - `p25` — ServiceUsersPerUserFigures **(required)** — One statistic of the users' own figures, each named as in ServiceUserRingFigures and ServiceUserTimeFigures. Each is a value of the users' own figures or between two of them, not rounded.
      - `answered` — number _(format=double)_
      - `ringsMissed` — number _(format=double)_
      - `ringsAnsweredRate` — number _(format=double)_
      - `ringsRejectedRate` — number _(format=double)_
      - `transferRate` — number _(format=double)_
      - `quickTransferRate` — number _(format=double)_
      - `shortConversationRate` — number _(format=double)_
      - `avgAnsweredRingSumMs` — number _(format=double)_
      - `avgTalkMs` — number _(format=double)_
      - `avgHoldMs` — number _(format=double)_
      - `avgWrapUpMs` — number _(format=double)_
    - `median` — ServiceUsersPerUserFigures **(required)** — One statistic of the users' own figures, each named as in ServiceUserRingFigures and ServiceUserTimeFigures. Each is a value of the users' own figures or between two of them, not rounded.
      - `answered` — number _(format=double)_
      - `ringsMissed` — number _(format=double)_
      - `ringsAnsweredRate` — number _(format=double)_
      - `ringsRejectedRate` — number _(format=double)_
      - `transferRate` — number _(format=double)_
      - `quickTransferRate` — number _(format=double)_
      - `shortConversationRate` — number _(format=double)_
      - `avgAnsweredRingSumMs` — number _(format=double)_
      - `avgTalkMs` — number _(format=double)_
      - `avgHoldMs` — number _(format=double)_
      - `avgWrapUpMs` — number _(format=double)_
    - `p75` — ServiceUsersPerUserFigures **(required)** — One statistic of the users' own figures, each named as in ServiceUserRingFigures and ServiceUserTimeFigures. Each is a value of the users' own figures or between two of them, not rounded.
      - `answered` — number _(format=double)_
      - `ringsMissed` — number _(format=double)_
      - `ringsAnsweredRate` — number _(format=double)_
      - `ringsRejectedRate` — number _(format=double)_
      - `transferRate` — number _(format=double)_
      - `quickTransferRate` — number _(format=double)_
      - `shortConversationRate` — number _(format=double)_
      - `avgAnsweredRingSumMs` — number _(format=double)_
      - `avgTalkMs` — number _(format=double)_
      - `avgHoldMs` — number _(format=double)_
      - `avgWrapUpMs` — number _(format=double)_
    - `largest` — ServiceUsersPerUserFigures **(required)** — One statistic of the users' own figures, each named as in ServiceUserRingFigures and ServiceUserTimeFigures. Each is a value of the users' own figures or between two of them, not rounded.
      - `answered` — number _(format=double)_
      - `ringsMissed` — number _(format=double)_
      - `ringsAnsweredRate` — number _(format=double)_
      - `ringsRejectedRate` — number _(format=double)_
      - `transferRate` — number _(format=double)_
      - `quickTransferRate` — number _(format=double)_
      - `shortConversationRate` — number _(format=double)_
      - `avgAnsweredRingSumMs` — number _(format=double)_
      - `avgTalkMs` — number _(format=double)_
      - `avgHoldMs` — number _(format=double)_
      - `avgWrapUpMs` — number _(format=double)_
- `figureGroups` — array **(required)** — The figure groups computed: the request's figureGroups, each once, or rings and time when it was absent or empty.
  - _array of_ `ServiceUsersFigureGroup`
- `groupBy` — union — How ListServiceUsersAggregations splits the period, in the words of ListServiceConversationsAggregations.groupBy. Only period with granularity day is accepted today; any other value is rejected with 400.
  - _oneOf_ — exactly one of:
    - **`period`**
      - `period` — ServiceConversationsGroupByPeriod **(required)**
        - `granularity` — string **(required)** — Time-bucketing axis. WEEK is ISO-8601, Monday-start. HOUR and DAY_OF_WEEK are recurring buckets (hour of day, ISO day 1-7) over the whole window. _(enum: `hour`, `day`, `week`, `month`, `dayOfWeek`)_
- `shortConversationSeconds` — number — Present when the request's include has talkStats: the short-conversation threshold that applied, seconds: shortConversationSeconds, or its default.
- `quickTransferSeconds` — number — Present when the request's include has talkStats: the quick-transfer threshold that applied, seconds: quickTransferSeconds, or its default.
- `perUserMinimumAnswered` — number — Present with totals.perUser: the minimum of answered conversations that applied: perUserMinimumAnswered, or its default.

**`ListServiceUsersEventsRequestContent`**

- `filter` — ServiceUsersFilter **(required)** — What the ListServiceUsers operations are computed over: the kind of conversations, the period, the PBX, the users, the services and the two session timers.
  - `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
  - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day; toTime may end the last day early. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400. A period always starts at 00:00 of its first day, in the report's time zone; a start time within the first day is not supported. To report on part of a single day, use a one-day period with toTime.
    - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `toTime` — string — Time of day the last day (to) ends at, exclusive, HH:MM in timeZone; the days before it stay whole. In the service-conversation reports a conversation of the last day counts only when it entered the service's queue before this time, the moment the window's dates are judged on; in the ListServiceUsers operations the period ends at this time (ServiceUsersFilter.date). Lets a window that includes today be compared with the same span of an earlier one: Monday 00:00 to Thursday 10:15 of this week against the same of the previous week. Omitted or 24:00: the last day is whole. 00:00 is rejected with 400 (send the day before as to), and so is a one-day window whose hourRange starts at or after toTime, which could hold no conversation. In the service-conversation reports, SLOW PATH for the last day only: the earlier days are still answered from the daily rows. _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
    - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
  - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted. Required with a service or API-key token.
  - `extensions` — array **(required)** — The users, by extension, digits only; a repeated extension counts once. Up to 50 users, and a period longer than 31 days takes 10 users or fewer (see date). ListServiceUsersAggregations with figureGroups rings alone, with or without include talkStats, takes up to 200 users for a period of up to 31 days, and up to 50 for a longer one. More users than the request allows is rejected with 400 naming the limit. The backend checks the company and limits the services to those the requesting user may see (see serviceIds), not the users: the client sends the users that the requesting user may see. A client that offers the PBX's current users cannot offer a user deleted since. _(minItems=1; maxItems=200)_
    - _array of_ `string`
  - `serviceIds` — array — Services (call groups, queues) to include, by id. With a list, every figure and row comes from the listed services only: sessions, pauses, partial pauses and wrap-ups from the user's status changes in them, merged over them by the same rules as without a list, and the conversations and rings of them. Nothing of the user's other services is returned, except their talk when includeOtherServicesTalk asks for it. Figures cover only the listed services: a user paused in every listed service counts as fully paused, and leaving them all ends the session, even if the user continues elsewhere. includeOtherServicesTalk adds talk elsewhere as time only. Absent or empty: every service of the user. A requesting user who may see only some services (the queue permissions of the services reports) gets the same rule over the services they may see: a listed service they may not see is left out, never refused, and without a list the report covers every service they may see. With none they may see, the report holds no figure, row or event of any service; the one exception is the talk in other services when a list was sent with includeOtherServicesTalk, which then counts every service as time only. _(maxItems=1000)_
    - _array of_ `string`
  - `sessionConnectionRecoverySeconds` — number — Connection recovery window, seconds, 0 to 7200; 120 when omitted: how long the user's phone may lose its connection before the session ends. A connection lost for longer ends the session at the moment of the loss (connectionLost); one back in time does not interrupt it. The PBX learns that a phone is gone only when it fails to ring it, and a paused user is not rung, so a phone lost during a pause leaves no trace. _(default=120; min=0; max=7200)_
  - `sessionInactivitySeconds` — number — Inactivity timeout, seconds, 300 to 43200; 7200 when omitted: after this long without an event the session ends at its last event. Events are joining or leaving a service; becoming reachable, paused in every service, unavailable or leaving all services; an answered conversation and its end. A ring is not an event, nor is a change of the pause reason, nor going from available to partially paused or back. The session never ends this way during an answered conversation. So waiting without events is not session time once the timeout has passed: against products that count all available time, this gives less session and idle time and more sessions. A user on a phone that stays registered, who never pauses and answers no conversation in the period, has no session. A pause in every service longer than the timeout ends the session at the pause's start (pauseOverInactivityTimeout), and that pause counts nothing; a partial pause never ends a session. _(default=7200; min=300; max=43200)_
- `order` — object
- `includeOtherServicesTalk` — boolean — With filter.serviceIds: also list otherServicesTalkStart and otherServicesTalkEnd, the user's talk in conversations of the services not listed, without caller or service. For a requesting user who may see only some services, the services not listed include those the user may not see. No effect without filter.serviceIds. Off when omitted.
- `ringOutcomes` — array — Keep only the rings and conversations whose ring ended with one of these outcomes (ServiceUserRingOutcome: answered, answeredElsewhere, failed, serviceTimedOut, rejected, movedElsewhere, abandoned); answered keeps the conversations the user answered. Every other kind of event stays. Absent or empty: every ring and conversation. _(maxItems=7)_
  - _array of_ `ServiceUserRingOutcome`
- `cursor` — string — The previous page's nextCursor, passed back unchanged with the same filter and order; omit it, or send it empty, for the first page. A malformed cursor is rejected with 400. _(maxLen=2048)_
- `limit` — number — Rows per page, 1 to 200; 50 when omitted. Every page is computed from the whole requested period, so a small page is not cheaper than a large one. _(default=50; min=1; max=200)_

**`ListServiceUsersEventsResponseContent`**

_Fields every response over a window carries besides its figures. Figures lag the live system by up to about a minute._

- `timeZone` — string **(required)** — The IANA timezone the dates and buckets of this response are in: the PBX's own zone unless the request named one of the zones that PBX has stamped.
- `pbx` — string **(required)** — The PBX serial this response covers: from filter.pbx or from the caller's token.
- `toTime` — string — The cut of the last day this response applied: filter.date.toTime, HH:MM. Absent when the request sent none or 24:00 (the whole last day). A response without it to a request that sent a cut was answered over the whole last day by a version that does not know toTime: a client must not compare it with a cut period. _(pattern=^([01]\d|2[0-3]):[0-5]\d$)_
- `sessionConnectionRecoverySeconds` — number **(required)** — The connection recovery window that applied, seconds: filter.sessionConnectionRecoverySeconds, or its default.
- `sessionInactivitySeconds` — number **(required)** — The inactivity timeout that applied, seconds: filter.sessionInactivitySeconds, or its default.
- `serviceIds` — array — filter.serviceIds as the request sent it, each once. Absent when the request listed none. For a requesting user who may see only some services, the report was computed from the listed services they may see (see ServiceUsersFilter.serviceIds); the list echoed is still the one sent.
  - _array of_ `string`
- `items` — array **(required)**
  - _array of_ `ServiceUserEvent`
    - `time` — string **(required)** — When it happened. A session or a pause that began before the period starts at the period's start here; one still going at the period's end has no end event. _(format=date-time)_
    - `userExtension` — string **(required)**
    - `kind` — string **(required)** — The kinds of events on a user's timeline. _(enum: `sessionStart`, `sessionEnd`, `pauseStart`, `pauseEnd`, `partialPauseStart`, `partialPauseEnd`, `wrapUpStart`, `wrapUpEnd`, `otherServicesTalkStart`, `otherServicesTalkEnd`, `conversationAnswer`, `conversationEnd`, … (+1))_
    - `services` — array **(required)** — The service of a conversation or a ring; for a session event the services the user was in, for a pause or partial pause event those the user was paused in, for a wrap-up event those in wrap-up, at that moment (just before it for an end).
      - _array of_ `ServiceUserEventService`
        - _(nesting depth limit — see `ServiceUserEventService` in the Schemas appendix)_
    - `sessionStartReason` — string — How a session started. _(enum: `register`, `join`, `unpause`, `conversationAnswer`)_
    - `openAtPeriodStart` — boolean — sessionStart only: true when the session was already open at the period's start; the row is then placed at the period's start.
    - `sessionEndReason` — string — How a session ended. _(enum: `leaveAllServices`, `connectionLost`, `inactivity`, `pauseOverInactivityTimeout`)_
    - `pauseReason` — string — pauseStart and pauseEnd: the pause's reason, as in ServiceUserPauseReason.pauseReason. Absent when the rows carry none.
    - `pauseMessage` — string — pauseStart and pauseEnd: the pause's message as the PBX sent it, such as the text the user gave with DND or AWAY. Absent when there is none.
    - `entity` — union — What is specific to a kind of conversation on a timeline row. A client must tolerate a member it does not know.
      - _oneOf_ — exactly one of:
        - **`call`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
    - `ringOutcome` — string — How one ring of an agent ended. _(enum: `answered`, `answeredElsewhere`, `failed`, `serviceTimedOut`, `rejected`, `movedElsewhere`, `abandoned`)_
    - `talkAndHoldMs` — number — conversationEnd only: the conversation's talk and hold time, from the answer to the end.
    - `disconnectReason` — string — conversationEnd only: the reason the conversation left the service, as in ServiceConversation.disconnectReason: HANGUP, TRANSFER, FORWARD, PICKUP and the others listed there. Absent when the end carried none.
    - `durationMs` — number — sessionEnd, pauseEnd, partialPauseEnd, wrapUpEnd and otherServicesTalkEnd: the length of what ended, its part inside the period. On pauseEnd, partialPauseEnd and wrapUpEnd it is the whole stretch, the moments of a conversation included, so these durations do not add up to pauseMs or partialPauseMs when a conversation overlaps a pause, nor for a pause that outlasted the inactivity timeout. On ring: the ring's length, from its start to its end; absent when its start is not reported. Absent on the other events.
- `nextCursor` — string — Cursor for the next page; absent on the last page.

**`ListServiceUsersPausesRequestContent`**

- `filter` — ServiceUsersFilter **(required)** — What the ListServiceUsers operations are computed over: the kind of conversations, the period, the PBX, the users, the services and the two session timers.
  - `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
  - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day; toTime may end the last day early. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400. A period always starts at 00:00 of its first day, in the report's time zone; a start time within the first day is not supported. To report on part of a single day, use a one-day period with toTime.
    - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `toTime` — string — Time of day the last day (to) ends at, exclusive, HH:MM in timeZone; the days before it stay whole. In the service-conversation reports a conversation of the last day counts only when it entered the service's queue before this time, the moment the window's dates are judged on; in the ListServiceUsers operations the period ends at this time (ServiceUsersFilter.date). Lets a window that includes today be compared with the same span of an earlier one: Monday 00:00 to Thursday 10:15 of this week against the same of the previous week. Omitted or 24:00: the last day is whole. 00:00 is rejected with 400 (send the day before as to), and so is a one-day window whose hourRange starts at or after toTime, which could hold no conversation. In the service-conversation reports, SLOW PATH for the last day only: the earlier days are still answered from the daily rows. _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
    - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
  - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted. Required with a service or API-key token.
  - `extensions` — array **(required)** — The users, by extension, digits only; a repeated extension counts once. Up to 50 users, and a period longer than 31 days takes 10 users or fewer (see date). ListServiceUsersAggregations with figureGroups rings alone, with or without include talkStats, takes up to 200 users for a period of up to 31 days, and up to 50 for a longer one. More users than the request allows is rejected with 400 naming the limit. The backend checks the company and limits the services to those the requesting user may see (see serviceIds), not the users: the client sends the users that the requesting user may see. A client that offers the PBX's current users cannot offer a user deleted since. _(minItems=1; maxItems=200)_
    - _array of_ `string`
  - `serviceIds` — array — Services (call groups, queues) to include, by id. With a list, every figure and row comes from the listed services only: sessions, pauses, partial pauses and wrap-ups from the user's status changes in them, merged over them by the same rules as without a list, and the conversations and rings of them. Nothing of the user's other services is returned, except their talk when includeOtherServicesTalk asks for it. Figures cover only the listed services: a user paused in every listed service counts as fully paused, and leaving them all ends the session, even if the user continues elsewhere. includeOtherServicesTalk adds talk elsewhere as time only. Absent or empty: every service of the user. A requesting user who may see only some services (the queue permissions of the services reports) gets the same rule over the services they may see: a listed service they may not see is left out, never refused, and without a list the report covers every service they may see. With none they may see, the report holds no figure, row or event of any service; the one exception is the talk in other services when a list was sent with includeOtherServicesTalk, which then counts every service as time only. _(maxItems=1000)_
    - _array of_ `string`
  - `sessionConnectionRecoverySeconds` — number — Connection recovery window, seconds, 0 to 7200; 120 when omitted: how long the user's phone may lose its connection before the session ends. A connection lost for longer ends the session at the moment of the loss (connectionLost); one back in time does not interrupt it. The PBX learns that a phone is gone only when it fails to ring it, and a paused user is not rung, so a phone lost during a pause leaves no trace. _(default=120; min=0; max=7200)_
  - `sessionInactivitySeconds` — number — Inactivity timeout, seconds, 300 to 43200; 7200 when omitted: after this long without an event the session ends at its last event. Events are joining or leaving a service; becoming reachable, paused in every service, unavailable or leaving all services; an answered conversation and its end. A ring is not an event, nor is a change of the pause reason, nor going from available to partially paused or back. The session never ends this way during an answered conversation. So waiting without events is not session time once the timeout has passed: against products that count all available time, this gives less session and idle time and more sessions. A user on a phone that stays registered, who never pauses and answers no conversation in the period, has no session. A pause in every service longer than the timeout ends the session at the pause's start (pauseOverInactivityTimeout), and that pause counts nothing; a partial pause never ends a session. _(default=7200; min=300; max=43200)_

**`ListServiceUsersPausesResponseContent`**

_Fields every response over a window carries besides its figures. Figures lag the live system by up to about a minute._

- `timeZone` — string **(required)** — The IANA timezone the dates and buckets of this response are in: the PBX's own zone unless the request named one of the zones that PBX has stamped.
- `pbx` — string **(required)** — The PBX serial this response covers: from filter.pbx or from the caller's token.
- `toTime` — string — The cut of the last day this response applied: filter.date.toTime, HH:MM. Absent when the request sent none or 24:00 (the whole last day). A response without it to a request that sent a cut was answered over the whole last day by a version that does not know toTime: a client must not compare it with a cut period. _(pattern=^([01]\d|2[0-3]):[0-5]\d$)_
- `sessionConnectionRecoverySeconds` — number **(required)** — The connection recovery window that applied, seconds: filter.sessionConnectionRecoverySeconds, or its default.
- `sessionInactivitySeconds` — number **(required)** — The inactivity timeout that applied, seconds: filter.sessionInactivitySeconds, or its default.
- `serviceIds` — array — filter.serviceIds as the request sent it, each once. Absent when the request listed none. For a requesting user who may see only some services, the report was computed from the listed services they may see (see ServiceUsersFilter.serviceIds); the list echoed is still the one sent.
  - _array of_ `string`
- `items` — array **(required)** — One row per user and pause reason, by extension then reason; a user without a pause in the period has no row.
  - _array of_ `ServiceUserPauseReason`
    - `userExtension` — string **(required)**
    - `pauseReason` — string — The pause reason as the PBX sent it: AWAY or DND (the user's status), Manual change (a pause made in the service with no reason given), Auto-Pause on no answer (the service paused the agent after a ring the agent did not answer), or any other reason the PBX was given with the pause. The wrap-up reason is not here: it is wrapUpMs. A pause whose reason changed counts under the reason it began with; a pause set during a wrap-up counts under its own reason. Absent when the rows carry no reason.
    - `pauses` — number **(required)** — Pauses with this reason, counted as in ServiceUserTimeFigures.pauses.
    - `pauseMs` — number **(required)** — Their time, as in ServiceUserTimeFigures.pauseMs.
    - `messages` — array **(required)** — The same pauses by their message, most pauses first: at most 10 entries with a message of their own, one entry for the pauses without a message (never folded into the rest), and the remaining messages together in one last entry (otherMessages). Their pauses and pauseMs add up to the row's.
      - _array of_ `ServiceUserPauseMessage`
        - _(nesting depth limit — see `ServiceUserPauseMessage` in the Schemas appendix)_

**`ListServiceUsersRingsRequestContent`**

- `filter` — ServiceUsersFilter **(required)** — What the ListServiceUsers operations are computed over: the kind of conversations, the period, the PBX, the users, the services and the two session timers.
  - `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
  - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day; toTime may end the last day early. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400. A period always starts at 00:00 of its first day, in the report's time zone; a start time within the first day is not supported. To report on part of a single day, use a one-day period with toTime.
    - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `toTime` — string — Time of day the last day (to) ends at, exclusive, HH:MM in timeZone; the days before it stay whole. In the service-conversation reports a conversation of the last day counts only when it entered the service's queue before this time, the moment the window's dates are judged on; in the ListServiceUsers operations the period ends at this time (ServiceUsersFilter.date). Lets a window that includes today be compared with the same span of an earlier one: Monday 00:00 to Thursday 10:15 of this week against the same of the previous week. Omitted or 24:00: the last day is whole. 00:00 is rejected with 400 (send the day before as to), and so is a one-day window whose hourRange starts at or after toTime, which could hold no conversation. In the service-conversation reports, SLOW PATH for the last day only: the earlier days are still answered from the daily rows. _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
    - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
  - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted. Required with a service or API-key token.
  - `extensions` — array **(required)** — The users, by extension, digits only; a repeated extension counts once. Up to 50 users, and a period longer than 31 days takes 10 users or fewer (see date). ListServiceUsersAggregations with figureGroups rings alone, with or without include talkStats, takes up to 200 users for a period of up to 31 days, and up to 50 for a longer one. More users than the request allows is rejected with 400 naming the limit. The backend checks the company and limits the services to those the requesting user may see (see serviceIds), not the users: the client sends the users that the requesting user may see. A client that offers the PBX's current users cannot offer a user deleted since. _(minItems=1; maxItems=200)_
    - _array of_ `string`
  - `serviceIds` — array — Services (call groups, queues) to include, by id. With a list, every figure and row comes from the listed services only: sessions, pauses, partial pauses and wrap-ups from the user's status changes in them, merged over them by the same rules as without a list, and the conversations and rings of them. Nothing of the user's other services is returned, except their talk when includeOtherServicesTalk asks for it. Figures cover only the listed services: a user paused in every listed service counts as fully paused, and leaving them all ends the session, even if the user continues elsewhere. includeOtherServicesTalk adds talk elsewhere as time only. Absent or empty: every service of the user. A requesting user who may see only some services (the queue permissions of the services reports) gets the same rule over the services they may see: a listed service they may not see is left out, never refused, and without a list the report covers every service they may see. With none they may see, the report holds no figure, row or event of any service; the one exception is the talk in other services when a list was sent with includeOtherServicesTalk, which then counts every service as time only. _(maxItems=1000)_
    - _array of_ `string`
  - `sessionConnectionRecoverySeconds` — number — Connection recovery window, seconds, 0 to 7200; 120 when omitted: how long the user's phone may lose its connection before the session ends. A connection lost for longer ends the session at the moment of the loss (connectionLost); one back in time does not interrupt it. The PBX learns that a phone is gone only when it fails to ring it, and a paused user is not rung, so a phone lost during a pause leaves no trace. _(default=120; min=0; max=7200)_
  - `sessionInactivitySeconds` — number — Inactivity timeout, seconds, 300 to 43200; 7200 when omitted: after this long without an event the session ends at its last event. Events are joining or leaving a service; becoming reachable, paused in every service, unavailable or leaving all services; an answered conversation and its end. A ring is not an event, nor is a change of the pause reason, nor going from available to partially paused or back. The session never ends this way during an answered conversation. So waiting without events is not session time once the timeout has passed: against products that count all available time, this gives less session and idle time and more sessions. A user on a phone that stays registered, who never pauses and answers no conversation in the period, has no session. A pause in every service longer than the timeout ends the session at the pause's start (pauseOverInactivityTimeout), and that pause counts nothing; a partial pause never ends a session. _(default=7200; min=300; max=43200)_
- `figures` — array — Keep only the rings counted in these figures of ListServiceUsersAggregations, the members of ServiceUserRingFigures of the same names. One value alone lists exactly the rings of that figure. Several values list each ring counted in any of them once, and the length then equals no sum of figures, because the figures overlap: answered contains completed, transferred and short conversations, and quick transfers are transferred. Absent or empty: every ring of the users in the period. A server that does not know a value yet rejects the request with 400, so a client built against a newer contract must expect a 400 from an older server. _(maxItems=10)_
  - _array of_ `ServiceUserRingFigure`
- `shortConversationSeconds` — number — With figures shortConversations: the threshold, as ListServiceUsersAggregations.shortConversationSeconds: 1 to 600; 10 when omitted; anything else is rejected with 400. No effect without shortConversations. The figures request and this list default the threshold each on their own: a caller that sent another value to one must send the same value to the other, or the list does not match the figure. _(default=10; min=1; max=600)_
- `quickTransferSeconds` — number — With figures quickTransfers: the threshold, as ListServiceUsersAggregations.quickTransferSeconds: 1 to 600; 30 when omitted; anything else is rejected with 400. No effect without quickTransfers. The figures request and this list default the threshold each on their own: a caller that sent another value to one must send the same value to the other, or the list does not match the figure. _(default=30; min=1; max=600)_
- `cursor` — string — The previous page's nextCursor, passed back unchanged with the same filter and figures; omit it, or send it empty, for the first page. A malformed cursor is rejected with 400. _(maxLen=2048)_
- `limit` — number — Rows per page, 1 to 200; 50 when omitted. _(default=50; min=1; max=200)_

**`ListServiceUsersRingsResponseContent`**

_Fields every response over a window carries besides its figures. Figures lag the live system by up to about a minute._

- `timeZone` — string **(required)** — The IANA timezone the dates and buckets of this response are in: the PBX's own zone unless the request named one of the zones that PBX has stamped.
- `pbx` — string **(required)** — The PBX serial this response covers: from filter.pbx or from the caller's token.
- `toTime` — string — The cut of the last day this response applied: filter.date.toTime, HH:MM. Absent when the request sent none or 24:00 (the whole last day). A response without it to a request that sent a cut was answered over the whole last day by a version that does not know toTime: a client must not compare it with a cut period. _(pattern=^([01]\d|2[0-3]):[0-5]\d$)_
- `items` — array **(required)**
  - _array of_ `ServiceUserRing`
    - `ringEndedAt` — string **(required)** — When the ring ended, the time the figures count it by; for an answered ring, about the answer. _(format=date-time)_
    - `userExtension` — string **(required)**
    - `serviceId` — string **(required)** — The service (call group, queue) the ring was for.
    - `entity` — union **(required)** — What is specific to a kind of conversation on a timeline row. A client must tolerate a member it does not know.
      - _oneOf_ — exactly one of:
        - **`call`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
    - `ringOutcome` — string **(required)** — How one ring of an agent ended. _(enum: `answered`, `answeredElsewhere`, `failed`, `serviceTimedOut`, `rejected`, `movedElsewhere`, `abandoned`)_
    - `ringStartedAt` — string — When the agent's phone began to ring. Absent when it is not reported. _(format=date-time)_
    - `ringMs` — number — This ring's length, from its start to its end. Absent when the start is not reported.
    - `agentRingMs` — number — The agent's ring time in this queue visit up to and including this ring: the agent's phone may have rung several times for the same conversation in the visit; this adds those rings up, the pauses between them not counted. On an answered ring it is the ring sum that ServiceUserRingFigures.answeredRingSumMs adds up. Absent when this ring or an earlier ring of the agent in the visit has no length.
    - `answeredAt` — string — Answered rings only: the answer. _(format=date-time)_
    - `conversationEndedAt` — string — Answered rings only: the end of the service conversation. _(format=date-time)_
    - `talkAndHoldMs` — number — Answered rings only: the conversation's talk and hold time, from the answer to the end, as ServiceUserRingFigures.totalTalkAndHoldMs counts it.
    - `disconnectReason` — string — Answered rings only: the reason the conversation left the service, as in ServiceUserEvent.disconnectReason. Absent when the end carried none.
- `nextCursor` — string — Cursor for the next page; absent on the last page.
- `serviceIds` — array — filter.serviceIds as the request sent it, each once. Absent when the request listed none. For a requesting user who may see only some services, the list was read from the listed services they may see (see ServiceUsersFilter.serviceIds); the list echoed is still the one sent.
  - _array of_ `string`
- `shortConversationSeconds` — number — Present when figures has shortConversations: the short-conversation threshold that applied, seconds, sent or defaulted.
- `quickTransferSeconds` — number — Present when figures has quickTransfers: the quick-transfer threshold that applied, seconds, sent or defaulted.

**`ListServiceUsersSessionsRequestContent`**

- `filter` — ServiceUsersFilter **(required)** — What the ListServiceUsers operations are computed over: the kind of conversations, the period, the PBX, the users, the services and the two session timers.
  - `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
  - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day; toTime may end the last day early. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400. A period always starts at 00:00 of its first day, in the report's time zone; a start time within the first day is not supported. To report on part of a single day, use a one-day period with toTime.
    - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `toTime` — string — Time of day the last day (to) ends at, exclusive, HH:MM in timeZone; the days before it stay whole. In the service-conversation reports a conversation of the last day counts only when it entered the service's queue before this time, the moment the window's dates are judged on; in the ListServiceUsers operations the period ends at this time (ServiceUsersFilter.date). Lets a window that includes today be compared with the same span of an earlier one: Monday 00:00 to Thursday 10:15 of this week against the same of the previous week. Omitted or 24:00: the last day is whole. 00:00 is rejected with 400 (send the day before as to), and so is a one-day window whose hourRange starts at or after toTime, which could hold no conversation. In the service-conversation reports, SLOW PATH for the last day only: the earlier days are still answered from the daily rows. _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
    - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
  - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted. Required with a service or API-key token.
  - `extensions` — array **(required)** — The users, by extension, digits only; a repeated extension counts once. Up to 50 users, and a period longer than 31 days takes 10 users or fewer (see date). ListServiceUsersAggregations with figureGroups rings alone, with or without include talkStats, takes up to 200 users for a period of up to 31 days, and up to 50 for a longer one. More users than the request allows is rejected with 400 naming the limit. The backend checks the company and limits the services to those the requesting user may see (see serviceIds), not the users: the client sends the users that the requesting user may see. A client that offers the PBX's current users cannot offer a user deleted since. _(minItems=1; maxItems=200)_
    - _array of_ `string`
  - `serviceIds` — array — Services (call groups, queues) to include, by id. With a list, every figure and row comes from the listed services only: sessions, pauses, partial pauses and wrap-ups from the user's status changes in them, merged over them by the same rules as without a list, and the conversations and rings of them. Nothing of the user's other services is returned, except their talk when includeOtherServicesTalk asks for it. Figures cover only the listed services: a user paused in every listed service counts as fully paused, and leaving them all ends the session, even if the user continues elsewhere. includeOtherServicesTalk adds talk elsewhere as time only. Absent or empty: every service of the user. A requesting user who may see only some services (the queue permissions of the services reports) gets the same rule over the services they may see: a listed service they may not see is left out, never refused, and without a list the report covers every service they may see. With none they may see, the report holds no figure, row or event of any service; the one exception is the talk in other services when a list was sent with includeOtherServicesTalk, which then counts every service as time only. _(maxItems=1000)_
    - _array of_ `string`
  - `sessionConnectionRecoverySeconds` — number — Connection recovery window, seconds, 0 to 7200; 120 when omitted: how long the user's phone may lose its connection before the session ends. A connection lost for longer ends the session at the moment of the loss (connectionLost); one back in time does not interrupt it. The PBX learns that a phone is gone only when it fails to ring it, and a paused user is not rung, so a phone lost during a pause leaves no trace. _(default=120; min=0; max=7200)_
  - `sessionInactivitySeconds` — number — Inactivity timeout, seconds, 300 to 43200; 7200 when omitted: after this long without an event the session ends at its last event. Events are joining or leaving a service; becoming reachable, paused in every service, unavailable or leaving all services; an answered conversation and its end. A ring is not an event, nor is a change of the pause reason, nor going from available to partially paused or back. The session never ends this way during an answered conversation. So waiting without events is not session time once the timeout has passed: against products that count all available time, this gives less session and idle time and more sessions. A user on a phone that stays registered, who never pauses and answers no conversation in the period, has no session. A pause in every service longer than the timeout ends the session at the pause's start (pauseOverInactivityTimeout), and that pause counts nothing; a partial pause never ends a session. _(default=7200; min=300; max=43200)_
- `cursor` — string — The previous page's nextCursor, passed back unchanged; omit it, or send it empty, for the first page. A malformed cursor is rejected with 400. _(maxLen=2048)_
- `limit` — number — Rows per page, 1 to 200; 50 when omitted. _(default=50; min=1; max=200)_

**`ListServiceUsersSessionsResponseContent`**

_Fields every response over a window carries besides its figures. Figures lag the live system by up to about a minute._

- `timeZone` — string **(required)** — The IANA timezone the dates and buckets of this response are in: the PBX's own zone unless the request named one of the zones that PBX has stamped.
- `pbx` — string **(required)** — The PBX serial this response covers: from filter.pbx or from the caller's token.
- `toTime` — string — The cut of the last day this response applied: filter.date.toTime, HH:MM. Absent when the request sent none or 24:00 (the whole last day). A response without it to a request that sent a cut was answered over the whole last day by a version that does not know toTime: a client must not compare it with a cut period. _(pattern=^([01]\d|2[0-3]):[0-5]\d$)_
- `sessionConnectionRecoverySeconds` — number **(required)** — The connection recovery window that applied, seconds: filter.sessionConnectionRecoverySeconds, or its default.
- `sessionInactivitySeconds` — number **(required)** — The inactivity timeout that applied, seconds: filter.sessionInactivitySeconds, or its default.
- `serviceIds` — array — filter.serviceIds as the request sent it, each once. Absent when the request listed none. For a requesting user who may see only some services, the report was computed from the listed services they may see (see ServiceUsersFilter.serviceIds); the list echoed is still the one sent.
  - _array of_ `string`
- `items` — array **(required)**
  - _array of_ `ServiceUserSession`
    - `userExtension` — string **(required)**
    - `startedAt` — string **(required)** — The start, or the period's start for a session open then (openAtPeriodStart). _(format=date-time)_
    - `endedAt` — string **(required)** — The end, or the period's end (or now) for a session still open then (openAtPeriodEnd). _(format=date-time)_
    - `startReason` — string — How a session started. _(enum: `register`, `join`, `unpause`, `conversationAnswer`)_
    - `openAtPeriodStart` — boolean **(required)** — True when the session was already open at the period's start; startedAt is then the period's start.
    - `endReason` — string — How a session ended. _(enum: `leaveAllServices`, `connectionLost`, `inactivity`, `pauseOverInactivityTimeout`)_
    - `openAtPeriodEnd` — boolean **(required)** — True when the session was still open at the period's end, or now; endedAt is then that moment.
    - `durationMs` — number **(required)** — endedAt - startedAt.
    - `pauseMs` — number **(required)** — Time paused in every service inside this session, as in ServiceUserTimeFigures.pauseMs.
- `nextCursor` — string — Cursor for the next page; absent on the last page.

**`Message`**

- `text` — string _(minLen=1; maxLen=5000)_
- `elements` — array
  - _array of_ `Element`
    - _oneOf_ — exactly one of:
      - **`template`**
        - `template` — MessageTemplateConfig **(required)**
          - _(nesting depth limit — see `MessageTemplateConfig` in the Schemas appendix)_
      - **`actions`**
        - `actions` — array **(required)**
          - _(nesting depth limit — see `ActionElement` in the Schemas appendix)_
      - **`wilma`**
        - `wilma` — WilmaChatElement **(required)** — On every agent reply of a Wilma chat on the stream transport: the session and turn that produced it, how the turn went and what it shared. `verbosity` is the agent's setting when the session started; clients decide from it what to show. The turn's events are `startIndex`..`endIndex` of the session log: read them with GetSessionEvents(sessionId, startIndex).
          - _(nesting depth limit — see `WilmaChatElement` in the Schemas appendix)_
- `attachments` — array
  - _array of_ `MessageAttachment`
    - `id` — string **(required)**
    - `fsId` — string **(required)** — This *is* documentation about the field. Describe here what fsId and how to get it.
    - `mime` — string
    - `name` — string **(required)**
    - `size` — number **(required)**
    - `width` — number
    - `height` — number
    - `thumbnail` — string
- `quote` — MessageQuote
  - `messageId` — string **(required)** _(minLen=32; maxLen=32)_
  - `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
  - `user` — User **(required)**
    - `id` — string **(required)** _(minLen=12; maxLen=12)_
    - `name` — string
    - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
    - `phone` — string
    - `picture` — string
    - `locale` — string
    - `timeZone` — string
    - `company` — string
    - `bot` — boolean
    - `pbxDomain` — string
    - `pbxPort` — string
    - `pbxExtension` — string
    - `pbxSerial` — string
    - `pbxUserId` — string
    - `pbxGroupId` — string
    - `createdAt` — string
    - `updatedAt` — string
  - `text` — string _(minLen=1; maxLen=5000)_
  - `attachments` — array
    - _array of_ `MessageAttachment`
      - `id` — string **(required)**
      - `fsId` — string **(required)** — This *is* documentation about the field. Describe here what fsId and how to get it.
      - `mime` — string
      - `name` — string **(required)**
      - `size` — number **(required)**
      - `width` — number
      - `height` — number
      - `thumbnail` — string
  - `forward` — MessageForward
    - `forwardCompany` — string
    - `forwardDate` — string **(required)**
    - `forwardEmail` — string
    - `forwardName` — string
    - `messageId` — string **(required)** _(minLen=32; maxLen=32)_
    - `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
  - `mentions` — array
    - _array of_ `User`
      - `id` — string **(required)** _(minLen=12; maxLen=12)_
      - `name` — string
      - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
      - `phone` — string
      - `picture` — string
      - `locale` — string
      - `timeZone` — string
      - `company` — string
      - `bot` — boolean
      - `pbxDomain` — string
      - `pbxPort` — string
      - `pbxExtension` — string
      - `pbxSerial` — string
      - `pbxUserId` — string
      - `pbxGroupId` — string
      - `createdAt` — string
      - `updatedAt` — string
  - `giphy` — MessageGiphy
    - `id` — string **(required)** _(minLen=1)_
    - `size` — string **(required)** _(pattern=^\d+$)_
    - `url` — string **(required)** _(minLen=1)_
    - `height` — string **(required)** _(pattern=^\d+$)_
    - `width` — string **(required)** _(pattern=^\d+$)_
  - `createdAt` — string **(required)**
  - `updatedAt` — string
- `forward` — MessageForward
  - `forwardCompany` — string
  - `forwardDate` — string **(required)**
  - `forwardEmail` — string
  - `forwardName` — string
  - `messageId` — string **(required)** _(minLen=32; maxLen=32)_
  - `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
- `whatsapp` — boolean
- `whatsappStatus` — string _(enum: `trying`, `sent`, `delivered`, `error`)_
- `messagingChannel` — string — A customer messaging channel that reaches x-bees through classound and is not SMS or WhatsApp. One discriminator instead of a boolean per channel, so a new channel adds a member here and not a set of channel fields. An Instagram conversation, like a Messenger one, is not a telephony channel, and its customer id is the Instagram Scoped ID. An RCS conversation is not a telephony channel, and its customer id is the person's phone number. _(enum: `messenger`, `instagram`, `rcs`)_
- `messagingStatus` — string — The delivery state of a message an x-bees user sent over a customer messaging channel (see MessagingChannel), the same four states as WhatsApp. TRYING, SENT and ERROR are written by kite around the send; DELIVERED and a late ERROR arrive through the channel's status stream event (MESSENGER.STATUS, INSTAGRAM.STATUS, RCS.STATUS). A READ report is recorded as DELIVERED, as the WhatsApp producer does one hop earlier. _(enum: `trying`, `sent`, `error`, `delivered`)_
- `sms` — boolean
- `smsStatus` — string _(enum: `sent`, `delivered`, `trying`, `error`)_
- `markdown` — boolean
- `type` — string **(required)** _(enum: `regular`, `system`, `deleted`)_
- `giphy` — MessageGiphy
  - `id` — string **(required)** _(minLen=1)_
  - `size` — string **(required)** _(pattern=^\d+$)_
  - `url` — string **(required)** _(minLen=1)_
  - `height` — string **(required)** _(pattern=^\d+$)_
  - `width` — string **(required)** _(pattern=^\d+$)_
- `silent` — boolean
- `event` — string
- `messageId` — string **(required)** _(minLen=32; maxLen=32)_
- `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
- `user` — User **(required)**
  - `id` — string **(required)** _(minLen=12; maxLen=12)_
  - `name` — string
  - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
  - `phone` — string
  - `picture` — string
  - `locale` — string
  - `timeZone` — string
  - `company` — string
  - `bot` — boolean
  - `pbxDomain` — string
  - `pbxPort` — string
  - `pbxExtension` — string
  - `pbxSerial` — string
  - `pbxUserId` — string
  - `pbxGroupId` — string
  - `createdAt` — string
  - `updatedAt` — string
- `edit` — boolean
- `mentions` — array
  - _array of_ `User`
    - `id` — string **(required)** _(minLen=12; maxLen=12)_
    - `name` — string
    - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
    - `phone` — string
    - `picture` — string
    - `locale` — string
    - `timeZone` — string
    - `company` — string
    - `bot` — boolean
    - `pbxDomain` — string
    - `pbxPort` — string
    - `pbxExtension` — string
    - `pbxSerial` — string
    - `pbxUserId` — string
    - `pbxGroupId` — string
    - `createdAt` — string
    - `updatedAt` — string
- `latestReactions` — array
  - _array of_ `Reaction`
    - `type` — string
    - `userId` — string _(minLen=12; maxLen=12)_
    - `messageId` — string
    - `user` — User
      - `id` — string **(required)** _(minLen=12; maxLen=12)_
      - `name` — string
      - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
      - `phone` — string
      - `picture` — string
      - `locale` — string
      - `timeZone` — string
      - `company` — string
      - `bot` — boolean
      - `pbxDomain` — string
      - `pbxPort` — string
      - `pbxExtension` — string
      - `pbxSerial` — string
      - `pbxUserId` — string
      - `pbxGroupId` — string
      - `createdAt` — string
      - `updatedAt` — string
- `reactionCounts` — ReactionCounts
  - _map of_ `number`
- `createdAt` — string **(required)**
- `updatedAt` — string

**`MessageAttachment`**

- `id` — string **(required)**
- `fsId` — string **(required)** — This *is* documentation about the field. Describe here what fsId and how to get it.
- `mime` — string
- `name` — string **(required)**
- `size` — number **(required)**
- `width` — number
- `height` — number
- `thumbnail` — string

**`MessageForward`**

- `forwardCompany` — string
- `forwardDate` — string **(required)**
- `forwardEmail` — string
- `forwardName` — string
- `messageId` — string **(required)** _(minLen=32; maxLen=32)_
- `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_

**`MessageGiphy`**

- `id` — string **(required)** _(minLen=1)_
- `size` — string **(required)** _(pattern=^\d+$)_
- `url` — string **(required)** _(minLen=1)_
- `height` — string **(required)** _(pattern=^\d+$)_
- `width` — string **(required)** _(pattern=^\d+$)_

**`MessageMessagingStatus`**

_The delivery state of a message an x-bees user sent over a customer messaging channel (see MessagingChannel), the same four states as WhatsApp. TRYING, SENT and ERROR are written by kite around the send; DELIVERED and a late ERROR arrive through the channel's status stream event (MESSENGER.STATUS, INSTAGRAM.STATUS, RCS.STATUS). A READ report is recorded as DELIVERED, as the WhatsApp producer does one hop earlier._

- string _(enum: `trying`, `sent`, `error`, `delivered`)_

**`MessageQuote`**

- `messageId` — string **(required)** _(minLen=32; maxLen=32)_
- `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
- `user` — User **(required)**
  - `id` — string **(required)** _(minLen=12; maxLen=12)_
  - `name` — string
  - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
  - `phone` — string
  - `picture` — string
  - `locale` — string
  - `timeZone` — string
  - `company` — string
  - `bot` — boolean
  - `pbxDomain` — string
  - `pbxPort` — string
  - `pbxExtension` — string
  - `pbxSerial` — string
  - `pbxUserId` — string
  - `pbxGroupId` — string
  - `createdAt` — string
  - `updatedAt` — string
- `text` — string _(minLen=1; maxLen=5000)_
- `attachments` — array
  - _array of_ `MessageAttachment`
    - `id` — string **(required)**
    - `fsId` — string **(required)** — This *is* documentation about the field. Describe here what fsId and how to get it.
    - `mime` — string
    - `name` — string **(required)**
    - `size` — number **(required)**
    - `width` — number
    - `height` — number
    - `thumbnail` — string
- `forward` — MessageForward
  - `forwardCompany` — string
  - `forwardDate` — string **(required)**
  - `forwardEmail` — string
  - `forwardName` — string
  - `messageId` — string **(required)** _(minLen=32; maxLen=32)_
  - `channelId` — string **(required)** — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
- `mentions` — array
  - _array of_ `User`
    - `id` — string **(required)** _(minLen=12; maxLen=12)_
    - `name` — string
    - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
    - `phone` — string
    - `picture` — string
    - `locale` — string
    - `timeZone` — string
    - `company` — string
    - `bot` — boolean
    - `pbxDomain` — string
    - `pbxPort` — string
    - `pbxExtension` — string
    - `pbxSerial` — string
    - `pbxUserId` — string
    - `pbxGroupId` — string
    - `createdAt` — string
    - `updatedAt` — string
- `giphy` — MessageGiphy
  - `id` — string **(required)** _(minLen=1)_
  - `size` — string **(required)** _(pattern=^\d+$)_
  - `url` — string **(required)** _(minLen=1)_
  - `height` — string **(required)** _(pattern=^\d+$)_
  - `width` — string **(required)** _(pattern=^\d+$)_
- `createdAt` — string **(required)**
- `updatedAt` — string

**`MessageSmsStatus`**

- string _(enum: `sent`, `delivered`, `trying`, `error`)_

**`MessageTemplateConfig`**

- `whatsapp` — TemplateWithParameters
  - `name` — string **(required)**
  - `parameters` — array
    - _array of_ `TemplateParameter`
      - `name` — string **(required)**
      - `value` — string **(required)**

**`MessageType`**

- string _(enum: `regular`, `system`, `deleted`)_

**`MessageWhatsAppStatus`**

- string _(enum: `trying`, `sent`, `delivered`, `error`)_

**`MessagingChannel`**

_A customer messaging channel that reaches x-bees through classound and is not SMS or WhatsApp. One discriminator instead of a boolean per channel, so a new channel adds a member here and not a set of channel fields. An Instagram conversation, like a Messenger one, is not a telephony channel, and its customer id is the Instagram Scoped ID. An RCS conversation is not a telephony channel, and its customer id is the person's phone number._

- string _(enum: `messenger`, `instagram`, `rcs`)_

**`PbxLicenseType`**

- string _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_

**`QueryConversationsFilter`**

- `direction` — string _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`)_
- `flags` — array
  - _array of_ `ConversationFlag`
- `status` — string _(enum: `COMPLETED`, `MISSED`)_
- `from` — string _(format=date-time)_
- `to` — string _(format=date-time)_
- `tags` — array
  - _array of_ `string`
- `search` — string _(maxLen=64)_
- `hasAttachment` — boolean

**`QueryConversationsRequestContent`**

- `limit` — number — The maximum number of rows to return. _(default=50; min=1; max=100)_
- `offset` — number — The offset from which to start. _(default=0; min=0)_
- `filter` — QueryConversationsFilter
  - `direction` — string _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`)_
  - `flags` — array
    - _array of_ `ConversationFlag`
  - `status` — string _(enum: `COMPLETED`, `MISSED`)_
  - `from` — string _(format=date-time)_
  - `to` — string _(format=date-time)_
  - `tags` — array
    - _array of_ `string`
  - `search` — string _(maxLen=64)_
  - `hasAttachment` — boolean

**`QueryConversationsResponseContent`**

- `conversations` — array **(required)**
  - _array of_ `Conversation`
    - _oneOf_ — exactly one of:
      - **`call`**
        - `call` — CallRecord **(required)**
          - _(nesting depth limit — see `CallRecord` in the Schemas appendix)_
      - **`conference`**
        - `conference` — ConferenceRecord **(required)**
          - _(nesting depth limit — see `ConferenceRecord` in the Schemas appendix)_

**`QueryUserCallsFilter`**

- `direction` — string _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`)_
- `flags` — array
  - _array of_ `ConversationFlag`
- `status` — string _(enum: `COMPLETED`, `MISSED`)_
- `from` — string _(format=date-time)_
- `to` — string _(format=date-time)_
- `tags` — array
  - _array of_ `string`
- `search` — string _(maxLen=64)_
- `hasAttachment` — boolean
- `userDirection` — string _(enum: `INCOMING`, `OUTGOING`)_
- `archived` — string — How QueryUserCalls treats the calls the user archived. _(enum: `exclude`, `only`, `all`)_

**`QueryUserCallsRequestContent`**

- `limit` — number — The maximum number of rows to return. _(default=50; min=1; max=100)_
- `offset` — number — The offset from which to start. _(default=0; min=0)_
- `filter` — QueryUserCallsFilter
  - `direction` — string _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`)_
  - `flags` — array
    - _array of_ `ConversationFlag`
  - `status` — string _(enum: `COMPLETED`, `MISSED`)_
  - `from` — string _(format=date-time)_
  - `to` — string _(format=date-time)_
  - `tags` — array
    - _array of_ `string`
  - `search` — string _(maxLen=64)_
  - `hasAttachment` — boolean
  - `userDirection` — string _(enum: `INCOMING`, `OUTGOING`)_
  - `archived` — string — How QueryUserCalls treats the calls the user archived. _(enum: `exclude`, `only`, `all`)_

**`QueryUserCallsResponseContent`**

- `calls` — array **(required)**
  - _array of_ `CallRecord`
    - `flowIndex` — number **(required)**
    - `startTime` — number **(required)**
    - `endTime` — number **(required)**
    - `connectTime` — number — Duration when the called party's phone rang (Ring Time in UI)
    - `talkTime` — number — Duration of conversation from the moment the call is answered until it ends, excluding hold time
    - `waitTime` — number — Duration spent on IVR, dialplan applications, playback, etc. before the call is answered
    - `queueTime` — number — Duration of call waiting in queue
    - `holdTime` — number — Duration the call was on hold after being answered
    - `duration` — number **(required)** — Total duration = connectTime + waitTime + queueTime + talkTime + holdTime
    - `caller` — CallParticipant
      - `type` — string **(required)** _(enum: `REMOTE`, `LOCAL`)_
      - `phone` — string
      - `name` — string
      - `company` — string _(minLen=3; maxLen=30)_
      - `email` — string
      - `userId` — string
      - `userExtension` — string
      - `userDepartment` — string
      - `groupId` — string
      - `groupName` — string
      - `userAgent` — string
      - `userDevice` — string _(enum: `COLLABORATION_WEB`, `COLLABORATION_IOS`, `COLLABORATION_ANDROID`, `XBEES_WEB`, `XBEES_IOS`, `XBEES_ANDROID`, `WILDIX_PHONE`, `WILDIX_DEVICE`, `VOICEBOT`, `UNKNOWN`, `COLLABORATION7_WEB`, `COLLABORATION7_IOS`, … (+5))_
      - `role` — string **(required)** _(enum: `CLIENT`, `AGENT`)_
      - `license` — string
      - `sipCallId` — string — A unique identifier for the SIP call session used to control the call e.g., answer, hold, transfer, hang up.
      - `publicAddress` — string — Represents a network endpoint consisting of a public IP address and a port number. Example: '123.45.67.89:59317'
      - `privateAddress` — string — Represents a network endpoint consisting of a private IP address and a port number. Example: '172.16.1.2:54003'
      - `location` — string — The location specifies a geographic point using latitude and longitude coordinates. Example 'lat=29.3008&lon=1.7002'
    - `callee` — CallParticipant
      - `type` — string **(required)** _(enum: `REMOTE`, `LOCAL`)_
      - `phone` — string
      - `name` — string
      - `company` — string _(minLen=3; maxLen=30)_
      - `email` — string
      - `userId` — string
      - `userExtension` — string
      - `userDepartment` — string
      - `groupId` — string
      - `groupName` — string
      - `userAgent` — string
      - `userDevice` — string _(enum: `COLLABORATION_WEB`, `COLLABORATION_IOS`, `COLLABORATION_ANDROID`, `XBEES_WEB`, `XBEES_IOS`, `XBEES_ANDROID`, `WILDIX_PHONE`, `WILDIX_DEVICE`, `VOICEBOT`, `UNKNOWN`, `COLLABORATION7_WEB`, `COLLABORATION7_IOS`, … (+5))_
      - `role` — string **(required)** _(enum: `CLIENT`, `AGENT`)_
      - `license` — string
      - `sipCallId` — string — A unique identifier for the SIP call session used to control the call e.g., answer, hold, transfer, hang up.
      - `publicAddress` — string — Represents a network endpoint consisting of a public IP address and a port number. Example: '123.45.67.89:59317'
      - `privateAddress` — string — Represents a network endpoint consisting of a private IP address and a port number. Example: '172.16.1.2:54003'
      - `location` — string — The location specifies a geographic point using latitude and longitude coordinates. Example 'lat=29.3008&lon=1.7002'
    - `service` — string
    - `serviceNumber` — string
    - `destination` — string
    - `direction` — string _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`, `UNDEFINED`)_
    - `trunkName` — string
    - `trunkDirection` — string
    - `queueName` — string
    - `queueId` — string
    - `queuePosition` — number — Position of the call in the queue (1-based). Updated from consume events and emitted on live progress and record flows.
    - `tags` — array
      - _array of_ `string`
    - `flags` — array
      - _array of_ `string`
    - `callerMos` — string
    - `calleeMos` — string
    - `xhoppersConfId` — string
    - `recordings` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
      - _array of_ `string`
    - `recordingsData` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
      - _array of_ `CallFlowRecording`
        - _(nesting depth limit — see `CallFlowRecording` in the Schemas appendix)_
    - `mergeWith` — string
    - `splitReason` — string
    - `splitTransferType` — string
    - `consultationOf` — string — The call that this call is a consultation for, as a PBX LinkedID without the company prefix. Present on the flow that rings the target of an attended transfer; absent on other flows and other calls.
    - `remotePhone` — string
    - `remotePhoneCountryCode` — number
    - `remotePhoneCountryCodeStr` — string
    - `remotePhoneLocation` — string
    - `callStatus` — string _(enum: `COMPLETED`, `MISSED`)_
    - `transcriptionStatus` — string _(enum: `AVAILABLE`, `POST_TRANSCRIPTION`, `UNAVAILABLE`)_
    - `transcriptionLanguage` — string
    - `transcriptionSeconds` — number
    - `annotationsStatus` — string _(enum: `AVAILABLE`, `UNAVAILABLE`)_
    - `annotationsByKey` — AnnotationsMap — The newest annotation per `AnnotationKey`: the current value of everything the conversation tracks, without reading the history. Keyed annotations only — a one-off annotation appears solely in `annotations`.
      - _map of_ `Annotation`
        - _(nesting depth limit — see `Annotation` in the Schemas appendix)_
    - `attachment` — string — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
    - `attachmentType` — string _(enum: `VOICEMAIL`, `FAX`)_
    - `attachmentDestinations` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
      - _array of_ `CallFlowAttachmentDestination`
        - _(nesting depth limit — see `CallFlowAttachmentDestination` in the Schemas appendix)_
    - `attachments` — array
      - _array of_ `CallFlowAttachment`
        - _(nesting depth limit — see `CallFlowAttachment` in the Schemas appendix)_
    - `notifications` — CallFlowNotifications
      - `destinations` — array
        - _(nesting depth limit — see `CallFlowAttachmentDestination` in the Schemas appendix)_
      - `type` — array
        - _array of_ `string`
    - `id` — string **(required)**
    - `pbx` — string **(required)**
    - `time` — number **(required)**
    - `company` — string **(required)** _(minLen=3; maxLen=30)_
    - `licenses` — array **(required)**
      - _array of_ `License`
    - `type` — object **(required)**
    - `callStatusForCallee` — string _(enum: `ANSWERED`, `ANSWERED_LATER`, `MISSED`, `MISSED_LATER`, `VOICEMAIL_DUPLICATE`, `PENDING`)_

**`Reaction`**

- `type` — string
- `userId` — string _(minLen=12; maxLen=12)_
- `messageId` — string
- `user` — User
  - `id` — string **(required)** _(minLen=12; maxLen=12)_
  - `name` — string
  - `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
  - `phone` — string
  - `picture` — string
  - `locale` — string
  - `timeZone` — string
  - `company` — string
  - `bot` — boolean
  - `pbxDomain` — string
  - `pbxPort` — string
  - `pbxExtension` — string
  - `pbxSerial` — string
  - `pbxUserId` — string
  - `pbxGroupId` — string
  - `createdAt` — string
  - `updatedAt` — string

**`ReactionCounts`**

- _map of_ `number`

**`RecordType`**

- string _(enum: `call`, `call_transcription`, `call_annotations`, `conference`, `conference_transcription`, `conference_annotations`, `chat`, `chat_transcription`, `chat_annotations`, `broadcast`, `broadcast_transcription`)_

**`ReportTimeoutExceptionResponseContent`**

_The database stopped the report because it ran too long, or the service refused it before running because it estimated that the report would read more conversations one by one than its limit allows, or that a queue report would read more than 90,000 stored daily figure sets (one per service per day). Repeating the same request fails the same way: ask for a shorter period or fewer services, and in the ListServiceUsers operations also for fewer users. Only this error answers 422; the generated clients do not retry it._

- `message` — string

**`ServiceCallAction`**

- string _(enum: `INIT`, `WAIT`, `RING`, `REJECT`, `CANCEL`, `ANSWER`, `END`)_

**`ServiceConversation`**

_One service conversation: the stay of one conversation in one service. The fields here hold for any kind of conversation; what is specific to a kind is in entity._

- `entity` — union **(required)** — What is specific to a kind of conversation. A client must tolerate a member it does not know.
  - _oneOf_ — exactly one of:
    - **`call`**
      - `call` — ServiceConversationCall **(required)** — The call side of a service conversation: the call flow it belongs to, and what only a call has.
        - `callId` — string **(required)** — The call's id (its session id), shared by every flow of the call.
        - `flowIndex` — number **(required)** — The call flow, as in the call flow record: the PBX's step number within the call; not guaranteed to be consecutive.
        - `customer` — ServiceCustomer
          - _(nesting depth limit — see `ServiceCustomer` in the Schemas appendix)_
        - `ringMs` — number — From the first ring to any agent to the answer or the end; inside waitMs. Absent when no agent was rung. The call flow record calls ringing connectTime.
        - `answeringAgentRingToAnswerMs` — number — From the first ring of the agent who answered to the answer. Absent when nobody answered or no ring was recorded for that agent.
        - `answeringAgentRingMs` — number — How long the answering agent's phone actually rang, its rings added up. Absent when nobody answered or no ring was recorded for that agent.
        - `totalQueueRingMs` — number **(required)** — The call's total ringing: ringMs summed over every service conversation of the call, services outside the filter included.
- `serviceId` — string **(required)**
- `serviceName` — string — The service's name as stored with the conversation. Absent when the PBX sent none.
- `enteredAt` — string **(required)** — When the conversation joined the service's queue. _(format=date-time)_
- `answeredAt` — string — When an agent answered. Absent when nobody did. _(format=date-time)_
- `endedAt` — string **(required)** — When this conversation ended in the service. _(format=date-time)_
- `waitMs` — number **(required)** — Time in the service's queue, from entering it to the answer or the exit. The call flow record calls this queueTime; its waitTime is the time in IVR.
- `talkAndHoldMs` — number **(required)** — From the answer to the end, hold included; 0 when nobody answered. The call flow record's talkTime excludes hold.
- `holdMs` — number — The part of talkAndHoldMs the caller spent on hold. Absent when nobody answered or the PBX did not send it.
- `holdCount` — number — How many times the caller was put on hold. Absent when holdMs is.
- `maxHoldMs` — number — The longest single hold. Absent when holdMs is.
- `endedOnHold` — boolean — True when the caller hung up while on hold. False when the conversation left the service another way (a transfer, the agent hanging up), even with the caller on hold then. Absent when holdMs is.
- `talkMs` — number — talkAndHoldMs minus holdMs: the talk without hold. Absent when holdMs is.
- `durationMs` — number **(required)** — waitMs plus talkAndHoldMs.
- `answered` — boolean **(required)** — True exactly when an agent of the service answered; an unknown row can have answered true.
- `answeredBy` — ServiceConversationAgent — Who a service agent is: a user as a member of one service.
  - `id` — string **(required)** — The agent's id: the user as a member of this service.
  - `name` — string — The user's display name.
  - `userExtension` — string — The user's extension. An agent has no extension of its own; the same user has the same one in every service.
- `agentsRung` — number **(required)** — How many different agents the service offered this conversation to.
- `startPosition` — number — The place in line on joining, as the PBX sends it (1 = first).
- `finalPosition` — number — The place in line when the wait ended, as the PBX sends it.
- `outcome` — string **(required)** — completed | transferred | forwarded | refused | abandoned | unanswered | unknown. forwarded: sent on before anyone answered; an answered conversation that ended with the reason FORWARD is transferred. refused: the service refused the caller at the entry (reason JOINEMPTY or FULL). An open vocabulary: a client must tolerate a value not listed here.
- `disconnectReason` — string — The reason the conversation left the service, as the PBX gave it on the END event, upper-cased: HANGUP, TRANSFER, FORWARD, PICKUP, TIMEOUT, EMPTY, EXITWITHKEY, JOINEMPTY, FULL, COMPATIBILITY, UNKNOWN. Absent when the END carried none.
- `lost` — boolean — On abandoned, unanswered and refused rows: no later service conversation followed. Set on these rows only: true when this was the last service conversation of its conversation (lost; on a refused row, refusedLost), false when a later one followed (overflow on an abandoned or unanswered row).
- `totalQueueWaitMs` — number **(required)** — The total queue wait: waitMs summed over every service conversation of the same conversation, services outside the filter included.
- `serviceConversationsCount` — number **(required)** — How many service conversations the same conversation has, services outside the filter included.

**`ServiceConversationAgent`**

_Who a service agent is: a user as a member of one service._

- `id` — string **(required)** — The agent's id: the user as a member of this service.
- `name` — string — The user's display name.
- `userExtension` — string — The user's extension. An agent has no extension of its own; the same user has the same one in every service.

**`ServiceConversationCall`**

_The call side of a service conversation: the call flow it belongs to, and what only a call has._

- `callId` — string **(required)** — The call's id (its session id), shared by every flow of the call.
- `flowIndex` — number **(required)** — The call flow, as in the call flow record: the PBX's step number within the call; not guaranteed to be consecutive.
- `customer` — ServiceCustomer
  - `phone` — string **(required)**
  - `name` — string
- `ringMs` — number — From the first ring to any agent to the answer or the end; inside waitMs. Absent when no agent was rung. The call flow record calls ringing connectTime.
- `answeringAgentRingToAnswerMs` — number — From the first ring of the agent who answered to the answer. Absent when nobody answered or no ring was recorded for that agent.
- `answeringAgentRingMs` — number — How long the answering agent's phone actually rang, its rings added up. Absent when nobody answered or no ring was recorded for that agent.
- `totalQueueRingMs` — number **(required)** — The call's total ringing: ringMs summed over every service conversation of the call, services outside the filter included.

**`ServiceConversationCallTarget`**

_The service conversation of one call flow._

- `callId` — string **(required)** — The call's id, as in ServiceConversationCall.callId.
- `flowIndex` — number **(required)** — The call flow, as in ServiceConversationCall.flowIndex. _(min=0)_
- `serviceId` — string — The service, needed only in the rare case where one call flow entered two services. Absent: the service conversation that entered first.

**`ServiceConversationEntity`**

_What is specific to a kind of conversation. A client must tolerate a member it does not know._

- _oneOf_ — exactly one of:
  - **`call`**
    - `call` — ServiceConversationCall **(required)** — The call side of a service conversation: the call flow it belongs to, and what only a call has.
      - `callId` — string **(required)** — The call's id (its session id), shared by every flow of the call.
      - `flowIndex` — number **(required)** — The call flow, as in the call flow record: the PBX's step number within the call; not guaranteed to be consecutive.
      - `customer` — ServiceCustomer
        - `phone` — string **(required)**
        - `name` — string
      - `ringMs` — number — From the first ring to any agent to the answer or the end; inside waitMs. Absent when no agent was rung. The call flow record calls ringing connectTime.
      - `answeringAgentRingToAnswerMs` — number — From the first ring of the agent who answered to the answer. Absent when nobody answered or no ring was recorded for that agent.
      - `answeringAgentRingMs` — number — How long the answering agent's phone actually rang, its rings added up. Absent when nobody answered or no ring was recorded for that agent.
      - `totalQueueRingMs` — number **(required)** — The call's total ringing: ringMs summed over every service conversation of the call, services outside the filter included.

**`ServiceConversationEntityType`**

_The kinds of conversation a service handles._

- string _(enum: `call`)_

**`ServiceConversationEvent`**

_One step in the life of a service conversation, as the stream API's service-call record has it: the action, its reason, the place in line, and the ids of the agents the step concerns (relatedAgents); who those agents are is in the response's agents list. action and reason are returned upper-cased. time can be in whole seconds on some calls._

- `action` — string _(enum: `INIT`, `WAIT`, `RING`, `REJECT`, `CANCEL`, `ANSWER`, `END`)_
- `reason` — string — The raw reason the PBX gave, upper-cased; on END it is the row's disconnectReason.
- `queuePosition` — number — The place in line at this step, as the PBX sends it.
- `relatedAgents` — array — The ids of the agents this step concerns: those offered the conversation, cancelled, or answering. Who they are is in the response's agents list. Absent on a step without an agent.
  - _array of_ `string`
- `time` — string **(required)** — When the step happened. _(format=date-time)_

**`ServiceConversationNotFoundExceptionResponseContent`**

- `message` — string

**`ServiceConversationTarget`**

_Which service conversation: the member names the kind._

- _oneOf_ — exactly one of:
  - **`call`**
    - `call` — ServiceConversationCallTarget **(required)** — The service conversation of one call flow.
      - `callId` — string **(required)** — The call's id, as in ServiceConversationCall.callId.
      - `flowIndex` — number **(required)** — The call flow, as in ServiceConversationCall.flowIndex. _(min=0)_
      - `serviceId` — string — The service, needed only in the rare case where one call flow entered two services. Absent: the service conversation that entered first.

**`ServiceConversationsAgentGroup`**

- `agent` — ServiceConversationAgent **(required)** — Who a service agent is: a user as a member of one service.
  - `id` — string **(required)** — The agent's id: the user as a member of this service.
  - `name` — string — The user's display name.
  - `userExtension` — string — The user's extension. An agent has no extension of its own; the same user has the same one in every service.
- `serviceId` — string **(required)** — The service the agent is a member of.
- `serviceName` — string

**`ServiceConversationsAnsweredFigures`**

_The breakdown figures of a bucket over answered conversations. A conversation without a reported hold time is left out of every hold figure; a hold of 0 counts as not held._

- `conversations` — number **(required)** — Conversations in this bucket; summed over the buckets it is total.
- `completed` — number **(required)** — The completed ones. completed + transferred = conversations.
- `transferred` — number **(required)** — The transferred ones.
- `avgWaitMs` — number — Average wait, ring included. _(format=double)_
- `maxWaitMs` — number — The longest wait.
- `totalWaitMs` — number — Sum of the waits; avgWaitMs times conversations.
- `avgTalkAndHoldMs` — number — Average talk and hold time. _(format=double)_
- `totalTalkAndHoldMs` — number — Total talk and hold time.
- `avgHoldMs` — number — Average hold time per conversation put on hold: total hold time over the answered conversations whose hold time is above 0. It leaves out the conversations never put on hold. _(format=double)_
- `avgHoldPerAnsweredMs` — number — Average hold time per answered conversation: totalHoldMs / conversationsWithHoldData. Conversations never put on hold count with 0. _(format=double)_
- `heldRate` — number — heldConversations / conversationsWithHoldData: the share of this bucket's answered conversations with hold data that were put on hold; 0 to 1. The same formula as ListServiceUsersAggregations' heldRate; the same figure as the metrics' heldRate. _(format=double)_
- `totalHoldMs` — number — Total hold time over the conversations counted in conversationsWithHoldData.
- `conversationsWithHoldData` — number — Answered conversations for which the PBX reported a hold time, 0 included. The base of the held share.
- `heldConversations` — number — Conversations put on hold at least once.
- `totalHoldCount` — number — Times the customers were put on hold, over the conversations whose hold count is known.
- `avgHoldCount` — number — Average number of holds per conversation put on hold. _(format=double)_
- `maxHoldMs` — number — The longest single hold.
- `endedOnHold` — number — Answered conversations that ended while the caller was on hold: the caller hung up during the hold. A part of completed, not a lost call.
- `totalTalkMs` — number — Total talk time without hold (talkAndHold minus hold) over the conversations counted in conversationsWithHoldData.
- `avgTalkMs` — number — Average talk time without hold (talkAndHold minus hold) over the conversations counted in conversationsWithHoldData. _(format=double)_
- `totalAnsweringAgentRingToAnswerMs` — number — Sum of the ring-to-answer times of the answering agents, over the conversations that carry one.
- `totalAnsweringAgentRingMs` — number — Sum of the times the answering agents' phones actually rang, over the conversations that carry one.
- `avgAnsweringAgentRingToAnswerMs` — number — Average ring-to-answer time of the answering agents, over the conversations that carry one: the same conversations as totalAnsweringAgentRingToAnswerMs, which conversations can outnumber. _(format=double)_
- `avgAnsweringAgentRingMs` — number — Average time the answering agents' phones actually rang, over the conversations that carry one: the same conversations as totalAnsweringAgentRingMs, which conversations can outnumber. The same idea as ListServiceUsersAggregations' answeredRingSumMs / answeredRingCount (avgAnsweredRingSumMs), measured from different data. _(format=double)_
- `transferRate` — number — transferred / conversations: the share of this bucket's conversations that were handed on, over the bucket's own conversations (the answered ones, completed + transferred), 0 to 1. The base is the bucket, as ListServiceUsersAggregations' transferRate has the user's answered conversations. Set in every breakdown of the answered base; read per user with groupBy user. _(format=double)_
- `avgFinalPosition` — number — With groupBy service: the average queue position at answer. _(format=double)_
- `rungAbandonedOrUnanswered` — number — With groupBy user and includeRungUnanswered: the abandoned and unanswered conversations that rang this user, each once however often it rang the user, by the time the caller entered the service. A conversation that rang several users counts for each. A conversation a later service took (overflow) counts too; a conversation forwarded before the answer does not. filter.outcomes lostAbandoned and lostUnanswered keep only those no later service took. Only the conversations the filter selects: with filter.extensions, the users listed. rungAbandoned + rungUnanswered = rungAbandonedOrUnanswered. List them with ListServiceConversations, outcomes abandoned and unanswered and extensions this user; the bucket's own filter lists its answered conversations only.
- `rungAbandoned` — number — With groupBy user and includeRungUnanswered: of rungAbandonedOrUnanswered, the abandoned ones: the caller hung up, or a rule took the call out of the service, at some moment after the user's phone rang; not necessarily while it rang.
- `rungUnanswered` — number — With groupBy user and includeRungUnanswered: of rungAbandonedOrUnanswered, the unanswered ones: the service ended the conversation without an answer, also when it timed out to a later service (overflow); a conversation forwarded before the answer is not counted. The conversations do not tell whether the user's phone rang out or the user declined; ListServiceUsersAggregations (ringsFailed and ringsRejected) does.

**`ServiceConversationsBase`**

_The conversations a grouping counts._

- string _(enum: `answered`, `unanswered`)_

**`ServiceConversationsBucket`**

_One aggregation bucket: what it is (group), what it counts (figures) and the filter that lists its conversations._

- `key` — string **(required)** — Identifies the bucket within the response: the serviceId (service), the period key (period: HH:00, 1-7, YYYY-MM-DD, YYYY-Www or YYYY-MM), the agent's id (agent), the extension (user), outcome/disconnectReason (disconnectReason), or the band number from 1 (talkAndHoldTime, waitTime).
- `group` — union **(required)** — What a bucket is: the member is the one of the request's groupBy.
  - _oneOf_ — exactly one of:
    - **`service`**
      - `service` — ServiceConversationsServiceGroup **(required)**
        - `serviceId` — string **(required)**
        - `serviceName` — string — The service's name as stored with its conversations. Absent when the PBX sent none.
    - **`period`**
      - `period` — ServiceConversationsPeriodGroup **(required)**
        - `sortKey` — number **(required)** — The bucket's place in the series, counted from 1; the buckets are returned in this order.
        - `bucketStart` — string — Set with granularity day, week or month: the bucket's local start. _(format=date-time)_
    - **`agent`**
      - `agent` — ServiceConversationsAgentGroup **(required)**
        - `agent` — ServiceConversationAgent **(required)** — Who a service agent is: a user as a member of one service.
          - _(nesting depth limit — see `ServiceConversationAgent` in the Schemas appendix)_
        - `serviceId` — string **(required)** — The service the agent is a member of.
        - `serviceName` — string
    - **`user`**
      - `user` — ServiceConversationsUserGroup **(required)** — A user across every service of the filter.
        - `userExtension` — string **(required)**
        - `name` — string — A non-empty name the conversations of the window carry for this user; resolve the display name from the PBX user list by extension and use this as the fallback.
    - **`disconnectReason`**
      - `disconnectReason` — ServiceConversationsDisconnectReasonGroup **(required)**
        - `outcome` — string **(required)** — The outcome value.
        - `disconnectReason` — string — The disconnect reason beside the outcome. Absent for the conversations without one.
    - **`talkAndHoldTime`**
      - `talkAndHoldTime` — ServiceConversationsTalkAndHoldBand **(required)** — A band of talk and hold time: bandNo from 1, fromSeconds and toSeconds inclusive, toSeconds absent on the open last band.
        - `bandNo` — number **(required)**
        - `fromSeconds` — number **(required)** — Lowest whole second in the band. Band 1 starts at 1 but also holds the conversations with under 1 s.
        - `toSeconds` — number — Highest whole second in the band. Absent on the last band.
    - **`waitTime`**
      - `waitTime` — ServiceConversationsWaitBandGroup **(required)**
        - `bandNo` — number **(required)**
        - `fromSeconds` — number — Set with custom bands: the band's lower bound, seconds, exclusive (a band from 0 also holds a zero wait).
        - `withinSeconds` — number — The band's upper bound, seconds. Absent on the open last band.
- `figures` — union **(required)** — What a bucket counts. metrics: service without a base, and period. answered and unanswered: the breakdown of that base (agent, user, disconnectReason, talkAndHoldTime, and service with a base). waitBand: waitTime.
  - _oneOf_ — exactly one of:
    - **`metrics`**
      - `metrics` — ServiceConversationsMetrics **(required)** — The metrics of a set of conversations. Every figure is per service conversation: a call that went through several services counts in each with that service's own wait and ringing, and a call that enters the same service again is counted again. The rates are fractions from 0 to 1 and do not share one base; each description opens with its formula. Each rate that describes how a conversation ended is over counts.offered: answeredRate, forwardedRate, abandonedRate and unansweredRate add up to 1 with the unknown conversations, and overflowRate is the part of abandonedRate + unansweredRate that a later service conversation followed. answeredRateOfReceived and lostRateOfReceived are over counts.received, the conversations that ended in this service or were forwarded from it before the answer: they add up to 1 with the forwarded and unknown conversations. The bases follow the nature of the number: what happened during the visit is over offered, where the call's wait ended is over received. answeredWithinRate and abandonedWithinRate are over sla.eligible; transferRate is over the answered conversations, heldRate over those with hold data. So on a row over several services, or with a call that entered the same service again, answeredRate is not the share of calls answered. Over several services or periods add the counts and divide once; never average the rates. A conversation without a reported hold time is left out of every hold figure; a hold of 0 counts as not held. Over days stored before refused callers and forwards before the answer were counted apart, a request answered from the stored days reads those days as they were stored: their refused callers and their forwards are unanswered conversations in every figure, the counts, the rates, sla (eligible included), the waits and their percentiles alike, a refused caller with a wait of 0; the same holds for the wait ladder of groupBy waitTime, its eligible and its shareOfEligible. A request read call by call counts them apart on those days too. Where a member says that refused callers or forwards are outside or inside a figure, it describes the days stored since.
        - `counts` — ServiceConversationsCounts **(required)** — Conversation counts by outcome. completed + transferred + forwarded + abandoned + unanswered + unknown = offered. Refused callers are outside offered: offered + refused is every caller that reached the service. Over days stored before refused callers and forwards were counted apart, a request answered from the stored days counts them in unanswered, here and in every other figure (see ServiceConversationsMetrics); one read call by call counts them apart. Conversations whose outcome could not be determined stay in the total as a count of their own and are left out of every average and SLA figure.
          - _(nesting depth limit — see `ServiceConversationsCounts` in the Schemas appendix)_
        - `sla` — ServiceConversationsSlaCounts **(required)** — The SLA counts. Over several services or periods, add the counts first and divide once; never average the rates.
          - _(nesting depth limit — see `ServiceConversationsSlaCounts` in the Schemas appendix)_
        - `answeredRate` — number — counts.answered / counts.offered: the share of the conversations offered to the service that an agent answered. A conversation that left unanswered for a later service conversation stays in the base (see overflowRate). On a row over several services a call counts once in each service it entered, so this share falls with every service passed; answeredRateOfReceived does not. _(format=double)_
        - `forwardedRate` — number — counts.forwarded / counts.offered: the share of the offered conversations forwarded before anyone answered them. _(format=double)_
        - `abandonedRate` — number — counts.abandoned / counts.offered: the share of the offered conversations whose caller hung up before an answer. The short abandons are in it (abandonedWithinRate leaves them out). _(format=double)_
        - `unansweredRate` — number — counts.unanswered / counts.offered: the share of the offered conversations whose wait ended without an answer for a reason other than a hang-up. Abandoned conversations are not in it. _(format=double)_
        - `overflowRate` — number — counts.overflow / counts.offered: the share of the offered conversations that nobody answered here and that a later service conversation of the same call followed, in another service or in this one again, whatever happened there. A conversation forwarded before the answer is in forwardedRate; one that ended in voicemail, at an external number or at any destination that is not a service is in counts.lost. counts.overflow + counts.lost = counts.abandoned + counts.unanswered. _(format=double)_
        - `answeredRateOfReceived` — number — counts.answered / counts.received: of the conversations that ended in the service or were forwarded from it before the answer, the share an agent answered. On a row that holds the last service of its calls it is close to the share of callers answered; on a service that passes most callers on it is high over a small base, so read it with overflowRate. _(format=double)_
        - `lostRateOfReceived` — number — counts.lost / counts.received: of the conversations that ended in the service or were forwarded from it before the answer, the share that ended abandoned or unanswered here with no later service conversation of the call following it. Forwarded and unknown conversations are in the base but not in lost. A lost call is counted once, at its last service conversation, so the share does not change with the number of services the call passed through. Refused callers are in neither count (see counts.refusedLost). It describes the callers only when the selection holds the last service of their calls. _(format=double)_
        - `answeredWithinRate` — number — sla.answeredWithin / sla.eligible: the service level. _(format=double)_
        - `abandonedWithinRate` — number — sla.abandonedWithin / sla.eligible. The short abandons are outside both the numerator and the base, while abandonedRate counts them. _(format=double)_
        - `transferRate` — number — counts.transferred / counts.answered: the share of the answered conversations that were handed on. The same formula as the answered breakdown's transferRate and ListServiceUsersAggregations' transferRate. _(format=double)_
        - `heldRate` — number — heldConversations / conversationsWithHoldData: the share of the answered conversations with hold data that were put on hold. The same formula as ListServiceUsersAggregations' heldRate. _(format=double)_
        - `avgWaitMs` — number — Average wait, ring included, over the conversations whose outcome could be determined. Forwarded conversations are in it; refused callers are not. _(format=double)_
        - `maxWaitMs` — number — The longest wait over the same conversations as avgWaitMs.
        - `answeredAvgWaitMs` — number — Average wait over completed and transferred conversations. _(format=double)_
        - `answeredMaxWaitMs` — number — The longest wait over completed and transferred conversations.
        - `abandonedOrUnansweredAvgWaitMs` — number — Average wait over abandoned and unanswered conversations together. _(format=double)_
        - `abandonedOrUnansweredMaxWaitMs` — number — The longest wait over abandoned and unanswered conversations together.
        - `abandonedAvgWaitMs` — number — Average wait over abandoned conversations only: how long callers held before giving up. _(format=double)_
        - `answeredMedianWaitMs` — number — The median of the wait of the answered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service.
        - `answeredP90WaitMs` — number — The 90th percentile of the wait of the answered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service.
        - `abandonedOrUnansweredMedianWaitMs` — number — The median of the wait of the abandoned and unanswered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service. Over days stored before refused callers and forwards were counted apart, this side still holds those days' refused callers (wait 0) and forwards.
        - `abandonedOrUnansweredP90WaitMs` — number — The 90th percentile of the wait of the abandoned and unanswered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service. Over days stored before refused callers and forwards were counted apart, this side still holds those days' refused callers (wait 0) and forwards.
        - `avgTalkAndHoldMs` — number — Average talk and hold time over completed and transferred conversations. _(format=double)_
        - `totalTalkAndHoldMs` — number — Total talk and hold time over completed and transferred conversations.
        - `avgHoldMs` — number — Average hold time per conversation put on hold: total hold time over the answered conversations whose hold time is above 0. It leaves out the conversations never put on hold. _(format=double)_
        - `avgHoldPerAnsweredMs` — number — Average hold time per answered conversation: totalHoldMs / conversationsWithHoldData. Conversations never put on hold count with 0. _(format=double)_
        - `totalHoldMs` — number — Total hold time over the completed and transferred conversations counted in conversationsWithHoldData.
        - `conversationsWithHoldData` — number — Answered conversations for which the PBX reported a hold time, 0 included. The base of heldRate.
        - `heldConversations` — number — Completed and transferred conversations put on hold at least once.
        - `totalHoldCount` — number — Times the customers were put on hold, over the completed and transferred conversations whose hold count is known.
        - `avgHoldCount` — number — Average number of holds per conversation put on hold. _(format=double)_
        - `maxHoldMs` — number — The longest single hold over completed and transferred conversations.
        - `endedOnHold` — number — Answered conversations that ended while the caller was on hold: the caller hung up during the hold. A part of completed, not a lost call.
        - `avgTalkMs` — number — Average talk time without hold (talkAndHold minus hold) over the completed and transferred conversations counted in conversationsWithHoldData. _(format=double)_
        - `totalTalkMs` — number — Total talk time without hold over the completed and transferred conversations counted in conversationsWithHoldData.
        - `avgRingMs` — number — The service's ring time: from the first ring to any agent to the answer or the end, over the conversations of known outcome that rang an agent. _(format=double)_
        - `avgAnsweringAgentRingToAnswerMs` — number — From the first ring of the agent who answered to the answer, over completed and transferred conversations that carry one. _(format=double)_
        - `avgAnsweringAgentRingMs` — number — How long the answering agent's phone actually rang, over completed and transferred conversations that carry one. The same idea as ListServiceUsersAggregations' answeredRingSumMs / answeredRingCount (avgAnsweredRingSumMs), measured from different data. _(format=double)_
        - `abandonedAvgStartPosition` — number — Average queue position on entry, over abandoned conversations. _(format=double)_
        - `abandonedAvgFinalPosition` — number — Average queue position when the conversation ended, over abandoned conversations. _(format=double)_
        - `maxStartPosition` — number **(required)** — The highest place in line any caller had on joining, over every conversation; with several services, the busiest one's.
        - `maxStartPositionAnswered` — number **(required)** — The deepest place in line on joining, over completed and transferred conversations.
        - `maxStartPositionAbandonedOrUnanswered` — number **(required)** — The deepest place in line on joining, over abandoned and unanswered conversations.
        - `maxFinalPositionAbandoned` — number **(required)** — The deepest place in line when the caller hung up while waiting.
        - `maxFinalPositionUnanswered` — number **(required)** — The deepest place in line when the wait ended unanswered.
    - **`answered`**
      - `answered` — ServiceConversationsAnsweredFigures **(required)** — The breakdown figures of a bucket over answered conversations. A conversation without a reported hold time is left out of every hold figure; a hold of 0 counts as not held.
        - `conversations` — number **(required)** — Conversations in this bucket; summed over the buckets it is total.
        - `completed` — number **(required)** — The completed ones. completed + transferred = conversations.
        - `transferred` — number **(required)** — The transferred ones.
        - `avgWaitMs` — number — Average wait, ring included. _(format=double)_
        - `maxWaitMs` — number — The longest wait.
        - `totalWaitMs` — number — Sum of the waits; avgWaitMs times conversations.
        - `avgTalkAndHoldMs` — number — Average talk and hold time. _(format=double)_
        - `totalTalkAndHoldMs` — number — Total talk and hold time.
        - `avgHoldMs` — number — Average hold time per conversation put on hold: total hold time over the answered conversations whose hold time is above 0. It leaves out the conversations never put on hold. _(format=double)_
        - `avgHoldPerAnsweredMs` — number — Average hold time per answered conversation: totalHoldMs / conversationsWithHoldData. Conversations never put on hold count with 0. _(format=double)_
        - `heldRate` — number — heldConversations / conversationsWithHoldData: the share of this bucket's answered conversations with hold data that were put on hold; 0 to 1. The same formula as ListServiceUsersAggregations' heldRate; the same figure as the metrics' heldRate. _(format=double)_
        - `totalHoldMs` — number — Total hold time over the conversations counted in conversationsWithHoldData.
        - `conversationsWithHoldData` — number — Answered conversations for which the PBX reported a hold time, 0 included. The base of the held share.
        - `heldConversations` — number — Conversations put on hold at least once.
        - `totalHoldCount` — number — Times the customers were put on hold, over the conversations whose hold count is known.
        - `avgHoldCount` — number — Average number of holds per conversation put on hold. _(format=double)_
        - `maxHoldMs` — number — The longest single hold.
        - `endedOnHold` — number — Answered conversations that ended while the caller was on hold: the caller hung up during the hold. A part of completed, not a lost call.
        - `totalTalkMs` — number — Total talk time without hold (talkAndHold minus hold) over the conversations counted in conversationsWithHoldData.
        - `avgTalkMs` — number — Average talk time without hold (talkAndHold minus hold) over the conversations counted in conversationsWithHoldData. _(format=double)_
        - `totalAnsweringAgentRingToAnswerMs` — number — Sum of the ring-to-answer times of the answering agents, over the conversations that carry one.
        - `totalAnsweringAgentRingMs` — number — Sum of the times the answering agents' phones actually rang, over the conversations that carry one.
        - `avgAnsweringAgentRingToAnswerMs` — number — Average ring-to-answer time of the answering agents, over the conversations that carry one: the same conversations as totalAnsweringAgentRingToAnswerMs, which conversations can outnumber. _(format=double)_
        - `avgAnsweringAgentRingMs` — number — Average time the answering agents' phones actually rang, over the conversations that carry one: the same conversations as totalAnsweringAgentRingMs, which conversations can outnumber. The same idea as ListServiceUsersAggregations' answeredRingSumMs / answeredRingCount (avgAnsweredRingSumMs), measured from different data. _(format=double)_
        - `transferRate` — number — transferred / conversations: the share of this bucket's conversations that were handed on, over the bucket's own conversations (the answered ones, completed + transferred), 0 to 1. The base is the bucket, as ListServiceUsersAggregations' transferRate has the user's answered conversations. Set in every breakdown of the answered base; read per user with groupBy user. _(format=double)_
        - `avgFinalPosition` — number — With groupBy service: the average queue position at answer. _(format=double)_
        - `rungAbandonedOrUnanswered` — number — With groupBy user and includeRungUnanswered: the abandoned and unanswered conversations that rang this user, each once however often it rang the user, by the time the caller entered the service. A conversation that rang several users counts for each. A conversation a later service took (overflow) counts too; a conversation forwarded before the answer does not. filter.outcomes lostAbandoned and lostUnanswered keep only those no later service took. Only the conversations the filter selects: with filter.extensions, the users listed. rungAbandoned + rungUnanswered = rungAbandonedOrUnanswered. List them with ListServiceConversations, outcomes abandoned and unanswered and extensions this user; the bucket's own filter lists its answered conversations only.
        - `rungAbandoned` — number — With groupBy user and includeRungUnanswered: of rungAbandonedOrUnanswered, the abandoned ones: the caller hung up, or a rule took the call out of the service, at some moment after the user's phone rang; not necessarily while it rang.
        - `rungUnanswered` — number — With groupBy user and includeRungUnanswered: of rungAbandonedOrUnanswered, the unanswered ones: the service ended the conversation without an answer, also when it timed out to a later service (overflow); a conversation forwarded before the answer is not counted. The conversations do not tell whether the user's phone rang out or the user declined; ListServiceUsersAggregations (ringsFailed and ringsRejected) does.
    - **`unanswered`**
      - `unanswered` — ServiceConversationsUnansweredFigures **(required)** — The breakdown figures of a bucket over abandoned and unanswered conversations.
        - `conversations` — number **(required)** — Conversations in this bucket; summed over the buckets it is total.
        - `abandoned` — number — With groupBy service: the abandoned ones. abandoned + unanswered = conversations.
        - `unanswered` — number — With groupBy service: the unanswered ones.
        - `lost` — number — Those that were the last of their call.
        - `lostAbandoned` — number — Of lost, the abandoned ones.
        - `lostUnanswered` — number — Of lost, the unanswered ones.
        - `overflow` — number — Those a later service conversation followed. lost + overflow = conversations.
        - `avgWaitMs` — number — Average wait, ring included. _(format=double)_
        - `maxWaitMs` — number — The longest wait.
        - `totalWaitMs` — number — Sum of the waits; avgWaitMs times conversations.
        - `avgFinalPosition` — number — With groupBy service: the average queue position at exit, over abandoned conversations. _(format=double)_
    - **`waitBand`**
      - `waitBand` — ServiceConversationsWaitBandFigures **(required)** — The counts of one band of the cumulative wait ladder. count is cumulative (this band and every earlier one); delta is this band's own.
        - `count` — number **(required)**
        - `delta` — number **(required)**
        - `lost` — number — Base unanswered: of count, the lost conversations, cumulative.
        - `lostDelta` — number — Base unanswered: of delta, the lost conversations.
        - `overflow` — number — Base unanswered: of count, the overflow conversations, cumulative. lost + overflow = count.
        - `overflowDelta` — number — Base unanswered: of delta, the overflow conversations.
        - `shareOfEligible` — number — Base answered: count / eligible, the share of the conversations the service level counts; 0 to 1. With the band's withinSeconds as the threshold it equals answeredWithinRate when every service has that one threshold (the request sent no serviceSlaSeconds) and, with custom bands, the ladder starts at 0. Absent for the base unanswered, and when eligible is 0. _(format=double)_
- `shareOfOffered` — number — Set with groupBy disconnectReason: this bucket's conversations / offered (the output's offered), 0 to 1. Absent in every other grouping. offered counts the offered conversations of the request's filter without its outcome selection (filter.outcomes, with the lost and overflow narrowings it names); every other restriction of the filter (window with toTime, services, extensions, hours, weekdays, wait and talk ranges, disconnect reasons) is kept. With an outcome selection the buckets count only the selected conversations, so their shares are of every offered conversation, not of the selection: a selection of lost conversations gives the share of the offered conversations that were lost for each reason. The base is not the answered or unanswered base the buckets are counted over, so the shares add up to less than 1 when conversations forwarded before the answer, conversations whose outcome is unknown, or those of the other base are left out of the breakdown (see ServiceConversationsGroupBy.disconnectReason). On days stored before refused callers were counted apart, offered and the buckets are counted call by call while counts.offered of the same filter is read from the stored days, so the shares may not add up to that tile. _(format=double)_
- `filter` — ServiceConversationsFilter **(required)** — What the figures and the list are computed over: the window, the scope and the SLA thresholds. An omitted or empty list means no restriction. Members marked SLOW PATH cannot be answered from the daily pre-computed rows, so a request carrying one is computed from the individual conversations of the whole window; the list stays an index page.
  - `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
  - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day; toTime may end the last day early. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400. A period always starts at 00:00 of its first day, in the report's time zone; a start time within the first day is not supported. To report on part of a single day, use a one-day period with toTime.
    - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `toTime` — string — Time of day the last day (to) ends at, exclusive, HH:MM in timeZone; the days before it stay whole. In the service-conversation reports a conversation of the last day counts only when it entered the service's queue before this time, the moment the window's dates are judged on; in the ListServiceUsers operations the period ends at this time (ServiceUsersFilter.date). Lets a window that includes today be compared with the same span of an earlier one: Monday 00:00 to Thursday 10:15 of this week against the same of the previous week. Omitted or 24:00: the last day is whole. 00:00 is rejected with 400 (send the day before as to), and so is a one-day window whose hourRange starts at or after toTime, which could hold no conversation. In the service-conversation reports, SLOW PATH for the last day only: the earlier days are still answered from the daily rows. _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
    - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
  - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted; a PBX of another company gives empty figures. Required with a service or API-key token.
  - `serviceIds` — array — Services (call groups, queues) to include, by id. _(maxItems=1000)_
    - _array of_ `string`
  - `extensions` — array — Users to include, by extension, across every service: the conversations one of them answered, and the conversations nobody answered that rang one of them. Only all-digit extensions are accepted. SLOW PATH. _(maxItems=1000)_
    - _array of_ `string`
  - `outcomes` — array — Keep the conversations of the counts named, combined with OR; each value selects the conversations of the ServiceConversationsCounts member of the same name (answered: completed + transferred). In ListServiceConversations every selection is a real filter: offered lists every conversation except the refused callers. In ListServiceConversationsAggregations a selection that covers every offered conversation and names neither refused nor refusedLost is no filter: offered itself, any list holding offered, received with overflow, or answered with forwarded, abandoned, unanswered and unknown. Such a request is answered as the request without outcomes, from the daily rows where that one is, with every figure the same except refused and refusedLost, which are 0; with groupBy service, a service whose callers were all refused is left out, since none of its conversations is selected. A selection of refused alone, or of refused with refusedLost, is answered from the daily rows in the metrics reads that use them (without groupBy, groupBy service without a base, groupBy period except granularity hour), when no day of the window was stored before refused callers were counted apart: refused and refusedLost are counted, and every other figure is that of no conversation. A window holding an older day is read call by call. lost, overflow, received and refusedLost are judged over the whole call, whatever services the request names. SLOW PATH, except a selection the aggregations answer as no filter, and a selection of refused callers answered from the daily rows or, in the wait ladder, without any read (see ServiceConversationsGroupByWaitTime). _(maxItems=1000)_
    - _array of_ `ServiceConversationsOutcome`
  - `hourRange` — ServiceConversationsHourRange — A time-of-day window: from inclusive, to exclusive, both HH:MM (24-hour); to may be 24:00; from must be before to.
    - `from` — string **(required)** _(pattern=^([01]\d|2[0-3]):[0-5]\d$)_
    - `to` — string **(required)** _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
  - `daysOfWeek` — array — ISO weekdays to include, 1 = Monday to 7 = Sunday, judged on the queue entry time in the window's timezone. SLOW PATH.
    - _array of_ `number`
  - `waitSecondsRange` — ServiceConversationsSecondsRange — A right-closed band of seconds, as the ladders cut them: more than from and at most to, except that a band from 0 includes a zero value; to omitted means no upper bound.
    - `from` — number **(required)** _(min=0; max=216000)_
    - `to` — number _(min=1; max=216000)_
  - `talkAndHoldSecondsRange` — ServiceConversationsSecondsRange — A right-closed band of seconds, as the ladders cut them: more than from and at most to, except that a band from 0 includes a zero value; to omitted means no upper bound.
    - `from` — number **(required)** _(min=0; max=216000)_
    - `to` — number _(min=1; max=216000)_
  - `disconnectReasons` — array — Keep only the conversations with these disconnect reasons (ServiceConversation.disconnectReason); an empty string keeps the conversations without one. SLOW PATH. _(maxItems=1000)_
    - _array of_ `string`
  - `slaSeconds` — number — SLA threshold in seconds, the default for every service not named in serviceSlaSeconds. A multiple of 5 from 5 to 120; 20 when omitted. _(default=20; min=5; max=120)_
  - `serviceSlaSeconds` — array — Per-service SLA thresholds overriding slaSeconds for the services named. A duplicate serviceId is rejected with 400. _(maxItems=1000)_
    - _array of_ `ServiceSlaSeconds`
      - `serviceId` — string **(required)**
      - `slaSeconds` — number **(required)** — This service's SLA threshold, seconds; the same rules as filter.slaSeconds. _(min=5; max=120)_

**`ServiceConversationsBucketFigures`**

_What a bucket counts. metrics: service without a base, and period. answered and unanswered: the breakdown of that base (agent, user, disconnectReason, talkAndHoldTime, and service with a base). waitBand: waitTime._

- _oneOf_ — exactly one of:
  - **`metrics`**
    - `metrics` — ServiceConversationsMetrics **(required)** — The metrics of a set of conversations. Every figure is per service conversation: a call that went through several services counts in each with that service's own wait and ringing, and a call that enters the same service again is counted again. The rates are fractions from 0 to 1 and do not share one base; each description opens with its formula. Each rate that describes how a conversation ended is over counts.offered: answeredRate, forwardedRate, abandonedRate and unansweredRate add up to 1 with the unknown conversations, and overflowRate is the part of abandonedRate + unansweredRate that a later service conversation followed. answeredRateOfReceived and lostRateOfReceived are over counts.received, the conversations that ended in this service or were forwarded from it before the answer: they add up to 1 with the forwarded and unknown conversations. The bases follow the nature of the number: what happened during the visit is over offered, where the call's wait ended is over received. answeredWithinRate and abandonedWithinRate are over sla.eligible; transferRate is over the answered conversations, heldRate over those with hold data. So on a row over several services, or with a call that entered the same service again, answeredRate is not the share of calls answered. Over several services or periods add the counts and divide once; never average the rates. A conversation without a reported hold time is left out of every hold figure; a hold of 0 counts as not held. Over days stored before refused callers and forwards before the answer were counted apart, a request answered from the stored days reads those days as they were stored: their refused callers and their forwards are unanswered conversations in every figure, the counts, the rates, sla (eligible included), the waits and their percentiles alike, a refused caller with a wait of 0; the same holds for the wait ladder of groupBy waitTime, its eligible and its shareOfEligible. A request read call by call counts them apart on those days too. Where a member says that refused callers or forwards are outside or inside a figure, it describes the days stored since.
      - `counts` — ServiceConversationsCounts **(required)** — Conversation counts by outcome. completed + transferred + forwarded + abandoned + unanswered + unknown = offered. Refused callers are outside offered: offered + refused is every caller that reached the service. Over days stored before refused callers and forwards were counted apart, a request answered from the stored days counts them in unanswered, here and in every other figure (see ServiceConversationsMetrics); one read call by call counts them apart. Conversations whose outcome could not be determined stay in the total as a count of their own and are left out of every average and SLA figure.
        - `offered` — number **(required)** — Every conversation, all outcomes, unknown included, refused callers not. offered + refused is every caller that reached the service.
        - `received` — number **(required)** — The conversations that ended in this service or were forwarded from it before the answer: offered - overflow = completed + transferred + forwarded + lost + unknown.
        - `completed` — number **(required)** — Answered by an agent and kept: the disconnect reason is neither TRANSFER nor FORWARD.
        - `transferred` — number **(required)** — Answered conversations that were handed on: transferred or parked. An answered conversation that ends with the reason FORWARD is counted here: a forward exists only before the answer.
        - `answered` — number **(required)** — Conversations an agent answered: completed + transferred, the conversations that filter.outcomes answered selects. A conversation forwarded before the answer is not answered (see forwarded), nor is a refused caller. Over days stored before refused callers and forwards were counted apart it adds the stored completed and transferred counts of those days, as for every other count, so the figure reads the same on every day.
        - `forwarded` — number **(required)** — Conversations sent on before anyone answered them: forwarded by a user or a rule while the caller waited or rang. Not answered, not transferred, not lost. On days stored before this figure existed, a request answered from the stored days counts such conversations in unanswered and 0 here; a request read call by call counts them here on those days too.
        - `abandoned` — number **(required)** — Nobody answered and the disconnect reason is a hang-up: the caller hung up, or a rule took the call out of the queue.
        - `shortAbandoned` — number **(required)** — Of abandoned, the conversations whose wait, ring included, was at most 5 seconds: the caller hung up so soon that the service had no chance to answer, whether the conversation was still waiting or already ringing.
        - `unanswered` — number **(required)** — Nobody answered and the wait ended for any other reason: a timeout, no agent left to take calls while the caller waited (reason EMPTY; the same state at the entry, JOINEMPTY, makes the caller refused instead), the caller leaving by a keypad option, or a reason the classification does not name. A conversation sent on before anyone answered is in forwarded, a caller the service refused at the entry in refused.
        - `unknown` — number **(required)** — Conversations whose outcome could not be determined from their events.
        - `lost` — number **(required)** — Of abandoned and unanswered, those that were the last service conversation of their call: no later service took the caller. Refused callers are not in it: refusedLost counts them.
        - `lostAbandoned` — number **(required)** — Of lost, those that were abandoned.
        - `lostUnanswered` — number **(required)** — Of lost, those that ended unanswered. lostAbandoned + lostUnanswered = lost.
        - `lostRung` — number — Of lost, the callers for whom at least one agent's phone rang. lost - lostRung were lost before any phone rang. Absent from a row that adds up a stored day from before this figure existed, also when the row's other days are read call by call: never a partial count. A row read call by call alone has it, whatever its days.
        - `overflow` — number **(required)** — abandoned + unanswered - lost: a later service conversation of the call followed, also when that later service refused the caller.
        - `overflowAnswered` — number — Of overflow, those for which a later service conversation of the same call was answered, whatever happened after that answer. Later means any later service conversation of the call, in another service or in this one again. On a row that also holds that later service, the same call is counted there in answered too, so overflowAnswered is never to be added to answered. A call passed on by several services counts once in each of them. Counted with the same lookup of the call's later service conversations that overflow already makes, and stored in the daily rows. Absent from a row that adds up a stored day from before this figure existed, also when the row's other days are read call by call: never a partial count. A row read call by call alone has it, whatever its days.
        - `overflowLost` — number — Of overflow, those for which no later service conversation of the same call was answered and the call's last service conversation was lost there: abandoned or unanswered (that service counts it in lost) or refused (that service counts it in refusedLost). Later means any later service conversation of the call, in another service or in this one again. On a row that also holds that last service, the same call is counted there in lost or refusedLost too, so overflowLost is never to be added to lost. A call passed on by several services counts once in each of them. The rest of overflow, overflow - overflowAnswered - overflowLost, is in neither count: the call left the services by a forward before the answer, or its last service conversation has an unknown outcome. Counted with the same lookup of the call's later service conversations that overflow already makes, and stored in the daily rows. Absent from a row that adds up a stored day from before this figure existed, also when the row's other days are read call by call: never a partial count. A row read call by call alone has it, whatever its days.
        - `refused` — number **(required)** — Callers the service refused at the entry: no agent could take calls (reason JOINEMPTY), or the service already held its maximum of waiting callers (reason FULL). They never waited in the service and are in no other count, average, rate or service-level figure of this block. On days stored before refused callers were counted apart, a request answered from the stored days counts them in unanswered and 0 here; a request read call by call counts them here on those days too. 0 when filter.outcomes covers every offered conversation without naming refused or refusedLost (see ServiceConversationsFilter.outcomes).
        - `refusedLost` — number **(required)** — Of refused, those no later service conversation followed: with lost, the callers this service was the last to see and nobody answered. On days stored before refused callers were counted apart, a request answered from the stored days counts 0 here; a request read call by call counts them here on those days too. 0 when filter.outcomes covers every offered conversation without naming refused or refusedLost (see ServiceConversationsFilter.outcomes).
      - `sla` — ServiceConversationsSlaCounts **(required)** — The SLA counts. Over several services or periods, add the counts first and divide once; never average the rates.
        - `thresholdSeconds` — number **(required)** — The default threshold that applied; in a service bucket, that service's own threshold.
        - `answeredWithin` — number **(required)** — Completed or transferred conversations whose wait, ring included, is at most the threshold of their service.
        - `abandonedWithin` — number **(required)** — Abandoned conversations whose wait is at most the threshold of their service, without the short abandons.
        - `eligible` — number **(required)** — The conversations the service level counts: completed + transferred + forwarded + abandoned (minus the abandons within the first seconds) + unanswered. A conversation forwarded before the answer counts as not answered within the threshold. Refused callers and the unknown outcome are outside it.
        - `serviceSlaSeconds` — array — Present only when the request sent serviceSlaSeconds: the overrides that applied, i.e. for services with at least one conversation in the window.
          - _(nesting depth limit — see `ServiceSlaSeconds` in the Schemas appendix)_
      - `answeredRate` — number — counts.answered / counts.offered: the share of the conversations offered to the service that an agent answered. A conversation that left unanswered for a later service conversation stays in the base (see overflowRate). On a row over several services a call counts once in each service it entered, so this share falls with every service passed; answeredRateOfReceived does not. _(format=double)_
      - `forwardedRate` — number — counts.forwarded / counts.offered: the share of the offered conversations forwarded before anyone answered them. _(format=double)_
      - `abandonedRate` — number — counts.abandoned / counts.offered: the share of the offered conversations whose caller hung up before an answer. The short abandons are in it (abandonedWithinRate leaves them out). _(format=double)_
      - `unansweredRate` — number — counts.unanswered / counts.offered: the share of the offered conversations whose wait ended without an answer for a reason other than a hang-up. Abandoned conversations are not in it. _(format=double)_
      - `overflowRate` — number — counts.overflow / counts.offered: the share of the offered conversations that nobody answered here and that a later service conversation of the same call followed, in another service or in this one again, whatever happened there. A conversation forwarded before the answer is in forwardedRate; one that ended in voicemail, at an external number or at any destination that is not a service is in counts.lost. counts.overflow + counts.lost = counts.abandoned + counts.unanswered. _(format=double)_
      - `answeredRateOfReceived` — number — counts.answered / counts.received: of the conversations that ended in the service or were forwarded from it before the answer, the share an agent answered. On a row that holds the last service of its calls it is close to the share of callers answered; on a service that passes most callers on it is high over a small base, so read it with overflowRate. _(format=double)_
      - `lostRateOfReceived` — number — counts.lost / counts.received: of the conversations that ended in the service or were forwarded from it before the answer, the share that ended abandoned or unanswered here with no later service conversation of the call following it. Forwarded and unknown conversations are in the base but not in lost. A lost call is counted once, at its last service conversation, so the share does not change with the number of services the call passed through. Refused callers are in neither count (see counts.refusedLost). It describes the callers only when the selection holds the last service of their calls. _(format=double)_
      - `answeredWithinRate` — number — sla.answeredWithin / sla.eligible: the service level. _(format=double)_
      - `abandonedWithinRate` — number — sla.abandonedWithin / sla.eligible. The short abandons are outside both the numerator and the base, while abandonedRate counts them. _(format=double)_
      - `transferRate` — number — counts.transferred / counts.answered: the share of the answered conversations that were handed on. The same formula as the answered breakdown's transferRate and ListServiceUsersAggregations' transferRate. _(format=double)_
      - `heldRate` — number — heldConversations / conversationsWithHoldData: the share of the answered conversations with hold data that were put on hold. The same formula as ListServiceUsersAggregations' heldRate. _(format=double)_
      - `avgWaitMs` — number — Average wait, ring included, over the conversations whose outcome could be determined. Forwarded conversations are in it; refused callers are not. _(format=double)_
      - `maxWaitMs` — number — The longest wait over the same conversations as avgWaitMs.
      - `answeredAvgWaitMs` — number — Average wait over completed and transferred conversations. _(format=double)_
      - `answeredMaxWaitMs` — number — The longest wait over completed and transferred conversations.
      - `abandonedOrUnansweredAvgWaitMs` — number — Average wait over abandoned and unanswered conversations together. _(format=double)_
      - `abandonedOrUnansweredMaxWaitMs` — number — The longest wait over abandoned and unanswered conversations together.
      - `abandonedAvgWaitMs` — number — Average wait over abandoned conversations only: how long callers held before giving up. _(format=double)_
      - `answeredMedianWaitMs` — number — The median of the wait of the answered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service.
      - `answeredP90WaitMs` — number — The 90th percentile of the wait of the answered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service.
      - `abandonedOrUnansweredMedianWaitMs` — number — The median of the wait of the abandoned and unanswered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service. Over days stored before refused callers and forwards were counted apart, this side still holds those days' refused callers (wait 0) and forwards.
      - `abandonedOrUnansweredP90WaitMs` — number — The 90th percentile of the wait of the abandoned and unanswered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service. Over days stored before refused callers and forwards were counted apart, this side still holds those days' refused callers (wait 0) and forwards.
      - `avgTalkAndHoldMs` — number — Average talk and hold time over completed and transferred conversations. _(format=double)_
      - `totalTalkAndHoldMs` — number — Total talk and hold time over completed and transferred conversations.
      - `avgHoldMs` — number — Average hold time per conversation put on hold: total hold time over the answered conversations whose hold time is above 0. It leaves out the conversations never put on hold. _(format=double)_
      - `avgHoldPerAnsweredMs` — number — Average hold time per answered conversation: totalHoldMs / conversationsWithHoldData. Conversations never put on hold count with 0. _(format=double)_
      - `totalHoldMs` — number — Total hold time over the completed and transferred conversations counted in conversationsWithHoldData.
      - `conversationsWithHoldData` — number — Answered conversations for which the PBX reported a hold time, 0 included. The base of heldRate.
      - `heldConversations` — number — Completed and transferred conversations put on hold at least once.
      - `totalHoldCount` — number — Times the customers were put on hold, over the completed and transferred conversations whose hold count is known.
      - `avgHoldCount` — number — Average number of holds per conversation put on hold. _(format=double)_
      - `maxHoldMs` — number — The longest single hold over completed and transferred conversations.
      - `endedOnHold` — number — Answered conversations that ended while the caller was on hold: the caller hung up during the hold. A part of completed, not a lost call.
      - `avgTalkMs` — number — Average talk time without hold (talkAndHold minus hold) over the completed and transferred conversations counted in conversationsWithHoldData. _(format=double)_
      - `totalTalkMs` — number — Total talk time without hold over the completed and transferred conversations counted in conversationsWithHoldData.
      - `avgRingMs` — number — The service's ring time: from the first ring to any agent to the answer or the end, over the conversations of known outcome that rang an agent. _(format=double)_
      - `avgAnsweringAgentRingToAnswerMs` — number — From the first ring of the agent who answered to the answer, over completed and transferred conversations that carry one. _(format=double)_
      - `avgAnsweringAgentRingMs` — number — How long the answering agent's phone actually rang, over completed and transferred conversations that carry one. The same idea as ListServiceUsersAggregations' answeredRingSumMs / answeredRingCount (avgAnsweredRingSumMs), measured from different data. _(format=double)_
      - `abandonedAvgStartPosition` — number — Average queue position on entry, over abandoned conversations. _(format=double)_
      - `abandonedAvgFinalPosition` — number — Average queue position when the conversation ended, over abandoned conversations. _(format=double)_
      - `maxStartPosition` — number **(required)** — The highest place in line any caller had on joining, over every conversation; with several services, the busiest one's.
      - `maxStartPositionAnswered` — number **(required)** — The deepest place in line on joining, over completed and transferred conversations.
      - `maxStartPositionAbandonedOrUnanswered` — number **(required)** — The deepest place in line on joining, over abandoned and unanswered conversations.
      - `maxFinalPositionAbandoned` — number **(required)** — The deepest place in line when the caller hung up while waiting.
      - `maxFinalPositionUnanswered` — number **(required)** — The deepest place in line when the wait ended unanswered.
  - **`answered`**
    - `answered` — ServiceConversationsAnsweredFigures **(required)** — The breakdown figures of a bucket over answered conversations. A conversation without a reported hold time is left out of every hold figure; a hold of 0 counts as not held.
      - `conversations` — number **(required)** — Conversations in this bucket; summed over the buckets it is total.
      - `completed` — number **(required)** — The completed ones. completed + transferred = conversations.
      - `transferred` — number **(required)** — The transferred ones.
      - `avgWaitMs` — number — Average wait, ring included. _(format=double)_
      - `maxWaitMs` — number — The longest wait.
      - `totalWaitMs` — number — Sum of the waits; avgWaitMs times conversations.
      - `avgTalkAndHoldMs` — number — Average talk and hold time. _(format=double)_
      - `totalTalkAndHoldMs` — number — Total talk and hold time.
      - `avgHoldMs` — number — Average hold time per conversation put on hold: total hold time over the answered conversations whose hold time is above 0. It leaves out the conversations never put on hold. _(format=double)_
      - `avgHoldPerAnsweredMs` — number — Average hold time per answered conversation: totalHoldMs / conversationsWithHoldData. Conversations never put on hold count with 0. _(format=double)_
      - `heldRate` — number — heldConversations / conversationsWithHoldData: the share of this bucket's answered conversations with hold data that were put on hold; 0 to 1. The same formula as ListServiceUsersAggregations' heldRate; the same figure as the metrics' heldRate. _(format=double)_
      - `totalHoldMs` — number — Total hold time over the conversations counted in conversationsWithHoldData.
      - `conversationsWithHoldData` — number — Answered conversations for which the PBX reported a hold time, 0 included. The base of the held share.
      - `heldConversations` — number — Conversations put on hold at least once.
      - `totalHoldCount` — number — Times the customers were put on hold, over the conversations whose hold count is known.
      - `avgHoldCount` — number — Average number of holds per conversation put on hold. _(format=double)_
      - `maxHoldMs` — number — The longest single hold.
      - `endedOnHold` — number — Answered conversations that ended while the caller was on hold: the caller hung up during the hold. A part of completed, not a lost call.
      - `totalTalkMs` — number — Total talk time without hold (talkAndHold minus hold) over the conversations counted in conversationsWithHoldData.
      - `avgTalkMs` — number — Average talk time without hold (talkAndHold minus hold) over the conversations counted in conversationsWithHoldData. _(format=double)_
      - `totalAnsweringAgentRingToAnswerMs` — number — Sum of the ring-to-answer times of the answering agents, over the conversations that carry one.
      - `totalAnsweringAgentRingMs` — number — Sum of the times the answering agents' phones actually rang, over the conversations that carry one.
      - `avgAnsweringAgentRingToAnswerMs` — number — Average ring-to-answer time of the answering agents, over the conversations that carry one: the same conversations as totalAnsweringAgentRingToAnswerMs, which conversations can outnumber. _(format=double)_
      - `avgAnsweringAgentRingMs` — number — Average time the answering agents' phones actually rang, over the conversations that carry one: the same conversations as totalAnsweringAgentRingMs, which conversations can outnumber. The same idea as ListServiceUsersAggregations' answeredRingSumMs / answeredRingCount (avgAnsweredRingSumMs), measured from different data. _(format=double)_
      - `transferRate` — number — transferred / conversations: the share of this bucket's conversations that were handed on, over the bucket's own conversations (the answered ones, completed + transferred), 0 to 1. The base is the bucket, as ListServiceUsersAggregations' transferRate has the user's answered conversations. Set in every breakdown of the answered base; read per user with groupBy user. _(format=double)_
      - `avgFinalPosition` — number — With groupBy service: the average queue position at answer. _(format=double)_
      - `rungAbandonedOrUnanswered` — number — With groupBy user and includeRungUnanswered: the abandoned and unanswered conversations that rang this user, each once however often it rang the user, by the time the caller entered the service. A conversation that rang several users counts for each. A conversation a later service took (overflow) counts too; a conversation forwarded before the answer does not. filter.outcomes lostAbandoned and lostUnanswered keep only those no later service took. Only the conversations the filter selects: with filter.extensions, the users listed. rungAbandoned + rungUnanswered = rungAbandonedOrUnanswered. List them with ListServiceConversations, outcomes abandoned and unanswered and extensions this user; the bucket's own filter lists its answered conversations only.
      - `rungAbandoned` — number — With groupBy user and includeRungUnanswered: of rungAbandonedOrUnanswered, the abandoned ones: the caller hung up, or a rule took the call out of the service, at some moment after the user's phone rang; not necessarily while it rang.
      - `rungUnanswered` — number — With groupBy user and includeRungUnanswered: of rungAbandonedOrUnanswered, the unanswered ones: the service ended the conversation without an answer, also when it timed out to a later service (overflow); a conversation forwarded before the answer is not counted. The conversations do not tell whether the user's phone rang out or the user declined; ListServiceUsersAggregations (ringsFailed and ringsRejected) does.
  - **`unanswered`**
    - `unanswered` — ServiceConversationsUnansweredFigures **(required)** — The breakdown figures of a bucket over abandoned and unanswered conversations.
      - `conversations` — number **(required)** — Conversations in this bucket; summed over the buckets it is total.
      - `abandoned` — number — With groupBy service: the abandoned ones. abandoned + unanswered = conversations.
      - `unanswered` — number — With groupBy service: the unanswered ones.
      - `lost` — number — Those that were the last of their call.
      - `lostAbandoned` — number — Of lost, the abandoned ones.
      - `lostUnanswered` — number — Of lost, the unanswered ones.
      - `overflow` — number — Those a later service conversation followed. lost + overflow = conversations.
      - `avgWaitMs` — number — Average wait, ring included. _(format=double)_
      - `maxWaitMs` — number — The longest wait.
      - `totalWaitMs` — number — Sum of the waits; avgWaitMs times conversations.
      - `avgFinalPosition` — number — With groupBy service: the average queue position at exit, over abandoned conversations. _(format=double)_
  - **`waitBand`**
    - `waitBand` — ServiceConversationsWaitBandFigures **(required)** — The counts of one band of the cumulative wait ladder. count is cumulative (this band and every earlier one); delta is this band's own.
      - `count` — number **(required)**
      - `delta` — number **(required)**
      - `lost` — number — Base unanswered: of count, the lost conversations, cumulative.
      - `lostDelta` — number — Base unanswered: of delta, the lost conversations.
      - `overflow` — number — Base unanswered: of count, the overflow conversations, cumulative. lost + overflow = count.
      - `overflowDelta` — number — Base unanswered: of delta, the overflow conversations.
      - `shareOfEligible` — number — Base answered: count / eligible, the share of the conversations the service level counts; 0 to 1. With the band's withinSeconds as the threshold it equals answeredWithinRate when every service has that one threshold (the request sent no serviceSlaSeconds) and, with custom bands, the ladder starts at 0. Absent for the base unanswered, and when eligible is 0. _(format=double)_

**`ServiceConversationsBucketGroup`**

_What a bucket is: the member is the one of the request's groupBy._

- _oneOf_ — exactly one of:
  - **`service`**
    - `service` — ServiceConversationsServiceGroup **(required)**
      - `serviceId` — string **(required)**
      - `serviceName` — string — The service's name as stored with its conversations. Absent when the PBX sent none.
  - **`period`**
    - `period` — ServiceConversationsPeriodGroup **(required)**
      - `sortKey` — number **(required)** — The bucket's place in the series, counted from 1; the buckets are returned in this order.
      - `bucketStart` — string — Set with granularity day, week or month: the bucket's local start. _(format=date-time)_
  - **`agent`**
    - `agent` — ServiceConversationsAgentGroup **(required)**
      - `agent` — ServiceConversationAgent **(required)** — Who a service agent is: a user as a member of one service.
        - `id` — string **(required)** — The agent's id: the user as a member of this service.
        - `name` — string — The user's display name.
        - `userExtension` — string — The user's extension. An agent has no extension of its own; the same user has the same one in every service.
      - `serviceId` — string **(required)** — The service the agent is a member of.
      - `serviceName` — string
  - **`user`**
    - `user` — ServiceConversationsUserGroup **(required)** — A user across every service of the filter.
      - `userExtension` — string **(required)**
      - `name` — string — A non-empty name the conversations of the window carry for this user; resolve the display name from the PBX user list by extension and use this as the fallback.
  - **`disconnectReason`**
    - `disconnectReason` — ServiceConversationsDisconnectReasonGroup **(required)**
      - `outcome` — string **(required)** — The outcome value.
      - `disconnectReason` — string — The disconnect reason beside the outcome. Absent for the conversations without one.
  - **`talkAndHoldTime`**
    - `talkAndHoldTime` — ServiceConversationsTalkAndHoldBand **(required)** — A band of talk and hold time: bandNo from 1, fromSeconds and toSeconds inclusive, toSeconds absent on the open last band.
      - `bandNo` — number **(required)**
      - `fromSeconds` — number **(required)** — Lowest whole second in the band. Band 1 starts at 1 but also holds the conversations with under 1 s.
      - `toSeconds` — number — Highest whole second in the band. Absent on the last band.
  - **`waitTime`**
    - `waitTime` — ServiceConversationsWaitBandGroup **(required)**
      - `bandNo` — number **(required)**
      - `fromSeconds` — number — Set with custom bands: the band's lower bound, seconds, exclusive (a band from 0 also holds a zero wait).
      - `withinSeconds` — number — The band's upper bound, seconds. Absent on the open last band.

**`ServiceConversationsCounts`**

_Conversation counts by outcome. completed + transferred + forwarded + abandoned + unanswered + unknown = offered. Refused callers are outside offered: offered + refused is every caller that reached the service. Over days stored before refused callers and forwards were counted apart, a request answered from the stored days counts them in unanswered, here and in every other figure (see ServiceConversationsMetrics); one read call by call counts them apart. Conversations whose outcome could not be determined stay in the total as a count of their own and are left out of every average and SLA figure._

- `offered` — number **(required)** — Every conversation, all outcomes, unknown included, refused callers not. offered + refused is every caller that reached the service.
- `received` — number **(required)** — The conversations that ended in this service or were forwarded from it before the answer: offered - overflow = completed + transferred + forwarded + lost + unknown.
- `completed` — number **(required)** — Answered by an agent and kept: the disconnect reason is neither TRANSFER nor FORWARD.
- `transferred` — number **(required)** — Answered conversations that were handed on: transferred or parked. An answered conversation that ends with the reason FORWARD is counted here: a forward exists only before the answer.
- `answered` — number **(required)** — Conversations an agent answered: completed + transferred, the conversations that filter.outcomes answered selects. A conversation forwarded before the answer is not answered (see forwarded), nor is a refused caller. Over days stored before refused callers and forwards were counted apart it adds the stored completed and transferred counts of those days, as for every other count, so the figure reads the same on every day.
- `forwarded` — number **(required)** — Conversations sent on before anyone answered them: forwarded by a user or a rule while the caller waited or rang. Not answered, not transferred, not lost. On days stored before this figure existed, a request answered from the stored days counts such conversations in unanswered and 0 here; a request read call by call counts them here on those days too.
- `abandoned` — number **(required)** — Nobody answered and the disconnect reason is a hang-up: the caller hung up, or a rule took the call out of the queue.
- `shortAbandoned` — number **(required)** — Of abandoned, the conversations whose wait, ring included, was at most 5 seconds: the caller hung up so soon that the service had no chance to answer, whether the conversation was still waiting or already ringing.
- `unanswered` — number **(required)** — Nobody answered and the wait ended for any other reason: a timeout, no agent left to take calls while the caller waited (reason EMPTY; the same state at the entry, JOINEMPTY, makes the caller refused instead), the caller leaving by a keypad option, or a reason the classification does not name. A conversation sent on before anyone answered is in forwarded, a caller the service refused at the entry in refused.
- `unknown` — number **(required)** — Conversations whose outcome could not be determined from their events.
- `lost` — number **(required)** — Of abandoned and unanswered, those that were the last service conversation of their call: no later service took the caller. Refused callers are not in it: refusedLost counts them.
- `lostAbandoned` — number **(required)** — Of lost, those that were abandoned.
- `lostUnanswered` — number **(required)** — Of lost, those that ended unanswered. lostAbandoned + lostUnanswered = lost.
- `lostRung` — number — Of lost, the callers for whom at least one agent's phone rang. lost - lostRung were lost before any phone rang. Absent from a row that adds up a stored day from before this figure existed, also when the row's other days are read call by call: never a partial count. A row read call by call alone has it, whatever its days.
- `overflow` — number **(required)** — abandoned + unanswered - lost: a later service conversation of the call followed, also when that later service refused the caller.
- `overflowAnswered` — number — Of overflow, those for which a later service conversation of the same call was answered, whatever happened after that answer. Later means any later service conversation of the call, in another service or in this one again. On a row that also holds that later service, the same call is counted there in answered too, so overflowAnswered is never to be added to answered. A call passed on by several services counts once in each of them. Counted with the same lookup of the call's later service conversations that overflow already makes, and stored in the daily rows. Absent from a row that adds up a stored day from before this figure existed, also when the row's other days are read call by call: never a partial count. A row read call by call alone has it, whatever its days.
- `overflowLost` — number — Of overflow, those for which no later service conversation of the same call was answered and the call's last service conversation was lost there: abandoned or unanswered (that service counts it in lost) or refused (that service counts it in refusedLost). Later means any later service conversation of the call, in another service or in this one again. On a row that also holds that last service, the same call is counted there in lost or refusedLost too, so overflowLost is never to be added to lost. A call passed on by several services counts once in each of them. The rest of overflow, overflow - overflowAnswered - overflowLost, is in neither count: the call left the services by a forward before the answer, or its last service conversation has an unknown outcome. Counted with the same lookup of the call's later service conversations that overflow already makes, and stored in the daily rows. Absent from a row that adds up a stored day from before this figure existed, also when the row's other days are read call by call: never a partial count. A row read call by call alone has it, whatever its days.
- `refused` — number **(required)** — Callers the service refused at the entry: no agent could take calls (reason JOINEMPTY), or the service already held its maximum of waiting callers (reason FULL). They never waited in the service and are in no other count, average, rate or service-level figure of this block. On days stored before refused callers were counted apart, a request answered from the stored days counts them in unanswered and 0 here; a request read call by call counts them here on those days too. 0 when filter.outcomes covers every offered conversation without naming refused or refusedLost (see ServiceConversationsFilter.outcomes).
- `refusedLost` — number **(required)** — Of refused, those no later service conversation followed: with lost, the callers this service was the last to see and nobody answered. On days stored before refused callers were counted apart, a request answered from the stored days counts 0 here; a request read call by call counts them here on those days too. 0 when filter.outcomes covers every offered conversation without naming refused or refusedLost (see ServiceConversationsFilter.outcomes).

**`ServiceConversationsDate`**

_The window. Both dates are inclusive calendar days in timeZone; from == to is one day; toTime may end the last day early. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400. A period always starts at 00:00 of its first day, in the report's time zone; a start time within the first day is not supported. To report on part of a single day, use a one-day period with toTime._

- `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
- `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
- `toTime` — string — Time of day the last day (to) ends at, exclusive, HH:MM in timeZone; the days before it stay whole. In the service-conversation reports a conversation of the last day counts only when it entered the service's queue before this time, the moment the window's dates are judged on; in the ListServiceUsers operations the period ends at this time (ServiceUsersFilter.date). Lets a window that includes today be compared with the same span of an earlier one: Monday 00:00 to Thursday 10:15 of this week against the same of the previous week. Omitted or 24:00: the last day is whole. 00:00 is rejected with 400 (send the day before as to), and so is a one-day window whose hourRange starts at or after toTime, which could hold no conversation. In the service-conversation reports, SLOW PATH for the last day only: the earlier days are still answered from the daily rows. _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
- `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.

**`ServiceConversationsDisconnectReasonGroup`**

- `outcome` — string **(required)** — The outcome value.
- `disconnectReason` — string — The disconnect reason beside the outcome. Absent for the conversations without one.

**`ServiceConversationsFilter`**

_What the figures and the list are computed over: the window, the scope and the SLA thresholds. An omitted or empty list means no restriction. Members marked SLOW PATH cannot be answered from the daily pre-computed rows, so a request carrying one is computed from the individual conversations of the whole window; the list stays an index page._

- `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
- `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day; toTime may end the last day early. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400. A period always starts at 00:00 of its first day, in the report's time zone; a start time within the first day is not supported. To report on part of a single day, use a one-day period with toTime.
  - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
  - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
  - `toTime` — string — Time of day the last day (to) ends at, exclusive, HH:MM in timeZone; the days before it stay whole. In the service-conversation reports a conversation of the last day counts only when it entered the service's queue before this time, the moment the window's dates are judged on; in the ListServiceUsers operations the period ends at this time (ServiceUsersFilter.date). Lets a window that includes today be compared with the same span of an earlier one: Monday 00:00 to Thursday 10:15 of this week against the same of the previous week. Omitted or 24:00: the last day is whole. 00:00 is rejected with 400 (send the day before as to), and so is a one-day window whose hourRange starts at or after toTime, which could hold no conversation. In the service-conversation reports, SLOW PATH for the last day only: the earlier days are still answered from the daily rows. _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
  - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
- `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted; a PBX of another company gives empty figures. Required with a service or API-key token.
- `serviceIds` — array — Services (call groups, queues) to include, by id. _(maxItems=1000)_
  - _array of_ `string`
- `extensions` — array — Users to include, by extension, across every service: the conversations one of them answered, and the conversations nobody answered that rang one of them. Only all-digit extensions are accepted. SLOW PATH. _(maxItems=1000)_
  - _array of_ `string`
- `outcomes` — array — Keep the conversations of the counts named, combined with OR; each value selects the conversations of the ServiceConversationsCounts member of the same name (answered: completed + transferred). In ListServiceConversations every selection is a real filter: offered lists every conversation except the refused callers. In ListServiceConversationsAggregations a selection that covers every offered conversation and names neither refused nor refusedLost is no filter: offered itself, any list holding offered, received with overflow, or answered with forwarded, abandoned, unanswered and unknown. Such a request is answered as the request without outcomes, from the daily rows where that one is, with every figure the same except refused and refusedLost, which are 0; with groupBy service, a service whose callers were all refused is left out, since none of its conversations is selected. A selection of refused alone, or of refused with refusedLost, is answered from the daily rows in the metrics reads that use them (without groupBy, groupBy service without a base, groupBy period except granularity hour), when no day of the window was stored before refused callers were counted apart: refused and refusedLost are counted, and every other figure is that of no conversation. A window holding an older day is read call by call. lost, overflow, received and refusedLost are judged over the whole call, whatever services the request names. SLOW PATH, except a selection the aggregations answer as no filter, and a selection of refused callers answered from the daily rows or, in the wait ladder, without any read (see ServiceConversationsGroupByWaitTime). _(maxItems=1000)_
  - _array of_ `ServiceConversationsOutcome`
- `hourRange` — ServiceConversationsHourRange — A time-of-day window: from inclusive, to exclusive, both HH:MM (24-hour); to may be 24:00; from must be before to.
  - `from` — string **(required)** _(pattern=^([01]\d|2[0-3]):[0-5]\d$)_
  - `to` — string **(required)** _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
- `daysOfWeek` — array — ISO weekdays to include, 1 = Monday to 7 = Sunday, judged on the queue entry time in the window's timezone. SLOW PATH.
  - _array of_ `number`
- `waitSecondsRange` — ServiceConversationsSecondsRange — A right-closed band of seconds, as the ladders cut them: more than from and at most to, except that a band from 0 includes a zero value; to omitted means no upper bound.
  - `from` — number **(required)** _(min=0; max=216000)_
  - `to` — number _(min=1; max=216000)_
- `talkAndHoldSecondsRange` — ServiceConversationsSecondsRange — A right-closed band of seconds, as the ladders cut them: more than from and at most to, except that a band from 0 includes a zero value; to omitted means no upper bound.
  - `from` — number **(required)** _(min=0; max=216000)_
  - `to` — number _(min=1; max=216000)_
- `disconnectReasons` — array — Keep only the conversations with these disconnect reasons (ServiceConversation.disconnectReason); an empty string keeps the conversations without one. SLOW PATH. _(maxItems=1000)_
  - _array of_ `string`
- `slaSeconds` — number — SLA threshold in seconds, the default for every service not named in serviceSlaSeconds. A multiple of 5 from 5 to 120; 20 when omitted. _(default=20; min=5; max=120)_
- `serviceSlaSeconds` — array — Per-service SLA thresholds overriding slaSeconds for the services named. A duplicate serviceId is rejected with 400. _(maxItems=1000)_
  - _array of_ `ServiceSlaSeconds`
    - `serviceId` — string **(required)**
    - `slaSeconds` — number **(required)** — This service's SLA threshold, seconds; the same rules as filter.slaSeconds. _(min=5; max=120)_

**`ServiceConversationsGranularity`**

_Time-bucketing axis. WEEK is ISO-8601, Monday-start. HOUR and DAY_OF_WEEK are recurring buckets (hour of day, ISO day 1-7) over the whole window._

- string _(enum: `hour`, `day`, `week`, `month`, `dayOfWeek`)_

**`ServiceConversationsGroupBy`**

_The dimension of the aggregation buckets. Each member carries the settings of its grouping and no others._

- _oneOf_ — exactly one of:
  - **`service`**
    - `service` — ServiceConversationsGroupByService **(required)**
      - `base` — string — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
  - **`period`**
    - `period` — ServiceConversationsGroupByPeriod **(required)**
      - `granularity` — string **(required)** — Time-bucketing axis. WEEK is ISO-8601, Monday-start. HOUR and DAY_OF_WEEK are recurring buckets (hour of day, ISO day 1-7) over the whole window. _(enum: `hour`, `day`, `week`, `month`, `dayOfWeek`)_
  - **`agent`**
    - `agent` — ServiceConversationsGroupByNoSettings **(required)** — A grouping without settings.
  - **`user`**
    - `user` — ServiceConversationsGroupByUser **(required)**
      - `includeRungUnanswered` — boolean — Also count, per user, the abandoned and unanswered conversations that rang the user (rungAbandonedOrUnanswered, rungAbandoned, rungUnanswered in the answered figures), and return a bucket for a user they rang who answered none: its answered counts are 0. Such buckets count toward the limit of 1000 buckets. Such a bucket's filter lists the user's answered conversations, so it matches none: list those conversations with outcomes abandoned and unanswered and extensions the user. Read in the same request and the same read of the window as the answered conversations. Off when omitted.
  - **`disconnectReason`**
    - `disconnectReason` — ServiceConversationsGroupByDisconnectReason **(required)**
      - `base` — string **(required)** — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
  - **`talkAndHoldTime`**
    - `talkAndHoldTime` — ServiceConversationsGroupByTalkAndHoldTime **(required)** — The ladder of talk and hold time: bandSteps bands of bandSeconds seconds, the last one open-ended; 20 x 7 by default.
      - `bandSeconds` — number _(default=20; min=1; max=3600)_
      - `bandSteps` — number _(default=7; min=1; max=60)_
  - **`waitTime`**
    - `waitTime` — ServiceConversationsGroupByWaitTime **(required)** — The wait ladder: bandSteps bands of bandSeconds seconds, the last one open-ended; 20 x 7 by default. bandSeconds must be a multiple of 5 and the closed bands must end at or under 120 s, else 400. With bands, the custom bands are counted instead and bandSeconds and bandSteps are ignored. With a selection of refused callers alone (filter.outcomes that selects refused callers only), the ladder has zero in every band, total 0 and, on the base answered, eligible 0, without reading the conversations: a refused caller never waited.
      - `base` — string **(required)** — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
      - `bandSeconds` — number _(default=20; min=5; max=120)_
      - `bandSteps` — number _(default=7; min=1; max=60)_
      - `bands` — array — Custom bands with uneven edges: in ascending order and contiguous, each band starting where the previous one ends (its fromSeconds equal to the previous band's toSeconds); only the last may leave toSeconds out. Anything else is rejected with 400. The buckets are one per band, in this order, count cumulative from the first band, and total is the conversations of the base within the bands. Every edge must be a multiple of 5 s at or under 120 s (an open last band may start at 120), else 400: the bands are served from the daily rows like the ladder. waitPercentiles is returned with custom bands too, over the whole base and not only the conversations inside the bands (see ListServiceConversationsAggregationsOutput.waitPercentiles). _(minItems=1; maxItems=20)_
        - _array of_ `ServiceConversationsWaitBand`
          - _(nesting depth limit — see `ServiceConversationsWaitBand` in the Schemas appendix)_

**`ServiceConversationsGroupByDisconnectReason`**

- `base` — string **(required)** — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_

**`ServiceConversationsGroupByNoSettings`**

_A grouping without settings._

- ServiceConversationsGroupByNoSettings

**`ServiceConversationsGroupByPeriod`**

- `granularity` — string **(required)** — Time-bucketing axis. WEEK is ISO-8601, Monday-start. HOUR and DAY_OF_WEEK are recurring buckets (hour of day, ISO day 1-7) over the whole window. _(enum: `hour`, `day`, `week`, `month`, `dayOfWeek`)_

**`ServiceConversationsGroupByService`**

- `base` — string — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_

**`ServiceConversationsGroupByTalkAndHoldTime`**

_The ladder of talk and hold time: bandSteps bands of bandSeconds seconds, the last one open-ended; 20 x 7 by default._

- `bandSeconds` — number _(default=20; min=1; max=3600)_
- `bandSteps` — number _(default=7; min=1; max=60)_

**`ServiceConversationsGroupByUser`**

- `includeRungUnanswered` — boolean — Also count, per user, the abandoned and unanswered conversations that rang the user (rungAbandonedOrUnanswered, rungAbandoned, rungUnanswered in the answered figures), and return a bucket for a user they rang who answered none: its answered counts are 0. Such buckets count toward the limit of 1000 buckets. Such a bucket's filter lists the user's answered conversations, so it matches none: list those conversations with outcomes abandoned and unanswered and extensions the user. Read in the same request and the same read of the window as the answered conversations. Off when omitted.

**`ServiceConversationsGroupByWaitTime`**

_The wait ladder: bandSteps bands of bandSeconds seconds, the last one open-ended; 20 x 7 by default. bandSeconds must be a multiple of 5 and the closed bands must end at or under 120 s, else 400. With bands, the custom bands are counted instead and bandSeconds and bandSteps are ignored. With a selection of refused callers alone (filter.outcomes that selects refused callers only), the ladder has zero in every band, total 0 and, on the base answered, eligible 0, without reading the conversations: a refused caller never waited._

- `base` — string **(required)** — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
- `bandSeconds` — number _(default=20; min=5; max=120)_
- `bandSteps` — number _(default=7; min=1; max=60)_
- `bands` — array — Custom bands with uneven edges: in ascending order and contiguous, each band starting where the previous one ends (its fromSeconds equal to the previous band's toSeconds); only the last may leave toSeconds out. Anything else is rejected with 400. The buckets are one per band, in this order, count cumulative from the first band, and total is the conversations of the base within the bands. Every edge must be a multiple of 5 s at or under 120 s (an open last band may start at 120), else 400: the bands are served from the daily rows like the ladder. waitPercentiles is returned with custom bands too, over the whole base and not only the conversations inside the bands (see ListServiceConversationsAggregationsOutput.waitPercentiles). _(minItems=1; maxItems=20)_
  - _array of_ `ServiceConversationsWaitBand`
    - `fromSeconds` — number **(required)** _(min=0; max=216000)_
    - `toSeconds` — number — Above fromSeconds. Absent: every longer wait; only on the last band. _(min=1; max=216000)_

**`ServiceConversationsHourRange`**

_A time-of-day window: from inclusive, to exclusive, both HH:MM (24-hour); to may be 24:00; from must be before to._

- `from` — string **(required)** _(pattern=^([01]\d|2[0-3]):[0-5]\d$)_
- `to` — string **(required)** _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_

**`ServiceConversationsMetrics`**

_The metrics of a set of conversations. Every figure is per service conversation: a call that went through several services counts in each with that service's own wait and ringing, and a call that enters the same service again is counted again. The rates are fractions from 0 to 1 and do not share one base; each description opens with its formula. Each rate that describes how a conversation ended is over counts.offered: answeredRate, forwardedRate, abandonedRate and unansweredRate add up to 1 with the unknown conversations, and overflowRate is the part of abandonedRate + unansweredRate that a later service conversation followed. answeredRateOfReceived and lostRateOfReceived are over counts.received, the conversations that ended in this service or were forwarded from it before the answer: they add up to 1 with the forwarded and unknown conversations. The bases follow the nature of the number: what happened during the visit is over offered, where the call's wait ended is over received. answeredWithinRate and abandonedWithinRate are over sla.eligible; transferRate is over the answered conversations, heldRate over those with hold data. So on a row over several services, or with a call that entered the same service again, answeredRate is not the share of calls answered. Over several services or periods add the counts and divide once; never average the rates. A conversation without a reported hold time is left out of every hold figure; a hold of 0 counts as not held. Over days stored before refused callers and forwards before the answer were counted apart, a request answered from the stored days reads those days as they were stored: their refused callers and their forwards are unanswered conversations in every figure, the counts, the rates, sla (eligible included), the waits and their percentiles alike, a refused caller with a wait of 0; the same holds for the wait ladder of groupBy waitTime, its eligible and its shareOfEligible. A request read call by call counts them apart on those days too. Where a member says that refused callers or forwards are outside or inside a figure, it describes the days stored since._

- `counts` — ServiceConversationsCounts **(required)** — Conversation counts by outcome. completed + transferred + forwarded + abandoned + unanswered + unknown = offered. Refused callers are outside offered: offered + refused is every caller that reached the service. Over days stored before refused callers and forwards were counted apart, a request answered from the stored days counts them in unanswered, here and in every other figure (see ServiceConversationsMetrics); one read call by call counts them apart. Conversations whose outcome could not be determined stay in the total as a count of their own and are left out of every average and SLA figure.
  - `offered` — number **(required)** — Every conversation, all outcomes, unknown included, refused callers not. offered + refused is every caller that reached the service.
  - `received` — number **(required)** — The conversations that ended in this service or were forwarded from it before the answer: offered - overflow = completed + transferred + forwarded + lost + unknown.
  - `completed` — number **(required)** — Answered by an agent and kept: the disconnect reason is neither TRANSFER nor FORWARD.
  - `transferred` — number **(required)** — Answered conversations that were handed on: transferred or parked. An answered conversation that ends with the reason FORWARD is counted here: a forward exists only before the answer.
  - `answered` — number **(required)** — Conversations an agent answered: completed + transferred, the conversations that filter.outcomes answered selects. A conversation forwarded before the answer is not answered (see forwarded), nor is a refused caller. Over days stored before refused callers and forwards were counted apart it adds the stored completed and transferred counts of those days, as for every other count, so the figure reads the same on every day.
  - `forwarded` — number **(required)** — Conversations sent on before anyone answered them: forwarded by a user or a rule while the caller waited or rang. Not answered, not transferred, not lost. On days stored before this figure existed, a request answered from the stored days counts such conversations in unanswered and 0 here; a request read call by call counts them here on those days too.
  - `abandoned` — number **(required)** — Nobody answered and the disconnect reason is a hang-up: the caller hung up, or a rule took the call out of the queue.
  - `shortAbandoned` — number **(required)** — Of abandoned, the conversations whose wait, ring included, was at most 5 seconds: the caller hung up so soon that the service had no chance to answer, whether the conversation was still waiting or already ringing.
  - `unanswered` — number **(required)** — Nobody answered and the wait ended for any other reason: a timeout, no agent left to take calls while the caller waited (reason EMPTY; the same state at the entry, JOINEMPTY, makes the caller refused instead), the caller leaving by a keypad option, or a reason the classification does not name. A conversation sent on before anyone answered is in forwarded, a caller the service refused at the entry in refused.
  - `unknown` — number **(required)** — Conversations whose outcome could not be determined from their events.
  - `lost` — number **(required)** — Of abandoned and unanswered, those that were the last service conversation of their call: no later service took the caller. Refused callers are not in it: refusedLost counts them.
  - `lostAbandoned` — number **(required)** — Of lost, those that were abandoned.
  - `lostUnanswered` — number **(required)** — Of lost, those that ended unanswered. lostAbandoned + lostUnanswered = lost.
  - `lostRung` — number — Of lost, the callers for whom at least one agent's phone rang. lost - lostRung were lost before any phone rang. Absent from a row that adds up a stored day from before this figure existed, also when the row's other days are read call by call: never a partial count. A row read call by call alone has it, whatever its days.
  - `overflow` — number **(required)** — abandoned + unanswered - lost: a later service conversation of the call followed, also when that later service refused the caller.
  - `overflowAnswered` — number — Of overflow, those for which a later service conversation of the same call was answered, whatever happened after that answer. Later means any later service conversation of the call, in another service or in this one again. On a row that also holds that later service, the same call is counted there in answered too, so overflowAnswered is never to be added to answered. A call passed on by several services counts once in each of them. Counted with the same lookup of the call's later service conversations that overflow already makes, and stored in the daily rows. Absent from a row that adds up a stored day from before this figure existed, also when the row's other days are read call by call: never a partial count. A row read call by call alone has it, whatever its days.
  - `overflowLost` — number — Of overflow, those for which no later service conversation of the same call was answered and the call's last service conversation was lost there: abandoned or unanswered (that service counts it in lost) or refused (that service counts it in refusedLost). Later means any later service conversation of the call, in another service or in this one again. On a row that also holds that last service, the same call is counted there in lost or refusedLost too, so overflowLost is never to be added to lost. A call passed on by several services counts once in each of them. The rest of overflow, overflow - overflowAnswered - overflowLost, is in neither count: the call left the services by a forward before the answer, or its last service conversation has an unknown outcome. Counted with the same lookup of the call's later service conversations that overflow already makes, and stored in the daily rows. Absent from a row that adds up a stored day from before this figure existed, also when the row's other days are read call by call: never a partial count. A row read call by call alone has it, whatever its days.
  - `refused` — number **(required)** — Callers the service refused at the entry: no agent could take calls (reason JOINEMPTY), or the service already held its maximum of waiting callers (reason FULL). They never waited in the service and are in no other count, average, rate or service-level figure of this block. On days stored before refused callers were counted apart, a request answered from the stored days counts them in unanswered and 0 here; a request read call by call counts them here on those days too. 0 when filter.outcomes covers every offered conversation without naming refused or refusedLost (see ServiceConversationsFilter.outcomes).
  - `refusedLost` — number **(required)** — Of refused, those no later service conversation followed: with lost, the callers this service was the last to see and nobody answered. On days stored before refused callers were counted apart, a request answered from the stored days counts 0 here; a request read call by call counts them here on those days too. 0 when filter.outcomes covers every offered conversation without naming refused or refusedLost (see ServiceConversationsFilter.outcomes).
- `sla` — ServiceConversationsSlaCounts **(required)** — The SLA counts. Over several services or periods, add the counts first and divide once; never average the rates.
  - `thresholdSeconds` — number **(required)** — The default threshold that applied; in a service bucket, that service's own threshold.
  - `answeredWithin` — number **(required)** — Completed or transferred conversations whose wait, ring included, is at most the threshold of their service.
  - `abandonedWithin` — number **(required)** — Abandoned conversations whose wait is at most the threshold of their service, without the short abandons.
  - `eligible` — number **(required)** — The conversations the service level counts: completed + transferred + forwarded + abandoned (minus the abandons within the first seconds) + unanswered. A conversation forwarded before the answer counts as not answered within the threshold. Refused callers and the unknown outcome are outside it.
  - `serviceSlaSeconds` — array — Present only when the request sent serviceSlaSeconds: the overrides that applied, i.e. for services with at least one conversation in the window.
    - _array of_ `ServiceSlaSeconds`
      - `serviceId` — string **(required)**
      - `slaSeconds` — number **(required)** — This service's SLA threshold, seconds; the same rules as filter.slaSeconds. _(min=5; max=120)_
- `answeredRate` — number — counts.answered / counts.offered: the share of the conversations offered to the service that an agent answered. A conversation that left unanswered for a later service conversation stays in the base (see overflowRate). On a row over several services a call counts once in each service it entered, so this share falls with every service passed; answeredRateOfReceived does not. _(format=double)_
- `forwardedRate` — number — counts.forwarded / counts.offered: the share of the offered conversations forwarded before anyone answered them. _(format=double)_
- `abandonedRate` — number — counts.abandoned / counts.offered: the share of the offered conversations whose caller hung up before an answer. The short abandons are in it (abandonedWithinRate leaves them out). _(format=double)_
- `unansweredRate` — number — counts.unanswered / counts.offered: the share of the offered conversations whose wait ended without an answer for a reason other than a hang-up. Abandoned conversations are not in it. _(format=double)_
- `overflowRate` — number — counts.overflow / counts.offered: the share of the offered conversations that nobody answered here and that a later service conversation of the same call followed, in another service or in this one again, whatever happened there. A conversation forwarded before the answer is in forwardedRate; one that ended in voicemail, at an external number or at any destination that is not a service is in counts.lost. counts.overflow + counts.lost = counts.abandoned + counts.unanswered. _(format=double)_
- `answeredRateOfReceived` — number — counts.answered / counts.received: of the conversations that ended in the service or were forwarded from it before the answer, the share an agent answered. On a row that holds the last service of its calls it is close to the share of callers answered; on a service that passes most callers on it is high over a small base, so read it with overflowRate. _(format=double)_
- `lostRateOfReceived` — number — counts.lost / counts.received: of the conversations that ended in the service or were forwarded from it before the answer, the share that ended abandoned or unanswered here with no later service conversation of the call following it. Forwarded and unknown conversations are in the base but not in lost. A lost call is counted once, at its last service conversation, so the share does not change with the number of services the call passed through. Refused callers are in neither count (see counts.refusedLost). It describes the callers only when the selection holds the last service of their calls. _(format=double)_
- `answeredWithinRate` — number — sla.answeredWithin / sla.eligible: the service level. _(format=double)_
- `abandonedWithinRate` — number — sla.abandonedWithin / sla.eligible. The short abandons are outside both the numerator and the base, while abandonedRate counts them. _(format=double)_
- `transferRate` — number — counts.transferred / counts.answered: the share of the answered conversations that were handed on. The same formula as the answered breakdown's transferRate and ListServiceUsersAggregations' transferRate. _(format=double)_
- `heldRate` — number — heldConversations / conversationsWithHoldData: the share of the answered conversations with hold data that were put on hold. The same formula as ListServiceUsersAggregations' heldRate. _(format=double)_
- `avgWaitMs` — number — Average wait, ring included, over the conversations whose outcome could be determined. Forwarded conversations are in it; refused callers are not. _(format=double)_
- `maxWaitMs` — number — The longest wait over the same conversations as avgWaitMs.
- `answeredAvgWaitMs` — number — Average wait over completed and transferred conversations. _(format=double)_
- `answeredMaxWaitMs` — number — The longest wait over completed and transferred conversations.
- `abandonedOrUnansweredAvgWaitMs` — number — Average wait over abandoned and unanswered conversations together. _(format=double)_
- `abandonedOrUnansweredMaxWaitMs` — number — The longest wait over abandoned and unanswered conversations together.
- `abandonedAvgWaitMs` — number — Average wait over abandoned conversations only: how long callers held before giving up. _(format=double)_
- `answeredMedianWaitMs` — number — The median of the wait of the answered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service.
- `answeredP90WaitMs` — number — The 90th percentile of the wait of the answered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service.
- `abandonedOrUnansweredMedianWaitMs` — number — The median of the wait of the abandoned and unanswered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service. Over days stored before refused callers and forwards were counted apart, this side still holds those days' refused callers (wait 0) and forwards.
- `abandonedOrUnansweredP90WaitMs` — number — The 90th percentile of the wait of the abandoned and unanswered conversations of this service, interpolated inside its five-second step: within 5 seconds of the exact value. Absent above 120 seconds and when there is none. Present on the rows of groupBy service. Over days stored before refused callers and forwards were counted apart, this side still holds those days' refused callers (wait 0) and forwards.
- `avgTalkAndHoldMs` — number — Average talk and hold time over completed and transferred conversations. _(format=double)_
- `totalTalkAndHoldMs` — number — Total talk and hold time over completed and transferred conversations.
- `avgHoldMs` — number — Average hold time per conversation put on hold: total hold time over the answered conversations whose hold time is above 0. It leaves out the conversations never put on hold. _(format=double)_
- `avgHoldPerAnsweredMs` — number — Average hold time per answered conversation: totalHoldMs / conversationsWithHoldData. Conversations never put on hold count with 0. _(format=double)_
- `totalHoldMs` — number — Total hold time over the completed and transferred conversations counted in conversationsWithHoldData.
- `conversationsWithHoldData` — number — Answered conversations for which the PBX reported a hold time, 0 included. The base of heldRate.
- `heldConversations` — number — Completed and transferred conversations put on hold at least once.
- `totalHoldCount` — number — Times the customers were put on hold, over the completed and transferred conversations whose hold count is known.
- `avgHoldCount` — number — Average number of holds per conversation put on hold. _(format=double)_
- `maxHoldMs` — number — The longest single hold over completed and transferred conversations.
- `endedOnHold` — number — Answered conversations that ended while the caller was on hold: the caller hung up during the hold. A part of completed, not a lost call.
- `avgTalkMs` — number — Average talk time without hold (talkAndHold minus hold) over the completed and transferred conversations counted in conversationsWithHoldData. _(format=double)_
- `totalTalkMs` — number — Total talk time without hold over the completed and transferred conversations counted in conversationsWithHoldData.
- `avgRingMs` — number — The service's ring time: from the first ring to any agent to the answer or the end, over the conversations of known outcome that rang an agent. _(format=double)_
- `avgAnsweringAgentRingToAnswerMs` — number — From the first ring of the agent who answered to the answer, over completed and transferred conversations that carry one. _(format=double)_
- `avgAnsweringAgentRingMs` — number — How long the answering agent's phone actually rang, over completed and transferred conversations that carry one. The same idea as ListServiceUsersAggregations' answeredRingSumMs / answeredRingCount (avgAnsweredRingSumMs), measured from different data. _(format=double)_
- `abandonedAvgStartPosition` — number — Average queue position on entry, over abandoned conversations. _(format=double)_
- `abandonedAvgFinalPosition` — number — Average queue position when the conversation ended, over abandoned conversations. _(format=double)_
- `maxStartPosition` — number **(required)** — The highest place in line any caller had on joining, over every conversation; with several services, the busiest one's.
- `maxStartPositionAnswered` — number **(required)** — The deepest place in line on joining, over completed and transferred conversations.
- `maxStartPositionAbandonedOrUnanswered` — number **(required)** — The deepest place in line on joining, over abandoned and unanswered conversations.
- `maxFinalPositionAbandoned` — number **(required)** — The deepest place in line when the caller hung up while waiting.
- `maxFinalPositionUnanswered` — number **(required)** — The deepest place in line when the wait ended unanswered.

**`ServiceConversationsOutcome`**

_The count names filter.outcomes accepts, each selecting the conversations of the ServiceConversationsCounts member of the same name (answered: completed + transferred)._

- string _(enum: `offered`, `received`, `answered`, `completed`, `transferred`, `forwarded`, `abandoned`, `unanswered`, `unknown`, `lost`, `lostAbandoned`, `lostUnanswered`, … (+3))_

**`ServiceConversationsPeriodGroup`**

- `sortKey` — number **(required)** — The bucket's place in the series, counted from 1; the buckets are returned in this order.
- `bucketStart` — string — Set with granularity day, week or month: the bucket's local start. _(format=date-time)_

**`ServiceConversationsSecondsRange`**

_A right-closed band of seconds, as the ladders cut them: more than from and at most to, except that a band from 0 includes a zero value; to omitted means no upper bound._

- `from` — number **(required)** _(min=0; max=216000)_
- `to` — number _(min=1; max=216000)_

**`ServiceConversationsServiceGroup`**

- `serviceId` — string **(required)**
- `serviceName` — string — The service's name as stored with its conversations. Absent when the PBX sent none.

**`ServiceConversationsSlaCounts`**

_The SLA counts. Over several services or periods, add the counts first and divide once; never average the rates._

- `thresholdSeconds` — number **(required)** — The default threshold that applied; in a service bucket, that service's own threshold.
- `answeredWithin` — number **(required)** — Completed or transferred conversations whose wait, ring included, is at most the threshold of their service.
- `abandonedWithin` — number **(required)** — Abandoned conversations whose wait is at most the threshold of their service, without the short abandons.
- `eligible` — number **(required)** — The conversations the service level counts: completed + transferred + forwarded + abandoned (minus the abandons within the first seconds) + unanswered. A conversation forwarded before the answer counts as not answered within the threshold. Refused callers and the unknown outcome are outside it.
- `serviceSlaSeconds` — array — Present only when the request sent serviceSlaSeconds: the overrides that applied, i.e. for services with at least one conversation in the window.
  - _array of_ `ServiceSlaSeconds`
    - `serviceId` — string **(required)**
    - `slaSeconds` — number **(required)** — This service's SLA threshold, seconds; the same rules as filter.slaSeconds. _(min=5; max=120)_

**`ServiceConversationsTalkAndHoldBand`**

_A band of talk and hold time: bandNo from 1, fromSeconds and toSeconds inclusive, toSeconds absent on the open last band._

- `bandNo` — number **(required)**
- `fromSeconds` — number **(required)** — Lowest whole second in the band. Band 1 starts at 1 but also holds the conversations with under 1 s.
- `toSeconds` — number — Highest whole second in the band. Absent on the last band.

**`ServiceConversationsUnansweredFigures`**

_The breakdown figures of a bucket over abandoned and unanswered conversations._

- `conversations` — number **(required)** — Conversations in this bucket; summed over the buckets it is total.
- `abandoned` — number — With groupBy service: the abandoned ones. abandoned + unanswered = conversations.
- `unanswered` — number — With groupBy service: the unanswered ones.
- `lost` — number — Those that were the last of their call.
- `lostAbandoned` — number — Of lost, the abandoned ones.
- `lostUnanswered` — number — Of lost, the unanswered ones.
- `overflow` — number — Those a later service conversation followed. lost + overflow = conversations.
- `avgWaitMs` — number — Average wait, ring included. _(format=double)_
- `maxWaitMs` — number — The longest wait.
- `totalWaitMs` — number — Sum of the waits; avgWaitMs times conversations.
- `avgFinalPosition` — number — With groupBy service: the average queue position at exit, over abandoned conversations. _(format=double)_

**`ServiceConversationsUserGroup`**

_A user across every service of the filter._

- `userExtension` — string **(required)**
- `name` — string — A non-empty name the conversations of the window carry for this user; resolve the display name from the PBX user list by extension and use this as the fallback.

**`ServiceConversationsWaitBand`**

_A custom wait band in whole seconds, right-closed like filter.waitSecondsRange: a wait of more than fromSeconds and at most toSeconds; a band from 0 also holds a zero wait. toSeconds absent: open-ended. The ranges below are those of filter.waitSecondsRange; the server accepts only edges that are multiples of 5 s at or under 120 s (an open last band may start at 120) and answers 400 for any other (see ServiceConversationsGroupByWaitTime.bands)._

- `fromSeconds` — number **(required)** _(min=0; max=216000)_
- `toSeconds` — number — Above fromSeconds. Absent: every longer wait; only on the last band. _(min=1; max=216000)_

**`ServiceConversationsWaitBandFigures`**

_The counts of one band of the cumulative wait ladder. count is cumulative (this band and every earlier one); delta is this band's own._

- `count` — number **(required)**
- `delta` — number **(required)**
- `lost` — number — Base unanswered: of count, the lost conversations, cumulative.
- `lostDelta` — number — Base unanswered: of delta, the lost conversations.
- `overflow` — number — Base unanswered: of count, the overflow conversations, cumulative. lost + overflow = count.
- `overflowDelta` — number — Base unanswered: of delta, the overflow conversations.
- `shareOfEligible` — number — Base answered: count / eligible, the share of the conversations the service level counts; 0 to 1. With the band's withinSeconds as the threshold it equals answeredWithinRate when every service has that one threshold (the request sent no serviceSlaSeconds) and, with custom bands, the ladder starts at 0. Absent for the base unanswered, and when eligible is 0. _(format=double)_

**`ServiceConversationsWaitBandGroup`**

- `bandNo` — number **(required)**
- `fromSeconds` — number — Set with custom bands: the band's lower bound, seconds, exclusive (a band from 0 also holds a zero wait).
- `withinSeconds` — number — The band's upper bound, seconds. Absent on the open last band.

**`ServiceConversationsWaitPercentiles`**

_Percentiles of the wait, ring included, over the conversations of a wait ladder's base, with the bandSeconds ladder or with custom bands: the same figures for the same filter whichever bands are asked, since they come from the five-second wait histogram the bands are counted from and cover every conversation of the base, also one that lies outside custom bands that do not start at 0. A value is interpolated within its five seconds; a percentile that falls above 120 s, the histogram's last closed slot, is absent, as are both when the base has no conversation._

- `medianWaitMs` — number — Half of the conversations waited at most this long.
- `p90WaitMs` — number — Nine in ten of the conversations waited at most this long.

**`ServiceCustomer`**

- `phone` — string **(required)**
- `name` — string

**`ServiceSlaSeconds`**

_One service's SLA threshold._

- `serviceId` — string **(required)**
- `slaSeconds` — number **(required)** — This service's SLA threshold, seconds; the same rules as filter.slaSeconds. _(min=5; max=120)_

**`ServiceUnavailableExceptionResponseContent`**

_The service is temporarily unable to handle the request; retry later._

- `message` — string **(required)**

**`ServiceUserEvent`**

_One event of a user's timeline. Events of one user at one instant are ordered so that what ends comes before what begins._

- `time` — string **(required)** — When it happened. A session or a pause that began before the period starts at the period's start here; one still going at the period's end has no end event. _(format=date-time)_
- `userExtension` — string **(required)**
- `kind` — string **(required)** — The kinds of events on a user's timeline. _(enum: `sessionStart`, `sessionEnd`, `pauseStart`, `pauseEnd`, `partialPauseStart`, `partialPauseEnd`, `wrapUpStart`, `wrapUpEnd`, `otherServicesTalkStart`, `otherServicesTalkEnd`, `conversationAnswer`, `conversationEnd`, … (+1))_
- `services` — array **(required)** — The service of a conversation or a ring; for a session event the services the user was in, for a pause or partial pause event those the user was paused in, for a wrap-up event those in wrap-up, at that moment (just before it for an end).
  - _array of_ `ServiceUserEventService`
    - `serviceId` — string **(required)**
    - `serviceName` — string — The service's name as stored with the agent's latest row in that service. Absent when the PBX sent none.
- `sessionStartReason` — string — How a session started. _(enum: `register`, `join`, `unpause`, `conversationAnswer`)_
- `openAtPeriodStart` — boolean — sessionStart only: true when the session was already open at the period's start; the row is then placed at the period's start.
- `sessionEndReason` — string — How a session ended. _(enum: `leaveAllServices`, `connectionLost`, `inactivity`, `pauseOverInactivityTimeout`)_
- `pauseReason` — string — pauseStart and pauseEnd: the pause's reason, as in ServiceUserPauseReason.pauseReason. Absent when the rows carry none.
- `pauseMessage` — string — pauseStart and pauseEnd: the pause's message as the PBX sent it, such as the text the user gave with DND or AWAY. Absent when there is none.
- `entity` — union — What is specific to a kind of conversation on a timeline row. A client must tolerate a member it does not know.
  - _oneOf_ — exactly one of:
    - **`call`**
      - `call` — ServiceUserEventCall **(required)** — The call of a timeline row.
        - `callId` — string **(required)** — The call's id (its session id), as in ServiceConversationCall.callId.
        - `flowIndex` — number — The call flow the service conversation belongs to, as in ServiceConversationCall.flowIndex: with callId it opens the call's record (GetCall).
        - `customer` — ServiceCustomer
          - _(nesting depth limit — see `ServiceCustomer` in the Schemas appendix)_
- `ringOutcome` — string — How one ring of an agent ended. _(enum: `answered`, `answeredElsewhere`, `failed`, `serviceTimedOut`, `rejected`, `movedElsewhere`, `abandoned`)_
- `talkAndHoldMs` — number — conversationEnd only: the conversation's talk and hold time, from the answer to the end.
- `disconnectReason` — string — conversationEnd only: the reason the conversation left the service, as in ServiceConversation.disconnectReason: HANGUP, TRANSFER, FORWARD, PICKUP and the others listed there. Absent when the end carried none.
- `durationMs` — number — sessionEnd, pauseEnd, partialPauseEnd, wrapUpEnd and otherServicesTalkEnd: the length of what ended, its part inside the period. On pauseEnd, partialPauseEnd and wrapUpEnd it is the whole stretch, the moments of a conversation included, so these durations do not add up to pauseMs or partialPauseMs when a conversation overlaps a pause, nor for a pause that outlasted the inactivity timeout. On ring: the ring's length, from its start to its end; absent when its start is not reported. Absent on the other events.

**`ServiceUserEventCall`**

_The call of a timeline row._

- `callId` — string **(required)** — The call's id (its session id), as in ServiceConversationCall.callId.
- `flowIndex` — number — The call flow the service conversation belongs to, as in ServiceConversationCall.flowIndex: with callId it opens the call's record (GetCall).
- `customer` — ServiceCustomer
  - `phone` — string **(required)**
  - `name` — string

**`ServiceUserEventEntity`**

_What is specific to a kind of conversation on a timeline row. A client must tolerate a member it does not know._

- _oneOf_ — exactly one of:
  - **`call`**
    - `call` — ServiceUserEventCall **(required)** — The call of a timeline row.
      - `callId` — string **(required)** — The call's id (its session id), as in ServiceConversationCall.callId.
      - `flowIndex` — number — The call flow the service conversation belongs to, as in ServiceConversationCall.flowIndex: with callId it opens the call's record (GetCall).
      - `customer` — ServiceCustomer
        - `phone` — string **(required)**
        - `name` — string

**`ServiceUserEventKind`**

_The kinds of events on a user's timeline._

- string _(enum: `sessionStart`, `sessionEnd`, `pauseStart`, `pauseEnd`, `partialPauseStart`, `partialPauseEnd`, `wrapUpStart`, `wrapUpEnd`, `otherServicesTalkStart`, `otherServicesTalkEnd`, `conversationAnswer`, `conversationEnd`, … (+1))_

**`ServiceUserEventService`**

_A service of a timeline row._

- `serviceId` — string **(required)**
- `serviceName` — string — The service's name as stored with the agent's latest row in that service. Absent when the PBX sent none.

**`ServiceUserEventsOrder`**

- string _(enum: `oldestFirst`, `newestFirst`)_

**`ServiceUserFigures`**

_One user's figures over the period, in two groups: rings, counted from the user's rings, and time, computed from the user's sessions. A group the request did not ask for (ListServiceUsersAggregationsInput.figureGroups) is absent; a group that is present is whole. With groupBy, the ring figures come per period in buckets instead of rings._

- `userExtension` — string **(required)**
- `rings` — ServiceUserRingFigures — The figures counted from a user's rings: the user's answered conversations and the rings the user did not answer, by the time the ring ended. Cheap: read from the ring rows only. In ServiceUsersTotals, the sums over the users, except the talk and hold percentiles, which are taken over the conversations of every user together (not a percentile of the users' figures), and the averages and rates, which divide the totals' own sums. A conversation without a reported hold time is left out of every hold figure; a hold of 0 counts as not held.
  - `answered` — number **(required)** — Conversations the user answered, by the time of the answer inside the period. A conversation whose end never reached the cloud is not stored at all, and is not counted. ListServiceUsersRings with figures answered and the same filter lists them.
  - `completed` — number **(required)** — Of answered, the conversations not handed on: answered - transferred. ListServiceUsersRings with figures completed and the same filter lists them.
  - `transferred` — number **(required)** — Of answered, the conversations that were handed on: those that ended with the disconnect reason TRANSFER or FORWARD. An answered conversation that ends with FORWARD is counted here: a forward exists only before the answer. ListServiceUsersRings with figures transferred and the same filter lists them.
  - `totalTalkAndHoldMs` — number **(required)** — Talk and hold time of the conversations counted in answered, each whole, from the answer to the end of the service conversation, hold included. Averages per conversation use this figure. Being whole, it does not add up with the time figures to sessionMs when a conversation crosses the period's start or end, or outlives its session; ServiceUserTimeFigures.talkAndHoldInSessionsMs is the part that does.
  - `ringsFailed` — number **(required)** — The user's rings that ended unanswered on the user's side, and those the service ended by giving up on the call (serviceTimedOut), by the time the ring ended. A conversation the user answered on a later ring of the same service visit still leaves its earlier unanswered rings in this count. A ring the user declined is in ringsRejected instead. A ring that ended within about a second of the caller hanging up can be counted as abandoned instead, and two rings in that second as one. ListServiceUsersRings with figures ringsFailed and the same filter lists these rings.
  - `ringsRejected` — number **(required)** — Rings the user declined, by the time the ring ended: the phone declined the ring or answered busy, also a busy the phone sent by its own setting while the user was on another call. A ring declined within about a second before the caller hung up is counted in ringsAbandoned instead, and one declined within about a second before the service gave up on the call in ringsFailed. ListServiceUsersRings with figures ringsRejected and the same filter lists these rings.
  - `ringsAnsweredElsewhere` — number **(required)** — Rings that ended because someone else answered the conversation (answeredElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsAnsweredElsewhere and the same filter lists these rings.
  - `ringsMovedElsewhere` — number **(required)** — Rings that ended because the conversation was transferred or forwarded elsewhere (movedElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsMovedElsewhere and the same filter lists these rings.
  - `ringsAbandoned` — number **(required)** — Rings that ended because the caller left the service (abandoned), by the time the ring ended. ListServiceUsersRings with figures ringsAbandoned and the same filter lists these rings.
  - `answeredLastRingMs` — number — Of answered, the length of the ring the user answered, summed: the stored length of each answered ring, from its start to its end, which for an answered ring is the answer. Only the rings counted in answeredLastRingCount; answeredLastRingMs / answeredLastRingCount is the average ring before an answer.
  - `answeredLastRingCount` — number **(required)** — Of answered, the conversations whose ring has a stored length: the rings answeredLastRingMs adds up. A ring has none when the PBX did not report when it started.
  - `answeredRingSumMs` — number — Of answered, every ring of the user for the conversation up to the answer, summed: the user's phone may have rung several times for the same conversation in the same service visit; this adds those rings up to the answer, the pauses between them not counted. Only the conversations counted in answeredRingCount; answeredRingSumMs / answeredRingCount is the average ring time before an answer, every ring counted. Equal to answeredLastRingMs for a user rung once per visit. The same idea as the queue report's answering-agent ring (ListServiceConversationsAggregations totalAnsweringAgentRingMs and avgAnsweringAgentRingMs), measured from different data.
  - `answeredRingCount` — number **(required)** — Of answered, the conversations whose ring sum is stored: the ones answeredRingSumMs adds up. It is not stored when one of the user's rings for that visit has no stored length (see answeredLastRingCount).
  - `totalHoldMs` — number — Of answered, the hold time of the conversations counted in conversationsWithHoldData, summed: the time the customer was on hold from the answer to the end of the service conversation, as ListServiceConversationsAggregations counts the same conversations' totalHoldMs. Part of totalTalkAndHoldMs. totalHoldMs / heldConversations is the average hold of a held conversation; totalHoldMs / conversationsWithHoldData the average over the conversations with hold data.
  - `conversationsWithHoldData` — number **(required)** — Of answered, the conversations for which the PBX reported a hold time, 0 included: the base of the hold figures. None is reported when the user answered the conversation again later in the same service visit (only the first answer carries it).
  - `heldConversations` — number **(required)** — Of conversationsWithHoldData, those put on hold at least once.
  - `totalTalkMs` — number — Of answered, the talk time without hold (talk and hold minus hold) of the conversations counted in conversationsWithHoldData, summed. totalTalkMs / conversationsWithHoldData is the average talk without hold. Short conversations and quick transfers still measure talk and hold.
  - `ringsMissed` — number **(required)** — ringsFailed + ringsRejected: the user's missed rings, those that ended unanswered on the user's side, those the service ended by giving up on the call (serviceTimedOut) and those the user declined. The rings someone else ended (ringsAnsweredElsewhere, ringsMovedElsewhere, ringsAbandoned) are not the user's and are not in it. In the totals, the sum over the users.
  - `avgHoldMs` — number — Average hold time per conversation put on hold: totalHoldMs / heldConversations. It leaves out the conversations never put on hold. _(format=double)_
  - `avgHoldPerAnsweredMs` — number — Average hold time per answered conversation: totalHoldMs / conversationsWithHoldData. Conversations never put on hold count with 0. _(format=double)_
  - `heldRate` — number — heldConversations / conversationsWithHoldData: the share of the answered conversations with hold data that were put on hold; 0 to 1. _(format=double)_
  - `avgTalkMs` — number — Average talk time without hold per answered conversation: totalTalkMs / conversationsWithHoldData. _(format=double)_
  - `avgAnsweredLastRingMs` — number — Average length of the ring the user answered: answeredLastRingMs / answeredLastRingCount. _(format=double)_
  - `avgAnsweredRingSumMs` — number — Average of the user's rings for a conversation up to the answer, every ring counted: answeredRingSumMs / answeredRingCount. _(format=double)_
  - `ringsAnsweredRate` — number — answered / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user answered; 0 to 1. Over rings, unlike the queue report's answeredRate, which is over service conversations. _(format=double)_
  - `ringsRejectedRate` — number — ringsRejected / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user declined, over the same denominator as ringsAnsweredRate; 0 to 1. In the totals, the totals' own ringsRejected over their own denominator, never an average of the users' rates; also per period. _(format=double)_
  - `transferRate` — number — transferred / answered: the share of the answered conversations that were handed on; 0 to 1. In the totals, the totals' own transferred over their own answered; also per period. _(format=double)_
  - `avgTalkAndHoldMs` — number — Average talk and hold time per answered conversation, each whole as in totalTalkAndHoldMs: totalTalkAndHoldMs / answered. In the totals, the totals' own sums; also per period. _(format=double)_
  - `medianTalkAndHoldMs` — number — Present when the request's include has talkStats: the median talk and hold time of the conversations counted in answered, each whole as in totalTalkAndHoldMs, interpolated between the two middle ones and rounded to the millisecond.
  - `p90TalkAndHoldMs` — number — Present when the request's include has talkStats: the 90th percentile of the same talk and hold times, interpolated and rounded as medianTalkAndHoldMs.
  - `maxTalkAndHoldMs` — number — Present when the request's include has talkStats: the longest of the same talk and hold times.
  - `shortConversations` — number — Present when the request's include has talkStats: of answered, the conversations with talk and hold under shortConversationSeconds. A transferred conversation under both thresholds counts here and in quickTransfers. ListServiceUsersRings with figures shortConversations, the same threshold and the same filter lists them.
  - `quickTransfers` — number — Present when the request's include has talkStats: of transferred, the conversations with talk and hold under quickTransferSeconds; exactly the threshold is not under it. A conversation under both thresholds counts here and in shortConversations. ListServiceUsersRings with figures quickTransfers, the same threshold and the same filter lists them.
  - `shortConversationRate` — number — Present when the request's include has talkStats: shortConversations / answered, the share of the answered conversations that were short, for the shortConversationSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_
  - `quickTransferRate` — number — Present when the request's include has talkStats: quickTransfers / transferred, the share of the transferred conversations that were quick, for the quickTransferSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_
- `time` — ServiceUserTimeFigures — The figures of a user's sessions, computed on each request from the user's status changes with the two session timers of the filter. Inside the sessions each moment is counted once, in this order: talk and hold, wrap-up, pause, partial pause, talk in other services (when asked for), idle. A moment of a pause that overlaps a conversation is talk, not pause; counts are not changed by this.
  - `sessions` — number **(required)** — Sessions with time inside the period. A session of no length is not counted.
  - `sessionMs` — number **(required)** — Time in session inside the period. Sessions are per user, whatever the number of services, so they never overlap. See filter.sessionInactivitySeconds for what keeps a session open.
  - `inactiveMs` — number **(required)** — Time of the period outside the user's sessions: the period's length, up to now for a period that has not ended, minus sessionMs.
  - `pauses` — number **(required)** — Stretches during which the user was paused in every service, inside a session; a change of the pause reason does not split a stretch, except the end of a wrap-up. A stretch that began as a wrap-up is not a pause: it is wrap-up time while the wrap-up reason holds, and a pause set during the wrap-up is a pause of its own from the wrap-up's end, under its reason.
  - `pauseMs` — number **(required)** — Time paused in every service, inside sessions, all reasons together, wrap-up excluded and the moments of a conversation excluded. A pause longer than the inactivity timeout ends the session at its start and counts nothing.
  - `partialPauseMs` — number **(required)** — Time partially paused, inside sessions: paused in some services, with the phone available in the others. Wrap-up and conversation moments excluded: a wrap-up in one service of a user in several is wrap-up time.
  - `wrapUpMs` — number **(required)** — Time a service of the user was paused with the PBX's wrap-up reason, inside sessions, counted once where wrap-ups in several services overlap, conversation moments excluded. Not pause time, also for a user in one service, whom a wrap-up pauses fully. A pause whose reason was typed by hand as "Wrap-up time" counts here too.
  - `wrapUps` — number **(required)** — Wrap-ups with time inside a session in the period: the stretches in which a service of the user was paused with the PBX's wrap-up reason, wrap-ups in several services that overlap counted once. A wrap-up set by hand, and the wrap-up of a conversation answered before the period, count too. A wrap-up longer than the inactivity timeout that pauses the user in every service ends the session at its start: it is on the timeline and counts nothing here.
  - `talkAndHoldInSessionsMs` — number **(required)** — The moments of talk and hold inside the user's sessions and the period: ServiceUserRingFigures.totalTalkAndHoldMs cut to both, so computed from the rings and the sessions together. The part of a conversation after its session ended is in no session and not here. With wrapUpMs, pauseMs, partialPauseMs, otherServicesTalkAndHoldMs and idleMs it adds up to sessionMs.
  - `otherServicesTalkAndHoldMs` — number — Present when the request set includeOtherServicesTalk: the moments inside the sessions and the period in which the user talked in an answered conversation of a service outside filter.serviceIds, taken out of idleMs. A moment that is talk in a listed service, wrap-up, pause or partial pause counts there instead. 0 without filter.serviceIds.
  - `idleMs` — number **(required)** — Session time in which the user was in none of the states above.
  - `avgWrapUpMs` — number — Average wrap-up: wrapUpMs / wrapUps. Present with the time figures; not per period. _(format=double)_
  - `avgHandleMs` — number — Average handle time per answered conversation: talk and hold plus wrap-up, over answered: (ServiceUserRingFigures.totalTalkAndHoldMs + wrapUpMs) / ServiceUserRingFigures.answered. Present when both the ring and the time figures are asked; not per period. _(format=double)_
  - `occupancyRate` — number — Occupancy: (talkAndHoldInSessionsMs + wrapUpMs) / (sessionMs - pauseMs), the share of the session time outside full pauses that the user spent in talk and hold or in wrap-up; 0 to 1. talkAndHoldInSessionsMs is the talk and hold inside the sessions, not the whole conversations of ServiceUserRingFigures.totalTalkAndHoldMs. Present with the time figures; not per period. Absent when sessionMs - pauseMs is 0 or less. _(format=double)_
  - `pauseReasons` — array — Present when the request's include has pauseReasons: the user's pauses per pause reason, as ListServiceUsersPauses returns them without the messages, by reason; an empty list for a user without a pause. Their pauses and pauseMs add up to the user's pauses and pauseMs.
    - _array of_ `ServiceUserPauseReasonFigures`
      - `pauseReason` — string — The pause reason, as in ServiceUserPauseReason.pauseReason. Absent when the rows carry no reason.
      - `pauses` — number **(required)** — Pauses with this reason, counted as in ServiceUserTimeFigures.pauses.
      - `pauseMs` — number **(required)** — Their time, as in ServiceUserTimeFigures.pauseMs.
  - `sessionDays` — array — Present when the request's include has sessionDays: the user's first and last session of each day with session time inside the period, in day order; a day without session time has no entry, and a user without a session gets an empty list. Each day is cut as a one-day period: a session over midnight is on both days, so the days' sessions can add up to more than sessions. With lookBackInconclusive true, the user's first session in the period may have begun before the period, earlier than the activity the reports read, unless between that activity and the session's start the user left every service, lost the connection for longer than the connection recovery window, or went without an event for longer than the inactivity timeout. Such a session's start is not known, and firstSessionStartedAt is absent on each day it is the first session of. The start of every later session is known.
    - _array of_ `ServiceUserSessionDay`
      - `day` — string **(required)** — The day, YYYY-MM-DD in the response's timeZone. _(pattern=^\d{4}-\d{2}-\d{2}$)_
      - `firstSessionStartedAt` — string — When the day's first session started. Absent when that session was already open at the day's start or at the period's start, and, when lookBackInconclusive is true, when it may have begun before the period, earlier than the reports read (see ServiceUserTimeFigures.sessionDays). _(format=date-time)_
      - `lastSessionEndedAt` — string — When the day's last session ended. Absent when that session was still open at the day's end, at the period's end (toTime) or now. _(format=date-time)_
      - `sessions` — number **(required)** — Sessions with time inside that day.
  - `lookBackInconclusive` — boolean **(required)** — True when the activity read before the period shows neither a session start nor a session end: a session open at the period's start may have begun earlier than the reports read, and its start is then missed.
- `buckets` — array — Present with groupBy: the user's ring figures per period, one bucket for every period of the request's window in time order, a period without a ring with zero counts.
  - _array of_ `ServiceUsersBucket`
    - `key` — string **(required)** — The period key: YYYY-MM-DD for granularity day, in the response's timeZone.
    - `group` — union **(required)** — What a bucket is: the member is the one of the request's groupBy.
      - _oneOf_ — exactly one of:
        - **`period`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
    - `rings` — ServiceUserRingFigures **(required)** — The figures counted from a user's rings: the user's answered conversations and the rings the user did not answer, by the time the ring ended. Cheap: read from the ring rows only. In ServiceUsersTotals, the sums over the users, except the talk and hold percentiles, which are taken over the conversations of every user together (not a percentile of the users' figures), and the averages and rates, which divide the totals' own sums. A conversation without a reported hold time is left out of every hold figure; a hold of 0 counts as not held.
      - `answered` — number **(required)** — Conversations the user answered, by the time of the answer inside the period. A conversation whose end never reached the cloud is not stored at all, and is not counted. ListServiceUsersRings with figures answered and the same filter lists them.
      - `completed` — number **(required)** — Of answered, the conversations not handed on: answered - transferred. ListServiceUsersRings with figures completed and the same filter lists them.
      - `transferred` — number **(required)** — Of answered, the conversations that were handed on: those that ended with the disconnect reason TRANSFER or FORWARD. An answered conversation that ends with FORWARD is counted here: a forward exists only before the answer. ListServiceUsersRings with figures transferred and the same filter lists them.
      - `totalTalkAndHoldMs` — number **(required)** — Talk and hold time of the conversations counted in answered, each whole, from the answer to the end of the service conversation, hold included. Averages per conversation use this figure. Being whole, it does not add up with the time figures to sessionMs when a conversation crosses the period's start or end, or outlives its session; ServiceUserTimeFigures.talkAndHoldInSessionsMs is the part that does.
      - `ringsFailed` — number **(required)** — The user's rings that ended unanswered on the user's side, and those the service ended by giving up on the call (serviceTimedOut), by the time the ring ended. A conversation the user answered on a later ring of the same service visit still leaves its earlier unanswered rings in this count. A ring the user declined is in ringsRejected instead. A ring that ended within about a second of the caller hanging up can be counted as abandoned instead, and two rings in that second as one. ListServiceUsersRings with figures ringsFailed and the same filter lists these rings.
      - `ringsRejected` — number **(required)** — Rings the user declined, by the time the ring ended: the phone declined the ring or answered busy, also a busy the phone sent by its own setting while the user was on another call. A ring declined within about a second before the caller hung up is counted in ringsAbandoned instead, and one declined within about a second before the service gave up on the call in ringsFailed. ListServiceUsersRings with figures ringsRejected and the same filter lists these rings.
      - `ringsAnsweredElsewhere` — number **(required)** — Rings that ended because someone else answered the conversation (answeredElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsAnsweredElsewhere and the same filter lists these rings.
      - `ringsMovedElsewhere` — number **(required)** — Rings that ended because the conversation was transferred or forwarded elsewhere (movedElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsMovedElsewhere and the same filter lists these rings.
      - `ringsAbandoned` — number **(required)** — Rings that ended because the caller left the service (abandoned), by the time the ring ended. ListServiceUsersRings with figures ringsAbandoned and the same filter lists these rings.
      - `answeredLastRingMs` — number — Of answered, the length of the ring the user answered, summed: the stored length of each answered ring, from its start to its end, which for an answered ring is the answer. Only the rings counted in answeredLastRingCount; answeredLastRingMs / answeredLastRingCount is the average ring before an answer.
      - `answeredLastRingCount` — number **(required)** — Of answered, the conversations whose ring has a stored length: the rings answeredLastRingMs adds up. A ring has none when the PBX did not report when it started.
      - `answeredRingSumMs` — number — Of answered, every ring of the user for the conversation up to the answer, summed: the user's phone may have rung several times for the same conversation in the same service visit; this adds those rings up to the answer, the pauses between them not counted. Only the conversations counted in answeredRingCount; answeredRingSumMs / answeredRingCount is the average ring time before an answer, every ring counted. Equal to answeredLastRingMs for a user rung once per visit. The same idea as the queue report's answering-agent ring (ListServiceConversationsAggregations totalAnsweringAgentRingMs and avgAnsweringAgentRingMs), measured from different data.
      - `answeredRingCount` — number **(required)** — Of answered, the conversations whose ring sum is stored: the ones answeredRingSumMs adds up. It is not stored when one of the user's rings for that visit has no stored length (see answeredLastRingCount).
      - `totalHoldMs` — number — Of answered, the hold time of the conversations counted in conversationsWithHoldData, summed: the time the customer was on hold from the answer to the end of the service conversation, as ListServiceConversationsAggregations counts the same conversations' totalHoldMs. Part of totalTalkAndHoldMs. totalHoldMs / heldConversations is the average hold of a held conversation; totalHoldMs / conversationsWithHoldData the average over the conversations with hold data.
      - `conversationsWithHoldData` — number **(required)** — Of answered, the conversations for which the PBX reported a hold time, 0 included: the base of the hold figures. None is reported when the user answered the conversation again later in the same service visit (only the first answer carries it).
      - `heldConversations` — number **(required)** — Of conversationsWithHoldData, those put on hold at least once.
      - `totalTalkMs` — number — Of answered, the talk time without hold (talk and hold minus hold) of the conversations counted in conversationsWithHoldData, summed. totalTalkMs / conversationsWithHoldData is the average talk without hold. Short conversations and quick transfers still measure talk and hold.
      - `ringsMissed` — number **(required)** — ringsFailed + ringsRejected: the user's missed rings, those that ended unanswered on the user's side, those the service ended by giving up on the call (serviceTimedOut) and those the user declined. The rings someone else ended (ringsAnsweredElsewhere, ringsMovedElsewhere, ringsAbandoned) are not the user's and are not in it. In the totals, the sum over the users.
      - `avgHoldMs` — number — Average hold time per conversation put on hold: totalHoldMs / heldConversations. It leaves out the conversations never put on hold. _(format=double)_
      - `avgHoldPerAnsweredMs` — number — Average hold time per answered conversation: totalHoldMs / conversationsWithHoldData. Conversations never put on hold count with 0. _(format=double)_
      - `heldRate` — number — heldConversations / conversationsWithHoldData: the share of the answered conversations with hold data that were put on hold; 0 to 1. _(format=double)_
      - `avgTalkMs` — number — Average talk time without hold per answered conversation: totalTalkMs / conversationsWithHoldData. _(format=double)_
      - `avgAnsweredLastRingMs` — number — Average length of the ring the user answered: answeredLastRingMs / answeredLastRingCount. _(format=double)_
      - `avgAnsweredRingSumMs` — number — Average of the user's rings for a conversation up to the answer, every ring counted: answeredRingSumMs / answeredRingCount. _(format=double)_
      - `ringsAnsweredRate` — number — answered / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user answered; 0 to 1. Over rings, unlike the queue report's answeredRate, which is over service conversations. _(format=double)_
      - `ringsRejectedRate` — number — ringsRejected / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user declined, over the same denominator as ringsAnsweredRate; 0 to 1. In the totals, the totals' own ringsRejected over their own denominator, never an average of the users' rates; also per period. _(format=double)_
      - `transferRate` — number — transferred / answered: the share of the answered conversations that were handed on; 0 to 1. In the totals, the totals' own transferred over their own answered; also per period. _(format=double)_
      - `avgTalkAndHoldMs` — number — Average talk and hold time per answered conversation, each whole as in totalTalkAndHoldMs: totalTalkAndHoldMs / answered. In the totals, the totals' own sums; also per period. _(format=double)_
      - `medianTalkAndHoldMs` — number — Present when the request's include has talkStats: the median talk and hold time of the conversations counted in answered, each whole as in totalTalkAndHoldMs, interpolated between the two middle ones and rounded to the millisecond.
      - `p90TalkAndHoldMs` — number — Present when the request's include has talkStats: the 90th percentile of the same talk and hold times, interpolated and rounded as medianTalkAndHoldMs.
      - `maxTalkAndHoldMs` — number — Present when the request's include has talkStats: the longest of the same talk and hold times.
      - `shortConversations` — number — Present when the request's include has talkStats: of answered, the conversations with talk and hold under shortConversationSeconds. A transferred conversation under both thresholds counts here and in quickTransfers. ListServiceUsersRings with figures shortConversations, the same threshold and the same filter lists them.
      - `quickTransfers` — number — Present when the request's include has talkStats: of transferred, the conversations with talk and hold under quickTransferSeconds; exactly the threshold is not under it. A conversation under both thresholds counts here and in shortConversations. ListServiceUsersRings with figures quickTransfers, the same threshold and the same filter lists them.
      - `shortConversationRate` — number — Present when the request's include has talkStats: shortConversations / answered, the share of the answered conversations that were short, for the shortConversationSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_
      - `quickTransferRate` — number — Present when the request's include has talkStats: quickTransfers / transferred, the share of the transferred conversations that were quick, for the quickTransferSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_

**`ServiceUserPauseMessage`**

_The pauses of one user and reason that carried one message._

- `pauseMessage` — string — The message the pause began with, such as the text the user gave with DND or AWAY, trimmed. Messages that differ only in letter case or in spaces around them are one entry, shown as one of their spellings. Absent for the pauses without a message, and on the otherMessages entry.
- `otherMessages` — boolean **(required)** — True on the one entry that gathers the messages beyond the first 10.
- `pauses` — number **(required)** — Pauses with this message, counted as in ServiceUserTimeFigures.pauses.
- `pauseMs` — number **(required)** — Their time, as in ServiceUserTimeFigures.pauseMs.

**`ServiceUserPauseReason`**

_One user's pauses with one reason._

- `userExtension` — string **(required)**
- `pauseReason` — string — The pause reason as the PBX sent it: AWAY or DND (the user's status), Manual change (a pause made in the service with no reason given), Auto-Pause on no answer (the service paused the agent after a ring the agent did not answer), or any other reason the PBX was given with the pause. The wrap-up reason is not here: it is wrapUpMs. A pause whose reason changed counts under the reason it began with; a pause set during a wrap-up counts under its own reason. Absent when the rows carry no reason.
- `pauses` — number **(required)** — Pauses with this reason, counted as in ServiceUserTimeFigures.pauses.
- `pauseMs` — number **(required)** — Their time, as in ServiceUserTimeFigures.pauseMs.
- `messages` — array **(required)** — The same pauses by their message, most pauses first: at most 10 entries with a message of their own, one entry for the pauses without a message (never folded into the rest), and the remaining messages together in one last entry (otherMessages). Their pauses and pauseMs add up to the row's.
  - _array of_ `ServiceUserPauseMessage`
    - `pauseMessage` — string — The message the pause began with, such as the text the user gave with DND or AWAY, trimmed. Messages that differ only in letter case or in spaces around them are one entry, shown as one of their spellings. Absent for the pauses without a message, and on the otherMessages entry.
    - `otherMessages` — boolean **(required)** — True on the one entry that gathers the messages beyond the first 10.
    - `pauses` — number **(required)** — Pauses with this message, counted as in ServiceUserTimeFigures.pauses.
    - `pauseMs` — number **(required)** — Their time, as in ServiceUserTimeFigures.pauseMs.

**`ServiceUserPauseReasonFigures`**

_One user's pauses with one reason, without the messages: ServiceUserPauseReason's figures._

- `pauseReason` — string — The pause reason, as in ServiceUserPauseReason.pauseReason. Absent when the rows carry no reason.
- `pauses` — number **(required)** — Pauses with this reason, counted as in ServiceUserTimeFigures.pauses.
- `pauseMs` — number **(required)** — Their time, as in ServiceUserTimeFigures.pauseMs.

**`ServiceUserRing`**

_One ring of one agent in one queue visit, as the ring figures count it._

- `ringEndedAt` — string **(required)** — When the ring ended, the time the figures count it by; for an answered ring, about the answer. _(format=date-time)_
- `userExtension` — string **(required)**
- `serviceId` — string **(required)** — The service (call group, queue) the ring was for.
- `entity` — union **(required)** — What is specific to a kind of conversation on a timeline row. A client must tolerate a member it does not know.
  - _oneOf_ — exactly one of:
    - **`call`**
      - `call` — ServiceUserEventCall **(required)** — The call of a timeline row.
        - `callId` — string **(required)** — The call's id (its session id), as in ServiceConversationCall.callId.
        - `flowIndex` — number — The call flow the service conversation belongs to, as in ServiceConversationCall.flowIndex: with callId it opens the call's record (GetCall).
        - `customer` — ServiceCustomer
          - _(nesting depth limit — see `ServiceCustomer` in the Schemas appendix)_
- `ringOutcome` — string **(required)** — How one ring of an agent ended. _(enum: `answered`, `answeredElsewhere`, `failed`, `serviceTimedOut`, `rejected`, `movedElsewhere`, `abandoned`)_
- `ringStartedAt` — string — When the agent's phone began to ring. Absent when it is not reported. _(format=date-time)_
- `ringMs` — number — This ring's length, from its start to its end. Absent when the start is not reported.
- `agentRingMs` — number — The agent's ring time in this queue visit up to and including this ring: the agent's phone may have rung several times for the same conversation in the visit; this adds those rings up, the pauses between them not counted. On an answered ring it is the ring sum that ServiceUserRingFigures.answeredRingSumMs adds up. Absent when this ring or an earlier ring of the agent in the visit has no length.
- `answeredAt` — string — Answered rings only: the answer. _(format=date-time)_
- `conversationEndedAt` — string — Answered rings only: the end of the service conversation. _(format=date-time)_
- `talkAndHoldMs` — number — Answered rings only: the conversation's talk and hold time, from the answer to the end, as ServiceUserRingFigures.totalTalkAndHoldMs counts it.
- `disconnectReason` — string — Answered rings only: the reason the conversation left the service, as in ServiceUserEvent.disconnectReason. Absent when the end carried none.

**`ServiceUserRingFigure`**

_A figure of ListServiceUsersAggregations whose rings ListServiceUsersRings lists: the ServiceUserRingFigures member of the same name._

- string _(enum: `answered`, `completed`, `transferred`, `ringsFailed`, `ringsRejected`, `ringsAbandoned`, `ringsAnsweredElsewhere`, `ringsMovedElsewhere`, `shortConversations`, `quickTransfers`)_

**`ServiceUserRingFigures`**

_The figures counted from a user's rings: the user's answered conversations and the rings the user did not answer, by the time the ring ended. Cheap: read from the ring rows only. In ServiceUsersTotals, the sums over the users, except the talk and hold percentiles, which are taken over the conversations of every user together (not a percentile of the users' figures), and the averages and rates, which divide the totals' own sums. A conversation without a reported hold time is left out of every hold figure; a hold of 0 counts as not held._

- `answered` — number **(required)** — Conversations the user answered, by the time of the answer inside the period. A conversation whose end never reached the cloud is not stored at all, and is not counted. ListServiceUsersRings with figures answered and the same filter lists them.
- `completed` — number **(required)** — Of answered, the conversations not handed on: answered - transferred. ListServiceUsersRings with figures completed and the same filter lists them.
- `transferred` — number **(required)** — Of answered, the conversations that were handed on: those that ended with the disconnect reason TRANSFER or FORWARD. An answered conversation that ends with FORWARD is counted here: a forward exists only before the answer. ListServiceUsersRings with figures transferred and the same filter lists them.
- `totalTalkAndHoldMs` — number **(required)** — Talk and hold time of the conversations counted in answered, each whole, from the answer to the end of the service conversation, hold included. Averages per conversation use this figure. Being whole, it does not add up with the time figures to sessionMs when a conversation crosses the period's start or end, or outlives its session; ServiceUserTimeFigures.talkAndHoldInSessionsMs is the part that does.
- `ringsFailed` — number **(required)** — The user's rings that ended unanswered on the user's side, and those the service ended by giving up on the call (serviceTimedOut), by the time the ring ended. A conversation the user answered on a later ring of the same service visit still leaves its earlier unanswered rings in this count. A ring the user declined is in ringsRejected instead. A ring that ended within about a second of the caller hanging up can be counted as abandoned instead, and two rings in that second as one. ListServiceUsersRings with figures ringsFailed and the same filter lists these rings.
- `ringsRejected` — number **(required)** — Rings the user declined, by the time the ring ended: the phone declined the ring or answered busy, also a busy the phone sent by its own setting while the user was on another call. A ring declined within about a second before the caller hung up is counted in ringsAbandoned instead, and one declined within about a second before the service gave up on the call in ringsFailed. ListServiceUsersRings with figures ringsRejected and the same filter lists these rings.
- `ringsAnsweredElsewhere` — number **(required)** — Rings that ended because someone else answered the conversation (answeredElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsAnsweredElsewhere and the same filter lists these rings.
- `ringsMovedElsewhere` — number **(required)** — Rings that ended because the conversation was transferred or forwarded elsewhere (movedElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsMovedElsewhere and the same filter lists these rings.
- `ringsAbandoned` — number **(required)** — Rings that ended because the caller left the service (abandoned), by the time the ring ended. ListServiceUsersRings with figures ringsAbandoned and the same filter lists these rings.
- `answeredLastRingMs` — number — Of answered, the length of the ring the user answered, summed: the stored length of each answered ring, from its start to its end, which for an answered ring is the answer. Only the rings counted in answeredLastRingCount; answeredLastRingMs / answeredLastRingCount is the average ring before an answer.
- `answeredLastRingCount` — number **(required)** — Of answered, the conversations whose ring has a stored length: the rings answeredLastRingMs adds up. A ring has none when the PBX did not report when it started.
- `answeredRingSumMs` — number — Of answered, every ring of the user for the conversation up to the answer, summed: the user's phone may have rung several times for the same conversation in the same service visit; this adds those rings up to the answer, the pauses between them not counted. Only the conversations counted in answeredRingCount; answeredRingSumMs / answeredRingCount is the average ring time before an answer, every ring counted. Equal to answeredLastRingMs for a user rung once per visit. The same idea as the queue report's answering-agent ring (ListServiceConversationsAggregations totalAnsweringAgentRingMs and avgAnsweringAgentRingMs), measured from different data.
- `answeredRingCount` — number **(required)** — Of answered, the conversations whose ring sum is stored: the ones answeredRingSumMs adds up. It is not stored when one of the user's rings for that visit has no stored length (see answeredLastRingCount).
- `totalHoldMs` — number — Of answered, the hold time of the conversations counted in conversationsWithHoldData, summed: the time the customer was on hold from the answer to the end of the service conversation, as ListServiceConversationsAggregations counts the same conversations' totalHoldMs. Part of totalTalkAndHoldMs. totalHoldMs / heldConversations is the average hold of a held conversation; totalHoldMs / conversationsWithHoldData the average over the conversations with hold data.
- `conversationsWithHoldData` — number **(required)** — Of answered, the conversations for which the PBX reported a hold time, 0 included: the base of the hold figures. None is reported when the user answered the conversation again later in the same service visit (only the first answer carries it).
- `heldConversations` — number **(required)** — Of conversationsWithHoldData, those put on hold at least once.
- `totalTalkMs` — number — Of answered, the talk time without hold (talk and hold minus hold) of the conversations counted in conversationsWithHoldData, summed. totalTalkMs / conversationsWithHoldData is the average talk without hold. Short conversations and quick transfers still measure talk and hold.
- `ringsMissed` — number **(required)** — ringsFailed + ringsRejected: the user's missed rings, those that ended unanswered on the user's side, those the service ended by giving up on the call (serviceTimedOut) and those the user declined. The rings someone else ended (ringsAnsweredElsewhere, ringsMovedElsewhere, ringsAbandoned) are not the user's and are not in it. In the totals, the sum over the users.
- `avgHoldMs` — number — Average hold time per conversation put on hold: totalHoldMs / heldConversations. It leaves out the conversations never put on hold. _(format=double)_
- `avgHoldPerAnsweredMs` — number — Average hold time per answered conversation: totalHoldMs / conversationsWithHoldData. Conversations never put on hold count with 0. _(format=double)_
- `heldRate` — number — heldConversations / conversationsWithHoldData: the share of the answered conversations with hold data that were put on hold; 0 to 1. _(format=double)_
- `avgTalkMs` — number — Average talk time without hold per answered conversation: totalTalkMs / conversationsWithHoldData. _(format=double)_
- `avgAnsweredLastRingMs` — number — Average length of the ring the user answered: answeredLastRingMs / answeredLastRingCount. _(format=double)_
- `avgAnsweredRingSumMs` — number — Average of the user's rings for a conversation up to the answer, every ring counted: answeredRingSumMs / answeredRingCount. _(format=double)_
- `ringsAnsweredRate` — number — answered / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user answered; 0 to 1. Over rings, unlike the queue report's answeredRate, which is over service conversations. _(format=double)_
- `ringsRejectedRate` — number — ringsRejected / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user declined, over the same denominator as ringsAnsweredRate; 0 to 1. In the totals, the totals' own ringsRejected over their own denominator, never an average of the users' rates; also per period. _(format=double)_
- `transferRate` — number — transferred / answered: the share of the answered conversations that were handed on; 0 to 1. In the totals, the totals' own transferred over their own answered; also per period. _(format=double)_
- `avgTalkAndHoldMs` — number — Average talk and hold time per answered conversation, each whole as in totalTalkAndHoldMs: totalTalkAndHoldMs / answered. In the totals, the totals' own sums; also per period. _(format=double)_
- `medianTalkAndHoldMs` — number — Present when the request's include has talkStats: the median talk and hold time of the conversations counted in answered, each whole as in totalTalkAndHoldMs, interpolated between the two middle ones and rounded to the millisecond.
- `p90TalkAndHoldMs` — number — Present when the request's include has talkStats: the 90th percentile of the same talk and hold times, interpolated and rounded as medianTalkAndHoldMs.
- `maxTalkAndHoldMs` — number — Present when the request's include has talkStats: the longest of the same talk and hold times.
- `shortConversations` — number — Present when the request's include has talkStats: of answered, the conversations with talk and hold under shortConversationSeconds. A transferred conversation under both thresholds counts here and in quickTransfers. ListServiceUsersRings with figures shortConversations, the same threshold and the same filter lists them.
- `quickTransfers` — number — Present when the request's include has talkStats: of transferred, the conversations with talk and hold under quickTransferSeconds; exactly the threshold is not under it. A conversation under both thresholds counts here and in shortConversations. ListServiceUsersRings with figures quickTransfers, the same threshold and the same filter lists them.
- `shortConversationRate` — number — Present when the request's include has talkStats: shortConversations / answered, the share of the answered conversations that were short, for the shortConversationSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_
- `quickTransferRate` — number — Present when the request's include has talkStats: quickTransfers / transferred, the share of the transferred conversations that were quick, for the quickTransferSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_

**`ServiceUserRingOutcome`**

_How one ring of an agent ended._

- string _(enum: `answered`, `answeredElsewhere`, `failed`, `serviceTimedOut`, `rejected`, `movedElsewhere`, `abandoned`)_

**`ServiceUserSession`**

_One session of a user, its part inside the period. A session is the user's working time in the services, not a login._

- `userExtension` — string **(required)**
- `startedAt` — string **(required)** — The start, or the period's start for a session open then (openAtPeriodStart). _(format=date-time)_
- `endedAt` — string **(required)** — The end, or the period's end (or now) for a session still open then (openAtPeriodEnd). _(format=date-time)_
- `startReason` — string — How a session started. _(enum: `register`, `join`, `unpause`, `conversationAnswer`)_
- `openAtPeriodStart` — boolean **(required)** — True when the session was already open at the period's start; startedAt is then the period's start.
- `endReason` — string — How a session ended. _(enum: `leaveAllServices`, `connectionLost`, `inactivity`, `pauseOverInactivityTimeout`)_
- `openAtPeriodEnd` — boolean **(required)** — True when the session was still open at the period's end, or now; endedAt is then that moment.
- `durationMs` — number **(required)** — endedAt - startedAt.
- `pauseMs` — number **(required)** — Time paused in every service inside this session, as in ServiceUserTimeFigures.pauseMs.

**`ServiceUserSessionDay`**

_A user's sessions on one day, the day cut as a one-day period._

- `day` — string **(required)** — The day, YYYY-MM-DD in the response's timeZone. _(pattern=^\d{4}-\d{2}-\d{2}$)_
- `firstSessionStartedAt` — string — When the day's first session started. Absent when that session was already open at the day's start or at the period's start, and, when lookBackInconclusive is true, when it may have begun before the period, earlier than the reports read (see ServiceUserTimeFigures.sessionDays). _(format=date-time)_
- `lastSessionEndedAt` — string — When the day's last session ended. Absent when that session was still open at the day's end, at the period's end (toTime) or now. _(format=date-time)_
- `sessions` — number **(required)** — Sessions with time inside that day.

**`ServiceUserSessionEndReason`**

_How a session ended._

- string _(enum: `leaveAllServices`, `connectionLost`, `inactivity`, `pauseOverInactivityTimeout`)_

**`ServiceUserSessionStartReason`**

_How a session started._

- string _(enum: `register`, `join`, `unpause`, `conversationAnswer`)_

**`ServiceUserTimeFigures`**

_The figures of a user's sessions, computed on each request from the user's status changes with the two session timers of the filter. Inside the sessions each moment is counted once, in this order: talk and hold, wrap-up, pause, partial pause, talk in other services (when asked for), idle. A moment of a pause that overlaps a conversation is talk, not pause; counts are not changed by this._

- `sessions` — number **(required)** — Sessions with time inside the period. A session of no length is not counted.
- `sessionMs` — number **(required)** — Time in session inside the period. Sessions are per user, whatever the number of services, so they never overlap. See filter.sessionInactivitySeconds for what keeps a session open.
- `inactiveMs` — number **(required)** — Time of the period outside the user's sessions: the period's length, up to now for a period that has not ended, minus sessionMs.
- `pauses` — number **(required)** — Stretches during which the user was paused in every service, inside a session; a change of the pause reason does not split a stretch, except the end of a wrap-up. A stretch that began as a wrap-up is not a pause: it is wrap-up time while the wrap-up reason holds, and a pause set during the wrap-up is a pause of its own from the wrap-up's end, under its reason.
- `pauseMs` — number **(required)** — Time paused in every service, inside sessions, all reasons together, wrap-up excluded and the moments of a conversation excluded. A pause longer than the inactivity timeout ends the session at its start and counts nothing.
- `partialPauseMs` — number **(required)** — Time partially paused, inside sessions: paused in some services, with the phone available in the others. Wrap-up and conversation moments excluded: a wrap-up in one service of a user in several is wrap-up time.
- `wrapUpMs` — number **(required)** — Time a service of the user was paused with the PBX's wrap-up reason, inside sessions, counted once where wrap-ups in several services overlap, conversation moments excluded. Not pause time, also for a user in one service, whom a wrap-up pauses fully. A pause whose reason was typed by hand as "Wrap-up time" counts here too.
- `wrapUps` — number **(required)** — Wrap-ups with time inside a session in the period: the stretches in which a service of the user was paused with the PBX's wrap-up reason, wrap-ups in several services that overlap counted once. A wrap-up set by hand, and the wrap-up of a conversation answered before the period, count too. A wrap-up longer than the inactivity timeout that pauses the user in every service ends the session at its start: it is on the timeline and counts nothing here.
- `talkAndHoldInSessionsMs` — number **(required)** — The moments of talk and hold inside the user's sessions and the period: ServiceUserRingFigures.totalTalkAndHoldMs cut to both, so computed from the rings and the sessions together. The part of a conversation after its session ended is in no session and not here. With wrapUpMs, pauseMs, partialPauseMs, otherServicesTalkAndHoldMs and idleMs it adds up to sessionMs.
- `otherServicesTalkAndHoldMs` — number — Present when the request set includeOtherServicesTalk: the moments inside the sessions and the period in which the user talked in an answered conversation of a service outside filter.serviceIds, taken out of idleMs. A moment that is talk in a listed service, wrap-up, pause or partial pause counts there instead. 0 without filter.serviceIds.
- `idleMs` — number **(required)** — Session time in which the user was in none of the states above.
- `avgWrapUpMs` — number — Average wrap-up: wrapUpMs / wrapUps. Present with the time figures; not per period. _(format=double)_
- `avgHandleMs` — number — Average handle time per answered conversation: talk and hold plus wrap-up, over answered: (ServiceUserRingFigures.totalTalkAndHoldMs + wrapUpMs) / ServiceUserRingFigures.answered. Present when both the ring and the time figures are asked; not per period. _(format=double)_
- `occupancyRate` — number — Occupancy: (talkAndHoldInSessionsMs + wrapUpMs) / (sessionMs - pauseMs), the share of the session time outside full pauses that the user spent in talk and hold or in wrap-up; 0 to 1. talkAndHoldInSessionsMs is the talk and hold inside the sessions, not the whole conversations of ServiceUserRingFigures.totalTalkAndHoldMs. Present with the time figures; not per period. Absent when sessionMs - pauseMs is 0 or less. _(format=double)_
- `pauseReasons` — array — Present when the request's include has pauseReasons: the user's pauses per pause reason, as ListServiceUsersPauses returns them without the messages, by reason; an empty list for a user without a pause. Their pauses and pauseMs add up to the user's pauses and pauseMs.
  - _array of_ `ServiceUserPauseReasonFigures`
    - `pauseReason` — string — The pause reason, as in ServiceUserPauseReason.pauseReason. Absent when the rows carry no reason.
    - `pauses` — number **(required)** — Pauses with this reason, counted as in ServiceUserTimeFigures.pauses.
    - `pauseMs` — number **(required)** — Their time, as in ServiceUserTimeFigures.pauseMs.
- `sessionDays` — array — Present when the request's include has sessionDays: the user's first and last session of each day with session time inside the period, in day order; a day without session time has no entry, and a user without a session gets an empty list. Each day is cut as a one-day period: a session over midnight is on both days, so the days' sessions can add up to more than sessions. With lookBackInconclusive true, the user's first session in the period may have begun before the period, earlier than the activity the reports read, unless between that activity and the session's start the user left every service, lost the connection for longer than the connection recovery window, or went without an event for longer than the inactivity timeout. Such a session's start is not known, and firstSessionStartedAt is absent on each day it is the first session of. The start of every later session is known.
  - _array of_ `ServiceUserSessionDay`
    - `day` — string **(required)** — The day, YYYY-MM-DD in the response's timeZone. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `firstSessionStartedAt` — string — When the day's first session started. Absent when that session was already open at the day's start or at the period's start, and, when lookBackInconclusive is true, when it may have begun before the period, earlier than the reports read (see ServiceUserTimeFigures.sessionDays). _(format=date-time)_
    - `lastSessionEndedAt` — string — When the day's last session ended. Absent when that session was still open at the day's end, at the period's end (toTime) or now. _(format=date-time)_
    - `sessions` — number **(required)** — Sessions with time inside that day.
- `lookBackInconclusive` — boolean **(required)** — True when the activity read before the period shows neither a session start nor a session end: a session open at the period's start may have begun earlier than the reports read, and its start is then missed.

**`ServiceUsersAggregationsInclude`**

_A part ListServiceUsersAggregations can add to each user's row._

- string _(enum: `pauseReasons`, `talkStats`, `sessionDays`)_

**`ServiceUsersBucket`**

_One period of the ring figures split by groupBy, as a bucket of ListServiceConversationsAggregations with groupBy period._

- `key` — string **(required)** — The period key: YYYY-MM-DD for granularity day, in the response's timeZone.
- `group` — union **(required)** — What a bucket is: the member is the one of the request's groupBy.
  - _oneOf_ — exactly one of:
    - **`period`**
      - `period` — ServiceConversationsPeriodGroup **(required)**
        - `sortKey` — number **(required)** — The bucket's place in the series, counted from 1; the buckets are returned in this order.
        - `bucketStart` — string — Set with granularity day, week or month: the bucket's local start. _(format=date-time)_
- `rings` — ServiceUserRingFigures **(required)** — The figures counted from a user's rings: the user's answered conversations and the rings the user did not answer, by the time the ring ended. Cheap: read from the ring rows only. In ServiceUsersTotals, the sums over the users, except the talk and hold percentiles, which are taken over the conversations of every user together (not a percentile of the users' figures), and the averages and rates, which divide the totals' own sums. A conversation without a reported hold time is left out of every hold figure; a hold of 0 counts as not held.
  - `answered` — number **(required)** — Conversations the user answered, by the time of the answer inside the period. A conversation whose end never reached the cloud is not stored at all, and is not counted. ListServiceUsersRings with figures answered and the same filter lists them.
  - `completed` — number **(required)** — Of answered, the conversations not handed on: answered - transferred. ListServiceUsersRings with figures completed and the same filter lists them.
  - `transferred` — number **(required)** — Of answered, the conversations that were handed on: those that ended with the disconnect reason TRANSFER or FORWARD. An answered conversation that ends with FORWARD is counted here: a forward exists only before the answer. ListServiceUsersRings with figures transferred and the same filter lists them.
  - `totalTalkAndHoldMs` — number **(required)** — Talk and hold time of the conversations counted in answered, each whole, from the answer to the end of the service conversation, hold included. Averages per conversation use this figure. Being whole, it does not add up with the time figures to sessionMs when a conversation crosses the period's start or end, or outlives its session; ServiceUserTimeFigures.talkAndHoldInSessionsMs is the part that does.
  - `ringsFailed` — number **(required)** — The user's rings that ended unanswered on the user's side, and those the service ended by giving up on the call (serviceTimedOut), by the time the ring ended. A conversation the user answered on a later ring of the same service visit still leaves its earlier unanswered rings in this count. A ring the user declined is in ringsRejected instead. A ring that ended within about a second of the caller hanging up can be counted as abandoned instead, and two rings in that second as one. ListServiceUsersRings with figures ringsFailed and the same filter lists these rings.
  - `ringsRejected` — number **(required)** — Rings the user declined, by the time the ring ended: the phone declined the ring or answered busy, also a busy the phone sent by its own setting while the user was on another call. A ring declined within about a second before the caller hung up is counted in ringsAbandoned instead, and one declined within about a second before the service gave up on the call in ringsFailed. ListServiceUsersRings with figures ringsRejected and the same filter lists these rings.
  - `ringsAnsweredElsewhere` — number **(required)** — Rings that ended because someone else answered the conversation (answeredElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsAnsweredElsewhere and the same filter lists these rings.
  - `ringsMovedElsewhere` — number **(required)** — Rings that ended because the conversation was transferred or forwarded elsewhere (movedElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsMovedElsewhere and the same filter lists these rings.
  - `ringsAbandoned` — number **(required)** — Rings that ended because the caller left the service (abandoned), by the time the ring ended. ListServiceUsersRings with figures ringsAbandoned and the same filter lists these rings.
  - `answeredLastRingMs` — number — Of answered, the length of the ring the user answered, summed: the stored length of each answered ring, from its start to its end, which for an answered ring is the answer. Only the rings counted in answeredLastRingCount; answeredLastRingMs / answeredLastRingCount is the average ring before an answer.
  - `answeredLastRingCount` — number **(required)** — Of answered, the conversations whose ring has a stored length: the rings answeredLastRingMs adds up. A ring has none when the PBX did not report when it started.
  - `answeredRingSumMs` — number — Of answered, every ring of the user for the conversation up to the answer, summed: the user's phone may have rung several times for the same conversation in the same service visit; this adds those rings up to the answer, the pauses between them not counted. Only the conversations counted in answeredRingCount; answeredRingSumMs / answeredRingCount is the average ring time before an answer, every ring counted. Equal to answeredLastRingMs for a user rung once per visit. The same idea as the queue report's answering-agent ring (ListServiceConversationsAggregations totalAnsweringAgentRingMs and avgAnsweringAgentRingMs), measured from different data.
  - `answeredRingCount` — number **(required)** — Of answered, the conversations whose ring sum is stored: the ones answeredRingSumMs adds up. It is not stored when one of the user's rings for that visit has no stored length (see answeredLastRingCount).
  - `totalHoldMs` — number — Of answered, the hold time of the conversations counted in conversationsWithHoldData, summed: the time the customer was on hold from the answer to the end of the service conversation, as ListServiceConversationsAggregations counts the same conversations' totalHoldMs. Part of totalTalkAndHoldMs. totalHoldMs / heldConversations is the average hold of a held conversation; totalHoldMs / conversationsWithHoldData the average over the conversations with hold data.
  - `conversationsWithHoldData` — number **(required)** — Of answered, the conversations for which the PBX reported a hold time, 0 included: the base of the hold figures. None is reported when the user answered the conversation again later in the same service visit (only the first answer carries it).
  - `heldConversations` — number **(required)** — Of conversationsWithHoldData, those put on hold at least once.
  - `totalTalkMs` — number — Of answered, the talk time without hold (talk and hold minus hold) of the conversations counted in conversationsWithHoldData, summed. totalTalkMs / conversationsWithHoldData is the average talk without hold. Short conversations and quick transfers still measure talk and hold.
  - `ringsMissed` — number **(required)** — ringsFailed + ringsRejected: the user's missed rings, those that ended unanswered on the user's side, those the service ended by giving up on the call (serviceTimedOut) and those the user declined. The rings someone else ended (ringsAnsweredElsewhere, ringsMovedElsewhere, ringsAbandoned) are not the user's and are not in it. In the totals, the sum over the users.
  - `avgHoldMs` — number — Average hold time per conversation put on hold: totalHoldMs / heldConversations. It leaves out the conversations never put on hold. _(format=double)_
  - `avgHoldPerAnsweredMs` — number — Average hold time per answered conversation: totalHoldMs / conversationsWithHoldData. Conversations never put on hold count with 0. _(format=double)_
  - `heldRate` — number — heldConversations / conversationsWithHoldData: the share of the answered conversations with hold data that were put on hold; 0 to 1. _(format=double)_
  - `avgTalkMs` — number — Average talk time without hold per answered conversation: totalTalkMs / conversationsWithHoldData. _(format=double)_
  - `avgAnsweredLastRingMs` — number — Average length of the ring the user answered: answeredLastRingMs / answeredLastRingCount. _(format=double)_
  - `avgAnsweredRingSumMs` — number — Average of the user's rings for a conversation up to the answer, every ring counted: answeredRingSumMs / answeredRingCount. _(format=double)_
  - `ringsAnsweredRate` — number — answered / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user answered; 0 to 1. Over rings, unlike the queue report's answeredRate, which is over service conversations. _(format=double)_
  - `ringsRejectedRate` — number — ringsRejected / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user declined, over the same denominator as ringsAnsweredRate; 0 to 1. In the totals, the totals' own ringsRejected over their own denominator, never an average of the users' rates; also per period. _(format=double)_
  - `transferRate` — number — transferred / answered: the share of the answered conversations that were handed on; 0 to 1. In the totals, the totals' own transferred over their own answered; also per period. _(format=double)_
  - `avgTalkAndHoldMs` — number — Average talk and hold time per answered conversation, each whole as in totalTalkAndHoldMs: totalTalkAndHoldMs / answered. In the totals, the totals' own sums; also per period. _(format=double)_
  - `medianTalkAndHoldMs` — number — Present when the request's include has talkStats: the median talk and hold time of the conversations counted in answered, each whole as in totalTalkAndHoldMs, interpolated between the two middle ones and rounded to the millisecond.
  - `p90TalkAndHoldMs` — number — Present when the request's include has talkStats: the 90th percentile of the same talk and hold times, interpolated and rounded as medianTalkAndHoldMs.
  - `maxTalkAndHoldMs` — number — Present when the request's include has talkStats: the longest of the same talk and hold times.
  - `shortConversations` — number — Present when the request's include has talkStats: of answered, the conversations with talk and hold under shortConversationSeconds. A transferred conversation under both thresholds counts here and in quickTransfers. ListServiceUsersRings with figures shortConversations, the same threshold and the same filter lists them.
  - `quickTransfers` — number — Present when the request's include has talkStats: of transferred, the conversations with talk and hold under quickTransferSeconds; exactly the threshold is not under it. A conversation under both thresholds counts here and in shortConversations. ListServiceUsersRings with figures quickTransfers, the same threshold and the same filter lists them.
  - `shortConversationRate` — number — Present when the request's include has talkStats: shortConversations / answered, the share of the answered conversations that were short, for the shortConversationSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_
  - `quickTransferRate` — number — Present when the request's include has talkStats: quickTransfers / transferred, the share of the transferred conversations that were quick, for the quickTransferSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_

**`ServiceUsersBucketGroup`**

_What a bucket is: the member is the one of the request's groupBy._

- _oneOf_ — exactly one of:
  - **`period`**
    - `period` — ServiceConversationsPeriodGroup **(required)**
      - `sortKey` — number **(required)** — The bucket's place in the series, counted from 1; the buckets are returned in this order.
      - `bucketStart` — string — Set with granularity day, week or month: the bucket's local start. _(format=date-time)_

**`ServiceUsersFigureGroup`**

_A group of figures ListServiceUsersAggregations computes._

- string _(enum: `rings`, `time`)_

**`ServiceUsersFilter`**

_What the ListServiceUsers operations are computed over: the kind of conversations, the period, the PBX, the users, the services and the two session timers._

- `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
- `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day; toTime may end the last day early. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400. A period always starts at 00:00 of its first day, in the report's time zone; a start time within the first day is not supported. To report on part of a single day, use a one-day period with toTime.
  - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
  - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
  - `toTime` — string — Time of day the last day (to) ends at, exclusive, HH:MM in timeZone; the days before it stay whole. In the service-conversation reports a conversation of the last day counts only when it entered the service's queue before this time, the moment the window's dates are judged on; in the ListServiceUsers operations the period ends at this time (ServiceUsersFilter.date). Lets a window that includes today be compared with the same span of an earlier one: Monday 00:00 to Thursday 10:15 of this week against the same of the previous week. Omitted or 24:00: the last day is whole. 00:00 is rejected with 400 (send the day before as to), and so is a one-day window whose hourRange starts at or after toTime, which could hold no conversation. In the service-conversation reports, SLOW PATH for the last day only: the earlier days are still answered from the daily rows. _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_
  - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
- `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted. Required with a service or API-key token.
- `extensions` — array **(required)** — The users, by extension, digits only; a repeated extension counts once. Up to 50 users, and a period longer than 31 days takes 10 users or fewer (see date). ListServiceUsersAggregations with figureGroups rings alone, with or without include talkStats, takes up to 200 users for a period of up to 31 days, and up to 50 for a longer one. More users than the request allows is rejected with 400 naming the limit. The backend checks the company and limits the services to those the requesting user may see (see serviceIds), not the users: the client sends the users that the requesting user may see. A client that offers the PBX's current users cannot offer a user deleted since. _(minItems=1; maxItems=200)_
  - _array of_ `string`
- `serviceIds` — array — Services (call groups, queues) to include, by id. With a list, every figure and row comes from the listed services only: sessions, pauses, partial pauses and wrap-ups from the user's status changes in them, merged over them by the same rules as without a list, and the conversations and rings of them. Nothing of the user's other services is returned, except their talk when includeOtherServicesTalk asks for it. Figures cover only the listed services: a user paused in every listed service counts as fully paused, and leaving them all ends the session, even if the user continues elsewhere. includeOtherServicesTalk adds talk elsewhere as time only. Absent or empty: every service of the user. A requesting user who may see only some services (the queue permissions of the services reports) gets the same rule over the services they may see: a listed service they may not see is left out, never refused, and without a list the report covers every service they may see. With none they may see, the report holds no figure, row or event of any service; the one exception is the talk in other services when a list was sent with includeOtherServicesTalk, which then counts every service as time only. _(maxItems=1000)_
  - _array of_ `string`
- `sessionConnectionRecoverySeconds` — number — Connection recovery window, seconds, 0 to 7200; 120 when omitted: how long the user's phone may lose its connection before the session ends. A connection lost for longer ends the session at the moment of the loss (connectionLost); one back in time does not interrupt it. The PBX learns that a phone is gone only when it fails to ring it, and a paused user is not rung, so a phone lost during a pause leaves no trace. _(default=120; min=0; max=7200)_
- `sessionInactivitySeconds` — number — Inactivity timeout, seconds, 300 to 43200; 7200 when omitted: after this long without an event the session ends at its last event. Events are joining or leaving a service; becoming reachable, paused in every service, unavailable or leaving all services; an answered conversation and its end. A ring is not an event, nor is a change of the pause reason, nor going from available to partially paused or back. The session never ends this way during an answered conversation. So waiting without events is not session time once the timeout has passed: against products that count all available time, this gives less session and idle time and more sessions. A user on a phone that stays registered, who never pauses and answers no conversation in the period, has no session. A pause in every service longer than the timeout ends the session at the pause's start (pauseOverInactivityTimeout), and that pause counts nothing; a partial pause never ends a session. _(default=7200; min=300; max=43200)_

**`ServiceUsersGroupBy`**

_How ListServiceUsersAggregations splits the period, in the words of ListServiceConversationsAggregations.groupBy. Only period with granularity day is accepted today; any other value is rejected with 400._

- _oneOf_ — exactly one of:
  - **`period`**
    - `period` — ServiceConversationsGroupByPeriod **(required)**
      - `granularity` — string **(required)** — Time-bucketing axis. WEEK is ISO-8601, Monday-start. HOUR and DAY_OF_WEEK are recurring buckets (hour of day, ISO day 1-7) over the whole window. _(enum: `hour`, `day`, `week`, `month`, `dayOfWeek`)_

**`ServiceUsersPerUserCounts`**

_How many users a figure's statistics are over, each named as in ServiceUsersPerUserFigures._

- `answered` — number
- `ringsMissed` — number
- `ringsAnsweredRate` — number
- `ringsRejectedRate` — number
- `transferRate` — number
- `quickTransferRate` — number
- `shortConversationRate` — number
- `avgAnsweredRingSumMs` — number
- `avgTalkMs` — number
- `avgHoldMs` — number
- `avgWrapUpMs` — number

**`ServiceUsersPerUserFigures`**

_One statistic of the users' own figures, each named as in ServiceUserRingFigures and ServiceUserTimeFigures. Each is a value of the users' own figures or between two of them, not rounded._

- `answered` — number _(format=double)_
- `ringsMissed` — number _(format=double)_
- `ringsAnsweredRate` — number _(format=double)_
- `ringsRejectedRate` — number _(format=double)_
- `transferRate` — number _(format=double)_
- `quickTransferRate` — number _(format=double)_
- `shortConversationRate` — number _(format=double)_
- `avgAnsweredRingSumMs` — number _(format=double)_
- `avgTalkMs` — number _(format=double)_
- `avgHoldMs` — number _(format=double)_
- `avgWrapUpMs` — number _(format=double)_

**`ServiceUsersPerUserStatistics`**

_The spread of the users' own figures over the users of the request. A figure is counted over the users that have it, a rate or an average being absent for a user with nothing to divide by, and whose answered is at least the response's perUserMinimumAnswered; answered itself is counted over every user of the request. A user whose conversations have hold data and none was put on hold has no avgHoldMs, and counts as 0 in it. A figure of a group the request did not compute is absent, as are quickTransferRate and shortConversationRate without include talkStats._

- `users` — ServiceUsersPerUserCounts **(required)** — How many users a figure's statistics are over, each named as in ServiceUsersPerUserFigures.
  - `answered` — number
  - `ringsMissed` — number
  - `ringsAnsweredRate` — number
  - `ringsRejectedRate` — number
  - `transferRate` — number
  - `quickTransferRate` — number
  - `shortConversationRate` — number
  - `avgAnsweredRingSumMs` — number
  - `avgTalkMs` — number
  - `avgHoldMs` — number
  - `avgWrapUpMs` — number
- `smallest` — ServiceUsersPerUserFigures **(required)** — One statistic of the users' own figures, each named as in ServiceUserRingFigures and ServiceUserTimeFigures. Each is a value of the users' own figures or between two of them, not rounded.
  - `answered` — number _(format=double)_
  - `ringsMissed` — number _(format=double)_
  - `ringsAnsweredRate` — number _(format=double)_
  - `ringsRejectedRate` — number _(format=double)_
  - `transferRate` — number _(format=double)_
  - `quickTransferRate` — number _(format=double)_
  - `shortConversationRate` — number _(format=double)_
  - `avgAnsweredRingSumMs` — number _(format=double)_
  - `avgTalkMs` — number _(format=double)_
  - `avgHoldMs` — number _(format=double)_
  - `avgWrapUpMs` — number _(format=double)_
- `p25` — ServiceUsersPerUserFigures **(required)** — One statistic of the users' own figures, each named as in ServiceUserRingFigures and ServiceUserTimeFigures. Each is a value of the users' own figures or between two of them, not rounded.
  - `answered` — number _(format=double)_
  - `ringsMissed` — number _(format=double)_
  - `ringsAnsweredRate` — number _(format=double)_
  - `ringsRejectedRate` — number _(format=double)_
  - `transferRate` — number _(format=double)_
  - `quickTransferRate` — number _(format=double)_
  - `shortConversationRate` — number _(format=double)_
  - `avgAnsweredRingSumMs` — number _(format=double)_
  - `avgTalkMs` — number _(format=double)_
  - `avgHoldMs` — number _(format=double)_
  - `avgWrapUpMs` — number _(format=double)_
- `median` — ServiceUsersPerUserFigures **(required)** — One statistic of the users' own figures, each named as in ServiceUserRingFigures and ServiceUserTimeFigures. Each is a value of the users' own figures or between two of them, not rounded.
  - `answered` — number _(format=double)_
  - `ringsMissed` — number _(format=double)_
  - `ringsAnsweredRate` — number _(format=double)_
  - `ringsRejectedRate` — number _(format=double)_
  - `transferRate` — number _(format=double)_
  - `quickTransferRate` — number _(format=double)_
  - `shortConversationRate` — number _(format=double)_
  - `avgAnsweredRingSumMs` — number _(format=double)_
  - `avgTalkMs` — number _(format=double)_
  - `avgHoldMs` — number _(format=double)_
  - `avgWrapUpMs` — number _(format=double)_
- `p75` — ServiceUsersPerUserFigures **(required)** — One statistic of the users' own figures, each named as in ServiceUserRingFigures and ServiceUserTimeFigures. Each is a value of the users' own figures or between two of them, not rounded.
  - `answered` — number _(format=double)_
  - `ringsMissed` — number _(format=double)_
  - `ringsAnsweredRate` — number _(format=double)_
  - `ringsRejectedRate` — number _(format=double)_
  - `transferRate` — number _(format=double)_
  - `quickTransferRate` — number _(format=double)_
  - `shortConversationRate` — number _(format=double)_
  - `avgAnsweredRingSumMs` — number _(format=double)_
  - `avgTalkMs` — number _(format=double)_
  - `avgHoldMs` — number _(format=double)_
  - `avgWrapUpMs` — number _(format=double)_
- `largest` — ServiceUsersPerUserFigures **(required)** — One statistic of the users' own figures, each named as in ServiceUserRingFigures and ServiceUserTimeFigures. Each is a value of the users' own figures or between two of them, not rounded.
  - `answered` — number _(format=double)_
  - `ringsMissed` — number _(format=double)_
  - `ringsAnsweredRate` — number _(format=double)_
  - `ringsRejectedRate` — number _(format=double)_
  - `transferRate` — number _(format=double)_
  - `quickTransferRate` — number _(format=double)_
  - `shortConversationRate` — number _(format=double)_
  - `avgAnsweredRingSumMs` — number _(format=double)_
  - `avgTalkMs` — number _(format=double)_
  - `avgHoldMs` — number _(format=double)_
  - `avgWrapUpMs` — number _(format=double)_

**`ServiceUsersTimeTotals`**

_The time figures over the users of the request: sums of ServiceUserTimeFigures, and the extremes of the sessions._

- `usersWithSession` — number **(required)** — Of the users, those with a session in the period.
- `sessions` — number **(required)**
- `sessionMs` — number **(required)**
- `inactiveMs` — number **(required)**
- `pauses` — number **(required)**
- `pauseMs` — number **(required)**
- `partialPauseMs` — number **(required)**
- `wrapUpMs` — number **(required)**
- `wrapUps` — number **(required)**
- `talkAndHoldInSessionsMs` — number **(required)**
- `otherServicesTalkAndHoldMs` — number — Present when the request set includeOtherServicesTalk.
- `idleMs` — number **(required)**
- `avgWrapUpMs` — number — Average wrap-up over the users: the totals' own wrapUpMs / wrapUps, never an average of the users' averages. Not per period. _(format=double)_
- `avgHandleMs` — number — Average handle time per answered conversation: talk and hold plus wrap-up, over answered: (ServiceUsersTotals.rings.totalTalkAndHoldMs + wrapUpMs) / ServiceUsersTotals.rings.answered. Present when both the ring and the time figures are asked; not per period. _(format=double)_
- `occupancyRate` — number — Occupancy: (talkAndHoldInSessionsMs + wrapUpMs) / (sessionMs - pauseMs), the share of the users' session time outside full pauses that they spent in talk and hold or in wrap-up, over the users of the request; 0 to 1. talkAndHoldInSessionsMs is the talk and hold inside the sessions, not the whole conversations of ServiceUserRingFigures.totalTalkAndHoldMs. Present with the time figures; not per period. Absent when sessionMs - pauseMs is 0 or less. _(format=double)_
- `shortestSessionMs` — number — The shortest single session, its part inside the period.
- `longestSessionMs` — number — The longest single session, its part inside the period.
- `smallestUserSessionMs` — number — The smallest per-user sessionMs, over the users with a session.
- `largestUserSessionMs` — number — The largest per-user sessionMs, over the users with a session.

**`ServiceUsersTotals`**

_Totals over the users of the request only, not over every user of the PBX or of the client's selection: a client that pages its users gets the totals of one page. The groups follow ServiceUserFigures: a group is present when the users' rows carry it._

- `users` — number **(required)** — How many users the request named, each extension once.
- `rings` — ServiceUserRingFigures — The figures counted from a user's rings: the user's answered conversations and the rings the user did not answer, by the time the ring ended. Cheap: read from the ring rows only. In ServiceUsersTotals, the sums over the users, except the talk and hold percentiles, which are taken over the conversations of every user together (not a percentile of the users' figures), and the averages and rates, which divide the totals' own sums. A conversation without a reported hold time is left out of every hold figure; a hold of 0 counts as not held.
  - `answered` — number **(required)** — Conversations the user answered, by the time of the answer inside the period. A conversation whose end never reached the cloud is not stored at all, and is not counted. ListServiceUsersRings with figures answered and the same filter lists them.
  - `completed` — number **(required)** — Of answered, the conversations not handed on: answered - transferred. ListServiceUsersRings with figures completed and the same filter lists them.
  - `transferred` — number **(required)** — Of answered, the conversations that were handed on: those that ended with the disconnect reason TRANSFER or FORWARD. An answered conversation that ends with FORWARD is counted here: a forward exists only before the answer. ListServiceUsersRings with figures transferred and the same filter lists them.
  - `totalTalkAndHoldMs` — number **(required)** — Talk and hold time of the conversations counted in answered, each whole, from the answer to the end of the service conversation, hold included. Averages per conversation use this figure. Being whole, it does not add up with the time figures to sessionMs when a conversation crosses the period's start or end, or outlives its session; ServiceUserTimeFigures.talkAndHoldInSessionsMs is the part that does.
  - `ringsFailed` — number **(required)** — The user's rings that ended unanswered on the user's side, and those the service ended by giving up on the call (serviceTimedOut), by the time the ring ended. A conversation the user answered on a later ring of the same service visit still leaves its earlier unanswered rings in this count. A ring the user declined is in ringsRejected instead. A ring that ended within about a second of the caller hanging up can be counted as abandoned instead, and two rings in that second as one. ListServiceUsersRings with figures ringsFailed and the same filter lists these rings.
  - `ringsRejected` — number **(required)** — Rings the user declined, by the time the ring ended: the phone declined the ring or answered busy, also a busy the phone sent by its own setting while the user was on another call. A ring declined within about a second before the caller hung up is counted in ringsAbandoned instead, and one declined within about a second before the service gave up on the call in ringsFailed. ListServiceUsersRings with figures ringsRejected and the same filter lists these rings.
  - `ringsAnsweredElsewhere` — number **(required)** — Rings that ended because someone else answered the conversation (answeredElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsAnsweredElsewhere and the same filter lists these rings.
  - `ringsMovedElsewhere` — number **(required)** — Rings that ended because the conversation was transferred or forwarded elsewhere (movedElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsMovedElsewhere and the same filter lists these rings.
  - `ringsAbandoned` — number **(required)** — Rings that ended because the caller left the service (abandoned), by the time the ring ended. ListServiceUsersRings with figures ringsAbandoned and the same filter lists these rings.
  - `answeredLastRingMs` — number — Of answered, the length of the ring the user answered, summed: the stored length of each answered ring, from its start to its end, which for an answered ring is the answer. Only the rings counted in answeredLastRingCount; answeredLastRingMs / answeredLastRingCount is the average ring before an answer.
  - `answeredLastRingCount` — number **(required)** — Of answered, the conversations whose ring has a stored length: the rings answeredLastRingMs adds up. A ring has none when the PBX did not report when it started.
  - `answeredRingSumMs` — number — Of answered, every ring of the user for the conversation up to the answer, summed: the user's phone may have rung several times for the same conversation in the same service visit; this adds those rings up to the answer, the pauses between them not counted. Only the conversations counted in answeredRingCount; answeredRingSumMs / answeredRingCount is the average ring time before an answer, every ring counted. Equal to answeredLastRingMs for a user rung once per visit. The same idea as the queue report's answering-agent ring (ListServiceConversationsAggregations totalAnsweringAgentRingMs and avgAnsweringAgentRingMs), measured from different data.
  - `answeredRingCount` — number **(required)** — Of answered, the conversations whose ring sum is stored: the ones answeredRingSumMs adds up. It is not stored when one of the user's rings for that visit has no stored length (see answeredLastRingCount).
  - `totalHoldMs` — number — Of answered, the hold time of the conversations counted in conversationsWithHoldData, summed: the time the customer was on hold from the answer to the end of the service conversation, as ListServiceConversationsAggregations counts the same conversations' totalHoldMs. Part of totalTalkAndHoldMs. totalHoldMs / heldConversations is the average hold of a held conversation; totalHoldMs / conversationsWithHoldData the average over the conversations with hold data.
  - `conversationsWithHoldData` — number **(required)** — Of answered, the conversations for which the PBX reported a hold time, 0 included: the base of the hold figures. None is reported when the user answered the conversation again later in the same service visit (only the first answer carries it).
  - `heldConversations` — number **(required)** — Of conversationsWithHoldData, those put on hold at least once.
  - `totalTalkMs` — number — Of answered, the talk time without hold (talk and hold minus hold) of the conversations counted in conversationsWithHoldData, summed. totalTalkMs / conversationsWithHoldData is the average talk without hold. Short conversations and quick transfers still measure talk and hold.
  - `ringsMissed` — number **(required)** — ringsFailed + ringsRejected: the user's missed rings, those that ended unanswered on the user's side, those the service ended by giving up on the call (serviceTimedOut) and those the user declined. The rings someone else ended (ringsAnsweredElsewhere, ringsMovedElsewhere, ringsAbandoned) are not the user's and are not in it. In the totals, the sum over the users.
  - `avgHoldMs` — number — Average hold time per conversation put on hold: totalHoldMs / heldConversations. It leaves out the conversations never put on hold. _(format=double)_
  - `avgHoldPerAnsweredMs` — number — Average hold time per answered conversation: totalHoldMs / conversationsWithHoldData. Conversations never put on hold count with 0. _(format=double)_
  - `heldRate` — number — heldConversations / conversationsWithHoldData: the share of the answered conversations with hold data that were put on hold; 0 to 1. _(format=double)_
  - `avgTalkMs` — number — Average talk time without hold per answered conversation: totalTalkMs / conversationsWithHoldData. _(format=double)_
  - `avgAnsweredLastRingMs` — number — Average length of the ring the user answered: answeredLastRingMs / answeredLastRingCount. _(format=double)_
  - `avgAnsweredRingSumMs` — number — Average of the user's rings for a conversation up to the answer, every ring counted: answeredRingSumMs / answeredRingCount. _(format=double)_
  - `ringsAnsweredRate` — number — answered / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user answered; 0 to 1. Over rings, unlike the queue report's answeredRate, which is over service conversations. _(format=double)_
  - `ringsRejectedRate` — number — ringsRejected / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user declined, over the same denominator as ringsAnsweredRate; 0 to 1. In the totals, the totals' own ringsRejected over their own denominator, never an average of the users' rates; also per period. _(format=double)_
  - `transferRate` — number — transferred / answered: the share of the answered conversations that were handed on; 0 to 1. In the totals, the totals' own transferred over their own answered; also per period. _(format=double)_
  - `avgTalkAndHoldMs` — number — Average talk and hold time per answered conversation, each whole as in totalTalkAndHoldMs: totalTalkAndHoldMs / answered. In the totals, the totals' own sums; also per period. _(format=double)_
  - `medianTalkAndHoldMs` — number — Present when the request's include has talkStats: the median talk and hold time of the conversations counted in answered, each whole as in totalTalkAndHoldMs, interpolated between the two middle ones and rounded to the millisecond.
  - `p90TalkAndHoldMs` — number — Present when the request's include has talkStats: the 90th percentile of the same talk and hold times, interpolated and rounded as medianTalkAndHoldMs.
  - `maxTalkAndHoldMs` — number — Present when the request's include has talkStats: the longest of the same talk and hold times.
  - `shortConversations` — number — Present when the request's include has talkStats: of answered, the conversations with talk and hold under shortConversationSeconds. A transferred conversation under both thresholds counts here and in quickTransfers. ListServiceUsersRings with figures shortConversations, the same threshold and the same filter lists them.
  - `quickTransfers` — number — Present when the request's include has talkStats: of transferred, the conversations with talk and hold under quickTransferSeconds; exactly the threshold is not under it. A conversation under both thresholds counts here and in shortConversations. ListServiceUsersRings with figures quickTransfers, the same threshold and the same filter lists them.
  - `shortConversationRate` — number — Present when the request's include has talkStats: shortConversations / answered, the share of the answered conversations that were short, for the shortConversationSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_
  - `quickTransferRate` — number — Present when the request's include has talkStats: quickTransfers / transferred, the share of the transferred conversations that were quick, for the quickTransferSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_
- `time` — ServiceUsersTimeTotals — The time figures over the users of the request: sums of ServiceUserTimeFigures, and the extremes of the sessions.
  - `usersWithSession` — number **(required)** — Of the users, those with a session in the period.
  - `sessions` — number **(required)**
  - `sessionMs` — number **(required)**
  - `inactiveMs` — number **(required)**
  - `pauses` — number **(required)**
  - `pauseMs` — number **(required)**
  - `partialPauseMs` — number **(required)**
  - `wrapUpMs` — number **(required)**
  - `wrapUps` — number **(required)**
  - `talkAndHoldInSessionsMs` — number **(required)**
  - `otherServicesTalkAndHoldMs` — number — Present when the request set includeOtherServicesTalk.
  - `idleMs` — number **(required)**
  - `avgWrapUpMs` — number — Average wrap-up over the users: the totals' own wrapUpMs / wrapUps, never an average of the users' averages. Not per period. _(format=double)_
  - `avgHandleMs` — number — Average handle time per answered conversation: talk and hold plus wrap-up, over answered: (ServiceUsersTotals.rings.totalTalkAndHoldMs + wrapUpMs) / ServiceUsersTotals.rings.answered. Present when both the ring and the time figures are asked; not per period. _(format=double)_
  - `occupancyRate` — number — Occupancy: (talkAndHoldInSessionsMs + wrapUpMs) / (sessionMs - pauseMs), the share of the users' session time outside full pauses that they spent in talk and hold or in wrap-up, over the users of the request; 0 to 1. talkAndHoldInSessionsMs is the talk and hold inside the sessions, not the whole conversations of ServiceUserRingFigures.totalTalkAndHoldMs. Present with the time figures; not per period. Absent when sessionMs - pauseMs is 0 or less. _(format=double)_
  - `shortestSessionMs` — number — The shortest single session, its part inside the period.
  - `longestSessionMs` — number — The longest single session, its part inside the period.
  - `smallestUserSessionMs` — number — The smallest per-user sessionMs, over the users with a session.
  - `largestUserSessionMs` — number — The largest per-user sessionMs, over the users with a session.
- `buckets` — array — Present with groupBy: the ring figures of every user per period, summed as rings is.
  - _array of_ `ServiceUsersBucket`
    - `key` — string **(required)** — The period key: YYYY-MM-DD for granularity day, in the response's timeZone.
    - `group` — union **(required)** — What a bucket is: the member is the one of the request's groupBy.
      - _oneOf_ — exactly one of:
        - **`period`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
    - `rings` — ServiceUserRingFigures **(required)** — The figures counted from a user's rings: the user's answered conversations and the rings the user did not answer, by the time the ring ended. Cheap: read from the ring rows only. In ServiceUsersTotals, the sums over the users, except the talk and hold percentiles, which are taken over the conversations of every user together (not a percentile of the users' figures), and the averages and rates, which divide the totals' own sums. A conversation without a reported hold time is left out of every hold figure; a hold of 0 counts as not held.
      - `answered` — number **(required)** — Conversations the user answered, by the time of the answer inside the period. A conversation whose end never reached the cloud is not stored at all, and is not counted. ListServiceUsersRings with figures answered and the same filter lists them.
      - `completed` — number **(required)** — Of answered, the conversations not handed on: answered - transferred. ListServiceUsersRings with figures completed and the same filter lists them.
      - `transferred` — number **(required)** — Of answered, the conversations that were handed on: those that ended with the disconnect reason TRANSFER or FORWARD. An answered conversation that ends with FORWARD is counted here: a forward exists only before the answer. ListServiceUsersRings with figures transferred and the same filter lists them.
      - `totalTalkAndHoldMs` — number **(required)** — Talk and hold time of the conversations counted in answered, each whole, from the answer to the end of the service conversation, hold included. Averages per conversation use this figure. Being whole, it does not add up with the time figures to sessionMs when a conversation crosses the period's start or end, or outlives its session; ServiceUserTimeFigures.talkAndHoldInSessionsMs is the part that does.
      - `ringsFailed` — number **(required)** — The user's rings that ended unanswered on the user's side, and those the service ended by giving up on the call (serviceTimedOut), by the time the ring ended. A conversation the user answered on a later ring of the same service visit still leaves its earlier unanswered rings in this count. A ring the user declined is in ringsRejected instead. A ring that ended within about a second of the caller hanging up can be counted as abandoned instead, and two rings in that second as one. ListServiceUsersRings with figures ringsFailed and the same filter lists these rings.
      - `ringsRejected` — number **(required)** — Rings the user declined, by the time the ring ended: the phone declined the ring or answered busy, also a busy the phone sent by its own setting while the user was on another call. A ring declined within about a second before the caller hung up is counted in ringsAbandoned instead, and one declined within about a second before the service gave up on the call in ringsFailed. ListServiceUsersRings with figures ringsRejected and the same filter lists these rings.
      - `ringsAnsweredElsewhere` — number **(required)** — Rings that ended because someone else answered the conversation (answeredElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsAnsweredElsewhere and the same filter lists these rings.
      - `ringsMovedElsewhere` — number **(required)** — Rings that ended because the conversation was transferred or forwarded elsewhere (movedElsewhere), by the time the ring ended. ListServiceUsersRings with figures ringsMovedElsewhere and the same filter lists these rings.
      - `ringsAbandoned` — number **(required)** — Rings that ended because the caller left the service (abandoned), by the time the ring ended. ListServiceUsersRings with figures ringsAbandoned and the same filter lists these rings.
      - `answeredLastRingMs` — number — Of answered, the length of the ring the user answered, summed: the stored length of each answered ring, from its start to its end, which for an answered ring is the answer. Only the rings counted in answeredLastRingCount; answeredLastRingMs / answeredLastRingCount is the average ring before an answer.
      - `answeredLastRingCount` — number **(required)** — Of answered, the conversations whose ring has a stored length: the rings answeredLastRingMs adds up. A ring has none when the PBX did not report when it started.
      - `answeredRingSumMs` — number — Of answered, every ring of the user for the conversation up to the answer, summed: the user's phone may have rung several times for the same conversation in the same service visit; this adds those rings up to the answer, the pauses between them not counted. Only the conversations counted in answeredRingCount; answeredRingSumMs / answeredRingCount is the average ring time before an answer, every ring counted. Equal to answeredLastRingMs for a user rung once per visit. The same idea as the queue report's answering-agent ring (ListServiceConversationsAggregations totalAnsweringAgentRingMs and avgAnsweringAgentRingMs), measured from different data.
      - `answeredRingCount` — number **(required)** — Of answered, the conversations whose ring sum is stored: the ones answeredRingSumMs adds up. It is not stored when one of the user's rings for that visit has no stored length (see answeredLastRingCount).
      - `totalHoldMs` — number — Of answered, the hold time of the conversations counted in conversationsWithHoldData, summed: the time the customer was on hold from the answer to the end of the service conversation, as ListServiceConversationsAggregations counts the same conversations' totalHoldMs. Part of totalTalkAndHoldMs. totalHoldMs / heldConversations is the average hold of a held conversation; totalHoldMs / conversationsWithHoldData the average over the conversations with hold data.
      - `conversationsWithHoldData` — number **(required)** — Of answered, the conversations for which the PBX reported a hold time, 0 included: the base of the hold figures. None is reported when the user answered the conversation again later in the same service visit (only the first answer carries it).
      - `heldConversations` — number **(required)** — Of conversationsWithHoldData, those put on hold at least once.
      - `totalTalkMs` — number — Of answered, the talk time without hold (talk and hold minus hold) of the conversations counted in conversationsWithHoldData, summed. totalTalkMs / conversationsWithHoldData is the average talk without hold. Short conversations and quick transfers still measure talk and hold.
      - `ringsMissed` — number **(required)** — ringsFailed + ringsRejected: the user's missed rings, those that ended unanswered on the user's side, those the service ended by giving up on the call (serviceTimedOut) and those the user declined. The rings someone else ended (ringsAnsweredElsewhere, ringsMovedElsewhere, ringsAbandoned) are not the user's and are not in it. In the totals, the sum over the users.
      - `avgHoldMs` — number — Average hold time per conversation put on hold: totalHoldMs / heldConversations. It leaves out the conversations never put on hold. _(format=double)_
      - `avgHoldPerAnsweredMs` — number — Average hold time per answered conversation: totalHoldMs / conversationsWithHoldData. Conversations never put on hold count with 0. _(format=double)_
      - `heldRate` — number — heldConversations / conversationsWithHoldData: the share of the answered conversations with hold data that were put on hold; 0 to 1. _(format=double)_
      - `avgTalkMs` — number — Average talk time without hold per answered conversation: totalTalkMs / conversationsWithHoldData. _(format=double)_
      - `avgAnsweredLastRingMs` — number — Average length of the ring the user answered: answeredLastRingMs / answeredLastRingCount. _(format=double)_
      - `avgAnsweredRingSumMs` — number — Average of the user's rings for a conversation up to the answer, every ring counted: answeredRingSumMs / answeredRingCount. _(format=double)_
      - `ringsAnsweredRate` — number — answered / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user answered; 0 to 1. Over rings, unlike the queue report's answeredRate, which is over service conversations. _(format=double)_
      - `ringsRejectedRate` — number — ringsRejected / (answered + ringsFailed + ringsRejected): the share of the user's rings that the user declined, over the same denominator as ringsAnsweredRate; 0 to 1. In the totals, the totals' own ringsRejected over their own denominator, never an average of the users' rates; also per period. _(format=double)_
      - `transferRate` — number — transferred / answered: the share of the answered conversations that were handed on; 0 to 1. In the totals, the totals' own transferred over their own answered; also per period. _(format=double)_
      - `avgTalkAndHoldMs` — number — Average talk and hold time per answered conversation, each whole as in totalTalkAndHoldMs: totalTalkAndHoldMs / answered. In the totals, the totals' own sums; also per period. _(format=double)_
      - `medianTalkAndHoldMs` — number — Present when the request's include has talkStats: the median talk and hold time of the conversations counted in answered, each whole as in totalTalkAndHoldMs, interpolated between the two middle ones and rounded to the millisecond.
      - `p90TalkAndHoldMs` — number — Present when the request's include has talkStats: the 90th percentile of the same talk and hold times, interpolated and rounded as medianTalkAndHoldMs.
      - `maxTalkAndHoldMs` — number — Present when the request's include has talkStats: the longest of the same talk and hold times.
      - `shortConversations` — number — Present when the request's include has talkStats: of answered, the conversations with talk and hold under shortConversationSeconds. A transferred conversation under both thresholds counts here and in quickTransfers. ListServiceUsersRings with figures shortConversations, the same threshold and the same filter lists them.
      - `quickTransfers` — number — Present when the request's include has talkStats: of transferred, the conversations with talk and hold under quickTransferSeconds; exactly the threshold is not under it. A conversation under both thresholds counts here and in shortConversations. ListServiceUsersRings with figures quickTransfers, the same threshold and the same filter lists them.
      - `shortConversationRate` — number — Present when the request's include has talkStats: shortConversations / answered, the share of the answered conversations that were short, for the shortConversationSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_
      - `quickTransferRate` — number — Present when the request's include has talkStats: quickTransfers / transferred, the share of the transferred conversations that were quick, for the quickTransferSeconds that applied; 0 to 1. In the totals, the totals' own sums; also per period. _(format=double)_
- `perUser` — ServiceUsersPerUserStatistics — The spread of the users' own figures over the users of the request. A figure is counted over the users that have it, a rate or an average being absent for a user with nothing to divide by, and whose answered is at least the response's perUserMinimumAnswered; answered itself is counted over every user of the request. A user whose conversations have hold data and none was put on hold has no avgHoldMs, and counts as 0 in it. A figure of a group the request did not compute is absent, as are quickTransferRate and shortConversationRate without include talkStats.
  - `users` — ServiceUsersPerUserCounts **(required)** — How many users a figure's statistics are over, each named as in ServiceUsersPerUserFigures.
    - `answered` — number
    - `ringsMissed` — number
    - `ringsAnsweredRate` — number
    - `ringsRejectedRate` — number
    - `transferRate` — number
    - `quickTransferRate` — number
    - `shortConversationRate` — number
    - `avgAnsweredRingSumMs` — number
    - `avgTalkMs` — number
    - `avgHoldMs` — number
    - `avgWrapUpMs` — number
  - `smallest` — ServiceUsersPerUserFigures **(required)** — One statistic of the users' own figures, each named as in ServiceUserRingFigures and ServiceUserTimeFigures. Each is a value of the users' own figures or between two of them, not rounded.
    - `answered` — number _(format=double)_
    - `ringsMissed` — number _(format=double)_
    - `ringsAnsweredRate` — number _(format=double)_
    - `ringsRejectedRate` — number _(format=double)_
    - `transferRate` — number _(format=double)_
    - `quickTransferRate` — number _(format=double)_
    - `shortConversationRate` — number _(format=double)_
    - `avgAnsweredRingSumMs` — number _(format=double)_
    - `avgTalkMs` — number _(format=double)_
    - `avgHoldMs` — number _(format=double)_
    - `avgWrapUpMs` — number _(format=double)_
  - `p25` — ServiceUsersPerUserFigures **(required)** — One statistic of the users' own figures, each named as in ServiceUserRingFigures and ServiceUserTimeFigures. Each is a value of the users' own figures or between two of them, not rounded.
    - `answered` — number _(format=double)_
    - `ringsMissed` — number _(format=double)_
    - `ringsAnsweredRate` — number _(format=double)_
    - `ringsRejectedRate` — number _(format=double)_
    - `transferRate` — number _(format=double)_
    - `quickTransferRate` — number _(format=double)_
    - `shortConversationRate` — number _(format=double)_
    - `avgAnsweredRingSumMs` — number _(format=double)_
    - `avgTalkMs` — number _(format=double)_
    - `avgHoldMs` — number _(format=double)_
    - `avgWrapUpMs` — number _(format=double)_
  - `median` — ServiceUsersPerUserFigures **(required)** — One statistic of the users' own figures, each named as in ServiceUserRingFigures and ServiceUserTimeFigures. Each is a value of the users' own figures or between two of them, not rounded.
    - `answered` — number _(format=double)_
    - `ringsMissed` — number _(format=double)_
    - `ringsAnsweredRate` — number _(format=double)_
    - `ringsRejectedRate` — number _(format=double)_
    - `transferRate` — number _(format=double)_
    - `quickTransferRate` — number _(format=double)_
    - `shortConversationRate` — number _(format=double)_
    - `avgAnsweredRingSumMs` — number _(format=double)_
    - `avgTalkMs` — number _(format=double)_
    - `avgHoldMs` — number _(format=double)_
    - `avgWrapUpMs` — number _(format=double)_
  - `p75` — ServiceUsersPerUserFigures **(required)** — One statistic of the users' own figures, each named as in ServiceUserRingFigures and ServiceUserTimeFigures. Each is a value of the users' own figures or between two of them, not rounded.
    - `answered` — number _(format=double)_
    - `ringsMissed` — number _(format=double)_
    - `ringsAnsweredRate` — number _(format=double)_
    - `ringsRejectedRate` — number _(format=double)_
    - `transferRate` — number _(format=double)_
    - `quickTransferRate` — number _(format=double)_
    - `shortConversationRate` — number _(format=double)_
    - `avgAnsweredRingSumMs` — number _(format=double)_
    - `avgTalkMs` — number _(format=double)_
    - `avgHoldMs` — number _(format=double)_
    - `avgWrapUpMs` — number _(format=double)_
  - `largest` — ServiceUsersPerUserFigures **(required)** — One statistic of the users' own figures, each named as in ServiceUserRingFigures and ServiceUserTimeFigures. Each is a value of the users' own figures or between two of them, not rounded.
    - `answered` — number _(format=double)_
    - `ringsMissed` — number _(format=double)_
    - `ringsAnsweredRate` — number _(format=double)_
    - `ringsRejectedRate` — number _(format=double)_
    - `transferRate` — number _(format=double)_
    - `quickTransferRate` — number _(format=double)_
    - `shortConversationRate` — number _(format=double)_
    - `avgAnsweredRingSumMs` — number _(format=double)_
    - `avgTalkMs` — number _(format=double)_
    - `avgHoldMs` — number _(format=double)_
    - `avgWrapUpMs` — number _(format=double)_

**`TemplateParameter`**

- `name` — string **(required)**
- `value` — string **(required)**

**`TemplateWithParameters`**

- `name` — string **(required)**
- `parameters` — array
  - _array of_ `TemplateParameter`
    - `name` — string **(required)**
    - `value` — string **(required)**

**`TranscriptionSentiment`**

_Sentiment label for a transcription chunk. Shared between calls and conferences._

- string _(enum: `POSITIVE`, `NEGATIVE`, `MIXED`, `NEUTRAL`)_

**`TranscriptionTextChunk`**

- `id` — string **(required)**
- `name` — string **(required)**
- `text` — string **(required)**
- `time` — string **(required)**
- `offset` — number **(required)**

**`UnauthorizedExceptionResponseContent`**

- `message` — string **(required)**

**`Unit`**

- Unit

**`UpdateCallRequestContent`**

- `tags` — array
  - _array of_ `string`

**`UpdateCallResponseContent`**

- `call` — CallRecord **(required)**
  - `flowIndex` — number **(required)**
  - `startTime` — number **(required)**
  - `endTime` — number **(required)**
  - `connectTime` — number — Duration when the called party's phone rang (Ring Time in UI)
  - `talkTime` — number — Duration of conversation from the moment the call is answered until it ends, excluding hold time
  - `waitTime` — number — Duration spent on IVR, dialplan applications, playback, etc. before the call is answered
  - `queueTime` — number — Duration of call waiting in queue
  - `holdTime` — number — Duration the call was on hold after being answered
  - `duration` — number **(required)** — Total duration = connectTime + waitTime + queueTime + talkTime + holdTime
  - `caller` — CallParticipant
    - `type` — string **(required)** _(enum: `REMOTE`, `LOCAL`)_
    - `phone` — string
    - `name` — string
    - `company` — string _(minLen=3; maxLen=30)_
    - `email` — string
    - `userId` — string
    - `userExtension` — string
    - `userDepartment` — string
    - `groupId` — string
    - `groupName` — string
    - `userAgent` — string
    - `userDevice` — string _(enum: `COLLABORATION_WEB`, `COLLABORATION_IOS`, `COLLABORATION_ANDROID`, `XBEES_WEB`, `XBEES_IOS`, `XBEES_ANDROID`, `WILDIX_PHONE`, `WILDIX_DEVICE`, `VOICEBOT`, `UNKNOWN`, `COLLABORATION7_WEB`, `COLLABORATION7_IOS`, … (+5))_
    - `role` — string **(required)** _(enum: `CLIENT`, `AGENT`)_
    - `license` — string
    - `sipCallId` — string — A unique identifier for the SIP call session used to control the call e.g., answer, hold, transfer, hang up.
    - `publicAddress` — string — Represents a network endpoint consisting of a public IP address and a port number. Example: '123.45.67.89:59317'
    - `privateAddress` — string — Represents a network endpoint consisting of a private IP address and a port number. Example: '172.16.1.2:54003'
    - `location` — string — The location specifies a geographic point using latitude and longitude coordinates. Example 'lat=29.3008&lon=1.7002'
  - `callee` — CallParticipant
    - `type` — string **(required)** _(enum: `REMOTE`, `LOCAL`)_
    - `phone` — string
    - `name` — string
    - `company` — string _(minLen=3; maxLen=30)_
    - `email` — string
    - `userId` — string
    - `userExtension` — string
    - `userDepartment` — string
    - `groupId` — string
    - `groupName` — string
    - `userAgent` — string
    - `userDevice` — string _(enum: `COLLABORATION_WEB`, `COLLABORATION_IOS`, `COLLABORATION_ANDROID`, `XBEES_WEB`, `XBEES_IOS`, `XBEES_ANDROID`, `WILDIX_PHONE`, `WILDIX_DEVICE`, `VOICEBOT`, `UNKNOWN`, `COLLABORATION7_WEB`, `COLLABORATION7_IOS`, … (+5))_
    - `role` — string **(required)** _(enum: `CLIENT`, `AGENT`)_
    - `license` — string
    - `sipCallId` — string — A unique identifier for the SIP call session used to control the call e.g., answer, hold, transfer, hang up.
    - `publicAddress` — string — Represents a network endpoint consisting of a public IP address and a port number. Example: '123.45.67.89:59317'
    - `privateAddress` — string — Represents a network endpoint consisting of a private IP address and a port number. Example: '172.16.1.2:54003'
    - `location` — string — The location specifies a geographic point using latitude and longitude coordinates. Example 'lat=29.3008&lon=1.7002'
  - `service` — string
  - `serviceNumber` — string
  - `destination` — string
  - `direction` — string _(enum: `INTERNAL`, `INBOUND`, `OUTBOUND`, `UNDEFINED`)_
  - `trunkName` — string
  - `trunkDirection` — string
  - `queueName` — string
  - `queueId` — string
  - `queuePosition` — number — Position of the call in the queue (1-based). Updated from consume events and emitted on live progress and record flows.
  - `tags` — array
    - _array of_ `string`
  - `flags` — array
    - _array of_ `string`
  - `callerMos` — string
  - `calleeMos` — string
  - `xhoppersConfId` — string
  - `recordings` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
    - _array of_ `string`
  - `recordingsData` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
    - _array of_ `CallFlowRecording`
      - `fileName` — string **(required)**
      - `start` — number **(required)**
      - `end` — number **(required)**
      - `owner` — string **(required)** _(enum: `callee`, `caller`, `system`)_
      - `url` — string **(required)**
      - `pauses` — array **(required)**
        - _(nesting depth limit — see `CallRecordPause` in the Schemas appendix)_
  - `mergeWith` — string
  - `splitReason` — string
  - `splitTransferType` — string
  - `consultationOf` — string — The call that this call is a consultation for, as a PBX LinkedID without the company prefix. Present on the flow that rings the target of an attended transfer; absent on other flows and other calls.
  - `remotePhone` — string
  - `remotePhoneCountryCode` — number
  - `remotePhoneCountryCodeStr` — string
  - `remotePhoneLocation` — string
  - `callStatus` — string _(enum: `COMPLETED`, `MISSED`)_
  - `transcriptionStatus` — string _(enum: `AVAILABLE`, `POST_TRANSCRIPTION`, `UNAVAILABLE`)_
  - `transcriptionLanguage` — string
  - `transcriptionSeconds` — number
  - `annotationsStatus` — string _(enum: `AVAILABLE`, `UNAVAILABLE`)_
  - `annotationsByKey` — AnnotationsMap — The newest annotation per `AnnotationKey`: the current value of everything the conversation tracks, without reading the history. Keyed annotations only — a one-off annotation appears solely in `annotations`.
    - _map of_ `Annotation`
      - `id` — string **(required)** — Identity of this emission. Annotations are applied once per id: re-sending one already recorded on the conversation is ignored.
      - `time` — number **(required)**
      - `key` — string — Identity of the value, when the annotation is one reading of something that changes over the conversation. See AnnotationKey. _(pattern=^[a-z0-9][a-z0-9_.-]*$; maxLen=100)_
      - `payload` — union **(required)**
        - _(nesting depth limit — see `AnnotationPayload` in the Schemas appendix)_
      - `source` — AnnotationSource **(required)** — Producer of an annotation. Generic identifiers allow callers to attach context such as tool id/name, user id/name, etc., without constraining the source type to a fixed shape.
        - _(nesting depth limit — see `AnnotationSource` in the Schemas appendix)_
  - `attachment` — string — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
  - `attachmentType` — string _(enum: `VOICEMAIL`, `FAX`)_
  - `attachmentDestinations` — array — Consider to use `attachments` instead. This shape is deprecated. _(deprecated)_
    - _array of_ `CallFlowAttachmentDestination`
      - `phone` — string
      - `name` — string
      - `email` — string
      - `userId` — string
      - `userExtension` — string
      - `userDepartment` — string
      - `groupId` — string
      - `groupName` — string
  - `attachments` — array
    - _array of_ `CallFlowAttachment`
      - _oneOf_ — exactly one of:
        - **`recording`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`fax`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
        - **`voicemail`**
          - _(nesting depth limit — inline object, see the parent schema in the Schemas appendix)_
  - `notifications` — CallFlowNotifications
    - `destinations` — array
      - _array of_ `CallFlowAttachmentDestination`
        - _(nesting depth limit — see `CallFlowAttachmentDestination` in the Schemas appendix)_
    - `type` — array
      - _array of_ `string`
  - `id` — string **(required)**
  - `pbx` — string **(required)**
  - `time` — number **(required)**
  - `company` — string **(required)** _(minLen=3; maxLen=30)_
  - `licenses` — array **(required)**
    - _array of_ `License`
  - `type` — object **(required)**
  - `callStatusForCallee` — string _(enum: `ANSWERED`, `ANSWERED_LATER`, `MISSED`, `MISSED_LATER`, `VOICEMAIL_DUPLICATE`, `PENDING`)_

**`User`**

- `id` — string **(required)** _(minLen=12; maxLen=12)_
- `name` — string
- `email` — string _(pattern=^(^[\w+-]+(\.[\w+-]+)*)@(([\w-]+\.)+\w{2,}$)$)_
- `phone` — string
- `picture` — string
- `locale` — string
- `timeZone` — string
- `company` — string
- `bot` — boolean
- `pbxDomain` — string
- `pbxPort` — string
- `pbxExtension` — string
- `pbxSerial` — string
- `pbxUserId` — string
- `pbxGroupId` — string
- `createdAt` — string
- `updatedAt` — string

**`ValidationExceptionResponseContent`**

- `message` — string **(required)**

**`WilmaChatArtifact`**

_An artifact the turn shared. The files stay in the artifacts store; `artifactId` opens it._

- `artifactId` — string **(required)** _(minLen=1; maxLen=64)_
- `title` — string **(required)** _(minLen=1; maxLen=256)_
- `kind` — string **(required)** _(minLen=1; maxLen=32)_
- `size` — number **(required)** _(min=0)_
- `name` — string _(minLen=1; maxLen=256)_

**`WilmaChatElement`**

_On every agent reply of a Wilma chat on the stream transport: the session and turn that produced it, how the turn went and what it shared. `verbosity` is the agent's setting when the session started; clients decide from it what to show. The turn's events are `startIndex`..`endIndex` of the session log: read them with GetSessionEvents(sessionId, startIndex)._

- `sessionId` — string **(required)** _(minLen=1; maxLen=64)_
- `verbosity` — string **(required)** — How much of a chat turn x-bees shows while the agent works. SMS and WhatsApp always send one final text. _(enum: `none`, `simple`, `full`)_
- `turn` — number **(required)** — The turn of the session that produced this message. A steer that joins a running turn shares it. _(min=1)_
- `startIndex` — number **(required)** — Index of the turn's first event (`turnStarted`) in the session log. _(min=0)_
- `endIndex` — number — Index of the turn's last event (completed, failed or stopped). Absent when the message was written before the turn ended. _(min=0)_
- `summary` — WilmaChatTurnSummary **(required)** — How the turn went. The calls themselves (input, output) are not stored here: they are the turn's events in the session log.
  - `outcome` — string **(required)** — How the turn ended. _(enum: `done`, `stopped`, `failed`)_
  - `durationMs` — number — From the turn's start to its end. Absent when the turn had not ended.
  - `toolCount` — number **(required)** — Steps the turn took, counted as the Wilma assistant counts its work steps: each tool call and each sandbox step (`SandboxStartedEvent`, `SandboxFailedEvent`).
  - `failedCount` — number **(required)** — Steps that failed: calls that failed, including those the stop or failure cut off, and sandbox steps that failed.
- `artifacts` — array
  - _array of_ `WilmaChatArtifact`
    - `artifactId` — string **(required)** _(minLen=1; maxLen=64)_
    - `title` — string **(required)** _(minLen=1; maxLen=256)_
    - `kind` — string **(required)** _(minLen=1; maxLen=32)_
    - `size` — number **(required)** _(min=0)_
    - `name` — string _(minLen=1; maxLen=256)_

**`WilmaChatTurnOutcome`**

_How the turn ended._

- string _(enum: `done`, `stopped`, `failed`)_

**`WilmaChatTurnSummary`**

_How the turn went. The calls themselves (input, output) are not stored here: they are the turn's events in the session log._

- `outcome` — string **(required)** — How the turn ended. _(enum: `done`, `stopped`, `failed`)_
- `durationMs` — number — From the turn's start to its end. Absent when the turn had not ended.
- `toolCount` — number **(required)** — Steps the turn took, counted as the Wilma assistant counts its work steps: each tool call and each sandbox step (`SandboxStartedEvent`, `SandboxFailedEvent`).
- `failedCount` — number **(required)** — Steps that failed: calls that failed, including those the stop or failure cut off, and sandbox steps that failed.

</details>
