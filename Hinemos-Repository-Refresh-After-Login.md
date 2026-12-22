# How the Hinemos login flow refreshes the repository tree

Hinemos `7.2.0_2`, commit `7ad7c7a5`. This guide follows the Java classes behind **`GET /repository/lastUpdateTime`** and **`GET /repository/facility_tree`** from login to the visible tree.

**`ClientSession.doCheck()` calls for the timestamp. `FacilityTreeCache.refreshCache()` calls for the actual tree when needed.** Both use `RepositoryRestClientWrapper` to reach Hinemos Manager. The timestamp represents the repository's update time. The tree contains the hierarchy of nodes and scopes the user can see. [Session caller][session] · [Tree caller][cache-data] · [Wrapper][wrapper]

## The flow after sign-in

```mermaid
sequenceDiagram
    participant L as RestLoginManager
    participant S as ClientSession
    participant W as RepositoryRestClientWrapper
    participant M as Hinemos Manager
    participant C as Client FacilityTreeCache
    participant V as FacilityTreeComposite

    L->>S: doCheck after connecting
    Note over S: Check the active connection and consider token renewal
    S->>W: getLastUpdate
    W->>M: GET /repository/lastUpdateTime
    M-->>S: Repository timestamp via the wrapper
    S->>C: getCacheDate for this Manager
    alt Timestamp matches cached copy
        Note over S,C: Keep the cached tree
    else Cache missing or timestamp differs
        S->>C: refresh with Manager name and timestamp
        C->>W: getFacilityTree with no owner-role filter
        W->>M: GET /repository/facility_tree
        M-->>W: Facility tree JSON
        W-->>C: Client tree model
        C->>C: Update this Manager branch and its timestamp
        C->>V: update the registered tree component
    end
```

The diagram follows a successful check. The same check runs later when the session timer is enabled. [Login handoff][login] · [Periodic check setup][timer] · [Comparison][session]

## Client classes and their roles

### `RestLoginManager` starts the work after connecting

`login()` opens the dialog and obtains the selected accounts. Once `addConnect()` succeeds, it calls `ClientSession.doCheck()` immediately, then starts the periodic check task using the configured interval. So the repository calls are a consequence of starting the session check after the client has connected. [Login workflow][login]

### `ClientSession` decides whether the tree needs refreshing

`doCheck()` returns early when there is no active login. It iterates through active Manager connections, checks each connection, and considers renewing its token. It then calls `RepositoryRestClientWrapper.getWrapper(managerName).getLastUpdate()`. The wrapper returns a `Long`, which `doCheck()` converts into a Java `Date` called `lastUpdateManager`. [Session check][session] · [Timestamp wrapper][timestamp]

The session asks `FacilityTreeCache.getCacheDate(managerName)` for the timestamp associated with its current copy. The useful decision can be read as the following pseudocode. [Comparison in Java][session] · [Cache timestamp lookup][cache-data]

```text
managerDate = ask Manager for its repository update time
cachedDate = read the timestamp saved for this Manager

if cachedDate is missing or differs from managerDate:
    ask FacilityTreeCache to refresh this Manager's branch
```

For example, a new session has no cached tree, so it downloads one. A later check with matching timestamps reuses that tree. If someone creates a scope and Manager reports a different timestamp, the client fetches the tree again. The comparison checks equality, so a different timestamp is sufficient to trigger a refresh. [Session comparison][session] · [Scope creation callback registration][scope-edit]

### `RepositoryRestClientWrapper` sends the HTTP requests

`getWrapper(managerName)` binds the wrapper to the active connection for the named Manager. Both methods use `RestUrlSequentialExecuter` to obtain the configured API client and invoke the generated `DefaultApi` method. [Wrapper factory][wrapper] · [REST execution][executor]

| Wrapper method | Generated Java REST call | Result passed back to the caller |
| --- | --- | --- |
| `getLastUpdate()` | `DefaultApi.repositoryGetLastUpdate()` | A `Long` from the JSON number. [Timestamp method][timestamp] |
| `getFacilityTree(ownerRoleId)` | `DefaultApi.repositoryGetFacilityTree(ownerRoleId, null)` | The wrapper receives `GetFacilityTreeResponse` and converts the nested data and children into the client's `FacilityTreeItemResponse` model. The second argument is the optional size limit. [Tree method][wrapper] · [Tree conversion][convert] · [Server parameters][tree-endpoint] |

`FacilityTreeItemResponse` represents one item in the client tree. It has a `parent` link, a `data` object containing the facility information, and a list of `children`. That lets a scope contain more scopes or nodes. [Client tree model][node]

### Client `FacilityTreeCache` owns the copy and refreshes one Manager branch

This is `com.clustercontrol.util.FacilityTreeCache` in **HinemosClient**. The Web Client gets one instance per RAP UI session. It keeps an in-memory tree that groups branches by Manager, a map from Manager name to cache timestamp, and a set of tree components to notify when data is refreshed. [Cache fields and session lookup][cache]

- `refresh(managerName, date)` initializes the local tree if needed, calls `refreshCache()`, and then calls `refreshComposite()`. [Refresh entry][cache-refresh]
- `refreshCache()` calls `RepositoryRestClientWrapper.getFacilityTree(null)` for a nonzero timestamp. The `null` means this shared refresh supplies no explicit owner-role filter. After a successful fetch it uses the returned children to fill that Manager's branch and records the supplied timestamp in `cacheDateMap`. Other Manager branches stay in the combined tree. [Branch refresh][cache-data] · [Owner-role selection on Manager][tree-selector]
- `refreshComposite()` invokes `update()` on registered, live tree components. `getTreeItem()` supplies a deep copy of the cached data, optionally narrowed to one Manager. [Widget notification][cache-ui] · [Cache read][cache]

