# Changelog

All notable changes to this project will be documented in this file.

## [2.10.5] - 2026-12-04

### Changed

- Align the JSR and npm dependencies on atproto-sessions 2.2.1 and
  atproto-storage 1.3.2.

## [2.10.4] - 2026-12-04

### Fixed

- Update the OAuth client to 5.2.3 so login works with servers that require DPoP
  proofs during pushed authorization requests.

## [2.10.3] - 2026-05-08

### Changed

- **CI**: Split publish into `jsr-publish.yml` and `npm-publish.yml` with npm
  trusted publishing (OIDC, no static token).

## [2.10.2] - 2026-05-08

### Changed

- Bump `@tijs/atproto-storage` to 1.2.0 — self-healing schema migration in
  `SQLiteStorage.init()` automatically upgrades pre-1.1.0 tables that are
  missing `created_at` and `updated_at` columns.

## [2.10.1] - 2026-03-27

### Fixed

- **Fix npm dependency versions**: Corrected `@tijs/atproto-storage` dependency
  version in npm build so `npm install @tijs/atproto-oauth` resolves correctly.

## [2.10.0] - 2026-02-18

### Changed

- **`getOAuthSession` handles unrecoverable errors gracefully**: Instead of
  re-throwing all errors from the underlying OAuth client's `restore()` method,
  `getOAuthSession` now returns `null` for unrecoverable session errors (expired
  tokens, revoked tokens, corrupt data, deserialization failures) and cleans up
  the dead session from storage. Only transient `NetworkError` is re-thrown so
  callers can decide whether to retry. This eliminates the need for consumers to
  string-match on error messages to distinguish expected session failures from
  bugs.

## [2.9.0] - 2026-02-15

### Added

- **Localhost/loopback development support**: When `baseUrl` is a localhost or
  loopback address (e.g., `http://localhost:8000`), the library now generates
  the correct AT Protocol OAuth loopback client metadata:
  - `client_id` uses the `http://localhost?redirect_uri=...&scope=...` format
  - `redirect_uris` use `http://127.0.0.1:<port>` instead of `localhost`

  This follows the AT Protocol OAuth spec for loopback clients, allowing local
  development without ngrok or other tunneling tools.

## [2.8.0] - 2026-02-15

### Added

- **OAuth-based account registration**: The `/login` handler now accepts a
  `prompt` query parameter. Use `prompt=create` with a PDS URL as the handle to
  direct users to the PDS account registration page. After registration, the
  OAuth callback completes normally and the user is authenticated.

  ```
  /login?handle=https://bsky.social&prompt=create
  ```

## [2.7.2] - 2026-02-15

### Fixed

- **Transparent re-auth on issuer mismatch**: When "Connect with Bluesky" is
  used by someone whose PDS has a different auth server (e.g., self-hosted PDS),
  the callback now automatically re-authorizes through the correct auth server
  using the user's resolved handle. The user is transparently redirected to
  their PDS's auth server instead of seeing an error.

## [2.7.1] - 2026-02-15

### Fixed

- **Graceful issuer mismatch handling**: When "Connect with Bluesky" is used by
  someone whose PDS has a different auth server (e.g., self-hosted PDS), the
  callback now redirects to `/?auth_error=issuer_mismatch` instead of showing a
  raw error. Apps can check this query parameter to display a user-friendly
  message suggesting handle-based login.

## [2.7.0] - 2026-02-15

### Changed

- **Update oauth-client-deno to 5.0.0**: Picks up issuer verification after
  token exchange, token response validation, auth server metadata validation,
  DPoP htu normalization, nonce caching, auto-retry on 401, and HTTPS
  enforcement. See oauth-client-deno v5.0.0 changelog for full details.

## [2.6.1] - 2026-02-15

### Fixed

- **Update oauth-client-deno to 4.1.0**: The underlying OAuth client now also
  accepts authorization server URLs, completing the full flow.

## [2.6.0] - 2026-02-15

### Added

- **Authorization server URL support**: The `/login` handler now accepts
  authorization server URLs (e.g., `https://bsky.social`) in addition to AT
  Protocol handles. This enables "Connect with Bluesky" flows that skip handle
  entry and redirect directly to a specific auth server.

