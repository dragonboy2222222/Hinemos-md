# Hinemos Method Detail Handoff — Entries 21–40

**Source revision** `7ad7c7a545c0daa5285e9091dbaa29fc688c41bb`

**Selection** Rows 21–40 from `Method_List_Assigned_Classes_Override_Overload.md`. This batch covers Client login orchestration, registry lookups, connection and logout handling, URL failover and local token storage.

**Status** Source-reviewed handoff for document generation. Live behavior has not been verified. The numbers below are row numbers for this batch. Use your approved Method IDs if available.

## Prompt to give Copilot

> Open this handoff and the Hinemos checkout. Generate one Markdown method-detail document for each of entries 21–40, using my method-detail template if present. Use the repository-relative path, owning class or listener, signature and source range to find each declaration. If the checkout differs, search by signature and the caller or callee anchors and record the revision actually inspected.
>
> For every document, include the Class ID, signature and modifiers, applicable flow, purpose, caller or trigger, parameters and prerequisites, return value, ordered steps and called methods, branches and exceptions, state changes, and source evidence for key statements. For getter-only methods, keep the document short. Preserve override and overload labels. Confirm each claim in the code and mark unsupported or runtime-only claims as unverified. Use placeholders for credentials.
>
> Use the row number and class/method name in each filename to keep overloads and callbacks distinct. Preserve the order below.

## Entries

### 21. RestLoginManager.connect

