## History API

_OpenAPI: WDA History service — version v2_

**Servers**

- `https://wda.wildix.com` — Production
- `https://wda-stable.wildix.com` — Stable
- `https://wda-stage.wildix.com` — Stage

### Other

#### `GET` `/v2/history/calls/{callId}/flows/{flowIndex}`

Gets a call by callId and flowIndex.

- operationId: `GetCall`
- **Scopes**: `history:GetCall`, `history:read`
- **Parameters**
  - `callId` (path) — string **(required)**
  - `flowIndex` (path) — number **(required)**
  - `company` (query) — string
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
- Errors: `400`, `403`, `404`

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
- Errors: `400`, `403`, `404`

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
- Errors: `400`, `403`, `404`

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
- Errors: `400`, `403`, `404`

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
- Errors: `400`, `403`, `404`

#### `GET` `/v2/history/chats/{chatId}`

Gets a chat by chatId.

- operationId: `GetChat`
- **Scopes**: `history:GetChat`, `history:read`
- **Parameters**
  - `chatId` (path) — string **(required)** — A unique identifier that distinguishes each chat session within a channel.
  - `company` (query) — string _(minLen=3; maxLen=30)_
- **Response 200** (`GetChatResponseContent`)
  - `chat` — ChatRecord **(required)**
    - `id` — string — A unique chat channel identifier, distinguish each chat channel across different types.
    - `chatId` — string — A unique identifier that distinguishes each chat session within a channel.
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
      - `access` — string _(enum: `private`, `public`)_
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
      - `messagingChannel` — string — A customer messaging channel that reaches x-bees through classound and is not SMS or WhatsApp. One discriminator instead of a boolean per channel, so a new channel adds a member here and not a set of channel fields. An RCS conversation is not a telephony channel, and its customer id is the person's phone number. _(enum: `messenger`, `instagram`, `rcs`)_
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
- Errors: `400`, `403`, `404`

#### `GET` `/v2/history/chats/{chatId}/annotations`

Gets annotations for a chat by chatId.

- operationId: `GetChatAnnotations`
- **Scopes**: `history:GetChatAnnotations`, `history:read`
- **Parameters**
  - `chatId` (path) — string **(required)** — A unique identifier that distinguishes each chat session within a channel.
  - `company` (query) — string _(minLen=3; maxLen=30)_
- **Response 200** (`GetChatAnnotationsResponseContent`)
  - `annotations` — ChatAnnotationsRecord **(required)**
    - `id` — string — A unique chat channel identifier, distinguish each chat channel across different types.
    - `chatId` — string — A unique identifier that distinguishes each chat session within a channel.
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
- Errors: `400`, `403`, `404`

#### `GET` `/v2/history/chats/{chatId}/transcription`

Gets the transcription for a chat by chatId.

- operationId: `GetChatTranscription`
- **Scopes**: `history:GetChatTranscription`, `history:read`
- **Parameters**
  - `chatId` (path) — string **(required)** — A unique identifier that distinguishes each chat session within a channel.
  - `company` (query) — string _(minLen=3; maxLen=30)_
- **Response 200** (`GetChatTranscriptionResponseContent`)
  - `transcription` — ChatTranscriptionRecord **(required)**
    - `id` — string — A unique chat channel identifier, distinguish each chat channel across different types.
    - `chatId` — string — A unique identifier that distinguishes each chat session within a channel.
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
        - `messagingChannel` — string — A customer messaging channel that reaches x-bees through classound and is not SMS or WhatsApp. One discriminator instead of a boolean per channel, so a new channel adds a member here and not a set of channel fields. An RCS conversation is not a telephony channel, and its customer id is the person's phone number. _(enum: `messenger`, `instagram`, `rcs`)_
        - `messagingStatus` — string — The delivery state of a message an x-bees user sent over a customer messaging channel (see MessagingChannel), the same four states as WhatsApp. TRYING, SENT and ERROR are written by kite around the send; DELIVERED and a late ERROR arrive through the channel's status stream event (MESSENGER.STATUS, RCS.STATUS). A READ report is recorded as DELIVERED, as the WhatsApp producer does one hop earlier. _(enum: `trying`, `sent`, `error`, `delivered`)_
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
- Errors: `400`, `403`, `404`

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
      - `messagingChannel` — string — A customer messaging channel that reaches x-bees through classound and is not SMS or WhatsApp. One discriminator instead of a boolean per channel, so a new channel adds a member here and not a set of channel fields. An RCS conversation is not a telephony channel, and its customer id is the person's phone number. _(enum: `messenger`, `instagram`, `rcs`)_
      - `messagingStatus` — string — The delivery state of a message an x-bees user sent over a customer messaging channel (see MessagingChannel), the same four states as WhatsApp. TRYING, SENT and ERROR are written by kite around the send; DELIVERED and a late ERROR arrive through the channel's status stream event (MESSENGER.STATUS, RCS.STATUS). A READ report is recorded as DELIVERED, as the WhatsApp producer does one hop earlier. _(enum: `trying`, `sent`, `error`, `delivered`)_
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
- Errors: `400`, `403`, `404`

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
          - `license` — string _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`)_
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
- Errors: `400`, `403`, `404`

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
- Errors: `400`, `403`, `404`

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
- Errors: `400`, `403`, `404`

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
- Errors: `400`, `403`, `404`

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
- Errors: `400`

#### `POST` `/v2/history/services/conversations` 🆕

The service conversations themselves: one row per stay of a conversation in one service, newest first, keyset-paginated. Cheap: one page read through an index, however long the window; pages are requested one at a time. A value that matches few conversations can read the whole window before a page fills. Conversations whose outcome could not be determined are listed with outcome unknown. A user token needs a premium licence.

- operationId: `ListServiceConversations`
- **Scopes**: `history:ListServiceConversations`, `history:read`
- **Parameters**
  - `company` (query) — string — The unique identifier of the tenant when a service token is used. _(minLen=3; maxLen=30)_
- **Request body** (`application/json` — `ListServiceConversationsRequestContent`) **(required)**
  - `filter` — ServiceConversationsFilter **(required)** — What the figures and the list are computed over: the window, the scope and the SLA thresholds. An omitted or empty list means no restriction. Members marked SLOW PATH cannot be answered from the daily pre-computed rows, so a request carrying one is computed from the individual conversations of the whole window; the list stays an index page.
    - `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
    - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400.
      - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
      - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
      - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
    - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted; a PBX of another company gives empty figures. Required with a service or API-key token.
    - `serviceIds` — array — Services (call groups, queues) to include, by id. _(maxItems=1000)_
      - _array of_ `string`
    - `extensions` — array — Users to include, by extension, across every service: the conversations one of them answered, and the conversations nobody answered that rang one of them. Only all-digit extensions are accepted. SLOW PATH. _(maxItems=1000)_
      - _array of_ `string`
    - `outcomes` — array — Keep the conversations of the counts named, combined with OR; each value selects exactly the conversations of the ServiceConversationsCounts member of the same name (answered: completed + transferred). A selection that keeps every conversation is answered as no filter. lost, overflow and received are judged over the whole call, whatever services the request names. SLOW PATH, except a selection that keeps every conversation. _(maxItems=1000)_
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
      - `holdMs` — number — The part of talkAndHoldMs the caller spent on hold. Absent when nobody answered or the PBX did not send it (older PBXs, conversations before the hold time was collected).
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
      - `outcome` — string **(required)** — completed | transferred | abandoned | unanswered | unknown. An open vocabulary: a client must tolerate a value not listed here.
      - `disconnectReason` — string — The reason the conversation left the service, as the PBX gave it on the END event, upper-cased: HANGUP, TRANSFER, FORWARD, PICKUP, TIMEOUT, EMPTY, EXITWITHKEY, JOINEMPTY, FULL, COMPATIBILITY, UNKNOWN. Absent when the END carried none.
      - `lost` — boolean — Set on abandoned and unanswered rows only: true when this was the last service conversation of its conversation (lost), false when a later one followed (overflow).
      - `totalQueueWaitMs` — number **(required)** — The total queue wait: waitMs summed over every service conversation of the same conversation, services outside the filter included.
      - `serviceConversationsCount` — number **(required)** — How many service conversations the same conversation has, services outside the filter included.
  - `nextCursor` — string — Cursor for the next page; absent on the last page.
- Errors: `400`, `403`

#### `POST` `/v2/history/services/conversations/aggregations` 🆕

