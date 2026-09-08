We use ory.sh for central authentication of Kiwix users on Kiwix/openZIM applications (Zimfarm, CMS, WP1, ...).

## General architecture

We maintain following projects at Ory, under a single `Kiwix` workspace (workspace ID `293adca5-c4d2-4221-b99d-e01a8c46c9e4`):
- Kiwix Prod, associated with ory.login.kiwix.org domain: production login domain (project ID `b9f15908-4900-4971-8d66-4cf532e936fe`, slug `romantic-montalcini-yqnfhdarqu`)
- Kiwix Staging, associated with ory.login-staging.kiwix.org: staging login domain (project ID `de1f0537-d9da-42df-bb31-db500c852777`, slug `tender-wiles-i8ance55ra`), used whenever we wanna change prod configuration and want to check everything goes smoothly
- Kiwix Dev (cannot use custom domain): dev login domain, used to experiment with new settings, etc ... typically disposed and recreated every now and then
  - `Dev01`: `c3337660-a10e-468c-958f-794f40b7dbb7`, `youthful-kilby-gjmhdbfds6`

Note the legacy Kiwix project ID was `a5c8ecae-3ead-4320-aaa1-e27bbfcafa38`

### Configuration

- Project storage: European Union
- OAuth2:
  - Token strategies:
    - Access Token Strategy: JWT
- User Management:
  - Identity schema: select `Kiwix Email and Display Name` as default, ID `78687e934297f78b5d8f70e3b164b63e6bf7cb457259821b419cc93ea14d0d8d135a2ab0d188b805b53a2fa35a3b07e44b93e2d508cb3ef2bbab4930913116be`
  - Import identities from Zimfarm
- Authentication:
  - General
    - Enable sign in after registration: Disable
    - Enable login hints: Disable
  - Passwordless Login:
    - Passkeys: Enable
      - Display Name: Kiwix (or Kiwix Staging or Kiwix Dev01, ...)
      - Hostname: login.kiwix.org (or login-staging.kiwix.org, keep ory value for dev)
      - Origins: https://ory.login.kiwix.org (or https://ory.login-staging.kiwix.org, keep ory value for dev)
  - Two-factor auth
    - TOTP: Enable
      - Display Name: Kiwix (or Kiwix Staging or Kiwix Dev01, ...)
    - WebAuthN: Enable
      - Display Name: Kiwix (or Kiwix Staging or Kiwix Dev01, ...)
      - Hostname: login.kiwix.org (or login-staging.kiwix.org)
      - Origins: https://ory.login.kiwix.org (or https://ory.login-staging.kiwix.org)
    - Lookup Secrets: Enable
  - Sessions:
    - Session cookie settings:
      - Persist sessions: Enable
      - Same Site: None 
  - Account verification
    - Require verified address for login: Enable
  - Email Configuration (only on staging and prod, need to create sending domain on Mailgun)
    - Server type: SMTP Server
    - Sender name: Kiwix Login (Staging)
    - Sender address: login-staging@kiwix.org or login@kiwix.org
    - Hostname, Port, Security Mode, Username, Password: use mailgun settings (Port is probably 587 and Security is StartTLS)
- Branding:
  - Theming:
    - Upload logo + favicon (use ones of another env typically)
  - Browser redirects:
    - Global redirects:
      - Allowed URLs, add:
        - Prod: `https://farm.openzim.org/`
        - Staging and Dev **ONLY**: 
          - Uche: `https://lamb-arriving-partially.ngrok-free.app/`
          - Benoît: `https://mollie-bursate-signe.ngrok-free.dev/`
  - Custom domain (only for prod and staging):
   - Add domain:
     - Domain: `ory.login-staging.kiwix.org` or `ory.login.kiwix.org`
     - Cookie Domain: `login-staging.kiwix.org` or `login.kiwix.org` (share on whole login, but do not use the root, no need to share these cookies everywhere on kiwix.org domains, we need CORS anyway)
     - Enable CORS: True
     - CORS Domains: `https://*.kiwix.org`, `https://*.openzim.org`
     - And do not forget to add CNAME in Gandi
