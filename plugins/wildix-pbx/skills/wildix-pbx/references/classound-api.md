## Classound API

_OpenAPI: Classound Service — version —_

**Servers**

- `https://classound-p2p.wildix.com` — Production
- `https://classound-p2p-stable.wildix.com` — Stable
- `https://classound-p2p-stage.wildix.com` — Stage

### Other

#### `POST` `/v1/a2s/media` 🆕

Prepares the upload of a file for `media` of the company's sends, such as the media header of a WhatsApp template, and returns its mediaId; post the file to upload.url as multipart form data, every field of upload.fields first and the file last, within 5 minutes, with exactly the announced type and size. The file is kept for 90 days and only the caller's company can send it. Authorization: a Company API Key with the scope `classound:UploadMediaA2S`, an OpenID:User token, or an x-bees user token.

- operationId: `UploadMediaA2S`
- **Scopes**: `classound:UploadMediaA2S`
- **Request body** (`application/json` — `UploadMediaA2SRequestContent`) **(required)**
  - `fileName` — string **(required)** — The file's name, shown to the recipient of a document. _(minLen=1; maxLen=256)_
  - `contentType` — string **(required)** — image/jpeg, image/png, video/mp4, video/3gpp or application/pdf; another type answers 400. Each send also checks the type against what it takes, such as the format of a template's media header.
  - `size` — number **(required)** — The file's exact size in bytes: at most 5 MiB for an image, 16 MiB for a video and 100 MiB for a document; a size out of range answers 400.
- **Response 200** (`UploadMediaA2SResponseContent`)
  - `mediaId` — string **(required)** — The id to send in `media` of a send once the file is uploaded.
  - `upload` — MediaUploadForm **(required)** — The upload form for the file, valid for 5 minutes.
    - `url` — string **(required)** — Where the multipart form is posted.
    - `fields` — MediaUploadFields **(required)**
      - _map of_ `string`
  - `expiresAt` — string **(required)** — When the uploaded file is no longer kept, 90 days from now. _(format=date-time)_
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `POST` `/v1/a2s/sms`

Sends one SMS from a number of the caller's company. Authorization: a Company API Key with the scope `classound:SendSmsFromApplication`, or an OpenID:User token.

- operationId: `SendSmsFromApplication`
- **Scopes**: `classound:SendSmsFromApplication`
- **Request body** (`application/json` — `SendSmsFromApplicationRequestContent`) **(required)**
  - `from` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
  - `to` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
  - `message` — string **(required)**
  - `extension` — string — The PBX user extension the message is sent as. Required with a Company API Key and always used as the sender; a user extension set on the key in WMS is not used. With an OpenID:User token the token's extension is the sender: leave this out or send the same value; another value is refused. _(pattern=^[0-9]{1,32}$)_
- **Response 200** (`SendSmsFromApplicationResponseContent`)
  - `type` — string _(default=RESULT)_
  - `success` — boolean
  - `status` — string _(default=RECEIVED)_
  - `id` — array
    - _array of_ `string`
  - `company` — string
  - `data` — SendSmsData
    - `from` — string _(pattern=^\+[0-9]{10,14}$)_
    - `to` — string _(pattern=^\+[0-9]{10,14}$)_
    - `message` — string
    - `pbx` — string
    - `extension` — string
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `GET` `/v1/a2s/whatsapp/numbers`

Lists the WhatsApp sender numbers the caller's company owns, each with Meta's limits on it. Authorization: a Company API Key with the scope `classound:ListWhatsAppNumbersA2S`, an OpenID:User token, or an x-bees user token.

- operationId: `ListWhatsAppNumbersA2S`
- **Scopes**: `classound:ListWhatsAppNumbersA2S`
- **Response 200** (`ListWhatsAppNumbersA2SResponseContent`)
  - `type` — string **(required)** _(default=WHATSAPP.NUMBERS)_
  - `success` — boolean **(required)**
  - `data` — array **(required)**
    - _array of_ `WhatsAppSender`
      - `number` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
      - `displayName` — string — The sender's verified name at Meta; null when its limits are null.
      - `limits` — WhatsAppSenderLimits — Meta's limits on one WhatsApp sender; a member is null when the supplier does not give it.
        - `messagingTier` — string — Meta's messaging tier, such as TIER_250, TIER_2K, TIER_10K or TIER_100K.
        - `dailyUniqueLimit` — number — The number of distinct recipients the tier allows per 24 hours.
        - `qualityRating` — string — Meta's quality rating of the sender, such as GREEN, YELLOW or RED.
        - `throughputLevel` — string — Meta's throughput level, STANDARD or HIGH.
        - `messagesPerSecond` — number — The messages per second the throughput level allows.
        - `healthStatus` — string — Meta's overall health of the sender, such as AVAILABLE, LIMITED or BLOCKED.
        - `daily` — WhatsAppDailyLimit — Template sends of the sender's company today (UTC), against its Meta limit. Meta counts distinct recipients in a rolling 24 hours: this count is a pre-check, and Meta can still refuse a send.
          - `limit` — number — The highest Meta limit among the company's numbers; null when one of them has none.
          - `remaining` — number — How many more template sends the company has today; null when there is no limit.
          - `nextFreeAt` — string — Midnight UTC, when the count resets; null when nothing was sent today. _(format=date-time)_
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `POST` `/v1/a2s/whatsapp/template`

Sends one approved WhatsApp template to up to 5000 recipients, each with its own parameters. Authorization: a Company API Key with the scope `classound:SendWhatsAppTemplateBroadcast`, or an OpenID:User token.

- operationId: `SendWhatsAppTemplateBroadcast`
- **Scopes**: `classound:SendWhatsAppTemplateBroadcast`
- **Request body** (`application/json` — `SendWhatsAppTemplateBroadcastRequestContent`) **(required)**
  - `from` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
  - `campaignName` — string — Optional human-readable campaign label; the server generates the batchId
  - `extension` — string — The PBX user extension the messages are sent as. Required with a Company API Key and always used as the sender; a user extension set on the key in WMS is not used. With an OpenID:User token the token's extension is the sender: leave this out or send the same value; another value is refused. _(pattern=^[0-9]{1,32}$)_
  - `template` — BroadcastTemplate **(required)**
    - `name` — string **(required)**
  - `media` — array — The file for the template's media header, sent to every recipient: one mediaId that the caller's company got from UploadMediaA2S. More than one id, an id that is not the company's upload or has expired, a file that is not uploaded or does not match its announced type and size or the header's type, or a template whose header takes no file answers 400, and nothing is sent. Omit it or send an empty list to send the media sample that was approved with the template. _(maxItems=1)_
    - _array of_ `string`
  - `recipients` — array **(required)** — Per-recipient targets; each may carry its own template body parameters. Max 5000 per call; the server may enforce a lower per-environment cap. _(minItems=1; maxItems=5000)_
    - _array of_ `BroadcastRecipient`
      - `to` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
      - `params` — BroadcastParams
        - _map of_ `string`
- **Response 202** (`SendWhatsAppTemplateBroadcastResponseContent`)
  - `type` — string **(required)** _(default=BROADCAST.ACCEPTED)_
  - `success` — boolean **(required)**
  - `batchId` — string **(required)**
  - `accepted` — number **(required)** — Number of recipients accepted and enqueued; per-recipient delivery status arrives asynchronously via DLR
  - `rejected` — array — Recipients rejected by validation (e.g. params not matching the template). The rest of the batch is still accepted; rejected recipients are also reported on the status webhook.
    - _array of_ `BroadcastRejection`
      - `to` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
      - `reason` — string **(required)** — Why this recipient was rejected (e.g. params do not match the template).
- Errors: `400`, `403`, `404`, `408`, `500`, `502`, `503`

#### `GET` `/v1/a2s/whatsapp/templates`

Lists the approved WhatsApp templates of a company number. Authorization: a Company API Key with the scope `classound:ListWhatsAppTemplatesA2S`, an OpenID:User token, or an x-bees user token.

- operationId: `ListWhatsAppTemplatesA2S`
- **Scopes**: `classound:ListWhatsAppTemplatesA2S`
- **Parameters**
  - `did` (query) — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
- **Response 200** (`ListWhatsAppTemplatesA2SResponseContent`)
  - `type` — string **(required)** _(default=WHATSAPP.TEMPLATES)_
  - `success` — boolean **(required)**
  - `did` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
  - `data` — array **(required)**
    - _array of_ `Template`
      - `name` — string **(required)**
      - `parameterFormat` — string _(enum: `NAMED`, `POSITIONAL`)_
      - `components` — array **(required)**
        - _array of_ `Component`
          - `type` — string **(required)** _(enum: `HEADER`, `BODY`, `FOOTER`, `BUTTONS`)_
          - `format` — string _(enum: `TEXT`, `IMAGE`, `DOCUMENT`, `VIDEO`)_
          - `text` — string
          - `example` — ComponentExample
            - `headerHandle` — array
              - _array of_ `string`
            - `bodyTextNamedParams` — array
              - _(nesting depth limit — see `BodyTextNamedParam` in the Schemas appendix)_
          - `buttons` — array
            - _array of_ `Button`
              - _(nesting depth limit — see `Button` in the Schemas appendix)_
      - `language` — string **(required)**
      - `status` — string **(required)** — Meta's template statuses, as the supplier passes them on. _(enum: `APPROVED`, `PENDING`, `PAUSED`, `REJECTED`, `IN_APPEAL`, `DISABLED`, `PENDING_DELETION`, `DELETED`, `LIMIT_EXCEEDED`, `ARCHIVED`)_
      - `category` — string **(required)** _(enum: `MARKETING`, `UTILITY`, `AUTHENTICATION`)_
      - `subCategory` — string
      - `id` — string **(required)**
      - `statusReason` — string — Why Meta rejected or limited the template. Only for WDA Campaigns.
      - `parameters` — TemplateParameterNames
        - `header` — array **(required)** — The placeholder names of the TEXT header; empty when the header holds none or is not text.
          - _array of_ `string`
        - `body` — array **(required)**
          - _array of_ `string`
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `GET` `/v1/esim/bundles`

- operationId: `ListEsimBundles`
- **Parameters**
  - `companyId` (query) — string — Wildix company ID. Optional when using PBX token (resolved from authorizer).
- **Response 200** (`ListEsimBundlesResponseContent`)
  - `bundles` — array **(required)** — SIM count breakdown per bundle/plan
    - _array of_ `EsimBundleCount`
      - `bundle` — string **(required)** — Valid eSIM bundle/plan SKUs (SUBSCRIBER.TARIFF products) _(enum: `PLAN-VC-MSG-2G`, `PLAN-VC-MSG-4G`, `PLAN-VC-MSG-10G`, `PLAN-VC-MSG-20G`, `PLAN-VC-MSG-UNLTD`, `PLAN-VC-MSG-BKGND`)_
      - `available` — number **(required)** — SIMs available for provisioning in this bundle
      - `active` — number **(required)** — SIMs actively provisioned in this bundle
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `DELETE` `/v1/esim/endpoint`

- operationId: `DeleteEsimEndpoint`
- **Parameters**
  - `companyId` (query) — string — Wildix company ID. Optional when using PBX token (resolved from authorizer).
  - `serial` (query) — string **(required)** — PBX serial number to delete _(minLen=1)_
- **Response 200** (`DeleteEsimEndpointResponseContent`)
  - `status` — string **(required)** — Deletion status
  - `companyId` — string **(required)** — Wildix company ID
  - `serial` — string **(required)** — PBX serial number that was deleted
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `POST` `/v1/esim/order`

Reserve eSIMs for a company. Provisioning runs in a background worker (WMS-26963): a fresh order returns 202 with status PROCESSING - poll GetEsimOrderStatus until COMPLETED / FAILED / STALE. 200 with status SUCCESS is returned only on an idempotent replay of an order still live.

- operationId: `CreateEsimOrder`
- **Request body** (`application/json` — `CreateEsimOrderRequestContent`) **(required)**
  - `partnerId` — string **(required)** — Wildix partner ID _(minLen=1)_
  - `partnerName` — string **(required)** — Partner display name (used for reseller creation) _(minLen=1)_
  - `companyId` — string **(required)** — Wildix company ID _(minLen=1)_
  - `partnerSapId` — string **(required)** — Dealer SAP_ID (the Salesforce Case 'SAP ID'). The reseller is resolved and reused by this stable id instead of a name-derived alias. Always present on the Case; a self/direct partner sends partnerSapId equal to companyId. _(minLen=1)_
  - `companyName` — string **(required)** — Company display name (used for group creation) _(minLen=1)_
  - `countryCode` — string **(required)** — ISO 3166-1 alpha-2 country code (e.g. IT, DE, US) _(pattern=^[A-Z]{2}$; minLen=2; maxLen=2)_
  - `quantity` — number **(required)** — Number of eSIMs to reserve _(min=1; max=1000)_
  - `requestId` — string **(required)** — Unique request ID from Salesforce for idempotency tracking _(minLen=1; maxLen=100)_
  - `partnerEmail` — string — Partner contact email (optional, used for reseller creation)
  - `bundle` — string **(required)** — Valid eSIM bundle/plan SKUs (SUBSCRIBER.TARIFF products) _(enum: `PLAN-VC-MSG-2G`, `PLAN-VC-MSG-4G`, `PLAN-VC-MSG-10G`, `PLAN-VC-MSG-20G`, `PLAN-VC-MSG-UNLTD`, `PLAN-VC-MSG-BKGND`)_
  - `homeLocations` — array **(required)** — List of ISO 3166-1 alpha-2 country codes for the Reseller/Group Home Location. At least one country required. Allows the reseller to serve subscribers across multiple countries. _(minItems=1)_
    - _array of_ `string`
  - `partnerAddress` — string **(required)** — Partner billing address line 1 _(minLen=1)_
  - `partnerPostCode` — string **(required)** — Partner billing postal/zip code _(minLen=1)_
  - `partnerContactNumber` — string **(required)** — Partner contact phone number (E.164 digits only, no +) _(pattern=^[0-9]+$)_
  - `partnerAddress2` — string — Partner billing address line 2 (optional)
  - `partnerTown` — string — Partner billing town/city (optional)
  - `partnerCounty` — string — Partner billing county/state (optional)
  - `partnerDescription` — string — Reseller description (optional) _(minLen=3; maxLen=100)_
- **Response 200** (`CreateEsimOrderResponseContent`)
  - `status` — string **(required)** _(enum: `SUCCESS`, `PROCESSING`, `COMPLETED`, `FAILED`, `STALE`)_
  - `orderId` — string **(required)** — Internal order tracking ID (UUID)
  - `requestId` — string **(required)**
  - `partnerId` — string **(required)**
  - `companyId` — string **(required)**
  - `countryCode` — string **(required)**
  - `quantity` — number **(required)** — Number of eSIMs allocated in this order (equals requested quantity)
  - `totalReserved` — number **(required)** — Total SIMs currently in ALLOCATED state for this company across all orders
  - `bundle` — string — Valid eSIM bundle/plan SKUs (SUBSCRIBER.TARIFF products) _(enum: `PLAN-VC-MSG-2G`, `PLAN-VC-MSG-4G`, `PLAN-VC-MSG-10G`, `PLAN-VC-MSG-20G`, `PLAN-VC-MSG-UNLTD`, `PLAN-VC-MSG-BKGND`)_
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `POST` `/v1/esim/order/cleanup`

- operationId: `CleanupEsimOrder`
- **Request body** (`application/json` — `CleanupEsimOrderRequestContent`) **(required)**
  - `orderId` — string **(required)** — Order ID returned from POST /esim/order (base64-encoded key) _(minLen=1)_
- **Response 200** (`CleanupEsimOrderResponseContent`)
  - `status` — string **(required)** _(enum: `CLEANED`)_
  - `orderId` — string **(required)** — Order ID that was cleaned up
  - `simsReleased` — number **(required)**
  - `steps` — CleanupStepsMap **(required)** — Map of cleanup step names to their result status (e.g. 'move_to_bookin' -> 'success')
    - _map of_ `string`
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `GET` `/v1/esim/order/status`

Poll the status of an async eSIM order (WMS-26963). CreateEsimOrder provisions in a background worker and returns 202 with status PROCESSING; poll here until a terminal status (COMPLETED / FAILED) or STALE (in-progress order that outlived the worker). Keyed by the same (companyId, requestId, bundle) the order was created with.

- operationId: `GetEsimOrderStatus`
- **Parameters**
  - `requestId` (query) — string **(required)** — Salesforce request ID the order was created with _(minLen=1; maxLen=100)_
  - `companyId` (query) — string — Wildix company ID (order key component)
  - `bundle` (query) — string — Bundle SKU the order was placed for (order key component; may be empty)
- **Response 200** (`GetEsimOrderStatusResponseContent`)
  - `orderId` — string **(required)** — Internal order tracking ID
  - `status` — string **(required)** _(enum: `SUCCESS`, `PROCESSING`, `COMPLETED`, `FAILED`, `STALE`)_
  - `ageSeconds` — number **(required)** — Seconds since the order was last updated
  - `response` — EsimOrderResult — The order result payload carried by GetEsimOrderStatus on COMPLETED. Mirrors the CreateEsimOrder success body (which cannot be reused directly: an @output structure may not be embedded as a member).
    - `status` — string **(required)** _(enum: `SUCCESS`, `PROCESSING`, `COMPLETED`, `FAILED`, `STALE`)_
    - `orderId` — string **(required)** — Internal order tracking ID (UUID)
    - `requestId` — string **(required)**
    - `partnerId` — string **(required)**
    - `companyId` — string **(required)**
    - `countryCode` — string **(required)**
    - `quantity` — number **(required)** — Number of eSIMs allocated in this order
    - `totalReserved` — number **(required)** — Total SIMs currently in ALLOCATED state for this company across all orders
    - `bundle` — string — Valid eSIM bundle/plan SKUs (SUBSCRIBER.TARIFF products) _(enum: `PLAN-VC-MSG-2G`, `PLAN-VC-MSG-4G`, `PLAN-VC-MSG-10G`, `PLAN-VC-MSG-20G`, `PLAN-VC-MSG-UNLTD`, `PLAN-VC-MSG-BKGND`)_
  - `error` — string — Failure message; present only when status is FAILED.
  - `errorCode` — string — Failure code; present only when status is FAILED.
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `GET` `/v1/esim/partner`

- operationId: `GetEsimPartner`
- **Parameters**
  - `partnerId` (query) — string **(required)** — Wildix SAP partner identifier (e.g. W123644). Case preserved verbatim.
- **Response 200** (`GetEsimPartnerResponseContent`)
  - `partnerId` — string **(required)** — Echo of the requested partnerId.
  - `partnerName` — string **(required)** — Canonical partner display name as stored in the eSIM platform.
  - `partnerAddress` — string — Billing address line 1.
  - `partnerPostCode` — string — Billing postal/ZIP code.
  - `partnerContactNumber` — string — E.164 contact number (digits only as stored in the eSIM platform).
  - `partnerAddress2` — string — Billing address line 2 (optional).
  - `partnerTown` — string — Billing town/city (optional).
  - `partnerCounty` — string — Billing county/state (optional).
  - `country` — string — ISO 3166-1 alpha-3 country code. Note: the eSIM platform returns alpha-3 on read; CreateEsimOrderInput.countryCode is alpha-2.
  - `homeLocations` — array — List of ISO 3166-1 alpha-3 country codes the reseller is provisioned for.
    - _array of_ `string`
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `POST` `/v1/esim/partner/create`

- operationId: `CreateEsimPartner`
- **Request body** (`application/json` — `CreateEsimPartnerRequestContent`) **(required)**
  - `partnerId` — string **(required)** _(minLen=1)_
  - `partnerName` — string **(required)** _(minLen=1)_
  - `companyId` — string **(required)** _(minLen=1)_
  - `partnerSapId` — string **(required)** _(pattern=^.*\S.*$; minLen=1)_
  - `companyName` — string **(required)** _(minLen=1)_
  - `countryCode` — string **(required)** _(pattern=^[A-Za-z]{2}$; minLen=2; maxLen=2)_
  - `quantity` — number **(required)** _(min=1; max=1000)_
  - `requestId` — string **(required)** _(minLen=1; maxLen=100)_
  - `partnerEmail` — string
  - `bundle` — string **(required)** — Valid eSIM bundle/plan SKUs (SUBSCRIBER.TARIFF products) _(enum: `PLAN-VC-MSG-2G`, `PLAN-VC-MSG-4G`, `PLAN-VC-MSG-10G`, `PLAN-VC-MSG-20G`, `PLAN-VC-MSG-UNLTD`, `PLAN-VC-MSG-BKGND`)_
  - `homeLocations` — array **(required)** _(minItems=1)_
    - _array of_ `string`
  - `partnerAddress` — string **(required)** _(minLen=3; maxLen=50)_
  - `partnerPostCode` — string **(required)** _(minLen=1)_
  - `partnerContactNumber` — string **(required)** _(pattern=^[0-9]+$; minLen=7)_
  - `partnerAddress2` — string
  - `partnerTown` — string
  - `partnerCounty` — string
  - `partnerDescription` — string _(minLen=3; maxLen=100)_
