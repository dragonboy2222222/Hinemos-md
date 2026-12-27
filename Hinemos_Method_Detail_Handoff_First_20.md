# Hinemos Method Detail Handoff — First 20 Entries

**Source revision** `7ad7c7a545c0daa5285e9091dbaa29fc688c41bb`

**Selection** The first 20 data rows from `Method_List_Assigned_Classes_Override_Overload.md`, in their existing order. These are mainly Client startup and login methods, plus the connected-row Logout callback. The later Relogin and Manager connection-check methods fall outside this batch.

**Status** Source-reviewed handoff for document generation. Live behavior has not been verified. The numbers below are row numbers for this batch. Use your approved Method IDs if available.

## Prompt to give Copilot

> Open this handoff and the Hinemos checkout. Generate one Markdown method-detail document for each of entries 01–20, using my method-detail template if present. Use the repository-relative path, owning class or listener, signature and source range to find each declaration. If the checkout differs, search by signature and the caller or callee anchors and record the revision actually inspected.
>
> For every document, include the Class ID, signature and modifiers, applicable flow, purpose, caller or trigger, parameters and prerequisites, return value, ordered steps and called methods, branches and exceptions, state changes, and source evidence for key statements. For getter-only methods, keep the document short. Preserve override and overload labels. Confirm each claim in the code and mark unsupported or runtime-only claims as unverified. Use placeholders for credentials.
>
> Use the row number and class/method name in each filename to keep overloads and callbacks distinct. Preserve the order below.

## Entries

### 01. ClusterControl.start