Figures over the service conversations of one PBX: one metrics block for the whole filter, or one bucket per value of groupBy. Every bucket carries the filter that lists its conversations with ListServiceConversations. Cost: without groupBy, and with groupBy service (without a base) or period (except granularity hour), closed days come from pre-computed daily rows, and the individual conversations are read only for today, for yesterday until its daily rows exist (early each morning in the PBX's zone), and whenever the filter names extensions, outcomes, disconnect reasons, an hour range, days of week or a band of wait or of talk and hold; suitable for a page's first request. The other groupings read every conversation of the window on each request; request them when the user asks for them, not on page open. More than 1000 buckets is rejected with 400. A user token needs a premium licence; PBX, API-key and service tokens are not limited by licence.

- operationId: `ListServiceConversationsAggregations`
- **Scopes**: `history:ListServiceConversationsAggregations`, `history:read`
- **Parameters**
  - `company` (query) — string — The unique identifier of the tenant when a service token is used. _(minLen=3; maxLen=30)_
- **Request body** (`application/json` — `ListServiceConversationsAggregationsRequestContent`) **(required)**
  - `filter` — ServiceConversationsFilter **(required)** — What the figures and the list are computed over: the window, the scope and the SLA thresholds. An omitted or empty list means no restriction. Members marked SLOW PATH cannot be answered from the daily pre-computed rows, so a request carrying one is computed from the individual conversations of the whole window; the list stays an index page.
    - `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
    - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400.
      - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
      - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
      - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
    - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted; a PBX of another company gives empty figures. Required with a service or API-key token.
    - `serviceIds` — array — Services (call groups, queues) to include, by id. _(maxItems=1000)_
      - _array of_ `string`
    - `extensions` — array — Users to include, by extension, across every service: the conversations one of them answered, and the conversations nobody answered that rang one of them. Only all-digit extensions are accepted. SLOW PATH. _(maxItems=1000)_
      - _array of_ `string`
    - `outcomes` — array — Keep the conversations of the counts named, combined with OR; each value selects exactly the conversations of the ServiceConversationsCounts member of the same name (answered: completed + transferred). A selection that keeps every conversation is answered as no filter. lost, overflow and received are judged over the whole call, whatever services the request names. SLOW PATH, except a selection that keeps every conversation. _(maxItems=1000)_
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
        - `user` — ServiceConversationsGroupByNoSettings **(required)** — A grouping without settings.
      - **`disconnectReason`**
        - `disconnectReason` — ServiceConversationsGroupByDisconnectReason **(required)**
          - `base` — string **(required)** — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
      - **`talkAndHoldTime`**
        - `talkAndHoldTime` — ServiceConversationsGroupByTalkAndHoldTime **(required)** — The ladder of talk and hold time: bandSteps bands of bandSeconds seconds, the last one open-ended; 20 x 7 by default.
          - `bandSeconds` — number _(default=20; min=1; max=3600)_
          - `bandSteps` — number _(default=7; min=1; max=60)_
      - **`waitTime`**
        - `waitTime` — ServiceConversationsGroupByWaitTime **(required)** — The wait ladder: bandSteps bands of bandSeconds seconds, the last one open-ended; 20 x 7 by default. bandSeconds must be a multiple of 5 and the closed bands must end at or under 120 s, else 400.
          - `base` — string **(required)** — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
          - `bandSeconds` — number _(default=20; min=5; max=120)_
          - `bandSteps` — number _(default=7; min=1; max=60)_
- **Response 200** (`ListServiceConversationsAggregationsResponseContent`)
  - `timeZone` — string **(required)** — The IANA timezone the dates and buckets of this response are in: the PBX's own zone unless the request named one of the zones that PBX has stamped.
  - `pbx` — string **(required)** — The PBX serial this response covers: from filter.pbx or from the caller's token.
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
        - `user` — ServiceConversationsGroupByNoSettings **(required)** — A grouping without settings.
      - **`disconnectReason`**
        - `disconnectReason` — ServiceConversationsGroupByDisconnectReason **(required)**
          - `base` — string **(required)** — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
      - **`talkAndHoldTime`**
        - `talkAndHoldTime` — ServiceConversationsGroupByTalkAndHoldTime **(required)** — The ladder of talk and hold time: bandSteps bands of bandSeconds seconds, the last one open-ended; 20 x 7 by default.
          - `bandSeconds` — number _(default=20; min=1; max=3600)_
          - `bandSteps` — number _(default=7; min=1; max=60)_
      - **`waitTime`**
        - `waitTime` — ServiceConversationsGroupByWaitTime **(required)** — The wait ladder: bandSteps bands of bandSeconds seconds, the last one open-ended; 20 x 7 by default. bandSeconds must be a multiple of 5 and the closed bands must end at or under 120 s, else 400.
          - `base` — string **(required)** — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
          - `bandSeconds` — number _(default=20; min=5; max=120)_
          - `bandSteps` — number _(default=7; min=1; max=60)_
  - `metrics` — ServiceConversationsMetrics — The metrics of a set of conversations. Every figure is per service conversation: a call that went through several services counts in each with that service's own wait and ringing. Averages are absent when their base is empty.
    - `counts` — ServiceConversationsCounts **(required)** — Conversation counts by outcome. completed + transferred + abandoned + unanswered + unknown = offered. Conversations whose outcome could not be determined stay in the total as a count of their own and are left out of every average and SLA figure.
      - `offered` — number **(required)** — Every conversation, all outcomes, unknown included.
      - `received` — number **(required)** — The conversations that ended in this service: offered - overflow = completed + transferred + lost + unknown.
      - `completed` — number **(required)** — Answered by an agent and kept: the disconnect reason is neither TRANSFER nor FORWARD.
      - `transferred` — number **(required)** — Answered by an agent and then handed on (disconnect reason TRANSFER or FORWARD).
      - `abandoned` — number **(required)** — Nobody answered and the disconnect reason is a hang-up: the caller hung up, or a rule took the call out of the queue.
      - `shortAbandoned` — number **(required)** — Of abandoned, the conversations whose wait, ring included, was at most 5 seconds.
      - `unanswered` — number **(required)** — Nobody answered and the wait ended for any other reason: a timeout, an empty queue, the caller leaving by a keypad option, a reason the classification does not name, or a hand-off before anyone answered.
      - `unknown` — number **(required)** — Conversations whose outcome could not be determined from their events.
      - `lost` — number **(required)** — Of abandoned and unanswered, those that were the last service conversation of their call: no later service took the caller.
      - `lostAbandoned` — number **(required)** — Of lost, those that were abandoned.
      - `lostUnanswered` — number **(required)** — Of lost, those that ended unanswered. lostAbandoned + lostUnanswered = lost.
      - `overflow` — number **(required)** — abandoned + unanswered - lost: a later service conversation of the call followed.
    - `rates` — ServiceConversationsRates **(required)** — The shares, as fractions from 0 to 1, computed from the counts of the same block. A rate is absent when its denominator is 0. Over several services or periods do not average them: add the counts and divide once.
      - `answered` — number — (completed + transferred) / received. _(format=double)_
      - `transferred` — number — transferred / received. _(format=double)_
      - `lost` — number — lost / received. _(format=double)_
      - `abandoned` — number — abandoned / offered. _(format=double)_
      - `unanswered` — number — unanswered / offered. _(format=double)_
      - `answeredWithin` — number — sla.answeredWithin / sla.eligible: the service level. _(format=double)_
      - `abandonedWithin` — number — sla.abandonedWithin / sla.eligible. _(format=double)_
      - `held` — number — heldConversations / holdKnownConversations: the share of the answered conversations put on hold. Absent when no hold is known. _(format=double)_
    - `sla` — ServiceConversationsSlaCounts **(required)** — The SLA counts. Over several services or periods, add the counts first and divide once; never average the rates.
      - `thresholdSeconds` — number **(required)** — The default threshold that applied; in a service bucket, that service's own threshold.
      - `answeredWithin` — number **(required)** — Completed or transferred conversations whose wait, ring included, is at most the threshold of their service.
      - `abandonedWithin` — number **(required)** — Abandoned conversations whose wait is at most the threshold of their service, without the short abandons.
      - `eligible` — number **(required)** — The denominator: counts.offered minus counts.unknown minus counts.shortAbandoned.
      - `serviceSlaSeconds` — array — Present only when the request sent serviceSlaSeconds: the overrides that applied, i.e. for services with at least one conversation in the window.
        - _array of_ `ServiceSlaSeconds`
          - `serviceId` — string **(required)**
          - `slaSeconds` — number **(required)** — This service's SLA threshold, seconds; the same rules as filter.slaSeconds. _(min=5; max=120)_
    - `avgWaitMs` — number — Average wait, ring included, over the conversations whose outcome could be determined. _(format=double)_
    - `maxWaitMs` — number — The longest wait over the same conversations as avgWaitMs.
    - `answeredAvgWaitMs` — number — Average wait over completed and transferred conversations. _(format=double)_
    - `answeredMaxWaitMs` — number — The longest wait over completed and transferred conversations.
    - `unansweredAvgWaitMs` — number — Average wait over abandoned and unanswered conversations together. _(format=double)_
    - `unansweredMaxWaitMs` — number — The longest wait over abandoned and unanswered conversations.
    - `abandonedAvgWaitMs` — number — Average wait over abandoned conversations only: how long callers held before giving up. _(format=double)_
    - `avgTalkAndHoldMs` — number — Average talk and hold time over completed and transferred conversations. _(format=double)_
    - `totalTalkAndHoldMs` — number — Total talk and hold time over completed and transferred conversations.
    - `avgHoldMs` — number — Average hold time over the completed and transferred conversations that were put on hold (hold time above 0). Absent when none was. totalHoldMs / holdKnownConversations gives the average over every conversation whose hold is known. _(format=double)_
    - `totalHoldMs` — number — Total hold time over completed and transferred conversations whose hold time is known. Absent when none is.
    - `holdKnownConversations` — number — Completed and transferred conversations whose hold time is known: the base of rates.held. PBXs before the hold time was collected send none.
    - `heldConversations` — number — Completed and transferred conversations put on hold at least once.
    - `totalHoldCount` — number — Times the customers were put on hold, over the completed and transferred conversations whose hold count is known.
    - `avgHoldCount` — number — Average number of holds per held conversation. Absent when none was held. _(format=double)_
    - `maxHoldMs` — number — The longest single hold over completed and transferred conversations. Absent when none was held.
    - `abandonedOnHold` — number — Completed and transferred conversations the customer hung up while on hold.
    - `avgTalkMs` — number — Average talk time without hold (talkAndHold minus hold) over completed and transferred conversations whose hold time is known. Absent when none is. _(format=double)_
    - `totalTalkMs` — number — Total talk time without hold over completed and transferred conversations whose hold time is known. Absent when none is.
    - `avgRingMs` — number — The service's ring time: from the first ring to any agent to the answer or the end, over the conversations of known outcome that rang an agent. _(format=double)_
    - `avgAnsweringAgentRingToAnswerMs` — number — From the first ring of the agent who answered to the answer, over completed and transferred conversations that carry one. _(format=double)_
    - `avgAnsweringAgentRingMs` — number — How long the answering agent's phone actually rang, over completed and transferred conversations that carry one. _(format=double)_
    - `abandonedAvgStartPosition` — number — Average queue position on entry, over abandoned conversations. _(format=double)_
    - `abandonedAvgFinalPosition` — number — Average queue position when the conversation ended, over abandoned conversations. _(format=double)_
    - `maxStartPosition` — number **(required)** — The highest place in line any caller had on joining, over every conversation; with several services, the busiest one's.
    - `maxStartPositionAnswered` — number **(required)** — The deepest place in line on joining, over completed and transferred conversations.
    - `maxStartPositionAbandonedOrUnanswered` — number **(required)** — The deepest place in line on joining, over abandoned and unanswered conversations.
    - `maxFinalPositionAbandoned` — number **(required)** — The deepest place in line when the caller hung up while waiting.
    - `maxFinalPositionUnanswered` — number **(required)** — The deepest place in line when the wait ended unanswered.
  - `total` — number — Set with a breakdown or a wait ladder (bucket figures answered, unanswered or waitBand): the conversations the buckets count together; a bucket's share is its count divided by total. With agent and user only conversations with a recorded answering agent are in a bucket, so total can be lower than the answered count.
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
              - `withinSeconds` — number — The band's upper bound, seconds. Absent on the open last band.
      - `figures` — union **(required)** — What a bucket counts. metrics: service without a base, and period. answered and unanswered: the breakdown of that base (agent, user, disconnectReason, talkAndHoldTime, and service with a base). waitBand: waitTime.
        - _oneOf_ — exactly one of:
          - **`metrics`**
            - `metrics` — ServiceConversationsMetrics **(required)** — The metrics of a set of conversations. Every figure is per service conversation: a call that went through several services counts in each with that service's own wait and ringing. Averages are absent when their base is empty.
              - `counts` — ServiceConversationsCounts **(required)** — Conversation counts by outcome. completed + transferred + abandoned + unanswered + unknown = offered. Conversations whose outcome could not be determined stay in the total as a count of their own and are left out of every average and SLA figure.
                - _(nesting depth limit — see `ServiceConversationsCounts` in the Schemas appendix)_
              - `rates` — ServiceConversationsRates **(required)** — The shares, as fractions from 0 to 1, computed from the counts of the same block. A rate is absent when its denominator is 0. Over several services or periods do not average them: add the counts and divide once.
                - _(nesting depth limit — see `ServiceConversationsRates` in the Schemas appendix)_
              - `sla` — ServiceConversationsSlaCounts **(required)** — The SLA counts. Over several services or periods, add the counts first and divide once; never average the rates.
                - _(nesting depth limit — see `ServiceConversationsSlaCounts` in the Schemas appendix)_
              - `avgWaitMs` — number — Average wait, ring included, over the conversations whose outcome could be determined. _(format=double)_
              - `maxWaitMs` — number — The longest wait over the same conversations as avgWaitMs.
              - `answeredAvgWaitMs` — number — Average wait over completed and transferred conversations. _(format=double)_
              - `answeredMaxWaitMs` — number — The longest wait over completed and transferred conversations.
              - `unansweredAvgWaitMs` — number — Average wait over abandoned and unanswered conversations together. _(format=double)_
              - `unansweredMaxWaitMs` — number — The longest wait over abandoned and unanswered conversations.
              - `abandonedAvgWaitMs` — number — Average wait over abandoned conversations only: how long callers held before giving up. _(format=double)_
              - `avgTalkAndHoldMs` — number — Average talk and hold time over completed and transferred conversations. _(format=double)_
              - `totalTalkAndHoldMs` — number — Total talk and hold time over completed and transferred conversations.
              - `avgHoldMs` — number — Average hold time over the completed and transferred conversations that were put on hold (hold time above 0). Absent when none was. totalHoldMs / holdKnownConversations gives the average over every conversation whose hold is known. _(format=double)_
              - `totalHoldMs` — number — Total hold time over completed and transferred conversations whose hold time is known. Absent when none is.
              - `holdKnownConversations` — number — Completed and transferred conversations whose hold time is known: the base of rates.held. PBXs before the hold time was collected send none.
              - `heldConversations` — number — Completed and transferred conversations put on hold at least once.
              - `totalHoldCount` — number — Times the customers were put on hold, over the completed and transferred conversations whose hold count is known.
              - `avgHoldCount` — number — Average number of holds per held conversation. Absent when none was held. _(format=double)_
              - `maxHoldMs` — number — The longest single hold over completed and transferred conversations. Absent when none was held.
              - `abandonedOnHold` — number — Completed and transferred conversations the customer hung up while on hold.
              - `avgTalkMs` — number — Average talk time without hold (talkAndHold minus hold) over completed and transferred conversations whose hold time is known. Absent when none is. _(format=double)_
              - `totalTalkMs` — number — Total talk time without hold over completed and transferred conversations whose hold time is known. Absent when none is.
              - `avgRingMs` — number — The service's ring time: from the first ring to any agent to the answer or the end, over the conversations of known outcome that rang an agent. _(format=double)_
              - `avgAnsweringAgentRingToAnswerMs` — number — From the first ring of the agent who answered to the answer, over completed and transferred conversations that carry one. _(format=double)_
              - `avgAnsweringAgentRingMs` — number — How long the answering agent's phone actually rang, over completed and transferred conversations that carry one. _(format=double)_
              - `abandonedAvgStartPosition` — number — Average queue position on entry, over abandoned conversations. _(format=double)_
              - `abandonedAvgFinalPosition` — number — Average queue position when the conversation ended, over abandoned conversations. _(format=double)_
              - `maxStartPosition` — number **(required)** — The highest place in line any caller had on joining, over every conversation; with several services, the busiest one's.
              - `maxStartPositionAnswered` — number **(required)** — The deepest place in line on joining, over completed and transferred conversations.
              - `maxStartPositionAbandonedOrUnanswered` — number **(required)** — The deepest place in line on joining, over abandoned and unanswered conversations.
              - `maxFinalPositionAbandoned` — number **(required)** — The deepest place in line when the caller hung up while waiting.
              - `maxFinalPositionUnanswered` — number **(required)** — The deepest place in line when the wait ended unanswered.
          - **`answered`**
            - `answered` — ServiceConversationsAnsweredFigures **(required)** — The breakdown figures of a bucket over answered conversations.
              - `conversations` — number **(required)** — Conversations in this bucket; summed over the buckets it is total.
              - `completed` — number **(required)** — The completed ones. completed + transferred = conversations.
              - `transferred` — number **(required)** — The transferred ones.
              - `avgWaitMs` — number — Average wait, ring included. Absent on an empty band. _(format=double)_
              - `maxWaitMs` — number — The longest wait. Absent on an empty band.
              - `totalWaitMs` — number — Sum of the waits; avgWaitMs times conversations.
              - `avgTalkAndHoldMs` — number — Average talk and hold time. Absent on an empty band. _(format=double)_
              - `totalTalkAndHoldMs` — number — Total talk and hold time.
              - `avgHoldMs` — number — Average hold time over the held conversations (hold time above 0). Absent when none was held. _(format=double)_
              - `totalHoldMs` — number — Total hold time over the conversations whose hold time is known. Absent when none is.
              - `holdKnownConversations` — number — Conversations whose hold time is known: the base of the held share. PBXs before the hold time was collected send none.
              - `heldConversations` — number — Conversations put on hold at least once.
              - `totalHoldCount` — number — Times the customers were put on hold, over the conversations whose hold count is known.
              - `avgHoldCount` — number — Average number of holds per held conversation. Absent when none was held. _(format=double)_
              - `maxHoldMs` — number — The longest single hold. Absent when none was held.
              - `abandonedOnHold` — number — Conversations the customer hung up while on hold.
              - `totalTalkMs` — number — Total talk time without hold (talkAndHold minus hold) over the conversations whose hold time is known. Absent when none is.
              - `avgTalkMs` — number — Average talk time without hold (talkAndHold minus hold) over the conversations whose hold time is known. Absent when none is. _(format=double)_
              - `totalAnsweringAgentRingToAnswerMs` — number — Sum of the ring-to-answer times of the answering agents, over the conversations that carry one.
              - `totalAnsweringAgentRingMs` — number — Sum of the times the answering agents' phones actually rang, over the conversations that carry one.
              - `avgFinalPosition` — number — With groupBy service: the average queue position at answer. _(format=double)_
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
      - `filter` — ServiceConversationsFilter **(required)** — What the figures and the list are computed over: the window, the scope and the SLA thresholds. An omitted or empty list means no restriction. Members marked SLOW PATH cannot be answered from the daily pre-computed rows, so a request carrying one is computed from the individual conversations of the whole window; the list stays an index page.
        - `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
        - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400.
          - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
          - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
          - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
        - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted; a PBX of another company gives empty figures. Required with a service or API-key token.
        - `serviceIds` — array — Services (call groups, queues) to include, by id. _(maxItems=1000)_
          - _array of_ `string`
        - `extensions` — array — Users to include, by extension, across every service: the conversations one of them answered, and the conversations nobody answered that rang one of them. Only all-digit extensions are accepted. SLOW PATH. _(maxItems=1000)_
          - _array of_ `string`
        - `outcomes` — array — Keep the conversations of the counts named, combined with OR; each value selects exactly the conversations of the ServiceConversationsCounts member of the same name (answered: completed + transferred). A selection that keeps every conversation is answered as no filter. lost, overflow and received are judged over the whole call, whatever services the request names. SLOW PATH, except a selection that keeps every conversation. _(maxItems=1000)_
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
- Errors: `400`, `403`

#### `POST` `/v2/history/services/conversations/get` 🆕

One service conversation, looked up by key: its row, and with includeEvents also the steps of its life (INIT, WAIT, RING, REJECT, CANCEL, ANSWER, END) in time order, whole, never paged, with the agents they name. A step that concerns several agents is one event naming them all. Cheap. 404 when the conversation does not exist for the company. A user token needs a premium licence.

- operationId: `GetServiceConversation`
- **Scopes**: `history:GetServiceConversation`, `history:read`
- **Parameters**
  - `company` (query) — string — The unique identifier of the tenant when a service token is used. _(minLen=3; maxLen=30)_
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
    - `holdMs` — number — The part of talkAndHoldMs the caller spent on hold. Absent when nobody answered or the PBX did not send it (older PBXs, conversations before the hold time was collected).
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
    - `outcome` — string **(required)** — completed | transferred | abandoned | unanswered | unknown. An open vocabulary: a client must tolerate a value not listed here.
    - `disconnectReason` — string — The reason the conversation left the service, as the PBX gave it on the END event, upper-cased: HANGUP, TRANSFER, FORWARD, PICKUP, TIMEOUT, EMPTY, EXITWITHKEY, JOINEMPTY, FULL, COMPATIBILITY, UNKNOWN. Absent when the END carried none.
    - `lost` — boolean — Set on abandoned and unanswered rows only: true when this was the last service conversation of its conversation (lost), false when a later one followed (overflow).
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
- Errors: `400`, `403`, `404`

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
- Errors: `400`

### Schemas appendix — History API

<details><summary>189 component schemas</summary>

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

**`CallRecordOwner`**

- string _(enum: `callee`, `caller`, `system`)_

**`CallRecordPause`**

- `start` — number
- `end` — number
- `reason` — string _(enum: `pause`, `hold`)_

**`CallRecordPauseReason`**

- string _(enum: `pause`, `hold`)_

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

**`Channel`**

- `subject` — string
- `description` — string
- `picture` — string — Picture URL
- `pictureColor` — string — Picture dominant color represented by a hex value.
- `access` — string _(enum: `private`, `public`)_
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
- `messagingChannel` — string — A customer messaging channel that reaches x-bees through classound and is not SMS or WhatsApp. One discriminator instead of a boolean per channel, so a new channel adds a member here and not a set of channel fields. An RCS conversation is not a telephony channel, and its customer id is the person's phone number. _(enum: `messenger`, `instagram`, `rcs`)_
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

- string _(enum: `private`, `public`)_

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

- `id` — string — A unique chat channel identifier, distinguish each chat channel across different types.
- `chatId` — string — A unique identifier that distinguishes each chat session within a channel.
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

- `id` — string — A unique chat channel identifier, distinguish each chat channel across different types.
- `chatId` — string — A unique identifier that distinguishes each chat session within a channel.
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
  - `access` — string _(enum: `private`, `public`)_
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
  - `messagingChannel` — string — A customer messaging channel that reaches x-bees through classound and is not SMS or WhatsApp. One discriminator instead of a boolean per channel, so a new channel adds a member here and not a set of channel fields. An RCS conversation is not a telephony channel, and its customer id is the person's phone number. _(enum: `messenger`, `instagram`, `rcs`)_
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

- `id` — string — A unique chat channel identifier, distinguish each chat channel across different types.
- `chatId` — string — A unique identifier that distinguishes each chat session within a channel.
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
    - `messagingChannel` — string — A customer messaging channel that reaches x-bees through classound and is not SMS or WhatsApp. One discriminator instead of a boolean per channel, so a new channel adds a member here and not a set of channel fields. An RCS conversation is not a telephony channel, and its customer id is the person's phone number. _(enum: `messenger`, `instagram`, `rcs`)_
    - `messagingStatus` — string — The delivery state of a message an x-bees user sent over a customer messaging channel (see MessagingChannel), the same four states as WhatsApp. TRYING, SENT and ERROR are written by kite around the send; DELIVERED and a late ERROR arrive through the channel's status stream event (MESSENGER.STATUS, RCS.STATUS). A READ report is recorded as DELIVERED, as the WhatsApp producer does one hop earlier. _(enum: `trying`, `sent`, `error`, `delivered`)_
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
  - `license` — string _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`)_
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
- `license` — string _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`)_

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
      - `license` — string _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`)_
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
  - `id` — string — A unique chat channel identifier, distinguish each chat channel across different types.
  - `chatId` — string — A unique identifier that distinguishes each chat session within a channel.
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
  - `id` — string — A unique chat channel identifier, distinguish each chat channel across different types.
  - `chatId` — string — A unique identifier that distinguishes each chat session within a channel.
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
    - `access` — string _(enum: `private`, `public`)_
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
    - `messagingChannel` — string — A customer messaging channel that reaches x-bees through classound and is not SMS or WhatsApp. One discriminator instead of a boolean per channel, so a new channel adds a member here and not a set of channel fields. An RCS conversation is not a telephony channel, and its customer id is the person's phone number. _(enum: `messenger`, `instagram`, `rcs`)_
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
  - `id` — string — A unique chat channel identifier, distinguish each chat channel across different types.
  - `chatId` — string — A unique identifier that distinguishes each chat session within a channel.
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
      - `messagingChannel` — string — A customer messaging channel that reaches x-bees through classound and is not SMS or WhatsApp. One discriminator instead of a boolean per channel, so a new channel adds a member here and not a set of channel fields. An RCS conversation is not a telephony channel, and its customer id is the person's phone number. _(enum: `messenger`, `instagram`, `rcs`)_
      - `messagingStatus` — string — The delivery state of a message an x-bees user sent over a customer messaging channel (see MessagingChannel), the same four states as WhatsApp. TRYING, SENT and ERROR are written by kite around the send; DELIVERED and a late ERROR arrive through the channel's status stream event (MESSENGER.STATUS, RCS.STATUS). A READ report is recorded as DELIVERED, as the WhatsApp producer does one hop earlier. _(enum: `trying`, `sent`, `error`, `delivered`)_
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
    - `messagingChannel` — string — A customer messaging channel that reaches x-bees through classound and is not SMS or WhatsApp. One discriminator instead of a boolean per channel, so a new channel adds a member here and not a set of channel fields. An RCS conversation is not a telephony channel, and its customer id is the person's phone number. _(enum: `messenger`, `instagram`, `rcs`)_
    - `messagingStatus` — string — The delivery state of a message an x-bees user sent over a customer messaging channel (see MessagingChannel), the same four states as WhatsApp. TRYING, SENT and ERROR are written by kite around the send; DELIVERED and a late ERROR arrive through the channel's status stream event (MESSENGER.STATUS, RCS.STATUS). A READ report is recorded as DELIVERED, as the WhatsApp producer does one hop earlier. _(enum: `trying`, `sent`, `error`, `delivered`)_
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
  - `holdMs` — number — The part of talkAndHoldMs the caller spent on hold. Absent when nobody answered or the PBX did not send it (older PBXs, conversations before the hold time was collected).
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
  - `outcome` — string **(required)** — completed | transferred | abandoned | unanswered | unknown. An open vocabulary: a client must tolerate a value not listed here.
  - `disconnectReason` — string — The reason the conversation left the service, as the PBX gave it on the END event, upper-cased: HANGUP, TRANSFER, FORWARD, PICKUP, TIMEOUT, EMPTY, EXITWITHKEY, JOINEMPTY, FULL, COMPATIBILITY, UNKNOWN. Absent when the END carried none.
  - `lost` — boolean — Set on abandoned and unanswered rows only: true when this was the last service conversation of its conversation (lost), false when a later one followed (overflow).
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

**`ListServiceConversationsAggregationsRequestContent`**

- `filter` — ServiceConversationsFilter **(required)** — What the figures and the list are computed over: the window, the scope and the SLA thresholds. An omitted or empty list means no restriction. Members marked SLOW PATH cannot be answered from the daily pre-computed rows, so a request carrying one is computed from the individual conversations of the whole window; the list stays an index page.
  - `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
  - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400.
    - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
  - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted; a PBX of another company gives empty figures. Required with a service or API-key token.
  - `serviceIds` — array — Services (call groups, queues) to include, by id. _(maxItems=1000)_
    - _array of_ `string`
  - `extensions` — array — Users to include, by extension, across every service: the conversations one of them answered, and the conversations nobody answered that rang one of them. Only all-digit extensions are accepted. SLOW PATH. _(maxItems=1000)_
    - _array of_ `string`
  - `outcomes` — array — Keep the conversations of the counts named, combined with OR; each value selects exactly the conversations of the ServiceConversationsCounts member of the same name (answered: completed + transferred). A selection that keeps every conversation is answered as no filter. lost, overflow and received are judged over the whole call, whatever services the request names. SLOW PATH, except a selection that keeps every conversation. _(maxItems=1000)_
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
      - `user` — ServiceConversationsGroupByNoSettings **(required)** — A grouping without settings.
    - **`disconnectReason`**
      - `disconnectReason` — ServiceConversationsGroupByDisconnectReason **(required)**
        - `base` — string **(required)** — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
    - **`talkAndHoldTime`**
      - `talkAndHoldTime` — ServiceConversationsGroupByTalkAndHoldTime **(required)** — The ladder of talk and hold time: bandSteps bands of bandSeconds seconds, the last one open-ended; 20 x 7 by default.
        - `bandSeconds` — number _(default=20; min=1; max=3600)_
        - `bandSteps` — number _(default=7; min=1; max=60)_
    - **`waitTime`**
      - `waitTime` — ServiceConversationsGroupByWaitTime **(required)** — The wait ladder: bandSteps bands of bandSeconds seconds, the last one open-ended; 20 x 7 by default. bandSeconds must be a multiple of 5 and the closed bands must end at or under 120 s, else 400.
        - `base` — string **(required)** — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
        - `bandSeconds` — number _(default=20; min=5; max=120)_
        - `bandSteps` — number _(default=7; min=1; max=60)_

