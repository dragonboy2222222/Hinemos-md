# Hinemos `GET /access/relogin` in detail

This guide covers token renewal in Hinemos `7.2.0_2`, commit `7ad7c7a5`. The Web Client checks whether an existing token is nearing expiry and calls `GET /access/relogin` when renewal is needed. Manager accepts the current bearer token and issues a new token for the same user. [Client renewal decision][decision] · [Manager endpoint][endpoint]

## 1. HTTP request and headers

| Part | Value |
| --- | --- |
| HTTP method | `GET` |
| Resource path in Java | `/access/relogin` |
| Full path on the standard Manager listener | `/HinemosWeb/api/AccessRestEndpoints/access/relogin` |
| Operation ID and generated client method | `accessRelogin` and `DefaultApi.accessRelogin()` |
| Authentication input | `Authorization: Bearer <current-token>` |
| Request body and DTO | None |
| Path and query parameters | None |
| Response media type | `application/json` |

The full route comes from the service mount `/HinemosWeb/api`, the published group `/AccessRestEndpoints`, the class-level path `/access`, and the method path `/relogin`. [Service mount][mount] · [Access resource registration][publish] · [Class path][route] · [Method path][endpoint]

```http
GET /HinemosWeb/api/AccessRestEndpoints/access/relogin HTTP/1.1
Host: manager.example.test:8080
Authorization: Bearer <current-token>
Accept: application/json
```

The input value is the **current token ID as text**. The HTTP header is a string, and the Java authenticator receives it as a `String` before extracting the token ID. Hinemos also recognizes a custom `X-HinemosToken` header and gives it precedence when present. The standard Java client sends the `Authorization` header. Optional Hinemos client headers can specify language, date format, or client version. [Header constants][headers] · [Client bearer header][client-header] · [Bearer filter][filter] · [Client settings filter][settings]

## 2. What each Java annotation does

| Annotation | Role |
| --- | --- |
| `@Path("/access")` | Registers the access path at the class level. |
| `@GET` and `@Path("/relogin")` | Route a GET request to `AccessRestEndpoints.relogin()`. |
| `@Produces(MediaType.APPLICATION_JSON)` | Declares JSON as the response format. The method has no `@Consumes` annotation because the request carries its input in a header. |
| `@Context Request` and `@Context UriInfo` | Let JAX-RS supply request and URI metadata. The endpoint body uses the token from `HinemosSessionContext`. |
| `@Operation(operationId = ... + "Relogin")` | Gives the endpoint its OpenAPI name `accessRelogin`. |
| `@APIResponses`, `@APIResponse`, `@Content`, and `@Schema` | Document `200` with a `LoginResponse` body and `401`, `403`, and `500` with an `ExceptionBody`. |
| `@RestLogFunc(name = LogFuncName.Access)` | Sets the access log category on the class. |
| `@RestLog(action = LogAction.Login, target = LogTarget.Null, type = LogType.LOGIN)` | Supplies Hinemos audit metadata. Renewal uses the Login action category. |
| `@IgnoreCommandline` | Marks this method for exclusion from Hinemos command-line generation. |

[Class annotations][route] · [Method annotations][endpoint] · [Command-line annotation definition][commandline]

## 3. When the client calls it and what Manager does

```mermaid
sequenceDiagram
    participant W as Hinemos Web Client Java
    participant F as Manager bearer filter
    participant E as AccessRestEndpoints
    participant A as RestHttpBearerAuthenticator

    Note over W: ClientSession checks whether the token needs renewal
    W->>F: GET /access/relogin with current bearer token
    F->>A: Validate the current token
    alt Token accepted
        F->>E: Continue with token in request context
        E->>A: relogin with current token ID
        A-->>E: New token ID for the same user
        E-->>W: 200 with LoginResponse
        Note over W: Store the new token for this Manager URL
    else Token missing or rejected
        F-->>W: 401 with ExceptionBody
    end
```

1. **Client decides when to renew.** `ClientSession.doCheck()` calls `RestConnectUnit.updateTokenIfNeeded(checkTerm)` after checking the connection. If a stored token has an expiry, the method compares that expiry with `current time + check interval in minutes + 30 seconds`. Renewal runs if that calculated time is later than the stored expiry. [Session check][session] · [Renewal condition][decision]
2. **Client sends the current token.** `AccessRestClientWrapper.relogin()` uses `RestUrlSequentialExecuter` to call `DefaultApi.accessRelogin()` with the bearer header. [Wrapper][wrapper] · [REST execution][executor] · [Header setup][client-header]
3. **Manager authenticates the request before invoking the handler.** `AccessRestFilterRegistration` attaches `BearerAuthenticationFilter`. The filter delegates to bearer authentication, which validates the current token and puts its ID in `HinemosSessionContext`. [Registration][registration] · [Filter][filter] · [Token validation][check]
4. **Manager issues a new token for the same user.** `AccessRestEndpoints.relogin()` reads the token from the context and calls `RestHttpBearerAuthenticator.relogin(oldToken)`. That method stores a new token ID with the same user ID and calculates its new expiry from Manager system time and the configured lifetime. The old entry keeps its original expiry and is left for expired-token cleanup. [Handler][endpoint] · [Token renewal][renew] · [Expired-token cleanup][cleanup]
5. **The client switches to the new token.** The wrapper stores the returned token for the Manager URL. `setHinemosToken()` computes a local expiry from the client clock and `validTermMinites`. The wrapper returns the full DTO and uses the `token` object for this update. [Wrapper][wrapper] · [Local token storage][client-token]