## [2.5.1] - 2025-01-09

### Fixed

- **PWA OAuth localStorage fallback**: Added localStorage-based communication as
  a fallback for PWA OAuth flows. When navigating through external OAuth
  providers (like bsky.social), the `window.opener` reference is lost, causing
  `postMessage` to fail. The callback now stores the result in localStorage,
  which the opener can read via the `storage` event or by checking localStorage
  when the popup closes.

## [2.5.0] - 2025-01-09

### Added

- **PWA OAuth support**: Added `pwa=true` query parameter for Progressive Web
  App OAuth flows. When enabled, the OAuth callback returns an HTML page that
  uses `postMessage` to communicate the session back to the opener window,
  instead of redirecting. This allows PWAs running in standalone mode to
  complete OAuth without losing their context.

  - `pwa=true` query parameter on `/login` - Enables PWA flow
  - `pwa` field in `OAuthState` - Tracks PWA flow through OAuth
  - HTML callback page with `postMessage` for session transfer
  - Automatic popup close after successful auth

### Example

```typescript
// PWA detects standalone mode and opens OAuth in popup
const popup = window.open("/login?handle=user.bsky&pwa=true", "oauth-popup");

// Listen for both postMessage and localStorage
window.addEventListener("message", handleOAuthResult);
window.addEventListener("storage", (e) => {
  if (e.key === "pwa-oauth-result") handleOAuthResult(JSON.parse(e.newValue));
});

function handleOAuthResult(data) {
  if (data.type === "oauth-callback" && data.success) {
    // Session cookie is set, reload to pick it up
    location.reload();
  }
}
```

### Security

- PWA callbacks still set the session cookie for API authentication
- The `postMessage` only sends `did` and `handle` (no tokens)
- localStorage data is cleared after successful read

## [2.4.0] - 2025-12-14

### Added

- **Custom OAuth scopes**: The `scope` config option is now properly passed to
  the authorization request. Previously, the scope was only used in client
  metadata but not in the actual PAR (Pushed Authorization Request), causing
  OAuth to fail when using granular scopes instead of `transition:generic`.

## [2.3.0] - 2025-11-29

### Added

- **README improvements**: Added "Why Use This Library?" section explaining the
  BFF pattern, use cases, tradeoffs, and when to consider alternatives

## [2.2.1] - 2025-11-29

### Added

- **Documentation resources**: Added links to AT Protocol OAuth documentation
  and official example implementations in both guides

## [2.2.0] - 2025-11-29

### Added

- **Documentation**: Added comprehensive guides for web and mobile
  authentication:
  - [Web Authentication Guide](./docs/web-authentication.md) - Cookie-based auth
    for web apps
  - [Mobile Authentication Guide](./docs/mobile-authentication.md) - Secure
    WebView auth for iOS/Android

## [2.1.0] - 2025-11-29

### Added

- **Restored mobile OAuth redirect support**: Mobile apps using
  ASWebAuthenticationSession (iOS) or Custom Tabs (Android) need the callback to
  redirect to their URL scheme to complete the OAuth flow.

  - `mobileScheme` config option - URL scheme for app callback (e.g.,
    "myapp://auth-callback")
  - `mobile=true` query parameter on `/login` - Enables mobile flow
  - `mobile` field in `OAuthState` - Tracks mobile flow through OAuth
  - Mobile callback with `session_token`, `did`, and `handle` query params

### Example

```typescript
const oauth = createATProtoOAuth({
  // ... other config
  mobileScheme: "anchor-app://auth-callback",
});

// Mobile app opens: /login?handle=user.bsky.social&mobile=true
// After OAuth, redirects to: anchor-app://auth-callback?session_token=...&did=...&handle=...
```

### Security

- Mobile redirects always use the server-configured `mobileScheme`
- Client-specified redirect schemes are NOT allowed to prevent OAuth redirect
  attacks
- Session cookie is also set as fallback for cookie-based API auth

Note: This does NOT restore Bearer token authentication - mobile apps use
cookie-based auth for API calls after the initial OAuth redirect.

