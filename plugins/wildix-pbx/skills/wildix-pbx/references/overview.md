# Wildix API Reference (Compiled — full schemas)

Generated for use as a reference in Claude Code / automation projects targeting the Wildix PBX and collaboration platform.

Source: the live OpenAPI specifications published under `https://docs.wildix.com/codegen/api/*.openapi.json` (plus `https://docs.wildix.com/pbx-openapi.yaml` for the PBX API), fetched 2026-12-18. Previous revision: 2026-12-11.

Request bodies are **expanded field by field** (name, type, required flag, description, constraints) instead of only naming the OpenAPI component. Unions (`oneOf`) are expanded per variant. Deeply nested or recursive types are cut off and reproduced in each API's Schemas appendix.

## Statuts de publication

- 🆕 **Nouveau service / Nouvelle route** — publié(e) depuis la révision du 2026-12-11.
- ⚠️ **Deprecated (non publiée)** — route présente dans une révision antérieure mais retirée de la documentation publiée : en cours de décommissionnement, pas encore supprimée. Ces routes sont regroupées en fin de section API, sous « Routes non publiées », avec leur description d'origine et leur date de retrait.
- **Company API Key scope** — droit exigé quand la route est appelée avec une Company API Key (`Authorization: Bearer wsk-v1-…`) ; seules les routes PBX qui portent cette mention acceptent ces clés.

## Authentication

Security schemes declared by the services (Bearer unless noted):