- **Class ID** `CLT-CLS-00007` · **Flow** Login · **Step** Core · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.util.RestLoginManager` · `private static ManagerInfoResponse connect(String managerName) throws Exception`
- **Code lookup** `HinemosClient/src/com/clustercontrol/util/RestLoginManager.java:137–167`. [RestLoginManager.java:137–167](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestLoginManager.java#L137-L167)
- **Caller or trigger** addConnect calls this after registering an inactive Hinemos Manager unit.
- **Inputs and result** Takes the registered Manager name. Returns ManagerInfoResponse and declares Exception.
- **Behavior and state changes** Synchronizes on the RestLoginManager singleton, retrieves the unit, calls its connect method and reads the resulting URL-list string. Compares it with the preference history and appends it only when nonempty and absent. Exceptions in the try block are rethrown.
- **Additional source to trace** Follow RestConnectManager.get, RestConnectUnit.connect and getUrlListStr. Keep URL history separate from the login-state snapshot in saveLoginState.

### 22. RestLoginManager.saveLoginState

- **Class ID** `CLT-CLS-00007` · **Flow** Login · **Step** Success · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.util.RestLoginManager` · `public static void saveLoginState()`
- **Code lookup** `HinemosClient/src/com/clustercontrol/util/RestLoginManager.java:396–437`. [RestLoginManager.java:396–437](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestLoginManager.java#L396-L437)
- **Caller or trigger** The two-argument login method calls this after addConnect returns true and after starting the session checks. RestConnectManager.delete also calls it after removing a unit.
- **Inputs and result** No arguments. Returns void. Writes Client preferences.
- **Behavior and state changes** Resets the saved record count, writes indexed user ID, URL list, name and access-point type for every registered unit, optionally writes a saved Filter Manager, then writes the final count. It attempts to refresh JobListView if present and logs exceptions from that UI refresh.
- **Additional source to trace** Inspect LoginConstant.KEY_LOGIN_STATUS_* and RestConnectManager.getAllManagerList. The stored fields exclude passwords, access tokens and connected-status values. The count reset controls which indexed records the reader uses.

### 23. RestLoginManager.updateStatusBar

- **Class ID** `CLT-CLS-00007` · **Flow** Login, Logout · **Step** UI · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.util.RestLoginManager` · `public static void updateStatusBar()`
- **Code lookup** `HinemosClient/src/com/clustercontrol/util/RestLoginManager.java:224–257`. [RestLoginManager.java:224–257](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestLoginManager.java#L224-L257)
- **Caller or trigger** Called by the main login method and by disconnect during UI updates.
- **Inputs and result** No arguments. Returns void. Produces a display string for UIManager.updateLoginStatus.
- **Behavior and state changes** Formats active and total Manager counts and each active Manager’s name and user ID. When the optional Filter Manager extension is present, appends its active and saved counts and includes its name and user ID if saved.
- **Additional source to trace** Follow RestConnectManager.sizeOfActive, sizeOfAll and getActiveManagerList, then UIManager.updateLoginStatus. It reads Client connection state.

### 24. RestLoginManager.updateCaches

- **Class ID** `CLT-CLS-00007` · **Flow** Login · **Step** Post-login · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.util.RestLoginManager` · `private static void updateCaches()`
- **Code lookup** `HinemosClient/src/com/clustercontrol/util/RestLoginManager.java:572–577`. [RestLoginManager.java:572–577](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestLoginManager.java#L572-L577)
- **Caller or trigger** The two-argument login method calls this after updateStatusBar, including on the cancel path before its early return.
- **Inputs and result** No arguments or return value.
- **Behavior and state changes** Delegates to SdmlClientUtil.updateCachesAfterLogin. This helper has no local branch or exception handler.
- **Additional source to trace** Use SdmlClientUtil.java:191 for the optional integration guard. Keep this hook distinct from FacilityTreeCache refresh in ClientSession.doCheck.

### 25. RestLoginManager.isLogin

- **Class ID** `CLT-CLS-00007` · **Flow** Login, Logout, Connect · **Step** Shared · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.util.RestLoginManager` · `public static boolean isLogin()`
- **Code lookup** `HinemosClient/src/com/clustercontrol/util/RestLoginManager.java:220–222`. [RestLoginManager.java:220–222](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestLoginManager.java#L220-L222)
- **Caller or trigger** Read by the main login method, disconnect and ClientSession.doCheck.
- **Inputs and result** No arguments. Returns true when RestConnectManager.sizeOfActive is greater than zero.
- **Behavior and state changes** Reads the Client registry’s active-unit count. It issues no network request.
- **Additional source to trace** Follow RestConnectManager.sizeOfActive to getActiveManagerNameList and RestConnectUnit.isActive. The optional Filter Manager has separate state checks.

### 26. RestLoginManager.forceLogout

- **Class ID** `CLT-CLS-00007` · **Flow** Connect, Logout · **Step** Failure · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.util.RestLoginManager` · `public static void forceLogout( final String managerName )`
- **Code lookup** `HinemosClient/src/com/clustercontrol/util/RestLoginManager.java:539–563`. [RestLoginManager.java:539–563](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestLoginManager.java#L539-L563)
- **Caller or trigger** ClientSession.doCheck calls this after catching a failure during an active Manager’s session check.
- **Inputs and result** Takes the affected Manager name. Returns void and submits a Runnable through UIManager.checkAsyncExec.
- **Behavior and state changes** The Runnable invokes disconnect. If UIManager.openInfoDiag grants a dialog slot, shows a localized error using the Manager name and current timestamp, then releases the slot. Otherwise logs that a dialog is occupied.
- **Additional source to trace** Use ClientSession.java:149–175 and UIManager.checkAsyncExec to describe RAP/RCP dispatch accurately. The guard affects the dialog, while disconnect comes before it.

### 27. RestLoginManager.disconnect

- **Class ID** `CLT-CLS-00007` · **Flow** Logout · **Step** Core · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.util.RestLoginManager` · `public static void disconnect( String managerName )`
- **Code lookup** `HinemosClient/src/com/clustercontrol/util/RestLoginManager.java:177–202`. [RestLoginManager.java:177–202](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestLoginManager.java#L177-L202)
- **Caller or trigger** Called by the connected-row Logout listener and the forceLogout Runnable.
- **Inputs and result** Takes a registered Manager name. Returns void and initiates remote logout and Client cleanup.
- **Behavior and state changes** Synchronizes on the login-manager singleton. Attempts job-edit release and facility-cache removal in one try block, logging failures there. Then invokes RestConnectManager.logout, refreshes filter state, clears the matching Utility Manager selection, updates the status bar and releases the Client timezone if no Manager remains active.
- **Additional source to trace** Follow RestConnectManager.logout to RestConnectUnit.disconnect. Document the scope of the cleanup catch and the condition for the timezone reset. The registry entry is retained along this path.

### 28. RestConnectManager.add

- **Class ID** `CLT-CLS-00008` · **Flow** Login · **Step** Core · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.util.RestConnectManager` · `public static void add(String user, String pass, String managerName, String managerAddressList )`
- **Code lookup** `HinemosClient/src/com/clustercontrol/util/RestConnectManager.java:208–220`. [RestConnectManager.java:208–220](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectManager.java#L208-L220)
- **Caller or trigger** RestLoginManager.addConnect calls this for the HINEMOS_MANAGER access-point branch before checking whether the unit is active.
- **Inputs and result** Takes user ID, password, Manager name and comma-delimited address string. Returns void.
- **Behavior and state changes** Looks up the unit by Manager name, creates and registers one when absent, then applies the supplied connection settings in both cases.
- **Additional source to trace** Follow RestConnectUnit.set. Do not treat this registration method as the credential authentication step. Use placeholders for credentials.

### 29. RestConnectManager.get

- **Class ID** `CLT-CLS-00008` · **Flow** Login · **Step** Core · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.util.RestConnectManager` · `public static RestConnectUnit get( String managerName )`
- **Code lookup** `HinemosClient/src/com/clustercontrol/util/RestConnectManager.java:255–257`. [RestConnectManager.java:255–257](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectManager.java#L255-L257)
- **Caller or trigger** RestLoginManager.addConnect uses this to check the unit’s active state, and RestLoginManager.connect uses it before connecting.
- **Inputs and result** Takes a Manager name and returns the mapped RestConnectUnit or null for a missing key.
- **Behavior and state changes** Performs a direct lookup against the singleton’s connectUnitMap without a state check or mutation.
- **Additional source to trace** Distinguish this method from getActive(String), which requires an active Manager and has a different missing-entry path.

### 30. RestConnectManager.sizeOfActive

- **Class ID** `CLT-CLS-00008` · **Flow** Login, Logout, Connect · **Step** Shared · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.util.RestConnectManager` · `public static int sizeOfActive()`
- **Code lookup** `HinemosClient/src/com/clustercontrol/util/RestConnectManager.java:237–239`. [RestConnectManager.java:237–239](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectManager.java#L237-L239)
- **Caller or trigger** Read by RestLoginManager.isLogin and updateStatusBar.
- **Inputs and result** No arguments. Returns the number of active Hinemos Manager units as int.
- **Behavior and state changes** Calls getActiveManagerNameList and returns its size.
- **Additional source to trace** Read RestConnectManager.java:314–322 for the filter. RestConnectUnit.isActive compares local status with STATUS_CONNECTED.

### 31. RestConnectManager.getActiveManagerList

- **Class ID** `CLT-CLS-00008` · **Flow** Connect · **Step** Core · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.util.RestConnectManager` · `public static List<RestConnectUnit> getActiveManagerList()`
- **Code lookup** `HinemosClient/src/com/clustercontrol/util/RestConnectManager.java:309–312`. [RestConnectManager.java:309–312](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectManager.java#L309-L312)
- **Caller or trigger** ClientSession.doCheck uses this to iterate over active Managers. RestLoginManager.updateStatusBar uses it to build the display list.
- **Inputs and result** No arguments. Returns a newly allocated List<RestConnectUnit>, empty when there are no active units.
- **Behavior and state changes** Builds an active Manager map filtered by isActive, then copies its values into an ArrayList. The list contains the original unit objects.
- **Additional source to trace** Trace getActiveManagerMap at lines 222–230. The returned list snapshots membership when called and does not perform health checks itself.

### 32. RestConnectManager.getAllOptions

- **Class ID** `CLT-CLS-00008` · **Flow** Login · **Step** Post-login · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.util.RestConnectManager` · `public static Set<String> getAllOptions()`
- **Code lookup** `HinemosClient/src/com/clustercontrol/util/RestConnectManager.java:337–343`. [RestConnectManager.java:337–343](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectManager.java#L337-L343)
- **Caller or trigger** RestLoginManager.login reads this after the dialog OK branch when isLogin is true.
- **Inputs and result** No arguments. Returns a new Set<String> of Manager options.
- **Behavior and state changes** Iterates over every registered unit in connectUnitMap and unions its current option set into a HashSet.
- **Additional source to trace** Use RestConnectUnit.getOptions and the assignment in connect at line 448. The method has no active-only filter. The message-filter option is added by the caller separately.

### 33. RestConnectManager.logout

- **Class ID** `CLT-CLS-00008` · **Flow** Logout · **Step** Core · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.util.RestConnectManager` · `public static void logout( String managerName )`
- **Code lookup** `HinemosClient/src/com/clustercontrol/util/RestConnectManager.java:371–377`. [RestConnectManager.java:371–377](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectManager.java#L371-L377)
- **Caller or trigger** RestLoginManager.disconnect delegates the Manager-level logout step here.
- **Inputs and result** Takes a registered Manager name and returns void.
- **Behavior and state changes** Logs the request, synchronizes on connectUnitMap, looks up the unit and calls its disconnect method.
- **Additional source to trace** The map entry is not removed here. Unknown names have no local null guard. Follow RestConnectUnit.disconnect for the REST call and token cleanup, and compare delete only to clarify registry removal.

### 34. RestConnectUnit.set

- **Class ID** `CLT-CLS-00009` · **Flow** Login · **Step** Core · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.util.RestConnectUnit` · `public void set(String urlListStr, String userId, String password, String managerName)`
- **Code lookup** `HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java:165–185`. [RestConnectUnit.java:165–185](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java#L165-L185)
- **Caller or trigger** RestConnectManager.add calls this when applying Manager connection settings.
- **Inputs and result** Takes a comma-delimited URL string, user ID, password and Manager name. Returns void.
- **Behavior and state changes** Splits and trims the entries, normalizes each URL, stores an unmodifiable URL list and assigns the supplied account fields. Under the priority-list write lock, resets priorUrlList as a mutable copy. Releases the lock in finally.
- **Additional source to trace** Use validateManagerURL for URL rules and getUrlSettingList for subsequent reads. This method updates configuration and priority, with no authentication or token reset.

### 35. RestConnectUnit.validateManagerURL

- **Class ID** `CLT-CLS-00009` · **Flow** Login · **Step** Core · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.util.RestConnectUnit` · `private String validateManagerURL(String raw)`
- **Code lookup** `HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java:123–151`. [RestConnectUnit.java:123–151](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java#L123-L151)
- **Caller or trigger** RestConnectUnit.set calls this for each supplied address.
- **Inputs and result** Takes an address string and returns the resulting URL string.
- **Behavior and state changes** Trims input and prepends http:// when the scheme pattern is absent. After parsing, rebuilds the URL with the protocol, host, explicit port or port 8080 for scheme-less input, and the supplied path or /HinemosWeb/. Ensures a trailing slash. Logs MalformedURLException and returns the text held before rebuilding.
- **Additional source to trace** Document that the rebuilt string uses protocol, host, port and path, without query or fragment. This helper does not perform a network reachability check.

### 36. RestConnectUnit.connect

- **Class ID** `CLT-CLS-00009` · **Flow** Login · **Step** Core · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.util.RestConnectUnit` · `public ManagerInfoResponse connect() throws HinemosException, ApiException`
- **Code lookup** `HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java:436–470`. [RestConnectUnit.java:436–470](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java#L436-L470)
- **Caller or trigger** RestLoginManager.connect(String) calls this for a registered unit that needs an initial connection.
- **Inputs and result** No explicit arguments. Reads stored credentials and URL settings. Returns ManagerInfoResponse and declares HinemosException and ApiException.
- **Behavior and state changes** Builds LoginRequest and calls AccessRestClientWrapper.login. Reads Manager info, copies options, compares Manager and Client timezone offsets, throws InvalidTimezone on mismatch, or initializes the Client timezone if unset. Marks the unit connected after that validation.
- **Additional source to trace** Trace wrapper login and loginByUrl to POST /access/login and setHinemosToken. The token and options can already have been stored before a timezone mismatch. This is separate from GET /access/manager/connect.

### 37. RestConnectUnit.disconnect

- **Class ID** `CLT-CLS-00009` · **Flow** Logout · **Step** Core · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.util.RestConnectUnit` · `public void disconnect()`
- **Code lookup** `HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java:475–496`. [RestConnectUnit.java:475–496](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java#L475-L496)
- **Caller or trigger** RestConnectManager.logout delegates to this unit-level disconnect method.
- **Inputs and result** No explicit arguments. Uses the unit’s configured URLs. Returns void.
- **Behavior and state changes** Attempts AccessRestClientWrapper.logout. Logs RestConnectFailed, InvalidUserPass or InvalidRole, and other Exception cases separately. Then removes token, expiry and unreachable entries for every configured URL and sets STATUS_UNCONNECTED.
- **Additional source to trace** Trace the wrapper to GET /access/logout. The response payload is unused here. Client-side cleanup proceeds after the handled request failures and does not prove server-side token deletion.

### 38. RestConnectUnit.getUrlSettingList

- **Class ID** `CLT-CLS-00009` · **Flow** Login, Relogin, Logout, Connect · **Step** Shared · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.util.RestConnectUnit` · `public List<RestUrlSetting> getUrlSettingList(RestKind restKind )`
- **Code lookup** `HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java:407–419`. [RestConnectUnit.java:407–419](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java#L407-L419)
- **Caller or trigger** Client REST wrappers and the sequential executor use this when selecting endpoints for their operations.
- **Inputs and result** Takes RestKind and returns an unmodifiable List<RestUrlSetting>.
- **Behavior and state changes** Under the priority-list read lock, creates a new setting for each prioritized URL using this unit and the requested endpoint type. Releases the lock in finally.
- **Additional source to trace** Trace priorUrlList writes in set and setUnreached and follow RestUrlSetting’s constructor. This method creates settings; it does not contact the Manager.

### 39. RestConnectUnit.setUnreached

- **Class ID** `CLT-CLS-00009` · **Flow** Login, Relogin, Logout, Connect · **Step** Failure · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.util.RestConnectUnit` · `public void setUnreached(RestUrlSetting urlSetting)`
- **Code lookup** `HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java:194–215`. [RestConnectUnit.java:194–215](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java#L194-L215)
- **Caller or trigger** The wrapper and sequential executor call this after eligible connection failures.
- **Inputs and result** Takes the failed RestUrlSetting and returns void.
- **Behavior and state changes** Acts only when multiple URLs are configured. If the failed URL has a stored token, records the current timestamp in unreachedTimeMap. Takes the priority-list write lock and moves a matching failed URL toward the end. Unlocks in finally.
- **Additional source to trace** Trace RestUrlSetting.getApiClient for the later recovery probe triggered by the stored token and unreachable marker. The timestamp and priority change have separate conditions.

### 40. RestConnectUnit.setHinemosToken

- **Class ID** `CLT-CLS-00009` · **Flow** Login, Relogin · **Step** Success · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.util.RestConnectUnit` · `public void setHinemosToken(String url, HinemosToken info)`
- **Code lookup** `HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java:526–535`. [RestConnectUnit.java:526–535](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestConnectUnit.java#L526-L535)
- **Caller or trigger** AccessRestClientWrapper.loginByUrl and the successful relogin callback store returned tokens here.
- **Inputs and result** Takes the URL-prefix key and returned HinemosToken. Returns void.
- **Behavior and state changes** Stores the token by URL and calculates the local expiry as Client current time plus validTermMinites converted to milliseconds. Stores that expiry separately and optionally logs the expiry timestamp.
- **Additional source to trace** Follow AccessRestClientWrapper.java:87–96 and 175–185, then RestConnectUnit.updateTokenIfNeeded. Preserve validTermMinites spelling. The local calculation does not parse the response expirationDate.
