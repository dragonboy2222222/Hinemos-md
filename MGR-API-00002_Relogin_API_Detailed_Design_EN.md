# MGR-API-00002 Relogin API - Detailed Design

## 1. Document Information

| No. | Item | Description |
|---|---|---|
| 1 | Document Name | MGR-API-00002 Relogin API - Detailed Design |
| 2 | Document Type | API Detailed Design |
| 3 | System Name | Hinemos |
| 4 | Purpose | Document the relogin REST API request, response, validation and exception conversion for source traceability and review. |
| 5 | Scope | Renewal of an existing authenticated Hinemos Client bearer token; excludes initial login and logout. |
| 6 | Target ID | MGR-API-00002 |
| 7 | Target Name | Relogin API |
| 8 | Target Version | r2 |
| 9 | Target Git Commit SHA | `3640b4a57f7aa4445a0df813a6a879cb59f62c01` |
| 10 | Verification Status | Source references verified at the target commit |
| 11 | Unverified Items | Live HTTP behavior and deployment-specific configuration. Reviewer sign-off is pending. |
| 12 | Analysis Status | Updated draft; pending reviewer confirmation |
| 13 | Author | Thein Paing Htun |
| 14 | Creation Date | 2026-12-22 |
| 15 | Document Status | Revised draft |
| 16 | Reviewer | Pending |
| 17 | Review Date | Pending |
| 18 | Review Status | Pending |

## 2. Basic Information

| Item | Value |
|---|---|
| API ID | MGR-API-00002 |
| API Name | Relogin API |
| HTTP Method | GET |
| JAX-RS Relative Path | `/access/relogin` |
| Manager Service Path | `/HinemosWeb/api/AccessRestEndpoints/access/relogin` |
| Java Endpoint Class | `com.clustercontrol.rest.endpoint.access.AccessRestEndpoints` |
| Java Endpoint Method | `relogin()`; reads current token from `HinemosSessionContext` |
| Endpoint Source Path | `HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/AccessRestEndpoints.java` |

**Note: Endpoint routing and annotations**

Class `@Path("/access")` and method `@GET @Path("/relogin")` route the request. `@Produces(MediaType.APPLICATION_JSON)` describes the response. There is no request body or `@Consumes` on the method. The endpoint's OpenAPI annotations describe 200 (`LoginResponse`), 401, 403 and 500 (`ExceptionBody`). The login audit category is reused. `AccessRestEndpoints.java:143, 210–221`. The Manager publishes the access service under `/HinemosWeb/api/AccessRestEndpoints`. `RestServicePlugin.java:53` · `RestServiceClientPlugin.java:194–200`

## 3. Request Specification

### 3.1 Path and Query Parameters

| No. | Parameter | Location | Required | Data Type | Source Evidence | Verification Status |
|---|---|---|---|---|---|---|
| 1 | None | N/A | N/A | N/A | `AccessRestEndpoints.java:210–221` | Source verified |

### 3.2 Request Body and Request DTO

| Field | Type | Required | Constraints / Description | Request DTO Class | Source Evidence | Verification Status |
|---|---|---|---|---|---|---|
| Request body | N/A | No | Relogin has no JSON request body and no request DTO. | N/A | `AccessRestEndpoints.java:218–224` | Source verified |
| `Authorization: Bearer <current-token>` | String (HTTP header) | Yes for standard client | Existing bearer token ID supplied in Authorization header; not a body field. | N/A | `RestConnectUnit.java:382–387` · `BearerAuthenticationFilter.java:47–60` | Source verified |

**Note: Bearer header handling**

The Java client sends `Authorization: Bearer <current-token>`. When present, `X-HinemosToken` takes precedence and carries a Bearer value. The Manager validates the token before executing the endpoint. Optional headers supply language, datetime format, and client version. `RestHeaderConstant.java:15–20` · `BearerAuthenticationFilter.java:47–65` · `RestAuthenticator.java:199–221` · `ClientSettingAcquisitionFilter.java:35–64`

### 3.3 Validation Evidence

| Validation Rule | Implementation Class / Method | Trigger / Condition | Source Evidence | Verification Status |
|---|---|---|---|---|
| Renewal precondition | `RestConnectUnit.updateTokenIfNeeded()` | Both the stored token and its local expiry must exist for that URL. The client computes local expiry from its current time and `validTermMinites`. | `RestConnectUnit.java:526–531, 546–550` | Source verified |
| Renewal threshold | `RestConnectUnit.updateTokenIfNeeded(checkTerm)` | Current time + check interval (minutes) + 30 seconds exceeds stored expiry | `RestConnectUnit.java:546–558` | Source verified |
| Bearer authentication filter | `BearerAuthenticationFilter` | Reject missing, invalid or expired bearer token before handler | `AccessRestFilterRegistration.java:30–35` · `BearerAuthenticationFilter.java:54–65` · `RestAuthenticator.java:134–139, 199–221` | Source verified |
| Token validation | `RestHttpBearerAuthenticator` | Current token ID must be recognized and valid | `RestHttpBearerAuthenticator.java:160–197` | Source verified |
| New token creation | `RestHttpBearerAuthenticator.relogin(oldToken)` | Valid token identifies same user; new ID and expiry created | `AccessRestEndpoints.java:224` · `RestHttpBearerAuthenticator.java:110–128` | Source verified |
| Client version filter | `ClientVersionCheckFilter` | A supplied client version that differs from the Manager major version causes HTTP 400 | `ClientVersionCheckFilter.java:42, 47–68` | Source verified |