- **Response 200** (`CreateEsimPartnerResponseContent`)
  - `status` — string **(required)** _(enum: `READY`, `PROVISIONING`)_
  - `ready` — boolean **(required)** — True after the customer group exists under the reseller and the eSIM order can be submitted.
  - `orderCreated` — boolean **(required)** — Always false. Partner creation never creates an eSIM order or reserves a SIM.
  - `errorCode` — string — Neutral machine-readable state returned while reseller billing setup is still in progress.
  - `message` — string — Neutral operator-facing message. Upstream vendor details are never returned.
- Errors: `400`, `403`, `404`, `408`, `500`, `502`, `503`

#### `POST` `/v1/esim/release`

- operationId: `ReleaseEsimSims`
- **Request body** (`application/json` — `ReleaseEsimSimsRequestContent`) **(required)**
  - `companyId` — string **(required)** — Wildix company identifier (e.g. IT_W123644).
  - `bundle` — string **(required)** — Bundle SKU (e.g. PLAN-VC-MSG-2G) whose unprovisioned SIMs to release.
  - `count` — number **(required)** — Number of unprovisioned SIMs to release. Server picks the oldest by allocation date.
- **Response 200** (`ReleaseEsimSimsResponseContent`)
  - `released` — array **(required)** — ICCIDs successfully released back to the free pool.
    - _array of_ `string`
  - `failed` — array **(required)** — ICCIDs that could not be released, with per-ICCID failure reason.
    - _array of_ `ReleaseFailureItem`
      - `iccid` — string **(required)**
      - `reason` — string **(required)**
  - `releasedCount` — number **(required)** — Count of successfully released ICCIDs (echo of released.length for convenience).
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `GET` `/v1/esim/status`

- operationId: `GetEsimStatus`
- **Parameters**
  - `companyId` (query) — string — Wildix company ID. Optional when using PBX token (resolved from authorizer).
  - `uid` (query) — string **(required)** — Stable primary identifier of the subscriber _(pattern=^[0-9]{7}$)_
- **Response 200** (`GetEsimStatusResponseContent`)
  - `companyId` — string **(required)** — Wildix company ID
  - `uid` — string **(required)** — Stable primary identifier of the subscriber _(pattern=^[0-9]{7}$)_
  - `extension` — string — User extension on PBX (current value)
  - `phone` — string — Mobile number (E.164 digits only)
  - `iccid` — string — ICCID of the eSIM
  - `esimStatus` — string **(required)** — eSIM status (e.g. INSTALLED, AVAILABLE, RELEASED, ERROR)
  - `subUID` — string — eSIM subscriber UID
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `POST` `/v1/esim/subscriber/provision`

- operationId: `ProvisionEsimSubscriber`
- **Request body** (`application/json` — `ProvisionEsimSubscriberRequestContent`) **(required)**
  - `companyId` — string — Wildix company ID. Optional when using PBX token (resolved from authorizer).
  - `uid` — string **(required)** — Stable primary identifier for the subscriber. _(pattern=^[0-9]{7}$)_
  - `serial` — string **(required)** — PBX serial number (maps to KC-PBX / endpointName) _(minLen=1)_
  - `host` — string **(required)** — PBX domain (IP or FQDN, e.g. 'mycompany.wildixin.com') _(minLen=1)_
  - `extension` — string **(required)** — User extension / SIP address on PBX _(minLen=1; maxLen=45)_
  - `phone` — string **(required)** — Mobile number with country code, digits only (MDN-E164) _(minLen=5; maxLen=20)_
  - `email` — string **(required)** — User email address (eSIM QR code is sent to this address) _(minLen=3)_
  - `firstName` — string — User first name
  - `lastName` — string — User last name
  - `userPassword` — string **(required)** — PBX SIP password for the extension (used to register the eSIM to the PBX) _(minLen=1)_
  - `bundle` — string — Valid eSIM bundle/plan SKUs (SUBSCRIBER.TARIFF products) _(enum: `PLAN-VC-MSG-2G`, `PLAN-VC-MSG-4G`, `PLAN-VC-MSG-10G`, `PLAN-VC-MSG-20G`, `PLAN-VC-MSG-UNLTD`, `PLAN-VC-MSG-BKGND`)_
- **Response 200** (`ProvisionEsimSubscriberResponseContent`)
  - `status` — string **(required)** _(enum: `PROVISIONED`, `ALREADY_PROVISIONED`)_
  - `companyId` — string **(required)** — Wildix company ID
  - `uid` — string **(required)** — Unique identifier of the user in the WMS Network (7-digit numeric, 1,000,000–9,999,999) _(pattern=^[0-9]{7}$)_
  - `extension` — string **(required)** — User extension
  - `phone` — string **(required)** — Mobile number (MDN-E164)
  - `subUID` — string **(required)** — eSIM subscriber UID (needed for future updates/deletes)
  - `iccid` — string **(required)** — ICCID of the provisioned eSIM
  - `activationCode` — string — LPA activation code string for eSIM installation
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `GET` `/v1/esim/subscriber/qrcode`

- operationId: `GetEsimQrCode`
- **Parameters**
  - `companyId` (query) — string — Wildix company ID. Optional when using PBX token (resolved from authorizer).
  - `uid` (query) — string **(required)** — Stable primary identifier of the subscriber to get the QR code for _(pattern=^[0-9]{7}$)_
- **Response 200** (`GetEsimQrCodeResponseContent`)
  - `companyId` — string **(required)** — Wildix company ID
  - `uid` — string **(required)** — Stable primary identifier of the subscriber _(pattern=^[0-9]{7}$)_
  - `extension` — string — User extension on PBX (current value)
  - `iccid` — string **(required)** — ICCID of the eSIM
  - `activationCode` — string **(required)** — LPA activation code string for eSIM installation (e.g. LPA1:$smdp.example.com$code)
  - `phone` — string — Mobile number (E.164 digits only)
- Errors: `400`, `403`, `404`, `408`, `409`, `500`, `503`

#### `POST` `/v1/esim/subscriber/qrcode/refresh`

- operationId: `RefreshEsimQrCode`
- **Request body** (`application/json` — `RefreshEsimQrCodeRequestContent`) **(required)**
  - `companyId` — string — Wildix company ID. Optional when using PBX token (resolved from authorizer).
  - `extension` — string **(required)** — User extension / SIP address on PBX _(minLen=1; maxLen=45)_
- **Response 200** (`RefreshEsimQrCodeResponseContent`)
  - `companyId` — string **(required)** — Wildix company ID
  - `extension` — string **(required)** — User extension on PBX
  - `iccid` — string **(required)** — ICCID of the eSIM
  - `activationCode` — string **(required)** — Regenerated LPA activation code string for eSIM installation
  - `phone` — string — Mobile number (E.164 digits only)
- Errors: `400`, `403`, `404`, `408`, `409`, `500`, `503`

#### `POST` `/v1/esim/subscriber/terminate`

- operationId: `TerminateEsimSubscriber`
- **Request body** (`application/json` — `TerminateEsimSubscriberRequestContent`) **(required)**
  - `companyId` — string — Wildix company ID. Optional when using PBX token (resolved from authorizer).
  - `uid` — string **(required)** — Stable primary identifier of the subscriber to terminate _(pattern=^[0-9]{7}$)_
- **Response 200** (`TerminateEsimSubscriberResponseContent`)
  - `status` — string **(required)** _(enum: `TERMINATED`)_
  - `companyId` — string **(required)** — Wildix company ID
  - `uid` — string **(required)** — Stable primary identifier of the terminated subscriber _(pattern=^[0-9]{7}$)_
  - `extension` — string — User extension at time of termination (from DynamoDB)
  - `subUID` — string — eSIM subscriber UID
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `PATCH` `/v1/esim/subscriber/{extension}`

- operationId: `UpdateEsimSubscriber`
- **Parameters**
  - `extension` (path) — string **(required)** — New extension / SIP address. Updates the SIP-ADDRESS and the DynamoDB extension attribute. _(minLen=1; maxLen=45)_
- **Request body** (`application/json` — `UpdateEsimSubscriberRequestContent`)
  - `companyId` — string — Wildix company ID. Optional when using PBX token (resolved from authorizer).
  - `email` — string — New email address
  - `firstName` — string — New first name
  - `lastName` — string — New last name
  - `phone` — string — New mobile number with country code, digits only (MDN-E164)
  - `userPassword` — string — New PBX SIP password
  - `bundle` — string — Valid eSIM bundle/plan SKUs (SUBSCRIBER.TARIFF products) _(enum: `PLAN-VC-MSG-2G`, `PLAN-VC-MSG-4G`, `PLAN-VC-MSG-10G`, `PLAN-VC-MSG-20G`, `PLAN-VC-MSG-UNLTD`, `PLAN-VC-MSG-BKGND`)_
  - `newExtension` — string — New extension / SIP address. Changes the subscriber's SIP-ADDRESS and migrates the record. _(minLen=1; maxLen=45)_
- **Response 200** (`UpdateEsimSubscriberResponseContent`)
  - `status` — string **(required)** _(enum: `UPDATED`)_
  - `companyId` — string **(required)** — Wildix company ID
  - `uid` — string **(required)** — Stable primary identifier of the updated subscriber _(pattern=^[0-9]{7}$)_
  - `updatedFields` — array **(required)** — List of fields that were updated
    - _array of_ `string`
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `GET` `/v1/esim/subscribers`

- operationId: `ListEsimSubscribers`
- **Parameters**
  - `companyId` (query) — string — Wildix company ID. Optional when using PBX token (resolved from authorizer).
  - `limit` (query) — number — Maximum number of subscribers to return. If omitted, returns all. _(min=1; max=200)_
  - `offset` (query) — number — Number of subscribers to skip (default 0) _(min=0)_
- **Response 200** (`ListEsimSubscribersResponseContent`)
  - `companyId` — string **(required)** — Wildix company ID
  - `subscribers` — array **(required)** — List of provisioned subscribers
    - _array of_ `SubscriberItem`
      - `extension` — string **(required)** — User extension / SIP address on PBX
      - `phone` — string — Mobile number (E.164 digits only)
      - `email` — string — User email address
      - `iccid` — string — ICCID of the eSIM
      - `subUID` — string — eSIM subscriber UID
      - `serial` — string — PBX serial number
      - `bundle` — string — Bundle/plan SKU
      - `firstName` — string — User first name
      - `lastName` — string — User last name
      - `status` — string — eSIM status (e.g. PROVISIONED, ACTIVE)
  - `total` — number **(required)** — Total number of subscribers for this company
  - `limit` — number **(required)** — Maximum number of subscribers returned
  - `offset` — number **(required)** — Number of subscribers skipped
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `POST` `/v1/esim/transforms/sync`

- operationId: `SyncEsimTransforms`
- **Request body** (`application/json` — `SyncEsimTransformsRequestContent`) **(required)**
  - `companyId` — string — Wildix company ID. Optional when using PBX token (resolved from authorizer).
  - `transforms` — array **(required)** — List of desired extension-to-E.164 mappings (full snapshot)
    - _array of_ `TransformEntry`
      - `extension` — string **(required)** — PBX extension / short code _(minLen=1; maxLen=45)_
      - `e164` — string **(required)** — E.164 number (digits only, no +) _(minLen=5; maxLen=20)_
- **Response 200** (`SyncEsimTransformsResponseContent`)
  - `companyId` — string **(required)** — Wildix company ID
  - `added` — number **(required)** — Number of transforms added
  - `updated` — number **(required)** — Number of transforms updated
  - `deleted` — number **(required)** — Number of transforms deleted
  - `errors` — array — List of per-transform errors (if any)
    - _array of_ `TransformError`
      - `action` — string — Action attempted: add, update, or delete
      - `extension` — string — Extension that failed
      - `error` — string — Error message from the eSIM provider
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `POST` `/v1/numbers/ordering/order`

- operationId: `CreateNumbersOrder`
- **Request body** (`application/json` — `CreateNumbersOrderRequestContent`) **(required)**
  - `companyId` — string **(required)**
  - `requestId` — string **(required)**
  - `customerOrderId` — string **(required)**
  - `webhookUrl` — string **(required)** — URL where ORDER.STATUS is posted. For GB, DE, CH, ES, IT, AT and LU orders, COMPLETE or PARTIAL ORDER.STATUS also carries registeredAddress, the address the numbers are registered at, with street, houseNumber, postalCode, city, building and country each present only when known; its wording or building may differ from the requested address. FAILED ORDER.STATUS and US or CA orders carry no registeredAddress. ORDER.STATUS for a test order (zip '77777') carries no registeredAddress.
  - `webhookToken` — string **(required)**
  - `data` — OrderSearchCriteria **(required)** — Search criteria for phone number ordering. US and CA: at least one of city, state, zip, or areaCode must be provided; CA does not use zip (see zip). GB, DE, CH, ES, IT, AT and LU: city and state are not used, nor zip except as the test switch (see zip); numbers are selected by areaCode, which LU does not need (see areaCode).
    - `country` — string **(required)** _(default=US)_
    - `state` — string
    - `quantity` — number **(required)** — Numbers to order. US and CA: 1 to 1000; GB, CH, ES and IT: 1 to 9. DE, AT and LU: the total count of numbers, given as main numbers with extensions (each hundred is one number followed by 00 to 99, each ten one number followed by 0 to 9, a remainder of 2 to 9 one number followed by 0 up to the remainder less 1, a remainder of 1 a plain number), so 125 gives 4 main numbers and 125 numbers in ORDER.STATUS phoneNumbers; above 300, or a count needing more than 9 main numbers (91 to 99, for example), is refused with VALIDATION_ERROR, as is a quantity above the limit of any other country. _(min=1; max=1000)_
    - `city` — string
    - `zip` — string — ZIP code, used for US orders only. A CA order ignores it and is refused with CA_ZIP_NOT_SUPPORTED when it has no city or state. '77777' switches an order of any country to test mode: nothing is ordered from the carrier; the order still passes the same field check (a GB, DE, CH, ES, IT, AT or LU order with a missing or wrong field gets 400 VALIDATION_ERROR), and an order in one of those countries also passes the same address check as a live order and gets the same refusals; one ORDER.STATUS with made-up numbers is posted to webhookUrl, once and without retries, before the 200 answer with orderStatus COMPLETE and testMode true. For GB, DE, CH, ES, IT, AT and LU never put the end customer's postal code here; it goes in endCustomer.address.postalCode. _(pattern=^[A-Za-z0-9\-]{1,10}$)_
    - `areaCode` — string — Requested area code for number selection. US and CA: a NANP NPA (3 digits, first digit 2-9); a leading '+' or country/trunk code '1' is accepted and stripped server-side. GB, DE, CH, ES, IT and AT: the national area code, digits only, without the country code: 1 to 5 digits, after an optional trunk 0 for GB, DE, CH and AT, which is stripped (033203 and 33203 are the same); IT keeps its leading 0 (for example 02), and a code sent without it gets it back (2 is 02); a code of zeros is refused. GB also accepts 330 and 333 (0330 and 0333) for UK-wide numbers; any other GB code starting with 3 is refused with VALIDATION_ERROR. LU has no area codes: omit it or send 0. _(pattern=^(\+?1?[2-9][0-9]{2}|0?[0-9]{1,5})$)_
    - `endCustomer` — OrderEndCustomer — The company the numbers are ordered for, as the carrier registers it. For GB, DE, CH, ES, IT, AT and LU the name and the address street, postalCode and city are required, the house number also for DE, CH, ES, IT, AT and LU, registrationNumber also for ES, province also for IT and ES. The field check is server-side and the VALIDATION_ERROR message names the first missing member. Before any number is reserved, the carrier's address register is checked at the supplied postal code; an address it cannot confirm there, or one it rejects with its own reason, is refused with 400 VALIDATION_ERROR naming endCustomer.address. When several records share the postal code, a record is selected if street names its building or houseNumber matches its house number, ignoring case and spaces. If no record matches, 400 VALIDATION_ERROR names endCustomer.address and lists up to 10 building names, or house numbers when the records have no building names. If the register does not answer in time, the order gets 503 SUPPLIER_ERROR and no numbers are reserved; retry with the same customerOrderId. If the register holds the address as one record, the numbers are registered at that record, which may be worded differently from the requested address (see webhookUrl).
      - `name` — string
      - `registrationNumber` — string — Company registration number. Required for ES (CIF/NIF, for example B12345678); spaces, dots and dashes are removed. Not sent to the supplier for the other countries.
      - `address` — OrderEndCustomerAddress
        - `street` — string — Street name (for example 'Via Roma'). A house number written here is used only when houseNumber is absent. For a building with a name, put the name in street (for example 'Unit 24, Albert Dock').
        - `houseNumber` — string — House number (for example '12', '12a', '35-37'; IT also '5 bis'). Required for DE, CH, ES, IT, AT and LU unless the street ends with it. When given it wins: a house number at the end of street is dropped, a road number ('Strada Statale 36', 'Carretera N-340') stays. A street that still holds two numbers ('Via Roma 3 bis 7') is refused with VALIDATION_ERROR naming endCustomer.address.street; a date in the name ('Via 20 Settembre', 'Piazza 2 Giugno 1946') stays.
        - `postalCode` — string — Required for GB, DE, CH, ES, IT, AT and LU orders. Use the building's exact postal code: the carrier's address register is searched at that postal code first, and an address it does not hold there is refused.
        - `city` — string
        - `province` — string — Province code. Required for IT and ES. IT: 2 letters (for example 'MI'). ES: the ISO 3166-2:ES province code (for example 'M', 'B', 'PM'); 'IB' is also accepted for the Balearic Islands.
- **Response 200** (`CreateNumbersOrderResponseContent`)
  - `status` — string **(required)**
  - `supplierOrderId` — string
  - `requestId` — string
  - `customerOrderId` — string
  - `orderStatus` — string
  - `message` — string
  - `testMode` — boolean
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `GET` `/v1/s2s/instagram/accounts` 🆕

Returns the Instagram professional accounts a company can send Instagram direct messages from.

- operationId: `ListInstagramAccounts`
- **Parameters**
  - `companyId` (query) — string **(required)** _(minLen=1)_
- **Response 200** (`ListInstagramAccountsResponseContent`)
  - `type` — string **(required)** _(default=RESULT)_
  - `success` — boolean **(required)**
  - `timestamp` — number **(required)**
  - `result` — InstagramAccountsResult **(required)**
    - `companyId` — string **(required)**
    - `accounts` — array _(default=[])_
      - _array of_ `InstagramAccount`
        - `id` — string **(required)**
        - `name` — string **(required)** — The account's name, entered when the account is bound; an empty string for an account bound without one.
        - `url` — string **(required)** — The account's public URL; an empty string when none was entered.
        - `channel` — string **(required)**
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `POST` `/v1/s2s/instagram/send` 🆕

Sends an Instagram direct message from one of the company's Instagram accounts to a person who wrote to it. Only a reply is possible, within 24 hours of the person's last message; after that the request is refused with MessagingWindowClosedError. Text and file go out as separate messages, the first failure stops the rest, and a repeat sends again; an error with messageIds lists the parts the supplier confirmed, and a part whose answer timed out may have been delivered, so a caller must not retry automatically.

- operationId: `SendInstagramMessage`
- **Request body** (`application/json` — `SendInstagramMessageRequestContent`) **(required)**
  - `companyId` — string **(required)** _(minLen=1)_
  - `from` — string **(required)** — The account to send from, an Instagram account id ListInstagramAccounts returns. It must be bound to this company. A String and not a PhoneNumber: an Instagram account id is an opaque Meta identifier and is never normalised the way a number is. _(minLen=1)_
  - `to` — string **(required)** — The recipient, an Instagram Scoped ID, meaningful only together with that account. A String and not a PhoneNumber: an IGSID is an opaque Meta identifier and is never normalised the way a number is. _(minLen=1)_
  - `message` — string — The text of the message, at most 1000 characters. A request must carry a message, media, or both. _(maxLen=1000)_
  - `extension` — string — The extension of the operator sending the message. Recorded on the message detail record, so that a message can be reported per user; nothing is sent with it.
  - `userId` — string — The x-bees user sending the message. Recorded on the message detail record as channel metadata; nothing is sent with it, and it takes no part in resolving an attachment. _(minLen=12; maxLen=12)_
  - `channelId` — string — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
  - `messageId` — string _(minLen=32; maxLen=32)_
  - `media` — array — The storage file id to attach, at most one: an Instagram message carries one media item. Requires channelId and messageId, which are what resolve the file in conversation storage; without them the request is rejected. _(maxItems=1)_
    - _array of_ `string`
  - `suggestions` — array — Quick replies shown under the message, at most 13. Shown in the Instagram app only. _(maxItems=13)_
    - _array of_ `InstagramSuggestion`
      - `label` — string **(required)** — What the person sees on the button, at most 20 characters. _(minLen=1; maxLen=20)_
      - `postbackdata` — string **(required)** — Returned on the next inbound message when the button is pressed, as postback. _(minLen=1)_
