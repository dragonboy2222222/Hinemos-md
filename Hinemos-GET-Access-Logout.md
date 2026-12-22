# Hinemos `GET /access/logout` in detail

This guide covers logout in Hinemos `7.2.0_2`, commit `7ad7c7a5`. **Manager removes the bearer token presented in the request. The Web Client also drops its locally stored tokens and marks that Manager connection disconnected.** The local cleanup runs even when the request to Manager fails. [Endpoint][endpoint] · [Token removal][revoke] · [Client disconnect][disconnect]

## 1. HTTP request and headers

| Part | Value |
| --- | --- |
| HTTP method | `GET` |
| Resource path in the Java annotations | `/access/logout` |
| Full path on the standard Manager listener | `/HinemosWeb/api/AccessRestEndpoints/access/logout` |
| OpenAPI operation ID | `accessLogout` |
| Credential | `Authorization: Bearer <current-token>` |
| Request body or request DTO | None |
| Path and query parameters | None |
| Response media type | `application/json` |

The full path combines the service mount `/HinemosWeb/api`, the resource group `/AccessRestEndpoints`, the class path `/access`, and the method path `/logout`. Logout changes Manager state even though this Hinemos version exposes it as an HTTP GET. [Service mount][mount] · [Resource publication][publish] · [Class path][route] · [Endpoint][endpoint]

```http
GET /HinemosWeb/api/AccessRestEndpoints/access/logout HTTP/1.1
Host: manager.example.test:8080
Authorization: Bearer <current-token>
Accept: application/json
```

The header value and the token ID extracted from it are both Java strings. The standard Java client sends `Authorization`. Manager's filter also recognizes `X-HinemosToken` and checks it first if present. The result DTO is JSON, so `Accept: application/json` describes the format the client wants back. [Header names][headers] · [Bearer filter][filter] · [Client header][client-header]

## 2. Java annotations on the endpoint

| Annotation | Role |
| --- | --- |
| `@Path("/access")` | Defines the JAX-RS route prefix for the class. |
| `@GET` and `@Path("/logout")` | Route a GET request to `AccessRestEndpoints.logout()`. |
| `@Produces(MediaType.APPLICATION_JSON)` | Declares the JSON response format. |
| `@Context Request` and `@Context UriInfo` | Let JAX-RS supply HTTP and URI metadata. The method body reads the current token from `HinemosSessionContext`. |
| `@Operation(operationId = ... + "Logout")` | Gives OpenAPI the operation ID `accessLogout`, also used by the generated Java client. |
| `@APIResponses`, `@APIResponse`, `@Content`, and `@Schema` | Describe `200` with `LogoutResponse` and `401`, `403`, and `500` with `ExceptionBody`. |
| `@RestLogFunc(name = LogFuncName.Access)` | Sets the class-level access log category. |
| `@RestLog(action = LogAction.Logout, target = LogTarget.Null, type = LogType.LOGIN)` | Supplies Hinemos audit metadata. The action is Logout in the login audit category. |
| `@IgnoreCommandline` | Marks the endpoint for exclusion from Hinemos command-line generation. |

[Class annotations][route] · [Method annotations][endpoint] · [Command-line annotation definition][commandline]

## 3. From the Logout button to token removal

```mermaid
sequenceDiagram
    actor U as User
    participant W as Hinemos Web Client
    participant F as Manager bearer filter
    participant E as AccessRestEndpoints
    participant A as RestHttpBearerAuthenticator

    U->>W: Click Logout for a connected Manager
    W->>F: GET /access/logout with current bearer token
    alt Bearer token accepted
        F->>E: Continue with token ID in request context
        E->>A: logout(token ID)
        A-->>E: Boolean indicating token removal
        E-->>W: 200 with LogoutResponse
    else Missing or rejected token
        F-->>W: 401 with ExceptionBody
    end
    Note over W: Clear local tokens and mark this Manager disconnected
```

1. **The button listener begins the workflow.** In `LoginDialog`, the connected Manager row has a Logout button. Its `SelectionAdapter.widgetSelected()` callback calls `RestLoginManager.disconnect(managerName)`. That calls `RestConnectManager.logout(managerName)`, which delegates to the selected `RestConnectUnit.disconnect()`. [Button callback][button] · [Workflow][client-logout] · [Connection manager][connection-manager]
2. **The REST wrapper sends the request.** `RestConnectUnit.disconnect()` calls `AccessRestClientWrapper.logout()`. Its `executeMethod(DefaultApi)` callback invokes `DefaultApi.accessLogout()` through `RestUrlSequentialExecuter`. The API client attaches the current bearer token. [Disconnect][disconnect] · [REST wrapper][wrapper] · [REST execution][executor] · [Header setup][client-header]
3. **Manager authenticates before running the endpoint.** `AccessRestFilterRegistration` attaches `BearerAuthenticationFilter` to logout. Authentication checks that the token is present, recognized, and unexpired. It records the validated token ID in `HinemosSessionContext`. An authentication error can end the request before the endpoint is called. [Filter registration][registration] · [Filter behavior][filter] · [Token validation][check]
4. **Manager removes the token.** `AccessRestEndpoints.logout()` passes the validated ID to `RestHttpBearerAuthenticator.logout(String)`. That method removes the corresponding entry from its token map and returns a primitive `boolean`. The result applies to the token presented for this request. [Endpoint][endpoint] · [Token removal][revoke]
5. **The client clears the connection.** `RestConnectUnit.disconnect()` clears local token data, token expiration data, and connection-failure tracking for the URLs on that connection. It then sets `LoginAccount.STATUS_UNCONNECTED`. The surrounding workflow also updates the status bar. [Connection cleanup][disconnect] · [UI cleanup][client-logout]