**Note: Renewal is not password authentication**

The client checks when renewal is due. The Manager authenticates the current Bearer token and issues a new token for the same user without requesting a password. `RestConnectUnit.java:546–558` · `AccessRestEndpoints.java:224` · `RestHttpBearerAuthenticator.java:110–128, 185–197, 273–287`

### 3.4 Request Example

```http
GET /HinemosWeb/api/AccessRestEndpoints/access/relogin HTTP/1.1
Host: manager.example.com
Authorization: Bearer <current-token>
Accept: application/json
```

**Note: Request example**

`<current-token>` is a placeholder, not a real credential. The full deployed URL depends on the Manager listener configuration. No request body is sent.

## 4. Response Specification

### 4.1 Successful Response DTO

The endpoint returns HTTP **200 OK** with `LoginResponse`, reused from initial login. `AccessRestEndpoints.java:213–217, 232–241`.

| HTTP Status | Response DTO / Type | Field | Data Type | Description | Source Evidence | Verification Status |
|---|---|---|---|---|---|---|
| 200 | LoginResponse | `token` | HinemosToken | Newly issued token details | `LoginResponse.java:15–24` · `AccessRestEndpoints.java:233–234` | Source verified |
| 200 | HinemosToken | `token.tokenId` | String | New bearer token ID | `HinemosToken.java:11, 18–31` · `RestHttpBearerAuthenticator.java:110–123` | Source verified |
| 200 | HinemosToken | `token.expirationDate` | String | New expiry formatted in Manager time zone | `HinemosToken.java:12, 33–39` · `AccessRestEndpoints.java:225–230` · `RestCommonConverter.java:67–73` | Source verified |
| 200 | HinemosToken | `token.validTermMinites` | Long | Lifetime in minutes; uses the Java field and getter spelling | `HinemosToken.java:13, 41–47` · `AccessRestEndpoints.java:232–234` | Source verified |
| 200 | LoginResponse | `managerInfo` | ManagerInfoResponse | Manager information | `LoginResponse.java:16, 26–32` · `AccessRestEndpoints.java:235–236` | Source verified |
| 200 | ManagerInfoResponse | `managerInfo.timeZoneOffset` | int | Raw UTC offset in milliseconds | `ManagerInfoResponse.java:14, 21–33` · `HinemosTime.java:130–137` | Source verified |
| 200 | ManagerInfoResponse | `managerInfo.timeOffsetMillis` | long | Scheduler time adjustment in milliseconds | `ManagerInfoResponse.java:15, 21–25, 35–41` · `HinemosTime.java:103–110` | Source verified |
| 200 | ManagerInfoResponse | `managerInfo.options` | Set<String> | Enabled Manager options, order unspecified | `ManagerInfoResponse.java:16, 21–25, 43–49` · `AccessRestEndpoints.java:235–236` | Source verified |

**Note: Expiration and lifetime**

The Manager reads `rest.token.valid.term.minutes` at REST service startup. The source default is **1440 minutes**. The response formats `expirationDate` in the Manager time zone, using a valid request datetime pattern when supplied and the Manager default otherwise. The default pattern is `yyyy-MM-dd HH:mm:ss.SSS`. `HinemosPropertyCommon.java:709–710` · `RestServiceClientPlugin.java:87–89` · `ClientSettingAcquisitionFilter.java:42–58` · `RestCommonConverter.java:67–95`

### 4.2 HTTP Status and Error Responses

| HTTP Status | Condition | Error Response DTO / Format | Source Evidence | Verification Status |
|---|---|---|---|---|
| 400 Bad Request | A supplied client version differs from the Manager major version. The shared filter rejects the request before the endpoint runs. | ExceptionBody | `ClientVersionCheckFilter.java:42, 47–68` | Source verified |
| 401 Unauthorized | Missing, malformed, unknown or expired bearer token (`InvalidUserPass`) | ExceptionBody | `RestAuthenticator.java:134–139, 199–206, 216–221` · `RestHttpBearerAuthenticator.java:166–195` | Source verified |
| 403 Forbidden | Common mapping for `InvalidRole`. This endpoint declares no specific admin or system privilege requirement. | ExceptionBody | `RestAuthenticator.java:207–210` · `AccessRestEndpoints.java:210–221` | Source verified |
| 500 Internal Server Error | `HinemosUnknown`, unmapped server failure or `InvalidSetting` from expiry formatting, which the endpoint wraps in `HinemosUnknown` | ExceptionBody | `AccessRestEndpoints.java:225–230` · `RestAuthenticator.java:211–214, 231–239` · `BearerAuthenticationFilter.java:62–66` · `HinemosRestExceptionMapper.java:64–76, 104–110` | Source verified |