- **Response 200** (`SendInstagramMessageResponseContent`)
  - `type` — string **(required)** _(default=RESULT)_
  - `success` — boolean **(required)**
  - `timestamp` — number **(required)**
  - `result` — InstagramSendResult **(required)** — What the send produced.
    - `from` — string **(required)** — The account the message was sent from, an Instagram account id, echoed from the request.
    - `to` — string **(required)** — The recipient, an Instagram Scoped ID, echoed from the request.
    - `messageId` — string **(required)** — The correlation key of the first message, the one a delivery status carries.
    - `messageIds` — array **(required)** — Every message the request produced, in the order they were sent.
      - _array of_ `string`
    - `simulated` — boolean — True when the request was recorded but nothing was sent to the supplier.
- Errors: `400`, `403`, `404`, `408`, `409`, `500`, `502`, `503`

#### `POST` `/v1/s2s/media` 🆕

Prepares the upload of a file for the sends of the company named in the body, for WDA Campaigns only; any other client answers 403. The file is posted to upload.url within 5 minutes exactly as UploadMediaA2S describes, and its mediaId goes in `media` of SendWhatsAppTemplate for that company.

- operationId: `UploadMedia`
- **Request body** (`application/json` — `UploadMediaRequestContent`) **(required)**
  - `fileName` — string **(required)** — The file's name, shown to the recipient of a document. _(minLen=1; maxLen=256)_
  - `contentType` — string **(required)** — image/jpeg, image/png, video/mp4, video/3gpp or application/pdf; another type answers 400. Each send also checks the type against what it takes, such as the format of a template's media header.
  - `size` — number **(required)** — The file's exact size in bytes: at most 5 MiB for an image, 16 MiB for a video and 100 MiB for a document; a size out of range answers 400.
  - `company` — string **(required)** — The company the file is uploaded for; only its sends can use the file. _(pattern=^[A-Za-z0-9_-]+$)_
- **Response 200** (`UploadMediaResponseContent`)
  - `mediaId` — string **(required)** — The id to send in `media` of a send once the file is uploaded.
  - `upload` — MediaUploadForm **(required)** — The upload form for the file, valid for 5 minutes.
    - `url` — string **(required)** — Where the multipart form is posted.
    - `fields` — MediaUploadFields **(required)**
      - _map of_ `string`
  - `expiresAt` — string **(required)** — When the uploaded file is no longer kept, 90 days from now. _(format=date-time)_
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `GET` `/v1/s2s/media/{mediaId}` 🆕

Returns a file a company uploaded, with a link to view it for one hour; for WDA Campaigns only, any other client answers 403. An id that is not an upload of the company, was never uploaded or is past its 90 days answers 404.

- operationId: `GetMedia`
- **Parameters**
  - `mediaId` (path) — string **(required)** — The mediaId the upload returned.
  - `companyId` (query) — string **(required)** — The company the file was uploaded for; without it the request answers 400.
- **Response 200** (`GetMediaResponseContent`)
  - `mediaId` — string **(required)**
  - `fileName` — string **(required)**
  - `contentType` — string **(required)**
  - `url` — string **(required)** — A link to view the file, valid until expiresAt.
  - `expiresAt` — string **(required)** — When url stops working, one hour after this answer. _(format=date-time)_
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `GET` `/v1/s2s/messenger/pages`

Returns the Facebook pages a company can send Messenger messages from.

- operationId: `ListMessengerPages`
- **Parameters**
  - `companyId` (query) — string **(required)** _(minLen=1)_
- **Response 200** (`ListMessengerPagesResponseContent`)
  - `type` — string **(required)** _(default=RESULT)_
  - `success` — boolean **(required)**
  - `timestamp` — number **(required)**
  - `result` — MessengerPagesResult **(required)**
    - `companyId` — string **(required)**
    - `pages` — array _(default=[])_
      - _array of_ `MessengerPage`
        - `id` — string **(required)**
        - `name` — string **(required)**
        - `url` — string **(required)**
        - `channel` — string **(required)**
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `POST` `/v1/s2s/messenger/send`

Sends a Facebook Messenger message from one of the company's pages to a person who wrote to it. Only a reply is possible: free-form for 24 hours from the person's last message, then HUMAN_AGENT tagged for 7 days, and the tag is applied for the caller.

- operationId: `SendMessengerMessage`
- **Request body** (`application/json` — `SendMessengerMessageRequestContent`) **(required)**
  - `companyId` — string **(required)** _(minLen=1)_
  - `from` — string **(required)** — The page to send from, a Facebook Page ID. It must be bound to this company. A String and not a PhoneNumber, which this member name carries on the other send routes: a Page ID is an opaque Meta identifier and is never normalised the way a number is. _(minLen=1)_
  - `to` — string **(required)** — The recipient, a Page Scoped ID, meaningful only together with that page. A String and not a PhoneNumber, which this member name carries on the other send routes: a PSID is an opaque Meta identifier and is never normalised the way a number is. _(minLen=1)_
  - `message` — string — The text of the message. A request must carry a message, media, or both. _(maxLen=2000)_
  - `extension` — string — The extension of the operator sending the message. Recorded on the message detail record, so that a message can be reported per user; nothing is sent with it.
  - `userId` — string — The x-bees user sending the message. Recorded on the message detail record as channel metadata; nothing is sent with it, and it takes no part in resolving an attachment. _(minLen=12; maxLen=12)_
  - `channelId` — string — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
  - `messageId` — string _(minLen=32; maxLen=32)_
  - `media` — array — Storage file ids to attach, at most ten. Each becomes a message of its own. Requires channelId and messageId, which are what resolve the files in conversation storage; without them the request is rejected. _(maxItems=10)_
    - _array of_ `string`
  - `suggestions` — array — Buttons shown under the message. A quick reply by default, or whatever action the entry names, including the Marketing Messages opt-in request.
    - _array of_ `MessengerSuggestion`
      - `action` — string — What CM.com does when the button is pressed: Reply, Dial, Login, Logout, ViewProduct (in beta) or optin, which is the Marketing Messages opt-in request and is the one action spelled in lower case. Matched without regard to case, and an action outside this list is rejected. Omit it for a quick reply, which is what every button was before this member existed. _(minLen=1)_
      - `label` — string — What the person sees on the button. At most 20 characters, except on an optin, where it is the request being answered and may run to 65. Required for Reply, Dial and optin; a Login and a Logout show no text. _(minLen=1; maxLen=65)_
      - `postbackdata` — string — Returned on the next inbound message when the button is pressed, as postbackData. Required for a Reply, which is the only action that comes back to us as an inbound. _(minLen=1)_
      - `optin` — any — The opt-in request. Required when the action is optin, and meaningless otherwise.
  - `tag` — string — A Meta message tag. Omit it and HUMAN_AGENT is applied when the conversation needs one.
- **Response 200** (`SendMessengerMessageResponseContent`)
  - `type` — string **(required)** _(default=RESULT)_
  - `success` — boolean **(required)**
  - `timestamp` — number **(required)**
  - `result` — MessengerSendResult **(required)** — What the send produced.
    - `from` — string **(required)** — The page the message was sent from, a Facebook Page ID, echoed from the request. A String and not a PhoneNumber, which this member name carries on the other send routes: a Page ID is an opaque Meta identifier and is never normalised the way a number is.
    - `to` — string **(required)** — The recipient, a Page Scoped ID, echoed from the request and meaningful only together with that page. A String and not a PhoneNumber, which this member name carries on the other send routes: a PSID is an opaque Meta identifier and is never normalised the way a number is.
    - `messageId` — string **(required)** — The correlation key of the first message, the one a delivery status carries.
    - `messageIds` — array **(required)** — Every message the request produced, in the order they were sent.
      - _array of_ `string`
    - `windowState` — string **(required)** — The conversation state the message was sent under, OPEN or HUMAN_AGENT.
    - `tag` — string — The tag actually applied, whether it was given or supplied for the caller.
    - `simulated` — boolean — True when the request was recorded but nothing was sent to the supplier.
- Errors: `400`, `403`, `404`, `408`, `409`, `500`, `502`, `503`

#### `GET` `/v1/s2s/rcs/brands`

Returns the RCS brands a company can send from.

- operationId: `ListRcsBrands`
- **Parameters**
  - `companyId` (query) — string **(required)** _(minLen=1)_
- **Response 200** (`ListRcsBrandsResponseContent`)
  - `type` — string **(required)** _(default=RESULT)_
  - `success` — boolean **(required)**
  - `timestamp` — number **(required)**
  - `result` — RcsBrandsResult **(required)**
    - `companyId` — string **(required)**
    - `brands` — array _(default=[])_
      - _array of_ `RcsBrand`
        - `id` — string **(required)**
        - `name` — string **(required)** — The brand's display name, as the people it writes to see it. Entered when the brand is bound; equal to id for a brand bound without one.
        - `channel` — string **(required)**
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `POST` `/v1/s2s/rcs/send`

Sends an RCS message from one of the company's brands to a phone number. There is no reply window: the person does not have to have written first.

- operationId: `SendRcsMessage`
- **Request body** (`application/json` — `SendRcsMessageRequestContent`) **(required)**
  - `companyId` — string **(required)** _(minLen=1)_
  - `from` — string **(required)** — The brand to send from, an id ListRcsBrands returns. It must be bound to this company. A String and not a PhoneNumber: a brand id is a name and is never normalised the way a number is. _(minLen=1)_
  - `to` — string **(required)** — The recipient's phone number in E.164. _(pattern=^\+[0-9]{10,14}$)_
  - `message` — string — The text of the message. A request must carry a message, media, or both. _(maxLen=2048)_
  - `extension` — string — The extension of the operator sending the message. Recorded on the message detail record, so that a message can be reported per user; nothing is sent with it.
  - `userId` — string — The x-bees user sending the message. Recorded on the message detail record as channel metadata; nothing is sent with it, and it takes no part in resolving an attachment. _(minLen=12; maxLen=12)_
  - `channelId` — string — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
  - `messageId` — string _(minLen=32; maxLen=32)_
  - `media` — array — Storage file ids to attach, at most ten. Each becomes a message of its own. Requires channelId and messageId, which are what resolve the files in conversation storage; without them the request is rejected. _(maxItems=10)_
    - _array of_ `string`
  - `suggestions` — array — Suggested replies shown under the message, at most eleven. _(maxItems=11)_
    - _array of_ `RcsSuggestion`
      - `label` — string **(required)** — What the person sees on the button. _(minLen=1; maxLen=25)_
      - `postbackdata` — string **(required)** — Returned on the next inbound message when the button is pressed, as postback. _(minLen=1)_
- **Response 200** (`SendRcsMessageResponseContent`)
  - `type` — string **(required)** _(default=RESULT)_
  - `success` — boolean **(required)**
  - `timestamp` — number **(required)**
  - `result` — RcsSendResult **(required)** — What the send produced.
    - `from` — string **(required)** — The brand the message was sent from, echoed from the request.
    - `to` — string **(required)** — The recipient, echoed from the request. _(pattern=^\+[0-9]{10,14}$)_
    - `messageId` — string **(required)** — The correlation key of the first message, the one a delivery status carries.
    - `messageIds` — array **(required)** — Every message the request produced, in the order they were sent.
      - _array of_ `string`
    - `simulated` — boolean — True when the request was recorded but nothing was sent to the supplier.
- Errors: `400`, `403`, `404`, `408`, `500`, `502`, `503`

#### `POST` `/v1/s2s/sms`

- operationId: `SendSms`
- **Request body** (`application/json` — `SendSmsRequestContent`) **(required)**
  - `from` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
  - `to` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
  - `pbx` — string **(required)**
  - `company` — string **(required)**
  - `message` — string **(required)**
  - `extension` — string **(required)**
  - `media` — array
    - _array of_ `string`
  - `userId` — string _(minLen=12; maxLen=12)_
  - `channelId` — string — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
  - `messageId` — string _(minLen=32; maxLen=32)_
- **Response 200** (`SendSmsResponseContent`)
  - `type` — string
  - `success` — boolean
  - `status` — string
  - `id` — array
    - _array of_ `string`
  - `company` — string
  - `data` — SendSmsOutputData
    - `from` — string _(pattern=^\+[0-9]{10,14}$)_
    - `to` — string _(pattern=^\+[0-9]{10,14}$)_
    - `message` — string
    - `pbx` — string
    - `extension` — string
- Errors: `400`, `403`, `404`, `408`, `503`

#### `GET` `/v1/s2s/sms/history`

- operationId: `GetSmsHistory`
- **Parameters**
  - `from` (query) — string _(pattern=^\+[0-9]{10,14}$)_
  - `to` (query) — string _(pattern=^\+[0-9]{10,14}$)_
  - `companyId` (query) — string
- **Response 200** (`GetSmsHistoryResponseContent`)
  - `type` — string
  - `result` — array
    - _array of_ `GetSmsHistoryRecord`
      - `from` — string
      - `to` — string
      - `messageId` — string
      - `messageText` — string
      - `time` — number
- Errors: `400`, `403`, `404`, `408`, `503`

#### `GET` `/v1/s2s/sms/numbers`

- operationId: `ListSmsNumbers`
- **Parameters**
  - `companyId` (query) — string **(required)**
- **Response 200** (`ListSmsNumbersResponseContent`)
  - `type` — string **(required)** _(default=RESULT)_
  - `success` — boolean **(required)**
  - `timestamp` — number **(required)**
  - `result` — SmsNumbersResult **(required)**
    - `companyId` — string **(required)**
    - `numbers` — array _(default=[])_
      - _array of_ `string`
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `POST` `/v1/s2s/whatsapp`

- operationId: `SendWhatsAppMessage`
- **Request body** (`application/json` — `SendWhatsAppMessageRequestContent`) **(required)**
  - `from` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
  - `to` — string **(required)** — A WhatsApp user: a phone number, or the Business-Scoped User ID (BSUID, `<ISO country code>.<up to 128 letters and digits>`) Meta sends instead of the number for a user with a username. Classound and x-bees keep a BSUID in Meta's spelling, such as `TR.3189549211436051`, and never change its letter case; x-bees finds a user by a BSUID regardless of letter case. Authentication templates cannot be sent to a BSUID. _(pattern=^(\+[0-9]{10,14}|[A-Za-z]{2}\.[A-Za-z0-9]{1,128})$)_
  - `pbx` — string **(required)**
  - `company` — string **(required)**
  - `message` — string **(required)**
  - `extension` — string **(required)**
  - `media` — array
    - _array of_ `string`
  - `userId` — string _(minLen=12; maxLen=12)_
  - `channelId` — string — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
  - `messageId` — string _(minLen=32; maxLen=32)_
- **Response 200** (`SendWhatsAppMessageResponseContent`)
  - `type` — string _(default=RESULT)_
  - `success` — boolean
  - `company` — string
  - `status` — string _(default=RECEIVED)_
  - `id` — array
    - _array of_ `string`
  - `data` — SendWhatsAppMessageData
    - `from` — string _(pattern=^\+[0-9]{10,14}$)_
    - `to` — string — A WhatsApp user: a phone number, or the Business-Scoped User ID (BSUID, `<ISO country code>.<up to 128 letters and digits>`) Meta sends instead of the number for a user with a username. Classound and x-bees keep a BSUID in Meta's spelling, such as `TR.3189549211436051`, and never change its letter case; x-bees finds a user by a BSUID regardless of letter case. Authentication templates cannot be sent to a BSUID. _(pattern=^(\+[0-9]{10,14}|[A-Za-z]{2}\.[A-Za-z0-9]{1,128})$)_
    - `pbx` — string
    - `company` — string
    - `message` — string
    - `extension` — string
    - `media` — array
      - _array of_ `string`
    - `userId` — string _(minLen=12; maxLen=12)_
    - `channelId` — string — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
    - `messageId` — string _(minLen=32; maxLen=32)_
- Errors: `400`, `403`, `404`, `408`, `503`

#### `GET` `/v1/s2s/whatsapp/history`

- operationId: `GetWhatsAppHistory`
- **Parameters**
  - `from` (query) — string — A WhatsApp user: a phone number, or the Business-Scoped User ID (BSUID, `<ISO country code>.<up to 128 letters and digits>`) Meta sends instead of the number for a user with a username. Classound and x-bees keep a BSUID in Meta's spelling, such as `TR.3189549211436051`, and never change its letter case; x-bees finds a user by a BSUID regardless of letter case. Authentication templates cannot be sent to a BSUID. _(pattern=^(\+[0-9]{10,14}|[A-Za-z]{2}\.[A-Za-z0-9]{1,128})$)_
  - `to` (query) — string — A WhatsApp user: a phone number, or the Business-Scoped User ID (BSUID, `<ISO country code>.<up to 128 letters and digits>`) Meta sends instead of the number for a user with a username. Classound and x-bees keep a BSUID in Meta's spelling, such as `TR.3189549211436051`, and never change its letter case; x-bees finds a user by a BSUID regardless of letter case. Authentication templates cannot be sent to a BSUID. _(pattern=^(\+[0-9]{10,14}|[A-Za-z]{2}\.[A-Za-z0-9]{1,128})$)_
  - `companyId` (query) — string
- **Response 200** (`GetWhatsAppHistoryResponseContent`)
  - `type` — string
  - `result` — array
    - _array of_ `GetWhatsAppHistoryRecord`
      - `from` — string
      - `to` — string
      - `messageId` — string
      - `messageText` — string
      - `time` — number
- Errors: `400`, `403`, `404`, `408`, `503`

#### `POST` `/v1/s2s/whatsapp/interactive`

- operationId: `SendWhatsAppInteractiveMessage`
- **Request body** (`application/json` — `SendWhatsAppInteractiveMessageRequestContent`) **(required)**
  - `from` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
  - `to` — string **(required)** — A WhatsApp user: a phone number, or the Business-Scoped User ID (BSUID, `<ISO country code>.<up to 128 letters and digits>`) Meta sends instead of the number for a user with a username. Classound and x-bees keep a BSUID in Meta's spelling, such as `TR.3189549211436051`, and never change its letter case; x-bees finds a user by a BSUID regardless of letter case. Authentication templates cannot be sent to a BSUID. _(pattern=^(\+[0-9]{10,14}|[A-Za-z]{2}\.[A-Za-z0-9]{1,128})$)_
  - `pbx` — string **(required)**
  - `company` — string **(required)**
  - `message` — InteractiveMessage **(required)**
    - `type` — string **(required)** _(enum: `list`, `button`)_
    - `header` — InteractiveHeader
      - `type` — string **(required)** _(enum: `text`, `image`, `document`, `video`)_
      - `text` — string
      - `image` — InteractiveMedia
        - `id` — string **(required)**
        - `link` — string **(required)**
        - `filename` — string
      - `video` — InteractiveMedia
        - `id` — string **(required)**
        - `link` — string **(required)**
        - `filename` — string
      - `document` — InteractiveMedia
        - `id` — string **(required)**
        - `link` — string **(required)**
        - `filename` — string
    - `body` — InteractiveBody **(required)**
      - `text` — string **(required)**
    - `footer` — InteractiveFooter
      - `text` — string **(required)**
    - `action` — InteractiveAction **(required)**
      - `buttons` — array
        - _array of_ `InteractiveButton`
          - `type` — string **(required)** _(enum: `reply`)_
          - `reply` — InteractiveButtonReply **(required)**
            - `id` — string **(required)**
            - `title` — string **(required)** _(maxLen=20)_
      - `sections` — array
        - _array of_ `InteractiveSection`
          - `title` — string **(required)**
          - `rows` — array **(required)**
            - _array of_ `InteractiveRow`
              - _(nesting depth limit — see `InteractiveRow` in the Schemas appendix)_
  - `extension` — string **(required)**
  - `userId` — string _(minLen=12; maxLen=12)_
  - `channelId` — string — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
  - `messageId` — string _(minLen=32; maxLen=32)_
