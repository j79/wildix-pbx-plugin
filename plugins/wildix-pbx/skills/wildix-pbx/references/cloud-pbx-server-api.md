## Cloud PBX Server API

_OpenAPI: WMS server service — version —_

**Servers**

- `https://{domain}.wildixin.com` — 

### Colleagues

#### `GET` `/api/v1/Colleagues/`

- operationId: `ListColleagues`
- **Parameters**
  - `search` (query) — string — A string to search for in `searchFields` (logical OR over the fields).
  - `searchFields` (query) — string — Comma-separated field names to search in, e.g. `name,email`. Default: name, extension, officePhone, mobilePhone, faxNumber, email, department.
  - `searchStrategy` (query) — string _(enum: `contain`, `startsWith`)_
  - `start` (query) — number — The result offset (>= 0).
  - `count` (query) — number — Maximum number of records (>= 0). 0, a missing value or anything above 16000 means 1500.
  - `sort` (query) — string — The field to sort by. _(enum: `extension`, `officePhone`, `mobilePhone`, `name`, `email`, `role`, `groupDn`, `language`, `dialplan`, `faxDialplan`, `department`, `login`, … (+5))_
  - `dir` (query) — string _(enum: `asc`, `desc`)_
  - `fields` (query) — string — Comma-separated field names to return, e.g. `id,name,extension`. Default: all fields.
  - `filter[id][]` (query) — array — Only colleagues with one of these ids (logical OR).
  - `filter[extension][]` (query) — array — Only colleagues with one of these extensions (logical OR).
  - `filter[email][]` (query) — array — Only colleagues with one of these emails (logical OR).
