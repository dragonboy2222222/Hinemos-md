# Hinemos `POST /access/login` in detail

This guide covers the initial login API in Hinemos `7.2.0_2`, commit `7ad7c7a5`. The Java endpoint is `AccessRestEndpoints.login()`. It reads a JSON user ID and password, authenticates the account, and returns a bearer token and Manager settings. [Endpoint source][endpoint]

## 1. HTTP request and route

| Part | Value |
| --- | --- |
| HTTP method | `POST` |
| Resource path in the Java annotations | `/access/login` |
| Full path published by the standard Manager listener | `/HinemosWeb/api/AccessRestEndpoints/access/login` |
| Request media type | `application/json` |
| Response media type | `application/json` |
| Path and query parameters | None in this method |
| OpenAPI operation ID | `accessLogin` |
| Authentication input | `userId` and `password` in the JSON body |

The full path combines the service mount `/HinemosWeb/api`, the published resource group `/AccessRestEndpoints`, the class path `/access`, and the method path `/login`. The Manager address is deployment-specific. The access resource registers the bearer-authentication filter for protected operations and skips it for initial login. The Hinemos Java client also constructs this request without an existing bearer token. [Service mount][publish-base] · [Access service registration][publish] · [Paths][endpoint] · [Authentication filter registration][registration] · [Client setup][bootstrap-client]

Example HTTP request with placeholder values.

```http
POST /HinemosWeb/api/AccessRestEndpoints/access/login HTTP/1.1
Host: manager.example.test:8080
Content-Type: application/json
Accept: application/json

{
  "userId": "example-user",
  "password": "<password>"
}
```

`Content-Type` describes the body you send. `Accept` tells Manager you want JSON back. Hinemos also recognizes `Accept-Language` for the response language, `X-HinemosClientDatetimeFormat` for date strings, and `X-HinemosClientVersion`. A supplied client version that differs from the Manager version expected by the filter can produce `400` before the method runs. [Header names][headers] · [Header processing][client-settings] · [Version check][version-filter]

## 2. What each Java annotation does

| Annotation | Role |
| --- | --- |
| `@Path("/access")` | JAX-RS route prefix at the class level. |
| `@POST` and `@Path("/login")` | Select the Java method for an HTTP POST to the resource path. |
| `@Consumes(MediaType.APPLICATION_JSON)` | Declares JSON as the accepted request body media type. |
| `@Produces(MediaType.APPLICATION_JSON)` | Declares JSON as the output media type. |
| `@Context Request` and `@Context UriInfo` | JAX-RS supplies request context and URI metadata. The body of this login method does not use either parameter. |
| `@Operation(operationId = ... + "Login")` | Gives OpenAPI the operation ID `accessLogin`. This is also the generated Java client method name. |
| `@RequestBody`, `@Content`, and `@Schema(implementation = LoginRequest.class)` | Describe the request in OpenAPI. The actual Java parameter is `String requestBody`, so the method explicitly parses it. |
| `@APIResponses` and `@APIResponse` | Document `200` with `LoginResponse` and `400`, `401`, `403`, `500` with `ExceptionBody`. The method and exception handling determine the actual response. |
| `@RestLogFunc(name = LogFuncName.Access)` | Hinemos class-level log category for access operations. |
| `@RestLog(action = LogAction.Login, target = LogTarget.Null, type = LogType.LOGIN)` | Hinemos audit metadata for this method's login operation. |
| `@IgnoreCommandline` | Marks the method for exclusion from Hinemos command-line generation. |

[Endpoint annotations][endpoint] · [Command-line annotation definition][commandline]

## 3. Request DTO down to field types

**DTO** means data transfer object. This request uses `com.clustercontrol.rest.endpoint.access.dto.LoginRequest`, which implements `RequestDto`.