- **Response 200** (`SendWhatsAppInteractiveMessageResponseContent`)
  - `type` — string _(default=RESULT)_
  - `success` — boolean
  - `company` — string
  - `status` — string _(default=RECEIVED)_
  - `id` — array
    - _array of_ `string`
  - `data` — SendWhatsAppInteractiveMessageData
    - `from` — string _(pattern=^\+[0-9]{10,14}$)_
    - `to` — string — A WhatsApp user: a phone number, or the Business-Scoped User ID (BSUID, `<ISO country code>.<up to 128 letters and digits>`) Meta sends instead of the number for a user with a username. Classound and x-bees keep a BSUID in Meta's spelling, such as `TR.3189549211436051`, and never change its letter case; x-bees finds a user by a BSUID regardless of letter case. Authentication templates cannot be sent to a BSUID. _(pattern=^(\+[0-9]{10,14}|[A-Za-z]{2}\.[A-Za-z0-9]{1,128})$)_
    - `pbx` — string
    - `company` — string
    - `message` — InteractiveMessage
      - `type` — string **(required)** _(enum: `list`, `button`)_
      - `header` — InteractiveHeader
        - `type` — string **(required)** _(enum: `text`, `image`, `document`, `video`)_
        - `text` — string
        - `image` — InteractiveMedia
          - `id` — string **(required)**
          - `link` — string **(required)**
          - `filename` — string
        - `video` — InteractiveMedia
          - `id` — string **(required)**
          - `link` — string **(required)**
          - `filename` — string
        - `document` — InteractiveMedia
          - `id` — string **(required)**
          - `link` — string **(required)**
          - `filename` — string
      - `body` — InteractiveBody **(required)**
        - `text` — string **(required)**
      - `footer` — InteractiveFooter
        - `text` — string **(required)**
      - `action` — InteractiveAction **(required)**
        - `buttons` — array
          - _array of_ `InteractiveButton`
            - `type` — string **(required)** _(enum: `reply`)_
            - `reply` — InteractiveButtonReply **(required)**
              - _(nesting depth limit — see `InteractiveButtonReply` in the Schemas appendix)_
        - `sections` — array
          - _array of_ `InteractiveSection`
            - `title` — string **(required)**
            - `rows` — array **(required)**
              - _(nesting depth limit — see `InteractiveRow` in the Schemas appendix)_
    - `extension` — string
- Errors: `400`, `403`, `404`, `408`, `503`

#### `GET` `/v1/s2s/whatsapp/numbers`

- operationId: `ListWhatsAppNumbers`
- **Parameters**
  - `companyId` (query) — string **(required)**
- **Response 200** (`ListWhatsAppNumbersResponseContent`)
  - `type` — string **(required)** _(default=RESULT)_
  - `success` — boolean **(required)**
  - `timestamp` — number **(required)**
  - `result` — WhatsAppNumbersResult **(required)**
    - `companyId` — string **(required)**
    - `numbers` — array _(default=[])_
      - _array of_ `string`
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `GET` `/v1/s2s/whatsapp/senders`

Lists the company's WhatsApp senders with Meta's limits on each, for WDA Campaigns. `limits` is null when the supplier did not answer; Meta's figures are up to 15 minutes old, `daily` is counted at the call.

- operationId: `ListWhatsAppSenders`
- **Parameters**
  - `companyId` (query) — string **(required)** — The company whose senders to list.
- **Response 200** (`ListWhatsAppSendersResponseContent`)
  - `type` — string **(required)** _(default=WHATSAPP.NUMBERS)_
  - `success` — boolean **(required)**
  - `data` — array **(required)**
    - _array of_ `WhatsAppSender`
      - `number` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
      - `displayName` — string — The sender's verified name at Meta; null when its limits are null.
      - `limits` — WhatsAppSenderLimits — Meta's limits on one WhatsApp sender; a member is null when the supplier does not give it.
        - `messagingTier` — string — Meta's messaging tier, such as TIER_250, TIER_2K, TIER_10K or TIER_100K.
        - `dailyUniqueLimit` — number — The number of distinct recipients the tier allows per 24 hours.
        - `qualityRating` — string — Meta's quality rating of the sender, such as GREEN, YELLOW or RED.
        - `throughputLevel` — string — Meta's throughput level, STANDARD or HIGH.
        - `messagesPerSecond` — number — The messages per second the throughput level allows.
        - `healthStatus` — string — Meta's overall health of the sender, such as AVAILABLE, LIMITED or BLOCKED.
        - `daily` — WhatsAppDailyLimit — Template sends of the sender's company today (UTC), against its Meta limit. Meta counts distinct recipients in a rolling 24 hours: this count is a pre-check, and Meta can still refuse a send.
          - `limit` — number — The highest Meta limit among the company's numbers; null when one of them has none.
          - `remaining` — number — How many more template sends the company has today; null when there is no limit.
          - `nextFreeAt` — string — Midnight UTC, when the count resets; null when nothing was sent today. _(format=date-time)_
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `GET` `/v1/s2s/whatsapp/templates`

Lists the WhatsApp templates of a number in every status. For WDA Campaigns, which must give companyId, each template also carries statusReason, parameterFormat and parameters, and a number that is not the company's answers 404.

- operationId: `ListWhatsAppTemplates`
- **Parameters**
  - `did` (query) — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
  - `companyId` (query) — string — The company the number must belong to; required from WDA Campaigns, ignored from any other caller.
- **Response 200** (`ListWhatsAppTemplatesResponseContent`)
  - `type` — string **(required)** _(default=WHATSAPP.TEMPLATES)_
  - `success` — boolean **(required)**
  - `did` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
  - `data` — array **(required)**
    - _array of_ `Template`
      - `name` — string **(required)**
      - `parameterFormat` — string _(enum: `NAMED`, `POSITIONAL`)_
      - `components` — array **(required)**
        - _array of_ `Component`
          - `type` — string **(required)** _(enum: `HEADER`, `BODY`, `FOOTER`, `BUTTONS`)_
          - `format` — string _(enum: `TEXT`, `IMAGE`, `DOCUMENT`, `VIDEO`)_
          - `text` — string
          - `example` — ComponentExample
            - `headerHandle` — array
              - _array of_ `string`
            - `bodyTextNamedParams` — array
              - _(nesting depth limit — see `BodyTextNamedParam` in the Schemas appendix)_
          - `buttons` — array
            - _array of_ `Button`
              - _(nesting depth limit — see `Button` in the Schemas appendix)_
      - `language` — string **(required)**
      - `status` — string **(required)** — Meta's template statuses, as the supplier passes them on. _(enum: `APPROVED`, `PENDING`, `PAUSED`, `REJECTED`, `IN_APPEAL`, `DISABLED`, `PENDING_DELETION`, `DELETED`, `LIMIT_EXCEEDED`, `ARCHIVED`)_
      - `category` — string **(required)** _(enum: `MARKETING`, `UTILITY`, `AUTHENTICATION`)_
      - `subCategory` — string
      - `id` — string **(required)**
      - `statusReason` — string — Why Meta rejected or limited the template. Only for WDA Campaigns.
      - `parameters` — TemplateParameterNames
        - `header` — array **(required)** — The placeholder names of the TEXT header; empty when the header holds none or is not text.
          - _array of_ `string`
        - `body` — array **(required)**
          - _array of_ `string`
- Errors: `400`, `403`, `404`, `408`, `500`, `503`

#### `POST` `/v1/s2s/whatsapp/templates`

Sends one approved WhatsApp template to one recipient. With campaignId and clientMessageId, a clientMessageId is sent at most once per company for at least 8 days; a repeat answers 200 with `duplicate` and the first message id.

- operationId: `SendWhatsAppTemplate`
- **Request body** (`application/json` — `SendWhatsAppTemplateRequestContent`) **(required)**
  - `to` — string **(required)** — A WhatsApp user: a phone number, or the Business-Scoped User ID (BSUID, `<ISO country code>.<up to 128 letters and digits>`) Meta sends instead of the number for a user with a username. Classound and x-bees keep a BSUID in Meta's spelling, such as `TR.3189549211436051`, and never change its letter case; x-bees finds a user by a BSUID regardless of letter case. Authentication templates cannot be sent to a BSUID. _(pattern=^(\+[0-9]{10,14}|[A-Za-z]{2}\.[A-Za-z0-9]{1,128})$)_
  - `company` — string **(required)**
  - `pbx` — string **(required)**
  - `extension` — string **(required)**
  - `from` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
  - `channelId` — string
  - `messageId` — string
  - `userId` — string _(minLen=12; maxLen=12)_
  - `media` — array — The file for the template's media header, at most one id: a mediaId from UploadMedia or UploadMediaA2S of the body's company, whose sender must be that company's number, or a conversation storage file id, which also needs channelId and messageId. Omit it to send the media sample that was approved with the template. A file that is not uploaded, not the company's, not of the header's type or size, or sent with a template whose header takes no file answers 400 before anything is sent.
    - _array of_ `string`
  - `template` — TemplateWithParameters **(required)**
    - `name` — string **(required)**
    - `parameters` — array
      - _array of_ `TemplateParameter`
        - `name` — string **(required)**
        - `value` — string **(required)**
  - `campaignId` — string — The campaign of this message; only from WDA Campaigns, always with clientMessageId. Status events and replies carry it back. _(minLen=1; maxLen=64)_
  - `clientMessageId` — string — The caller's id of this message, unique within the company. A repeat from another number answers 409. _(minLen=1; maxLen=128)_
- **Response 200** (`SendWhatsAppTemplateResponseContent`)
  - `type` — string **(required)** _(default=RESULT)_
  - `success` — boolean **(required)**
  - `status` — string — Absent on a duplicate.
  - `id` — string **(required)** — The message id; on a duplicate, the first message's id.
  - `company` — string — Absent on a duplicate.
  - `data` — SendWhatsAppTemplateData
    - `from` — string _(pattern=^\+[0-9]{10,14}$)_
    - `to` — string — A WhatsApp user: a phone number, or the Business-Scoped User ID (BSUID, `<ISO country code>.<up to 128 letters and digits>`) Meta sends instead of the number for a user with a username. Classound and x-bees keep a BSUID in Meta's spelling, such as `TR.3189549211436051`, and never change its letter case; x-bees finds a user by a BSUID regardless of letter case. Authentication templates cannot be sent to a BSUID. _(pattern=^(\+[0-9]{10,14}|[A-Za-z]{2}\.[A-Za-z0-9]{1,128})$)_
    - `template` — TemplateWithParameters
      - `name` — string **(required)**
      - `parameters` — array
        - _array of_ `TemplateParameter`
          - `name` — string **(required)**
          - `value` — string **(required)**
    - `pbx` — string
    - `extension` — string
  - `duplicate` — boolean — True when this clientMessageId was already sent; `id` is the first message.
- Errors: `400`, `403`, `404`, `408`, `409`, `429`, `500`, `503`

### Schemas appendix — Classound API

<details><summary>154 component schemas</summary>

**`BodyTextNamedParam`**

- `paramName` — string **(required)**
- `example` — string **(required)**

**`BroadcastParams`**

- _map of_ `string`

**`BroadcastRecipient`**

- `to` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
- `params` — BroadcastParams
  - _map of_ `string`

**`BroadcastRejectedErrorResponseContent`**

- `type` — string **(required)** _(default=BROADCAST.REJECTED)_
- `success` — boolean _(default=False)_
- `error` — string
- `batchId` — string

**`BroadcastRejection`**

- `to` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
- `reason` — string **(required)** — Why this recipient was rejected (e.g. params do not match the template).

**`BroadcastTemplate`**

- `name` — string **(required)**

**`Button`**

- `type` — string **(required)** _(enum: `QUICK_REPLY`, `URL`, `PHONE_NUMBER`, `OTP`, `MPM`, `CATALOG`, `FLOW`, `VOICE_CALL`, `APP`)_
- `text` — string **(required)** _(maxLen=1024)_
- `flowId` — number
- `flowAction` — string
- `navigateScreen` — string

**`ButtonType`**

- string _(enum: `QUICK_REPLY`, `URL`, `PHONE_NUMBER`, `OTP`, `MPM`, `CATALOG`, `FLOW`, `VOICE_CALL`, `APP`)_

**`CampaignSendConflictErrorResponseContent`**

_An earlier request already took this clientMessageId; nothing was sent now._

- `type` — string **(required)** _(enum: `send-in-progress`, `send-outcome-unknown`, `client-message-id-conflict`)_
- `description` — string

**`CampaignSendConflictType`**

- string _(enum: `send-in-progress`, `send-outcome-unknown`, `client-message-id-conflict`)_

**`CleanupEsimOrderRequestContent`**

- `orderId` — string **(required)** — Order ID returned from POST /esim/order (base64-encoded key) _(minLen=1)_

**`CleanupEsimOrderResponseContent`**

- `status` — string **(required)** _(enum: `CLEANED`)_
- `orderId` — string **(required)** — Order ID that was cleaned up
- `simsReleased` — number **(required)**
- `steps` — CleanupStepsMap **(required)** — Map of cleanup step names to their result status (e.g. 'move_to_bookin' -> 'success')
  - _map of_ `string`

**`CleanupStepsMap`**

_Map of cleanup step names to their result status (e.g. 'move_to_bookin' -> 'success')_

- _map of_ `string`

**`Component`**

- `type` — string **(required)** _(enum: `HEADER`, `BODY`, `FOOTER`, `BUTTONS`)_
- `format` — string _(enum: `TEXT`, `IMAGE`, `DOCUMENT`, `VIDEO`)_
- `text` — string
- `example` — ComponentExample
  - `headerHandle` — array
    - _array of_ `string`
  - `bodyTextNamedParams` — array
    - _array of_ `BodyTextNamedParam`
      - `paramName` — string **(required)**
      - `example` — string **(required)**
- `buttons` — array
  - _array of_ `Button`
    - `type` — string **(required)** _(enum: `QUICK_REPLY`, `URL`, `PHONE_NUMBER`, `OTP`, `MPM`, `CATALOG`, `FLOW`, `VOICE_CALL`, `APP`)_
    - `text` — string **(required)** _(maxLen=1024)_
    - `flowId` — number
    - `flowAction` — string
    - `navigateScreen` — string

**`ComponentExample`**

- `headerHandle` — array
  - _array of_ `string`
- `bodyTextNamedParams` — array
  - _array of_ `BodyTextNamedParam`
    - `paramName` — string **(required)**
    - `example` — string **(required)**

**`ComponentFormat`**

- string _(enum: `TEXT`, `IMAGE`, `DOCUMENT`, `VIDEO`)_

**`ComponentType`**

- string _(enum: `HEADER`, `BODY`, `FOOTER`, `BUTTONS`)_

**`CreateEsimOrderRequestContent`**

- `partnerId` — string **(required)** — Wildix partner ID _(minLen=1)_
- `partnerName` — string **(required)** — Partner display name (used for reseller creation) _(minLen=1)_
- `companyId` — string **(required)** — Wildix company ID _(minLen=1)_
- `partnerSapId` — string **(required)** — Dealer SAP_ID (the Salesforce Case 'SAP ID'). The reseller is resolved and reused by this stable id instead of a name-derived alias. Always present on the Case; a self/direct partner sends partnerSapId equal to companyId. _(minLen=1)_
- `companyName` — string **(required)** — Company display name (used for group creation) _(minLen=1)_
- `countryCode` — string **(required)** — ISO 3166-1 alpha-2 country code (e.g. IT, DE, US) _(pattern=^[A-Z]{2}$; minLen=2; maxLen=2)_
- `quantity` — number **(required)** — Number of eSIMs to reserve _(min=1; max=1000)_
- `requestId` — string **(required)** — Unique request ID from Salesforce for idempotency tracking _(minLen=1; maxLen=100)_
- `partnerEmail` — string — Partner contact email (optional, used for reseller creation)
- `bundle` — string **(required)** — Valid eSIM bundle/plan SKUs (SUBSCRIBER.TARIFF products) _(enum: `PLAN-VC-MSG-2G`, `PLAN-VC-MSG-4G`, `PLAN-VC-MSG-10G`, `PLAN-VC-MSG-20G`, `PLAN-VC-MSG-UNLTD`, `PLAN-VC-MSG-BKGND`)_
- `homeLocations` — array **(required)** — List of ISO 3166-1 alpha-2 country codes for the Reseller/Group Home Location. At least one country required. Allows the reseller to serve subscribers across multiple countries. _(minItems=1)_
  - _array of_ `string`
- `partnerAddress` — string **(required)** — Partner billing address line 1 _(minLen=1)_
- `partnerPostCode` — string **(required)** — Partner billing postal/zip code _(minLen=1)_
- `partnerContactNumber` — string **(required)** — Partner contact phone number (E.164 digits only, no +) _(pattern=^[0-9]+$)_
- `partnerAddress2` — string — Partner billing address line 2 (optional)
- `partnerTown` — string — Partner billing town/city (optional)
- `partnerCounty` — string — Partner billing county/state (optional)
- `partnerDescription` — string — Reseller description (optional) _(minLen=3; maxLen=100)_

**`CreateEsimOrderResponseContent`**

- `status` — string **(required)** _(enum: `SUCCESS`, `PROCESSING`, `COMPLETED`, `FAILED`, `STALE`)_
- `orderId` — string **(required)** — Internal order tracking ID (UUID)
- `requestId` — string **(required)**
- `partnerId` — string **(required)**
- `companyId` — string **(required)**
- `countryCode` — string **(required)**
- `quantity` — number **(required)** — Number of eSIMs allocated in this order (equals requested quantity)
- `totalReserved` — number **(required)** — Total SIMs currently in ALLOCATED state for this company across all orders
- `bundle` — string — Valid eSIM bundle/plan SKUs (SUBSCRIBER.TARIFF products) _(enum: `PLAN-VC-MSG-2G`, `PLAN-VC-MSG-4G`, `PLAN-VC-MSG-10G`, `PLAN-VC-MSG-20G`, `PLAN-VC-MSG-UNLTD`, `PLAN-VC-MSG-BKGND`)_

**`CreateEsimPartnerRequestContent`**

- `partnerId` — string **(required)** _(minLen=1)_
- `partnerName` — string **(required)** _(minLen=1)_
- `companyId` — string **(required)** _(minLen=1)_
- `partnerSapId` — string **(required)** _(pattern=^.*\S.*$; minLen=1)_
- `companyName` — string **(required)** _(minLen=1)_
- `countryCode` — string **(required)** _(pattern=^[A-Za-z]{2}$; minLen=2; maxLen=2)_
- `quantity` — number **(required)** _(min=1; max=1000)_
- `requestId` — string **(required)** _(minLen=1; maxLen=100)_
- `partnerEmail` — string
- `bundle` — string **(required)** — Valid eSIM bundle/plan SKUs (SUBSCRIBER.TARIFF products) _(enum: `PLAN-VC-MSG-2G`, `PLAN-VC-MSG-4G`, `PLAN-VC-MSG-10G`, `PLAN-VC-MSG-20G`, `PLAN-VC-MSG-UNLTD`, `PLAN-VC-MSG-BKGND`)_
- `homeLocations` — array **(required)** _(minItems=1)_
  - _array of_ `string`
- `partnerAddress` — string **(required)** _(minLen=3; maxLen=50)_
- `partnerPostCode` — string **(required)** _(minLen=1)_
- `partnerContactNumber` — string **(required)** _(pattern=^[0-9]+$; minLen=7)_
- `partnerAddress2` — string
- `partnerTown` — string
- `partnerCounty` — string
- `partnerDescription` — string _(minLen=3; maxLen=100)_

**`CreateEsimPartnerResponseContent`**

- `status` — string **(required)** _(enum: `READY`, `PROVISIONING`)_
- `ready` — boolean **(required)** — True after the customer group exists under the reseller and the eSIM order can be submitted.
- `orderCreated` — boolean **(required)** — Always false. Partner creation never creates an eSIM order or reserves a SIM.
- `errorCode` — string — Neutral machine-readable state returned while reseller billing setup is still in progress.
- `message` — string — Neutral operator-facing message. Upstream vendor details are never returned.

**`CreateNumbersOrderRequestContent`**