**`ListServiceConversationsAggregationsResponseContent`**

_Fields every response over a window carries besides its figures. Figures lag the live system by up to about a minute._

- `timeZone` — string **(required)** — The IANA timezone the dates and buckets of this response are in: the PBX's own zone unless the request named one of the zones that PBX has stamped.
- `pbx` — string **(required)** — The PBX serial this response covers: from filter.pbx or from the caller's token.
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
      - `user` — ServiceConversationsGroupByNoSettings **(required)** — A grouping without settings.
    - **`disconnectReason`**
      - `disconnectReason` — ServiceConversationsGroupByDisconnectReason **(required)**
        - `base` — string **(required)** — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
    - **`talkAndHoldTime`**
      - `talkAndHoldTime` — ServiceConversationsGroupByTalkAndHoldTime **(required)** — The ladder of talk and hold time: bandSteps bands of bandSeconds seconds, the last one open-ended; 20 x 7 by default.
        - `bandSeconds` — number _(default=20; min=1; max=3600)_
        - `bandSteps` — number _(default=7; min=1; max=60)_
    - **`waitTime`**
      - `waitTime` — ServiceConversationsGroupByWaitTime **(required)** — The wait ladder: bandSteps bands of bandSeconds seconds, the last one open-ended; 20 x 7 by default. bandSeconds must be a multiple of 5 and the closed bands must end at or under 120 s, else 400.
        - `base` — string **(required)** — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
        - `bandSeconds` — number _(default=20; min=5; max=120)_
        - `bandSteps` — number _(default=7; min=1; max=60)_
