# Hinemos login, session checks, and logout

This guide follows **six Hinemos Manager REST endpoints** in the `7.2.0_2` source. The walkthrough assumes a successful sign-in to one Manager. The six endpoints cover the whole session. A fresh sign-in typically calls four of them when the Web Client has no facility tree cached. Token renewal and logout have their own triggers.

## Who makes the API calls?

```text
Browser                 Hinemos Web Client server         Hinemos Manager
RAP JavaScript   ⇄      Hinemos Java UI + REST client  ⇄  Manager REST API
                 UI events and widget updates         HTTP requests and JSON
```

RAP delivers your **Log In** click to the Java login dialog on the Web Client server. The dialog checks the form and returns the account details to `RestLoginManager`. The Web Client’s Java REST client makes the requests in this guide. [Login dialog][dialog] · [Login workflow][login-flow]

A **DTO** (data transfer object) is a Java object holding fields sent or received by an API. The REST client serializes the `LoginRequest` DTO as JSON and reads the JSON reply into a `LoginResponse` DTO. An **access token** is a credential issued by Manager after login. The Web Client stores it and sends it in the `Authorization: Bearer …` header for subsequent authenticated requests. [Login wrapper][login-wrapper] · [Authorization header][bearer]

## Full flow

```mermaid
sequenceDiagram
    actor B as Browser user
    participant W as Hinemos Web Client
    participant M as Hinemos Manager

    B->>W: Click Log In through RAP
    W->>M: POST /access/login
    M-->>W: Token and Manager information
    Note over W,M: Immediate session check, then periodic checks when enabled
    W->>M: GET /access/manager/connect
    M-->>W: Connection OK
    opt Token nearing expiry
        W->>M: GET /access/relogin
        M-->>W: Renewed token and Manager information
    end
    W->>M: GET /repository/lastUpdateTime
    M-->>W: Repository update timestamp
    opt Cached tree missing or outdated
        W->>M: GET /repository/facility_tree
        M-->>W: Hierarchy of scopes and nodes
    end
    B->>W: Sign out
    W->>M: GET /access/logout
    M-->>W: Logout result
    Note over W: Clear local token and connection state
```

## Which Java method calls each API?

Read each chain from left to right. The **workflow method** decides when to make the request. The **REST wrapper** prepares the call and invokes a generated `DefaultApi` method. On the other server, the **Manager endpoint method** receives the HTTP request.

| Manager REST API | Java method that starts the call | REST wrapper and generated client call | Manager method that receives it |
| --- | --- | --- | --- |
| `POST /access/login` | `RestConnectUnit.connect()` creates the `LoginRequest`. | `AccessRestClientWrapper.login()` → `loginByUrl()` → `DefaultApi.accessLogin()`. | `AccessRestEndpoints.login()`. [Workflow][connect] · [Client][login-wrapper] · [Manager][login-api] |
| `GET /access/manager/connect` | `ClientSession.doCheck()` checks the active Manager connection. | `AccessRestClientWrapper.connectCheck()` → `connectCheckByUrl()` → `DefaultApi.accessConnectCheck()`. | `AccessRestEndpoints.connectCheck()`. [Workflow][check] · [Client][check-wrapper] · [Manager][connect-api] |
| `GET /repository/lastUpdateTime` | `ClientSession.doCheck()` asks for the latest repository timestamp. | `RepositoryRestClientWrapper.getLastUpdate()` calls `DefaultApi.repositoryGetLastUpdate()` inside its `executeMethod()` callback. | `RepositoryRestEndpoints.getLastUpdate()`. [Workflow][check] · [Client][last-wrapper] · [Manager][last-api] |
| `GET /repository/facility_tree` | `ClientSession.doCheck()` → `FacilityTreeCache.refresh()` → `refreshCache()` when the tree needs updating. | `RepositoryRestClientWrapper.getFacilityTree(null)` calls `DefaultApi.repositoryGetFacilityTree(ownerRoleId, null)` inside `executeMethod()`. | `RepositoryRestEndpoints.getFacilityTree()`. [Refresh decision][compare] · [Refresh entry][tree-refresh-entry] · [Cache][tree-cache] · [Client][tree-wrapper] · [Manager][tree-api] |
| `GET /access/relogin` | `ClientSession.doCheck()` → `RestConnectUnit.updateTokenIfNeeded()` when expiry is approaching. | `AccessRestClientWrapper.relogin()` calls `DefaultApi.accessRelogin()` inside `executeMethod()`. | `AccessRestEndpoints.relogin()`. [Workflow][check] · [Renewal condition][renew-decision] · [Client][renew-wrapper] · [Manager][renew-api] |
| `GET /access/logout` | `RestLoginManager.disconnect()` → `RestConnectManager.logout()` → `RestConnectUnit.disconnect()`. | `AccessRestClientWrapper.logout()` calls `DefaultApi.accessLogout()` inside `executeMethod()`. | `AccessRestEndpoints.logout()`. [Workflow][logout-flow] · [Connection manager][logout-manager] · [Connection cleanup][disconnect] · [Client][logout-wrapper] · [Manager][logout-api] |