- `companyId` — string **(required)**
- `requestId` — string **(required)**
- `customerOrderId` — string **(required)**
- `webhookUrl` — string **(required)** — URL where ORDER.STATUS is posted. For GB, DE, CH, ES, IT, AT and LU orders, COMPLETE or PARTIAL ORDER.STATUS also carries registeredAddress, the address the numbers are registered at, with street, houseNumber, postalCode, city, building and country each present only when known; its wording or building may differ from the requested address. FAILED ORDER.STATUS and US or CA orders carry no registeredAddress. ORDER.STATUS for a test order (zip '77777') carries no registeredAddress.
- `webhookToken` — string **(required)**
- `data` — OrderSearchCriteria **(required)** — Search criteria for phone number ordering. US and CA: at least one of city, state, zip, or areaCode must be provided; CA does not use zip (see zip). GB, DE, CH, ES, IT, AT and LU: city and state are not used, nor zip except as the test switch (see zip); numbers are selected by areaCode, which LU does not need (see areaCode).
  - `country` — string **(required)** _(default=US)_
  - `state` — string
  - `quantity` — number **(required)** — Numbers to order. US and CA: 1 to 1000; GB, CH, ES and IT: 1 to 9. DE, AT and LU: the total count of numbers, given as main numbers with extensions (each hundred is one number followed by 00 to 99, each ten one number followed by 0 to 9, a remainder of 2 to 9 one number followed by 0 up to the remainder less 1, a remainder of 1 a plain number), so 125 gives 4 main numbers and 125 numbers in ORDER.STATUS phoneNumbers; above 300, or a count needing more than 9 main numbers (91 to 99, for example), is refused with VALIDATION_ERROR, as is a quantity above the limit of any other country. _(min=1; max=1000)_
  - `city` — string
  - `zip` — string — ZIP code, used for US orders only. A CA order ignores it and is refused with CA_ZIP_NOT_SUPPORTED when it has no city or state. '77777' switches an order of any country to test mode: nothing is ordered from the carrier; the order still passes the same field check (a GB, DE, CH, ES, IT, AT or LU order with a missing or wrong field gets 400 VALIDATION_ERROR), and an order in one of those countries also passes the same address check as a live order and gets the same refusals; one ORDER.STATUS with made-up numbers is posted to webhookUrl, once and without retries, before the 200 answer with orderStatus COMPLETE and testMode true. For GB, DE, CH, ES, IT, AT and LU never put the end customer's postal code here; it goes in endCustomer.address.postalCode. _(pattern=^[A-Za-z0-9\-]{1,10}$)_
  - `areaCode` — string — Requested area code for number selection. US and CA: a NANP NPA (3 digits, first digit 2-9); a leading '+' or country/trunk code '1' is accepted and stripped server-side. GB, DE, CH, ES, IT and AT: the national area code, digits only, without the country code: 1 to 5 digits, after an optional trunk 0 for GB, DE, CH and AT, which is stripped (033203 and 33203 are the same); IT keeps its leading 0 (for example 02), and a code sent without it gets it back (2 is 02); a code of zeros is refused. GB also accepts 330 and 333 (0330 and 0333) for UK-wide numbers; any other GB code starting with 3 is refused with VALIDATION_ERROR. LU has no area codes: omit it or send 0. _(pattern=^(\+?1?[2-9][0-9]{2}|0?[0-9]{1,5})$)_
  - `endCustomer` — OrderEndCustomer — The company the numbers are ordered for, as the carrier registers it. For GB, DE, CH, ES, IT, AT and LU the name and the address street, postalCode and city are required, the house number also for DE, CH, ES, IT, AT and LU, registrationNumber also for ES, province also for IT and ES. The field check is server-side and the VALIDATION_ERROR message names the first missing member. Before any number is reserved, the carrier's address register is checked at the supplied postal code; an address it cannot confirm there, or one it rejects with its own reason, is refused with 400 VALIDATION_ERROR naming endCustomer.address. When several records share the postal code, a record is selected if street names its building or houseNumber matches its house number, ignoring case and spaces. If no record matches, 400 VALIDATION_ERROR names endCustomer.address and lists up to 10 building names, or house numbers when the records have no building names. If the register does not answer in time, the order gets 503 SUPPLIER_ERROR and no numbers are reserved; retry with the same customerOrderId. If the register holds the address as one record, the numbers are registered at that record, which may be worded differently from the requested address (see webhookUrl).
    - `name` — string
    - `registrationNumber` — string — Company registration number. Required for ES (CIF/NIF, for example B12345678); spaces, dots and dashes are removed. Not sent to the supplier for the other countries.
    - `address` — OrderEndCustomerAddress
      - `street` — string — Street name (for example 'Via Roma'). A house number written here is used only when houseNumber is absent. For a building with a name, put the name in street (for example 'Unit 24, Albert Dock').
      - `houseNumber` — string — House number (for example '12', '12a', '35-37'; IT also '5 bis'). Required for DE, CH, ES, IT, AT and LU unless the street ends with it. When given it wins: a house number at the end of street is dropped, a road number ('Strada Statale 36', 'Carretera N-340') stays. A street that still holds two numbers ('Via Roma 3 bis 7') is refused with VALIDATION_ERROR naming endCustomer.address.street; a date in the name ('Via 20 Settembre', 'Piazza 2 Giugno 1946') stays.
      - `postalCode` — string — Required for GB, DE, CH, ES, IT, AT and LU orders. Use the building's exact postal code: the carrier's address register is searched at that postal code first, and an address it does not hold there is refused.
      - `city` — string
      - `province` — string — Province code. Required for IT and ES. IT: 2 letters (for example 'MI'). ES: the ISO 3166-2:ES province code (for example 'M', 'B', 'PM'); 'IB' is also accepted for the Balearic Islands.

**`CreateNumbersOrderResponseContent`**

- `status` — string **(required)**
- `supplierOrderId` — string
- `requestId` — string
- `customerOrderId` — string
- `orderStatus` — string
- `message` — string
- `testMode` — boolean

**`DeleteEsimEndpointResponseContent`**

- `status` — string **(required)** — Deletion status
- `companyId` — string **(required)** — Wildix company ID
- `serial` — string **(required)** — PBX serial number that was deleted

**`EsimBundleCount`**

_SIM count breakdown per bundle/plan_

- `bundle` — string **(required)** — Valid eSIM bundle/plan SKUs (SUBSCRIBER.TARIFF products) _(enum: `PLAN-VC-MSG-2G`, `PLAN-VC-MSG-4G`, `PLAN-VC-MSG-10G`, `PLAN-VC-MSG-20G`, `PLAN-VC-MSG-UNLTD`, `PLAN-VC-MSG-BKGND`)_
- `available` — number **(required)** — SIMs available for provisioning in this bundle
- `active` — number **(required)** — SIMs actively provisioned in this bundle

**`EsimBundleSku`**

_Valid eSIM bundle/plan SKUs (SUBSCRIBER.TARIFF products)_

- string _(enum: `PLAN-VC-MSG-2G`, `PLAN-VC-MSG-4G`, `PLAN-VC-MSG-10G`, `PLAN-VC-MSG-20G`, `PLAN-VC-MSG-UNLTD`, `PLAN-VC-MSG-BKGND`)_

**`EsimCleanupStatus`**

- string _(enum: `CLEANED`)_

**`EsimConflictErrorResponseContent`**

- `message` — string **(required)**
- `errorCode` — string

**`EsimOrderErrorResponseContent`**

- `requestId` — string
- `message` — string **(required)**
- `errorCode` — string

**`EsimOrderResult`**

_The order result payload carried by GetEsimOrderStatus on COMPLETED. Mirrors the CreateEsimOrder success body (which cannot be reused directly: an @output structure may not be embedded as a member)._

- `status` — string **(required)** _(enum: `SUCCESS`, `PROCESSING`, `COMPLETED`, `FAILED`, `STALE`)_
- `orderId` — string **(required)** — Internal order tracking ID (UUID)
- `requestId` — string **(required)**
- `partnerId` — string **(required)**
- `companyId` — string **(required)**
- `countryCode` — string **(required)**
- `quantity` — number **(required)** — Number of eSIMs allocated in this order
- `totalReserved` — number **(required)** — Total SIMs currently in ALLOCATED state for this company across all orders
- `bundle` — string — Valid eSIM bundle/plan SKUs (SUBSCRIBER.TARIFF products) _(enum: `PLAN-VC-MSG-2G`, `PLAN-VC-MSG-4G`, `PLAN-VC-MSG-10G`, `PLAN-VC-MSG-20G`, `PLAN-VC-MSG-UNLTD`, `PLAN-VC-MSG-BKGND`)_

**`EsimOrderStatus`**

- string _(enum: `SUCCESS`, `PROCESSING`, `COMPLETED`, `FAILED`, `STALE`)_

**`EsimPartnerCreationInternalErrorResponseContent`**

- `status` — string
- `requestId` — string
- `message` — string **(required)**
- `errorCode` — string
- `details` — string

**`EsimPartnerCreationStatus`**

- string _(enum: `READY`, `PROVISIONING`)_

**`EsimPartnerCreationUpstreamErrorResponseContent`**

- `status` — string
- `requestId` — string
- `message` — string **(required)**
- `errorCode` — string
- `details` — string

**`EsimProvisionStatus`**

- string _(enum: `PROVISIONED`, `ALREADY_PROVISIONED`)_

**`EsimTerminateStatus`**

- string _(enum: `TERMINATED`)_

**`EsimUpdateStatus`**

- string _(enum: `UPDATED`)_

**`GatewayTimeoutExceptionResponseContent`**

- `type` — string _(default=gateway-timeout)_
- `description` — string _(default=Connection error occurred)_

**`GetEsimOrderStatusResponseContent`**

- `orderId` — string **(required)** — Internal order tracking ID
- `status` — string **(required)** _(enum: `SUCCESS`, `PROCESSING`, `COMPLETED`, `FAILED`, `STALE`)_
- `ageSeconds` — number **(required)** — Seconds since the order was last updated
- `response` — EsimOrderResult — The order result payload carried by GetEsimOrderStatus on COMPLETED. Mirrors the CreateEsimOrder success body (which cannot be reused directly: an @output structure may not be embedded as a member).
  - `status` — string **(required)** _(enum: `SUCCESS`, `PROCESSING`, `COMPLETED`, `FAILED`, `STALE`)_
  - `orderId` — string **(required)** — Internal order tracking ID (UUID)
  - `requestId` — string **(required)**
  - `partnerId` — string **(required)**
  - `companyId` — string **(required)**
  - `countryCode` — string **(required)**
  - `quantity` — number **(required)** — Number of eSIMs allocated in this order
  - `totalReserved` — number **(required)** — Total SIMs currently in ALLOCATED state for this company across all orders
  - `bundle` — string — Valid eSIM bundle/plan SKUs (SUBSCRIBER.TARIFF products) _(enum: `PLAN-VC-MSG-2G`, `PLAN-VC-MSG-4G`, `PLAN-VC-MSG-10G`, `PLAN-VC-MSG-20G`, `PLAN-VC-MSG-UNLTD`, `PLAN-VC-MSG-BKGND`)_
- `error` — string — Failure message; present only when status is FAILED.
- `errorCode` — string — Failure code; present only when status is FAILED.

**`GetEsimPartnerResponseContent`**

- `partnerId` — string **(required)** — Echo of the requested partnerId.
- `partnerName` — string **(required)** — Canonical partner display name as stored in the eSIM platform.
- `partnerAddress` — string — Billing address line 1.
- `partnerPostCode` — string — Billing postal/ZIP code.
- `partnerContactNumber` — string — E.164 contact number (digits only as stored in the eSIM platform).
- `partnerAddress2` — string — Billing address line 2 (optional).
- `partnerTown` — string — Billing town/city (optional).
- `partnerCounty` — string — Billing county/state (optional).
- `country` — string — ISO 3166-1 alpha-3 country code. Note: the eSIM platform returns alpha-3 on read; CreateEsimOrderInput.countryCode is alpha-2.
- `homeLocations` — array — List of ISO 3166-1 alpha-3 country codes the reseller is provisioned for.
  - _array of_ `string`

**`GetEsimQrCodeResponseContent`**

- `companyId` — string **(required)** — Wildix company ID
- `uid` — string **(required)** — Stable primary identifier of the subscriber _(pattern=^[0-9]{7}$)_
- `extension` — string — User extension on PBX (current value)
- `iccid` — string **(required)** — ICCID of the eSIM
- `activationCode` — string **(required)** — LPA activation code string for eSIM installation (e.g. LPA1:$smdp.example.com$code)
- `phone` — string — Mobile number (E.164 digits only)

**`GetEsimStatusResponseContent`**

- `companyId` — string **(required)** — Wildix company ID
- `uid` — string **(required)** — Stable primary identifier of the subscriber _(pattern=^[0-9]{7}$)_
- `extension` — string — User extension on PBX (current value)
- `phone` — string — Mobile number (E.164 digits only)
- `iccid` — string — ICCID of the eSIM
- `esimStatus` — string **(required)** — eSIM status (e.g. INSTALLED, AVAILABLE, RELEASED, ERROR)
- `subUID` — string — eSIM subscriber UID

**`GetMediaResponseContent`**

- `mediaId` — string **(required)**
- `fileName` — string **(required)**
- `contentType` — string **(required)**
- `url` — string **(required)** — A link to view the file, valid until expiresAt.
- `expiresAt` — string **(required)** — When url stops working, one hour after this answer. _(format=date-time)_

**`GetSmsHistoryRecord`**

- `from` — string
- `to` — string
- `messageId` — string
- `messageText` — string
- `time` — number

**`GetSmsHistoryResponseContent`**

- `type` — string
- `result` — array
  - _array of_ `GetSmsHistoryRecord`
    - `from` — string
    - `to` — string
    - `messageId` — string
    - `messageText` — string
    - `time` — number

**`GetWhatsAppHistoryRecord`**

- `from` — string
- `to` — string
- `messageId` — string
- `messageText` — string
- `time` — number

**`GetWhatsAppHistoryResponseContent`**

- `type` — string
- `result` — array
  - _array of_ `GetWhatsAppHistoryRecord`
    - `from` — string
    - `to` — string
    - `messageId` — string
    - `messageText` — string
    - `time` — number

**`HeaderType`**

- string _(enum: `text`, `image`, `document`, `video`)_

**`InstagramAccount`**

_One Instagram professional account a company can send from. id is the Instagram account id, 4 to 32 decimal digits; channel is always "instagram"._

- `id` — string **(required)**
- `name` — string **(required)** — The account's name, entered when the account is bound; an empty string for an account bound without one.
- `url` — string **(required)** — The account's public URL; an empty string when none was entered.
- `channel` — string **(required)**

**`InstagramAccountsResult`**

- `companyId` — string **(required)**
- `accounts` — array _(default=[])_
  - _array of_ `InstagramAccount`
    - `id` — string **(required)**
    - `name` — string **(required)** — The account's name, entered when the account is bound; an empty string for an account bound without one.
    - `url` — string **(required)** — The account's public URL; an empty string when none was entered.
    - `channel` — string **(required)**

**`InstagramSendResult`**

_What the send produced._

- `from` — string **(required)** — The account the message was sent from, an Instagram account id, echoed from the request.
- `to` — string **(required)** — The recipient, an Instagram Scoped ID, echoed from the request.
- `messageId` — string **(required)** — The correlation key of the first message, the one a delivery status carries.
- `messageIds` — array **(required)** — Every message the request produced, in the order they were sent.
  - _array of_ `string`
- `simulated` — boolean — True when the request was recorded but nothing was sent to the supplier.

**`InstagramSuggestion`**

_One quick reply under an Instagram message._

- `label` — string **(required)** — What the person sees on the button, at most 20 characters. _(minLen=1; maxLen=20)_
- `postbackdata` — string **(required)** — Returned on the next inbound message when the button is pressed, as postback. _(minLen=1)_

**`InteractiveAction`**

- `buttons` — array
  - _array of_ `InteractiveButton`
    - `type` — string **(required)** _(enum: `reply`)_
    - `reply` — InteractiveButtonReply **(required)**
      - `id` — string **(required)**
      - `title` — string **(required)** _(maxLen=20)_
- `sections` — array
  - _array of_ `InteractiveSection`
    - `title` — string **(required)**
    - `rows` — array **(required)**
      - _array of_ `InteractiveRow`
        - _(nesting depth limit — see `InteractiveRow` in the Schemas appendix)_

**`InteractiveBody`**

- `text` — string **(required)**

**`InteractiveButton`**

- `type` — string **(required)** _(enum: `reply`)_
- `reply` — InteractiveButtonReply **(required)**
  - `id` — string **(required)**
  - `title` — string **(required)** _(maxLen=20)_

**`InteractiveButtonReply`**

- `id` — string **(required)**
- `title` — string **(required)** _(maxLen=20)_

**`InteractiveButtonType`**

- string _(enum: `reply`)_

**`InteractiveContentType`**

- string _(enum: `list`, `button`)_

**`InteractiveFooter`**

- `text` — string **(required)**

**`InteractiveHeader`**

- `type` — string **(required)** _(enum: `text`, `image`, `document`, `video`)_
- `text` — string
- `image` — InteractiveMedia
  - `id` — string **(required)**
  - `link` — string **(required)**
  - `filename` — string
- `video` — InteractiveMedia
  - `id` — string **(required)**
  - `link` — string **(required)**
  - `filename` — string
- `document` — InteractiveMedia
  - `id` — string **(required)**
  - `link` — string **(required)**
  - `filename` — string

**`InteractiveMedia`**

- `id` — string **(required)**
- `link` — string **(required)**
- `filename` — string

**`InteractiveMessage`**

- `type` — string **(required)** _(enum: `list`, `button`)_
- `header` — InteractiveHeader
  - `type` — string **(required)** _(enum: `text`, `image`, `document`, `video`)_
  - `text` — string
  - `image` — InteractiveMedia
    - `id` — string **(required)**
    - `link` — string **(required)**
    - `filename` — string
  - `video` — InteractiveMedia
    - `id` — string **(required)**
    - `link` — string **(required)**
    - `filename` — string
  - `document` — InteractiveMedia
    - `id` — string **(required)**
    - `link` — string **(required)**
    - `filename` — string
- `body` — InteractiveBody **(required)**
  - `text` — string **(required)**
- `footer` — InteractiveFooter
  - `text` — string **(required)**
- `action` — InteractiveAction **(required)**
  - `buttons` — array
    - _array of_ `InteractiveButton`
      - `type` — string **(required)** _(enum: `reply`)_
      - `reply` — InteractiveButtonReply **(required)**
        - _(nesting depth limit — see `InteractiveButtonReply` in the Schemas appendix)_
  - `sections` — array
    - _array of_ `InteractiveSection`
      - `title` — string **(required)**
      - `rows` — array **(required)**
        - _(nesting depth limit — see `InteractiveRow` in the Schemas appendix)_

**`InteractiveRow`**

- `id` — string **(required)**
- `title` — string **(required)**
- `description` — string

**`InteractiveSection`**

- `title` — string **(required)**
- `rows` — array **(required)**
  - _array of_ `InteractiveRow`
    - `id` — string **(required)**
    - `title` — string **(required)**
    - `description` — string

**`InternalErrorResponseContent`**

- `type` — string **(required)** _(default=internal-error)_
- `description` — string **(required)**
- `messageIds` — array — The messages the supplier confirmed before the request failed, when the request was one that could produce several, such as a Messenger or Instagram send of text and files. A message whose answer timed out is not listed and may still have been delivered.
  - _array of_ `string`
- `reason` — string — Why a campaign template send answered 500. _(enum: `header-media-unavailable`)_

**`InternalServerExceptionResponseContent`**

- `type` — string _(default=internal-server-error)_
- `description` — string _(default=Unknown error occured)_

**`ListEsimBundlesResponseContent`**

- `bundles` — array **(required)** — SIM count breakdown per bundle/plan
  - _array of_ `EsimBundleCount`
    - `bundle` — string **(required)** — Valid eSIM bundle/plan SKUs (SUBSCRIBER.TARIFF products) _(enum: `PLAN-VC-MSG-2G`, `PLAN-VC-MSG-4G`, `PLAN-VC-MSG-10G`, `PLAN-VC-MSG-20G`, `PLAN-VC-MSG-UNLTD`, `PLAN-VC-MSG-BKGND`)_
    - `available` — number **(required)** — SIMs available for provisioning in this bundle
    - `active` — number **(required)** — SIMs actively provisioned in this bundle

**`ListEsimSubscribersResponseContent`**

- `companyId` — string **(required)** — Wildix company ID
- `subscribers` — array **(required)** — List of provisioned subscribers
  - _array of_ `SubscriberItem`
    - `extension` — string **(required)** — User extension / SIP address on PBX
    - `phone` — string — Mobile number (E.164 digits only)
    - `email` — string — User email address
    - `iccid` — string — ICCID of the eSIM
    - `subUID` — string — eSIM subscriber UID
    - `serial` — string — PBX serial number
    - `bundle` — string — Bundle/plan SKU
    - `firstName` — string — User first name
    - `lastName` — string — User last name
    - `status` — string — eSIM status (e.g. PROVISIONED, ACTIVE)
- `total` — number **(required)** — Total number of subscribers for this company
- `limit` — number **(required)** — Maximum number of subscribers returned
- `offset` — number **(required)** — Number of subscribers skipped

**`ListInstagramAccountsResponseContent`**

- `type` — string **(required)** _(default=RESULT)_
- `success` — boolean **(required)**
- `timestamp` — number **(required)**
- `result` — InstagramAccountsResult **(required)**
  - `companyId` — string **(required)**
  - `accounts` — array _(default=[])_
    - _array of_ `InstagramAccount`
      - `id` — string **(required)**
      - `name` — string **(required)** — The account's name, entered when the account is bound; an empty string for an account bound without one.
      - `url` — string **(required)** — The account's public URL; an empty string when none was entered.
      - `channel` — string **(required)**

**`ListMessengerPagesResponseContent`**