## 4. Success response DTO down to field types

On normal success, the endpoint returns **HTTP `200 OK`** and a `LogoutResponse` DTO.

| JSON field | Exact Java type | JSON type | Meaning |
| --- | --- | --- | --- |
| `result` | `java.lang.Boolean` | Boolean | `true` when the authenticator removed the token. The method's primitive `boolean` result is boxed into this DTO field. |
| `message` | `java.lang.String` | String | The endpoint sets the text `logout success.` and passes the DTO through the language converter. |

[DTO declaration][response] · [Response construction][endpoint]

```json
{
  "result": true,
  "message": "logout success."
}
```

The endpoint builds `200` after a normal return from the authenticator, regardless of the returned Boolean. If the authenticator finds the token entry already absent at its own lookup, it returns `false` and the method still uses the same message. A token already missing or invalid **at the start of the HTTP request** normally fails the bearer filter with `401` before this code runs. [Token removal return value][revoke] · [Endpoint return][endpoint] · [Bearer checks][check] · [Filter error mapping][authorization]

## 5. Exceptions and error response DTO

The endpoint declares `InvalidUserPass`, `InvalidRole`, and `HinemosUnknown`. The bearer filter can return an error before the endpoint executes. If an exception propagates from the endpoint, Hinemos's JAX-RS exception mapper builds the HTTP error response. [Endpoint signature][endpoint] · [Filter behavior][filter] · [Exception mapper][mapper]

| HTTP status | Exception or condition | Meaning for logout |
| --- | --- | --- |
| `401 Unauthorized` | `InvalidUserPass` | Missing or unusable bearer credentials, or an unknown or expired token. The code uses this exception name for token authentication failures. [Missing header][missing] · [Token checks][check] · [Filter response][authorization] |
| `403 Forbidden` | `InvalidRole` | The documented mapping for a failed authorization check. The logout method has no endpoint-specific role annotation. [Authorization checks][check] · [Endpoint declaration][endpoint] · [Filter response][authorization] |
| `500 Internal Server Error` | `HinemosUnknown` or an unmapped server exception | Manager could not complete normal processing. The bearer-authentication layer handles `HinemosUnknown`, and the exception mapper supplies the general server-error fallback. [Filter response][authorization] · [Exception mapper][mapper] |
| `400 Bad Request` | `InvalidSetting` for a supplied client version mismatch | The shared version filter can reject the request before the endpoint. This response does not appear in the logout method's OpenAPI annotations. [Filter registration][registration] · [Client settings filter][settings] · [Version check][version] |

| Error JSON field | Java type | JSON type | Meaning |
| --- | --- | --- | --- |
| `status` | `int` | Integer number | HTTP status copied into the error body. |
| `message` | `String` | String | Error message processed for localization where applicable. |
| `exception` | `String` | String | Fully qualified Java exception class name. |
| `stack` | `List<String>` | Array of strings | Java stack frames serialized as text. |

[ExceptionBody source][errors]

Example `401` body with illustrative message text and a shortened stack.

```json
{
  "status": 401,
  "message": "The access token is invalid.",
  "exception": "com.clustercontrol.fault.InvalidUserPass",
  "stack": []
}
```

## 6. What a failed logout means to the client

The generated client raises `ApiException` for an unsuccessful call. `RestUrlSequentialExecuter` passes it to `ExceptionUtil.conversionApiException()`. That utility can reconstruct a Hinemos exception from `ExceptionBody` or classify an error with no response body as `RestConnectFailed`. The wrapper propagates recognized exceptions and converts unexpected ones to `HinemosUnknown`. [REST execution][executor] · [Client exception conversion][client-errors] · [Wrapper][wrapper]

`RestConnectUnit.disconnect()` logs communication, authentication, or other errors and then clears local connection state. If the network call fails, the UI can show the Manager as disconnected while the server-side outcome remains unknown to the client. [Client disconnect and cleanup][disconnect]

[route]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/AccessRestEndpoints.java#L144-L149
[endpoint]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/AccessRestEndpoints.java#L251-L274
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
[revoke]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/util/RestHttpBearerAuthenticator.java#L137-L148
[response]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/dto/LogoutResponse.java#L10-L39
[errors]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/exception/ExceptionBody.java#L16-L69
[mapper]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/exception/HinemosRestExceptionMapper.java#L55-L111
[button]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginDialog.java#L379-L404
[client-logout]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestLoginManager.java#L177-L200
[connection-manager]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectManager.java#L371-L377
[disconnect]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java#L475-L496
[wrapper]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/util/AccessRestClientWrapper.java#L156-L173
[executor]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestUrlSequentialExecuter.java#L31-L54
[client-header]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java#L382-L387
[client-errors]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/ExceptionUtil.java#L26-L93
[commandline]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/annotation/cmdtool/IgnoreCommandline.java#L16-L23