- `metrics` — ServiceConversationsMetrics — The metrics of a set of conversations. Every figure is per service conversation: a call that went through several services counts in each with that service's own wait and ringing. Averages are absent when their base is empty.
  - `counts` — ServiceConversationsCounts **(required)** — Conversation counts by outcome. completed + transferred + abandoned + unanswered + unknown = offered. Conversations whose outcome could not be determined stay in the total as a count of their own and are left out of every average and SLA figure.
    - `offered` — number **(required)** — Every conversation, all outcomes, unknown included.
    - `received` — number **(required)** — The conversations that ended in this service: offered - overflow = completed + transferred + lost + unknown.
    - `completed` — number **(required)** — Answered by an agent and kept: the disconnect reason is neither TRANSFER nor FORWARD.
    - `transferred` — number **(required)** — Answered by an agent and then handed on (disconnect reason TRANSFER or FORWARD).
    - `abandoned` — number **(required)** — Nobody answered and the disconnect reason is a hang-up: the caller hung up, or a rule took the call out of the queue.
    - `shortAbandoned` — number **(required)** — Of abandoned, the conversations whose wait, ring included, was at most 5 seconds.
    - `unanswered` — number **(required)** — Nobody answered and the wait ended for any other reason: a timeout, an empty queue, the caller leaving by a keypad option, a reason the classification does not name, or a hand-off before anyone answered.
    - `unknown` — number **(required)** — Conversations whose outcome could not be determined from their events.
    - `lost` — number **(required)** — Of abandoned and unanswered, those that were the last service conversation of their call: no later service took the caller.
    - `lostAbandoned` — number **(required)** — Of lost, those that were abandoned.
    - `lostUnanswered` — number **(required)** — Of lost, those that ended unanswered. lostAbandoned + lostUnanswered = lost.
    - `overflow` — number **(required)** — abandoned + unanswered - lost: a later service conversation of the call followed.
  - `rates` — ServiceConversationsRates **(required)** — The shares, as fractions from 0 to 1, computed from the counts of the same block. A rate is absent when its denominator is 0. Over several services or periods do not average them: add the counts and divide once.
    - `answered` — number — (completed + transferred) / received. _(format=double)_
    - `transferred` — number — transferred / received. _(format=double)_
    - `lost` — number — lost / received. _(format=double)_
    - `abandoned` — number — abandoned / offered. _(format=double)_
    - `unanswered` — number — unanswered / offered. _(format=double)_
    - `answeredWithin` — number — sla.answeredWithin / sla.eligible: the service level. _(format=double)_
    - `abandonedWithin` — number — sla.abandonedWithin / sla.eligible. _(format=double)_
    - `held` — number — heldConversations / holdKnownConversations: the share of the answered conversations put on hold. Absent when no hold is known. _(format=double)_
  - `sla` — ServiceConversationsSlaCounts **(required)** — The SLA counts. Over several services or periods, add the counts first and divide once; never average the rates.
    - `thresholdSeconds` — number **(required)** — The default threshold that applied; in a service bucket, that service's own threshold.
    - `answeredWithin` — number **(required)** — Completed or transferred conversations whose wait, ring included, is at most the threshold of their service.
    - `abandonedWithin` — number **(required)** — Abandoned conversations whose wait is at most the threshold of their service, without the short abandons.
    - `eligible` — number **(required)** — The denominator: counts.offered minus counts.unknown minus counts.shortAbandoned.
    - `serviceSlaSeconds` — array — Present only when the request sent serviceSlaSeconds: the overrides that applied, i.e. for services with at least one conversation in the window.
      - _array of_ `ServiceSlaSeconds`
        - _(nesting depth limit — see `ServiceSlaSeconds` in the Schemas appendix)_
  - `avgWaitMs` — number — Average wait, ring included, over the conversations whose outcome could be determined. _(format=double)_
  - `maxWaitMs` — number — The longest wait over the same conversations as avgWaitMs.
  - `answeredAvgWaitMs` — number — Average wait over completed and transferred conversations. _(format=double)_
  - `answeredMaxWaitMs` — number — The longest wait over completed and transferred conversations.
  - `unansweredAvgWaitMs` — number — Average wait over abandoned and unanswered conversations together. _(format=double)_
  - `unansweredMaxWaitMs` — number — The longest wait over abandoned and unanswered conversations.
  - `abandonedAvgWaitMs` — number — Average wait over abandoned conversations only: how long callers held before giving up. _(format=double)_
  - `avgTalkAndHoldMs` — number — Average talk and hold time over completed and transferred conversations. _(format=double)_
  - `totalTalkAndHoldMs` — number — Total talk and hold time over completed and transferred conversations.
  - `avgHoldMs` — number — Average hold time over the completed and transferred conversations that were put on hold (hold time above 0). Absent when none was. totalHoldMs / holdKnownConversations gives the average over every conversation whose hold is known. _(format=double)_
  - `totalHoldMs` — number — Total hold time over completed and transferred conversations whose hold time is known. Absent when none is.
  - `holdKnownConversations` — number — Completed and transferred conversations whose hold time is known: the base of rates.held. PBXs before the hold time was collected send none.
  - `heldConversations` — number — Completed and transferred conversations put on hold at least once.
  - `totalHoldCount` — number — Times the customers were put on hold, over the completed and transferred conversations whose hold count is known.
  - `avgHoldCount` — number — Average number of holds per held conversation. Absent when none was held. _(format=double)_
  - `maxHoldMs` — number — The longest single hold over completed and transferred conversations. Absent when none was held.
  - `abandonedOnHold` — number — Completed and transferred conversations the customer hung up while on hold.
  - `avgTalkMs` — number — Average talk time without hold (talkAndHold minus hold) over completed and transferred conversations whose hold time is known. Absent when none is. _(format=double)_
  - `totalTalkMs` — number — Total talk time without hold over completed and transferred conversations whose hold time is known. Absent when none is.
  - `avgRingMs` — number — The service's ring time: from the first ring to any agent to the answer or the end, over the conversations of known outcome that rang an agent. _(format=double)_
  - `avgAnsweringAgentRingToAnswerMs` — number — From the first ring of the agent who answered to the answer, over completed and transferred conversations that carry one. _(format=double)_
  - `avgAnsweringAgentRingMs` — number — How long the answering agent's phone actually rang, over completed and transferred conversations that carry one. _(format=double)_
  - `abandonedAvgStartPosition` — number — Average queue position on entry, over abandoned conversations. _(format=double)_
  - `abandonedAvgFinalPosition` — number — Average queue position when the conversation ended, over abandoned conversations. _(format=double)_
  - `maxStartPosition` — number **(required)** — The highest place in line any caller had on joining, over every conversation; with several services, the busiest one's.
  - `maxStartPositionAnswered` — number **(required)** — The deepest place in line on joining, over completed and transferred conversations.
  - `maxStartPositionAbandonedOrUnanswered` — number **(required)** — The deepest place in line on joining, over abandoned and unanswered conversations.
  - `maxFinalPositionAbandoned` — number **(required)** — The deepest place in line when the caller hung up while waiting.
  - `maxFinalPositionUnanswered` — number **(required)** — The deepest place in line when the wait ended unanswered.