### `FacilityTreeComposite` displays the tree

When automatic refresh is enabled for this component, it registers itself with `FacilityTreeCache`. On the usual shared-cache path, `update()` reads the cached tree for the selected Manager and gives the result to its tree viewer. When changing the input it can restore expanded entries so the user can continue browsing. Components configured with an explicit owner role follow a separate retrieval branch in `update()`. [Widget registration][widget-register] · [Data choice][widget-data] · [Viewer update][widget-redraw]

## Manager classes and their roles

| Manager class | What it does in these two requests |
| --- | --- |
| `RepositoryRestEndpoints` | Receives both HTTP requests. `getLastUpdate()` returns a JSON number in epoch milliseconds. `getFacilityTree()` converts Manager's tree into `GetFacilityTreeResponse` with facility data and nested children. Both endpoints declare Repository read permission. [Timestamp endpoint][time-endpoint] · [Tree endpoint][tree-endpoint] |
| `RepositoryControllerBean` | `getLastUpdate()` reads `SettingUpdateInfo` and wraps its value in a `Date`. `getFacilityTree()` opens a transaction and delegates tree selection to `FacilitySelector`. [Timestamp logic][time-controller] · [Tree transaction][tree-controller] |
| `SettingUpdateInfo` and `RepositoryChangedNotificationCallback` | `SettingUpdateInfo` stores and returns the repository update timestamp. A repository change callback sets it after commit. Adding a scope registers that callback, and the user-role refresh callback can also update the timestamp. [Timestamp store][time-store] · [Repository change callback][time-writer] · [Scope creation][scope-edit] · [Role change callback][role-change] |
| `FacilitySelector` | Chooses which tree to return. On the login path the client supplies no owner role, so the selector uses the authenticated user ID from request context. [Tree selection][tree-selector] |
| Manager `FacilityTreeCache` | This is `com.clustercontrol.repository.util.FacilityTreeCache` in **HinemosManager**. It copies the Manager-side tree and filters it according to the user's roles. The similarly named client class holds a UI session's downloaded copy and knows when to redraw its widgets. [Manager cache][manager-cache] · [Client cache][cache] |

## How failures affect this flow

- If the timestamp call throws inside `ClientSession.doCheck()`, it goes through the session check's error handling and requests a forced logout for that Manager. The normal successful refresh path needs a usable timestamp. [Session catch block][session] · [Forced logout][force-logout]
- If the actual tree fetch throws, `FacilityTreeCache.refreshCache()` catches and logs that error. Since the fetch happens before replacing the cached branch and storing the new timestamp, a failed fetch at that point leaves the old copy available for display and a later check can try again. [Tree refresh and catch block][cache-data]

## Where to put a breakpoint

- **Find out why the timestamp API runs.** Break at `ClientSession.doCheck()` on the call to `getLastUpdate()`. [ClientSession][session]
- **Find out why the tree API runs.** Compare `lastUpdateManager` and `lastUpdateClient` in `doCheck()`, then break at `FacilityTreeCache.refreshCache()` on `getFacilityTree(null)`. [Refresh decision][session] · [Tree request][cache-data]
- **Find out why the tree on the screen changed.** Break at `FacilityTreeComposite.update()` and follow the data into `treeViewer.setInput(treeItem)`. [Widget update][widget-data] · [Tree viewer input][widget-redraw]

[login]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestLoginManager.java#L439-L475
[session]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/util/ClientSession.java#L136-L198
[timer]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/util/ClientSession.java#L65-L76
[timestamp]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_repository/com/clustercontrol/repository/util/RepositoryRestClientWrapper.java#L642-L657
[wrapper]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_repository/com/clustercontrol/repository/util/RepositoryRestClientWrapper.java#L84-L116
[convert]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_repository/com/clustercontrol/repository/util/RepositoryRestClientWrapper.java#L1130-L1161
[node]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_repository/com/clustercontrol/repository/util/FacilityTreeItemResponse.java#L15-L43
[executor]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestUrlSequentialExecuter.java#L31-L54
[cache]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/FacilityTreeCache.java#L40-L95
[cache-refresh]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/FacilityTreeCache.java#L117-L134
[cache-data]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/FacilityTreeCache.java#L172-L234
[cache-ui]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/FacilityTreeCache.java#L239-L269
[widget-register]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/composite/FacilityTreeComposite.java#L406-L418
[widget-data]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/composite/FacilityTreeComposite.java#L618-L648
[widget-redraw]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/composite/FacilityTreeComposite.java#L696-L725
[time-endpoint]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/repository/RepositoryRestEndpoints.java#L1292-L1310
[tree-endpoint]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_rest/com/clustercontrol/rest/endpoint/repository/RepositoryRestEndpoints.java#L186-L226
[time-controller]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_repository/com/clustercontrol/repository/session/RepositoryControllerBean.java#L2694-L2703
[tree-controller]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_repository/com/clustercontrol/repository/session/RepositoryControllerBean.java#L424-L445
[tree-selector]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_repository/com/clustercontrol/repository/factory/FacilitySelector.java#L1413-L1443
[manager-cache]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_repository/com/clustercontrol/repository/util/FacilityTreeCache.java#L268-L320
[time-store]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_commons/com/clustercontrol/commons/bean/SettingUpdateInfo.java#L78-L98
[time-writer]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_repository/com/clustercontrol/repository/util/RepositoryChangedNotificationCallback.java#L28-L40
[scope-edit]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_repository/com/clustercontrol/repository/session/RepositoryControllerBean.java#L1794-L1802
[role-change]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosManager/src_accesscontrol/com/clustercontrol/accesscontrol/util/UserRoleCacheRefreshCallback.java#L28-L33
[force-logout]: https://github.com/hinemos/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestLoginManager.java#L539-L555
