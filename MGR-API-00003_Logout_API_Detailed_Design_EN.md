# MGR-API-00003 Logout API - Detailed Design

## 1. Document Information

| No. | Item | Description |
|---|---|---|
| 1 | Document Name |MGR-API-00003 Logout API - Detailed Design |
| 2 | Document Type | API Detailed Design |
| 3 | System Name | Hinemos |
| 4 | Purpose | Document the REST API request, response, validation and exception conversion for source-code traceability and review. |
| 5 | Scope | Termination of current authenticated Hinemos Client session; excludes initial login, renewal and recovery. |
| 6 | Target ID |MGR-API-00003 |
| 7 | Target Name | Logout API |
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
| API ID |MGR-API-00003 |
| API Name | Logout API |
| HTTP Method | GET |
| JAX-RS Relative Path | `/access/logout` |
| Manager Service Path | `/HinemosWeb/api/AccessRestEndpoints/access/logout` |
| Java Endpoint Class | `com.clustercontrol.rest.endpoint.access.AccessRestEndpoints` |
| Java Endpoint Method | `logout()`; reads validated token from `HinemosSessionContext` |
| Endpoint Source Path | `HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/AccessRestEndpoints.java` |

**Note: Endpoint routing and annotations**

Class-level `@Path("/access")` and method-level `@GET @Path("/logout")` select this handler. `@Produces(MediaType.APPLICATION_JSON)` describes the response. The method's OpenAPI annotations describe 200 with `LogoutResponse` and 401, 403 and 500 with `ExceptionBody`. Logout changes server-side state despite using GET in this Hinemos version. `AccessRestEndpoints.java:143, 251–265` · `RestHttpBearerAuthenticator.java:137–148` The Manager publishes the access service under `/HinemosWeb/api/AccessRestEndpoints`. `RestServicePlugin.java:53` · `RestServiceClientPlugin.java:194–200`

## 3. Request Specification

### 3.1 Path and Query Parameters

| No. | Parameter | Location | Required | Data Type | Source Evidence | Verification Status |
|---|---|---|---|---|---|---|
| 1 | None | N/A | N/A | N/A | `AccessRestEndpoints.java:251–262` | Source verified |

### 3.2 Request Body and Request DTO

| Field | Type | Required | Constraints / Description | Request DTO Class | Source Evidence | Verification Status |
|---|---|---|---|---|---|---|
| Request body | N/A | No | No JSON request body or request DTO | N/A | `AccessRestEndpoints.java:251–262` | Source verified |
| `Authorization: Bearer <current-token>` | String header | Yes for standard client | Current token identifies the session to terminate | N/A | `RestConnectUnit.java:382–387` · `BearerAuthenticationFilter.java:47–60` | Source verified |

**Note: Header handling**

The Java client sends `Authorization: Bearer <current-token>`. When the Manager receives `X-HinemosToken`, its filter checks that header first and expects a Bearer value there too. Both are HTTP headers. `RestHeaderConstant.java:18–20` · `BearerAuthenticationFilter.java:47–60`

### 3.3 Validation Evidence

| Validation Rule | Implementation Class / Method | Trigger / Condition | Source Evidence | Verification Status |
|---|---|---|---|---|
| Authentication filter | `BearerAuthenticationFilter` | Reject missing, invalid or expired bearer token before endpoint | `AccessRestFilterRegistration.java:30–35` · `BearerAuthenticationFilter.java:47–65` · `RestAuthenticator.java:134–139, 199–221` | Source verified |
| Token validation | `RestHttpBearerAuthenticator` | Current token must exist and be unexpired | `RestHttpBearerAuthenticator.java:160–197` | Source verified |
| Token removal | `RestHttpBearerAuthenticator.logout(String)` | Remove matching token entry and return a primitive `boolean` | `RestHttpBearerAuthenticator.java:137–148` | Source verified |
| Client cleanup | `RestConnectUnit.disconnect()` | Clear local token, expiry and failure tracking; mark disconnected even if request fails | `RestConnectUnit.java:475–496` | Source verified |
| Client version filter | `ClientVersionCheckFilter` | A supplied client version that differs from the Manager major version causes HTTP 400 before the endpoint runs | `ClientSettingAcquisitionFilter.java:60–64` · `ClientVersionCheckFilter.java:42, 47–68` | Source verified |

**Note: Token removal versus local cleanup**

Manager removes the bearer token presented in the request. The client clears its own stored connection state after the logout attempt, even when the Manager request fails. A failed request therefore does not prove that Manager removed the token. `AccessRestEndpoints.java:262–273` · `RestHttpBearerAuthenticator.java:137–148` · `RestConnectUnit.java:475–496`

### 3.4 Request Example

```http
GET /HinemosWeb/api/AccessRestEndpoints/access/logout HTTP/1.1
Host: manager.example.com
Authorization: Bearer <current-token>
Accept: application/json
```

**Note: Request example**

`<current-token>` is a placeholder; no request body is sent. The deployed host and service mount are configuration-dependent.

## 4. Response Specification

### 4.1 Successful Response DTO

| HTTP Status | Response DTO / Type | Field | Data Type | Description | Source Evidence | Verification Status |
|---|---|---|---|---|---|---|
| 200 | LogoutResponse | `result` | `java.lang.Boolean` | True if authenticator removed token; false if the token entry is already absent at the authenticator’s existence check | `LogoutResponse.java:15–24` · `AccessRestEndpoints.java:265–268` · `RestHttpBearerAuthenticator.java:137–148` | Source verified |
| 200 | LogoutResponse | `message` | `java.lang.String` | Endpoint sets `logout success.` for either result and passes the DTO to the language converter | `LogoutResponse.java:16, 26–32` · `AccessRestEndpoints.java:269–273` | Source verified |