- `total` — number — Set with a breakdown or a wait ladder (bucket figures answered, unanswered or waitBand): the conversations the buckets count together; a bucket's share is its count divided by total. With agent and user only conversations with a recorded answering agent are in a bucket, so total can be lower than the answered count.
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
    - `filter` — ServiceConversationsFilter **(required)** — What the figures and the list are computed over: the window, the scope and the SLA thresholds. An omitted or empty list means no restriction. Members marked SLOW PATH cannot be answered from the daily pre-computed rows, so a request carrying one is computed from the individual conversations of the whole window; the list stays an index page.
      - `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
      - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400.
        - _(nesting depth limit — see `ServiceConversationsDate` in the Schemas appendix)_
      - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted; a PBX of another company gives empty figures. Required with a service or API-key token.
      - `serviceIds` — array — Services (call groups, queues) to include, by id. _(maxItems=1000)_
        - _array of_ `string`
      - `extensions` — array — Users to include, by extension, across every service: the conversations one of them answered, and the conversations nobody answered that rang one of them. Only all-digit extensions are accepted. SLOW PATH. _(maxItems=1000)_
        - _array of_ `string`
      - `outcomes` — array — Keep the conversations of the counts named, combined with OR; each value selects exactly the conversations of the ServiceConversationsCounts member of the same name (answered: completed + transferred). A selection that keeps every conversation is answered as no filter. lost, overflow and received are judged over the whole call, whatever services the request names. SLOW PATH, except a selection that keeps every conversation. _(maxItems=1000)_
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
  - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400.
    - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
  - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted; a PBX of another company gives empty figures. Required with a service or API-key token.
  - `serviceIds` — array — Services (call groups, queues) to include, by id. _(maxItems=1000)_
    - _array of_ `string`
  - `extensions` — array — Users to include, by extension, across every service: the conversations one of them answered, and the conversations nobody answered that rang one of them. Only all-digit extensions are accepted. SLOW PATH. _(maxItems=1000)_
    - _array of_ `string`
  - `outcomes` — array — Keep the conversations of the counts named, combined with OR; each value selects exactly the conversations of the ServiceConversationsCounts member of the same name (answered: completed + transferred). A selection that keeps every conversation is answered as no filter. lost, overflow and received are judged over the whole call, whatever services the request names. SLOW PATH, except a selection that keeps every conversation. _(maxItems=1000)_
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
    - `holdMs` — number — The part of talkAndHoldMs the caller spent on hold. Absent when nobody answered or the PBX did not send it (older PBXs, conversations before the hold time was collected).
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
    - `outcome` — string **(required)** — completed | transferred | abandoned | unanswered | unknown. An open vocabulary: a client must tolerate a value not listed here.
    - `disconnectReason` — string — The reason the conversation left the service, as the PBX gave it on the END event, upper-cased: HANGUP, TRANSFER, FORWARD, PICKUP, TIMEOUT, EMPTY, EXITWITHKEY, JOINEMPTY, FULL, COMPATIBILITY, UNKNOWN. Absent when the END carried none.
    - `lost` — boolean — Set on abandoned and unanswered rows only: true when this was the last service conversation of its conversation (lost), false when a later one followed (overflow).
    - `totalQueueWaitMs` — number **(required)** — The total queue wait: waitMs summed over every service conversation of the same conversation, services outside the filter included.
    - `serviceConversationsCount` — number **(required)** — How many service conversations the same conversation has, services outside the filter included.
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
- `messagingChannel` — string — A customer messaging channel that reaches x-bees through classound and is not SMS or WhatsApp. One discriminator instead of a boolean per channel, so a new channel adds a member here and not a set of channel fields. An RCS conversation is not a telephony channel, and its customer id is the person's phone number. _(enum: `messenger`, `instagram`, `rcs`)_
- `messagingStatus` — string — The delivery state of a message an x-bees user sent over a customer messaging channel (see MessagingChannel), the same four states as WhatsApp. TRYING, SENT and ERROR are written by kite around the send; DELIVERED and a late ERROR arrive through the channel's status stream event (MESSENGER.STATUS, RCS.STATUS). A READ report is recorded as DELIVERED, as the WhatsApp producer does one hop earlier. _(enum: `trying`, `sent`, `error`, `delivered`)_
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

_The delivery state of a message an x-bees user sent over a customer messaging channel (see MessagingChannel), the same four states as WhatsApp. TRYING, SENT and ERROR are written by kite around the send; DELIVERED and a late ERROR arrive through the channel's status stream event (MESSENGER.STATUS, RCS.STATUS). A READ report is recorded as DELIVERED, as the WhatsApp producer does one hop earlier._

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

_A customer messaging channel that reaches x-bees through classound and is not SMS or WhatsApp. One discriminator instead of a boolean per channel, so a new channel adds a member here and not a set of channel fields. An RCS conversation is not a telephony channel, and its customer id is the person's phone number._

- string _(enum: `messenger`, `instagram`, `rcs`)_

**`PbxLicenseType`**

- string _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`)_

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

- string _(enum: `call`, `call_transcription`, `call_annotations`, `conference`, `conference_transcription`, `conference_annotations`, `chat`, `chat_transcription`, `chat_annotations`)_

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
- `holdMs` — number — The part of talkAndHoldMs the caller spent on hold. Absent when nobody answered or the PBX did not send it (older PBXs, conversations before the hold time was collected).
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
- `outcome` — string **(required)** — completed | transferred | abandoned | unanswered | unknown. An open vocabulary: a client must tolerate a value not listed here.
- `disconnectReason` — string — The reason the conversation left the service, as the PBX gave it on the END event, upper-cased: HANGUP, TRANSFER, FORWARD, PICKUP, TIMEOUT, EMPTY, EXITWITHKEY, JOINEMPTY, FULL, COMPATIBILITY, UNKNOWN. Absent when the END carried none.
- `lost` — boolean — Set on abandoned and unanswered rows only: true when this was the last service conversation of its conversation (lost), false when a later one followed (overflow).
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

_The breakdown figures of a bucket over answered conversations._

- `conversations` — number **(required)** — Conversations in this bucket; summed over the buckets it is total.
- `completed` — number **(required)** — The completed ones. completed + transferred = conversations.
- `transferred` — number **(required)** — The transferred ones.
- `avgWaitMs` — number — Average wait, ring included. Absent on an empty band. _(format=double)_
- `maxWaitMs` — number — The longest wait. Absent on an empty band.
- `totalWaitMs` — number — Sum of the waits; avgWaitMs times conversations.
- `avgTalkAndHoldMs` — number — Average talk and hold time. Absent on an empty band. _(format=double)_
- `totalTalkAndHoldMs` — number — Total talk and hold time.
- `avgHoldMs` — number — Average hold time over the held conversations (hold time above 0). Absent when none was held. _(format=double)_
- `totalHoldMs` — number — Total hold time over the conversations whose hold time is known. Absent when none is.
- `holdKnownConversations` — number — Conversations whose hold time is known: the base of the held share. PBXs before the hold time was collected send none.
- `heldConversations` — number — Conversations put on hold at least once.
- `totalHoldCount` — number — Times the customers were put on hold, over the conversations whose hold count is known.
- `avgHoldCount` — number — Average number of holds per held conversation. Absent when none was held. _(format=double)_
- `maxHoldMs` — number — The longest single hold. Absent when none was held.
- `abandonedOnHold` — number — Conversations the customer hung up while on hold.
- `totalTalkMs` — number — Total talk time without hold (talkAndHold minus hold) over the conversations whose hold time is known. Absent when none is.
- `avgTalkMs` — number — Average talk time without hold (talkAndHold minus hold) over the conversations whose hold time is known. Absent when none is. _(format=double)_
- `totalAnsweringAgentRingToAnswerMs` — number — Sum of the ring-to-answer times of the answering agents, over the conversations that carry one.
- `totalAnsweringAgentRingMs` — number — Sum of the times the answering agents' phones actually rang, over the conversations that carry one.
- `avgFinalPosition` — number — With groupBy service: the average queue position at answer. _(format=double)_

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
        - `withinSeconds` — number — The band's upper bound, seconds. Absent on the open last band.