**Note: Error location**

Bearer authentication failures can occur in the filter before `AccessRestEndpoints.relogin()` is called. The endpoint's OpenAPI annotations list 200, 401, 403 and 500; the shared version filter may additionally return 400. `BearerAuthenticationFilter.java:54–65` · `ClientVersionCheckFilter.java:56–68` · `AccessRestEndpoints.java:213–217`.

### 4.3 Exception Conversion Evidence

| Thrown Exception / Condition | Conversion Class / Method | Resulting HTTP Status / Body | Source Evidence | Verification Status |
|---|---|---|---|---|
| `InvalidUserPass` (bad bearer token) | `RestAuthenticator` filter response | 401 / ExceptionBody | `RestAuthenticator.java:134–139, 203–206, 216–221` | Source verified |
| `InvalidRole` | `RestAuthenticator` filter response | 403 / ExceptionBody | `RestAuthenticator.java:207–210` | Source verified |
| `HinemosUnknown` / unexpected server failure | Filter response or `HinemosRestExceptionMapper` | 500 / ExceptionBody | `RestAuthenticator.java:211–214, 231–239` · `BearerAuthenticationFilter.java:62–66` · `HinemosRestExceptionMapper.java:64–76, 104–110` | Source verified |
| Incompatible client version | `ClientVersionCheckFilter` | 400 / ExceptionBody | `ClientVersionCheckFilter.java:56–68` | Source verified |

`ExceptionBody` fields: `status` (int), `message` (String), `exception` (String, Java class name) and `stack` (List<String>). `ExceptionBody.java:17–37, 72–78`.

### 4.4 Response Examples

**Success (illustrative):**

```json
{
  "token": {
    "tokenId": "<new-bearer-token>",
    "expirationDate": "2026-12-23 11:00:00.000",
    "validTermMinites": 1440
  },
  "managerInfo": {
    "timeZoneOffset": 0,
    "timeOffsetMillis": 0,
    "options": []
  }
}
```

**Invalid bearer token (illustrative):**

```json
{
  "status": 401,
  "message": "The access token is invalid.",
  "exception": "com.clustercontrol.fault.InvalidUserPass",
  "stack": []
}
```

**Note: Response examples**

These are illustrative, not captured runtime responses. The error stack is shortened; token, expiry, Manager values and message text depend on runtime settings.

### 4.5 Processing and Client Handoff

1. After the connection check returns, `ClientSession.doCheck()` calls `RestConnectUnit.updateTokenIfNeeded(checkTerm)` to evaluate local expiry. `ClientSession.java:149–161` · `RestConnectUnit.java:546–556`
2. If renewal is due, the wrapper uses the sequential URL executor to obtain an authenticated client and invoke `DefaultApi.accessRelogin()`. `RestConnectUnit.java:556–558, 382–387` · `RestUrlSequentialExecuter.java:32–51` · `AccessRestClientWrapper.java:175–189`
3. The Bearer filter delegates token validation. On success, the authenticator stores the token ID in `HinemosSessionContext`. `BearerAuthenticationFilter.java:47–60` · `RestAuthenticator.java:199–206` · `RestHttpBearerAuthenticator.java:160–197`
4. `AccessRestEndpoints.relogin()` issues a token for the same user through the authenticator, formats its expiry, and returns the new token and Manager information in a `LoginResponse`. `AccessRestEndpoints.java:221–241` · `RestHttpBearerAuthenticator.java:110–128`
5. The successful response callback stores the returned token for the selected URL and calculates its local expiry. If the renewal call throws, `updateTokenIfNeeded()` catches and logs the failure. The catch blocks themselves do not modify the token maps. `AccessRestClientWrapper.java:175–193` · `RestConnectUnit.java:526–535, 556–568`



**Note: Old token lifecycle**

The renewal operation leaves the old entry and its original expiry unchanged. Authentication rejects the old token after expiry, and periodic cleanup removes expired entries. `RestHttpBearerAuthenticator.java:110–128, 185–197, 273–287` · `RestTokenDataCleaner.java:55`

## 5. Revision History

| No. | Version | Revision Date | Revised By | Revision Details | Reviewer | Review Status |
|---|---|---|---|---|---|---|
| 1 | 1.0 | 2026-12-22 | Thein Paing Htun | Initial English detailed design for Relogin API | Pending | Pending |
| 2 | 1.1 | 2026-12-23 | Thein Paing Htun | Aligned relogin design with detailed reference, added source links, full response and error fields, labeled notes and API ID MGR-API-00002 | Pending | Pending |
