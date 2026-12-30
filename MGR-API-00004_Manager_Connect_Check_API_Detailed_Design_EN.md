# MGR-API-00004 Manager Connect Check API - Detailed Design

## 1. Document Information

| No. | Item | Description |
|---|---|---|
| 1 | Document Name | MGR-API-00004 Manager Connect Check API - Detailed Design |
| 2 | Document Type | API Detailed Design |
| 3 | System Name | Hinemos |
| 4 | Purpose | Document the authenticated Manager connection-check REST API, request and response contract, validation and exception conversion with source-code traceability. |
| 5 | Scope | Connection checks after initial sign-in and during periodic session checks, including checking an unreachable URL when the client retries it; excludes the initial login and token renewal operations themselves. |
| 6 | Target ID | MGR-API-00004 |
| 7 | Target Name | Manager Connect Check API |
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
| API ID | MGR-API-00004 |
| API Name | Manager Connect Check API |
| HTTP Method | GET |
| JAX-RS Relative Path | `/access/manager/connect` |
| Manager Service Path | `/HinemosWeb/api/AccessRestEndpoints/access/manager/connect` |
| Java Endpoint Class | `com.clustercontrol.rest.endpoint.access.AccessRestEndpoints` |
| Java Endpoint Method | `connectCheck()`; JAX-RS request/URI context arguments are supplied but not used in the method body |
| Endpoint Source Path | `HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/AccessRestEndpoints.java` |

**Note: Endpoint routing and annotations**

Class-level `@Path("/access")` and method-level `@GET @Path("/manager/connect")` select the handler. `@Produces(MediaType.APPLICATION_JSON)` declares the response type; the endpoint has no request DTO. `@RestLog` uses `Get` and `REFERENCE` metadata; `@IgnoreCommandline` and `@IgnoreReference` affect generated tooling/documentation. OpenAPI responses list 200 (`ConnectCheckResponse`), 401, 403 and 500 (`ExceptionBody`). `AccessRestEndpoints.java:143, 284–306` The Manager publishes the access service under `/HinemosWeb/api/AccessRestEndpoints`. `RestServicePlugin.java:53` · `RestServiceClientPlugin.java:194–200`

## 3. Request Specification

### 3.1 Path and Query Parameters

| No. | Parameter | Location | Required | Data Type | Source Evidence | Verification Status |
|---|---|---|---|---|---|---|
| 1 | None | N/A | N/A | N/A | `AccessRestEndpoints.java:284–296` | Source verified |

### 3.2 Request Body and Request DTO

| Field | Type | Required | Constraints / Description | Request DTO Class | Source Evidence | Verification Status |
|---|---|---|---|---|---|---|
| Request body | N/A | No | No request body or DTO; the check is an authenticated GET. | N/A | `AccessRestEndpoints.java:284–296` · `AccessRestFilterRegistration.java:30–40` | Source verified |
| `Authorization: Bearer <current-token>` | String HTTP header | Yes for standard client | Current token ID identifies the authenticated connection; not a JSON field. | N/A | `RestConnectUnit.java:382–387` · `BearerAuthenticationFilter.java:47–60` | Source verified |

**Note: Header handling**

The Java client sends `Authorization: Bearer <current-token>`. When `X-HinemosToken` is supplied, the Manager checks that header first and expects a Bearer value there too. Optional headers carry language, datetime format, and client version. `RestHeaderConstant.java:15–20` · `BearerAuthenticationFilter.java:47–55` · `ClientSettingAcquisitionFilter.java:35–64`

### 3.3 Validation Evidence