- `figures` — union **(required)** — What a bucket counts. metrics: service without a base, and period. answered and unanswered: the breakdown of that base (agent, user, disconnectReason, talkAndHoldTime, and service with a base). waitBand: waitTime.
  - _oneOf_ — exactly one of:
    - **`metrics`**
      - `metrics` — ServiceConversationsMetrics **(required)** — The metrics of a set of conversations. Every figure is per service conversation: a call that went through several services counts in each with that service's own wait and ringing. Averages are absent when their base is empty.
        - `counts` — ServiceConversationsCounts **(required)** — Conversation counts by outcome. completed + transferred + abandoned + unanswered + unknown = offered. Conversations whose outcome could not be determined stay in the total as a count of their own and are left out of every average and SLA figure.
          - _(nesting depth limit — see `ServiceConversationsCounts` in the Schemas appendix)_
        - `rates` — ServiceConversationsRates **(required)** — The shares, as fractions from 0 to 1, computed from the counts of the same block. A rate is absent when its denominator is 0. Over several services or periods do not average them: add the counts and divide once.
          - _(nesting depth limit — see `ServiceConversationsRates` in the Schemas appendix)_
        - `sla` — ServiceConversationsSlaCounts **(required)** — The SLA counts. Over several services or periods, add the counts first and divide once; never average the rates.
          - _(nesting depth limit — see `ServiceConversationsSlaCounts` in the Schemas appendix)_
        - `avgWaitMs` — number — Average wait, ring included, over the conversations whose outcome could be determined. _(format=double)_
        - `maxWaitMs` — number — The longest wait over the same conversations as avgWaitMs.
        - `answeredAvgWaitMs` — number — Average wait over completed and transferred conversations. _(format=double)_
        - `answeredMaxWaitMs` — number — The longest wait over completed and transferred conversations.
        - `unansweredAvgWaitMs` — number — Average wait over abandoned and unanswered conversations together. _(format=double)_
        - `unansweredMaxWaitMs` — number — The longest wait over abandoned and unanswered conversations.
        - `abandonedAvgWaitMs` — number — Average wait over abandoned conversations only: how long callers held before giving up. _(format=double)_
        - `avgTalkAndHoldMs` — number — Average talk and hold time over completed and transferred conversations. _(format=double)_
        - `totalTalkAndHoldMs` — number — Total talk and hold time over completed and transferred conversations.
        - `avgHoldMs` — number — Average hold time over the completed and transferred conversations that were put on hold (hold time above 0). Absent when none was. totalHoldMs / holdKnownConversations gives the average over every conversation whose hold is known. _(format=double)_
        - `totalHoldMs` — number — Total hold time over completed and transferred conversations whose hold time is known. Absent when none is.
        - `holdKnownConversations` — number — Completed and transferred conversations whose hold time is known: the base of rates.held. PBXs before the hold time was collected send none.
        - `heldConversations` — number — Completed and transferred conversations put on hold at least once.
        - `totalHoldCount` — number — Times the customers were put on hold, over the completed and transferred conversations whose hold count is known.
        - `avgHoldCount` — number — Average number of holds per held conversation. Absent when none was held. _(format=double)_
        - `maxHoldMs` — number — The longest single hold over completed and transferred conversations. Absent when none was held.
        - `abandonedOnHold` — number — Completed and transferred conversations the customer hung up while on hold.
        - `avgTalkMs` — number — Average talk time without hold (talkAndHold minus hold) over completed and transferred conversations whose hold time is known. Absent when none is. _(format=double)_
        - `totalTalkMs` — number — Total talk time without hold over completed and transferred conversations whose hold time is known. Absent when none is.
        - `avgRingMs` — number — The service's ring time: from the first ring to any agent to the answer or the end, over the conversations of known outcome that rang an agent. _(format=double)_
        - `avgAnsweringAgentRingToAnswerMs` — number — From the first ring of the agent who answered to the answer, over completed and transferred conversations that carry one. _(format=double)_
        - `avgAnsweringAgentRingMs` — number — How long the answering agent's phone actually rang, over completed and transferred conversations that carry one. _(format=double)_
        - `abandonedAvgStartPosition` — number — Average queue position on entry, over abandoned conversations. _(format=double)_
        - `abandonedAvgFinalPosition` — number — Average queue position when the conversation ended, over abandoned conversations. _(format=double)_
        - `maxStartPosition` — number **(required)** — The highest place in line any caller had on joining, over every conversation; with several services, the busiest one's.
        - `maxStartPositionAnswered` — number **(required)** — The deepest place in line on joining, over completed and transferred conversations.
        - `maxStartPositionAbandonedOrUnanswered` — number **(required)** — The deepest place in line on joining, over abandoned and unanswered conversations.
        - `maxFinalPositionAbandoned` — number **(required)** — The deepest place in line when the caller hung up while waiting.
        - `maxFinalPositionUnanswered` — number **(required)** — The deepest place in line when the wait ended unanswered.
    - **`answered`**
      - `answered` — ServiceConversationsAnsweredFigures **(required)** — The breakdown figures of a bucket over answered conversations.
        - `conversations` — number **(required)** — Conversations in this bucket; summed over the buckets it is total.
        - `completed` — number **(required)** — The completed ones. completed + transferred = conversations.
        - `transferred` — number **(required)** — The transferred ones.
        - `avgWaitMs` — number — Average wait, ring included. Absent on an empty band. _(format=double)_
        - `maxWaitMs` — number — The longest wait. Absent on an empty band.
        - `totalWaitMs` — number — Sum of the waits; avgWaitMs times conversations.
        - `avgTalkAndHoldMs` — number — Average talk and hold time. Absent on an empty band. _(format=double)_
        - `totalTalkAndHoldMs` — number — Total talk and hold time.
        - `avgHoldMs` — number — Average hold time over the held conversations (hold time above 0). Absent when none was held. _(format=double)_
        - `totalHoldMs` — number — Total hold time over the conversations whose hold time is known. Absent when none is.
        - `holdKnownConversations` — number — Conversations whose hold time is known: the base of the held share. PBXs before the hold time was collected send none.
        - `heldConversations` — number — Conversations put on hold at least once.
        - `totalHoldCount` — number — Times the customers were put on hold, over the conversations whose hold count is known.
        - `avgHoldCount` — number — Average number of holds per held conversation. Absent when none was held. _(format=double)_
        - `maxHoldMs` — number — The longest single hold. Absent when none was held.
        - `abandonedOnHold` — number — Conversations the customer hung up while on hold.
        - `totalTalkMs` — number — Total talk time without hold (talkAndHold minus hold) over the conversations whose hold time is known. Absent when none is.
        - `avgTalkMs` — number — Average talk time without hold (talkAndHold minus hold) over the conversations whose hold time is known. Absent when none is. _(format=double)_
        - `totalAnsweringAgentRingToAnswerMs` — number — Sum of the ring-to-answer times of the answering agents, over the conversations that carry one.
        - `totalAnsweringAgentRingMs` — number — Sum of the times the answering agents' phones actually rang, over the conversations that carry one.
        - `avgFinalPosition` — number — With groupBy service: the average queue position at answer. _(format=double)_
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
- `filter` — ServiceConversationsFilter **(required)** — What the figures and the list are computed over: the window, the scope and the SLA thresholds. An omitted or empty list means no restriction. Members marked SLOW PATH cannot be answered from the daily pre-computed rows, so a request carrying one is computed from the individual conversations of the whole window; the list stays an index page.
  - `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
  - `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400.
    - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
    - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
  - `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted; a PBX of another company gives empty figures. Required with a service or API-key token.
  - `serviceIds` — array — Services (call groups, queues) to include, by id. _(maxItems=1000)_
    - _array of_ `string`
  - `extensions` — array — Users to include, by extension, across every service: the conversations one of them answered, and the conversations nobody answered that rang one of them. Only all-digit extensions are accepted. SLOW PATH. _(maxItems=1000)_
    - _array of_ `string`
  - `outcomes` — array — Keep the conversations of the counts named, combined with OR; each value selects exactly the conversations of the ServiceConversationsCounts member of the same name (answered: completed + transferred). A selection that keeps every conversation is answered as no filter. lost, overflow and received are judged over the whole call, whatever services the request names. SLOW PATH, except a selection that keeps every conversation. _(maxItems=1000)_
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
    - `metrics` — ServiceConversationsMetrics **(required)** — The metrics of a set of conversations. Every figure is per service conversation: a call that went through several services counts in each with that service's own wait and ringing. Averages are absent when their base is empty.
      - `counts` — ServiceConversationsCounts **(required)** — Conversation counts by outcome. completed + transferred + abandoned + unanswered + unknown = offered. Conversations whose outcome could not be determined stay in the total as a count of their own and are left out of every average and SLA figure.
        - `offered` — number **(required)** — Every conversation, all outcomes, unknown included.
        - `received` — number **(required)** — The conversations that ended in this service: offered - overflow = completed + transferred + lost + unknown.
        - `completed` — number **(required)** — Answered by an agent and kept: the disconnect reason is neither TRANSFER nor FORWARD.
        - `transferred` — number **(required)** — Answered by an agent and then handed on (disconnect reason TRANSFER or FORWARD).
        - `abandoned` — number **(required)** — Nobody answered and the disconnect reason is a hang-up: the caller hung up, or a rule took the call out of the queue.
        - `shortAbandoned` — number **(required)** — Of abandoned, the conversations whose wait, ring included, was at most 5 seconds.
        - `unanswered` — number **(required)** — Nobody answered and the wait ended for any other reason: a timeout, an empty queue, the caller leaving by a keypad option, a reason the classification does not name, or a hand-off before anyone answered.
        - `unknown` — number **(required)** — Conversations whose outcome could not be determined from their events.
        - `lost` — number **(required)** — Of abandoned and unanswered, those that were the last service conversation of their call: no later service took the caller.
        - `lostAbandoned` — number **(required)** — Of lost, those that were abandoned.
        - `lostUnanswered` — number **(required)** — Of lost, those that ended unanswered. lostAbandoned + lostUnanswered = lost.
        - `overflow` — number **(required)** — abandoned + unanswered - lost: a later service conversation of the call followed.
      - `rates` — ServiceConversationsRates **(required)** — The shares, as fractions from 0 to 1, computed from the counts of the same block. A rate is absent when its denominator is 0. Over several services or periods do not average them: add the counts and divide once.
        - `answered` — number — (completed + transferred) / received. _(format=double)_
        - `transferred` — number — transferred / received. _(format=double)_
        - `lost` — number — lost / received. _(format=double)_
        - `abandoned` — number — abandoned / offered. _(format=double)_
        - `unanswered` — number — unanswered / offered. _(format=double)_
        - `answeredWithin` — number — sla.answeredWithin / sla.eligible: the service level. _(format=double)_
        - `abandonedWithin` — number — sla.abandonedWithin / sla.eligible. _(format=double)_
        - `held` — number — heldConversations / holdKnownConversations: the share of the answered conversations put on hold. Absent when no hold is known. _(format=double)_
      - `sla` — ServiceConversationsSlaCounts **(required)** — The SLA counts. Over several services or periods, add the counts first and divide once; never average the rates.
        - `thresholdSeconds` — number **(required)** — The default threshold that applied; in a service bucket, that service's own threshold.
        - `answeredWithin` — number **(required)** — Completed or transferred conversations whose wait, ring included, is at most the threshold of their service.
        - `abandonedWithin` — number **(required)** — Abandoned conversations whose wait is at most the threshold of their service, without the short abandons.
        - `eligible` — number **(required)** — The denominator: counts.offered minus counts.unknown minus counts.shortAbandoned.
        - `serviceSlaSeconds` — array — Present only when the request sent serviceSlaSeconds: the overrides that applied, i.e. for services with at least one conversation in the window.
          - _(nesting depth limit — see `ServiceSlaSeconds` in the Schemas appendix)_
      - `avgWaitMs` — number — Average wait, ring included, over the conversations whose outcome could be determined. _(format=double)_
      - `maxWaitMs` — number — The longest wait over the same conversations as avgWaitMs.
      - `answeredAvgWaitMs` — number — Average wait over completed and transferred conversations. _(format=double)_
      - `answeredMaxWaitMs` — number — The longest wait over completed and transferred conversations.
      - `unansweredAvgWaitMs` — number — Average wait over abandoned and unanswered conversations together. _(format=double)_
      - `unansweredMaxWaitMs` — number — The longest wait over abandoned and unanswered conversations.
      - `abandonedAvgWaitMs` — number — Average wait over abandoned conversations only: how long callers held before giving up. _(format=double)_
      - `avgTalkAndHoldMs` — number — Average talk and hold time over completed and transferred conversations. _(format=double)_
      - `totalTalkAndHoldMs` — number — Total talk and hold time over completed and transferred conversations.
      - `avgHoldMs` — number — Average hold time over the completed and transferred conversations that were put on hold (hold time above 0). Absent when none was. totalHoldMs / holdKnownConversations gives the average over every conversation whose hold is known. _(format=double)_
      - `totalHoldMs` — number — Total hold time over completed and transferred conversations whose hold time is known. Absent when none is.
      - `holdKnownConversations` — number — Completed and transferred conversations whose hold time is known: the base of rates.held. PBXs before the hold time was collected send none.
      - `heldConversations` — number — Completed and transferred conversations put on hold at least once.
      - `totalHoldCount` — number — Times the customers were put on hold, over the completed and transferred conversations whose hold count is known.
      - `avgHoldCount` — number — Average number of holds per held conversation. Absent when none was held. _(format=double)_
      - `maxHoldMs` — number — The longest single hold over completed and transferred conversations. Absent when none was held.
      - `abandonedOnHold` — number — Completed and transferred conversations the customer hung up while on hold.
      - `avgTalkMs` — number — Average talk time without hold (talkAndHold minus hold) over completed and transferred conversations whose hold time is known. Absent when none is. _(format=double)_
      - `totalTalkMs` — number — Total talk time without hold over completed and transferred conversations whose hold time is known. Absent when none is.
      - `avgRingMs` — number — The service's ring time: from the first ring to any agent to the answer or the end, over the conversations of known outcome that rang an agent. _(format=double)_
      - `avgAnsweringAgentRingToAnswerMs` — number — From the first ring of the agent who answered to the answer, over completed and transferred conversations that carry one. _(format=double)_
      - `avgAnsweringAgentRingMs` — number — How long the answering agent's phone actually rang, over completed and transferred conversations that carry one. _(format=double)_
      - `abandonedAvgStartPosition` — number — Average queue position on entry, over abandoned conversations. _(format=double)_
      - `abandonedAvgFinalPosition` — number — Average queue position when the conversation ended, over abandoned conversations. _(format=double)_
      - `maxStartPosition` — number **(required)** — The highest place in line any caller had on joining, over every conversation; with several services, the busiest one's.
      - `maxStartPositionAnswered` — number **(required)** — The deepest place in line on joining, over completed and transferred conversations.
      - `maxStartPositionAbandonedOrUnanswered` — number **(required)** — The deepest place in line on joining, over abandoned and unanswered conversations.
      - `maxFinalPositionAbandoned` — number **(required)** — The deepest place in line when the caller hung up while waiting.
      - `maxFinalPositionUnanswered` — number **(required)** — The deepest place in line when the wait ended unanswered.
  - **`answered`**
    - `answered` — ServiceConversationsAnsweredFigures **(required)** — The breakdown figures of a bucket over answered conversations.
      - `conversations` — number **(required)** — Conversations in this bucket; summed over the buckets it is total.
      - `completed` — number **(required)** — The completed ones. completed + transferred = conversations.
      - `transferred` — number **(required)** — The transferred ones.
      - `avgWaitMs` — number — Average wait, ring included. Absent on an empty band. _(format=double)_
      - `maxWaitMs` — number — The longest wait. Absent on an empty band.
      - `totalWaitMs` — number — Sum of the waits; avgWaitMs times conversations.
      - `avgTalkAndHoldMs` — number — Average talk and hold time. Absent on an empty band. _(format=double)_
      - `totalTalkAndHoldMs` — number — Total talk and hold time.
      - `avgHoldMs` — number — Average hold time over the held conversations (hold time above 0). Absent when none was held. _(format=double)_
      - `totalHoldMs` — number — Total hold time over the conversations whose hold time is known. Absent when none is.
      - `holdKnownConversations` — number — Conversations whose hold time is known: the base of the held share. PBXs before the hold time was collected send none.
      - `heldConversations` — number — Conversations put on hold at least once.
      - `totalHoldCount` — number — Times the customers were put on hold, over the conversations whose hold count is known.
      - `avgHoldCount` — number — Average number of holds per held conversation. Absent when none was held. _(format=double)_
      - `maxHoldMs` — number — The longest single hold. Absent when none was held.
      - `abandonedOnHold` — number — Conversations the customer hung up while on hold.
      - `totalTalkMs` — number — Total talk time without hold (talkAndHold minus hold) over the conversations whose hold time is known. Absent when none is.
      - `avgTalkMs` — number — Average talk time without hold (talkAndHold minus hold) over the conversations whose hold time is known. Absent when none is. _(format=double)_
      - `totalAnsweringAgentRingToAnswerMs` — number — Sum of the ring-to-answer times of the answering agents, over the conversations that carry one.
      - `totalAnsweringAgentRingMs` — number — Sum of the times the answering agents' phones actually rang, over the conversations that carry one.
      - `avgFinalPosition` — number — With groupBy service: the average queue position at answer. _(format=double)_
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
      - `withinSeconds` — number — The band's upper bound, seconds. Absent on the open last band.

**`ServiceConversationsCounts`**

_Conversation counts by outcome. completed + transferred + abandoned + unanswered + unknown = offered. Conversations whose outcome could not be determined stay in the total as a count of their own and are left out of every average and SLA figure._

- `offered` — number **(required)** — Every conversation, all outcomes, unknown included.
- `received` — number **(required)** — The conversations that ended in this service: offered - overflow = completed + transferred + lost + unknown.
- `completed` — number **(required)** — Answered by an agent and kept: the disconnect reason is neither TRANSFER nor FORWARD.
- `transferred` — number **(required)** — Answered by an agent and then handed on (disconnect reason TRANSFER or FORWARD).
- `abandoned` — number **(required)** — Nobody answered and the disconnect reason is a hang-up: the caller hung up, or a rule took the call out of the queue.
- `shortAbandoned` — number **(required)** — Of abandoned, the conversations whose wait, ring included, was at most 5 seconds.
- `unanswered` — number **(required)** — Nobody answered and the wait ended for any other reason: a timeout, an empty queue, the caller leaving by a keypad option, a reason the classification does not name, or a hand-off before anyone answered.
- `unknown` — number **(required)** — Conversations whose outcome could not be determined from their events.
- `lost` — number **(required)** — Of abandoned and unanswered, those that were the last service conversation of their call: no later service took the caller.
- `lostAbandoned` — number **(required)** — Of lost, those that were abandoned.
- `lostUnanswered` — number **(required)** — Of lost, those that ended unanswered. lostAbandoned + lostUnanswered = lost.
- `overflow` — number **(required)** — abandoned + unanswered - lost: a later service conversation of the call followed.

**`ServiceConversationsDate`**

_The window. Both dates are inclusive calendar days in timeZone; from == to is one day. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400._

- `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
- `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
- `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.