### Changed

- Updated `@tijs/atproto-sessions` dependency to 2.1.0

## [2.0.0] - 2025-11-29

### Breaking Changes

- **Removed mobile OAuth support**: The following features have been removed as
  they were unused (the Anchor iOS app uses cookie-based auth via a WebView):
  - `mobileScheme` config option - No longer needed
  - `mobile` query parameter on `/login` - Removed
  - `code_challenge` query parameter on `/login` - Removed
  - Mobile callback with `session_token` - Removed
  - Bearer token authentication in `getSessionFromRequest()` - Removed (now
    cookie-only)
- **Removed types**: `MobileOAuthStartRequest`, `MobileOAuthStartResponse`
- **Simplified `OAuthState`**: Removed `mobile` and `codeChallenge` fields

The library now focuses solely on cookie-based session management for web
applications. Mobile apps should use app-specific WebView flows with cookie
authentication.

### Changed

- Updated `@tijs/atproto-sessions` dependency to 2.0.0

## [1.1.1] - 2025-11-28

### Fixed

- Updated `@tijs/atproto-sessions` to 1.0.1 which fixes mobile token cookie
  compatibility. Mobile tokens now work correctly when iOS apps set them as
  cookies.

## [1.1.0] - 2025-11-28

### Added

- **Native mobile OAuth support via query parameters**: The `/login` endpoint
  now accepts mobile-specific query parameters for native app integration:
  - `mobile=true` - Enable mobile flow with server-configured mobileScheme
    redirect
  - `code_challenge` - PKCE code_challenge (stored for future external PKCE
    support)

### Example

```typescript
// Mobile app generates login URL:
const loginUrl = new URL("https://yourapp.com/login");
loginUrl.searchParams.set("handle", "user.bsky.social");
loginUrl.searchParams.set("mobile", "true");

// Open in WebView, callback redirects to configured mobileScheme with tokens
```

### Security

Mobile redirects always use the server-configured `mobileScheme` from
`createATProtoOAuth()` config. Client-specified redirect schemes are NOT allowed
to prevent OAuth redirect attacks.

This eliminates the need for appview workarounds that create fake "pending"
sessions - the library now handles mobile flows natively.

## [1.0.0] - 2025-11-28

### Breaking Changes

- **Logger interface**: Changed from 3 methods (`log`, `warn`, `error`) to 4
  methods (`debug`, `info`, `warn`, `error`) for compatibility with
  oauth-client-deno. This allows unified logging across all AT Protocol OAuth
  libraries.

### Migration Guide

**Logger interface:**

```typescript
// Before
const oauth = createATProtoOAuth({
  // ...
  logger: {
    log: console.log,
    warn: console.warn,
    error: console.error,
  },
});

// After
const oauth = createATProtoOAuth({
  // ...
  logger: {
    debug: console.debug,
    info: console.info,
    warn: console.warn,
    error: console.error,
  },
});

// Or simply pass console (which has all 4 methods):
const oauth = createATProtoOAuth({
  // ...
  logger: console,
});
```

### Changed

- Updated `@tijs/atproto-sessions` dependency to 1.0.0

## [0.1.1] - 2025-11-28

### Added

- `getClearCookieHeader()` method on `ATProtoOAuthInstance` for custom logout
  flows and error handling scenarios

## [0.1.0] - 2025-11-27

### Added

- Initial release
- `createATProtoOAuth()` factory function for complete OAuth integration
- Framework-agnostic route handlers using standard Request/Response APIs:
  - `handleLogin()` - Start OAuth flow
  - `handleCallback()` - Complete OAuth flow
  - `handleClientMetadata()` - Serve OAuth client metadata
  - `handleLogout()` - Log out and clear session
- `getSessionFromRequest()` for getting authenticated sessions with cookie
  refresh
- `OAuthSessions` class for direct session management
- Support for both web (cookie) and mobile (Bearer token) authentication
- Automatic token refresh via `@tijs/oauth-client-deno`
- Type exports for `SessionInterface`, `ATProtoOAuthConfig`, etc.
