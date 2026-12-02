## Auth Service

_OpenAPI: Auth V2 — version —_

**Servers**

- `https://auth.wildix.com` — Production
- `https://auth-stable.wildix.com` — Stable
- `https://auth-stage.wildix.com` — Stage

### Other

#### `POST` `/api/v2/cpa/`

Get CPA token

- operationId: `GetCPAToken`
- **Response 200** (`GetCPATokenResponseContent`)
  - `type` — string **(required)** _(default=result)_
  - `result` — CPATokenResult **(required)**
    - `token` — string **(required)**
    - `expires` — number **(required)**
- Errors: `400`, `401`

#### `POST` `/api/v2/openid/pbx/`

Get token for pbx.

Responses:
- 200: the token for the PBX user. Without `skipPbxUserCheck` it also means the user is on the PBX; with
  `skipPbxUserCheck: true` it does not, as nothing is looked up.
- 404 `UserNotFoundException`: the PBX has no such user (the lookup without `skipPbxUserCheck` found none).
  Do not retry. With `skipPbxUserCheck: true` it is never answered: a missing user gets a token.
- 403 `ForbiddenException`: the caller's token is not an S2S token, or it asks for scope `2fa` without the
  `2fa` right.
- 401 `Unauthorized`: only when the caller's own bearer token is missing or invalid.
- 400 `BadRequestException`: an empty or whitespace-only email.
  A body that is not JSON answers 400 `SerializationException`;
  a missing required field, or an `email` with `*`, answers 400 `CustomValidationErrors` (with or without
  `skipPbxUserCheck`; such an email is never signed).
- 500 `InternalServerError`: the PBX domain is unknown, auth could not check the user, or auth failed internally.
  The body is generic, with no reason.

- operationId: `GetTokenForPbx`
- **Request body** (`application/json` — `GetTokenForPbxRequestContent`) **(required)**
  - `email` — string **(required)** — The user's email, PBX login or extension, or `admin`. A value with `*` is refused with 400 `CustomValidationErrors` before anything is looked up or signed: the PBX would read `*` as any user. _(pattern=^[^*]*$)_
  - `domain` — string **(required)**
  - `scope` — string **(required)**
  - `aud` — string
  - `skipPbxUserCheck` — boolean — When `true`, auth does not check on the PBX that the user exists and signs the token as usual: a missing user gets a token, and a 200 does not mean the user exists; 404 `UserNotFoundException` is never answered. An `email` with `*` is still refused with 400 `CustomValidationErrors`. Absent or `false` keeps the check. No effect for `admin`, which is never checked. A PBX 401 on a token got with `true` does not prove that the user is gone (it does not tell a removed user from a PBX failure): to confirm it, request the token again without the flag and read the 404. _(default=False)_
- **Response 200** (`GetTokenForPbxResponseContent`)
  - `type` — string **(required)** _(default=result)_
  - `result` — TokenForPbxResult **(required)**
    - `id_token` — string **(required)**
    - `expires` — number **(required)**
- Errors: `400`, `401`, `403`, `404`, `500`

#### `POST` `/api/v2/openid/service/`

Get token for service

- operationId: `GetTokenForService`
- **Request body** (`application/json` — `GetTokenForServiceRequestContent`) **(required)**
  - `scope` — string **(required)**
  - `aud` — string **(required)**
  - `companyId` — string — Only for s2s auth
  - `email` — string — Only for s2s auth
- **Response 200** (`GetTokenForServiceResponseContent`)
  - `type` — string **(required)** _(default=result)_
  - `result` — OpenIdResult **(required)**
    - `id_token` — string **(required)**
    - `expires` — number **(required)**
- Errors: `400`, `401`

#### `POST` `/api/v2/s2s/`

Get service to service token

- operationId: `GetServiceToServiceToken`
- **Request body** (`application/json` — `GetServiceToServiceTokenRequestContent`) **(required)**
  - `clientId` — string **(required)**
  - `clientSecret` — string **(required)**
  - `scope` — string **(required)**
- **Response 200** (`GetServiceToServiceTokenResponseContent`)
  - `type` — string **(required)** _(default=result)_
  - `result` — ServiceToServiceToken **(required)**
    - `access_token` — string **(required)**
    - `expires_in` — number **(required)**
    - `token_type` — string **(required)**
- Errors: `400`, `401`

#### `GET` `/api/v2/token/`

Get token for auth service, deprecated api for old infrastructure

- operationId: `GetTokenForAuth`
- **Response 200** (`GetTokenForAuthResponseContent`)
  - `type` — string **(required)** _(default=result)_
  - `result` — GetTokenForAuthResult **(required)**
    - `accessToken` — string **(required)**
    - `refreshToken` — string **(required)**
- Errors: `400`, `401`

#### `GET` `/api/v2/token/{service}/`

Get token for service, deprecated api for old infrastructure

- operationId: `GetServiceToken`
- **Parameters**
  - `service` (path) — string **(required)**
- **Response 200** (`GetServiceTokenResponseContent`)
  - `type` — string **(required)** _(default=result)_
  - `result` — ServiceTokenResult **(required)**
    - `token` — string **(required)**
- Errors: `400`, `401`

#### `GET` `/api/v2/users/me/`

Get token for pbx, deprecated api for old infrastructure