**`ServiceConversationsDisconnectReasonGroup`**

- `outcome` — string **(required)** — The outcome value.
- `disconnectReason` — string — The disconnect reason beside the outcome. Absent for the conversations without one.

**`ServiceConversationsFilter`**

_What the figures and the list are computed over: the window, the scope and the SLA thresholds. An omitted or empty list means no restriction. Members marked SLOW PATH cannot be answered from the daily pre-computed rows, so a request carrying one is computed from the individual conversations of the whole window; the list stays an index page._

- `entity` — string **(required)** — The kinds of conversation a service handles. _(enum: `call`)_
- `date` — ServiceConversationsDate **(required)** — The window. Both dates are inclusive calendar days in timeZone; from == to is one day. Windows longer than 90 days, and dates before 1970-01-01, are rejected with 400.
  - `from` — string **(required)** — First day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
  - `to` — string **(required)** — Last day of the window, YYYY-MM-DD, inclusive. _(pattern=^\d{4}-\d{2}-\d{2}$)_
  - `timeZone` — string — IANA timezone the dates and buckets are interpreted in. Defaults to the PBX's own zone. Must be a zone the PBX has stamped on its calls and one the database knows; any other zone is rejected with 400 naming the accepted ones.
- `pbx` — string — Serial of the PBX. With a user or PBX token, any PBX of the token's company, and the token's own PBX when omitted; a PBX of another company gives empty figures. Required with a service or API-key token.
- `serviceIds` — array — Services (call groups, queues) to include, by id. _(maxItems=1000)_
  - _array of_ `string`
- `extensions` — array — Users to include, by extension, across every service: the conversations one of them answered, and the conversations nobody answered that rang one of them. Only all-digit extensions are accepted. SLOW PATH. _(maxItems=1000)_
  - _array of_ `string`
- `outcomes` — array — Keep the conversations of the counts named, combined with OR; each value selects exactly the conversations of the ServiceConversationsCounts member of the same name (answered: completed + transferred). A selection that keeps every conversation is answered as no filter. lost, overflow and received are judged over the whole call, whatever services the request names. SLOW PATH, except a selection that keeps every conversation. _(maxItems=1000)_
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
    - `user` — ServiceConversationsGroupByNoSettings **(required)** — A grouping without settings.
  - **`disconnectReason`**
    - `disconnectReason` — ServiceConversationsGroupByDisconnectReason **(required)**
      - `base` — string **(required)** — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
  - **`talkAndHoldTime`**
    - `talkAndHoldTime` — ServiceConversationsGroupByTalkAndHoldTime **(required)** — The ladder of talk and hold time: bandSteps bands of bandSeconds seconds, the last one open-ended; 20 x 7 by default.
      - `bandSeconds` — number _(default=20; min=1; max=3600)_
      - `bandSteps` — number _(default=7; min=1; max=60)_
  - **`waitTime`**
    - `waitTime` — ServiceConversationsGroupByWaitTime **(required)** — The wait ladder: bandSteps bands of bandSeconds seconds, the last one open-ended; 20 x 7 by default. bandSeconds must be a multiple of 5 and the closed bands must end at or under 120 s, else 400.
      - `base` — string **(required)** — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
      - `bandSeconds` — number _(default=20; min=5; max=120)_
      - `bandSteps` — number _(default=7; min=1; max=60)_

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