- **Response 200** (`ListColleaguesResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — ListColleaguesResult **(required)**
    - `total` — number **(required)** — Total number of matching colleagues (before start/count paging).
    - `records` — array **(required)**
      - _array of_ `PbxListedColleague`
        - `id` — string
        - `name` — any
        - `login` — string
        - `extension` — any
        - `officePhone` — any
        - `mobilePhone` — any
        - `faxNumber` — any
        - `email` — any
        - `pbxDn` — string
        - `pbx` — string
        - `role` — string _(enum: `admin`, `user`, `fax`, `park_orbit`, `room`)_
        - `groupName` — string
        - `groupDn` — string
        - `language` — string
        - `dialplan` — string
        - `faxDialplan` — string
        - `department` — any
        - `picture` — any
        - `sourceId` — string
        - `licenseType` — string _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
        - `jid` — string
- Errors: `400`, `401`, `403`

#### `GET` `/api/v1/Colleagues/{id}/`

- operationId: `GetColleagueById`
- **Parameters**
  - `id` (path) — number **(required)**
- **Response 200** (`GetColleagueByIdResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — PbxColleague **(required)**
    - `id` — string **(required)**
    - `name` — string
    - `login` — string
    - `extension` — string **(required)**
    - `officePhone` — string
    - `mobilePhone` — string
    - `faxNumber` — string
    - `email` — string
    - `pbxDn` — string **(required)**
    - `pbx` — string **(required)**
    - `role` — string **(required)** _(enum: `admin`, `user`, `fax`, `park_orbit`, `room`)_
    - `groupName` — string **(required)**
    - `groupDn` — string **(required)**
    - `language` — string **(required)**
    - `dialplan` — string **(required)**
    - `faxDialplan` — string **(required)**
    - `department` — string
    - `picture` — string **(required)**
    - `sourceId` — string
    - `licenseType` — string **(required)** _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
    - `jid` — string **(required)**
- Errors: `401`, `403`

#### `GET` `/api/v1/PBX/Colleagues`

- operationId: `GetPbxColleagues`
- **Parameters**
  - `filter[extension][]` (query) — array
  - `filter[id][]` (query) — array
  - `filter[officePhone][]` (query) — array
  - `filter[mobilePhone][]` (query) — array
  - `filter[name][]` (query) — array
  - `filter[email][]` (query) — array
  - `filter[role][]` (query) — array
  - `filter[dialplan][]` (query) — array
  - `filter[faxDialplan][]` (query) — array
  - `filter[department][]` (query) — array
  - `filter[login][]` (query) — array
  - `filter[groupDn][]` (query) — array
  - `filter[pbxDn][]` (query) — array
  - `filter[licenseType][]` (query) — array
  - `fields` (query) — array
  - `searchFields` (query) — array
  - `search` (query) — string
  - `sort` (query) — string — The field to sort by. The PBX sorts by one field; the direction is `dir`. _(enum: `extension`, `officePhone`, `mobilePhone`, `name`, `email`, `role`, `groupDn`, `language`, `dialplan`, `faxDialplan`, `department`, `login`, … (+5))_
  - `start` (query) — number
  - `count` (query) — number
  - `dir` (query) — string _(enum: `asc`, `desc`)_
  - `searchStrategy` (query) — string _(enum: `contain`, `startsWith`)_
- **Response 200** (`GetPbxColleaguesResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — GetPbxColleaguesResult **(required)**
    - `records` — array **(required)**
      - _array of_ `PbxColleague`
        - `id` — string **(required)**
        - `name` — string
        - `login` — string
        - `extension` — string **(required)**
        - `officePhone` — string
        - `mobilePhone` — string
        - `faxNumber` — string
        - `email` — string
        - `pbxDn` — string **(required)**
        - `pbx` — string **(required)**
        - `role` — string **(required)** _(enum: `admin`, `user`, `fax`, `park_orbit`, `room`)_
        - `groupName` — string **(required)**
        - `groupDn` — string **(required)**
        - `language` — string **(required)**
        - `dialplan` — string **(required)**
        - `faxDialplan` — string **(required)**
        - `department` — string
        - `picture` — string **(required)**
        - `sourceId` — string
        - `licenseType` — string **(required)** _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
        - `jid` — string **(required)**
    - `total` — number **(required)**
- Errors: `401`, `403`

#### `POST` `/api/v1/PBX/Colleagues`

- operationId: `CreatePbxColleague`
- **Request body** (`application/json` — `CreatePbxColleagueRequestContent`) **(required)**
  - `extension` — string **(required)**
  - `name` — string **(required)**
  - `officePhone` — string
  - `mobilePhone` — string
  - `faxNumber` — string
  - `email` — string
  - `role` — string _(enum: `admin`, `user`, `fax`, `park_orbit`, `room`)_
  - `groupDn` — string
  - `language` — string
  - `dialplan` — string
  - `faxDialplan` — string
  - `department` — string
  - `login` — string
  - `password` — string
  - `sipPassword` — string
  - `licenseType` — string _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
- **Response 200** (`CreatePbxColleagueResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — PbxColleague **(required)**
    - `id` — string **(required)**
    - `name` — string
    - `login` — string
    - `extension` — string **(required)**
    - `officePhone` — string
    - `mobilePhone` — string
    - `faxNumber` — string
    - `email` — string
    - `pbxDn` — string **(required)**
    - `pbx` — string **(required)**
    - `role` — string **(required)** _(enum: `admin`, `user`, `fax`, `park_orbit`, `room`)_
    - `groupName` — string **(required)**
    - `groupDn` — string **(required)**
    - `language` — string **(required)**
    - `dialplan` — string **(required)**
    - `faxDialplan` — string **(required)**
    - `department` — string
    - `picture` — string **(required)**
    - `sourceId` — string
    - `licenseType` — string **(required)** _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
    - `jid` — string **(required)**
- Errors: `401`, `403`

#### `PUT` `/api/v1/PBX/Colleagues/{id}`

- operationId: `UpdatePbxColleague`
- **Parameters**
  - `id` (path) — number **(required)**
- **Request body** (`application/json` — `UpdatePbxColleagueRequestContent`)
  - `extension` — string
  - `name` — string
  - `officePhone` — string
  - `mobilePhone` — string
  - `faxNumber` — string
  - `email` — string
  - `role` — string _(enum: `admin`, `user`, `fax`, `park_orbit`, `room`)_
  - `groupDn` — string
  - `language` — string
  - `dialplan` — string
  - `faxDialplan` — string
  - `department` — string
  - `login` — string
  - `password` — string
  - `sipPassword` — string
  - `licenseType` — string _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
  - `picture` — string
- **Response 200** (`UpdatePbxColleagueResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — PbxColleague **(required)**
    - `id` — string **(required)**
    - `name` — string
    - `login` — string
    - `extension` — string **(required)**
    - `officePhone` — string
    - `mobilePhone` — string
    - `faxNumber` — string
    - `email` — string
    - `pbxDn` — string **(required)**
    - `pbx` — string **(required)**
    - `role` — string **(required)** _(enum: `admin`, `user`, `fax`, `park_orbit`, `room`)_
    - `groupName` — string **(required)**
    - `groupDn` — string **(required)**
    - `language` — string **(required)**
    - `dialplan` — string **(required)**
    - `faxDialplan` — string **(required)**
    - `department` — string
    - `picture` — string **(required)**
    - `sourceId` — string
    - `licenseType` — string **(required)** _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
    - `jid` — string **(required)**
- Errors: `401`, `403`

#### `DELETE` `/api/v1/PBX/Colleagues/{id}`

- operationId: `DeletePbxColleague`
- **Parameters**
  - `id` (path) — number **(required)**
- **Response 200** (`DeletePbxColleagueResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — string **(required)** _(default=Success)_
- Errors: `401`, `403`

### Contacts

#### `GET` `/api/v1/Contacts/` 🆕

- operationId: `ListContacts`
- **Parameters**
  - `start` (query) — number — The result offset. Default 0.
  - `count` (query) — number — Maximum number of records. Default 100.
  - `sort` (query) — string — The field to sort by, e.g. `name`. Default `name`.
  - `dir` (query) — string _(enum: `asc`, `desc`)_
  - `fields` (query) — string — Comma-separated field names to return, e.g. `id,name,extension`. Default: all fields.
  - `withTotal` (query) — boolean — Whether the result carries `total`. Default true.
  - `search` (query) — string — Words to search for. A query of digits, `*`, `#` and `+` only searches the number fields as well.
  - `filter[phonebook_id]` (query) — string — Only the contacts of this book.
  - `filter[phonebook_id][not]` (query) — string — Every book the caller can see but this one.
  - `filter[id]` (query) — string — Only the contact with this id.
- **Response 200** (`ListContactsResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — ListContactsResult
    - `total` — number
    - `records` — array **(required)**
      - _array of_ `PbxPhonebookContact`
        - `id` — string
        - `source_id` — string
        - `phonebook_id` — string
        - `owner_id` — string
        - `group_id` — string
        - `type` — string
        - `name_prefix` — string
        - `name` — string
        - `organization` — string
        - `department` — string
        - `picture` — string
        - `extension` — string
        - `office` — string
        - `mobile` — string
        - `phone` — string
        - `home` — string
        - `home_mobile` — string
        - `fax` — string
        - `shortcut` — string
        - `email` — string
        - `address` — string
        - `city` — string
        - `postal_code` — string
        - `province` — string
        - `country` — string
        - `note` — string
- Errors: `400`, `401`, `403`

### Departments

#### `GET` `/api/v1/Departments/`

- operationId: `GetDepartments`
- **Response 200** (`GetDepartmentsResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — GetDepartmentsResult **(required)**
    - `records` — array **(required)**
      - _array of_ `PbxDepartment`
        - `id` — string **(required)** — Department id.
        - `name` — string **(required)** — Department name.
        - `users` — array — User extensions in this department.
          - _array of_ `string`
        - `items` — array — Child departments (recursive).
          - _array of_ `PbxDepartment`
            - _(nesting depth limit — see `PbxDepartment` in the Schemas appendix)_
- Errors: `401`, `403`

### Groups

#### `GET` `/api/v1/Dialplan/CallGroups/`

Get the list of all available Call groups on the PBX.

- operationId: `GetPbxCallGroups`
- **Response 200** (`GetPbxCallGroupsResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — GetPbxCallGroupsResult **(required)**
    - `records` — array **(required)**
      - _array of_ `PbxCallGroup`
        - `id` — number **(required)**
        - `title` — string **(required)**
        - `members` — array **(required)**
          - _array of_ `string`
        - `settings` — PbxCallGroupSettings **(required)**
          - `queueManager` — string
          - `cid` — string
          - `autoPause` — string
          - `autoPauseTime` — number
          - `autoPauseDelay` — number
          - `autoPauseBusy` — boolean
          - `autoPauseUnAvail` — boolean
          - `maxLen` — number
          - `retry` — number
          - `ringInUse` — boolean
          - `strategy` — string
          - `defaultPriority` — number
          - `timeout` — number
          - `weight` — number
          - `wrapUpTime` — number
          - `rule` — string
          - `announce` — PbxCallGroupAnnounce
            - `frequency` — number
            - `holdTime` — string
            - `roundSeconds` — number
          - `exitAllMembers` — PbxCallGroupExitAllMembers
            - `busy` — boolean
            - `paused` — boolean
            - `ringing` — boolean
          - `smsNumber` — string
    - `total` — number **(required)**
- Errors: `401`, `403`

#### `GET` `/api/v1/Groups`

- operationId: `ListPbxGroups`
- **Response 200** (`ListPbxGroupsResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — ListPbxGroupsResult **(required)**
    - `total` — number **(required)**
    - `records` — array **(required)**
      - _array of_ `PbxGroup`
        - `dn` — string **(required)** — Example: gid=14082460,o=com0,dc=wildix
        - `id` — string **(required)** — Example: 14082460
        - `name` — string **(required)** — Example: Admin
        - `wcgrp` — string
- Errors: `401`, `403`

#### `POST` `/api/v1/pbx/aclgroups`

- operationId: `CreatePbxAclGroup`
- **Request body** (`application/json` — `CreatePbxAclGroupRequestContent`) **(required)**
  - `name` — string **(required)**
  - `inherits` — string
  - `wcgrp` — string
  - `rules` — array **(required)**
    - _array of_ `AclGroupRule`
      - `ability` — string _(enum: `use`, `nouse`, `can`, `cannot`, `yes`, `no`)_
      - `group` — string
      - `rule` — string
- **Response 200** (`CreatePbxAclGroupResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — AclGroup **(required)**
    - `id` — number **(required)**
    - `name` — string **(required)**
    - `dn` — string **(required)**
    - `wcgrp` — string **(required)**
    - `inherits` — string **(required)**
    - `rules` — array **(required)**
      - _array of_ `AclGroupRule`
        - `ability` — string _(enum: `use`, `nouse`, `can`, `cannot`, `yes`, `no`)_
        - `group` — string
        - `rule` — string
    - `adminRules` — string **(required)**
- Errors: `401`, `403`

#### `GET` `/api/v1/pbx/aclgroups/`

- operationId: `ListPbxAclGroups`
- **Parameters**
  - `fields` (query) — string
- **Response 200** (`ListPbxAclGroupsResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — ListPbxAclGroupsResult **(required)**
    - `records` — array **(required)**
      - _array of_ `AclGroupWithAdminRules`
        - `dn` — string **(required)**
        - `id` — string
        - `name` — string
        - `adminRules` — array
          - _array of_ `AclGroupAdminRule`
            - `operation` — string
            - `subject` — string
- Errors: `401`, `403`

#### `GET` `/api/v1/pbx/aclgroups/permissions`

- operationId: `GetPbxAclGroupsPermissions`
- **Parameters**
  - `groups[]` (query) — array — User group(s) ID for filter result. Example: ['12345'] or ['12345','67890','134711']
  - `permissions[]` (query) — array — ACL permission(s) key for filter result. Example: ['SEE_CALL_RECORDINGS'] or ['CTI_ANALYTICS','SUPERVISION','SEE_ANALYTICS']
- **Response 200** (`GetPbxAclGroupsPermissionsResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — array **(required)**
    - _array of_ `AclGroupPermission`
      - `ability` — string **(required)** _(enum: `use`, `nouse`, `can`, `cannot`, `yes`, `no`)_
      - `key` — string **(required)**
      - `name` — string **(required)**
      - `containSubGroups` — boolean **(required)**
      - `groups` — array **(required)**
        - _array of_ `AclGroupPermissionItem`
          - `groupDn` — string **(required)**
          - `groupName` — string **(required)**
          - `access` — boolean **(required)**
          - `subGroups` — array **(required)**
            - _array of_ `AclGroupPermissionFlatItem`
              - _(nesting depth limit — see `AclGroupPermissionFlatItem` in the Schemas appendix)_
- Errors: `401`, `403`

#### `DELETE` `/api/v1/pbx/aclgroups/{id}`

- operationId: `DeletePbxAclGroup`
- **Parameters**
  - `id` (path) — number **(required)**
- **Response 200** (`DeletePbxAclGroupResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — string **(required)** _(default=Success)_
- Errors: `401`, `403`

#### `GET` `/api/v1/pbx/settings/callqueues/{groupId}`

Get the settings of a specific Call group on the PBX.

- operationId: `GetCallQueuesSettings`
- **Parameters**
  - `groupId` (path) — number **(required)**
- **Response 200** (`GetCallQueuesSettingsResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — GetCallQueuesSettingsResult **(required)**
    - `id` — number **(required)**
    - `name` — string **(required)**
    - `members` — array **(required)**
      - _array of_ `CallQueuesSettingsMember`
        - `name` — string **(required)**
        - `stateInterface` — string **(required)**
        - `membership` — string **(required)**
        - `penalty` — string **(required)**
        - `callsTaken` — string **(required)**
        - `lastCall` — string **(required)**
        - `isInCall` — string **(required)**
        - `status` — string **(required)**
        - `paused` — string **(required)**
        - `actionID` — string **(required)**
- Errors: `401`, `403`

### PBX

#### `GET` `/api/v1/PBX/candidates`

- operationId: `GetPbxCandidates`
- **Response 200** (`GetPbxCandidatesResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — PbxCandidatesResult **(required)**
    - `networkAddresses` — array **(required)** — Addresses to try, best first; the last one is the PBX domain, e.g. `my-pbx.wildixin.com`.
      - _array of_ `string`
    - `ports` — array **(required)** — HTTPS ports, as strings; always starts with `443`.
      - _array of_ `string`
    - `failovers` — array **(required)** — Failover PBXes, in no guaranteed order: the PBX does not sort them by priority. Empty when there are none.
      - _array of_ `PbxFailoverCandidates`
        - `networkAddresses` — array **(required)**
          - _array of_ `string`
        - `ports` — array **(required)**
          - _array of_ `string`
- Errors: `401`, `403`

#### `GET` `/api/v1/PBX/ping`

- operationId: `PingPbx`
- **Response 200** (`PingPbxResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — string **(required)** — Always `Pong`.
- Errors: `401`, `403`

#### `GET` `/api/v1/pbx/settings`

- operationId: `GetPbxSettings`
- **Response 200** (`GetPbxSettingsResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — any **(required)** — PBX settings keyed by name, e.g. `host`, `customSecurePort`, `tlsVersion`, `wmsNetworkRole`.
- Errors: `401`, `403`

#### `GET` `/api/v1/pbx/zohocrm/` 🆕

Get the state of the Zoho PhoneBridge integration on the PBX.

- operationId: `GetPbxZohoCrmStatus`
- **Response 200** (`GetPbxZohoCrmStatusResponseContent`)
  - `type` — object **(required)**
  - `result` — PbxZohoCrmStatus **(required)**
    - `isEnabled` — boolean **(required)** — True when the Zoho PhoneBridge integration is enabled on the PBX.
    - `apiVersion` — string — Zoho PhoneBridge API version, e.g. `3`. Not set if the integration was never enabled.
- Errors: `401`, `403`

### Personal

#### `PUT` `/api/v1/Personal/Presence/`

- operationId: `SetPersonalPresence`
- **Request body** (`application/json` — `SetPersonalPresenceRequestContent`) **(required)**
  - `status` — string **(required)** _(enum: `available`, `away`, `dnd`, `mur`)_
  - `message` — string — Free-text status message. Empty or absent clears it.
  - `until` — string — When the status expires, as `dd/MM/yyyy HH:mm` in UTC, e.g. `19/09/2017 11:30`. Must be in the future. Empty or absent means no expiry.
  - `source` — string — What sets the presence, e.g. `wp` (phone) or the name of an integration: any string of at most 255 bytes (UTF-8), surrounding whitespace removed. Every write sets it: absent or empty clears the stored source, so send it on every write that should keep one. Read back as `source` of the user's presence, `""` when not set.
- **Response 200** (`SetPersonalPresenceResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — string **(required)** _(enum: `Success`)_
- Errors: `400`, `401`, `403`, `404`

#### `GET` `/api/v1/personal/settings`

- operationId: `GetPersonalSettings`
- **Parameters**
  - `fields` (query) — string — Comma-separated groups to return: features, personal, ringtones, fkeys, sharedvm, cwtone, contactCenter, popupUrl, telephony. Default: all of these.
- **Response 200** (`GetPersonalSettingsResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — any **(required)** — Settings groups keyed by name.
- Errors: `401`, `403`

#### `PUT` `/api/v1/personal/settings`

- operationId: `UpdatePersonalSettings`
- **Request body** (`application/json` — `UpdatePersonalSettingsRequestContent`) **(required)**
  - `settings` — any **(required)** — The groups to change, e.g. `{"personal": {"email": "a@b.c", "mobilePhone": "123"}, "features": {...}, "fkeys": {...}, "telephony": {"currentServiceId": "3"}, "contactCenter": {...}}`.
- **Response 200** (`UpdatePersonalSettingsResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — string **(required)** _(enum: `success`, `fail`)_
- Errors: `401`, `403`

#### `GET` `/api/v2/personal/features`

- operationId: `GetPersonalFeatures`
- **Parameters**
  - `fields` (query) — string — Comma-separated feature groups to return: personal, callClasses, telephony, functionKeys, contactCenter, roster. Default: all.
- **Response 200** (`GetPersonalFeaturesResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — any **(required)** — Feature groups keyed by name, e.g. `{"personal": {...}, "telephony": {...}}`.
- Errors: `401`, `403`

#### `POST` `/api/v2/personal/features`

- operationId: `UpdatePersonalFeatures`
- **Request body** (`application/json` — `UpdatePersonalFeaturesInputPayload`) **(required)**
  - any
- **Response 200** (`UpdatePersonalFeaturesResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — boolean **(required)** — Whether the features were saved. `false` arrives with HTTP 200.
- Errors: `401`, `403`

### Phonebooks

#### `GET` `/api/v1/Phonebooks/` 🆕

- operationId: `ListPhonebooks`
- **Parameters**
  - `start` (query) — number — The result offset. Default 0.
  - `count` (query) — number — Maximum number of records. Default 100.
  - `fields` (query) — string — Comma-separated field names to return, e.g. `id,name,type`. Default: all fields.
- **Response 200** (`ListPhonebooksResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — ListPhonebooksResult
    - `total` — number **(required)**
    - `records` — array **(required)** — Sorted by name.
      - _array of_ `PbxPhonebook`
        - `id` — string
        - `name` — string
        - `type` — string _(enum: `1`, `2`, `3`)_
        - `owner_id` — string — The owner's user id; `0` for a book with no owner.
        - `contacts_cnt` — string — How many contacts the book holds.
- Errors: `401`, `403`

### Voicemail

#### `GET` `/api/v1/VoiceMail/`

- operationId: `ListVoicemails`
- **Parameters**
  - `filter[folder]` (query) — string — Comma-separated folders to list: `INBOX` (new), `Old` (read), or `INBOX,Old`. Default: both.
- **Response 200** (`ListVoicemailsResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — PbxVoicemailsResult **(required)**
    - `total` — number **(required)**
    - `records` — array **(required)** — Newest first (by origtime).
      - _array of_ `PbxVoicemail`
        - `msg_id` — string **(required)** — Message id; what `{ids}` takes. Always set.
        - `folder` — string **(required)** _(enum: `INBOX`, `Old`)_
        - `file` — string **(required)** — Metadata file name, e.g. `msg0002.txt`.
        - `path` — string **(required)** — Audio path under `/spoolview/voicemail/`, e.g. `379/INBOX/msg1452598652-1720752116.mp3`. Empty when there is no audio.
        - `duration` — string — Duration in seconds, as a string.
        - `origtime` — string — Recording time in Unix seconds, as a string.
        - `origdate` — string — Human-readable recording time, e.g. `Tue Jan 12 11:37:29 AM UTC 2016`.
        - `callerid` — string — Caller id, e.g. `Sergey Sinina <319>`.
        - `origmailbox` — string — Mailbox the message was left in.
        - `exten` — string
        - `context` — string
        - `macrocontext` — string
        - `priority` — string
        - `callerchan` — string
        - `rdnis` — string
        - `category` — string
        - `flag` — string
        - `missed` — string
        - `callerlang` — string
        - `cds_upload_status` — string — CDS upload state, e.g. `success` or `failed`, when CDS storage is used.
        - `converted_format` — string — Format of the converted audio, e.g. `mp3` or `wav`, when converted.
        - `url` — string
- Errors: `401`, `403`

#### `PUT` `/api/v1/VoiceMail/{ids}/`

- operationId: `UpdateVoicemails`
- **Parameters**
  - `ids` (path) — string **(required)** — One message id, or several joined by commas.
- **Request body** (`application/json` — `UpdateVoicemailsRequestContent`) **(required)**
  - `data` — PbxVoicemailUpdateData **(required)**
    - `folder` — string **(required)** _(enum: `INBOX`, `Old`)_
- **Response 200** (`UpdateVoicemailsResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — any — See PbxVoicemailChangeResult.
- Errors: `400`, `401`, `403`

#### `DELETE` `/api/v1/VoiceMail/{ids}/`

- operationId: `DeleteVoicemails`
- **Parameters**
  - `ids` (path) — string **(required)** — One message id, or several joined by commas.
- **Response 200** (`DeleteVoicemailsResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — any — See PbxVoicemailChangeResult.
- Errors: `401`, `403`

#### `GET` `/api/v1/user/{extension}/voicemail/`

- operationId: `ListUserVoicemails`
- **Parameters**
  - `extension` (path) — string **(required)** — The mailbox owner's extension (not its user id).
  - `filter[folder]` (query) — string — Comma-separated folders to list: `INBOX` (new), `Old` (read), or `INBOX,Old`. Default: both.
- **Response 200** (`ListUserVoicemailsResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — PbxVoicemailsResult **(required)**
    - `total` — number **(required)**
    - `records` — array **(required)** — Newest first (by origtime).
      - _array of_ `PbxVoicemail`
        - `msg_id` — string **(required)** — Message id; what `{ids}` takes. Always set.
        - `folder` — string **(required)** _(enum: `INBOX`, `Old`)_
        - `file` — string **(required)** — Metadata file name, e.g. `msg0002.txt`.
        - `path` — string **(required)** — Audio path under `/spoolview/voicemail/`, e.g. `379/INBOX/msg1452598652-1720752116.mp3`. Empty when there is no audio.
        - `duration` — string — Duration in seconds, as a string.
        - `origtime` — string — Recording time in Unix seconds, as a string.
        - `origdate` — string — Human-readable recording time, e.g. `Tue Jan 12 11:37:29 AM UTC 2016`.
        - `callerid` — string — Caller id, e.g. `Sergey Sinina <319>`.
        - `origmailbox` — string — Mailbox the message was left in.
        - `exten` — string
        - `context` — string
        - `macrocontext` — string
        - `priority` — string
        - `callerchan` — string
        - `rdnis` — string
        - `category` — string
        - `flag` — string
        - `missed` — string
        - `callerlang` — string
        - `cds_upload_status` — string — CDS upload state, e.g. `success` or `failed`, when CDS storage is used.
        - `converted_format` — string — Format of the converted audio, e.g. `mp3` or `wav`, when converted.
        - `url` — string
- Errors: `401`, `403`, `404`

#### `PUT` `/api/v1/user/{extension}/voicemail/{ids}/`

- operationId: `UpdateUserVoicemails`
- **Parameters**
  - `extension` (path) — string **(required)** — The mailbox owner's extension (not its user id).
  - `ids` (path) — string **(required)** — One message id, or several joined by commas.
- **Request body** (`application/json` — `UpdateUserVoicemailsRequestContent`) **(required)**
  - `data` — PbxVoicemailUpdateData **(required)**
    - `folder` — string **(required)** _(enum: `INBOX`, `Old`)_
- **Response 200** (`UpdateUserVoicemailsResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — any — See PbxVoicemailChangeResult.
- Errors: `400`, `401`, `403`, `404`

#### `DELETE` `/api/v1/user/{extension}/voicemail/{ids}/`

- operationId: `DeleteUserVoicemails`
- **Parameters**
  - `extension` (path) — string **(required)** — The mailbox owner's extension (not its user id).
  - `ids` (path) — string **(required)** — One message id, or several joined by commas.
- **Response 200** (`DeleteUserVoicemailsResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — any — See PbxVoicemailChangeResult.
- Errors: `401`, `403`, `404`

### Broadcasts

#### `POST` `/api/v1/broadcasts/reload/`

Clear cache for broadcasts

- operationId: `ReloadBroadcasts`
- **Response 200** (`ReloadBroadcastsResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — string **(required)**
- Errors: `401`, `403`

### Pbxes

#### `GET` `/api/v1/network/pbxes/`

Get list of PBXes.

- operationId: `GetPbxes`
- **Response 200** (`GetPbxesResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — GetPbxesResult **(required)**
    - `records` — array **(required)**
      - _array of_ `Pbx`
        - `ip` — string **(required)**
        - `serial` — string **(required)**
        - `host` — string **(required)**
        - `isServer` — boolean **(required)**
        - `port` — number **(required)**
        - `failOver` — string **(required)**
        - `version` — string **(required)**
        - `isUpdateNeeded` — boolean **(required)**
        - `dn` — string **(required)**
- Errors: `401`, `403`

### Notifications

#### `POST` `/api/v1/notifications/`

Notifications

- operationId: `Notifications`
- **Request body** (`application/json` — `NotificationsRequestContent`) **(required)**
  - `from` — string **(required)** — Information about the source of the notification. For example, the name of the camera.
  - `notificationType` — string **(required)** — Type of the alert that is generated.
  - `event` — string **(required)** — Information about the event. What happened.
  - `broadcastMessage` — string **(required)** — The message for announcing into a conference.
  - `broadcastId` — string **(required)** — The broadcast ID to which the message will be sent. _(pattern=^[0-9a-z]{12}$; minLen=12; maxLen=12)_
  - `playFrequency` — number — How often (each N seconds) a request has to be repeated.
  - `confirmationTimeout` — number — How many seconds the request should wait for the confirmation after the start.
  - `queueTimeout` — number — How many seconds the queued request should wait for starting processing.
  - `origin` — string — Indicates the source of the request.
  - `priority` — number — The priority of the notification.
  - `customRid` — string — The custom request ID.
  - `skipTranscribe` — boolean — Skip notification transcribing.
  - `skills` — array — A list of LDAP department names to filter notification recipients within the broadcast. Empty or absent means no filtering — message plays to all subscribers in the broadcast. _(maxItems=50)_
    - _array of_ `string`
- **Response 200** (`NotificationsResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — NotificationsOutputResult **(required)**
    - `requestId` — string **(required)**
- Errors: `401`, `403`

### Originate

#### `POST` `/api/v1/originate/`

Originate

- operationId: `Originate`
- **Request body** (`application/json` — `OriginateRequestContent`) **(required)**
  - `channel` — string **(required)**
  - `exten` — string
  - `context` — string
  - `priority` — string
  - `application` — string
  - `data` — string
  - `timeout` — string
  - `callerid` — string
  - `variable` — string
  - `account` — string
  - `async` — string
  - `actionid` — string
  - `earlyMedia` — boolean — If true, the PBX listens to the early media (183 Session Progress) of the callee and starts the target of the call only after the answer. The call ends if the callee does not answer within `timeout` (30000 ms by default). Default is false.
- **Response 200** (`OriginateResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — string **(required)** _(enum: `Success`)_
- Errors: `401`, `403`

#### `POST` `/api/v1/originate/call/`

Originate call

- operationId: `OriginateCall`
- **Request body** (`application/json` — `OriginateCallRequestContent`) **(required)**
  - `number` — string **(required)** — The phone number.
  - `name` — string — The name
  - `postpone` — string — Date of sending the delayed message. (14/07/2015 15:35)
- **Response 200** (`OriginateCallResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — string **(required)** _(enum: `Success`)_
- Errors: `401`, `403`

### OAuth2

#### `GET` `/api/v1/pbx/applications/oauth2/`

Get the list of all OAuth2 clients on the PBX.

- operationId: `GetPbxOAuth2Clients`
- **Response 200** (`GetPbxOAuth2ClientsResponseContent`)
  - `type` — object **(required)**
  - `result` — GetPbxOAuth2ClientsResult **(required)**
    - `records` — array **(required)**
      - _array of_ `PbxOAuth2ClientListProjection`
        - `id` — string **(required)**
        - `name` — string **(required)**
        - `redirectUri` — array **(required)**
          - _array of_ `string`
        - `secret` — string **(required)**
        - `created` — number **(required)**
        - `expireTime` — number **(required)**
- Errors: `401`, `403`

#### `POST` `/api/v1/pbx/applications/oauth2/`

Create new OAuth2 client in the PBX.

- operationId: `CreatePbxOAuth2Client`
- **Request body** (`application/json` — `CreatePbxOAuth2ClientRequestContent`) **(required)**
  - `name` — string **(required)** — A name of OAuth2 client.
  - `redirectUri` — array **(required)** — Array of redirect URLs, allowed for this client.
    - _array of_ `string`
  - `expireTime` — number **(required)** — Timestamp for expiration of the OAuth2 application. Should not exceed 1 year.
- **Response 200** (`CreatePbxOAuth2ClientResponseContent`)
  - `type` — object **(required)**
  - `result` — PbxOAuth2Client **(required)**
    - `id` — string **(required)**
    - `name` — string **(required)**
    - `redirectUri` — array **(required)**
      - _array of_ `string`
    - `secret` — string **(required)**
    - `created` — number **(required)**
    - `origins` — array **(required)**
      - _array of_ `string`
    - `accessTokenTtl` — number **(required)**
- Errors: `400`, `401`, `403`

#### `PUT` `/api/v1/pbx/applications/oauth2/{id}/`

Update OAuth2 client in the PBX.

- operationId: `UpdatePbxOAuth2Client`
- **Parameters**
  - `id` (path) — string **(required)** — Client ID.
- **Request body** (`application/json` — `UpdatePbxOAuth2ClientRequestContent`) **(required)**
  - `name` — string **(required)** — A name of OAuth2 client.
  - `redirectUri` — array **(required)** — Array of redirect URLs, allowed for this client.
    - _array of_ `string`
- **Response 200** (`UpdatePbxOAuth2ClientResponseContent`)
  - `type` — object **(required)**
  - `result` — PbxOAuth2Client **(required)**
    - `id` — string **(required)**
    - `name` — string **(required)**
    - `redirectUri` — array **(required)**
      - _array of_ `string`
    - `secret` — string **(required)**
    - `created` — number **(required)**
    - `origins` — array **(required)**
      - _array of_ `string`
    - `accessTokenTtl` — number **(required)**
- Errors: `400`, `401`, `403`, `404`

#### `DELETE` `/api/v1/pbx/applications/oauth2/{id}/`

Update OAuth2 client in the PBX.

- operationId: `DeletePbxOAuth2Client`
- **Parameters**
  - `id` (path) — string **(required)** — Client ID.
- **Response 200** (`DeletePbxOAuth2ClientResponseContent`)
  - `type` — object **(required)**
  - `result` — string **(required)**
- Errors: `401`, `403`, `404`

### User

#### `GET` `/api/v1/personal/info/`

- operationId: `GetPersonalInfo`
- **Parameters**
  - `filter[extension][]` (query) — array
  - `filter[id][]` (query) — array
  - `filter[officePhone][]` (query) — array
  - `filter[mobilePhone][]` (query) — array
  - `filter[name][]` (query) — array
  - `filter[email][]` (query) — array
  - `filter[role][]` (query) — array
  - `filter[dialplan][]` (query) — array
  - `filter[faxDialplan][]` (query) — array
  - `filter[department][]` (query) — array
  - `filter[login][]` (query) — array
  - `filter[groupDn][]` (query) — array
  - `filter[pbxDn][]` (query) — array
  - `filter[licenseType][]` (query) — array
  - `fields` (query) — array
  - `searchFields` (query) — array
  - `search` (query) — string
  - `sort` (query) — string — The field to sort by. The PBX sorts by one field; the direction is `dir`. `/Personal/Info/` returns the caller's own card and does not document sorting. _(enum: `extension`, `officePhone`, `mobilePhone`, `name`, `email`, `role`, `groupDn`, `language`, `dialplan`, `faxDialplan`, `department`, `login`, … (+5))_
  - `start` (query) — number
  - `count` (query) — number
  - `dir` (query) — string _(enum: `asc`, `desc`)_
  - `searchStrategy` (query) — string _(enum: `contain`, `startsWith`)_
- **Response 200** (`GetPersonalInfoResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — PbxColleague **(required)**
    - `id` — string **(required)**
    - `name` — string
    - `login` — string
    - `extension` — string **(required)**
    - `officePhone` — string
    - `mobilePhone` — string
    - `faxNumber` — string
    - `email` — string
    - `pbxDn` — string **(required)**
    - `pbx` — string **(required)**
    - `role` — string **(required)** _(enum: `admin`, `user`, `fax`, `park_orbit`, `room`)_
    - `groupName` — string **(required)**
    - `groupDn` — string **(required)**
    - `language` — string **(required)**
    - `dialplan` — string **(required)**
    - `faxDialplan` — string **(required)**
    - `department` — string
    - `picture` — string **(required)**
    - `sourceId` — string
    - `licenseType` — string **(required)** _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
    - `jid` — string **(required)**
- Errors: `401`, `403`

#### `PUT` `/api/v1/user/{extension}/presence/`

- operationId: `SetUserPresence`
- **Parameters**
  - `extension` (path) — string **(required)** — The target user's extension (not its user id).
- **Request body** (`application/json` — `SetUserPresenceRequestContent`) **(required)**
  - `status` — string **(required)** _(enum: `available`, `away`, `dnd`, `mur`)_
  - `message` — string — Free-text status message. Empty or absent clears it.
  - `until` — string — When the status expires, as `dd/MM/yyyy HH:mm` in UTC, e.g. `19/09/2017 11:30`. Must be in the future. Empty or absent means no expiry.
  - `source` — string — What sets the presence, e.g. `wp` (phone) or the name of an integration: any string of at most 255 bytes (UTF-8), surrounding whitespace removed. Every write sets it: absent or empty clears the stored source, so send it on every write that should keep one. Read back as `source` of the user's presence, `""` when not set.
- **Response 200** (`SetUserPresenceResponseContent`)
  - `type` — string **(required)** _(enum: `result`, `error`)_
  - `result` — string **(required)** _(enum: `Success`)_
- Errors: `400`, `401`, `403`, `404`

### Call Control

#### `POST` `/api/v2/call-control/answer/`

- operationId: `CallControlAnswer`
- **Parameters**
  - `user` (query) — string — Extension, login or email. Only users with root admin authorization can specify a different user. By default, the authorized user will be used. Optional parameter.
- **Request body** (`application/json` — `CallControlAnswerRequestContent`) **(required)**
  - `sipCallId` — string **(required)** — Call identifier. For makecall action it is not required, for other actions it is required. _(pattern=^[0-9a-zA-Z\-]+$)_
  - `device` — string — Can specify the device to answer the call on. If not specified, the default device for the user will be used.
- **Response 200** (`CallControlAnswerResponseContent`)
  - `message` — string — A message describing the result of the call control operation, providing additional details or error information if applicable.
- Errors: `401`, `403`, `404`

#### `POST` `/api/v2/call-control/attendant-transfer/`

- operationId: `CallControlAttendantTransfer`
- **Parameters**
  - `user` (query) — string — Extension, login or email. Only users with root admin authorization can specify a different user. By default, the authorized user will be used. Optional parameter.
- **Request body** (`application/json` — `CallControlAttendantTransferRequestContent`) **(required)**
  - `sipCallId` — string **(required)** — Call identifier. For makecall action it is not required, for other actions it is required. _(pattern=^[0-9a-zA-Z\-]+$)_
  - `destination` — string **(required)** — The destination for a call control operation. This can be a phone number, extension, or another valid identifier. _(pattern=^[0-9a-zA-Z\-\+]+$)_
- **Response 200** (`CallControlAttendantTransferResponseContent`)
  - `message` — string — A message describing the result of the call control operation, providing additional details or error information if applicable.
- Errors: `401`, `403`, `404`

#### `POST` `/api/v2/call-control/blind-transfer/`

- operationId: `CallControlBlindTransfer`
- **Parameters**
  - `user` (query) — string — Extension, login or email. Only users with root admin authorization can specify a different user. By default, the authorized user will be used. Optional parameter.
- **Request body** (`application/json` — `CallControlBlindTransferRequestContent`) **(required)**
  - `sipCallId` — string **(required)** — Call identifier. For makecall action it is not required, for other actions it is required. _(pattern=^[0-9a-zA-Z\-]+$)_
  - `destination` — string **(required)** — The destination for a call control operation. This can be a phone number, extension, or another valid identifier. _(pattern=^[0-9a-zA-Z\-\+]+$)_
- **Response 200** (`CallControlBlindTransferResponseContent`)
  - `message` — string — A message describing the result of the call control operation, providing additional details or error information if applicable.
- Errors: `401`, `403`, `404`

#### `POST` `/api/v2/call-control/dtmf/`

- operationId: `CallControlDtmf`
- **Parameters**
  - `user` (query) — string — Extension, login or email. Only users with root admin authorization can specify a different user. By default, the authorized user will be used. Optional parameter.
- **Request body** (`application/json` — `CallControlDtmfRequestContent`) **(required)**
  - `sipCallId` — string **(required)** — Call identifier. For makecall action it is not required, for other actions it is required. _(pattern=^[0-9a-zA-Z\-]+$)_
  - `digits` — string **(required)** — DTMF digits. Allowed characters: 0-9, *, # _(pattern=^[0-9*#]+$)_
- **Response 200** (`CallControlDtmfResponseContent`)
  - `message` — string — A message describing the result of the call control operation, providing additional details or error information if applicable.
- Errors: `401`, `403`, `404`

#### `POST` `/api/v2/call-control/hangup/`

- operationId: `CallControlHangup`
- **Parameters**
  - `user` (query) — string — Extension, login or email. Only users with root admin authorization can specify a different user. By default, the authorized user will be used. Optional parameter.
- **Request body** (`application/json` — `CallControlHangupRequestContent`) **(required)**
  - `sipCallId` — string **(required)** — Call identifier. For makecall action it is not required, for other actions it is required. _(pattern=^[0-9a-zA-Z\-]+$)_
  - `reason` — string — Optional reason for the hangup. This can provide additional context for the action taken.
- **Response 200** (`CallControlHangupResponseContent`)
  - `message` — string — A message describing the result of the call control operation, providing additional details or error information if applicable.
- Errors: `401`, `403`, `404`

#### `POST` `/api/v2/call-control/hold/`

- operationId: `CallControlHold`
- **Parameters**
  - `user` (query) — string — Extension, login or email. Only users with root admin authorization can specify a different user. By default, the authorized user will be used. Optional parameter.
- **Request body** (`application/json` — `CallControlHoldRequestContent`) **(required)**
  - `sipCallId` — string **(required)** — Call identifier. For makecall action it is not required, for other actions it is required. _(pattern=^[0-9a-zA-Z\-]+$)_
- **Response 200** (`CallControlHoldResponseContent`)
  - `message` — string — A message describing the result of the call control operation, providing additional details or error information if applicable.
- Errors: `401`, `403`, `404`

#### `GET` `/api/v2/call-control/list-calls/`

- operationId: `ListUserActiveCalls`
- **Parameters**
  - `user` (query) — string — Extension, login or email. Only users with root admin authorization can specify a different user. By default, the authorized user will be used. Optional parameter.
- **Response 200** (`ListUserActiveCallsResponseContent`)
  - `calls` — array **(required)**
    - _array of_ `Call`
      - `sipCallId` — string **(required)**
      - `callerNumber` — string **(required)**
      - `callerName` — string
      - `calleeNumber` — string **(required)**
      - `calleeName` — string
      - `state` — string **(required)**
      - `duration` — number **(required)**
- Errors: `401`, `403`

#### `GET` `/api/v2/call-control/list-devices/`

- operationId: `ListUserDevices`
- **Parameters**
  - `user` (query) — string — Extension, login or email. Only users with root admin authorization can specify a different user. By default, the authorized user will be used. Optional parameter.
- **Response 200** (`ListUserDevicesResponseContent`)
  - `devices` — array **(required)**
    - _array of_ `UserDevice`
      - `userAgent` — string **(required)**
      - `contact` — string **(required)**
      - `active` — boolean **(required)**
  - `activeDevice` — UserDevice **(required)**
    - `userAgent` — string **(required)**
    - `contact` — string **(required)**
    - `active` — boolean **(required)**
- Errors: `401`, `403`

#### `POST` `/api/v2/call-control/make-call/`

- operationId: `CallControlMakeCall`
- **Parameters**
  - `user` (query) — string — Extension, login or email. Only users with root admin authorization can specify a different user. By default, the authorized user will be used. Optional parameter.
- **Request body** (`application/json` — `CallControlMakeCallRequestContent`) **(required)**
  - `destination` — string **(required)** — The destination for a call control operation. This can be a phone number, extension, or another valid identifier. _(pattern=^[0-9a-zA-Z\-\+]+$)_
  - `device` — string — Can specify the device to answer the call on. If not specified, the default device for the user will be used.
- **Response 200** (`CallControlMakeCallResponseContent`)
  - `message` — string — A message describing the result of the call control operation, providing additional details or error information if applicable.
- Errors: `401`, `403`

#### `POST` `/api/v2/call-control/unhold/`

- operationId: `CallControlUnhold`
- **Parameters**
  - `user` (query) — string — Extension, login or email. Only users with root admin authorization can specify a different user. By default, the authorized user will be used. Optional parameter.
- **Request body** (`application/json` — `CallControlUnholdRequestContent`) **(required)**
  - `sipCallId` — string **(required)** — Call identifier. For makecall action it is not required, for other actions it is required. _(pattern=^[0-9a-zA-Z\-]+$)_
- **Response 200** (`CallControlUnholdResponseContent`)
  - `message` — string — A message describing the result of the call control operation, providing additional details or error information if applicable.
- Errors: `401`, `403`, `404`

#### `POST` `/api/v2/call-control/update-contact-info/`

- operationId: `CallControlUpdateContactInfo`
- **Parameters**
  - `user` (query) — string — Extension, login or email. Only users with root admin authorization can specify a different user. By default, the authorized user will be used. Optional parameter.
- **Request body** (`application/json` — `CallControlUpdateContactInfoRequestContent`) **(required)**
  - `sipCallId` — string **(required)** — Call identifier. For makecall action it is not required, for other actions it is required. _(pattern=^[0-9a-zA-Z\-]+$)_
  - `name` — string — Contact name
  - `phone` — string — Phone number
- **Response 200** (`CallControlUpdateContactInfoResponseContent`)
  - `message` — string — A message describing the result of the call control operation, providing additional details or error information if applicable.
- Errors: `401`, `403`, `404`

### Schemas appendix — Cloud PBX Server API

<details><summary>135 component schemas</summary>

**`AclGroup`**

- `id` — number **(required)**
- `name` — string **(required)**
- `dn` — string **(required)**
- `wcgrp` — string **(required)**
- `inherits` — string **(required)**
- `rules` — array **(required)**
  - _array of_ `AclGroupRule`
    - `ability` — string _(enum: `use`, `nouse`, `can`, `cannot`, `yes`, `no`)_
    - `group` — string
    - `rule` — string
- `adminRules` — string **(required)**

**`AclGroupAdminRule`**

- `operation` — string
- `subject` — string

**`AclGroupPermission`**

- `ability` — string **(required)** _(enum: `use`, `nouse`, `can`, `cannot`, `yes`, `no`)_
- `key` — string **(required)**
- `name` — string **(required)**
- `containSubGroups` — boolean **(required)**
- `groups` — array **(required)**
  - _array of_ `AclGroupPermissionItem`
    - `groupDn` — string **(required)**
    - `groupName` — string **(required)**
    - `access` — boolean **(required)**
    - `subGroups` — array **(required)**
      - _array of_ `AclGroupPermissionFlatItem`
        - _(nesting depth limit — see `AclGroupPermissionFlatItem` in the Schemas appendix)_

**`AclGroupPermissionAbility`**

- string _(enum: `use`, `nouse`, `can`, `cannot`, `yes`, `no`)_

**`AclGroupPermissionFlatItem`**

- `groupDn` — string **(required)**
- `groupName` — string **(required)**
- `access` — boolean **(required)**

**`AclGroupPermissionItem`**

- `groupDn` — string **(required)**
- `groupName` — string **(required)**
- `access` — boolean **(required)**
- `subGroups` — array **(required)**
  - _array of_ `AclGroupPermissionFlatItem`
    - `groupDn` — string **(required)**
    - `groupName` — string **(required)**
    - `access` — boolean **(required)**

**`AclGroupRule`**

- `ability` — string _(enum: `use`, `nouse`, `can`, `cannot`, `yes`, `no`)_
- `group` — string
- `rule` — string

**`AclGroupWithAdminRules`**

- `dn` — string **(required)**
- `id` — string
- `name` — string
- `adminRules` — array
  - _array of_ `AclGroupAdminRule`
    - `operation` — string
    - `subject` — string

**`Call`**

- `sipCallId` — string **(required)**
- `callerNumber` — string **(required)**
- `callerName` — string
- `calleeNumber` — string **(required)**
- `calleeName` — string
- `state` — string **(required)**
- `duration` — number **(required)**

**`CallControlAnswerRequestContent`**

- `sipCallId` — string **(required)** — Call identifier. For makecall action it is not required, for other actions it is required. _(pattern=^[0-9a-zA-Z\-]+$)_
- `device` — string — Can specify the device to answer the call on. If not specified, the default device for the user will be used.

**`CallControlAnswerResponseContent`**

- `message` — string — A message describing the result of the call control operation, providing additional details or error information if applicable.

**`CallControlAttendantTransferRequestContent`**

- `sipCallId` — string **(required)** — Call identifier. For makecall action it is not required, for other actions it is required. _(pattern=^[0-9a-zA-Z\-]+$)_
- `destination` — string **(required)** — The destination for a call control operation. This can be a phone number, extension, or another valid identifier. _(pattern=^[0-9a-zA-Z\-\+]+$)_

**`CallControlAttendantTransferResponseContent`**

- `message` — string — A message describing the result of the call control operation, providing additional details or error information if applicable.

**`CallControlBlindTransferRequestContent`**

- `sipCallId` — string **(required)** — Call identifier. For makecall action it is not required, for other actions it is required. _(pattern=^[0-9a-zA-Z\-]+$)_
- `destination` — string **(required)** — The destination for a call control operation. This can be a phone number, extension, or another valid identifier. _(pattern=^[0-9a-zA-Z\-\+]+$)_

**`CallControlBlindTransferResponseContent`**

- `message` — string — A message describing the result of the call control operation, providing additional details or error information if applicable.

**`CallControlDtmfRequestContent`**

- `sipCallId` — string **(required)** — Call identifier. For makecall action it is not required, for other actions it is required. _(pattern=^[0-9a-zA-Z\-]+$)_
- `digits` — string **(required)** — DTMF digits. Allowed characters: 0-9, *, # _(pattern=^[0-9*#]+$)_

**`CallControlDtmfResponseContent`**

- `message` — string — A message describing the result of the call control operation, providing additional details or error information if applicable.

**`CallControlHangupRequestContent`**

- `sipCallId` — string **(required)** — Call identifier. For makecall action it is not required, for other actions it is required. _(pattern=^[0-9a-zA-Z\-]+$)_
- `reason` — string — Optional reason for the hangup. This can provide additional context for the action taken.

**`CallControlHangupResponseContent`**

- `message` — string — A message describing the result of the call control operation, providing additional details or error information if applicable.

**`CallControlHoldRequestContent`**

- `sipCallId` — string **(required)** — Call identifier. For makecall action it is not required, for other actions it is required. _(pattern=^[0-9a-zA-Z\-]+$)_

**`CallControlHoldResponseContent`**

- `message` — string — A message describing the result of the call control operation, providing additional details or error information if applicable.

**`CallControlMakeCallRequestContent`**

- `destination` — string **(required)** — The destination for a call control operation. This can be a phone number, extension, or another valid identifier. _(pattern=^[0-9a-zA-Z\-\+]+$)_
- `device` — string — Can specify the device to answer the call on. If not specified, the default device for the user will be used.

**`CallControlMakeCallResponseContent`**

- `message` — string — A message describing the result of the call control operation, providing additional details or error information if applicable.

**`CallControlUnholdRequestContent`**

- `sipCallId` — string **(required)** — Call identifier. For makecall action it is not required, for other actions it is required. _(pattern=^[0-9a-zA-Z\-]+$)_

**`CallControlUnholdResponseContent`**

- `message` — string — A message describing the result of the call control operation, providing additional details or error information if applicable.

**`CallControlUpdateContactInfoRequestContent`**

- `sipCallId` — string **(required)** — Call identifier. For makecall action it is not required, for other actions it is required. _(pattern=^[0-9a-zA-Z\-]+$)_
- `name` — string — Contact name
- `phone` — string — Phone number

**`CallControlUpdateContactInfoResponseContent`**

- `message` — string — A message describing the result of the call control operation, providing additional details or error information if applicable.

**`CallQueuesSettingsMember`**

- `name` — string **(required)**
- `stateInterface` — string **(required)**
- `membership` — string **(required)**
- `penalty` — string **(required)**
- `callsTaken` — string **(required)**
- `lastCall` — string **(required)**
- `isInCall` — string **(required)**
- `status` — string **(required)**
- `paused` — string **(required)**
- `actionID` — string **(required)**

**`ChannelNotFoundExceptionResponseContent`**

- `type` — object **(required)**
- `reason` — string **(required)**

**`CreatePbxAclGroupRequestContent`**

- `name` — string **(required)**
- `inherits` — string
- `wcgrp` — string
- `rules` — array **(required)**
  - _array of_ `AclGroupRule`
    - `ability` — string _(enum: `use`, `nouse`, `can`, `cannot`, `yes`, `no`)_
    - `group` — string
    - `rule` — string

**`CreatePbxAclGroupResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — AclGroup **(required)**
  - `id` — number **(required)**
  - `name` — string **(required)**
  - `dn` — string **(required)**
  - `wcgrp` — string **(required)**
  - `inherits` — string **(required)**
  - `rules` — array **(required)**
    - _array of_ `AclGroupRule`
      - `ability` — string _(enum: `use`, `nouse`, `can`, `cannot`, `yes`, `no`)_
      - `group` — string
      - `rule` — string
  - `adminRules` — string **(required)**

**`CreatePbxColleagueRequestContent`**

- `extension` — string **(required)**
- `name` — string **(required)**
- `officePhone` — string
- `mobilePhone` — string
- `faxNumber` — string
- `email` — string
- `role` — string _(enum: `admin`, `user`, `fax`, `park_orbit`, `room`)_
- `groupDn` — string
- `language` — string
- `dialplan` — string
- `faxDialplan` — string
- `department` — string
- `login` — string
- `password` — string
- `sipPassword` — string
- `licenseType` — string _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_

**`CreatePbxColleagueResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — PbxColleague **(required)**
  - `id` — string **(required)**
  - `name` — string
  - `login` — string
  - `extension` — string **(required)**
  - `officePhone` — string
  - `mobilePhone` — string
  - `faxNumber` — string
  - `email` — string
  - `pbxDn` — string **(required)**
  - `pbx` — string **(required)**
  - `role` — string **(required)** _(enum: `admin`, `user`, `fax`, `park_orbit`, `room`)_
  - `groupName` — string **(required)**
  - `groupDn` — string **(required)**
  - `language` — string **(required)**
  - `dialplan` — string **(required)**
  - `faxDialplan` — string **(required)**
  - `department` — string
  - `picture` — string **(required)**
  - `sourceId` — string
  - `licenseType` — string **(required)** _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
  - `jid` — string **(required)**

**`CreatePbxOAuth2ClientRequestContent`**

- `name` — string **(required)** — A name of OAuth2 client.
- `redirectUri` — array **(required)** — Array of redirect URLs, allowed for this client.
  - _array of_ `string`
- `expireTime` — number **(required)** — Timestamp for expiration of the OAuth2 application. Should not exceed 1 year.

**`CreatePbxOAuth2ClientResponseContent`**

- `type` — object **(required)**
- `result` — PbxOAuth2Client **(required)**
  - `id` — string **(required)**
  - `name` — string **(required)**
  - `redirectUri` — array **(required)**
    - _array of_ `string`
  - `secret` — string **(required)**
  - `created` — number **(required)**
  - `origins` — array **(required)**
    - _array of_ `string`
  - `accessTokenTtl` — number **(required)**

**`DeletePbxAclGroupResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — string **(required)** _(default=Success)_

**`DeletePbxColleagueResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — string **(required)** _(default=Success)_

**`DeletePbxOAuth2ClientResponseContent`**

- `type` — object **(required)**
- `result` — string **(required)**

**`DeleteUserVoicemailsResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — any — See PbxVoicemailChangeResult.

**`DeleteVoicemailsResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — any — See PbxVoicemailChangeResult.

**`GetCallQueuesSettingsResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — GetCallQueuesSettingsResult **(required)**
  - `id` — number **(required)**
  - `name` — string **(required)**
  - `members` — array **(required)**
    - _array of_ `CallQueuesSettingsMember`
      - `name` — string **(required)**
      - `stateInterface` — string **(required)**
      - `membership` — string **(required)**
      - `penalty` — string **(required)**
      - `callsTaken` — string **(required)**
      - `lastCall` — string **(required)**
      - `isInCall` — string **(required)**
      - `status` — string **(required)**
      - `paused` — string **(required)**
      - `actionID` — string **(required)**

**`GetCallQueuesSettingsResult`**

- `id` — number **(required)**
- `name` — string **(required)**
- `members` — array **(required)**
  - _array of_ `CallQueuesSettingsMember`
    - `name` — string **(required)**
    - `stateInterface` — string **(required)**
    - `membership` — string **(required)**
    - `penalty` — string **(required)**
    - `callsTaken` — string **(required)**
    - `lastCall` — string **(required)**
    - `isInCall` — string **(required)**
    - `status` — string **(required)**
    - `paused` — string **(required)**
    - `actionID` — string **(required)**

**`GetColleagueByIdResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — PbxColleague **(required)**
  - `id` — string **(required)**
  - `name` — string
  - `login` — string
  - `extension` — string **(required)**
  - `officePhone` — string
  - `mobilePhone` — string
  - `faxNumber` — string
  - `email` — string
  - `pbxDn` — string **(required)**
  - `pbx` — string **(required)**
  - `role` — string **(required)** _(enum: `admin`, `user`, `fax`, `park_orbit`, `room`)_
  - `groupName` — string **(required)**
  - `groupDn` — string **(required)**
  - `language` — string **(required)**
  - `dialplan` — string **(required)**
  - `faxDialplan` — string **(required)**
  - `department` — string
  - `picture` — string **(required)**
  - `sourceId` — string
  - `licenseType` — string **(required)** _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
  - `jid` — string **(required)**

**`GetDepartmentsResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — GetDepartmentsResult **(required)**
  - `records` — array **(required)**
    - _array of_ `PbxDepartment`
      - `id` — string **(required)** — Department id.
      - `name` — string **(required)** — Department name.
      - `users` — array — User extensions in this department.
        - _array of_ `string`
      - `items` — array — Child departments (recursive).
        - _(nesting depth limit — see `PbxDepartment` in the Schemas appendix)_

**`GetDepartmentsResult`**

- `records` — array **(required)**
  - _array of_ `PbxDepartment`
    - `id` — string **(required)** — Department id.
    - `name` — string **(required)** — Department name.
    - `users` — array — User extensions in this department.
      - _array of_ `string`
    - `items` — array — Child departments (recursive).
      - _array of_ `PbxDepartment`
        - _(nesting depth limit — see `PbxDepartment` in the Schemas appendix)_

**`GetPbxAclGroupsPermissionsResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — array **(required)**
  - _array of_ `AclGroupPermission`
    - `ability` — string **(required)** _(enum: `use`, `nouse`, `can`, `cannot`, `yes`, `no`)_
    - `key` — string **(required)**
    - `name` — string **(required)**
    - `containSubGroups` — boolean **(required)**
    - `groups` — array **(required)**
      - _array of_ `AclGroupPermissionItem`
        - _(nesting depth limit — see `AclGroupPermissionItem` in the Schemas appendix)_

**`GetPbxCallGroupsResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — GetPbxCallGroupsResult **(required)**
  - `records` — array **(required)**
    - _array of_ `PbxCallGroup`
      - `id` — number **(required)**
      - `title` — string **(required)**
      - `members` — array **(required)**
        - _array of_ `string`
      - `settings` — PbxCallGroupSettings **(required)**
        - _(nesting depth limit — see `PbxCallGroupSettings` in the Schemas appendix)_
  - `total` — number **(required)**

**`GetPbxCallGroupsResult`**

- `records` — array **(required)**
  - _array of_ `PbxCallGroup`
    - `id` — number **(required)**
    - `title` — string **(required)**
    - `members` — array **(required)**
      - _array of_ `string`
    - `settings` — PbxCallGroupSettings **(required)**
      - `queueManager` — string
      - `cid` — string
      - `autoPause` — string
      - `autoPauseTime` — number
      - `autoPauseDelay` — number
      - `autoPauseBusy` — boolean
      - `autoPauseUnAvail` — boolean
      - `maxLen` — number
      - `retry` — number
      - `ringInUse` — boolean
      - `strategy` — string
      - `defaultPriority` — number
      - `timeout` — number
      - `weight` — number
      - `wrapUpTime` — number
      - `rule` — string
      - `announce` — PbxCallGroupAnnounce
        - _(nesting depth limit — see `PbxCallGroupAnnounce` in the Schemas appendix)_
      - `exitAllMembers` — PbxCallGroupExitAllMembers
        - _(nesting depth limit — see `PbxCallGroupExitAllMembers` in the Schemas appendix)_
      - `smsNumber` — string
- `total` — number **(required)**

**`GetPbxCandidatesResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — PbxCandidatesResult **(required)**
  - `networkAddresses` — array **(required)** — Addresses to try, best first; the last one is the PBX domain, e.g. `my-pbx.wildixin.com`.
    - _array of_ `string`
  - `ports` — array **(required)** — HTTPS ports, as strings; always starts with `443`.
    - _array of_ `string`
  - `failovers` — array **(required)** — Failover PBXes, in no guaranteed order: the PBX does not sort them by priority. Empty when there are none.
    - _array of_ `PbxFailoverCandidates`
      - `networkAddresses` — array **(required)**
        - _array of_ `string`
      - `ports` — array **(required)**
        - _array of_ `string`

**`GetPbxColleaguesDir`**

- string _(enum: `asc`, `desc`)_

**`GetPbxColleaguesResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — GetPbxColleaguesResult **(required)**
  - `records` — array **(required)**
    - _array of_ `PbxColleague`
      - `id` — string **(required)**
      - `name` — string
      - `login` — string
      - `extension` — string **(required)**
      - `officePhone` — string
      - `mobilePhone` — string
      - `faxNumber` — string
      - `email` — string
      - `pbxDn` — string **(required)**
      - `pbx` — string **(required)**
      - `role` — string **(required)** _(enum: `admin`, `user`, `fax`, `park_orbit`, `room`)_
      - `groupName` — string **(required)**
      - `groupDn` — string **(required)**
      - `language` — string **(required)**
      - `dialplan` — string **(required)**
      - `faxDialplan` — string **(required)**
      - `department` — string
      - `picture` — string **(required)**
      - `sourceId` — string
      - `licenseType` — string **(required)** _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
      - `jid` — string **(required)**
  - `total` — number **(required)**

**`GetPbxColleaguesResult`**

- `records` — array **(required)**
  - _array of_ `PbxColleague`
    - `id` — string **(required)**
    - `name` — string
    - `login` — string
    - `extension` — string **(required)**
    - `officePhone` — string
    - `mobilePhone` — string
    - `faxNumber` — string
    - `email` — string
    - `pbxDn` — string **(required)**
    - `pbx` — string **(required)**
    - `role` — string **(required)** _(enum: `admin`, `user`, `fax`, `park_orbit`, `room`)_
    - `groupName` — string **(required)**
    - `groupDn` — string **(required)**
    - `language` — string **(required)**
    - `dialplan` — string **(required)**
    - `faxDialplan` — string **(required)**
    - `department` — string
    - `picture` — string **(required)**
    - `sourceId` — string
    - `licenseType` — string **(required)** _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
    - `jid` — string **(required)**
- `total` — number **(required)**

**`GetPbxOAuth2ClientsResponseContent`**

- `type` — object **(required)**
- `result` — GetPbxOAuth2ClientsResult **(required)**
  - `records` — array **(required)**
    - _array of_ `PbxOAuth2ClientListProjection`
      - `id` — string **(required)**
      - `name` — string **(required)**
      - `redirectUri` — array **(required)**
        - _array of_ `string`
      - `secret` — string **(required)**
      - `created` — number **(required)**
      - `expireTime` — number **(required)**

**`GetPbxOAuth2ClientsResult`**

- `records` — array **(required)**
  - _array of_ `PbxOAuth2ClientListProjection`
    - `id` — string **(required)**
    - `name` — string **(required)**
    - `redirectUri` — array **(required)**
      - _array of_ `string`
    - `secret` — string **(required)**
    - `created` — number **(required)**
    - `expireTime` — number **(required)**

**`GetPbxSettingsResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — any **(required)** — PBX settings keyed by name, e.g. `host`, `customSecurePort`, `tlsVersion`, `wmsNetworkRole`.

**`GetPbxZohoCrmStatusResponseContent`**

- `type` — object **(required)**
- `result` — PbxZohoCrmStatus **(required)**
  - `isEnabled` — boolean **(required)** — True when the Zoho PhoneBridge integration is enabled on the PBX.
  - `apiVersion` — string — Zoho PhoneBridge API version, e.g. `3`. Not set if the integration was never enabled.

**`GetPbxesResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — GetPbxesResult **(required)**
  - `records` — array **(required)**
    - _array of_ `Pbx`
      - `ip` — string **(required)**
      - `serial` — string **(required)**
      - `host` — string **(required)**
      - `isServer` — boolean **(required)**
      - `port` — number **(required)**
      - `failOver` — string **(required)**
      - `version` — string **(required)**
      - `isUpdateNeeded` — boolean **(required)**
      - `dn` — string **(required)**

**`GetPbxesResult`**

- `records` — array **(required)**
  - _array of_ `Pbx`
    - `ip` — string **(required)**
    - `serial` — string **(required)**
    - `host` — string **(required)**
    - `isServer` — boolean **(required)**
    - `port` — number **(required)**
    - `failOver` — string **(required)**
    - `version` — string **(required)**
    - `isUpdateNeeded` — boolean **(required)**
    - `dn` — string **(required)**

**`GetPersonalFeaturesResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — any **(required)** — Feature groups keyed by name, e.g. `{"personal": {...}, "telephony": {...}}`.

**`GetPersonalInfoResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — PbxColleague **(required)**
  - `id` — string **(required)**
  - `name` — string
  - `login` — string
  - `extension` — string **(required)**
  - `officePhone` — string
  - `mobilePhone` — string
  - `faxNumber` — string
  - `email` — string
  - `pbxDn` — string **(required)**
  - `pbx` — string **(required)**
  - `role` — string **(required)** _(enum: `admin`, `user`, `fax`, `park_orbit`, `room`)_
  - `groupName` — string **(required)**
  - `groupDn` — string **(required)**
  - `language` — string **(required)**
  - `dialplan` — string **(required)**
  - `faxDialplan` — string **(required)**
  - `department` — string
  - `picture` — string **(required)**
  - `sourceId` — string
  - `licenseType` — string **(required)** _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
  - `jid` — string **(required)**

**`GetPersonalSettingsResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — any **(required)** — Settings groups keyed by name.

**`ListColleaguesResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — ListColleaguesResult **(required)**
  - `total` — number **(required)** — Total number of matching colleagues (before start/count paging).
  - `records` — array **(required)**
    - _array of_ `PbxListedColleague`
      - `id` — string
      - `name` — any
      - `login` — string
      - `extension` — any
      - `officePhone` — any
      - `mobilePhone` — any
      - `faxNumber` — any
      - `email` — any
      - `pbxDn` — string
      - `pbx` — string
      - `role` — string _(enum: `admin`, `user`, `fax`, `park_orbit`, `room`)_
      - `groupName` — string
      - `groupDn` — string
      - `language` — string
      - `dialplan` — string
      - `faxDialplan` — string
      - `department` — any
      - `picture` — any
      - `sourceId` — string
      - `licenseType` — string _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
      - `jid` — string

**`ListColleaguesResult`**

- `total` — number **(required)** — Total number of matching colleagues (before start/count paging).
- `records` — array **(required)**
  - _array of_ `PbxListedColleague`
    - `id` — string
    - `name` — any
    - `login` — string
    - `extension` — any
    - `officePhone` — any
    - `mobilePhone` — any
    - `faxNumber` — any
    - `email` — any
    - `pbxDn` — string
    - `pbx` — string
    - `role` — string _(enum: `admin`, `user`, `fax`, `park_orbit`, `room`)_
    - `groupName` — string
    - `groupDn` — string
    - `language` — string
    - `dialplan` — string
    - `faxDialplan` — string
    - `department` — any
    - `picture` — any
    - `sourceId` — string
    - `licenseType` — string _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
    - `jid` — string

**`ListContactsResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — ListContactsResult
  - `total` — number
  - `records` — array **(required)**
    - _array of_ `PbxPhonebookContact`
      - `id` — string
      - `source_id` — string
      - `phonebook_id` — string
      - `owner_id` — string
      - `group_id` — string
      - `type` — string
      - `name_prefix` — string
      - `name` — string
      - `organization` — string
      - `department` — string
      - `picture` — string
      - `extension` — string
      - `office` — string
      - `mobile` — string
      - `phone` — string
      - `home` — string
      - `home_mobile` — string
      - `fax` — string
      - `shortcut` — string
      - `email` — string
      - `address` — string
      - `city` — string
      - `postal_code` — string
      - `province` — string
      - `country` — string
      - `note` — string

**`ListContactsResult`**

- `total` — number
- `records` — array **(required)**
  - _array of_ `PbxPhonebookContact`
    - `id` — string
    - `source_id` — string
    - `phonebook_id` — string
    - `owner_id` — string
    - `group_id` — string
    - `type` — string
    - `name_prefix` — string
    - `name` — string
    - `organization` — string
    - `department` — string
    - `picture` — string
    - `extension` — string
    - `office` — string
    - `mobile` — string
    - `phone` — string
    - `home` — string
    - `home_mobile` — string
    - `fax` — string
    - `shortcut` — string
    - `email` — string
    - `address` — string
    - `city` — string
    - `postal_code` — string
    - `province` — string
    - `country` — string
    - `note` — string

**`ListPbxAclGroupsResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — ListPbxAclGroupsResult **(required)**
  - `records` — array **(required)**
    - _array of_ `AclGroupWithAdminRules`
      - `dn` — string **(required)**
      - `id` — string
      - `name` — string
      - `adminRules` — array
        - _(nesting depth limit — see `AclGroupAdminRule` in the Schemas appendix)_

**`ListPbxAclGroupsResult`**

- `records` — array **(required)**
  - _array of_ `AclGroupWithAdminRules`
    - `dn` — string **(required)**
    - `id` — string
    - `name` — string
    - `adminRules` — array
      - _array of_ `AclGroupAdminRule`
        - _(nesting depth limit — see `AclGroupAdminRule` in the Schemas appendix)_

**`ListPbxGroupsResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — ListPbxGroupsResult **(required)**
  - `total` — number **(required)**
  - `records` — array **(required)**
    - _array of_ `PbxGroup`
      - `dn` — string **(required)** — Example: gid=14082460,o=com0,dc=wildix
      - `id` — string **(required)** — Example: 14082460
      - `name` — string **(required)** — Example: Admin
      - `wcgrp` — string

**`ListPbxGroupsResult`**

- `total` — number **(required)**
- `records` — array **(required)**
  - _array of_ `PbxGroup`
    - `dn` — string **(required)** — Example: gid=14082460,o=com0,dc=wildix
    - `id` — string **(required)** — Example: 14082460
    - `name` — string **(required)** — Example: Admin
    - `wcgrp` — string

**`ListPhonebooksResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — ListPhonebooksResult
  - `total` — number **(required)**
  - `records` — array **(required)** — Sorted by name.
    - _array of_ `PbxPhonebook`
      - `id` — string
      - `name` — string
      - `type` — string _(enum: `1`, `2`, `3`)_
      - `owner_id` — string — The owner's user id; `0` for a book with no owner.
      - `contacts_cnt` — string — How many contacts the book holds.

**`ListPhonebooksResult`**

- `total` — number **(required)**
- `records` — array **(required)** — Sorted by name.
  - _array of_ `PbxPhonebook`
    - `id` — string
    - `name` — string
    - `type` — string _(enum: `1`, `2`, `3`)_
    - `owner_id` — string — The owner's user id; `0` for a book with no owner.
    - `contacts_cnt` — string — How many contacts the book holds.

**`ListUserActiveCallsResponseContent`**

- `calls` — array **(required)**
  - _array of_ `Call`
    - `sipCallId` — string **(required)**
    - `callerNumber` — string **(required)**
    - `callerName` — string
    - `calleeNumber` — string **(required)**
    - `calleeName` — string
    - `state` — string **(required)**
    - `duration` — number **(required)**

**`ListUserDevicesResponseContent`**

- `devices` — array **(required)**
  - _array of_ `UserDevice`
    - `userAgent` — string **(required)**
    - `contact` — string **(required)**
    - `active` — boolean **(required)**
- `activeDevice` — UserDevice **(required)**
  - `userAgent` — string **(required)**
  - `contact` — string **(required)**
  - `active` — boolean **(required)**

**`ListUserVoicemailsResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — PbxVoicemailsResult **(required)**
  - `total` — number **(required)**
  - `records` — array **(required)** — Newest first (by origtime).
    - _array of_ `PbxVoicemail`
      - `msg_id` — string **(required)** — Message id; what `{ids}` takes. Always set.
      - `folder` — string **(required)** _(enum: `INBOX`, `Old`)_
      - `file` — string **(required)** — Metadata file name, e.g. `msg0002.txt`.
      - `path` — string **(required)** — Audio path under `/spoolview/voicemail/`, e.g. `379/INBOX/msg1452598652-1720752116.mp3`. Empty when there is no audio.
      - `duration` — string — Duration in seconds, as a string.
      - `origtime` — string — Recording time in Unix seconds, as a string.
      - `origdate` — string — Human-readable recording time, e.g. `Tue Jan 12 11:37:29 AM UTC 2016`.
      - `callerid` — string — Caller id, e.g. `Sergey Sinina <319>`.
      - `origmailbox` — string — Mailbox the message was left in.
      - `exten` — string
      - `context` — string
      - `macrocontext` — string
      - `priority` — string
      - `callerchan` — string
      - `rdnis` — string
      - `category` — string
      - `flag` — string
      - `missed` — string
      - `callerlang` — string
      - `cds_upload_status` — string — CDS upload state, e.g. `success` or `failed`, when CDS storage is used.
      - `converted_format` — string — Format of the converted audio, e.g. `mp3` or `wav`, when converted.
      - `url` — string

**`ListVoicemailsResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — PbxVoicemailsResult **(required)**
  - `total` — number **(required)**
  - `records` — array **(required)** — Newest first (by origtime).
    - _array of_ `PbxVoicemail`
      - `msg_id` — string **(required)** — Message id; what `{ids}` takes. Always set.
      - `folder` — string **(required)** _(enum: `INBOX`, `Old`)_
      - `file` — string **(required)** — Metadata file name, e.g. `msg0002.txt`.
      - `path` — string **(required)** — Audio path under `/spoolview/voicemail/`, e.g. `379/INBOX/msg1452598652-1720752116.mp3`. Empty when there is no audio.
      - `duration` — string — Duration in seconds, as a string.
      - `origtime` — string — Recording time in Unix seconds, as a string.
      - `origdate` — string — Human-readable recording time, e.g. `Tue Jan 12 11:37:29 AM UTC 2016`.
      - `callerid` — string — Caller id, e.g. `Sergey Sinina <319>`.
      - `origmailbox` — string — Mailbox the message was left in.
      - `exten` — string
      - `context` — string
      - `macrocontext` — string
      - `priority` — string
      - `callerchan` — string
      - `rdnis` — string
      - `category` — string
      - `flag` — string
      - `missed` — string
      - `callerlang` — string
      - `cds_upload_status` — string — CDS upload state, e.g. `success` or `failed`, when CDS storage is used.
      - `converted_format` — string — Format of the converted audio, e.g. `mp3` or `wav`, when converted.
      - `url` — string

**`NotificationsOutputResult`**

- `requestId` — string **(required)**

**`NotificationsRequestContent`**

- `from` — string **(required)** — Information about the source of the notification. For example, the name of the camera.
- `notificationType` — string **(required)** — Type of the alert that is generated.
- `event` — string **(required)** — Information about the event. What happened.
- `broadcastMessage` — string **(required)** — The message for announcing into a conference.
- `broadcastId` — string **(required)** — The broadcast ID to which the message will be sent. _(pattern=^[0-9a-z]{12}$; minLen=12; maxLen=12)_
- `playFrequency` — number — How often (each N seconds) a request has to be repeated.
- `confirmationTimeout` — number — How many seconds the request should wait for the confirmation after the start.
- `queueTimeout` — number — How many seconds the queued request should wait for starting processing.
- `origin` — string — Indicates the source of the request.
- `priority` — number — The priority of the notification.
- `customRid` — string — The custom request ID.
- `skipTranscribe` — boolean — Skip notification transcribing.
- `skills` — array — A list of LDAP department names to filter notification recipients within the broadcast. Empty or absent means no filtering — message plays to all subscribers in the broadcast. _(maxItems=50)_
  - _array of_ `string`

**`NotificationsResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — NotificationsOutputResult **(required)**
  - `requestId` — string **(required)**

**`OriginateCallRequestContent`**

- `number` — string **(required)** — The phone number.
- `name` — string — The name
- `postpone` — string — Date of sending the delayed message. (14/07/2015 15:35)

**`OriginateCallResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — string **(required)** _(enum: `Success`)_

**`OriginateRequestContent`**

- `channel` — string **(required)**
- `exten` — string
- `context` — string
- `priority` — string
- `application` — string
- `data` — string
- `timeout` — string
- `callerid` — string
- `variable` — string
- `account` — string
- `async` — string
- `actionid` — string
- `earlyMedia` — boolean — If true, the PBX listens to the early media (183 Session Progress) of the callee and starts the target of the call only after the answer. The call ends if the callee does not answer within `timeout` (30000 ms by default). Default is false.

**`OriginateResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — string **(required)** _(enum: `Success`)_

**`Pbx`**

- `ip` — string **(required)**
- `serial` — string **(required)**
- `host` — string **(required)**
- `isServer` — boolean **(required)**
- `port` — number **(required)**
- `failOver` — string **(required)**
- `version` — string **(required)**
- `isUpdateNeeded` — boolean **(required)**
- `dn` — string **(required)**

**`PbxCallGroup`**

- `id` — number **(required)**
- `title` — string **(required)**
- `members` — array **(required)**
  - _array of_ `string`
- `settings` — PbxCallGroupSettings **(required)**
  - `queueManager` — string
  - `cid` — string
  - `autoPause` — string
  - `autoPauseTime` — number
  - `autoPauseDelay` — number
  - `autoPauseBusy` — boolean
  - `autoPauseUnAvail` — boolean
  - `maxLen` — number
  - `retry` — number
  - `ringInUse` — boolean
  - `strategy` — string
  - `defaultPriority` — number
  - `timeout` — number
  - `weight` — number
  - `wrapUpTime` — number
  - `rule` — string
  - `announce` — PbxCallGroupAnnounce
    - `frequency` — number
    - `holdTime` — string
    - `roundSeconds` — number
  - `exitAllMembers` — PbxCallGroupExitAllMembers
    - `busy` — boolean
    - `paused` — boolean
    - `ringing` — boolean
  - `smsNumber` — string

**`PbxCallGroupAnnounce`**

- `frequency` — number
- `holdTime` — string
- `roundSeconds` — number

**`PbxCallGroupExitAllMembers`**

- `busy` — boolean
- `paused` — boolean
- `ringing` — boolean

**`PbxCallGroupSettings`**

- `queueManager` — string
- `cid` — string
- `autoPause` — string
- `autoPauseTime` — number
- `autoPauseDelay` — number
- `autoPauseBusy` — boolean
- `autoPauseUnAvail` — boolean
- `maxLen` — number
- `retry` — number
- `ringInUse` — boolean
- `strategy` — string
- `defaultPriority` — number
- `timeout` — number
- `weight` — number
- `wrapUpTime` — number
- `rule` — string
- `announce` — PbxCallGroupAnnounce
  - `frequency` — number
  - `holdTime` — string
  - `roundSeconds` — number
- `exitAllMembers` — PbxCallGroupExitAllMembers
  - `busy` — boolean
  - `paused` — boolean
  - `ringing` — boolean
- `smsNumber` — string

**`PbxCandidatesResult`**

- `networkAddresses` — array **(required)** — Addresses to try, best first; the last one is the PBX domain, e.g. `my-pbx.wildixin.com`.
  - _array of_ `string`
- `ports` — array **(required)** — HTTPS ports, as strings; always starts with `443`.
  - _array of_ `string`
- `failovers` — array **(required)** — Failover PBXes, in no guaranteed order: the PBX does not sort them by priority. Empty when there are none.
  - _array of_ `PbxFailoverCandidates`
    - `networkAddresses` — array **(required)**
      - _array of_ `string`
    - `ports` — array **(required)**
      - _array of_ `string`

**`PbxColleague`**

- `id` — string **(required)**
- `name` — string
- `login` — string
- `extension` — string **(required)**
- `officePhone` — string
- `mobilePhone` — string
- `faxNumber` — string
- `email` — string
- `pbxDn` — string **(required)**
- `pbx` — string **(required)**
- `role` — string **(required)** _(enum: `admin`, `user`, `fax`, `park_orbit`, `room`)_
- `groupName` — string **(required)**
- `groupDn` — string **(required)**
- `language` — string **(required)**
- `dialplan` — string **(required)**
- `faxDialplan` — string **(required)**
- `department` — string
- `picture` — string **(required)**
- `sourceId` — string
- `licenseType` — string **(required)** _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
- `jid` — string **(required)**

**`PbxColleagueRole`**

- string _(enum: `admin`, `user`, `fax`, `park_orbit`, `room`)_

**`PbxColleaguesQueryField`**

- string _(enum: `extension`, `officePhone`, `mobilePhone`, `name`, `email`, `role`, `groupDn`, `language`, `dialplan`, `faxDialplan`, `department`, `login`, … (+5))_

**`PbxColleaguesSearchStrategy`**

- string _(enum: `contain`, `startsWith`)_

**`PbxDepartment`**

- `id` — string **(required)** — Department id.
- `name` — string **(required)** — Department name.
- `users` — array — User extensions in this department.
  - _array of_ `string`
- `items` — array — Child departments (recursive).
  - _array of_ `PbxDepartment`
    - _(nesting depth limit — see `PbxDepartment` in the Schemas appendix)_

**`PbxFailoverCandidates`**

- `networkAddresses` — array **(required)**
  - _array of_ `string`
- `ports` — array **(required)**
  - _array of_ `string`

**`PbxGroup`**

- `dn` — string **(required)** — Example: gid=14082460,o=com0,dc=wildix
- `id` — string **(required)** — Example: 14082460
- `name` — string **(required)** — Example: Admin
- `wcgrp` — string

**`PbxLicenseType`**

- string _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_

**`PbxListedColleague`**

- `id` — string
- `name` — any
- `login` — string
- `extension` — any
- `officePhone` — any
- `mobilePhone` — any
- `faxNumber` — any
- `email` — any
- `pbxDn` — string
- `pbx` — string
- `role` — string _(enum: `admin`, `user`, `fax`, `park_orbit`, `room`)_
- `groupName` — string
- `groupDn` — string
- `language` — string
- `dialplan` — string
- `faxDialplan` — string
- `department` — any
- `picture` — any
- `sourceId` — string
- `licenseType` — string _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
- `jid` — string

**`PbxOAuth2Client`**

- `id` — string **(required)**
- `name` — string **(required)**
- `redirectUri` — array **(required)**
  - _array of_ `string`
- `secret` — string **(required)**
- `created` — number **(required)**
- `origins` — array **(required)**
  - _array of_ `string`
- `accessTokenTtl` — number **(required)**

**`PbxOAuth2ClientListProjection`**

- `id` — string **(required)**
- `name` — string **(required)**
- `redirectUri` — array **(required)**
  - _array of_ `string`
- `secret` — string **(required)**
- `created` — number **(required)**
- `expireTime` — number **(required)**

**`PbxPhonebook`**

- `id` — string
- `name` — string
- `type` — string _(enum: `1`, `2`, `3`)_
- `owner_id` — string — The owner's user id; `0` for a book with no owner.
- `contacts_cnt` — string — How many contacts the book holds.

**`PbxPhonebookContact`**

- `id` — string
- `source_id` — string
- `phonebook_id` — string
- `owner_id` — string
- `group_id` — string
- `type` — string
- `name_prefix` — string
- `name` — string
- `organization` — string
- `department` — string
- `picture` — string
- `extension` — string
- `office` — string
- `mobile` — string
- `phone` — string
- `home` — string
- `home_mobile` — string
- `fax` — string
- `shortcut` — string
- `email` — string
- `address` — string
- `city` — string
- `postal_code` — string
- `province` — string
- `country` — string
- `note` — string

**`PbxPhonebookType`**

- string _(enum: `1`, `2`, `3`)_

**`PbxPresenceStatus`**

- string _(enum: `available`, `away`, `dnd`, `mur`)_

**`PbxUpdateStatus`**

- string _(enum: `success`, `fail`)_

**`PbxVoicemail`**

- `msg_id` — string **(required)** — Message id; what `{ids}` takes. Always set.
- `folder` — string **(required)** _(enum: `INBOX`, `Old`)_
- `file` — string **(required)** — Metadata file name, e.g. `msg0002.txt`.
- `path` — string **(required)** — Audio path under `/spoolview/voicemail/`, e.g. `379/INBOX/msg1452598652-1720752116.mp3`. Empty when there is no audio.
- `duration` — string — Duration in seconds, as a string.
- `origtime` — string — Recording time in Unix seconds, as a string.
- `origdate` — string — Human-readable recording time, e.g. `Tue Jan 12 11:37:29 AM UTC 2016`.
- `callerid` — string — Caller id, e.g. `Sergey Sinina <319>`.
- `origmailbox` — string — Mailbox the message was left in.
- `exten` — string
- `context` — string
- `macrocontext` — string
- `priority` — string
- `callerchan` — string
- `rdnis` — string
- `category` — string
- `flag` — string
- `missed` — string
- `callerlang` — string
- `cds_upload_status` — string — CDS upload state, e.g. `success` or `failed`, when CDS storage is used.
- `converted_format` — string — Format of the converted audio, e.g. `mp3` or `wav`, when converted.
- `url` — string

**`PbxVoicemailFolder`**

- string _(enum: `INBOX`, `Old`)_

**`PbxVoicemailUpdateData`**

- `folder` — string **(required)** _(enum: `INBOX`, `Old`)_

**`PbxVoicemailsResult`**

- `total` — number **(required)**
- `records` — array **(required)** — Newest first (by origtime).
  - _array of_ `PbxVoicemail`
    - `msg_id` — string **(required)** — Message id; what `{ids}` takes. Always set.
    - `folder` — string **(required)** _(enum: `INBOX`, `Old`)_
    - `file` — string **(required)** — Metadata file name, e.g. `msg0002.txt`.
    - `path` — string **(required)** — Audio path under `/spoolview/voicemail/`, e.g. `379/INBOX/msg1452598652-1720752116.mp3`. Empty when there is no audio.
    - `duration` — string — Duration in seconds, as a string.
    - `origtime` — string — Recording time in Unix seconds, as a string.
    - `origdate` — string — Human-readable recording time, e.g. `Tue Jan 12 11:37:29 AM UTC 2016`.
    - `callerid` — string — Caller id, e.g. `Sergey Sinina <319>`.
    - `origmailbox` — string — Mailbox the message was left in.
    - `exten` — string
    - `context` — string
    - `macrocontext` — string
    - `priority` — string
    - `callerchan` — string
    - `rdnis` — string
    - `category` — string
    - `flag` — string
    - `missed` — string
    - `callerlang` — string
    - `cds_upload_status` — string — CDS upload state, e.g. `success` or `failed`, when CDS storage is used.
    - `converted_format` — string — Format of the converted audio, e.g. `mp3` or `wav`, when converted.
    - `url` — string

**`PbxZohoCrmStatus`**

- `isEnabled` — boolean **(required)** — True when the Zoho PhoneBridge integration is enabled on the PBX.
- `apiVersion` — string — Zoho PhoneBridge API version, e.g. `3`. Not set if the integration was never enabled.

**`PingPbxResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — string **(required)** — Always `Pong`.

**`ReloadBroadcastsResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — string **(required)**

**`ResponseResult`**

- string _(enum: `Success`)_

**`ResponseType`**

- string _(enum: `result`, `error`)_

**`SetPersonalPresenceRequestContent`**

- `status` — string **(required)** _(enum: `available`, `away`, `dnd`, `mur`)_
- `message` — string — Free-text status message. Empty or absent clears it.
- `until` — string — When the status expires, as `dd/MM/yyyy HH:mm` in UTC, e.g. `19/09/2017 11:30`. Must be in the future. Empty or absent means no expiry.
- `source` — string — What sets the presence, e.g. `wp` (phone) or the name of an integration: any string of at most 255 bytes (UTF-8), surrounding whitespace removed. Every write sets it: absent or empty clears the stored source, so send it on every write that should keep one. Read back as `source` of the user's presence, `""` when not set.

**`SetPersonalPresenceResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — string **(required)** _(enum: `Success`)_

**`SetUserPresenceRequestContent`**

- `status` — string **(required)** _(enum: `available`, `away`, `dnd`, `mur`)_
- `message` — string — Free-text status message. Empty or absent clears it.
- `until` — string — When the status expires, as `dd/MM/yyyy HH:mm` in UTC, e.g. `19/09/2017 11:30`. Must be in the future. Empty or absent means no expiry.
- `source` — string — What sets the presence, e.g. `wp` (phone) or the name of an integration: any string of at most 255 bytes (UTF-8), surrounding whitespace removed. Every write sets it: absent or empty clears the stored source, so send it on every write that should keep one. Read back as `source` of the user's presence, `""` when not set.

**`SetUserPresenceResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — string **(required)** _(enum: `Success`)_

**`UpdatePbxColleagueRequestContent`**

- `extension` — string
- `name` — string
- `officePhone` — string
- `mobilePhone` — string
- `faxNumber` — string
- `email` — string
- `role` — string _(enum: `admin`, `user`, `fax`, `park_orbit`, `room`)_
- `groupDn` — string
- `language` — string
- `dialplan` — string
- `faxDialplan` — string
- `department` — string
- `login` — string
- `password` — string
- `sipPassword` — string
- `licenseType` — string _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
- `picture` — string

**`UpdatePbxColleagueResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — PbxColleague **(required)**
  - `id` — string **(required)**
  - `name` — string
  - `login` — string
  - `extension` — string **(required)**
  - `officePhone` — string
  - `mobilePhone` — string
  - `faxNumber` — string
  - `email` — string
  - `pbxDn` — string **(required)**
  - `pbx` — string **(required)**
  - `role` — string **(required)** _(enum: `admin`, `user`, `fax`, `park_orbit`, `room`)_
  - `groupName` — string **(required)**
  - `groupDn` — string **(required)**
  - `language` — string **(required)**
  - `dialplan` — string **(required)**
  - `faxDialplan` — string **(required)**
  - `department` — string
  - `picture` — string **(required)**
  - `sourceId` — string
  - `licenseType` — string **(required)** _(enum: `basic`, `essential`, `business`, `premium`, `wizyconf`, `pbxService`)_
  - `jid` — string **(required)**

**`UpdatePbxOAuth2ClientRequestContent`**

- `name` — string **(required)** — A name of OAuth2 client.
- `redirectUri` — array **(required)** — Array of redirect URLs, allowed for this client.
  - _array of_ `string`

**`UpdatePbxOAuth2ClientResponseContent`**

- `type` — object **(required)**
- `result` — PbxOAuth2Client **(required)**
  - `id` — string **(required)**
  - `name` — string **(required)**
  - `redirectUri` — array **(required)**
    - _array of_ `string`
  - `secret` — string **(required)**
  - `created` — number **(required)**
  - `origins` — array **(required)**
    - _array of_ `string`
  - `accessTokenTtl` — number **(required)**

**`UpdatePersonalFeaturesInputPayload`**

_The features to change, as the request body._

- any

**`UpdatePersonalFeaturesResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — boolean **(required)** — Whether the features were saved. `false` arrives with HTTP 200.

**`UpdatePersonalSettingsRequestContent`**

- `settings` — any **(required)** — The groups to change, e.g. `{"personal": {"email": "a@b.c", "mobilePhone": "123"}, "features": {...}, "fkeys": {...}, "telephony": {"currentServiceId": "3"}, "contactCenter": {...}}`.

**`UpdatePersonalSettingsResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — string **(required)** _(enum: `success`, `fail`)_

**`UpdateUserVoicemailsRequestContent`**

- `data` — PbxVoicemailUpdateData **(required)**
  - `folder` — string **(required)** _(enum: `INBOX`, `Old`)_

**`UpdateUserVoicemailsResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — any — See PbxVoicemailChangeResult.

**`UpdateVoicemailsRequestContent`**

- `data` — PbxVoicemailUpdateData **(required)**
  - `folder` — string **(required)** _(enum: `INBOX`, `Old`)_

**`UpdateVoicemailsResponseContent`**

- `type` — string **(required)** _(enum: `result`, `error`)_
- `result` — any — See PbxVoicemailChangeResult.

**`UserDevice`**

- `userAgent` — string **(required)**
- `contact` — string **(required)**
- `active` — boolean **(required)**

**`WmsErrorItem`**

- `field` — string **(required)**
- `reason` — string **(required)**

**`WmsForbiddenExceptionResponseContent`**

- `type` — object **(required)**
- `reason` — string **(required)**

**`WmsNotFoundExceptionResponseContent`**

- `type` — object **(required)**
- `reason` — string **(required)**

**`WmsUnauthorizedExceptionResponseContent`**

- `type` — object **(required)**
- `reason` — string **(required)**

**`WmsValidationExceptionResponseContent`**

- `type` — object **(required)**
- `reason` — string **(required)**
- `errors` — array **(required)**
  - _array of_ `WmsErrorItem`
    - `field` — string **(required)**
    - `reason` — string **(required)**

</details>