- `type` — string **(required)** _(default=RESULT)_
- `success` — boolean **(required)**
- `timestamp` — number **(required)**
- `result` — MessengerPagesResult **(required)**
  - `companyId` — string **(required)**
  - `pages` — array _(default=[])_
    - _array of_ `MessengerPage`
      - `id` — string **(required)**
      - `name` — string **(required)**
      - `url` — string **(required)**
      - `channel` — string **(required)**

**`ListRcsBrandsResponseContent`**

- `type` — string **(required)** _(default=RESULT)_
- `success` — boolean **(required)**
- `timestamp` — number **(required)**
- `result` — RcsBrandsResult **(required)**
  - `companyId` — string **(required)**
  - `brands` — array _(default=[])_
    - _array of_ `RcsBrand`
      - `id` — string **(required)**
      - `name` — string **(required)** — The brand's display name, as the people it writes to see it. Entered when the brand is bound; equal to id for a brand bound without one.
      - `channel` — string **(required)**

**`ListSmsNumbersResponseContent`**

- `type` — string **(required)** _(default=RESULT)_
- `success` — boolean **(required)**
- `timestamp` — number **(required)**
- `result` — SmsNumbersResult **(required)**
  - `companyId` — string **(required)**
  - `numbers` — array _(default=[])_
    - _array of_ `string`

**`ListWhatsAppNumbersA2SResponseContent`**

- `type` — string **(required)** _(default=WHATSAPP.NUMBERS)_
- `success` — boolean **(required)**
- `data` — array **(required)**
  - _array of_ `WhatsAppSender`
    - `number` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
    - `displayName` — string — The sender's verified name at Meta; null when its limits are null.
    - `limits` — WhatsAppSenderLimits — Meta's limits on one WhatsApp sender; a member is null when the supplier does not give it.
      - `messagingTier` — string — Meta's messaging tier, such as TIER_250, TIER_2K, TIER_10K or TIER_100K.
      - `dailyUniqueLimit` — number — The number of distinct recipients the tier allows per 24 hours.
      - `qualityRating` — string — Meta's quality rating of the sender, such as GREEN, YELLOW or RED.
      - `throughputLevel` — string — Meta's throughput level, STANDARD or HIGH.
      - `messagesPerSecond` — number — The messages per second the throughput level allows.
      - `healthStatus` — string — Meta's overall health of the sender, such as AVAILABLE, LIMITED or BLOCKED.
      - `daily` — WhatsAppDailyLimit — Template sends of the sender's company today (UTC), against its Meta limit. Meta counts distinct recipients in a rolling 24 hours: this count is a pre-check, and Meta can still refuse a send.
        - _(nesting depth limit — see `WhatsAppDailyLimit` in the Schemas appendix)_

**`ListWhatsAppNumbersResponseContent`**

- `type` — string **(required)** _(default=RESULT)_
- `success` — boolean **(required)**
- `timestamp` — number **(required)**
- `result` — WhatsAppNumbersResult **(required)**
  - `companyId` — string **(required)**
  - `numbers` — array _(default=[])_
    - _array of_ `string`

**`ListWhatsAppSendersResponseContent`**

- `type` — string **(required)** _(default=WHATSAPP.NUMBERS)_
- `success` — boolean **(required)**
- `data` — array **(required)**
  - _array of_ `WhatsAppSender`
    - `number` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
    - `displayName` — string — The sender's verified name at Meta; null when its limits are null.
    - `limits` — WhatsAppSenderLimits — Meta's limits on one WhatsApp sender; a member is null when the supplier does not give it.
      - `messagingTier` — string — Meta's messaging tier, such as TIER_250, TIER_2K, TIER_10K or TIER_100K.
      - `dailyUniqueLimit` — number — The number of distinct recipients the tier allows per 24 hours.
      - `qualityRating` — string — Meta's quality rating of the sender, such as GREEN, YELLOW or RED.
      - `throughputLevel` — string — Meta's throughput level, STANDARD or HIGH.
      - `messagesPerSecond` — number — The messages per second the throughput level allows.
      - `healthStatus` — string — Meta's overall health of the sender, such as AVAILABLE, LIMITED or BLOCKED.
      - `daily` — WhatsAppDailyLimit — Template sends of the sender's company today (UTC), against its Meta limit. Meta counts distinct recipients in a rolling 24 hours: this count is a pre-check, and Meta can still refuse a send.
        - _(nesting depth limit — see `WhatsAppDailyLimit` in the Schemas appendix)_

**`ListWhatsAppTemplatesA2SResponseContent`**

- `type` — string **(required)** _(default=WHATSAPP.TEMPLATES)_
- `success` — boolean **(required)**
- `did` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
- `data` — array **(required)**
  - _array of_ `Template`
    - `name` — string **(required)**
    - `parameterFormat` — string _(enum: `NAMED`, `POSITIONAL`)_
    - `components` — array **(required)**
      - _array of_ `Component`
        - _(nesting depth limit — see `Component` in the Schemas appendix)_
    - `language` — string **(required)**
    - `status` — string **(required)** — Meta's template statuses, as the supplier passes them on. _(enum: `APPROVED`, `PENDING`, `PAUSED`, `REJECTED`, `IN_APPEAL`, `DISABLED`, `PENDING_DELETION`, `DELETED`, `LIMIT_EXCEEDED`, `ARCHIVED`)_
    - `category` — string **(required)** _(enum: `MARKETING`, `UTILITY`, `AUTHENTICATION`)_
    - `subCategory` — string
    - `id` — string **(required)**
    - `statusReason` — string — Why Meta rejected or limited the template. Only for WDA Campaigns.
    - `parameters` — TemplateParameterNames
      - `header` — array **(required)** — The placeholder names of the TEXT header; empty when the header holds none or is not text.
        - _array of_ `string`
      - `body` — array **(required)**
        - _array of_ `string`

**`ListWhatsAppTemplatesResponseContent`**

- `type` — string **(required)** _(default=WHATSAPP.TEMPLATES)_
- `success` — boolean **(required)**
- `did` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
- `data` — array **(required)**
  - _array of_ `Template`
    - `name` — string **(required)**
    - `parameterFormat` — string _(enum: `NAMED`, `POSITIONAL`)_
    - `components` — array **(required)**
      - _array of_ `Component`
        - _(nesting depth limit — see `Component` in the Schemas appendix)_
    - `language` — string **(required)**
    - `status` — string **(required)** — Meta's template statuses, as the supplier passes them on. _(enum: `APPROVED`, `PENDING`, `PAUSED`, `REJECTED`, `IN_APPEAL`, `DISABLED`, `PENDING_DELETION`, `DELETED`, `LIMIT_EXCEEDED`, `ARCHIVED`)_
    - `category` — string **(required)** _(enum: `MARKETING`, `UTILITY`, `AUTHENTICATION`)_
    - `subCategory` — string
    - `id` — string **(required)**
    - `statusReason` — string — Why Meta rejected or limited the template. Only for WDA Campaigns.
    - `parameters` — TemplateParameterNames
      - `header` — array **(required)** — The placeholder names of the TEXT header; empty when the header holds none or is not text.
        - _array of_ `string`
      - `body` — array **(required)**
        - _array of_ `string`

**`MediaUploadFields`**

- _map of_ `string`

**`MediaUploadForm`**

_The upload form for the file, valid for 5 minutes._

- `url` — string **(required)** — Where the multipart form is posted.
- `fields` — MediaUploadFields **(required)**
  - _map of_ `string`

**`MessagingWindowClosedErrorResponseContent`**

_The conversation cannot be answered: the person has not written recently enough._

- `type` — string **(required)** _(default=window-closed)_
- `description` — string **(required)**

**`MessengerPage`**

_One Facebook page a company can send from. channel is always "messenger"._

- `id` — string **(required)**
- `name` — string **(required)**
- `url` — string **(required)**
- `channel` — string **(required)**

**`MessengerPagesResult`**

- `companyId` — string **(required)**
- `pages` — array _(default=[])_
  - _array of_ `MessengerPage`
    - `id` — string **(required)**
    - `name` — string **(required)**
    - `url` — string **(required)**
    - `channel` — string **(required)**

**`MessengerSendResult`**

_What the send produced._

- `from` — string **(required)** — The page the message was sent from, a Facebook Page ID, echoed from the request. A String and not a PhoneNumber, which this member name carries on the other send routes: a Page ID is an opaque Meta identifier and is never normalised the way a number is.
- `to` — string **(required)** — The recipient, a Page Scoped ID, echoed from the request and meaningful only together with that page. A String and not a PhoneNumber, which this member name carries on the other send routes: a PSID is an opaque Meta identifier and is never normalised the way a number is.
- `messageId` — string **(required)** — The correlation key of the first message, the one a delivery status carries.
- `messageIds` — array **(required)** — Every message the request produced, in the order they were sent.
  - _array of_ `string`
- `windowState` — string **(required)** — The conversation state the message was sent under, OPEN or HUMAN_AGENT.
- `tag` — string — The tag actually applied, whether it was given or supplied for the caller.
- `simulated` — boolean — True when the request was recorded but nothing was sent to the supplier.

**`MessengerSuggestion`**

_One button under a message. Which members are required depends on the action, which Smithy cannot express and the service enforces: a Reply needs a label and a postbackdata, a Dial and an optin need a label, and a Login and a Logout carry no text at all._

- `action` — string — What CM.com does when the button is pressed: Reply, Dial, Login, Logout, ViewProduct (in beta) or optin, which is the Marketing Messages opt-in request and is the one action spelled in lower case. Matched without regard to case, and an action outside this list is rejected. Omit it for a quick reply, which is what every button was before this member existed. _(minLen=1)_
- `label` — string — What the person sees on the button. At most 20 characters, except on an optin, where it is the request being answered and may run to 65. Required for Reply, Dial and optin; a Login and a Logout show no text. _(minLen=1; maxLen=65)_
- `postbackdata` — string — Returned on the next inbound message when the button is pressed, as postbackData. Required for a Reply, which is the only action that comes back to us as an inbound. _(minLen=1)_
- `optin` — any — The opt-in request. Required when the action is optin, and meaningless otherwise.

**`OrderEndCustomer`**

_The company the numbers are ordered for, as the carrier registers it. For GB, DE, CH, ES, IT, AT and LU the name and the address street, postalCode and city are required, the house number also for DE, CH, ES, IT, AT and LU, registrationNumber also for ES, province also for IT and ES. The field check is server-side and the VALIDATION_ERROR message names the first missing member. Before any number is reserved, the carrier's address register is checked at the supplied postal code; an address it cannot confirm there, or one it rejects with its own reason, is refused with 400 VALIDATION_ERROR naming endCustomer.address. When several records share the postal code, a record is selected if street names its building or houseNumber matches its house number, ignoring case and spaces. If no record matches, 400 VALIDATION_ERROR names endCustomer.address and lists up to 10 building names, or house numbers when the records have no building names. If the register does not answer in time, the order gets 503 SUPPLIER_ERROR and no numbers are reserved; retry with the same customerOrderId. If the register holds the address as one record, the numbers are registered at that record, which may be worded differently from the requested address (see webhookUrl)._

- `name` — string
- `registrationNumber` — string — Company registration number. Required for ES (CIF/NIF, for example B12345678); spaces, dots and dashes are removed. Not sent to the supplier for the other countries.
- `address` — OrderEndCustomerAddress
  - `street` — string — Street name (for example 'Via Roma'). A house number written here is used only when houseNumber is absent. For a building with a name, put the name in street (for example 'Unit 24, Albert Dock').
  - `houseNumber` — string — House number (for example '12', '12a', '35-37'; IT also '5 bis'). Required for DE, CH, ES, IT, AT and LU unless the street ends with it. When given it wins: a house number at the end of street is dropped, a road number ('Strada Statale 36', 'Carretera N-340') stays. A street that still holds two numbers ('Via Roma 3 bis 7') is refused with VALIDATION_ERROR naming endCustomer.address.street; a date in the name ('Via 20 Settembre', 'Piazza 2 Giugno 1946') stays.
  - `postalCode` — string — Required for GB, DE, CH, ES, IT, AT and LU orders. Use the building's exact postal code: the carrier's address register is searched at that postal code first, and an address it does not hold there is refused.
  - `city` — string
  - `province` — string — Province code. Required for IT and ES. IT: 2 letters (for example 'MI'). ES: the ISO 3166-2:ES province code (for example 'M', 'B', 'PM'); 'IB' is also accepted for the Balearic Islands.

**`OrderEndCustomerAddress`**

- `street` — string — Street name (for example 'Via Roma'). A house number written here is used only when houseNumber is absent. For a building with a name, put the name in street (for example 'Unit 24, Albert Dock').
- `houseNumber` — string — House number (for example '12', '12a', '35-37'; IT also '5 bis'). Required for DE, CH, ES, IT, AT and LU unless the street ends with it. When given it wins: a house number at the end of street is dropped, a road number ('Strada Statale 36', 'Carretera N-340') stays. A street that still holds two numbers ('Via Roma 3 bis 7') is refused with VALIDATION_ERROR naming endCustomer.address.street; a date in the name ('Via 20 Settembre', 'Piazza 2 Giugno 1946') stays.
- `postalCode` — string — Required for GB, DE, CH, ES, IT, AT and LU orders. Use the building's exact postal code: the carrier's address register is searched at that postal code first, and an address it does not hold there is refused.
- `city` — string
- `province` — string — Province code. Required for IT and ES. IT: 2 letters (for example 'MI'). ES: the ISO 3166-2:ES province code (for example 'M', 'B', 'PM'); 'IB' is also accepted for the Balearic Islands.

**`OrderErrorResponseContent`**

- `type` — string **(required)** _(default=order-error)_
- `description` — string **(required)**
- `requestId` — string
- `customerOrderId` — string
- `errorCode` — string

**`OrderSearchCriteria`**

_Search criteria for phone number ordering. US and CA: at least one of city, state, zip, or areaCode must be provided; CA does not use zip (see zip). GB, DE, CH, ES, IT, AT and LU: city and state are not used, nor zip except as the test switch (see zip); numbers are selected by areaCode, which LU does not need (see areaCode)._

- `country` — string **(required)** _(default=US)_
- `state` — string
- `quantity` — number **(required)** — Numbers to order. US and CA: 1 to 1000; GB, CH, ES and IT: 1 to 9. DE, AT and LU: the total count of numbers, given as main numbers with extensions (each hundred is one number followed by 00 to 99, each ten one number followed by 0 to 9, a remainder of 2 to 9 one number followed by 0 up to the remainder less 1, a remainder of 1 a plain number), so 125 gives 4 main numbers and 125 numbers in ORDER.STATUS phoneNumbers; above 300, or a count needing more than 9 main numbers (91 to 99, for example), is refused with VALIDATION_ERROR, as is a quantity above the limit of any other country. _(min=1; max=1000)_
- `city` — string
- `zip` — string — ZIP code, used for US orders only. A CA order ignores it and is refused with CA_ZIP_NOT_SUPPORTED when it has no city or state. '77777' switches an order of any country to test mode: nothing is ordered from the carrier; the order still passes the same field check (a GB, DE, CH, ES, IT, AT or LU order with a missing or wrong field gets 400 VALIDATION_ERROR), and an order in one of those countries also passes the same address check as a live order and gets the same refusals; one ORDER.STATUS with made-up numbers is posted to webhookUrl, once and without retries, before the 200 answer with orderStatus COMPLETE and testMode true. For GB, DE, CH, ES, IT, AT and LU never put the end customer's postal code here; it goes in endCustomer.address.postalCode. _(pattern=^[A-Za-z0-9\-]{1,10}$)_
- `areaCode` — string — Requested area code for number selection. US and CA: a NANP NPA (3 digits, first digit 2-9); a leading '+' or country/trunk code '1' is accepted and stripped server-side. GB, DE, CH, ES, IT and AT: the national area code, digits only, without the country code: 1 to 5 digits, after an optional trunk 0 for GB, DE, CH and AT, which is stripped (033203 and 33203 are the same); IT keeps its leading 0 (for example 02), and a code sent without it gets it back (2 is 02); a code of zeros is refused. GB also accepts 330 and 333 (0330 and 0333) for UK-wide numbers; any other GB code starting with 3 is refused with VALIDATION_ERROR. LU has no area codes: omit it or send 0. _(pattern=^(\+?1?[2-9][0-9]{2}|0?[0-9]{1,5})$)_
- `endCustomer` — OrderEndCustomer — The company the numbers are ordered for, as the carrier registers it. For GB, DE, CH, ES, IT, AT and LU the name and the address street, postalCode and city are required, the house number also for DE, CH, ES, IT, AT and LU, registrationNumber also for ES, province also for IT and ES. The field check is server-side and the VALIDATION_ERROR message names the first missing member. Before any number is reserved, the carrier's address register is checked at the supplied postal code; an address it cannot confirm there, or one it rejects with its own reason, is refused with 400 VALIDATION_ERROR naming endCustomer.address. When several records share the postal code, a record is selected if street names its building or houseNumber matches its house number, ignoring case and spaces. If no record matches, 400 VALIDATION_ERROR names endCustomer.address and lists up to 10 building names, or house numbers when the records have no building names. If the register does not answer in time, the order gets 503 SUPPLIER_ERROR and no numbers are reserved; retry with the same customerOrderId. If the register holds the address as one record, the numbers are registered at that record, which may be worded differently from the requested address (see webhookUrl).
  - `name` — string
  - `registrationNumber` — string — Company registration number. Required for ES (CIF/NIF, for example B12345678); spaces, dots and dashes are removed. Not sent to the supplier for the other countries.
  - `address` — OrderEndCustomerAddress
    - `street` — string — Street name (for example 'Via Roma'). A house number written here is used only when houseNumber is absent. For a building with a name, put the name in street (for example 'Unit 24, Albert Dock').
    - `houseNumber` — string — House number (for example '12', '12a', '35-37'; IT also '5 bis'). Required for DE, CH, ES, IT, AT and LU unless the street ends with it. When given it wins: a house number at the end of street is dropped, a road number ('Strada Statale 36', 'Carretera N-340') stays. A street that still holds two numbers ('Via Roma 3 bis 7') is refused with VALIDATION_ERROR naming endCustomer.address.street; a date in the name ('Via 20 Settembre', 'Piazza 2 Giugno 1946') stays.
    - `postalCode` — string — Required for GB, DE, CH, ES, IT, AT and LU orders. Use the building's exact postal code: the carrier's address register is searched at that postal code first, and an address it does not hold there is refused.
    - `city` — string
    - `province` — string — Province code. Required for IT and ES. IT: 2 letters (for example 'MI'). ES: the ISO 3166-2:ES province code (for example 'M', 'B', 'PM'); 'IB' is also accepted for the Balearic Islands.

**`ParameterFormat`**

- string _(enum: `NAMED`, `POSITIONAL`)_

**`ProvisionEsimSubscriberRequestContent`**

- `companyId` — string — Wildix company ID. Optional when using PBX token (resolved from authorizer).
- `uid` — string **(required)** — Stable primary identifier for the subscriber. _(pattern=^[0-9]{7}$)_
- `serial` — string **(required)** — PBX serial number (maps to KC-PBX / endpointName) _(minLen=1)_
- `host` — string **(required)** — PBX domain (IP or FQDN, e.g. 'mycompany.wildixin.com') _(minLen=1)_
- `extension` — string **(required)** — User extension / SIP address on PBX _(minLen=1; maxLen=45)_
- `phone` — string **(required)** — Mobile number with country code, digits only (MDN-E164) _(minLen=5; maxLen=20)_
- `email` — string **(required)** — User email address (eSIM QR code is sent to this address) _(minLen=3)_
- `firstName` — string — User first name
- `lastName` — string — User last name
- `userPassword` — string **(required)** — PBX SIP password for the extension (used to register the eSIM to the PBX) _(minLen=1)_
- `bundle` — string — Valid eSIM bundle/plan SKUs (SUBSCRIBER.TARIFF products) _(enum: `PLAN-VC-MSG-2G`, `PLAN-VC-MSG-4G`, `PLAN-VC-MSG-10G`, `PLAN-VC-MSG-20G`, `PLAN-VC-MSG-UNLTD`, `PLAN-VC-MSG-BKGND`)_

**`ProvisionEsimSubscriberResponseContent`**

- `status` — string **(required)** _(enum: `PROVISIONED`, `ALREADY_PROVISIONED`)_
- `companyId` — string **(required)** — Wildix company ID
- `uid` — string **(required)** — Unique identifier of the user in the WMS Network (7-digit numeric, 1,000,000–9,999,999) _(pattern=^[0-9]{7}$)_
- `extension` — string **(required)** — User extension
- `phone` — string **(required)** — Mobile number (MDN-E164)
- `subUID` — string **(required)** — eSIM subscriber UID (needed for future updates/deletes)
- `iccid` — string **(required)** — ICCID of the provisioned eSIM
- `activationCode` — string — LPA activation code string for eSIM installation

**`RcsBrand`**

_One RCS brand a company can send from. id is the unique name CM.com gives the brand's RCS agent, used as written; channel is always "rcs"._