**`ServiceConversationsGroupByWaitTime`**

_The wait ladder: bandSteps bands of bandSeconds seconds, the last one open-ended; 20 x 7 by default. bandSeconds must be a multiple of 5 and the closed bands must end at or under 120 s, else 400._

- `base` — string **(required)** — The conversations a grouping counts. _(enum: `answered`, `unanswered`)_
- `bandSeconds` — number _(default=20; min=5; max=120)_
- `bandSteps` — number _(default=7; min=1; max=60)_

**`ServiceConversationsHourRange`**

_A time-of-day window: from inclusive, to exclusive, both HH:MM (24-hour); to may be 24:00; from must be before to._

- `from` — string **(required)** _(pattern=^([01]\d|2[0-3]):[0-5]\d$)_
- `to` — string **(required)** _(pattern=^(([01]\d|2[0-3]):[0-5]\d|24:00)$)_

**`ServiceConversationsMetrics`**

_The metrics of a set of conversations. Every figure is per service conversation: a call that went through several services counts in each with that service's own wait and ringing. Averages are absent when their base is empty._

- `counts` — ServiceConversationsCounts **(required)** — Conversation counts by outcome. completed + transferred + abandoned + unanswered + unknown = offered. Conversations whose outcome could not be determined stay in the total as a count of their own and are left out of every average and SLA figure.
  - `offered` — number **(required)** — Every conversation, all outcomes, unknown included.
  - `received` — number **(required)** — The conversations that ended in this service: offered - overflow = completed + transferred + lost + unknown.
  - `completed` — number **(required)** — Answered by an agent and kept: the disconnect reason is neither TRANSFER nor FORWARD.
  - `transferred` — number **(required)** — Answered by an agent and then handed on (disconnect reason TRANSFER or FORWARD).
  - `abandoned` — number **(required)** — Nobody answered and the disconnect reason is a hang-up: the caller hung up, or a rule took the call out of the queue.
  - `shortAbandoned` — number **(required)** — Of abandoned, the conversations whose wait, ring included, was at most 5 seconds.
  - `unanswered` — number **(required)** — Nobody answered and the wait ended for any other reason: a timeout, an empty queue, the caller leaving by a keypad option, a reason the classification does not name, or a hand-off before anyone answered.
  - `unknown` — number **(required)** — Conversations whose outcome could not be determined from their events.
  - `lost` — number **(required)** — Of abandoned and unanswered, those that were the last service conversation of their call: no later service took the caller.
  - `lostAbandoned` — number **(required)** — Of lost, those that were abandoned.
  - `lostUnanswered` — number **(required)** — Of lost, those that ended unanswered. lostAbandoned + lostUnanswered = lost.
  - `overflow` — number **(required)** — abandoned + unanswered - lost: a later service conversation of the call followed.
- `rates` — ServiceConversationsRates **(required)** — The shares, as fractions from 0 to 1, computed from the counts of the same block. A rate is absent when its denominator is 0. Over several services or periods do not average them: add the counts and divide once.
  - `answered` — number — (completed + transferred) / received. _(format=double)_
  - `transferred` — number — transferred / received. _(format=double)_
  - `lost` — number — lost / received. _(format=double)_
  - `abandoned` — number — abandoned / offered. _(format=double)_
  - `unanswered` — number — unanswered / offered. _(format=double)_
  - `answeredWithin` — number — sla.answeredWithin / sla.eligible: the service level. _(format=double)_
  - `abandonedWithin` — number — sla.abandonedWithin / sla.eligible. _(format=double)_
  - `held` — number — heldConversations / holdKnownConversations: the share of the answered conversations put on hold. Absent when no hold is known. _(format=double)_
- `sla` — ServiceConversationsSlaCounts **(required)** — The SLA counts. Over several services or periods, add the counts first and divide once; never average the rates.
  - `thresholdSeconds` — number **(required)** — The default threshold that applied; in a service bucket, that service's own threshold.
  - `answeredWithin` — number **(required)** — Completed or transferred conversations whose wait, ring included, is at most the threshold of their service.
  - `abandonedWithin` — number **(required)** — Abandoned conversations whose wait is at most the threshold of their service, without the short abandons.
  - `eligible` — number **(required)** — The denominator: counts.offered minus counts.unknown minus counts.shortAbandoned.
  - `serviceSlaSeconds` — array — Present only when the request sent serviceSlaSeconds: the overrides that applied, i.e. for services with at least one conversation in the window.
    - _array of_ `ServiceSlaSeconds`
      - `serviceId` — string **(required)**
      - `slaSeconds` — number **(required)** — This service's SLA threshold, seconds; the same rules as filter.slaSeconds. _(min=5; max=120)_
- `avgWaitMs` — number — Average wait, ring included, over the conversations whose outcome could be determined. _(format=double)_
- `maxWaitMs` — number — The longest wait over the same conversations as avgWaitMs.
- `answeredAvgWaitMs` — number — Average wait over completed and transferred conversations. _(format=double)_
- `answeredMaxWaitMs` — number — The longest wait over completed and transferred conversations.
- `unansweredAvgWaitMs` — number — Average wait over abandoned and unanswered conversations together. _(format=double)_
- `unansweredMaxWaitMs` — number — The longest wait over abandoned and unanswered conversations.
- `abandonedAvgWaitMs` — number — Average wait over abandoned conversations only: how long callers held before giving up. _(format=double)_
- `avgTalkAndHoldMs` — number — Average talk and hold time over completed and transferred conversations. _(format=double)_
- `totalTalkAndHoldMs` — number — Total talk and hold time over completed and transferred conversations.
- `avgHoldMs` — number — Average hold time over the completed and transferred conversations that were put on hold (hold time above 0). Absent when none was. totalHoldMs / holdKnownConversations gives the average over every conversation whose hold is known. _(format=double)_
- `totalHoldMs` — number — Total hold time over completed and transferred conversations whose hold time is known. Absent when none is.
- `holdKnownConversations` — number — Completed and transferred conversations whose hold time is known: the base of rates.held. PBXs before the hold time was collected send none.
- `heldConversations` — number — Completed and transferred conversations put on hold at least once.
- `totalHoldCount` — number — Times the customers were put on hold, over the completed and transferred conversations whose hold count is known.
- `avgHoldCount` — number — Average number of holds per held conversation. Absent when none was held. _(format=double)_
- `maxHoldMs` — number — The longest single hold over completed and transferred conversations. Absent when none was held.
- `abandonedOnHold` — number — Completed and transferred conversations the customer hung up while on hold.
- `avgTalkMs` — number — Average talk time without hold (talkAndHold minus hold) over completed and transferred conversations whose hold time is known. Absent when none is. _(format=double)_
- `totalTalkMs` — number — Total talk time without hold over completed and transferred conversations whose hold time is known. Absent when none is.
- `avgRingMs` — number — The service's ring time: from the first ring to any agent to the answer or the end, over the conversations of known outcome that rang an agent. _(format=double)_
- `avgAnsweringAgentRingToAnswerMs` — number — From the first ring of the agent who answered to the answer, over completed and transferred conversations that carry one. _(format=double)_
- `avgAnsweringAgentRingMs` — number — How long the answering agent's phone actually rang, over completed and transferred conversations that carry one. _(format=double)_
- `abandonedAvgStartPosition` — number — Average queue position on entry, over abandoned conversations. _(format=double)_
- `abandonedAvgFinalPosition` — number — Average queue position when the conversation ended, over abandoned conversations. _(format=double)_
- `maxStartPosition` — number **(required)** — The highest place in line any caller had on joining, over every conversation; with several services, the busiest one's.
- `maxStartPositionAnswered` — number **(required)** — The deepest place in line on joining, over completed and transferred conversations.
- `maxStartPositionAbandonedOrUnanswered` — number **(required)** — The deepest place in line on joining, over abandoned and unanswered conversations.
- `maxFinalPositionAbandoned` — number **(required)** — The deepest place in line when the caller hung up while waiting.
- `maxFinalPositionUnanswered` — number **(required)** — The deepest place in line when the wait ended unanswered.

**`ServiceConversationsOutcome`**

_The count names filter.outcomes accepts, each selecting the conversations of the ServiceConversationsCounts member of the same name (answered: completed + transferred)._

- string _(enum: `offered`, `received`, `answered`, `completed`, `transferred`, `abandoned`, `unanswered`, `unknown`, `lost`, `lostAbandoned`, `lostUnanswered`, `overflow`)_

**`ServiceConversationsPeriodGroup`**

- `sortKey` — number **(required)** — The bucket's place in the series, counted from 1; the buckets are returned in this order.
- `bucketStart` — string — Set with granularity day, week or month: the bucket's local start. _(format=date-time)_

**`ServiceConversationsRates`**

_The shares, as fractions from 0 to 1, computed from the counts of the same block. A rate is absent when its denominator is 0. Over several services or periods do not average them: add the counts and divide once._

- `answered` — number — (completed + transferred) / received. _(format=double)_
- `transferred` — number — transferred / received. _(format=double)_
- `lost` — number — lost / received. _(format=double)_
- `abandoned` — number — abandoned / offered. _(format=double)_
- `unanswered` — number — unanswered / offered. _(format=double)_
- `answeredWithin` — number — sla.answeredWithin / sla.eligible: the service level. _(format=double)_
- `abandonedWithin` — number — sla.abandonedWithin / sla.eligible. _(format=double)_
- `held` — number — heldConversations / holdKnownConversations: the share of the answered conversations put on hold. Absent when no hold is known. _(format=double)_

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
- `eligible` — number **(required)** — The denominator: counts.offered minus counts.unknown minus counts.shortAbandoned.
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

**`ServiceConversationsWaitBandFigures`**

_The counts of one band of the cumulative wait ladder. count is cumulative (this band and every earlier one); delta is this band's own._

- `count` — number **(required)**
- `delta` — number **(required)**
- `lost` — number — Base unanswered: of count, the lost conversations, cumulative.
- `lostDelta` — number — Base unanswered: of delta, the lost conversations.
- `overflow` — number — Base unanswered: of count, the overflow conversations, cumulative. lost + overflow = count.
- `overflowDelta` — number — Base unanswered: of delta, the overflow conversations.

**`ServiceConversationsWaitBandGroup`**

- `bandNo` — number **(required)**
- `withinSeconds` — number — The band's upper bound, seconds. Absent on the open last band.

**`ServiceCustomer`**

- `phone` — string **(required)**
- `name` — string

**`ServiceSlaSeconds`**

_One service's SLA threshold._

- `serviceId` — string **(required)**
- `slaSeconds` — number **(required)** — This service's SLA threshold, seconds; the same rules as filter.slaSeconds. _(min=5; max=120)_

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