### Where those chains begin in the UI

- **Opening the login dialog.** At startup, `ClusterControlWorkbenchWindowAdvisor.postWindowCreate()` calls `RestLoginManager.login()`. The workbench login command also reaches it through `LoginAction.execute()`. [Startup][startup-login] · [Login action][login-action]
- **Submitting the login dialog.** `LoginDialog.okPressed()` validates the fields and lets the dialog close on success. `RestLoginManager.login()` resumes after `dialog.open()` returns, gets the account list, then calls its own `addConnect()` and `connect()`. That last method calls `RestConnectUnit.connect()`, which reaches the REST wrapper. [Dialog OK][dialog] · [Dialog result][login-flow] · [Account connection][add-connect] · [Connection delegation][manager-connect]
- **Running the session check.** `RestLoginManager.login()` calls `ClientSession.doCheck()` after connecting. The RAP `SessionTimer` also calls `doCheck()` on later ticks when periodic checks are enabled. [Initial check][login-flow] · [RAP timer][rap-timer]
- **Clicking Logout.** In `LoginDialog`, the Logout button’s `SelectionAdapter.widgetSelected()` calls `RestLoginManager.disconnect()` for a connected Hinemos Manager. This is a Java button listener, like the dialog callbacks in the monitoring screen. [Logout button listener][logout-button]

## 1. POST /access/login

**Purpose.** Sign in with the user ID and password and get a token.

- **When it runs.** After the login dialog returns the entered account information, `RestConnectUnit.connect()` builds a `LoginRequest` and calls the access REST wrapper. [Login workflow][login-flow] · [Request creation][connect]
- **What it sends.** The `LoginRequest` DTO supplies `userId` and `password` in the JSON request body. [Request creation][connect] · [Manager login endpoint][login-api]
- **What Manager returns.** `LoginResponse` includes a token with expiry information and Manager information such as time offsets and enabled options. The Web Client stores the token, reads the Manager information, checks time zone compatibility, and marks the connection active if setup succeeds. [Login reply][login-api] · [Token storage][login-wrapper] · [Connection setup][connect]

This is the call that authenticates your entered credentials. When the only Manager rejects the login and there is no active connection, the session check has no authenticated connection to check. [Login workflow][login-flow] · [Session check][check]

## 2. GET /access/manager/connect

**Purpose.** Confirm that the client can make an authenticated request to the Manager.

- **When it runs.** `RestLoginManager` invokes `ClientSession.doCheck()` immediately after connecting. The same check also runs periodically when configured. [Login workflow][login-flow] · [Session check][check]
- **What it sends and returns.** The request uses the bearer token. Manager returns a `ConnectCheckResponse` with a success result and the message `connect ok.` on success. [Authorization header][bearer] · [Connection endpoint][connect-api]
- **What the client does next.** The check considers token renewal and then asks when the repository last changed. If the check throws an exception, the client takes its forced-logout path. [Session check][check]

## 3. GET /repository/lastUpdateTime

**Purpose.** Find out how recently the repository changed so the client can decide whether its tree needs reloading.

- **What Manager returns.** A numeric timestamp in milliseconds, obtained from the repository’s last update time. [Timestamp endpoint][last-api]
- **What the client compares.** `ClientSession` compares the Manager timestamp with the timestamp associated with its cached tree for that Manager. A missing or different timestamp triggers a refresh. An equal timestamp allows the client to reuse the tree. A **cache** is a copy kept by the client for reuse. [Refresh decision][compare]

For example, if the cached tree is from **10:00** and Manager reports **10:00**, reuse it. If Manager reports **10:05**, fetch the tree again.

## 4. GET /repository/facility_tree

**Purpose.** Download the actual tree for the UI. A **node** represents a monitored machine or device. A **scope** groups nodes or other scopes.