- OAuth:
  - General:
    - Issuer URL Configuration: check Issuer URL is `ory.login-staging.kiwix.org` or `ory.login.kiwix.org` 
  - Create a new client per component (app deployment + component), e.g. Zimit Farm API or Zimit Farm Frontend)
    - For frontend:
      - Kind: Mobile or Single Page Application
      - Client name: choose something explicit and add web URI in parenthesis whenever possible, e.g. `OpenZIM Zimfarm frontend (https://farm.openzim.org)`
      - Scope: `openid profile offline_access`
      - Redirect URIs: register proper URI, e.g. `https://farm.openzim.org/oauth/callback`
      - Audience: register API client_id typically
    - For backend, status, ...:
      - Kind: machine-to-machine
      - Client name: choose something explicit and add web URI in parenthesis whenever possible, e.g. `OpenZIM Zimfarm backend API (https://api.farm.openzim.org)`
      - Scope: could be blanked, nvm
      - Redirect URIs: none
      - Audience (under show advanced settings): add client_id of other servers this API might contact (e.g. Zimfarm API registers the CMS API in its audience)

- Configure Token Webhook

This webhook is necessary to populate some custom fields in the access token (see [why we need a token webhook](https://github.com/kiwix/overview/issues/175)).

E.g. for production:

```
ory patch oauth2-config --project <project_id> \
--add '/oauth2/token_hook/url="https://token-webhook.login.kiwix.org/token-webhook"' \
--add '/oauth2/token_hook/auth/type="api_key"' \
--add '/oauth2/token_hook/auth/config/in="header"' \
--add '/oauth2/token_hook/auth/config/name="X-API-Key"' \
--add '/oauth2/token_hook/auth/config/value="<api_key>"' \
--format yaml
```

The `<api_key>` is a secret stored in the token webhook (sourced from a k8s secret). 

- Configure session login with JWT exchange (see below)

- When using third party-domains (and only then ; typically in staging), enable CORS for public endpoints on these domains:

```
ory patch project --project <project_id>  \
  --replace '/cors_public/enabled=true' \
  --replace '/cors_public/origins=["https://lamb-arriving-partially.ngrok-free.app","https://mollie-bursate-signe.ngrok-free.dev"]'
```

NOTA: When `/cors_public/origins` is an empty list (typically in production), then `/cors_public/enabled` must be `false` or Ory will be sending twice the same origins in CORS header (which breaks in many browsers).

### Configure session login with JWT exchange


- Install [Ory CLI](https://github.com/ory/cli) on a trusted machine

- Create a Json Web Key (caution, resulting file contains the private key):

```
ory create jwk kiwix-jwk --alg ES256 --project <project_id> --format json-pretty > es256.jwks.json
```

- Encode it as base64:
```
JWKS_B64_ENCODED=$(cat es256.jwks.json | base64 -w 0)
```

- erase JSON file safely (`shred -vfz -n 10 es256.jwks.json` on Linux, `rm -P es256.jwks.json` on MacOS, ...)

- create the `claims.jsonnet` file with following content (use random UUID for audience and report in table below ; only few claims are mapped because other ones are automatically mapped / set):
```
local claims = std.extVar('claims');
local session = std.extVar('session');

{
  claims: {
    iss: "<issuer>",
    aal: session.authenticator_assurance_level,
    name: session.identity.traits.name,
    aud: ["<random_uuid>"]
  }
}
```

|   Project        |   Audience (`<random_uuid>`)           |  Issuer (`issuer`)                                     |
|------------------|----------------------------------------|--------------------------------------------------------|
| Kiwix Staging.   | `309693e7-ad5e-4379-bf93-ba89314230fd` | https://ory.login-staging.kiwix.org                    |
| Kiwix Production | `bada4130-5143-4524-a0bb-0d69671beee2` | https://ory.login.kiwix.org                            |
| Kiwix Dev01.     | `4b13d2ad-18e7-46e2-8f66-739f2632f79d` | https://youthful-kilby-gjmhdbfds6.projects.oryapis.com |

- export the claim file base64-encoded:

```
JSONNET_B64_ENCODED=$(cat claims.jsonnet | base64 -w 0)
```

- update project config to create tokenizer for exchange of session into JWT:

```
ory patch identity-config --project <project_id> --add '/session/whoami/tokenizer/templates/kiwix-tokenizer={"jwks_url":"base64://'$JWKS_B64_ENCODED'","claims_mapper_url":"base64://'$JSONNET_B64_ENCODED'","ttl":"10m"}' --format yaml
```

- cleanup

```
unset JWKS_B64_ENCODED
unset JSONNET_B64_ENCODED
```

- export JWK into well-know URL (could be done from UI as well in OAuth2 - OpenID Connect - JWKS Configuration)

```
ory patch oauth2-config --project <project_id> --add '/webfinger/jwks/broadcast_keys/-="kiwix-jwk"'
```

#### Should you need to clean this:

- Get key Index:

```
ory get oauth2-config --project <project_id> --format json | jq '.webfinger.jwks.broadcast_keys'
```

- Remove By Key Index (where <index> is 0, 1, retrieved from previous query):

```
ory patch oauth2-config --project <project_id> --remove '/webfinger/jwks/broadcast_keys/<index>' --format yaml
```

- Remove tokenizer:
```
ory patch identity-config --project <project_id> --remove '/session/whoami/tokenizer/templates/kiwix-tokenizer --format yaml
```

### Identity schema

Identity schemas are shared at org level. For reference, this is the schema we've created and are using:

```
{
  "$id": "https://schemas.ory.sh/presets/kratos/identity.username.schema.json",
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Kiwix Email and Display Name",
  "type": "object",
  "properties": {
    "traits": {
      "type": "object",
      "properties": {
        "email": {
          "type": "string",
          "format": "email",
          "title": "E-Mail",
          "ory.sh/kratos": {
            "credentials": {
              "password": {
                "identifier": true
              },
              "webauthn": {
                "identifier": true
              },
              "totp": {
                "account_name": true
              },
              "code": {
                "identifier": true,
                "via": "email"
              },
              "passkey": {
                "display_name": true
              }
            },
            "recovery": {
              "via": "email"
            },
            "verification": {
              "via": "email"
            },
            "organizations": {
              "matcher": "email_domain"
            }
          },
          "maxLength": 320
        },
        "name": {
          "type": "string",
          "title": "Display Name",
          "maxLength": 100
        }
      },
      "required": [
        "email",
        "name"
      ],
      "additionalProperties": false
    }
  }
}
```

### Import identities from Zimfarm

Ory is capable to import hashed passwords with API

You can use helper script at https://gist.github.com/benoit74/906b8c06163c29016fd28c808359c89c

SQL Query used in Zimfarm

```
SELECT username, email, password_hash FROM "user" WHERE role != 'worker' AND username != 'stackwatcher' AND username != 'netdatabot' AND username != 'healthcheck' AND deleted = FALSE AND email IS NOT NULL
```

[Ory documentation on identities imports](https://www.ory.com/docs/kratos/manage-identities/import-user-accounts-identities)

Beware that development and staging have strict rate limits: [Ory documentation on rate limiting](https://www.ory.com/docs/guides/rate-limits)

## Session-Based Login vs Full OIDC

Ory proposes both session-based login and full OIDC. 

Our situation is a bit special because it is what we call a first-party (see FAQ below). For a first-party scenario, even with multiple apps across multiple domains, **self-service session-based login with JWT exchange** is the better choice. This approach gives us the simplicity of session management for our main authentication flow while providing JWTs for inter-service communication (especially controlling access to APIs). Full OIDC is designed for third-party integrations and adds unnecessary complexity since we control all the applications.

| Aspect | Session + JWT Exchange | Full OIDC |
|--------|------------------------|-----------|
| **Complexity** | Lower - direct session checks + token generation | Higher - full OAuth2 flows, token endpoints, refresh logic |
| **First-party fit** | Excellent - optimized for trusted apps | Overkill - designed for third-party scenarios |
| **Cross-domain** | Works well with JWT exchange for API calls | Works well but adds unnecessary redirect flows |
| **Performance** | Faster - direct session validation | Slower - additional token validation/refresh |
| **Security** | Strong - sessions are harder to steal than tokens | Strong - but introduces token storage risks |
| **Flexibility** | Good for your use case | Better if you plan to onboard external apps later |
| **Implementation** | Simpler integration code | More boilerplate (redirect URIs, state management) |

We hence recommend to use the **self-service session-based login with JWT exchange**, but OIDC is also possible, up to the application owner to decide.

## Self-service session-based login with JWT exchange

Each Ory project has a (different) `kiwix-jwk-xx` JSON Web Key configured. Key might be rotated at some point. Key is exposed in the `https://<login_domain>/.well-known/jwks.json` file.

A `kiwix-tokenizer` tokenizer with identical configuration is configured is both project, configuring how session is transformed into a JWT. In addition, session cookies are to be configured with `SameSite=None` and marked as `Secure` in order to allow authentication from different origins.

### Exchange session for JWT

Each application frontend is expected to call (with a silent AJAX request) the `https://<login_domain>/sessions/whoami?tokenize_as=kiwix-tokenizer` endpoint to try get a JWT from session user might already have on `<login_domain>`.

If user already has a session, JSON response will contain a `tokenized` field with the JWT:

```
{
  // ...
  "tokenized": "{the-jwt}"
}
```

This JWT will then be passed to the API. It is short-lived (10 minutes) and will need to be regularly re-fetched.

If user does not already has an active session, then a 401 will be returned.

Frontend should decode retrieved JWT to record when it is going to expire (`exp` field) and renew it in due time (avoiding to call the backend with an expired token).

### User acquires a new session

If user has no active session on login domain, then application should redirect user to the login flow, specifying the URL it expects the user to return to: `https://<login_domain>/self-service/login/browser?return_to=<return_to_url>`. 

The `<return_to_url>` could be "anywhere" but it must have been whitelisted in Ory project configuration, with exact match (no wildcard possible). This is mandatory to avoid CSRF attacks.

Since session could expire at any moment, frontend should keep the information that user was logged-in to automatically redirect him as soon as session has expired (e.g. with a popup saying "your session has expired, do you want to log in again?").

### Backend validates JWT

- The backend is configured with the JWKS URI (https://<login-domain>/.well-known/jwks.json), expected issuer (`<login_domain>`) and audience (random UUID per login domain) 
- The backend verifies the validity of the JWT: signature matching one JWKS URI key, issuer and audience matching expected values.
- The backend also verifies that the following keys exist in the decoded token: `exp`, `iss`, `iat`, `sub`, `name`, `aal` and `aud` and is still valid (`iat` and `exp` are "within-range")
- The `aal` value is either `aal1` or `aal2` depending on how many factor the user logged-in with (see
  [Ory docs](https://www.ory.com/docs/kratos/mfa/overview#authenticator-assurance-level-aal). With this, depending on its needs, the backend can ensure that users has authenticated with two levels of authentication.
- If verification is successful, the backend can consider the JWT represent a valid user and uses the `sub` value to match user identity on its internal list of users, get corresponding rights and reply according to user request.

### Force session refresh

It is possible to force session refresh, typically when the user wanna attempt a "risky" operation and we wanna be sure the "real" user is still behind his keyboard.

[Forcing session refresh](https://www.ory.com/docs/kratos/session-management/refresh-extend-sessions#forcing-session-refresh)

## OIDC

### Authentication Flow

The authentication flow occurs in the following order:

- The frontend generates the PKCE following paramters
  - `code_verifier`: 32-byte random value, base64 URL encoded
  - `code_challenge`: SHA-256 hash of `code_verifier`, base64 URL encoded
  - `state`: 32-byte random value for CSRF protection.

- The frontend stores the `code_verifier` and `state` in session storage and redirects the user to the authorization URL with the following
  query parameters:
  - `client_id`: Application client ID
  - `response_type`: `code`
  - `redirect_url`: callback redirect URL (typically the frontend view that handles the response from the authorization server)
  - `code_challenge`: code generated in previous step
  - `state`: state generated in previous step
  - `scope`: `openid profile offline_acess`. The `openid` scope is required for getting the `id_token` from the authorization server. The `profile`
    scope is required to get basic information about the user and the `offline_access` is required to get a refresh token so the application
    can renew the user's access token.

    ```javascript
    const params = new URLSearchParams({
      client_id: // client_id,
      response_type: "code",
      redirect_uri: // callback url,
      state: state,
      code_challenge: codeChallenge,
      code_challenge_method: "S256",
      scope: "openid profile offline_access",
    });

    const authUrl = `${authorizationUrl}?${params.toString()}`;
    window.location.href = authUrl;
    ```

- The authorization server after authenticating the user redirects back to the redirect url with the following query parameters based on success/failure:
  - `code`: authorization code
  - `state`: same state application generated in first step
  - `error`: Error code
  - `error_description`: Human readable error

- On authentication sucess, the frontend validates the callback by:
  - retrieving the PKCE parameters from sessionStorage
  - validates `state` parameters matches stored value
  - clears PKCE parameters from sessionStorage (single use)

- The frontend makes a request to the authorization server to exchange `code` + `code_verifier` for tokens. The request is sent with content type
  `application/x-www-form-urlencoded`

  ```
    grant_type=authorization_code
   client_id={clientId}
   code={authorizationCode}
   redirect_uri={callbackUrl}
   code_verifier={storedVerifier}
  ```

  and receives the following response on success:

  ```
    {
       access_token: string,      // OAuth2 access token (grants user access to protected resources)
       token_type: 'Bearer',
       expires_in: number,         // seconds
       refresh_token: string,      // For token renewal
       id_token: string           // Proves user identity to the backend/client
     }
  ```

- The frontend makes requests to the backend endpoints using the `id_token` to transfer the user's identity.
  - The backend is configured with the JWKS URI (https://ory.login.kiwix.org/.well-known/jwks.json), Kiwix issuer ([ory.login.kiwix.org](https://ory.login.kiwix.org) and client ID. 
  - The backend verifies the validity of `id_token`: signature matching JWKS URI keys, issuer matching Kiwix issuer, audience matching client ID.
  -The backend also verifies that the following keys exist in the decoded token:
  `exp`, `iss`, `iat`, `sub`, `name`, `amr` and `aud`. 
  - The `amr` value is a list of the methods used to authenticate the user. As per the
  [Ory docs](https://www.ory.com/docs/kratos/mfa/overview#authenticator-assurance-level-aal), `password`, `code` and `oidc` are categorized as first methods of login while `totp`, `webauthn` and `lookup_secret` are second authentication methods. 
  - The backend hence ensures that users has authenticated with two levels of authentication (at least one first level and one second level values present in the `amr`. 
  - This is necessary because while Ory can only enforce that when two factors are set on a given identity, then user  has to use both to login. But Ory has no mechanism to enforce that all users have two factors configured.

  ```py
  amr = set(decoded_token.get("amr", []))
  if not (
    {"password", "oidc", "code"} & amr
    and {"webauthn", "lookup_secrets", "totp"} & amr
  ):
    raise ValueError(
        "2FA authentication is mandatory but it looks like you only "
        "have one setup on Ory. Please, configure a second one on Ory at "
        "https://ory.login.kiwix.org/settings"
    )
  ```

  If verification is successful, the backend can consider the id_token represent a valid user and uses the `sub` value to match user identity on its internal list of users, get corresponding rights and reply according to user request.

- The frontend stores the `id_token` (and optionally the `access_token`) in local storage.

### Token Refresh Flow

- The frontend makes a request to the authorization server with content type `application/x-www-form-urlencoded`.

  ```
  grant_type=refresh_token
  client_id={clientId}
  refresh_token={storedRefreshToken}
  ```

  The response is of the same structure as in the authentication flow

### Logout Flow

- The frontend makes a request to the authorization server with content type `application/x-www-form-urlencoded`.
  ```
   client_id={clientId}
   token={access_token}
  ```

## FAQ

### First-party vs third-party

First-party scenario means all applications are owned, controlled, and operated by the same organization (Kiwix/openZIM), allowing for deep integration and shared trust between services—like Google's suite of apps (Gmail, Drive, Calendar) all trusting each other. Third-party scenario involves external applications or services owned by different organizations that need to access your users' data, requiring stricter isolation and formal authorization flows—like when you "Sign in with Google" to Spotify or grant Dropbox access to your Facebook photos.

### Why do we use PKCE (Proof Key for Code Exchange)?

PKCE protects against authorization code interception attacks, which are especially relevant for:

1. **Public clients** (browser-based SPAs): We can't securely store a client secret in the frontend
2. **Mobile app threats**: While we're a web app, PKCE is now OAuth2 best practice for all clients
3. **CSRF protection layer**: Combined with state parameter, provides defense in depth

The code verifier is generated client-side, hashed to create the challenge, and only the verifier can be used to exchange the code.
An attacker who intercepts the authorization code cannot use it without the verifier.

**References**: [RFC 7636](https://datatracker.ietf.org/doc/html/rfc7636), OAuth2 Security Best Current Practice

### Why do we use refresh tokens instead of silent iframe renewal?

For security reasons, it is strongly discouraged to authenticate in iframes. It is also fragile due to recent changes around handling of third-party cookies by browsers. As a consequence, Ory has implemented HTTP headers
(`X-Frame-Options: DENY` and (`Content-Security-Policy: frame-ancestors 'none'`) to indicate to browsers that iframes can't be
used with the Ory Account Experience self-service user flows.

**References**: [Troubleshoot iframe related issues](https://www.ory.com/docs/troubleshooting/iframes)

### Why do we use the ID token for backend authentication?

`id_token`s contain verified user identity from the trusted identity provider. This allows the backend to verify signature and authentication mechanisms without
calling Ory Auth (which would require an API key). The backend only needs to periodically refresh JWKS information which is then cached. The `access_token` on it's own does not provide any identity information and only provides details and is not
useful in the context where the backend defines its own access privileges.

### Why do we store tokens in localStorage?

Choosing to store tokens in local storage is a tradeoff between usability and XSS risk. In addition, Ory rotates refresh tokens, meaning they become invalid after the first use, minimizing of refresh token theft. Ory also detects invalidated refresh token reuse and then invalidates all users access and refresh token, stopping any potentially ongoing attack. 

Using httpOnly cookies could be an alternative but it would require backend session management (an operational pain to keep it alive across app restarts) and interacting with the authorization server to validate the session (a risk in term of availability).

**References**: [Refresh token rotation and security protections](https://www.ory.com/docs/oauth2-oidc/refresh-token-grant#refresh-token-rotation-and-security-protections)

### Why do we bypass the consent screen?

Our applications require the `opendid`, `offline_access` and `profile` scopes to function properly. Letting a user unselect any of this means we need to check that
these required properties and explain to the user. Consent screens are not important in our scenario as the identity provider and resource provider are the same and
there is no real transfer of information (what we call first-party scenario where resource server and authentication server are managed by the same party).

**References**: [Should we bypass consent screen?](https://github.com/kiwix/overview/issues/141)

### Do we use opaque or JWT tokens?

Opaque access tokens are safer because they can't be decoded without the authentication server. They however pose significant availability issue (if authentication server is unavailable, no ones has access anymore), performance issue (latency to decode opaque token) and security issue (to ensure they stay opaque, authentication server needs to authenticate who wants to decode the opaque token and this is done with an API key ; currently at Ory API key are not scoped in terms of permissions, so backends needing to decode opaque token would all have full access on Ory). These issues could only be slightly reduced by caching decoded token result in the backend.

JWT tokens have hence been preferred, we are not a bank and we do not need to store many PII in the token.

### How this implementation achieve SSO?

SSO is the goal of having users sign once and then have access to all systems. With this implementation, every time the user is asked for authentication, the server will first detect if user has an ongoing valid session. If so, response is automatically sent back to the frontend without asking user to log in again.

### What expires when?

- when the access token or id token expires (after 1 hour), app (backend/frontend) detects it and frontend requests a new one with the refresh token it has stored ; it also gets a new refresh token
- when the refresh token expires (after 720 hours, 30 days), user has to sign-in again ; this only happens if user stayed inactive for this duration, otherwise a new refresh token would have been received
- when a user wants to sign-in from a new application, the authentication server will check if user has an ongoing session ; this session is valid for 72h

### What do we store in the user identity?

User identity is configured with a minimalist schema:
- `email` (used a login)
- `name` (display name)

Users then have login media (password, backup codes, totp secret, ...).

Ory does not guarantee the unicity of the `name`, so it is application responsibility to do the necessary on that (typically refuse to create a new user with the same `name` than an already existing user, asking user to choose a different name).

### How application should handle users

Applications need to continue maintaining a list of users with following properties:
- Internal ID: immutable ID for a given user ; used only by "machines"
- IDP ID / `sub`: could be updated should a given user need to change ID at Ory level, or if we change IdP at a later stage
- Display name: to be updated whenever user logs in, used for "display" to regular users
- For now, roles and/or permissions

Any DB field recording a user should do so with the internal ID (e.g. history records, object owner, ...). All other user fields are mutable and would not ensure database consistency in the long run.

## What if Ory.sh is down?

If Ory.sh, consequences as of May 2026 are:
- users can't use CMS / Zimfarm anymore
- communication between WP1 / Zimit-frontend / Zimfarm / CMS is down

Should it be necessary, Kiwix ops have access to a local admin (username + password) in Zimfarm + CMS. 

For this user to be usable, API and UI config have to be updated.

On API side: set `AUTH_MODES: local,oauth` in `cms/api/api-configs.cm.yaml` and `AUTH_MODES: local,oauth-session` in `api/api-configs.cm.yaml` and `zimit/api/api-configs.cm.yaml`. 

On UI side: set `"LOGIN_MODES": ["local", "oauth"]` in `zimfarm/ui/ui-configs.cm.yaml`, `zimit/farm-ui/farm-ui-configs.cm.yaml` and `cms/ui/ui-configs.cm.yaml`.