| Validation Rule | Implementation Class / Method | Trigger / Condition | Source Evidence | Verification Status |
|---|---|---|---|---|
| Check active session | `ClientSession.doCheck()` | After login and on periodic timer ticks, call `AccessRestClientWrapper.connectCheck()` for active Manager | `ClientSession.java:136–155` · `RestLoginManager.java:464–472` · `SessionTimer.java (RAP):64` · `SessionTimer.java (RCP):55` | Source verified |
| Retry previously unreachable URL | `RestConnectUnit.RestUrlSetting.getApiClient()` | Existing token and unreachable URL trigger `connectCheckByUrl()` before reuse | `RestConnectUnit.java:257–262` | Source verified |
| Clear unreachable marker before retry | `RestUrlSetting.getApiClient()` | Temporarily clear marker to avoid recursive checks | `RestConnectUnit.java:258–262` | Source verified |
| Communication failure on retry | `RestUrlSetting.getApiClient()` | `RestConnectFailed` restores unreachable marker | `RestConnectUnit.java:263–265` | Source verified |
| Authentication or other retry error | `RestUrlSetting.getApiClient()` | `InvalidUserPass`, `InvalidRole`, or unexpected error clears the stored token and expiry. The client then attempts credential login for that URL | `RestConnectUnit.java:266–289` | Source verified |
| Bearer validation | `BearerAuthenticationFilter` / `RestHttpBearerAuthenticator` | Missing, invalid or expired bearer token rejected before endpoint | `AccessRestFilterRegistration.java:30–35` · `BearerAuthenticationFilter.java:47–65` · `RestAuthenticator.java:134–139, 199–221` · `RestHttpBearerAuthenticator.java:160–197` | Source verified |
| Client version validation | `ClientVersionCheckFilter` | A supplied client version that differs from the Manager major version causes HTTP 400 | `ClientVersionCheckFilter.java:42, 47–68` | Source verified |

**Note: Connect check versus initial connection**

`RestConnectUnit.connect()` performs initial login, whereas `AccessRestEndpoints.connectCheck()` checks an already authenticated connection. The check runs after sign-in and during session maintenance, not only when recovering an unreachable URL. `RestConnectUnit.java:436–469` · `RestLoginManager.java:464–472` · `ClientSession.java:136–155` · `AccessRestEndpoints.java:296–305`

### 3.4 Request Example

```http
GET /HinemosWeb/api/AccessRestEndpoints/access/manager/connect HTTP/1.1
Host: manager.example.com
Authorization: Bearer <current-token>
Accept: application/json
```

**Note: Request example**

`<current-token>` is a placeholder; no request body is sent. The full deployed URL depends on the Manager's service mount and host settings.

## 4. Response Specification

### 4.1 Successful Response DTO

| HTTP Status | Response DTO / Type | Field | Data Type | Description | Source Evidence | Verification Status |
|---|---|---|---|---|---|---|
| 200 | ConnectCheckResponse | `result` | `java.lang.Boolean` | Endpoint sets `Boolean.TRUE` when it executes successfully | `ConnectCheckResponse.java:15–24` · `AccessRestEndpoints.java:299–305` | Source verified |
| 200 | ConnectCheckResponse | `message` | `java.lang.String` | Endpoint sets `connect ok.` and passes the message through the language converter | `ConnectCheckResponse.java:16, 26–32` · `AccessRestEndpoints.java:299–305` | Source verified |

**Note: Meaning of success**

HTTP 200 indicates the Manager answered and accepted the bearer token for this operation. `ClientSession.doCheck()` logs the DTO and proceeds on the successful HTTP path without branching on `result`. `BearerAuthenticationFilter.java:54–65` · `AccessRestEndpoints.java:299–305` · `ClientSession.java:152–161`

### 4.2 HTTP Status and Error Responses

| HTTP Status | Condition | Error Response DTO / Format | Source Evidence | Verification Status |
|---|---|---|---|---|
| 400 Bad Request | Supplied incompatible client version, rejected by shared filter | ExceptionBody | `ClientVersionCheckFilter.java:42, 47–68` | Source verified |
| 401 Unauthorized | Missing, unusable, unknown or expired bearer token (`InvalidUserPass`) | ExceptionBody | `RestAuthenticator.java:134–139, 199–206, 216–221` · `RestHttpBearerAuthenticator.java:166–195` | Source verified |
| 403 Forbidden | Common mapping for `InvalidRole`. This endpoint declares no specific admin or system privilege requirement | ExceptionBody | `RestAuthenticator.java:199–210` · `AccessRestEndpoints.java:284–296` | Source verified |
| 500 Internal Server Error | `HinemosUnknown` or otherwise unmapped server exception | ExceptionBody | `RestAuthenticator.java:211–214, 231–239` · `BearerAuthenticationFilter.java:62–66` · `HinemosRestExceptionMapper.java:64–76, 104–110` | Source verified |