- operationId: `GetSelfInfo`
- **Response 200** (`GetSelfInfoResponseContent`)
  - `type` — string **(required)** _(default=result)_
  - `result` — UserResult **(required)**
    - `id` — string **(required)**
    - `name` — string **(required)**
    - `email` — string **(required)**
    - `extension` — string **(required)**
    - `language` — string **(required)**
    - `jid` — string **(required)**
    - `groupDn` — string **(required)**
    - `licenseType` — string **(required)**
    - `avatar` — string **(required)**
    - `dialplan` — string **(required)**
    - `pbx` — string **(required)**
    - `companyId` — string **(required)**
- Errors: `400`, `401`

### Schemas appendix — Auth Service

<details><summary>22 component schemas</summary>

**`BadRequestExceptionResponseContent`**

- `message` — string **(required)**

**`CPATokenResult`**

- `token` — string **(required)**
- `expires` — number **(required)**

**`ForbiddenExceptionResponseContent`**

- `message` — string **(required)**

**`GetCPATokenResponseContent`**

- `type` — string **(required)** _(default=result)_
- `result` — CPATokenResult **(required)**
  - `token` — string **(required)**
  - `expires` — number **(required)**

**`GetSelfInfoResponseContent`**

- `type` — string **(required)** _(default=result)_
- `result` — UserResult **(required)**
  - `id` — string **(required)**
  - `name` — string **(required)**
  - `email` — string **(required)**
  - `extension` — string **(required)**
  - `language` — string **(required)**
  - `jid` — string **(required)**
  - `groupDn` — string **(required)**
  - `licenseType` — string **(required)**
  - `avatar` — string **(required)**
  - `dialplan` — string **(required)**
  - `pbx` — string **(required)**
  - `companyId` — string **(required)**

**`GetServiceToServiceTokenRequestContent`**

- `clientId` — string **(required)**
- `clientSecret` — string **(required)**
- `scope` — string **(required)**

**`GetServiceToServiceTokenResponseContent`**

- `type` — string **(required)** _(default=result)_
- `result` — ServiceToServiceToken **(required)**
  - `access_token` — string **(required)**
  - `expires_in` — number **(required)**
  - `token_type` — string **(required)**

**`GetServiceTokenResponseContent`**

- `type` — string **(required)** _(default=result)_
- `result` — ServiceTokenResult **(required)**
  - `token` — string **(required)**

**`GetTokenForAuthResponseContent`**

- `type` — string **(required)** _(default=result)_
- `result` — GetTokenForAuthResult **(required)**
  - `accessToken` — string **(required)**
  - `refreshToken` — string **(required)**

**`GetTokenForAuthResult`**

- `accessToken` — string **(required)**
- `refreshToken` — string **(required)**

**`GetTokenForPbxRequestContent`**

- `email` — string **(required)** — The user's email, PBX login or extension, or `admin`. A value with `*` is refused with 400 `CustomValidationErrors` before anything is looked up or signed: the PBX would read `*` as any user. _(pattern=^[^*]*$)_
- `domain` — string **(required)**
- `scope` — string **(required)**
- `aud` — string
- `skipPbxUserCheck` — boolean — When `true`, auth does not check on the PBX that the user exists and signs the token as usual: a missing user gets a token, and a 200 does not mean the user exists; 404 `UserNotFoundException` is never answered. An `email` with `*` is still refused with 400 `CustomValidationErrors`. Absent or `false` keeps the check. No effect for `admin`, which is never checked. A PBX 401 on a token got with `true` does not prove that the user is gone (it does not tell a removed user from a PBX failure): to confirm it, request the token again without the flag and read the 404. _(default=False)_

**`GetTokenForPbxResponseContent`**

- `type` — string **(required)** _(default=result)_
- `result` — TokenForPbxResult **(required)**
  - `id_token` — string **(required)**
  - `expires` — number **(required)**

**`GetTokenForServiceRequestContent`**

- `scope` — string **(required)**
- `aud` — string **(required)**
- `companyId` — string — Only for s2s auth
- `email` — string — Only for s2s auth

**`GetTokenForServiceResponseContent`**

- `type` — string **(required)** _(default=result)_
- `result` — OpenIdResult **(required)**
  - `id_token` — string **(required)**
  - `expires` — number **(required)**

**`InternalServerErrorResponseContent`**

- `message` — string **(required)**

**`OpenIdResult`**

- `id_token` — string **(required)**
- `expires` — number **(required)**

**`ServiceToServiceToken`**

- `access_token` — string **(required)**
- `expires_in` — number **(required)**
- `token_type` — string **(required)**

**`ServiceTokenResult`**

- `token` — string **(required)**

**`TokenForPbxResult`**

- `id_token` — string **(required)**
- `expires` — number **(required)**

**`UnauthorizedResponseContent`**

- `type` — string **(required)** _(default=error)_
- `reason` — string **(required)** _(default=Unauthorized)_
- `code` — string **(required)** _(default=Unauthorized)_

**`UserNotFoundExceptionResponseContent`**

_The PBX answered and has no user with this email / login / extension._

- `message` — string **(required)**

**`UserResult`**

- `id` — string **(required)**
- `name` — string **(required)**
- `email` — string **(required)**
- `extension` — string **(required)**
- `language` — string **(required)**
- `jid` — string **(required)**
- `groupDn` — string **(required)**
- `licenseType` — string **(required)**
- `avatar` — string **(required)**
- `dialplan` — string **(required)**
- `pbx` — string **(required)**
- `companyId` — string **(required)**

</details>