| JSON property | Java declaration | JSON type | Meaning and validation |
| --- | --- | --- | --- |
| `userId` | `private String userId` | String | The Hinemos login account ID. Send a valid ID for authentication. `@RestItemName(USER_ID)` attaches a field label. |
| `password` | `private String password` | String | The password for that account. `@RestItemName(PASSWORD)` attaches a field label. |

The DTO has a no-argument constructor plus getters and setters for both fields. It declares neither a required-field validator nor length constraints on the individual strings. Its `correlationCheck()` method is empty, so it adds no checks involving both fields. Both credentials are needed for successful authentication. A missing property can deserialize as `null` and be passed to authentication, so a missing field does not have a dedicated DTO-level `400` rule here. [Request DTO][request] · [String validation rules][string-validation] · [Authentication logic][authentication]

Manager reads the body using Jackson through `RestObjectMapperWrapper.convertJsonToObject()`. It ignores unknown JSON properties. JSON parse or mapping exceptions become `InvalidSetting`. After parsing, `RestCommonValitater.checkRequestDto()` rejects a null DTO. [JSON conversion][parser] · [Null DTO validation][validator]

## 4. What happens inside the Manager

```mermaid
sequenceDiagram
    participant W as Hinemos Web Client
    participant E as AccessRestEndpoints
    participant A as AccessControllerBean
    participant M as Response mapping

    W->>E: POST JSON userId and password
    E->>E: Parse LoginRequest and apply DTO validation
    E->>A: Authenticate via RestHttpBearerAuthenticator
    A->>A: Look up account and check credentials
    alt Accepted credentials
        A-->>E: Authentication succeeds
        E->>E: Issue token, format expiry, add Manager information
        E-->>W: 200 with LoginResponse
    else Rejected credentials
        A-->>E: Throw InvalidUserPass
        E->>M: Propagate exception
        M-->>W: 401 with ExceptionBody
    end
```

1. `AccessRestEndpoints.login()` parses the body, calls `checkRequestDto()`, and calls `loginReq.correlationCheck()`. [Endpoint][endpoint]
2. `RestHttpBearerAuthenticator.login(userId, password)` puts the credentials into `AuthenticationParams` and delegates to `AccessControllerBean.authenticate()`. That method opens a transaction, runs `Authentication.execute()`, commits on success, rolls back on failure, and closes the transaction. [Authenticator][issue-token] · [Authentication transaction][transaction]
3. `Authentication.execute()` looks up the account and selects its configured authenticator. An unknown user and a rejected password both become `InvalidUserPass`. An unexpected authentication error may become `HinemosUnknown`. [Authentication logic][authentication]
4. After successful authentication, the bearer authenticator creates the token ID and stores it with the user ID and expiry. The expiry comes from Manager system time plus the configured lifetime in minutes. The property is `rest.token.valid.term.minutes` and defaults to `1440` minutes in this source. [Token issuance][issue-token] · [Lifetime configuration][token-config] · [Defaults][settings]
5. The endpoint formats the expiry string, builds the nested response DTOs, calls the language converter, and returns `Response.status(Status.OK).entity(loginRes).build()`. [Endpoint][endpoint] · [Date formatting][format]

## 5. Success response DTO down to field types

**HTTP `200 OK`** carries a `LoginResponse` object with two nested objects. Dotted paths in the table show where each field sits in the JSON.

| JSON field | Java type | JSON type | Meaning |
| --- | --- | --- | --- |
| `token` | `HinemosToken` | Object | Token ID and lifetime information. |
| `token.tokenId` | `String` | String | The bearer credential issued by Manager. |
| `token.expirationDate` | `String` | String | Expiry formatted in Manager's time zone. The configured REST date pattern or a valid client-supplied pattern determines the text. |
| `token.validTermMinites` | `Long` | Integer number | Token lifetime in minutes. The wire name uses `Minites`, matching the Java bean field and getter. |
| `managerInfo` | `ManagerInfoResponse` | Object | Manager settings sent with the token. |
| `managerInfo.timeZoneOffset` | `int` | Integer number | Manager time zone's raw UTC offset in milliseconds, without a daylight-saving adjustment. |
| `managerInfo.timeOffsetMillis` | `long` | Integer number | Hinemos scheduler-time adjustment relative to system time, in milliseconds. |
| `managerInfo.options` | `Set<String>` | Array of strings | Enabled Manager option identifiers. Treat the order as unspecified. |