## 4. Success response DTO down to field types

HTTP `200 OK` returns `LoginResponse`. Although the class is named `LoginResponse`, the renewal endpoint uses it too.

| JSON field | Java type | JSON type | Meaning |
| --- | --- | --- | --- |
| `token` | `HinemosToken` | Object | Renewed token details. |
| `token.tokenId` | `String` | String | New bearer token ID. |
| `token.expirationDate` | `String` | String | New expiry formatted using Manager's time zone and the REST date pattern. A valid client date-format header takes precedence over the configured pattern. |
| `token.validTermMinites` | `Long` | Integer number | New token lifetime in minutes. The API spelling is exactly `validTermMinites`. |
| `managerInfo` | `ManagerInfoResponse` | Object | Manager settings included in the same reply. |
| `managerInfo.timeZoneOffset` | `int` | Integer number | Raw UTC offset in milliseconds. |
| `managerInfo.timeOffsetMillis` | `long` | Integer number | Hinemos scheduler-time adjustment relative to system time, in milliseconds. |
| `managerInfo.options` | `Set<String>` | Array of strings | Enabled Manager option identifiers, with unspecified ordering. |

[Response DTO][response] · [Token DTO][token] · [Manager info DTO][manager-info] · [Time definitions][clock] · [Expiry formatting][format]

Example response using a placeholder and the default date pattern. The configured lifetime defaults to 1440 minutes in this source. [Defaults][properties]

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

## 5. Exceptions and error DTO

Authentication errors can end the request in the filter before `AccessRestEndpoints.relogin()` runs. Exceptions from the endpoint itself go through the JAX-RS exception mapper. [Bearer filter][filter] · [Exception mapper][mapper]

| HTTP status | Java exception or condition | How it happens |
| --- | --- | --- |
| `401 Unauthorized` | `InvalidUserPass` | The bearer credential is missing, unusable, unknown, or expired. Despite the exception name, this stage is checking a token. [Missing header][missing] · [Token checks][check] · [Filter response][authorization] |
| `403 Forbidden` | `InvalidRole` | The bearer authentication layer maps a failed authorization check to this status. The endpoint declares the response, and the method has no administrator-only or endpoint-specific privilege annotation. [Authorization checks][check] · [Filter response][authorization] · [Endpoint][endpoint] |
| `500 Internal Server Error` | `HinemosUnknown` or another unmapped server exception | The authentication filter uses `500` for `HinemosUnknown`. In the endpoint, an `InvalidSetting` from formatting the new expiry is wrapped in `HinemosUnknown`, so that also becomes `500`. [Filter response][authorization] · [Endpoint catch block][endpoint] · [Exception mapper][mapper] |
| `400 Bad Request` | Incompatible supplied client version | The shared version filter can return `400` with `InvalidSetting` before the endpoint runs. The endpoint's own OpenAPI response annotations do not list `400`. [Version filter][version] · [Endpoint][endpoint] |

The `ExceptionBody` DTO contains these fields. [Error DTO source][errors]

| JSON field | Java type | JSON type | Meaning |
| --- | --- | --- | --- |
| `status` | `int` | Integer number | HTTP status copied into the body. |
| `message` | `String` | String | Exception message processed for localization where applicable. |
| `exception` | `String` | String | Fully qualified Java exception class name. |
| `stack` | `List<String>` | Array of strings | Java stack frames serialized as strings. |

Example `401` response with illustrative message text and a shortened stack.

```json
{
  "status": 401,
  "message": "The access token is invalid.",
  "exception": "com.clustercontrol.fault.InvalidUserPass",
  "stack": []
}
```

On the client, `RestUrlSequentialExecuter` converts the generated client's `ApiException` using `ExceptionUtil`. The renewal wrapper propagates recognized exceptions, and `updateTokenIfNeeded()` catches and logs them. A failed renewal therefore does not replace the locally stored token. [REST execution][executor] · [Client exception conversion][client-errors] · [Wrapper][wrapper] · [Renewal error handling][decision]

[route]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/AccessRestEndpoints.java#L144-L149
[endpoint]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/AccessRestEndpoints.java#L210-L240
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
[renew]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/util/RestHttpBearerAuthenticator.java#L110-L128
[cleanup]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/util/RestHttpBearerAuthenticator.java#L266-L284
[format]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/util/RestCommonConverter.java#L67-L95
[properties]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_commons/com/clustercontrol/commons/util/HinemosPropertyCommon.java#L702-L710
[response]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/dto/LoginResponse.java#L9-L36
[token]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/dto/HinemosToken.java#L9-L41
[manager-info]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/dto/ManagerInfoResponse.java#L11-L47
[clock]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosCommon/src/com/clustercontrol/util/HinemosTime.java#L103-L136
[errors]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/exception/ExceptionBody.java#L16-L69
[mapper]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/exception/HinemosRestExceptionMapper.java#L55-L111
[session]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/util/ClientSession.java#L145-L163
[decision]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java#L546-L573
[wrapper]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/util/AccessRestClientWrapper.java#L175-L195
[executor]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestUrlSequentialExecuter.java#L31-L54
[client-header]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java#L382-L387
[client-token]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java#L526-L534
[client-errors]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/ExceptionUtil.java#L26-L93
[commandline]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/annotation/cmdtool/IgnoreCommandline.java#L16-L23