- **When it runs.** `FacilityTreeCache.refreshCache()` requests the tree after the session check detects that its copy is missing or out of date. The refresh uses the update timestamp obtained in step 3. [Refresh decision][compare] · [Cache refresh][tree-cache]
- **What Manager returns.** A `GetFacilityTreeResponse` with facility data and child entries that represent the hierarchy. The endpoint allows query parameters such as `ownerRoleId` and `size`. The login-time refresh calls the wrapper with an unspecified owner role. [Tree endpoint][tree-api] · [Cache refresh][tree-cache]
- **What the client does next.** The cache replaces that Manager’s branch and records the new timestamp. The refresh path then updates the tree components. [Cache refresh][tree-cache]

These two repository requests support the UI after sign-in. The timestamp tells the client **whether to fetch**, and the tree endpoint supplies **what to display**.

## 5. GET /access/relogin

**Purpose.** Renew the access token for an already authenticated connection.

- **When it runs.** During the session check, the client asks whether the current token could expire before the next check. The calculation includes a 30-second buffer. If renewal is needed, it runs after the connection check and before the repository timestamp request. [Session check][check] · [Renewal decision][renew-decision]
- **What it sends.** The client presents its current bearer token. [Authorization header][bearer] · [Renewal endpoint][renew-api]
- **What Manager returns.** The same response type as initial login, `LoginResponse`, with token and Manager information. The wrapper stores the returned token for subsequent authenticated requests. [Renewal endpoint][renew-api] · [Token storage][renew-wrapper]

A fresh token usually leaves plenty of time before expiry, so a normal first sign-in typically skips this request.

## 6. GET /access/logout

**Purpose.** End the authenticated Manager connection.

- **When it runs.** The client disconnects from the Manager through `RestLoginManager.disconnect()` and `RestConnectUnit.disconnect()`. [Logout workflow][logout-flow] · [Disconnect logic][disconnect]
- **What it sends and returns.** The client uses the current bearer token. Manager passes that token to its logout handler and returns a `LogoutResponse` with the result. [Authorization header][bearer] · [Logout endpoint][logout-api]
- **What the client does next.** The Web Client removes its stored token information and marks the connection disconnected. Local cleanup also runs if the logout request fails. [Disconnect logic][disconnect]

## How to count the requests

| Scenario | Typical Manager requests in this flow |
| --- | --- |
| Fresh login and no cached tree | `login` → `manager/connect` → `lastUpdateTime` → `facility_tree` |
| Periodic check and a current tree | `manager/connect` → `lastUpdateTime` |
| Periodic check and token renewal needed | `manager/connect` → `relogin` → `lastUpdateTime`, then `facility_tree` if the tree needs updating |
| User signs out | `logout` |

The count describes the core session flow traced in source. Multiple Manager connections, retries, or other views loading their own data can change the total number of requests you see.

[dialog]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginDialog.java#L859-L875
[login-flow]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestLoginManager.java#L439-L475
[connect]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java#L436-L469
[login-wrapper]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/util/AccessRestClientWrapper.java#L87-L120
[login-api]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/AccessRestEndpoints.java#L163-L199
[bearer]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java#L382-L387
[check]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/util/ClientSession.java#L136-L175
[connect-api]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/AccessRestEndpoints.java#L284-L305
[last-api]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/repository/RepositoryRestEndpoints.java#L1292-L1310
[compare]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/util/ClientSession.java#L178-L198
[tree-api]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/repository/RepositoryRestEndpoints.java#L186-L219
[tree-cache]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/FacilityTreeCache.java#L172-L229
[renew-decision]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java#L546-L558
[renew-api]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/AccessRestEndpoints.java#L210-L240
[renew-wrapper]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/util/AccessRestClientWrapper.java#L175-L185
[logout-flow]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestLoginManager.java#L177-L195
[disconnect]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java#L475-L495
[logout-api]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/access/AccessRestEndpoints.java#L251-L273
[startup-login]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/ClusterControlWorkbenchWindowAdvisor.java#L146-L152
[login-action]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/etc/action/LoginAction.java#L34-L43
[add-connect]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestLoginManager.java#L259-L277
[manager-connect]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestLoginManager.java#L137-L142
[check-wrapper]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/util/AccessRestClientWrapper.java#L123-L152
[last-wrapper]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_repository/com/clustercontrol/repository/util/RepositoryRestClientWrapper.java#L642-L651
[tree-refresh-entry]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/FacilityTreeCache.java#L121-L133
[tree-wrapper]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_repository/com/clustercontrol/repository/util/RepositoryRestClientWrapper.java#L94-L107
[logout-button]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginDialog.java#L379-L404
[logout-manager]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectManager.java#L371-L377
[logout-wrapper]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/util/AccessRestClientWrapper.java#L156-L169
[rap-timer]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/client_switch/RAP/src_client/com/clustercontrol/accesscontrol/util/SessionTimer.java#L58-L70