| Scheme | Meaning |
|---|---|
| `Bearer` | ## You can use the library * **PHP** https://github.com/Wildix/s2s-client-php ## Requests to WMS API To access WMS API, make sure all requests to the API contain the required headers: **Authorization**, **X-APP-ID**, **Host**: > `Host` - domain to which the API request is sent > > `Authorization` - should contain the JSON Web Token (JWT) with the necessary data and signature > > `X-APP-ID` - API ID obtained from WMS or <a href="#operation/pbxApplications">API</a> Headers example: ```css Host: pbx.wildixin.com X-APP-ID: AIQbTp2JvbssQHQSRErOPibDPv39vMMKbDd8uiKYyn4ePGpnYEQHQScXIFQRWIaA Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJXaWxkaXgiLCJpYXQiOjE1NjYyMjA4MDYsImV4cCI6MTU2NjMwNzIwNiwic2lnbiI6eyJhbGciOiJzaGEyNTYiLCJoZWFkZXJzIjpbImhvc3QiXSwiaGFzaCI6Ijc2ZWQzN2U0ZDMzNWM2MWM4ZmFiMjdlMDJhMjIzMzdkMzA3MjUyMjY3OWM1MjQ1Y2MwYzAyMGI3OWYxMzI1ZjUifX0.1dvVaAg1H4r2wnbFE6_OMNkEGcrn6ySsLN51XxwKonY ``` <br> --- # How to create a JWT To start the signing process, create a string which contains information about the request in a specific format. The request string should contain the following data: ```php $method // Request method (GET, PUT, POST, etc.) $uri // Request URI (/api/v1/Colleagues/, /api/v1/PBX/Dialplans/, etc.) //Request headers should contain required header 'Host' $headers = array( 'Host' => 'pbx.wildixin.com', ); // Request with GET parameters $getData = array( 'param1' => 'Value1', 'param2' => 'Value2', ); // Request with POST parameters $postData = array( 'param1' => 'Value1', 'param2' => array('Value1', 'Value2'), 'param3' => array( 'item1' =>'Data1', 'item2' =>'Data2', ), ); ``` > > **NOTE** > > Before adding **Headers**, **GET** and **POST** parameters to the request string, you need to convert all parameter names to lowercase and remove leading and trailing spaces. Then, sort the (lowercase) parameters by name and after that, iterate through the names and concatenate each parameter in the next format `name:value;`. > > In cases where there are no **GET** or **POST** parameters in the request, do not substitute anything. The request string should contain the data in the following sequence: ```php $request = $method; $request .= $uri; $request .= $headers; $request .= $getData; $request .= $postData; ``` Request string example: ```php 'POST' . '/api/v1/endpoint/' . 'host:pbx.wildixin.com;' . 'param1:Value1;param2:Value2;' . 'param1:Value1;param2:0:Value1;1:Value2;;param3:item1:Data1;item2:Data2;;' ``` After the request string is formed, generate a JWT token. Payload data of JWT token must contain the following data: ```php $timestamp = time(); // The time at which the request was sent $expire = 5*60; // 5 minutes $payload = array( 'iss' => 'Integration Name', 'iat' => $timestamp, 'exp' => $timestamp + $expire, 'sign' => array( 'alg' => 'sha256', 'headers' => array_keys($headers), // A string contained the calculated message digest as lowercase hexits from the request string, using the sha256 encryption algorithm. 'hash' => hash('sha256', $request), ), ); $secret = "###SECRET_KEY###"; $token = JWT::encode($payload, $secret, 'HS256'); ``` > **NOTE** > > <span style="color:red">The secret key is not added to the JWT token and is not transmitted anywhere, it is used only to sign the JWT token.</span> > After the JWT Token is formed, execute the request to API by transferring the Host, APP ID and JWT token in the following headers: ```css Host: pbx.wildixin.com X-APP-ID: AIQbTp2JvbssQHQSRErOPibDPv39vMMKbDd8uiKYyn4ePGpnYEQHQScXIFQRWIaA Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJXaWxkaXgiLCJpYXQiOjE1NjYyMjA4MDYsImV4cCI6MTU2NjMwNzIwNiwic2lnbiI6eyJhbGciOiJzaGEyNTYiLCJoZWFkZXJzIjpbImhvc3QiXSwiaGFzaCI6Ijc2ZWQzN2U0ZDMzNWM2MWM4ZmFiMjdlMDJhMjIzMzdkMzA3MjUyMjY3OWM1MjQ1Y2MwYzAyMGI3OWYxMzI1ZjUifX0.1dvVaAg1H4r2wnbFE6_OMNkEGcrn6ySsLN51XxwKonY ``` <br> --- # Examples of generation of a canonical request string **PHP** ```php <?php //Returns canonical request string. function getCanonicalRequest(string $requestMethod, string $requestUri, array $signedHeaders, array $getParams, array $postParams): string { $canonicalHeaders = getCanonicalData($signedHeaders); $canonicalGetData = getCanonicalData($getParams); $canonicalPostData = getCanonicalData($postParams); return ($requestMethod . $requestUri . $canonicalHeaders . $canonicalGetData . $canonicalPostData); } //Format data to canonical query string. function getCanonicalData(array $data): string { $canonicalData = ''; $data = array_change_key_case($data); ksort($data); foreach ($data as $key => $value) { $str = (is_array($value)) ? getCanonicalData($value) : trim($value); $canonicalData .= $key . ':' . $str . ';'; } return $canonicalData; } $headers = [ 'X-APP-ID' => 'AIQbTp2JvbssQHQSRErOPibDPv39vMMKbDd8uiKYyn4ePGpnYEQHQScXIFQRWIaA', 'Host' => 'pbx.wildixin.com', ]; $getParams = []; $postParams = [ 'name' => 'Jan Daniel', 'language' => 'en', 'extension' => '100500', ]; echo getCanonicalRequest('POST', '/api/v1/Colleagues/', $headers, $getParams, $postParams); // The result of this example: // "POST/api/v1/Colleagues/host:pbx.wildixin.com;x-app-id:AIQbTp2JvbssQHQSRErOPibDPv39vMMKbDd8uiKYyn4ePGpnYEQHQScXIFQRWIaA;extension:100500;language:en;name:Jan Daniel;" ``` **JavaScript** ```javascript function changeKeyToLowerCase(data) { if (Object.prototype.toString.call(data) === '[object Array]') { return data; } if (data && typeof data === 'object') { var tmpData = {}; for (var key in data) { if (data.hasOwnProperty(key)) { tmpData[key.toLowerCase()] = data[key]; } } return tmpData; } return data; } function ksort(obj) { var keys = Object.keys(obj).sort(); var sortedObj = {}; for(var i in keys) { sortedObj[keys[i]] = obj[keys[i]]; } return sortedObj; } //Returns canonical request string. function getCanonicalRequest(requestMethod, requestUri, signedHeaders, getParams, postParams) { var canonicalHeaders = getCanonicalData(signedHeaders); var canonicalGetData = getCanonicalData(getParams); var canonicalPostData = getCanonicalData(postParams); return (requestMethod + requestUri + canonicalHeaders + canonicalGetData + canonicalPostData); } //Format data to canonical query string. function getCanonicalData(data) { var canonicalData = ''; var data = changeKeyToLowerCase(data); data = ksort(data); for (var key in data) { if (data.hasOwnProperty(key)) { var str = (typeof data[key] === 'object') ? getCanonicalData(data[key]) : (typeof data[key] === 'string' ? data[key].trim() : data[key]); canonicalData += key + ':' + str + ';'; } } return canonicalData; } var headers = { 'X-APP-ID': 'AIQbTp2JvbssQHQSRErOPibDPv39vMMKbDd8uiKYyn4ePGpnYEQHQScXIFQRWIaA', 'Host': 'pbx.wildixin.com', }; var getParams = {}; var postParams = { 'name': 'Jan Daniel', 'language': 'en', 'extension': '100500' }; var result = getCanonicalRequest('POST', '/api/v1/Colleagues/', headers, getParams, postParams); console.log(result); // The result of this example: // "POST/api/v1/Colleagues/host:pbx.wildixin.com;x-app-id:AIQbTp2JvbssQHQSRErOPibDPv39vMMKbDd8uiKYyn4ePGpnYEQHQScXIFQRWIaA;extension:100500;language:en;name:Jan Daniel;" ``` <br> --- # Customer's key pair Application ID (X-APP-ID) and Secret key can be obtained from WMS -> Settings -> PBX -> Integrations -> Applications or via <a href="#operation/pbxApplications">API</a> |
| `OAuth2` | ### Supported OAuth2.0 types: * **Authorization Code Grant** https://tools.ietf.org/html/rfc6749#section-4.1 * **Implicit Grant** https://tools.ietf.org/html/rfc6749#section-4.2 |
| `Token` | ## Simple Token authorization You should create Simple Token application in WMS -> PBX -> Integrations -> Applications -> Simple Token Example of Simple Token usage: * in the GET parameter: > https://{PBX}/personal/info?token=access_abcdz * in the Authorization header: > Authorization: Bearer access_abcdz |
| `session` | PHPSESSID |
| `smithy.api.httpBasicAuth` | HTTP Basic authentication |
| `smithy.api.httpBearerAuth` | HTTP Bearer authentication |
| `wildix.auth.apiKeys` | Wildix Company API Key, created by the PBX root admin in WMS and sent as `Authorization: Bearer wsk-v1-...`. How to create one and pick its scopes: [API Keys guide](https://docs.wildix.com/guides/2025/10/01/api-keys-auth-guide/). |
| `wildix.auth.bot` | Wildix x-bees Bot authentication |
| `wildix.auth.openIdPbx` | Wildix OpenId PBX authentication |
| `wildix.auth.openIdUser` | Wildix OpenID:User token, issued to a PBX user. How to get one: [OpenID:User token](https://docs.wildix.com/docs/authorizations/openid-user). For this API, request it with `"aud": "https://auth.wildix.com"`. |
| `wildix.auth.pbx` | Wildix PBX CPA authentication |
| `wildix.auth.pbxBasic` | Wildix PBX Basic authentication |
| `wildix.auth.s2s` | Wildix s2s authentication |
| `wildix.auth.xbs` | Wildix x-bees user authentication |

Tokens are obtained from the Auth Service (see that section). Per-operation scopes are listed inline as **Scopes** under each endpoint.

## Changements depuis la révision du 2026-12-11

- **[PBX API](#pbx-api)** — 21 route(s) retirée(s) de la documentation, conservée(s) en deprecated : `DELETE /api/v2/call-groups/{id}/members/dynamic/{member}`, `GET /api/v2/personal/features`, `GET /api/v2/personal/features/`, `GET /call-control/list-calls/`, `GET /call-control/list-devices/`, `POST /api/v2/call-groups/{id}/forward/`, `POST /api/v2/call-groups/{id}/members/dynamic/`, `POST /api/v2/personal/features`, `POST /api/v2/personal/features/`, `POST /broadcasts/reload/`, `POST /call-control/answer/`, `POST /call-control/attendant-transfer/`, `POST /call-control/blind-transfer/`, `POST /call-control/dtmf/`, `POST /call-control/hangup/`, `POST /call-control/hold/`, `POST /call-control/make-call/`, `POST /call-control/unhold/`, `POST /call-control/update-contact-info/`, `PUT /PBX/settings/`, `PUT /call-control/set-active-device/`
- **[Cloud PBX API (Permissions)](#cloud-pbx-api-permissions)** — 1 nouvelle(s) route(s) : `POST /v1/permissions/use_campaigns/check`
- **[Cloud PBX Server API](#cloud-pbx-server-api)** — 3 nouvelle(s) route(s) : `GET /api/v1/Contacts/`, `GET /api/v1/Phonebooks/`, `GET /api/v1/pbx/zohocrm/`
- **[Classound API](#classound-api)** — 5 nouvelle(s) route(s) : `GET /v1/s2s/instagram/accounts`, `GET /v1/s2s/media/{mediaId}`, `POST /v1/a2s/media`, `POST /v1/s2s/instagram/send`, `POST /v1/s2s/media`
- **[History API](#history-api)** — 1 nouvelle(s) route(s) : `POST /v2/history/user/calls/archive`
- **[x-caracal API](#x-caracal-api)** — ⚠️ spécification introuvable : section précédente conservée telle quelle
- **[Wilma Agents API](#wilma-agents-api)** — 1 nouvelle(s) route(s) : `GET /v2/agents/agents/{agentId}/references`

**Routes publiées mais marquées `deprecated` par Wildix** (22) — toujours documentées, à remplacer à terme :
  - **Conversations API** : `POST /v2/conversations/invite`
  - **Users & ChatBots API** : `POST /v2/users/UploadPicture`
  - **Integrations API** : `DELETE /v2/integrations/companies/{companyId}/integrations/{integrationId}`, `GET /v2/integrations/by-companys-and-services`, `GET /v2/integrations/by-id/{integrationId}`, `GET /v2/integrations/companies`, `GET /v2/integrations/companies/{companyId}`, `GET /v2/integrations/services`, `GET /v2/integrations/services/{service}`, `PATCH /v2/integrations/companies/{companyId}/integrations/{integrationId}`, `POST /v2/integrations/bulk/delete`, `PUT /v2/integrations/bulk/put`, `PUT /v2/integrations/companies/{companyId}`
  - **WNS Email API** : `POST /api/v2/mail/admin`
  - **Insights API** : `DELETE /v2/insights/projections-categories/{id}`, `POST /v2/insights/calls/{callId}/flows/{flowIndex}/schedule_summary_generation`, `POST /v2/insights/conferences/{conferenceId}/schedule_summary_generation`, `POST /v2/insights/conversations/insights`, `POST /v2/insights/conversations/insights/aggregations`, `POST /v2/insights/projections-categories`, `PUT /v2/insights/projections-categories/{id}`
  - **Wilma Assistant API** : `GET /v2/assistant/connectors`

Schémas régénérés à partir des spécifications actuelles : 78 route(s) existante(s) présentent des changements de paramètres, de corps, de réponse ou de codes d'erreur (détail dans le rapport des écarts).

**Webhooks** — section reprise sans modification de la révision précédente (non revérifiée automatiquement).

## Table of contents

- [PBX API](#pbx-api)
- [Cloud PBX API (Permissions)](#cloud-pbx-api-permissions)
- [Cloud PBX Server API](#cloud-pbx-server-api)
- [Conversations API](#conversations-api)
- [Assistant API](#assistant-api)
- [Kite API](#kite-api)
- [Users & ChatBots API](#users--chatbots-api)
- [Auth Service](#auth-service)
- [Auth API Keys Service](#auth-api-keys-service)
- [CDS CA API](#cds-ca-api)
- [CDS Console API](#cds-console-api)
- [CDS PBX API](#cds-pbx-api)
- [CDS Utils API](#cds-utils-api)
- [WAM API](#wam-api)
- [Integrations API](#integrations-api)
- [Calendar API](#calendar-api)
- [Cache API](#cache-api)
- [Knowledge Base API](#knowledge-base-api)
- [Wim Tools API](#wim-tools-api)
- [VoiceBots API](#voicebots-api)
- [WNS Email API](#wns-email-api)
- [WNS Push API](#wns-push-api)
- [Broadcasts API (x-hoppers)](#broadcasts-api-x-hoppers)
- [WMP Info API](#wmp-info-api)
- [Filesharing Service](#filesharing-service)
- [GEO Service](#geo-service)
- [MFA Service](#mfa-service)
- [SSL Service](#ssl-service)
- [STT Service](#stt-service)
- [TTS Service](#tts-service)
- [URL-Preview Service](#url-preview-service)
- [Classound API](#classound-api)
- [History API](#history-api)
- [Insights API](#insights-api)
- [Stream API](#stream-api)
- [x-caracal API](#x-caracal-api)
- [Wilma Agents API](#wilma-agents-api)
- [Wilma Artifacts API](#wilma-artifacts-api)
- [Wilma Assistant API](#wilma-assistant-api)
- [Wilma Audit API](#wilma-audit-api)
- [Wilma Chat API](#wilma-chat-api)
- [Wilma Copilot API](#wilma-copilot-api)
- [Wilma Copilot Sessions API](#wilma-copilot-sessions-api)
- [Wilma Sandbox API](#wilma-sandbox-api)
- [Wilma Secrets API (Credential Broker)](#wilma-secrets-api-credential-broker)
- [Wilma Skills API](#wilma-skills-api)
- [Wilma Tools API](#wilma-tools-api)
- [Wilma Traces API](#wilma-traces-api)
- [Wilma Voice API](#wilma-voice-api)
- [Wilma Workflows API](#wilma-workflows-api)
- [Webhooks](#webhooks)

---