- `id` — string **(required)**
- `name` — string **(required)** — The brand's display name, as the people it writes to see it. Entered when the brand is bound; equal to id for a brand bound without one.
- `channel` — string **(required)**

**`RcsBrandsResult`**

- `companyId` — string **(required)**
- `brands` — array _(default=[])_
  - _array of_ `RcsBrand`
    - `id` — string **(required)**
    - `name` — string **(required)** — The brand's display name, as the people it writes to see it. Entered when the brand is bound; equal to id for a brand bound without one.
    - `channel` — string **(required)**

**`RcsSendResult`**

_What the send produced._

- `from` — string **(required)** — The brand the message was sent from, echoed from the request.
- `to` — string **(required)** — The recipient, echoed from the request. _(pattern=^\+[0-9]{10,14}$)_
- `messageId` — string **(required)** — The correlation key of the first message, the one a delivery status carries.
- `messageIds` — array **(required)** — Every message the request produced, in the order they were sent.
  - _array of_ `string`
- `simulated` — boolean — True when the request was recorded but nothing was sent to the supplier.

**`RcsSuggestion`**

_One suggested reply under an RCS message._

- `label` — string **(required)** — What the person sees on the button. _(minLen=1; maxLen=25)_
- `postbackdata` — string **(required)** — Returned on the next inbound message when the button is pressed, as postback. _(minLen=1)_

**`RefreshEsimQrCodeRequestContent`**

- `companyId` — string — Wildix company ID. Optional when using PBX token (resolved from authorizer).
- `extension` — string **(required)** — User extension / SIP address on PBX _(minLen=1; maxLen=45)_

**`RefreshEsimQrCodeResponseContent`**

- `companyId` — string **(required)** — Wildix company ID
- `extension` — string **(required)** — User extension on PBX
- `iccid` — string **(required)** — ICCID of the eSIM
- `activationCode` — string **(required)** — Regenerated LPA activation code string for eSIM installation
- `phone` — string — Mobile number (E.164 digits only)

**`ReleaseEsimSimsRequestContent`**

- `companyId` — string **(required)** — Wildix company identifier (e.g. IT_W123644).
- `bundle` — string **(required)** — Bundle SKU (e.g. PLAN-VC-MSG-2G) whose unprovisioned SIMs to release.
- `count` — number **(required)** — Number of unprovisioned SIMs to release. Server picks the oldest by allocation date.

**`ReleaseEsimSimsResponseContent`**

- `released` — array **(required)** — ICCIDs successfully released back to the free pool.
  - _array of_ `string`
- `failed` — array **(required)** — ICCIDs that could not be released, with per-ICCID failure reason.
  - _array of_ `ReleaseFailureItem`
    - `iccid` — string **(required)**
    - `reason` — string **(required)**
- `releasedCount` — number **(required)** — Count of successfully released ICCIDs (echo of released.length for convenience).

**`ReleaseFailureItem`**

- `iccid` — string **(required)**
- `reason` — string **(required)**

**`RequestValidationExceptionResponseContent`**

- `type` — string _(default=request-validation)_
- `description` — string _(default=Number does not belong to company)_

**`SendInstagramMessageRequestContent`**

- `companyId` — string **(required)** _(minLen=1)_
- `from` — string **(required)** — The account to send from, an Instagram account id ListInstagramAccounts returns. It must be bound to this company. A String and not a PhoneNumber: an Instagram account id is an opaque Meta identifier and is never normalised the way a number is. _(minLen=1)_
- `to` — string **(required)** — The recipient, an Instagram Scoped ID, meaningful only together with that account. A String and not a PhoneNumber: an IGSID is an opaque Meta identifier and is never normalised the way a number is. _(minLen=1)_
- `message` — string — The text of the message, at most 1000 characters. A request must carry a message, media, or both. _(maxLen=1000)_
- `extension` — string — The extension of the operator sending the message. Recorded on the message detail record, so that a message can be reported per user; nothing is sent with it.
- `userId` — string — The x-bees user sending the message. Recorded on the message detail record as channel metadata; nothing is sent with it, and it takes no part in resolving an attachment. _(minLen=12; maxLen=12)_
- `channelId` — string — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
- `messageId` — string _(minLen=32; maxLen=32)_
- `media` — array — The storage file id to attach, at most one: an Instagram message carries one media item. Requires channelId and messageId, which are what resolve the file in conversation storage; without them the request is rejected. _(maxItems=1)_
  - _array of_ `string`
- `suggestions` — array — Quick replies shown under the message, at most 13. Shown in the Instagram app only. _(maxItems=13)_
  - _array of_ `InstagramSuggestion`
    - `label` — string **(required)** — What the person sees on the button, at most 20 characters. _(minLen=1; maxLen=20)_
    - `postbackdata` — string **(required)** — Returned on the next inbound message when the button is pressed, as postback. _(minLen=1)_

**`SendInstagramMessageResponseContent`**

- `type` — string **(required)** _(default=RESULT)_
- `success` — boolean **(required)**
- `timestamp` — number **(required)**
- `result` — InstagramSendResult **(required)** — What the send produced.
  - `from` — string **(required)** — The account the message was sent from, an Instagram account id, echoed from the request.
  - `to` — string **(required)** — The recipient, an Instagram Scoped ID, echoed from the request.
  - `messageId` — string **(required)** — The correlation key of the first message, the one a delivery status carries.
  - `messageIds` — array **(required)** — Every message the request produced, in the order they were sent.
    - _array of_ `string`
  - `simulated` — boolean — True when the request was recorded but nothing was sent to the supplier.

**`SendMessengerMessageRequestContent`**

- `companyId` — string **(required)** _(minLen=1)_
- `from` — string **(required)** — The page to send from, a Facebook Page ID. It must be bound to this company. A String and not a PhoneNumber, which this member name carries on the other send routes: a Page ID is an opaque Meta identifier and is never normalised the way a number is. _(minLen=1)_
- `to` — string **(required)** — The recipient, a Page Scoped ID, meaningful only together with that page. A String and not a PhoneNumber, which this member name carries on the other send routes: a PSID is an opaque Meta identifier and is never normalised the way a number is. _(minLen=1)_
- `message` — string — The text of the message. A request must carry a message, media, or both. _(maxLen=2000)_
- `extension` — string — The extension of the operator sending the message. Recorded on the message detail record, so that a message can be reported per user; nothing is sent with it.
- `userId` — string — The x-bees user sending the message. Recorded on the message detail record as channel metadata; nothing is sent with it, and it takes no part in resolving an attachment. _(minLen=12; maxLen=12)_
- `channelId` — string — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
- `messageId` — string _(minLen=32; maxLen=32)_
- `media` — array — Storage file ids to attach, at most ten. Each becomes a message of its own. Requires channelId and messageId, which are what resolve the files in conversation storage; without them the request is rejected. _(maxItems=10)_
  - _array of_ `string`
- `suggestions` — array — Buttons shown under the message. A quick reply by default, or whatever action the entry names, including the Marketing Messages opt-in request.
  - _array of_ `MessengerSuggestion`
    - `action` — string — What CM.com does when the button is pressed: Reply, Dial, Login, Logout, ViewProduct (in beta) or optin, which is the Marketing Messages opt-in request and is the one action spelled in lower case. Matched without regard to case, and an action outside this list is rejected. Omit it for a quick reply, which is what every button was before this member existed. _(minLen=1)_
    - `label` — string — What the person sees on the button. At most 20 characters, except on an optin, where it is the request being answered and may run to 65. Required for Reply, Dial and optin; a Login and a Logout show no text. _(minLen=1; maxLen=65)_
    - `postbackdata` — string — Returned on the next inbound message when the button is pressed, as postbackData. Required for a Reply, which is the only action that comes back to us as an inbound. _(minLen=1)_
    - `optin` — any — The opt-in request. Required when the action is optin, and meaningless otherwise.
- `tag` — string — A Meta message tag. Omit it and HUMAN_AGENT is applied when the conversation needs one.

**`SendMessengerMessageResponseContent`**

- `type` — string **(required)** _(default=RESULT)_
- `success` — boolean **(required)**
- `timestamp` — number **(required)**
- `result` — MessengerSendResult **(required)** — What the send produced.
  - `from` — string **(required)** — The page the message was sent from, a Facebook Page ID, echoed from the request. A String and not a PhoneNumber, which this member name carries on the other send routes: a Page ID is an opaque Meta identifier and is never normalised the way a number is.
  - `to` — string **(required)** — The recipient, a Page Scoped ID, echoed from the request and meaningful only together with that page. A String and not a PhoneNumber, which this member name carries on the other send routes: a PSID is an opaque Meta identifier and is never normalised the way a number is.
  - `messageId` — string **(required)** — The correlation key of the first message, the one a delivery status carries.
  - `messageIds` — array **(required)** — Every message the request produced, in the order they were sent.
    - _array of_ `string`
  - `windowState` — string **(required)** — The conversation state the message was sent under, OPEN or HUMAN_AGENT.
  - `tag` — string — The tag actually applied, whether it was given or supplied for the caller.
  - `simulated` — boolean — True when the request was recorded but nothing was sent to the supplier.

**`SendRcsMessageRequestContent`**

- `companyId` — string **(required)** _(minLen=1)_
- `from` — string **(required)** — The brand to send from, an id ListRcsBrands returns. It must be bound to this company. A String and not a PhoneNumber: a brand id is a name and is never normalised the way a number is. _(minLen=1)_
- `to` — string **(required)** — The recipient's phone number in E.164. _(pattern=^\+[0-9]{10,14}$)_
- `message` — string — The text of the message. A request must carry a message, media, or both. _(maxLen=2048)_
- `extension` — string — The extension of the operator sending the message. Recorded on the message detail record, so that a message can be reported per user; nothing is sent with it.
- `userId` — string — The x-bees user sending the message. Recorded on the message detail record as channel metadata; nothing is sent with it, and it takes no part in resolving an attachment. _(minLen=12; maxLen=12)_
- `channelId` — string — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
- `messageId` — string _(minLen=32; maxLen=32)_
- `media` — array — Storage file ids to attach, at most ten. Each becomes a message of its own. Requires channelId and messageId, which are what resolve the files in conversation storage; without them the request is rejected. _(maxItems=10)_
  - _array of_ `string`
- `suggestions` — array — Suggested replies shown under the message, at most eleven. _(maxItems=11)_
  - _array of_ `RcsSuggestion`
    - `label` — string **(required)** — What the person sees on the button. _(minLen=1; maxLen=25)_
    - `postbackdata` — string **(required)** — Returned on the next inbound message when the button is pressed, as postback. _(minLen=1)_

**`SendRcsMessageResponseContent`**

- `type` — string **(required)** _(default=RESULT)_
- `success` — boolean **(required)**
- `timestamp` — number **(required)**
- `result` — RcsSendResult **(required)** — What the send produced.
  - `from` — string **(required)** — The brand the message was sent from, echoed from the request.
  - `to` — string **(required)** — The recipient, echoed from the request. _(pattern=^\+[0-9]{10,14}$)_
  - `messageId` — string **(required)** — The correlation key of the first message, the one a delivery status carries.
  - `messageIds` — array **(required)** — Every message the request produced, in the order they were sent.
    - _array of_ `string`
  - `simulated` — boolean — True when the request was recorded but nothing was sent to the supplier.

**`SendSmsData`**

- `from` — string _(pattern=^\+[0-9]{10,14}$)_
- `to` — string _(pattern=^\+[0-9]{10,14}$)_
- `message` — string
- `pbx` — string
- `extension` — string

**`SendSmsFromApplicationRequestContent`**

- `from` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
- `to` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
- `message` — string **(required)**
- `extension` — string — The PBX user extension the message is sent as. Required with a Company API Key and always used as the sender; a user extension set on the key in WMS is not used. With an OpenID:User token the token's extension is the sender: leave this out or send the same value; another value is refused. _(pattern=^[0-9]{1,32}$)_

**`SendSmsFromApplicationResponseContent`**

- `type` — string _(default=RESULT)_
- `success` — boolean
- `status` — string _(default=RECEIVED)_
- `id` — array
  - _array of_ `string`
- `company` — string
- `data` — SendSmsData
  - `from` — string _(pattern=^\+[0-9]{10,14}$)_
  - `to` — string _(pattern=^\+[0-9]{10,14}$)_
  - `message` — string
  - `pbx` — string
  - `extension` — string

**`SendSmsOutputData`**

- `from` — string _(pattern=^\+[0-9]{10,14}$)_
- `to` — string _(pattern=^\+[0-9]{10,14}$)_
- `message` — string
- `pbx` — string
- `extension` — string

**`SendSmsRequestContent`**

- `from` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
- `to` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
- `pbx` — string **(required)**
- `company` — string **(required)**
- `message` — string **(required)**
- `extension` — string **(required)**
- `media` — array
  - _array of_ `string`
- `userId` — string _(minLen=12; maxLen=12)_
- `channelId` — string — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
- `messageId` — string _(minLen=32; maxLen=32)_

**`SendSmsResponseContent`**

- `type` — string
- `success` — boolean
- `status` — string
- `id` — array
  - _array of_ `string`
- `company` — string
- `data` — SendSmsOutputData
  - `from` — string _(pattern=^\+[0-9]{10,14}$)_
  - `to` — string _(pattern=^\+[0-9]{10,14}$)_
  - `message` — string
  - `pbx` — string
  - `extension` — string

**`SendWhatsAppInteractiveMessageData`**

- `from` — string _(pattern=^\+[0-9]{10,14}$)_
- `to` — string — A WhatsApp user: a phone number, or the Business-Scoped User ID (BSUID, `<ISO country code>.<up to 128 letters and digits>`) Meta sends instead of the number for a user with a username. Classound and x-bees keep a BSUID in Meta's spelling, such as `TR.3189549211436051`, and never change its letter case; x-bees finds a user by a BSUID regardless of letter case. Authentication templates cannot be sent to a BSUID. _(pattern=^(\+[0-9]{10,14}|[A-Za-z]{2}\.[A-Za-z0-9]{1,128})$)_
- `pbx` — string
- `company` — string
- `message` — InteractiveMessage
  - `type` — string **(required)** _(enum: `list`, `button`)_
  - `header` — InteractiveHeader
    - `type` — string **(required)** _(enum: `text`, `image`, `document`, `video`)_
    - `text` — string
    - `image` — InteractiveMedia
      - `id` — string **(required)**
      - `link` — string **(required)**
      - `filename` — string
    - `video` — InteractiveMedia
      - `id` — string **(required)**
      - `link` — string **(required)**
      - `filename` — string
    - `document` — InteractiveMedia
      - `id` — string **(required)**
      - `link` — string **(required)**
      - `filename` — string
  - `body` — InteractiveBody **(required)**
    - `text` — string **(required)**
  - `footer` — InteractiveFooter
    - `text` — string **(required)**
  - `action` — InteractiveAction **(required)**
    - `buttons` — array
      - _array of_ `InteractiveButton`
        - _(nesting depth limit — see `InteractiveButton` in the Schemas appendix)_
    - `sections` — array
      - _array of_ `InteractiveSection`
        - _(nesting depth limit — see `InteractiveSection` in the Schemas appendix)_
- `extension` — string

**`SendWhatsAppInteractiveMessageRequestContent`**

- `from` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
- `to` — string **(required)** — A WhatsApp user: a phone number, or the Business-Scoped User ID (BSUID, `<ISO country code>.<up to 128 letters and digits>`) Meta sends instead of the number for a user with a username. Classound and x-bees keep a BSUID in Meta's spelling, such as `TR.3189549211436051`, and never change its letter case; x-bees finds a user by a BSUID regardless of letter case. Authentication templates cannot be sent to a BSUID. _(pattern=^(\+[0-9]{10,14}|[A-Za-z]{2}\.[A-Za-z0-9]{1,128})$)_
- `pbx` — string **(required)**
- `company` — string **(required)**
- `message` — InteractiveMessage **(required)**
  - `type` — string **(required)** _(enum: `list`, `button`)_
  - `header` — InteractiveHeader
    - `type` — string **(required)** _(enum: `text`, `image`, `document`, `video`)_
    - `text` — string
    - `image` — InteractiveMedia
      - `id` — string **(required)**
      - `link` — string **(required)**
      - `filename` — string
    - `video` — InteractiveMedia
      - `id` — string **(required)**
      - `link` — string **(required)**
      - `filename` — string
    - `document` — InteractiveMedia
      - `id` — string **(required)**
      - `link` — string **(required)**
      - `filename` — string
  - `body` — InteractiveBody **(required)**
    - `text` — string **(required)**
  - `footer` — InteractiveFooter
    - `text` — string **(required)**
  - `action` — InteractiveAction **(required)**
    - `buttons` — array
      - _array of_ `InteractiveButton`
        - _(nesting depth limit — see `InteractiveButton` in the Schemas appendix)_
    - `sections` — array
      - _array of_ `InteractiveSection`
        - _(nesting depth limit — see `InteractiveSection` in the Schemas appendix)_
- `extension` — string **(required)**
- `userId` — string _(minLen=12; maxLen=12)_
- `channelId` — string — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
- `messageId` — string _(minLen=32; maxLen=32)_

**`SendWhatsAppInteractiveMessageResponseContent`**

- `type` — string _(default=RESULT)_
- `success` — boolean
- `company` — string
- `status` — string _(default=RECEIVED)_
- `id` — array
  - _array of_ `string`
- `data` — SendWhatsAppInteractiveMessageData
  - `from` — string _(pattern=^\+[0-9]{10,14}$)_
  - `to` — string — A WhatsApp user: a phone number, or the Business-Scoped User ID (BSUID, `<ISO country code>.<up to 128 letters and digits>`) Meta sends instead of the number for a user with a username. Classound and x-bees keep a BSUID in Meta's spelling, such as `TR.3189549211436051`, and never change its letter case; x-bees finds a user by a BSUID regardless of letter case. Authentication templates cannot be sent to a BSUID. _(pattern=^(\+[0-9]{10,14}|[A-Za-z]{2}\.[A-Za-z0-9]{1,128})$)_
  - `pbx` — string
  - `company` — string
  - `message` — InteractiveMessage
    - `type` — string **(required)** _(enum: `list`, `button`)_
    - `header` — InteractiveHeader
      - `type` — string **(required)** _(enum: `text`, `image`, `document`, `video`)_
      - `text` — string
      - `image` — InteractiveMedia
        - _(nesting depth limit — see `InteractiveMedia` in the Schemas appendix)_
      - `video` — InteractiveMedia
        - _(nesting depth limit — see `InteractiveMedia` in the Schemas appendix)_
      - `document` — InteractiveMedia
        - _(nesting depth limit — see `InteractiveMedia` in the Schemas appendix)_
    - `body` — InteractiveBody **(required)**
      - `text` — string **(required)**
    - `footer` — InteractiveFooter
      - `text` — string **(required)**
    - `action` — InteractiveAction **(required)**
      - `buttons` — array
        - _(nesting depth limit — see `InteractiveButton` in the Schemas appendix)_
      - `sections` — array
        - _(nesting depth limit — see `InteractiveSection` in the Schemas appendix)_
  - `extension` — string

**`SendWhatsAppMessageData`**

- `from` — string _(pattern=^\+[0-9]{10,14}$)_
- `to` — string — A WhatsApp user: a phone number, or the Business-Scoped User ID (BSUID, `<ISO country code>.<up to 128 letters and digits>`) Meta sends instead of the number for a user with a username. Classound and x-bees keep a BSUID in Meta's spelling, such as `TR.3189549211436051`, and never change its letter case; x-bees finds a user by a BSUID regardless of letter case. Authentication templates cannot be sent to a BSUID. _(pattern=^(\+[0-9]{10,14}|[A-Za-z]{2}\.[A-Za-z0-9]{1,128})$)_
- `pbx` — string
- `company` — string
- `message` — string
- `extension` — string
- `media` — array
  - _array of_ `string`
- `userId` — string _(minLen=12; maxLen=12)_
- `channelId` — string — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
- `messageId` — string _(minLen=32; maxLen=32)_

**`SendWhatsAppMessageRequestContent`**

- `from` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
- `to` — string **(required)** — A WhatsApp user: a phone number, or the Business-Scoped User ID (BSUID, `<ISO country code>.<up to 128 letters and digits>`) Meta sends instead of the number for a user with a username. Classound and x-bees keep a BSUID in Meta's spelling, such as `TR.3189549211436051`, and never change its letter case; x-bees finds a user by a BSUID regardless of letter case. Authentication templates cannot be sent to a BSUID. _(pattern=^(\+[0-9]{10,14}|[A-Za-z]{2}\.[A-Za-z0-9]{1,128})$)_
- `pbx` — string **(required)**
- `company` — string **(required)**
- `message` — string **(required)**
- `extension` — string **(required)**
- `media` — array
  - _array of_ `string`
