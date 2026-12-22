# Hinemos `GET /access/manager/connect` in detail

This guide covers the authenticated connection check in Hinemos `7.2.0_2`, commit `7ad7c7a5`. The Web Client calls it after sign-in and during periodic session checks. A successful call tells the client that Manager answered the request and accepted the bearer token for this operation. [Initial session check][startup] · [Session check][session] · [Endpoint][endpoint]

## 1. HTTP request and headers

| Part | Value |
| --- | --- |
| HTTP method | `GET` |
| Resource path declared in Java | `/access/manager/connect` |
| Full path on the standard Manager listener | `/HinemosWeb/api/AccessRestEndpoints/access/manager/connect` |
| OpenAPI operation ID | `accessConnectCheck` |
| Credential | `Authorization: Bearer <current-token>` |
| Request body or request DTO | None |
| Path and query parameters | None |
| Response media type | `application/json` |

The full path combines the service mount `/HinemosWeb/api`, the group `/AccessRestEndpoints`, the class path `/access`, and the method path `/manager/connect`. [Service mount][mount] · [Group publication][publish] · [Class path][route] · [Method path][endpoint]

```http
GET /HinemosWeb/api/AccessRestEndpoints/access/manager/connect HTTP/1.1
Host: manager.example.test:8080
Authorization: Bearer <current-token>
Accept: application/json
```

The header value and the extracted token ID are **strings**. The Hinemos Java client sets `Authorization`. Manager also accepts `X-HinemosToken` and checks it first if present. Optional client headers can carry language, date format, and client version. [Header names][headers] · [Bearer filter][filter] · [Java client header][client-header] · [Client settings filter][settings]

## 2. Java annotations

| Annotation | Role |
| --- | --- |
| `@Path("/access")` | JAX-RS route prefix on the resource class. |
| `@GET` and `@Path("/manager/connect")` | Dispatch the GET to `AccessRestEndpoints.connectCheck()`. |
| `@Produces(MediaType.APPLICATION_JSON)` | Declares JSON as the response format. |
| `@Context Request` and `@Context UriInfo` | Let JAX-RS inject HTTP and URI metadata. The method body uses neither parameter. |
| `@Operation(operationId = ... + "ConnectCheck")` | Gives the operation its OpenAPI name `accessConnectCheck`. The generated Java method uses the same name. |
| `@APIResponses`, `@APIResponse`, `@Content`, and `@Schema` | Describe `200` with `ConnectCheckResponse` and `401`, `403`, and `500` with `ExceptionBody`. |
| `@RestLogFunc(name = LogFuncName.Access)` | Assigns the access log category to the resource class. |
| `@RestLog(action = LogAction.Get, target = LogTarget.Null, type = LogType.REFERENCE)` | Supplies Hinemos audit metadata for a reference operation. |
| `@IgnoreCommandline` | Marks the method for exclusion from command-line generation. |
| `@IgnoreReference` | Marks the method for exclusion from automatic reference documentation generation. |

[Class annotations][route] · [Endpoint annotations][endpoint] · [Command-line annotation][commandline] · [Reference annotation][reference]

## 3. Which methods run and when

```mermaid
sequenceDiagram
    participant S as ClientSession
    participant W as AccessRestClientWrapper
    participant F as Manager bearer filter
    participant E as AccessRestEndpoints

    Note over S: Immediately after login or on a periodic check
    S->>W: connectCheck()
    W->>F: GET /access/manager/connect with bearer token
    alt Token accepted
        F->>E: Run connectCheck()
        E-->>W: 200 with result true and connect ok
        W-->>S: ConnectCheckResponse
        Note over S: Consider renewal and check the repository timestamp
    else Missing or rejected token
        F-->>W: 401 with ExceptionBody
        W-->>S: Throw converted client exception
        Note over S: Schedule forced disconnect if the wrapper fails
    end
```

1. **The session code starts the check.** `RestLoginManager.login()` calls `ClientSession.doCheck()` once the connection has been established. The same login flow starts the periodic checking task when its interval enables it. In RAP, the timer calls `ClientSession.doCheck()` on later ticks. [Initial check][startup] · [Timer setup][timer] · [RAP timer callback][tick]
2. **The client sends the request.** `ClientSession.doCheck()` calls `AccessRestClientWrapper.connectCheck()` for an active Manager. The wrapper selects a URL, calls `connectCheckByUrl()`, then invokes `DefaultApi.accessConnectCheck()` using an authenticated API client. If a URL produces `RestConnectFailed`, the wrapper marks it unreachable and can try the next configured URL. [Session call][session] · [REST wrapper][wrapper]
3. **Manager checks the token.** Access endpoint registration attaches `BearerAuthenticationFilter` to the connection check. The filter reads the bearer header, checks the token through the shared authenticator, and can abort the request before dispatching to `AccessRestEndpoints.connectCheck()`. [Registration][registration] · [Filter][filter] · [Token validation][check]
4. **The endpoint builds a small success response.** `connectCheck()` creates a `ConnectCheckResponse`, sets `result` to `Boolean.TRUE` and `message` to `connect ok.`, runs the message converter, and returns `200 OK`. [Endpoint][endpoint]
5. **The client continues the session check.** `ClientSession.doCheck()` logs the DTO and, on the successful call path, considers token renewal and reads the repository update timestamp. Those steps are separate calls from the connection check. [Session call and follow-up][session]