[Top-level response][response] · [Token DTO][token] · [Manager info DTO][manager-info] · [Time field definitions][clock] · [Date formatter][format]

Example JSON with a placeholder token and the default expiration date format. The actual values depend on Manager configuration.

```json
{
  "token": {
    "tokenId": "<bearer-token>",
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

## 6. Exception handling and error response DTO

The endpoint declares four Java exceptions in its `throws` clause. It lets them propagate to the JAX-RS `HinemosRestExceptionMapper`, which selects a status and builds a JSON `ExceptionBody`. The version-check filter can produce its own `400` before the endpoint executes. [Endpoint signature][endpoint] · [Exception mapper][mapper] · [Version filter][version-filter]

| HTTP status | Java condition | Where it comes from |
| --- | --- | --- |
| `400 Bad Request` | `InvalidSetting` | The JSON parser wraps syntax and mapping errors in `InvalidSetting`. A null DTO is rejected during DTO validation. The Manager's date formatter can also throw it for invalid configuration. The mapper maps `InvalidSetting` through its parent `HinemosInvalid`. [Parser][parser] · [Validator][validator] · [Formatter][format] · [Exception type][invalid-setting] · [Mapper][mapper] |
| `400 Bad Request` | Client version mismatch | The version filter aborts with an `ExceptionBody` containing `InvalidSetting` when a supplied version fails its check. [Version filter][version-filter] |
| `401 Unauthorized` | `InvalidUserPass` | An unknown account or rejected credentials. The shared authentication layer returns the same type for both. [Authentication logic][authentication] · [Mapper][mapper] |
| `403 Forbidden` | `InvalidRole` | The documented mapping for a role or privilege failure. The shared authentication code can throw it when required privileges are supplied. This login call supplies user ID and password and leaves the required-privilege list empty, so that explicit privilege check has nothing to evaluate on the normal path. [Login authenticator][issue-token] · [Privilege list default][privileges] · [Role check][authentication] · [Mapper][mapper] |
| `500 Internal Server Error` | `HinemosUnknown` or an otherwise unmapped server failure | Examples include unexpected authentication errors, certain external authentication errors, and other I/O failures during JSON decoding. The mapper falls back to `500` when it has no status mapping. [Authentication logic][authentication] · [Parser][parser] · [Mapper][mapper] |

`ExceptionBody` contains the following fields. The stack array is included by the Manager's DTO constructor.

| JSON field | Java type | JSON type | Meaning |
| --- | --- | --- | --- |
| `status` | `int` | Integer number | HTTP status copied into the body. |
| `message` | `String` | String | Exception message processed using Hinemos message localization when applicable. |
| `exception` | `String` | String | Fully qualified Java exception class name. |
| `stack` | `List<String>` | Array of strings | The exception's Java stack frames rendered as text. |

[Error DTO][error-dto]

Example credential error. The stack array is shortened here for readability.

```json
{
  "status": 401,
  "message": "user(example-user)/password is invalid combination",
  "exception": "com.clustercontrol.fault.InvalidUserPass",
  "stack": []
}
```

## 7. How the Java client receives the result

- **Before the request.** `LoginDialog.okPressed()` validates the form and closes the dialog. `RestLoginManager.login()` resumes, reads the account list, and starts the connection. `RestConnectUnit.connect()` builds the request DTO. `AccessRestClientWrapper.loginByUrl()` invokes the generated `DefaultApi.accessLogin(req)` method. [Dialog][dialog] · [Login flow][client-flow] · [Account handoff][client-account] · [Request creation][client-connect] · [REST wrapper][wrapper]
- **On success.** The wrapper stores the token. `RestConnectUnit.setHinemosToken()` calculates its local renewal deadline from the client's current time and `validTermMinites`. `RestConnectUnit.connect()` reads Manager information and checks time zone compatibility before marking the connection active. That local check can raise `InvalidTimezone` even after Manager has returned `200`. [REST wrapper][wrapper] · [Token storage][client-token] · [Client time zone check][client-connect]
- **On error.** The generated client raises `ApiException`. `ExceptionUtil.conversionApiException()` reads a Manager `ExceptionBody` and uses its `exception` field to reconstruct a known Hinemos exception. A missing response body is treated as `RestConnectFailed`. If another URL is configured, the login wrapper can try it after a connection failure. Unrecognized or unreadable error bodies fall back to `HinemosUnknown`. `RestLoginManager` then puts errors such as `InvalidUserPass` and `InvalidTimezone` into the login result shown to the user. [Client exception conversion][client-errors] · [Wrapper and URL retry][wrapper] · [UI error handling][ui-errors]

[endpoint]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/AccessRestEndpoints.java#L144-L199
[registration]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/AccessRestFilterRegistration.java#L25-L41
[publish-base]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_bootstrap/com/clustercontrol/plugin/impl/RestServicePlugin.java#L53
[publish]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_bootstrap/com/clustercontrol/plugin/impl/RestServiceClientPlugin.java#L195-L200
[headers]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosCommon/src/com/clustercontrol/bean/RestHeaderConstant.java#L15-L21
[client-settings]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/filter/ClientSettingAcquisitionFilter.java#L35-L64
[version-filter]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/filter/ClientVersionCheckFilter.java#L47-L68
[request]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/dto/LoginRequest.java#L14-L45
[parser]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/util/RestObjectMapperWrapper.java#L28-L42
[validator]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/util/RestCommonValitater.java#L47-L51
[string-validation]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/util/RestCommonValitater.java#L211-L240
[response]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/dto/LoginResponse.java#L9-L36
[token]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/dto/HinemosToken.java#L9-L41
[manager-info]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/dto/ManagerInfoResponse.java#L11-L47
[clock]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosCommon/src/com/clustercontrol/util/HinemosTime.java#L103-L136
[format]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/util/RestCommonConverter.java#L67-L95
[settings]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_commons/com/clustercontrol/commons/util/HinemosPropertyCommon.java#L702-L710
[token-config]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_bootstrap/com/clustercontrol/plugin/impl/RestServiceClientPlugin.java#L84-L89
[issue-token]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/util/RestHttpBearerAuthenticator.java#L77-L101
[transaction]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_accesscontrol/com/clustercontrol/accesscontrol/session/AccessControllerBean.java#L239-L260
[authentication]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_accesscontrol/com/clustercontrol/accesscontrol/auth/Authentication.java#L168-L226
[privileges]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_accesscontrol/com/clustercontrol/accesscontrol/auth/AuthenticationParams.java#L48-L55
[mapper]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/exception/HinemosRestExceptionMapper.java#L55-L111
[invalid-setting]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosCommon/src/com/clustercontrol/fault/InvalidSetting.java#L11
[error-dto]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/exception/ExceptionBody.java#L16-L69
[client-errors]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/ExceptionUtil.java#L26-L93
[ui-errors]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestLoginManager.java#L352-L387
[dialog]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginDialog.java#L859-L871
[client-flow]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestLoginManager.java#L439-L466
[client-account]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestLoginManager.java#L269-L276
[client-connect]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java#L436-L469
[wrapper]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/util/AccessRestClientWrapper.java#L87-L120
[client-token]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java#L526-L534
[bootstrap-client]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java#L289-L295
[commandline]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/annotation/cmdtool/IgnoreCommandline.java#L16-L23