- `userId` — string _(minLen=12; maxLen=12)_
- `channelId` — string — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
- `messageId` — string _(minLen=32; maxLen=32)_

**`SendWhatsAppMessageResponseContent`**

- `type` — string _(default=RESULT)_
- `success` — boolean
- `company` — string
- `status` — string _(default=RECEIVED)_
- `id` — array
  - _array of_ `string`
- `data` — SendWhatsAppMessageData
  - `from` — string _(pattern=^\+[0-9]{10,14}$)_
  - `to` — string — A WhatsApp user: a phone number, or the Business-Scoped User ID (BSUID, `<ISO country code>.<up to 128 letters and digits>`) Meta sends instead of the number for a user with a username. Classound and x-bees keep a BSUID in Meta's spelling, such as `TR.3189549211436051`, and never change its letter case; x-bees finds a user by a BSUID regardless of letter case. Authentication templates cannot be sent to a BSUID. _(pattern=^(\+[0-9]{10,14}|[A-Za-z]{2}\.[A-Za-z0-9]{1,128})$)_
  - `pbx` — string
  - `company` — string
  - `message` — string
  - `extension` — string
  - `media` — array
    - _array of_ `string`
  - `userId` — string _(minLen=12; maxLen=12)_
  - `channelId` — string — Direct-channel ids are the 8-4-4-4-8 slices of the two member ids. An `a_` member id puts `_` in a slice, so the pattern allows it. _(pattern=^[0-9a-z_]{8}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{4}\b-[0-9a-z_]{8}$; minLen=32; maxLen=32)_
  - `messageId` — string _(minLen=32; maxLen=32)_

**`SendWhatsAppTemplateBroadcastRequestContent`**

- `from` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
- `campaignName` — string — Optional human-readable campaign label; the server generates the batchId
- `extension` — string — The PBX user extension the messages are sent as. Required with a Company API Key and always used as the sender; a user extension set on the key in WMS is not used. With an OpenID:User token the token's extension is the sender: leave this out or send the same value; another value is refused. _(pattern=^[0-9]{1,32}$)_
- `template` — BroadcastTemplate **(required)**
  - `name` — string **(required)**
- `media` — array — The file for the template's media header, sent to every recipient: one mediaId that the caller's company got from UploadMediaA2S. More than one id, an id that is not the company's upload or has expired, a file that is not uploaded or does not match its announced type and size or the header's type, or a template whose header takes no file answers 400, and nothing is sent. Omit it or send an empty list to send the media sample that was approved with the template. _(maxItems=1)_
  - _array of_ `string`
- `recipients` — array **(required)** — Per-recipient targets; each may carry its own template body parameters. Max 5000 per call; the server may enforce a lower per-environment cap. _(minItems=1; maxItems=5000)_
  - _array of_ `BroadcastRecipient`
    - `to` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
    - `params` — BroadcastParams
      - _map of_ `string`

**`SendWhatsAppTemplateBroadcastResponseContent`**

- `type` — string **(required)** _(default=BROADCAST.ACCEPTED)_
- `success` — boolean **(required)**
- `batchId` — string **(required)**
- `accepted` — number **(required)** — Number of recipients accepted and enqueued; per-recipient delivery status arrives asynchronously via DLR
- `rejected` — array — Recipients rejected by validation (e.g. params not matching the template). The rest of the batch is still accepted; rejected recipients are also reported on the status webhook.
  - _array of_ `BroadcastRejection`
    - `to` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
    - `reason` — string **(required)** — Why this recipient was rejected (e.g. params do not match the template).

**`SendWhatsAppTemplateData`**

- `from` — string _(pattern=^\+[0-9]{10,14}$)_
- `to` — string — A WhatsApp user: a phone number, or the Business-Scoped User ID (BSUID, `<ISO country code>.<up to 128 letters and digits>`) Meta sends instead of the number for a user with a username. Classound and x-bees keep a BSUID in Meta's spelling, such as `TR.3189549211436051`, and never change its letter case; x-bees finds a user by a BSUID regardless of letter case. Authentication templates cannot be sent to a BSUID. _(pattern=^(\+[0-9]{10,14}|[A-Za-z]{2}\.[A-Za-z0-9]{1,128})$)_
- `template` — TemplateWithParameters
  - `name` — string **(required)**
  - `parameters` — array
    - _array of_ `TemplateParameter`
      - `name` — string **(required)**
      - `value` — string **(required)**
- `pbx` — string
- `extension` — string

**`SendWhatsAppTemplateRequestContent`**

- `to` — string **(required)** — A WhatsApp user: a phone number, or the Business-Scoped User ID (BSUID, `<ISO country code>.<up to 128 letters and digits>`) Meta sends instead of the number for a user with a username. Classound and x-bees keep a BSUID in Meta's spelling, such as `TR.3189549211436051`, and never change its letter case; x-bees finds a user by a BSUID regardless of letter case. Authentication templates cannot be sent to a BSUID. _(pattern=^(\+[0-9]{10,14}|[A-Za-z]{2}\.[A-Za-z0-9]{1,128})$)_
- `company` — string **(required)**
- `pbx` — string **(required)**
- `extension` — string **(required)**
- `from` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
- `channelId` — string
- `messageId` — string
- `userId` — string _(minLen=12; maxLen=12)_
- `media` — array — The file for the template's media header, at most one id: a mediaId from UploadMedia or UploadMediaA2S of the body's company, whose sender must be that company's number, or a conversation storage file id, which also needs channelId and messageId. Omit it to send the media sample that was approved with the template. A file that is not uploaded, not the company's, not of the header's type or size, or sent with a template whose header takes no file answers 400 before anything is sent.
  - _array of_ `string`
- `template` — TemplateWithParameters **(required)**
  - `name` — string **(required)**
  - `parameters` — array
    - _array of_ `TemplateParameter`
      - `name` — string **(required)**
      - `value` — string **(required)**
- `campaignId` — string — The campaign of this message; only from WDA Campaigns, always with clientMessageId. Status events and replies carry it back. _(minLen=1; maxLen=64)_
- `clientMessageId` — string — The caller's id of this message, unique within the company. A repeat from another number answers 409. _(minLen=1; maxLen=128)_

**`SendWhatsAppTemplateResponseContent`**

- `type` — string **(required)** _(default=RESULT)_
- `success` — boolean **(required)**
- `status` — string — Absent on a duplicate.
- `id` — string **(required)** — The message id; on a duplicate, the first message's id.
- `company` — string — Absent on a duplicate.
- `data` — SendWhatsAppTemplateData
  - `from` — string _(pattern=^\+[0-9]{10,14}$)_
  - `to` — string — A WhatsApp user: a phone number, or the Business-Scoped User ID (BSUID, `<ISO country code>.<up to 128 letters and digits>`) Meta sends instead of the number for a user with a username. Classound and x-bees keep a BSUID in Meta's spelling, such as `TR.3189549211436051`, and never change its letter case; x-bees finds a user by a BSUID regardless of letter case. Authentication templates cannot be sent to a BSUID. _(pattern=^(\+[0-9]{10,14}|[A-Za-z]{2}\.[A-Za-z0-9]{1,128})$)_
  - `template` — TemplateWithParameters
    - `name` — string **(required)**
    - `parameters` — array
      - _array of_ `TemplateParameter`
        - _(nesting depth limit — see `TemplateParameter` in the Schemas appendix)_
  - `pbx` — string
  - `extension` — string
- `duplicate` — boolean — True when this clientMessageId was already sent; `id` is the first message.

**`SmsNumbersResult`**

- `companyId` — string **(required)**
- `numbers` — array _(default=[])_
  - _array of_ `string`

**`SubscriberItem`**

_A provisioned eSIM subscriber_

- `extension` — string **(required)** — User extension / SIP address on PBX
- `phone` — string — Mobile number (E.164 digits only)
- `email` — string — User email address
- `iccid` — string — ICCID of the eSIM
- `subUID` — string — eSIM subscriber UID
- `serial` — string — PBX serial number
- `bundle` — string — Bundle/plan SKU
- `firstName` — string — User first name
- `lastName` — string — User last name
- `status` — string — eSIM status (e.g. PROVISIONED, ACTIVE)

**`SupplierRejectedErrorResponseContent`**

_The messaging supplier refused the message._

- `type` — string **(required)** _(default=supplier-rejected)_
- `description` — string **(required)**
- `messageIds` — array — The messages the supplier confirmed before it refused one of them. The first refusal stops the rest, so a Messenger or Instagram send of several messages can be refused with some already delivered.
  - _array of_ `string`

**`SyncEsimTransformsRequestContent`**

- `companyId` — string — Wildix company ID. Optional when using PBX token (resolved from authorizer).
- `transforms` — array **(required)** — List of desired extension-to-E.164 mappings (full snapshot)
  - _array of_ `TransformEntry`
    - `extension` — string **(required)** — PBX extension / short code _(minLen=1; maxLen=45)_
    - `e164` — string **(required)** — E.164 number (digits only, no +) _(minLen=5; maxLen=20)_

**`SyncEsimTransformsResponseContent`**

- `companyId` — string **(required)** — Wildix company ID
- `added` — number **(required)** — Number of transforms added
- `updated` — number **(required)** — Number of transforms updated
- `deleted` — number **(required)** — Number of transforms deleted
- `errors` — array — List of per-transform errors (if any)
  - _array of_ `TransformError`
    - `action` — string — Action attempted: add, update, or delete
    - `extension` — string — Extension that failed
    - `error` — string — Error message from the eSIM provider

**`Template`**

- `name` — string **(required)**
- `parameterFormat` — string _(enum: `NAMED`, `POSITIONAL`)_
- `components` — array **(required)**
  - _array of_ `Component`
    - `type` — string **(required)** _(enum: `HEADER`, `BODY`, `FOOTER`, `BUTTONS`)_
    - `format` — string _(enum: `TEXT`, `IMAGE`, `DOCUMENT`, `VIDEO`)_
    - `text` — string
    - `example` — ComponentExample
      - `headerHandle` — array
        - _array of_ `string`
      - `bodyTextNamedParams` — array
        - _(nesting depth limit — see `BodyTextNamedParam` in the Schemas appendix)_
    - `buttons` — array
      - _array of_ `Button`
        - _(nesting depth limit — see `Button` in the Schemas appendix)_
- `language` — string **(required)**
- `status` — string **(required)** — Meta's template statuses, as the supplier passes them on. _(enum: `APPROVED`, `PENDING`, `PAUSED`, `REJECTED`, `IN_APPEAL`, `DISABLED`, `PENDING_DELETION`, `DELETED`, `LIMIT_EXCEEDED`, `ARCHIVED`)_
- `category` — string **(required)** _(enum: `MARKETING`, `UTILITY`, `AUTHENTICATION`)_
- `subCategory` — string
- `id` — string **(required)**
- `statusReason` — string — Why Meta rejected or limited the template. Only for WDA Campaigns.
- `parameters` — TemplateParameterNames
  - `header` — array **(required)** — The placeholder names of the TEXT header; empty when the header holds none or is not text.
    - _array of_ `string`
  - `body` — array **(required)**
    - _array of_ `string`

**`TemplateCategory`**

- string _(enum: `MARKETING`, `UTILITY`, `AUTHENTICATION`)_

**`TemplateParameter`**

- `name` — string **(required)**
- `value` — string **(required)**

**`TemplateParameterNames`**

- `header` — array **(required)** — The placeholder names of the TEXT header; empty when the header holds none or is not text.
  - _array of_ `string`
- `body` — array **(required)**
  - _array of_ `string`

**`TemplateStatus`**

_Meta's template statuses, as the supplier passes them on._

- string _(enum: `APPROVED`, `PENDING`, `PAUSED`, `REJECTED`, `IN_APPEAL`, `DISABLED`, `PENDING_DELETION`, `DELETED`, `LIMIT_EXCEEDED`, `ARCHIVED`)_

**`TemplateWithParameters`**

- `name` — string **(required)**
- `parameters` — array
  - _array of_ `TemplateParameter`
    - `name` — string **(required)**
    - `value` — string **(required)**

**`TerminateEsimSubscriberRequestContent`**

- `companyId` — string — Wildix company ID. Optional when using PBX token (resolved from authorizer).
- `uid` — string **(required)** — Stable primary identifier of the subscriber to terminate _(pattern=^[0-9]{7}$)_

**`TerminateEsimSubscriberResponseContent`**

- `status` — string **(required)** _(enum: `TERMINATED`)_
- `companyId` — string **(required)** — Wildix company ID
- `uid` — string **(required)** — Stable primary identifier of the terminated subscriber _(pattern=^[0-9]{7}$)_
- `extension` — string — User extension at time of termination (from DynamoDB)
- `subUID` — string — eSIM subscriber UID

**`TooManyRequestsErrorResponseContent`**

_The sender is limited; nothing was sent. Resend the same clientMessageId later, at nextFreeAt with reason daily-limit-reached._

- `type` — string _(default=too-many-requests)_
- `description` — string
- `reason` — string — Why a campaign template send was answered 429. _(enum: `daily-limit-reached`)_
- `nextFreeAt` — string — With daily-limit-reached: midnight UTC, when the company's daily count resets. _(format=date-time)_

**`TooManyRequestsReason`**

_Why a campaign template send was answered 429._

- string _(enum: `daily-limit-reached`)_

**`TransformEntry`**

- `extension` — string **(required)** — PBX extension / short code _(minLen=1; maxLen=45)_
- `e164` — string **(required)** — E.164 number (digits only, no +) _(minLen=5; maxLen=20)_

**`TransformError`**

- `action` — string — Action attempted: add, update, or delete
- `extension` — string — Extension that failed
- `error` — string — Error message from the eSIM provider

**`UpdateEsimSubscriberRequestContent`**

- `companyId` — string — Wildix company ID. Optional when using PBX token (resolved from authorizer).
- `email` — string — New email address
- `firstName` — string — New first name
- `lastName` — string — New last name
- `phone` — string — New mobile number with country code, digits only (MDN-E164)
- `userPassword` — string — New PBX SIP password
- `bundle` — string — Valid eSIM bundle/plan SKUs (SUBSCRIBER.TARIFF products) _(enum: `PLAN-VC-MSG-2G`, `PLAN-VC-MSG-4G`, `PLAN-VC-MSG-10G`, `PLAN-VC-MSG-20G`, `PLAN-VC-MSG-UNLTD`, `PLAN-VC-MSG-BKGND`)_
- `newExtension` — string — New extension / SIP address. Changes the subscriber's SIP-ADDRESS and migrates the record. _(minLen=1; maxLen=45)_

**`UpdateEsimSubscriberResponseContent`**

- `status` — string **(required)** _(enum: `UPDATED`)_
- `companyId` — string **(required)** — Wildix company ID
- `uid` — string **(required)** — Stable primary identifier of the updated subscriber _(pattern=^[0-9]{7}$)_
- `updatedFields` — array **(required)** — List of fields that were updated
  - _array of_ `string`

**`UploadMediaA2SRequestContent`**

- `fileName` — string **(required)** — The file's name, shown to the recipient of a document. _(minLen=1; maxLen=256)_
- `contentType` — string **(required)** — image/jpeg, image/png, video/mp4, video/3gpp or application/pdf; another type answers 400. Each send also checks the type against what it takes, such as the format of a template's media header.
- `size` — number **(required)** — The file's exact size in bytes: at most 5 MiB for an image, 16 MiB for a video and 100 MiB for a document; a size out of range answers 400.

**`UploadMediaA2SResponseContent`**

- `mediaId` — string **(required)** — The id to send in `media` of a send once the file is uploaded.
- `upload` — MediaUploadForm **(required)** — The upload form for the file, valid for 5 minutes.
  - `url` — string **(required)** — Where the multipart form is posted.
  - `fields` — MediaUploadFields **(required)**
    - _map of_ `string`
- `expiresAt` — string **(required)** — When the uploaded file is no longer kept, 90 days from now. _(format=date-time)_

**`UploadMediaRequestContent`**

- `fileName` — string **(required)** — The file's name, shown to the recipient of a document. _(minLen=1; maxLen=256)_
- `contentType` — string **(required)** — image/jpeg, image/png, video/mp4, video/3gpp or application/pdf; another type answers 400. Each send also checks the type against what it takes, such as the format of a template's media header.
- `size` — number **(required)** — The file's exact size in bytes: at most 5 MiB for an image, 16 MiB for a video and 100 MiB for a document; a size out of range answers 400.
- `company` — string **(required)** — The company the file is uploaded for; only its sends can use the file. _(pattern=^[A-Za-z0-9_-]+$)_

**`UploadMediaResponseContent`**

- `mediaId` — string **(required)** — The id to send in `media` of a send once the file is uploaded.
- `upload` — MediaUploadForm **(required)** — The upload form for the file, valid for 5 minutes.
  - `url` — string **(required)** — Where the multipart form is posted.
  - `fields` — MediaUploadFields **(required)**
    - _map of_ `string`
- `expiresAt` — string **(required)** — When the uploaded file is no longer kept, 90 days from now. _(format=date-time)_

**`UserNotFoundExceptionResponseContent`**

- `type` — string _(default=user-not-found)_
- `description` — string _(default=Customer doesn't exist)_
- `reason` — string — Why a campaign template send was refused. _(enum: `template-not-approved`, `invalid-number`, `sender-not-ready`, `template-not-found`, `header-media-rejected`)_

**`WhatsAppDailyLimit`**

_Template sends of the sender's company today (UTC), against its Meta limit. Meta counts distinct recipients in a rolling 24 hours: this count is a pre-check, and Meta can still refuse a send._

- `limit` — number — The highest Meta limit among the company's numbers; null when one of them has none.
- `remaining` — number — How many more template sends the company has today; null when there is no limit.
- `nextFreeAt` — string — Midnight UTC, when the count resets; null when nothing was sent today. _(format=date-time)_

**`WhatsAppNumbersResult`**

- `companyId` — string **(required)**
- `numbers` — array _(default=[])_
  - _array of_ `string`

**`WhatsAppSendFailureReason`**

_Why a campaign template send answered 500._

- string _(enum: `header-media-unavailable`)_

**`WhatsAppSendRefusalReason`**

_Why a campaign template send was refused._

- string _(enum: `template-not-approved`, `invalid-number`, `sender-not-ready`, `template-not-found`, `header-media-rejected`)_

**`WhatsAppSender`**

- `number` — string **(required)** _(pattern=^\+[0-9]{10,14}$)_
- `displayName` — string — The sender's verified name at Meta; null when its limits are null.
- `limits` — WhatsAppSenderLimits — Meta's limits on one WhatsApp sender; a member is null when the supplier does not give it.
  - `messagingTier` — string — Meta's messaging tier, such as TIER_250, TIER_2K, TIER_10K or TIER_100K.
  - `dailyUniqueLimit` — number — The number of distinct recipients the tier allows per 24 hours.
  - `qualityRating` — string — Meta's quality rating of the sender, such as GREEN, YELLOW or RED.
  - `throughputLevel` — string — Meta's throughput level, STANDARD or HIGH.
  - `messagesPerSecond` — number — The messages per second the throughput level allows.
  - `healthStatus` — string — Meta's overall health of the sender, such as AVAILABLE, LIMITED or BLOCKED.
  - `daily` — WhatsAppDailyLimit — Template sends of the sender's company today (UTC), against its Meta limit. Meta counts distinct recipients in a rolling 24 hours: this count is a pre-check, and Meta can still refuse a send.
    - `limit` — number — The highest Meta limit among the company's numbers; null when one of them has none.
    - `remaining` — number — How many more template sends the company has today; null when there is no limit.
    - `nextFreeAt` — string — Midnight UTC, when the count resets; null when nothing was sent today. _(format=date-time)_

**`WhatsAppSenderLimits`**

_Meta's limits on one WhatsApp sender; a member is null when the supplier does not give it._

- `messagingTier` — string — Meta's messaging tier, such as TIER_250, TIER_2K, TIER_10K or TIER_100K.
- `dailyUniqueLimit` — number — The number of distinct recipients the tier allows per 24 hours.
- `qualityRating` — string — Meta's quality rating of the sender, such as GREEN, YELLOW or RED.
- `throughputLevel` — string — Meta's throughput level, STANDARD or HIGH.
- `messagesPerSecond` — number — The messages per second the throughput level allows.
- `healthStatus` — string — Meta's overall health of the sender, such as AVAILABLE, LIMITED or BLOCKED.
- `daily` — WhatsAppDailyLimit — Template sends of the sender's company today (UTC), against its Meta limit. Meta counts distinct recipients in a rolling 24 hours: this count is a pre-check, and Meta can still refuse a send.
  - `limit` — number — The highest Meta limit among the company's numbers; null when one of them has none.
  - `remaining` — number — How many more template sends the company has today; null when there is no limit.
  - `nextFreeAt` — string — Midnight UTC, when the count resets; null when nothing was sent today. _(format=date-time)_

</details>
