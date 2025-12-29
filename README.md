LAB 17 — DAEMON (APPLICATION PERMISSIONS) → MICROSOFT GRAPH
UI + Microsoft Graph PowerShell (END-TO-END)

LAB PURPOSE — SIMPLIFYDEEP RULE
This lab proves how a non-interactive application (a daemon) is authorized using application permissions and accesses Microsoft Graph using client credentials, with no user involved at any point.

If there is a user, it is not a daemon.
If there is delegated permission, it is not a daemon.
If there is a sign-in log, it is not a daemon.

WHAT THIS LAB IS ABOUT
This lab is about application permissions (also called app roles), service principals, Microsoft Graph as a resource application, admin consent via app-role assignment, client credentials authentication, and Microsoft Graph PowerShell mechanics.

This lab is not about delegated permissions, user consent, interactive sign-in, Conditional Access evaluation, or application code.

PART A — USER INTERFACE (WHAT THE PORTAL DOES IMPLICITLY)

A1 — CREATE THE DAEMON APPLICATION (APP REGISTRATION)
Path: Microsoft Entra admin center → App registrations → New registration

Configuration:
Name: daemon-graph-ui-1
Account type: Single tenant
Redirect URI: None

This creates an application object, an Application (client) ID, and an Application Object ID.
It does not create a service principal, permissions, or runtime access.

Mental model: this is a blueprint, not a running identity.

A2 — SERVICE PRINCIPAL CREATION (HIDDEN BY THE UI)
When you later grant permissions or view the app under Enterprise Applications, Microsoft automatically creates a service principal (Enterprise Application). The application object is the definition. The service principal is the runtime identity.

A3 — GRANT APPLICATION PERMISSION VIA UI
Path: App registrations → daemon-graph-ui-1 → API permissions → Add a permission

Selections: Microsoft Graph, Application permissions, User.Read.All, Grant admin consent.

What actually happened behind the scenes: Microsoft Graph exposed an app role, that app role was assigned to the daemon’s service principal, and admin consent was implied by the role assignment.

A4 — WHAT THE UI HIDES
The portal does not show AppRole IDs, resource service principals, AppRoleAssignment objects, or the distinction between lookup and assignment steps. This opacity is why CLI understanding is required for SC-300.

PART B — MICROSOFT GRAPH POWERSHELL (EXPLICIT MECHANICS)

B1 — CONNECT AS ADMIN (CONFIGURATION CONTEXT)
Connect-MgGraph -Scopes Application.ReadWrite.All, Directory.ReadWrite.All

This authenticates you as a human administrator using delegated permissions. You can modify directory objects. You are not running the daemon.

B2 — CREATE THE APPLICATION OBJECT
$app = New-MgApplication -DisplayName "daemon-graph-cli-1"

This creates an application object with an Application (client) ID and an Application Object ID. It still has no permissions and no runtime capability.

B3 — CREATE THE SERVICE PRINCIPAL (ENTERPRISE APPLICATION)
$sp = New-MgServicePrincipal -AppId <Application (client) ID>

This creates the service principal, which is the runtime identity.
Critical rule: Application Object ID is not the same as Service Principal Object ID.

B4 — LOCATE MICROSOFT GRAPH (THE RESOURCE APPLICATION)
$graphSp = Get-MgServicePrincipal -Filter "appId eq '00000003-0000-0000-c000-000000000000'"

Microsoft Graph is itself an application. Permissions live on the resource, not on your app.

B5 — LOCATE THE APPLICATION PERMISSION (APP ROLE)
$graphAppRole = $graphSp.AppRoles where Value equals User.Read.All and AllowedMemberTypes contains Application.

This step only looks up an existing app role ID. It does not grant anything and does not modify your app. This is a lookup-only step that the UI normally performs invisibly.

B6 — ASSIGN THE APPLICATION PERMISSION (CRITICAL STEP)
New-MgServicePrincipalAppRoleAssignment with the daemon service principal ID as both ServicePrincipalId and PrincipalId, Microsoft Graph service principal ID as ResourceId, and the User.Read.All AppRoleId.

This assigns the Microsoft Graph app role to the daemon’s service principal. No users are involved. No delegated consent is involved. This is admin consent. This step requires the AppRoleAssignment.ReadWrite.All management permission. A 403 error here indicates missing management permissions, not a runtime problem.

PART C — RUNTIME EXECUTION (THE DAEMON ACTUALLY RUNS)

C1 — CREATE CLIENT SECRET (UI)
Path: App registrations → daemon-graph-cli-1 → Certificates & secrets → New client secret.

This enables OAuth 2.0 client credentials authentication.

C2 — AUTHENTICATE AS THE DAEMON (APP-ONLY)
Convert the client secret to a secure string, create a PSCredential using the Application (client) ID as the username and the client secret as the password, then run Connect-MgGraph with TenantId and ClientSecretCredential.

This uses client credentials flow. There is no user. The access token contains roles, not scopes.

C3 — VERIFY IDENTITY CONTEXT
Get-MgContext

Expected output shows AuthType AppOnly, ClientId equal to daemon-graph-cli-1, and no Account. This proves the identity is the application.

C4 — EXECUTE MICROSOFT GRAPH CALL
Get-MgUser -Top 5

The -Top 5 parameter is only a result limiter. It has nothing to do with permissions, identity, or security. It simply limits output to a small sample.

WHAT THIS LAB PROVED
Application permissions are app roles that live on the resource. App roles are assigned to service principals. Daemons do not sign in. Daemons do not trigger Conditional Access. App-only tokens contain roles, not scopes. The UI hides lookup and assignment mechanics. The CLI exposes them explicitly.

WHERE THE COMMUNICATION OCCURRED
A real communication occurred. Microsoft Entra ID issued an app-only token. Microsoft Graph validated the app role claim. Microsoft Graph returned data. What did not occur was an interactive sign-in, sign-in logs, MFA, or Conditional Access evaluation. The absence of a sign-in log is correct and expected for daemons.

LAB STATUS
COMPLETE.

Lock this as:
Lab 17 — Daemon (Application Permissions) → Microsoft Graph.

Next logical lab:
Interactive Application → Custom API (Delegated Permissions).