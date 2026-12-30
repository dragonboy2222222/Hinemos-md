# MGR-API-00001 Login and Token Acquisition API - Detailed Design

## 1. Document Information

| No. | Item | Description |
|---|---|---|
| 1 | Document Name | MGR-API-00001 Login and Token Acquisition API - Detailed Design |
| 2 | Document Type | API Detailed Design |
| 3 | System Name | Hinemos |
| 4 | Purpose | Document the login REST API request, response, validation and exception handling with source traceability. |
| 5 | Scope | Initial client login, token issuance and Manager initialization information. Excludes relogin, logout and recovery. |
| 6 | Target ID | MGR-API-00001 |
| 7 | Target Name | Login and Token Acquisition API |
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
| API ID | MGR-API-00001 |
| API Name | Login and Token Acquisition API |
| HTTP Method | POST |
| URL | `/access/login` |
| Java Endpoint Class | `com.clustercontrol.rest.endpoint.access.AccessRestEndpoints` |
| Java Endpoint Method | `login()`; body accepted as `String requestBody` and converted to `LoginRequest` |
| Endpoint Source Path | `HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/AccessRestEndpoints.java` |

**Note: Endpoint routing and annotations**

The class-level `@Path("/access")` and method-level `@POST` and `@Path("/login")` define the resource route. `@Consumes` and `@Produces` declare JSON. Initial login does not require an existing bearer token. `AccessRestEndpoints.java:143, 163–178` · `AccessRestFilterRegistration.java:30–40`.

## 3. Request Specification

### 3.1 Path and Query Parameters

| Parameter | Location | Required | Data Type | Source Evidence | Verification Status |
|---|---|---|---|---|---|
| None | N/A | N/A | N/A | `AccessRestEndpoints.java:143, 163–178` | Source verified |

### 3.2 Request Body and Request DTO

Request DTO: `com.clustercontrol.rest.endpoint.access.dto.LoginRequest`, implementing `RequestDto`.

| Field | Type | Required | Constraints / Description | Request DTO Class | Source Evidence | Verification Status |
|---|---|---|---|---|---|---|
| `userId` | String | Needed for successful login | Account ID; `@RestItemName(USER_ID)` field label | LoginRequest | `LoginRequest.java:20–32` | Source verified |
| `password` | String | Needed for successful login | Account password; `@RestItemName(PASSWORD)` field label | LoginRequest | `LoginRequest.java:23–24, 34–40` | Source verified |

**Note: DTO-level validation**

The DTO has no field-level required or length annotations, and `correlationCheck()` is empty. A missing JSON property can deserialize to `null`. Authentication handles the resulting credentials after DTO validation. `LoginRequest.java:15–49` · `AccessRestEndpoints.java:181–186` · `AuthenticationParams.java:25–44`

### 3.3 Validation Evidence

| Validation Rule | Implementation Class / Method | Trigger / Condition | Source Evidence | Verification Status |
|---|---|---|---|---|
| Client form user ID | `LoginDialog.validate()` | Empty user ID | `LoginDialog.java:877, 936–943` | Source verified |
| Client form password | `LoginDialog.validate()` | Empty password | `LoginDialog.java:877, 944–951` | Source verified |
| JSON conversion | `RestObjectMapperWrapper.convertJsonToObject()` | Malformed JSON / mapping error becomes `InvalidSetting`; unknown fields ignored | `RestObjectMapperWrapper.java:28–42` | Source verified |
| DTO check | `RestCommonValitater.checkRequestDto()` and `LoginRequest.correlationCheck()` | Null DTO rejected; no correlation checks | `RestCommonValitater.java:47–51` · `LoginRequest.java:47–49` · `AccessRestEndpoints.java:181–183` | Source verified |
| Authentication | `RestHttpBearerAuthenticator.login()` → `AccessControllerBean.authenticate()` → `Authentication.execute()` | Unknown user / rejected password → `InvalidUserPass` | `RestHttpBearerAuthenticator.java:77–85` · `AccessControllerBean.java:239–250` · `Authentication.java:168–210` | Source verified |
| Client version | `ClientVersionCheckFilter` | A supplied version that differs from the Manager major version causes HTTP 400 before the endpoint runs | `ClientSettingAcquisitionFilter.java:60–64` · `ClientVersionCheckFilter.java:42, 47–68` | Source verified |

### 3.4 Request Example