- **Class ID** `CLT-CLS-00001` · **Flow** Login · **Step** Startup · **Override / Overload** Override
- **Owner and signature** `com.clustercontrol.ClusterControl` · `public Object start(IApplicationContext context) throws Exception`
- **Code lookup** `HinemosClient/src/com/clustercontrol/ClusterControl.java:68–155`. [ClusterControl.java:68–155](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/ClusterControl.java#L68-L155)
- **Caller or trigger** Eclipse starts the application through IApplication.start.
- **Inputs and result** The context is accepted by the framework signature and is unused in this body. The method returns IApplication.EXIT_RESTART on workbench restart and EXIT_OK on normal exit or when the UI user limit rejects the session.
- **Behavior and state changes** Creates the advisor and display, applies RAP mnemonic configuration, tracks UI session ID and remote address, checks the maximum user count and calls PlatformUI.createAndRunWorkbench. The finally blocks stop session checks, shut down the executor, attempt to release job locks, dispose the display and remove session tracking.
- **Additional source to trace** Follow ClusterControlWorkbenchAdvisor#createWorkbenchWindowAdvisor. Capture the early user-limit exit and the cleanup that still runs. Cleanup failures caught inside the finally block are logged.

### 02. ClusterControlWorkbenchAdvisor.createWorkbenchWindowAdvisor

- **Class ID** `CLT-CLS-00002` · **Flow** Login · **Step** Startup · **Override / Overload** Override
- **Owner and signature** `com.clustercontrol.ClusterControlWorkbenchAdvisor` · `public WorkbenchWindowAdvisor createWorkbenchWindowAdvisor(IWorkbenchWindowConfigurer configurer)`
- **Code lookup** `HinemosClient/src/com/clustercontrol/ClusterControlWorkbenchAdvisor.java:52–55`. [ClusterControlWorkbenchAdvisor.java:52–55](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/ClusterControlWorkbenchAdvisor.java#L52-L55)
- **Caller or trigger** Eclipse Workbench calls this factory hook.
- **Inputs and result** Receives the window configurer and returns a new ClusterControlWorkbenchWindowAdvisor as WorkbenchWindowAdvisor.
- **Behavior and state changes** Passes the supplied configurer to the window advisor constructor. No additional branching or exception handling appears in the method.
- **Additional source to trace** Follow the constructor and the lifecycle callbacks preWindowOpen and postWindowCreate.

### 03. ClusterControlWorkbenchWindowAdvisor.preWindowOpen

- **Class ID** `CLT-CLS-00003` · **Flow** Login · **Step** Startup · **Override / Overload** Override
- **Owner and signature** `com.clustercontrol.ClusterControlWorkbenchWindowAdvisor` · `public void preWindowOpen()`
- **Code lookup** `HinemosClient/src/com/clustercontrol/ClusterControlWorkbenchWindowAdvisor.java:100–144`. [ClusterControlWorkbenchWindowAdvisor.java:100–144](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/ClusterControlWorkbenchWindowAdvisor.java#L100-L144)
- **Caller or trigger** Eclipse calls this before opening the workbench window.
- **Inputs and result** No explicit arguments or returned value. Reads the display, window configurer, application settings and RAP request when applicable.
- **Behavior and state changes** Clamps the initial window size to the display bounds and enables the cool bar, status line and perspective bar. Under RAP, applies shell style, optional exit confirmation, calls getUrlInfo and uses the incoming Authorization header to populate startup credential fields when present. Sets the perspective bar preference default.
- **Additional source to trace** Follow getUrlInfo and the paramaters field, then postWindowCreate. Document header handling as reading startup inputs. No authentication decision occurs in this callback. The decode/split block has no local exception handler. Use placeholder credentials.

### 04. ClusterControlWorkbenchWindowAdvisor.postWindowCreate

- **Class ID** `CLT-CLS-00003` · **Flow** Login · **Step** Startup · **Override / Overload** Override
- **Owner and signature** `com.clustercontrol.ClusterControlWorkbenchWindowAdvisor` · `public void postWindowCreate()`
- **Code lookup** `HinemosClient/src/com/clustercontrol/ClusterControlWorkbenchWindowAdvisor.java:146–193`. [ClusterControlWorkbenchWindowAdvisor.java:146–193](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/ClusterControlWorkbenchWindowAdvisor.java#L146-L193)
- **Caller or trigger** Eclipse calls this after creating the workbench window.
- **Inputs and result** No explicit arguments or returned value. Reads paramaters, the configured window and the optional perspective.
- **Behavior and state changes** Calls super.postWindowCreate and then RestLoginManager.login(paramaters, window). After that call, an optional nonempty resolved perspective ID can cause an existing page to switch perspective or a page to open. A missing descriptor returns early from the perspective branch.
- **Additional source to trace** Follow RestLoginManager#login(Map, IWorkbenchWindow) at the call on line 152. The WorkbenchException catch is scoped to the subsequent perspective operation.

### 05. LoginAction.execute

- **Class ID** `CLT-CLS-00004` · **Flow** Login · **Step** Manual · **Override / Overload** Override
- **Owner and signature** `com.clustercontrol.accesscontrol.etc.action.LoginAction` · `public Object execute(final ExecutionEvent event) throws ExecutionException`
- **Code lookup** `HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/etc/action/LoginAction.java:33–44`. [LoginAction.java:33–44](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/etc/action/LoginAction.java#L33-L44)
- **Caller or trigger** Eclipse invokes the manual Login command through AbstractHandler.
- **Inputs and result** Receives the command event. Returns null whether the action proceeds or exits through its guard.
- **Behavior and state changes** Uses HandlerUtil.getActiveWorkbenchWindow(event) to set this.window. Returns immediately for a null window or disabled handler. Otherwise calls RestLoginManager.login(window).
- **Additional source to trace** Follow the one-argument overload at RestLoginManager.java:508. The method declares ExecutionException and does not catch it locally.

### 06. LoginDialog.okPressed

- **Class ID** `CLT-CLS-00005` · **Flow** Login · **Step** UI · **Override / Overload** Override
- **Owner and signature** `com.clustercontrol.accesscontrol.dialog.LoginDialog` · `protected void okPressed()`
- **Code lookup** `HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginDialog.java:858–868`. [LoginDialog.java:858–868](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginDialog.java#L858-L868)
- **Caller or trigger** JFace invokes this hook when the user presses the login dialog’s OK button.
- **Inputs and result** No explicit arguments or returned value. Consumes the result of validate().
- **Behavior and state changes** On null or a valid result, invokes super.okPressed. On an invalid result, clears validatedLoginList and calls displayError.
- **Additional source to trace** Trace validate → displayError and getLoginList → RestLoginManager.login. The failure path leaves the dialog available for correction.

### 07. LoginDialog.validate

- **Class ID** `CLT-CLS-00005` · **Flow** Login · **Step** UI · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.accesscontrol.dialog.LoginDialog` · `protected ValidateResult validate()`
- **Code lookup** `HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginDialog.java:877–964`. [LoginDialog.java:877–964](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginDialog.java#L877-L964)
- **Caller or trigger** LoginDialog.okPressed calls this before accepting the dialog.
- **Inputs and result** Reads inputList and useSameID. Returns the first invalid ValidateResult, or null after finishing without a validation error.
- **Behavior and state changes** Disables shared credentials for a single row. When shared credentials are enabled, reads them from the first row. Skips already-connected accounts. Checks name presence, duplicate name among checked rows, user ID, password and URL presence in that order. Appends a LoginAccount for each valid row.
- **Additional source to trace** Use message keys at lines 921, 930, 941, 949 and 957 for the error table. Partial additions can precede a failure and okPressed clears them. This method checks UI inputs. Manager credential authentication happens later.

### 08. LoginDialog.LoginInput.getAccount

- **Class ID** `CLT-CLS-00005` · **Flow** Login · **Step** UI · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.accesscontrol.dialog.LoginDialog.LoginInput` · `private LoginAccount getAccount()`
- **Code lookup** `HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginDialog.java:592–604`. [LoginDialog.java:592–604](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginDialog.java#L592-L604)
- **Caller or trigger** LoginDialog.validate calls this for each input and for the shared-credentials source row.
- **Inputs and result** Reads the current LoginInput widgets and preset account. Returns a new LoginAccount.
- **Behavior and state changes** Trims user ID, password, URL and Manager name, then passes those strings, the preset account status and selectedAccessPoint to the six-argument constructor.
- **Additional source to trace** Follow LoginAccount.java:32. The uidText null check has an empty body, so the method assumes initialized widgets and a preset account. Use placeholders for credentials.

### 09. LoginDialog.displayError

- **Class ID** `CLT-CLS-00005` · **Flow** Login · **Step** Failure · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.accesscontrol.dialog.LoginDialog` · `private void displayError(ValidateResult result)`
- **Code lookup** `HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginDialog.java:973–975`. [LoginDialog.java:973–975](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginDialog.java#L973-L975)
- **Caller or trigger** LoginDialog.okPressed calls this on a validation failure.
- **Inputs and result** Receives a non-null validation result. Returns void.
- **Behavior and state changes** Calls MessageDialog.openWarning with a null parent, result.getID() as the title and result.getMessage() as the message.
- **Additional source to trace** Use LoginDialog.validate for the origins of those values. There is no recovery branch or local exception handling in this helper.

### 10. LoginDialog.getLoginList

- **Class ID** `CLT-CLS-00005` · **Flow** Login · **Step** UI · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.accesscontrol.dialog.LoginDialog` · `public List<LoginAccount> getLoginList()`
- **Code lookup** `HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginDialog.java:988–990`. [LoginDialog.java:988–990](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginDialog.java#L988-L990)
- **Caller or trigger** RestLoginManager.login calls this on the OK path before addConnect.
- **Inputs and result** No arguments. Returns the validatedLoginList field directly.
- **Behavior and state changes** Returns the existing list. The normal flow populates it in validate. The Basic-auth startup branch can populate it during construction.
- **Additional source to trace** Read LoginDialog.java:98–142 and 960; RestLoginManager.java:464–465. Record that the return is the list itself.

### 11. LoginDialog.LoginInput.widgetSelected

- **Class ID** `CLT-CLS-00005` · **Flow** Logout · **Step** Manual · **Override / Overload** Override
- **Owner and signature** `com.clustercontrol.accesscontrol.dialog.LoginDialog.LoginInput (anonymous SelectionAdapter in render)` · `public void widgetSelected(SelectionEvent e)`
- **Code lookup** `HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginDialog.java:388–404`. [LoginDialog.java:388–404](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginDialog.java#L388-L404)
- **Caller or trigger** SWT invokes the anonymous SelectionAdapter attached to the connected login row’s logout button.
- **Inputs and result** Receives a selection event that this callback does not read. Uses presetAccount, inputList and the enclosing dialog. Returns void.
- **Behavior and state changes** For FILTER_MANAGER calls restConnectMsgFilter.disconnect. Otherwise calls RestLoginManager.disconnect with the preset Manager name. Sets STATUS_UNCONNECTED, saves the input rows, sets RETRY_ID and closes the dialog.
- **Additional source to trace** Use the listener under LoginInput.render near lines 384–405. Several widgetSelected callbacks share the signature in this file, so locate this one by the logout button and RestLoginManager.disconnect call. Follow the dialog reopen loop at RestLoginManager.java:456–459.

### 12. LoginAccount.getUserId

- **Class ID** `CLT-CLS-00006` · **Flow** Login · **Step** Data · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.accesscontrol.dialog.LoginAccount` · `public String getUserId()`
- **Code lookup** `HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginAccount.java:59–61`. [LoginAccount.java:59–61](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginAccount.java#L59-L61)
- **Caller or trigger** LoginDialog.validate and RestLoginManager.addConnect read the account user ID.
- **Inputs and result** No arguments. Returns the userId field as stored.
- **Behavior and state changes** Reads the field without formatting, validation or state change.
- **Additional source to trace** Read LoginAccount.setUserId at line 63 and LoginDialog.validate at lines 889–910.

### 13. LoginAccount.getPassword

- **Class ID** `CLT-CLS-00006` · **Flow** Login · **Step** Data · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.accesscontrol.dialog.LoginAccount` · `public String getPassword()`
- **Code lookup** `HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginAccount.java:70–72`. [LoginAccount.java:70–72](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginAccount.java#L70-L72)
- **Caller or trigger** LoginDialog.validate and RestLoginManager.addConnect read the account password.
- **Inputs and result** No arguments. Returns the password field as stored.
- **Behavior and state changes** Reads the field without transforming it or changing state.
- **Additional source to trace** Read LoginAccount.setPassword at line 74 and the credential handoff at RestLoginManager.java:274,327. Document the value as sensitive and use placeholders.

### 14. LoginAccount.getUrl

- **Class ID** `CLT-CLS-00006` · **Flow** Login · **Step** Data · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.accesscontrol.dialog.LoginAccount` · `public String getUrl()`
- **Code lookup** `HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginAccount.java:81–83`. [LoginAccount.java:81–83](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginAccount.java#L81-L83)
- **Caller or trigger** LoginDialog.validate and RestLoginManager.addConnect read the Manager connection address.
- **Inputs and result** No arguments. Returns the url field as stored.
- **Behavior and state changes** Reads the field. Input presence checks and connection URL normalization happen in the caller chain.
- **Additional source to trace** Read LoginDialog.java:912,953 and RestConnectUnit.set / validateManagerURL.

### 15. LoginAccount.getManagerName

- **Class ID** `CLT-CLS-00006` · **Flow** Login · **Step** Data · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.accesscontrol.dialog.LoginAccount` · `public String getManagerName()`
- **Code lookup** `HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginAccount.java:92–94`. [LoginAccount.java:92–94](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginAccount.java#L92-L94)
- **Caller or trigger** LoginDialog.validate, the logout callback and RestLoginManager.addConnect use the account’s Manager name.
- **Inputs and result** No arguments. Returns managerName if non-null, otherwise url. The URL can itself be null.
- **Behavior and state changes** Applies the null fallback. An empty non-null Manager name remains an empty string.
- **Additional source to trace** Check LoginAccount.setManagerName at line 96 and the caller’s empty-name check at LoginDialog.java:917.

### 16. LoginAccount.getAccessPoint

- **Class ID** `CLT-CLS-00006` · **Flow** Login · **Step** Data · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.accesscontrol.dialog.LoginAccount` · `public ACCESS_POINT getAccessPoint()`
- **Code lookup** `HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginAccount.java:108–110`. [LoginAccount.java:108–110](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginAccount.java#L108-L110)
- **Caller or trigger** LoginDialog.validate preserves this value. RestLoginManager.addConnect and the logout callback use it to select their branch.
- **Inputs and result** No arguments. Returns the stored ACCESS_POINT enum value.
- **Behavior and state changes** Reads the field. Its declared default is HINEMOS_MANAGER and the enum also defines FILTER_MANAGER.
- **Additional source to trace** See the field and enum at LoginAccount.java:18–30, addConnect at RestLoginManager.java:273–334 and logout at LoginDialog.java:390–394.

### 17. LoginAccount.getStatus

- **Class ID** `CLT-CLS-00006` · **Flow** Login · **Step** UI · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.accesscontrol.dialog.LoginAccount` · `public int getStatus()`
- **Code lookup** `HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginAccount.java:100–102`. [LoginAccount.java:100–102](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src_accesscontrol/com/clustercontrol/accesscontrol/dialog/LoginAccount.java#L100-L102)
- **Caller or trigger** LoginDialog.validate reads the status to skip previously connected accounts.
- **Inputs and result** No arguments. Returns the stored integer status.
- **Behavior and state changes** Reads the field. The declared constants are STATUS_UNCONNECTED = 0 and STATUS_CONNECTED = 1, with an unconnected default.
- **Additional source to trace** See LoginAccount.java:22–30,104 and LoginDialog.java:895–901. The getter reads the account model state.

### 18. RestLoginManager.login

- **Class ID** `CLT-CLS-00007` · **Flow** Login · **Step** Manual · **Override / Overload** Overload
- **Owner and signature** `com.clustercontrol.util.RestLoginManager` · `public static void login(IWorkbenchWindow window)`
- **Code lookup** `HinemosClient/src/com/clustercontrol/util/RestLoginManager.java:508–510`. [RestLoginManager.java:508–510](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestLoginManager.java#L508-L510)
- **Caller or trigger** LoginAction.execute calls this overload for manual login.
- **Inputs and result** Receives the current workbench window and returns void.
- **Behavior and state changes** Creates an empty HashMap<String, String> and delegates to login(Map<String, String>, IWorkbenchWindow).
- **Additional source to trace** Use RestLoginManager.java:439 for the delegated behavior. This overload supplies no startup parameters of its own.

### 19. RestLoginManager.login

- **Class ID** `CLT-CLS-00007` · **Flow** Login · **Step** Core · **Override / Overload** Overload
- **Owner and signature** `com.clustercontrol.util.RestLoginManager` · `public static void login(Map<String, String> map, IWorkbenchWindow window)`
- **Code lookup** `HinemosClient/src/com/clustercontrol/util/RestLoginManager.java:439–506`. [RestLoginManager.java:439–506](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestLoginManager.java#L439-L506)
- **Caller or trigger** Startup calls this from postWindowCreate. The manual Login overload also delegates here.
- **Inputs and result** Receives startup parameters and the workbench window. Returns void. Reads the window shell and the Client preferences.
- **Behavior and state changes** Calls setup, increments loginAttempts and constructs LoginDialog. Basic-auth mode sets OK_ID without opening the dialog; otherwise the dialog opens again while it returns RETRY_ID. On OK, calls addConnect. If that returns true, invokes an immediate session check, starts periodic checking from the configured interval and saves login state. Loads active options, handles the optional message-filter integration and updates UI status and caches. Enables activities under the explicit condition at line 502.
- **Additional source to trace** Use LoginDialog constructor lines 98–142 for Basic-auth inputs and RestLoginManager.setup at lines 512–534 for timeout and proxy setup. addConnect returning true means at least one account was processed. ClientSession.doCheck separately checks for active login. Document the cancel/no-active-login return at lines 496–500.

### 20. RestLoginManager.addConnect

- **Class ID** `CLT-CLS-00007` · **Flow** Login · **Step** Core · **Override / Overload** —
- **Owner and signature** `com.clustercontrol.util.RestLoginManager` · `private static boolean addConnect(List<LoginAccount> loginList)`
- **Code lookup** `HinemosClient/src/com/clustercontrol/util/RestLoginManager.java:259–392`. [RestLoginManager.java:259–392](https://github.com/dragonboy2222222/hinemos/blob/7ad7c7a545c0daa5285e9091dbaa29fc688c41bb/HinemosClient/src/com/clustercontrol/util/RestLoginManager.java#L259-L392)
- **Caller or trigger** The two-argument login method calls this with getLoginList after the dialog returns OK or startup supplies the equivalent path.
- **Inputs and result** Receives the account list. Returns false for an empty list and true after entering the loop for any account, including accounts whose connection attempts fail.
- **Behavior and state changes** For HINEMOS_MANAGER, registers details and calls connect(managerName) only when the unit is inactive. A newly connected Manager contributes option and evaluation messages and triggers a filter-property refresh. The other access point delegates to the message-filter client. Processes each account, accumulates status and messages and displays a combined dialog when messages exist.
- **Additional source to trace** Trace connect(String) at line 137 → RestConnectUnit.connect → AccessRestClientWrapper.login. Record the separate catches for CommunicationException, AccessException, InvalidUserPass, InvalidTimezone and the generic exception branch, including external-auth message handling. Do not use connectFlag as a success indicator.