`RestConnectUnit.connect()` is the Java method that establishes a connection through initial login. `AccessRestEndpoints.connectCheck()` is this API's Manager-side handler for checking an already authenticated connection. [Initial connection method][connect-unit] · [Checking an active connection][session] · [Endpoint][endpoint]

## 4. Success response DTO down to field types

**HTTP `200 OK`** returns the Java DTO `ConnectCheckResponse` as JSON.

| JSON field | Exact Java type | JSON type | Meaning |
| --- | --- | --- | --- |
| `result` | `java.lang.Boolean` | Boolean | The endpoint sets it to `true` when it runs successfully. |
| `message` | `java.lang.String` | String | The endpoint sets it to `connect ok.` and runs the message converter. |

[Response DTO][response] · [Response construction][endpoint]

```json
{
  "result": true,
  "message": "connect ok."
}
```

The session code treats a successful HTTP call as the check passing. It logs the returned DTO and proceeds without branching on `result`. [Session call and follow-up][session]

## 5. Exceptions and error response DTO

The method declares `InvalidUserPass`, `InvalidRole`, and `HinemosUnknown`. In practice, the bearer filter performs the sign-in state check before the endpoint body runs. If an exception propagates from an endpoint, Hinemos's JAX-RS mapper supplies the HTTP status and JSON error body. [Endpoint signature][endpoint] · [Filter][filter] · [Exception mapper][mapper]

| HTTP status | Exception or condition | Meaning |
| --- | --- | --- |
| `401 Unauthorized` | `InvalidUserPass` | A missing, unusable, unknown, or expired bearer token. The exception name is shared with credential failures during initial login. [Missing header handling][missing] · [Token checks][check] · [Filter mapping][authorization] |
| `403 Forbidden` | `InvalidRole` | The documented response for an authorization failure. This endpoint has no explicit administrator-only or endpoint-specific privilege annotation. [Endpoint][endpoint] · [Authorization mapping][authorization] |
| `500 Internal Server Error` | `HinemosUnknown` or unmapped server exception | The authentication layer can fail internally. The mapper also supplies `500` as the fallback for otherwise unmapped server errors. [Filter mapping][authorization] · [Exception mapper][mapper] |
| `400 Bad Request` | `InvalidSetting` from client version checking | The shared version filter can reject a supplied incompatible client version before the endpoint runs. The endpoint's own OpenAPI annotations omit `400`. [Filter registration][registration] · [Version validation][version] · [Endpoint][endpoint] |

| Error JSON field | Java type | JSON type | Meaning |
| --- | --- | --- | --- |
| `status` | `int` | Integer number | HTTP status copied into the body. |
| `message` | `String` | String | Exception message, processed for localization where applicable. |
| `exception` | `String` | String | Fully qualified Java exception class name. |
| `stack` | `List<String>` | Array of strings | Java stack frames serialized as text. |

[ExceptionBody DTO][errors]

Example `401` response with illustrative message text and a shortened stack.

```json
{
  "status": 401,
  "message": "The access token is invalid.",
  "exception": "com.clustercontrol.fault.InvalidUserPass",
  "stack": []
}
```

## 6. What a failed check means to the client

The generated Java client throws `ApiException` for a failed call. `ExceptionUtil.conversionApiException()` tries to rebuild the Hinemos exception described in `ExceptionBody`. It treats a missing response body as a connection failure. When the wrapper exhausts its available connection attempts or propagates another error, `ClientSession.doCheck()` takes the forced-logout path for that Manager. `RestLoginManager.forceLogout()` schedules disconnect and displays an error dialog when it can open one. [Exception conversion][client-errors] · [Wrapper retry][wrapper] · [Session failure handling][session] · [Forced logout][force-logout]

[route]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/AccessRestEndpoints.java#L144-L149
[endpoint]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/AccessRestEndpoints.java#L284-L306
[mount]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_bootstrap/com/clustercontrol/plugin/impl/RestServicePlugin.java#L53
[publish]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_bootstrap/com/clustercontrol/plugin/impl/RestServiceClientPlugin.java#L195-L200
[registration]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/AccessRestFilterRegistration.java#L25-L41
[headers]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosCommon/src/com/clustercontrol/bean/RestHeaderConstant.java#L15-L21
[filter]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/filter/BearerAuthenticationFilter.java#L37-L61
[settings]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/filter/ClientSettingAcquisitionFilter.java#L35-L64
[version]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/filter/ClientVersionCheckFilter.java#L47-L68
[authorization]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/util/RestAuthenticator.java#L194-L219
[missing]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/util/RestAuthenticator.java#L125-L138
[check]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/util/RestHttpBearerAuthenticator.java#L160-L225
[response]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/dto/ConnectCheckResponse.java#L10-L39
[errors]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/exception/ExceptionBody.java#L16-L69
[mapper]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/exception/HinemosRestExceptionMapper.java#L55-L111
[startup]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestLoginManager.java#L461-L473
[timer]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/util/ClientSession.java#L65-L76
[tick]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/client_switch/RAP/src_client/com/clustercontrol/accesscontrol/util/SessionTimer.java#L58-L70
[session]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/util/ClientSession.java#L136-L175
[force-logout]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestLoginManager.java#L539-L557
[wrapper]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/util/AccessRestClientWrapper.java#L123-L153
[client-header]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java#L382-L387
[client-errors]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/ExceptionUtil.java#L26-L93
[commandline]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/annotation/cmdtool/IgnoreCommandline.java#L16-L23
[reference]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/annotation/cmdtool/IgnoreReference.java#L16-L23
[connect-unit]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java#L436-L469