```http
POST /access/login HTTP/1.1
Content-Type: application/json
Accept: application/json

{
  "userId": "example-user",
  "password": "<password>"
}
```

**Note: Request example**

Values are placeholders. The full deployed URL depends on the Manager's service mount. Optional headers include `Accept-Language`, `X-HinemosClientDatetimeFormat`, and `X-HinemosClientVersion` (`RestHeaderConstant.java:15–17` · `ClientSettingAcquisitionFilter.java:35–64`).

## 4. Response Specification

### 4.1 Successful Response DTO

| HTTP Status | Response DTO / Type | JSON Field | Java Type | Description | Source Evidence | Verification Status |
|---|---|---|---|---|---|---|
| 200 | LoginResponse | `token` | HinemosToken | Token details | `LoginResponse.java:15–24` · `AccessRestEndpoints.java:191–193` | Source verified |
| 200 | HinemosToken | `token.tokenId` | String | Bearer token ID | `HinemosToken.java:11, 18–31` · `RestHttpBearerAuthenticator.java:87–100` | Source verified |
| 200 | HinemosToken | `token.expirationDate` | String | Formatted expiration | `HinemosToken.java:12, 18–23, 33–39` · `AccessRestEndpoints.java:187–188` · `RestCommonConverter.java:67–73` | Source verified |
| 200 | HinemosToken | `token.validTermMinites` | Long | Token lifetime, minutes | `HinemosToken.java:13, 18–23, 41–47` · `AccessRestEndpoints.java:189–193` | Source verified |
| 200 | LoginResponse | `managerInfo` | ManagerInfoResponse | Manager settings | `LoginResponse.java:16, 26–32` · `AccessRestEndpoints.java:194–195` | Source verified |
| 200 | ManagerInfoResponse | `managerInfo.timeZoneOffset` | int | Raw UTC offset in milliseconds | `ManagerInfoResponse.java:14, 21–33` · `HinemosTime.java:130–137` | Source verified |
| 200 | ManagerInfoResponse | `managerInfo.timeOffsetMillis` | long | Scheduler time adjustment in milliseconds | `ManagerInfoResponse.java:15, 21–25, 35–41` · `HinemosTime.java:103–110` | Source verified |
| 200 | ManagerInfoResponse | `managerInfo.options` | Set<String> | Enabled Manager options | `ManagerInfoResponse.java:16, 21–25, 43–49` · `AccessRestEndpoints.java:194–195` | Source verified |

**Note: Token lifetime**

The source defines **1440 minutes** as the default for `rest.token.valid.term.minutes`. The REST service reads the setting at startup. The JSON spelling `validTermMinites` follows the Java field and getter. `HinemosPropertyCommon.java:709` · `RestServiceClientPlugin.java:87–89` · `HinemosToken.java:13, 41–47`

Expiration uses a valid request datetime pattern or falls back to the Manager setting. The filter logs an invalid datetime header and leaves formatting to the Manager setting. `ClientSettingAcquisitionFilter.java:42–58` · `RestCommonConverter.java:67–95`
### 4.2 HTTP Status and Error Responses

| HTTP Status | Condition | Error Response DTO / Format | Source Evidence | Verification Status |
|---|---|---|---|---|
| 400 Bad Request | JSON parse or mapping error, null DTO, invalid effective Manager datetime format, or supplied client version mismatch | ExceptionBody | `RestObjectMapperWrapper.java:30–39` · `RestCommonValitater.java:47–51` · `RestCommonConverter.java:77–95` · `ClientVersionCheckFilter.java:56–68` · `HinemosRestExceptionMapper.java:90–92` | Source verified |
| 401 Unauthorized | Unknown user or rejected credentials (`InvalidUserPass`) | ExceptionBody | `Authentication.java:174–181, 207–211` · `HinemosRestExceptionMapper.java:54–56, 69–82` | Source verified |
| 403 Forbidden | `InvalidRole`; mapped but not a typical initial-login outcome | ExceptionBody | `HinemosRestExceptionMapper.java:58–61, 69–82` | Source verified |
| 500 Internal Server Error | `HinemosUnknown` or unmapped server error | ExceptionBody | `HinemosRestExceptionMapper.java:64–65, 69–82, 104–110` | Source verified |

**Note: 403 mapping**

The credential login call does not set required system privileges, so it normally has an empty list. The common mapper still defines HTTP 403 for `InvalidRole`. `RestHttpBearerAuthenticator.java:77–85` · `AuthenticationParams.java:47–51` · `Authentication.java:213–225` · `HinemosRestExceptionMapper.java:58–61`