**Note: Result interpretation**

If the bearer filter accepts the token but the authenticator finds the entry already absent, the handler can return HTTP 200 with `result: false`. The handler returns 200 when response construction completes normally. A missing or invalid token at authentication time receives 401 before the handler runs. `AccessRestEndpoints.java:265–274` · `BearerAuthenticationFilter.java:54–65` · `RestAuthenticator.java:134–139, 199–206` · `RestHttpBearerAuthenticator.java:185–197`

### 4.2 HTTP Status and Error Responses

| HTTP Status | Condition | Error Response DTO / Format | Source Evidence | Verification Status |
|---|---|---|---|---|
| 400 Bad Request | Supplied incompatible client version (shared filter) | ExceptionBody | `ClientVersionCheckFilter.java:42, 47–68` | Source verified |
| 401 Unauthorized | Missing, malformed, unknown or expired bearer token (`InvalidUserPass`) | ExceptionBody | `RestAuthenticator.java:134–139, 199–206, 216–221` · `RestHttpBearerAuthenticator.java:166–195` | Source verified |
| 403 Forbidden | Common mapping for `InvalidRole`. This endpoint declares no specific admin or system privilege requirement | ExceptionBody | `RestAuthenticator.java:199–210` · `AccessRestEndpoints.java:251–262` | Source verified |
| 500 Internal Server Error | `HinemosUnknown` or unmapped server failure | ExceptionBody | `RestAuthenticator.java:211–214, 231–239` · `BearerAuthenticationFilter.java:62–66` · `HinemosRestExceptionMapper.java:64–76, 104–110` | Source verified |

**Note: Error location**

Authentication and version errors can be returned before `AccessRestEndpoints.logout()` executes. The endpoint's OpenAPI responses list 200, 401, 403 and 500, whereas the shared version filter may additionally return 400. `BearerAuthenticationFilter.java:54–65` · `ClientVersionCheckFilter.java:56–68` · `AccessRestEndpoints.java:254–258`

### 4.3 Exception Conversion Evidence

| Thrown Exception / Condition | Conversion Class / Method | Resulting HTTP Status / Body | Source Evidence | Verification Status |
|---|---|---|---|---|
| `InvalidUserPass` | `RestAuthenticator` filter response | 401 / ExceptionBody | `RestAuthenticator.java:134–139, 203–206, 216–221` | Source verified |
| `InvalidRole` | `RestAuthenticator` filter response | 403 / ExceptionBody | `RestAuthenticator.java:207–210` | Source verified |
| `HinemosUnknown` or unexpected failure | Filter response / `HinemosRestExceptionMapper` | 500 / ExceptionBody | `RestAuthenticator.java:211–214, 231–239` · `BearerAuthenticationFilter.java:62–66` · `HinemosRestExceptionMapper.java:64–76, 104–110` | Source verified |
| Client version mismatch | `ClientVersionCheckFilter` | 400 / ExceptionBody | `ClientVersionCheckFilter.java:56–68` | Source verified |

`ExceptionBody` fields: `status` (int), `message` (String), `exception` (String, Java class name) and `stack` (List<String>). `ExceptionBody.java:17–37, 72–78`

### 4.4 Response Examples

**Success (illustrative):**

```json
{
  "result": true,
  "message": "logout success."
}
```

**Invalid token (illustrative):**

```json
{
  "status": 401,
  "message": "The access token is invalid.",
  "exception": "com.clustercontrol.fault.InvalidUserPass",
  "stack": []
}
```

**Note: Response examples**

Examples are not runtime captures. Error message text and stack details may vary; the stack is shortened here.

### 4.5 Processing and Client Handoff

1. For a connected Hinemos Manager, the Logout button callback invokes `RestLoginManager.disconnect(managerName)`, which calls `RestConnectManager.logout(managerName)`. `LoginDialog.java:384–395` · `RestLoginManager.java:177–186`
2. `RestConnectManager.logout(managerName)` delegates to `RestConnectUnit.disconnect()`, which attempts remote logout. `RestConnectManager.java:371–377` · `RestConnectUnit.java:475–488`
3. `AccessRestClientWrapper.logout()` uses the sequential URL executor to obtain an authenticated client and call the generated `DefaultApi.accessLogout()`. `AccessRestClientWrapper.java:156–168` · `RestUrlSequentialExecuter.java:32–41` · `RestConnectUnit.java:382–387`
4. The Manager validates the bearer credential. `AccessRestEndpoints.logout()` reads the token from the request context and calls the authenticator to remove that token’s entry. `BearerAuthenticationFilter.java:47–65` · `RestHttpBearerAuthenticator.java:185–197` · `AccessRestEndpoints.java:262–273` · `RestHttpBearerAuthenticator.java:137–148`
5. After the logout attempt, the client removes local tokens, expiry times, and unreachable markers for all configured URLs and sets its status to unconnected. This cleanup runs after handled logout exceptions as well. `RestConnectUnit.java:475–496`



**Note: Failed logout**

If network communication fails, the UI can show the Manager as disconnected while the server-side token-removal outcome remains unknown to the client. `ExceptionUtil.conversionApiException()` handles the generated client's API errors. `RestConnectUnit.java:475–496` · `RestUrlSequentialExecuter.java:32–51` · `ExceptionUtil.java:26–39, 56–93`

## 5. Revision History

| No. | Version | Revision Date | Revised By | Revision Details | Reviewer | Review Status |
|---|---|---|---|---|---|---|
| 1 | 1.0 | 2026-12-22 | Thein Paing Htun | Initial English detailed design for Logout API | Pending | Pending |
| 2 | 1.1 | 2026-12-23 | Thein Paing Htun | Updated from logout information reference; completed DTO, validation, error mapping, notes, source links and API ID | Pending | Pending |