**Client-side connection failures**

When an `ApiException` has a null response body, the client converts it to `RestConnectFailed`. This includes failures without an HTTP response and responses with no body exposed by the client. Bearer authentication can reject a request before the endpoint runs. `ExceptionUtil.java:26–39` · `AccessRestClientWrapper.java:128–149` · `BearerAuthenticationFilter.java:54–65`

### 4.3 Exception Conversion Evidence

| Thrown Exception / Condition | Conversion Class / Method | Resulting HTTP Status / Body | Source Evidence | Verification Status |
|---|---|---|---|---|
| `InvalidUserPass` | `RestAuthenticator` filter response | 401 / ExceptionBody | `RestAuthenticator.java:134–139, 203–206, 216–221` | Source verified |
| `InvalidRole` | `RestAuthenticator` filter response | 403 / ExceptionBody | `RestAuthenticator.java:207–210` | Source verified |
| `HinemosUnknown` / unexpected server failure | Filter response or `HinemosRestExceptionMapper` | 500 / ExceptionBody | `RestAuthenticator.java:211–214, 231–239` · `BearerAuthenticationFilter.java:62–66` · `HinemosRestExceptionMapper.java:64–76, 104–110` | Source verified |
| Incompatible client version | `ClientVersionCheckFilter` | 400 / ExceptionBody | `ClientVersionCheckFilter.java:56–68` | Source verified |
| `ApiException.getResponseBody() == null` | `ExceptionUtil.conversionApiException()` | Client-side `RestConnectFailed` | `ExceptionUtil.java:26–39` | Source verified |

`ExceptionBody` fields: `status` (int), `message` (String), `exception` (String, Java exception class name), `stack` (List<String>). `ExceptionBody.java:17–37, 72–78`

### 4.4 Response Examples

**Success (illustrative):**

```json
{
  "result": true,
  "message": "connect ok."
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

These are illustrative, not runtime captures. Actual error text and stack frames may differ; the stack is shortened.

### 4.5 Processing and Client Handoff

1. The login flow calls `ClientSession.doCheck()` after the connection setup step, and the session timers invoke it periodically. The method checks active Managers. `ClientSession.java:136–155` · `RestLoginManager.java:464–472` · `SessionTimer.java (RAP):64` · `SessionTimer.java (RCP):55`
2. `ClientSession.doCheck()` calls `AccessRestClientWrapper.connectCheck()`. The wrapper selects a URL and delegates to `connectCheckByUrl()`, which invokes `DefaultApi.accessConnectCheck()`. `ClientSession.java:145–156` · `AccessRestClientWrapper.java:123–153`
3. The Manager runs its Bearer authentication filter before executing the endpoint. `AccessRestFilterRegistration.java:30–40` · `BearerAuthenticationFilter.java:47–65`
4. `AccessRestEndpoints.connectCheck()` sets `result` to true and `message` to `"connect ok."`, calls the language converter, and returns HTTP 200. `AccessRestEndpoints.java:296–306`
5. After the check returns, the client evaluates token renewal and reads the repository update time as separate operations. An exception caught in this session-check block can trigger forced logout. `ClientSession.java:152–175` · `RestLoginManager.java:539–563`



**Note: URL retry and forced logout**

The wrapper marks the URL unreachable and advances to the next configured URL on `RestConnectFailed`; other wrapper errors can propagate immediately. The session check can schedule a disconnect and show an error dialog. `AccessRestClientWrapper.java:141–153` · `ClientSession.java:163–175` · `RestLoginManager.java:539–563`

## 5. Revision History

| No. | Version | Revision Date | Revised By | Revision Details | Reviewer | Review Status |
|---|---|---|---|---|---|---|
| 1 | 1.0 | 2026-12-22 | Thein Paing Htun | Initial English detailed design for Manager Connect Check API | Pending | Pending |
| 2 | 1.1 | 2026-12-23 | Thein Paing Htun | Aligned with detailed connection-check reference; updated scope, DTO, errors, processing flow, source links, note titles and API ID | Pending | Pending |