### 4.3 Exception Conversion Evidence

| Thrown Exception / Condition | Conversion Class / Method | Resulting HTTP Status / Body | Source Evidence | Verification Status |
|---|---|---|---|---|
| `InvalidSetting` / `HinemosInvalid` | `HinemosRestExceptionMapper` | 400 / ExceptionBody | `InvalidSetting.java:11` · `HinemosRestExceptionMapper.java:69–76, 78–92` | Source verified |
| `InvalidUserPass` | `HinemosRestExceptionMapper` | 401 / ExceptionBody | `HinemosRestExceptionMapper.java:54–56, 69–82` | Source verified |
| `InvalidRole` | `HinemosRestExceptionMapper` | 403 / ExceptionBody | `HinemosRestExceptionMapper.java:58–61, 69–82` | Source verified |
| `HinemosUnknown` / unmapped failure | `HinemosRestExceptionMapper` | 500 / ExceptionBody | `HinemosRestExceptionMapper.java:64–65, 69–82, 104–110` | Source verified |

`ExceptionBody` fields: `status` (int), `message` (String), `exception` (String), and `stack` (List<String>). `ExceptionBody.java:17–37, 72–78`

### 4.4 Response Examples

**Success (illustrative):**

```json
{
  "token": {"tokenId": "<bearer-token>", "expirationDate": "2026-12-23 11:00:00.000", "validTermMinites": 1440},
  "managerInfo": {"timeZoneOffset": 0, "timeOffsetMillis": 0, "options": []}
}
```

**Invalid credentials (illustrative):**

```json
{
  "status": 401,
  "message": "user(example-user)/password is invalid combination",
  "exception": "com.clustercontrol.fault.InvalidUserPass",
  "stack": []
}
```

**Note: Response examples**

Examples are not runtime captures. Actual token, expiration, Manager settings, localized error text and stack frames vary. The example abbreviates the stack trace with an empty array. `ExceptionBody.java:26–37, 72–78`

### 4.5 Processing and Client Handoff

1. `LoginDialog.okPressed()` validates the form; `RestLoginManager.login()` begins connection. `LoginDialog.java:859–868` · `RestLoginManager.java:439–465`
2. `RestConnectUnit.connect()` creates `LoginRequest`; `AccessRestClientWrapper.loginByUrl()` calls generated `DefaultApi.accessLogin(req)`. `RestConnectUnit.java:436–445` · `AccessRestClientWrapper.java:87–96, 110–120`
3. `AccessRestEndpoints.login()` parses and checks the DTO; `RestHttpBearerAuthenticator.login()` calls `AccessControllerBean.authenticate()` and `Authentication.execute()`. `AccessRestEndpoints.java:181–186` · `RestHttpBearerAuthenticator.java:77–85` · `AccessControllerBean.java:239–245`
4. Manager issues the token and Manager information; client stores the token, calculates a renewal deadline and checks time zone compatibility. `AccessRestEndpoints.java:186–199` · `AccessRestClientWrapper.java:89–93` · `RestConnectUnit.java:445–469, 526–535`
5. The wrapper delegates generated-client errors to `ExceptionUtil.conversionApiException()`. It reconstructs supported exceptions from the Manager’s `ExceptionBody` or returns `RestConnectFailed` when the response body is null. `AccessRestClientWrapper.java:97–105` · `ExceptionUtil.java:26–39, 56–93`



**Note: Client-side outcome**

The client can report `InvalidTimezone` even after Manager returns HTTP 200, because its local compatibility check occurs after the API response. `AccessRestEndpoints.java:192–199` · `RestConnectUnit.java:445–459`

## 5. Revision History

| No. | Version | Revision Date | Revised By | Revision Details | Reviewer | Review Status |
|---|---|---|---|---|---|---|
| 1 | 1.0 | 2026-12-22 | Thein Paing Htun | Initial English detailed design for login API | Pending | Pending |
| 2 | 1.1 | 2026-12-23 | Thein Paing Htun | Aligned login details to reference analysis | Pending | Pending |
| 3 | 1.2 | 2026-12-23 | Thein Paing Htun | Changed API ID to MGRAPI-00001; retargeted GitHub links to requested SHA; labeled notes; removed four Basic Information rows | Pending | Pending |
