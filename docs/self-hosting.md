# Self-hosting MyWork

Full reference for running MyWork on your own server with Docker Compose, Pocket ID and oauth2-proxy, and for connecting Claude through remote MCP. For a quick overview, see the [README](../README.md#self-hosting).

## Container Registry

GitHub Actions builds `ghcr.io/haanok/mywork-selfhost` from
`Dockerfile.selfhost` (frontend and API, used by `compose.yaml`) on pull
requests, and publishes it on pushes to `main` or manual workflow runs,
tagged `latest` for `main` and `sha-<commit>` for each published build.
Publishing uses the built-in `GITHUB_TOKEN`. New GHCR packages are private
by default; retain private visibility in the package settings.

## Self-hosted (Docker Compose + Pocket ID)

`compose.yaml` runs MyWork on your own server:

```
Internet → host nginx (TLS) → oauth2-proxy :4180 → app :7071
                                   │
                                   └── OIDC with Pocket ID
```

- **app** (`ghcr.io/haanok/mywork-selfhost`, built from
  `Dockerfile.selfhost` with code in `server/`): one Node process that
  serves the built frontend and implements `GET/PUT /api/data`. It verifies
  the Pocket ID ID token that oauth2-proxy forwards in
  `Authorization: Bearer …` (issuer = `POCKET_ID_URL`, audience =
  `OIDC_CLIENT_ID`, keys from the issuer's discovery document) and stores
  each user's data in the `mywork-data` volume at `/data/<sub>/data.json`.
  `/.auth/login/aad` and `/.auth/logout` redirect to oauth2-proxy (the
  frontend uses these paths for sign-in and sign-out).
- **oauth2-proxy** handles login and is the only service published on the
  host, on `${BIND_ADDRESS:-127.0.0.1}:${PORT:-4180}`. The stack contains no nginx; the
  host's existing nginx proxies to it.

### 1. Create the OIDC client in Pocket ID

In Pocket ID, go to **Administration → OIDC Clients → Add OIDC Client**:

- **Callback URL:** `${PUBLIC_URL}/oauth2/callback`, for example
  `https://mywork.example.com/oauth2/callback`.
- **PKCE:** enabled (oauth2-proxy uses `S256`). Keep it a confidential
  client (not *Public client*), so it has a client secret.
- **Allowed user groups:** add the group whose members may use MyWork.
  This is the primary access control; users outside it cannot sign in.

Copy the client ID and client secret.

Optionally, set `ALLOWED_GROUPS` (comma-separated group names) as a second
check: the app then also requires one of these names in the token's
`groups` claim and returns `403` otherwise.

### 2. Configure and start

On the server you only need `compose.yaml` and `.env` (plus `docs/self-hosting.md`
and `docs/mywork.subdomain.conf` for reference); the app image is pulled from
GHCR. The package is private, so log in once with a GitHub personal access
token (classic) that has the `read:packages` scope:

```sh
docker login ghcr.io -u <github-user>      # paste the token as password
```

```sh
cp .env.example .env
openssl rand -base64 32 | tr -- '+/' '-_'   # paste as OAUTH2_PROXY_COOKIE_SECRET
$EDITOR .env                                 # PUBLIC_URL, POCKET_ID_URL, OIDC_CLIENT_ID, OIDC_CLIENT_SECRET
docker compose config --quiet                # validates; fails if a required variable is missing
docker compose pull
docker compose up -d
docker compose logs -f
```

Data is stored in the named volume `mywork-data` by default. To keep it in
a host directory instead, set `DATA_PATH` in `.env`. The directory must be
writable by the user the app runs as, `APP_UID:APP_GID` (default
`1000:1000`); otherwise saving fails with `EACCES` in `docker compose logs
app`. On Unraid, use `APP_UID=99` and `APP_GID=100` (`nobody:users`) and
`chown 99:100` the directory.

To update after a new build on `main`: `docker compose pull && docker
compose up -d`. To pin a specific build, set
`MYWORK_IMAGE=ghcr.io/haanok/mywork-selfhost:sha-<commit>` in `.env`. To
build from a checkout instead of pulling, run
`docker compose -f compose.yaml -f compose.build.yaml up -d --build`.

Then add a server block to the host's nginx, based on
[mywork.subdomain.conf](mywork.subdomain.conf). The example uses the SWAG layout
(`/config/nginx/proxy.conf` sets `Host` and `X-Forwarded-Proto/Host/For`).
It must proxy to `BIND_ADDRESS:PORT` from `.env`; when nginx runs in its own
container, set `BIND_ADDRESS` to the host's LAN IP, since `127.0.0.1` is not
reachable from inside that container. It also needs large headers for the
split session cookies:

```nginx
large_client_header_buffers 4 32k;
proxy_buffer_size 16k;
client_max_body_size 10m;
```

Open `PUBLIC_URL`; you are sent to Pocket ID and back to the app.

Notes:

- **Session lifetime.** The session cookie lasts `COOKIE_EXPIRE` (168h) and
  oauth2-proxy refreshes the ID token every `COOKIE_REFRESH` (30m) if Pocket
  ID issued a refresh token. If it did not, an expired ID token makes the API
  return `401`; the frontend then goes through `/.auth/login/aad`, which
  starts a new login that Pocket ID completes silently while its own session
  is valid. No data is lost, since nothing is saved on a `401`.
- **Unverified email.** If login fails with `email in id_token isn't
  verified`, set `ALLOW_UNVERIFIED_EMAIL=true` in `.env` (or verify the
  user's address in Pocket ID).
- **Logout.** `/.auth/logout` clears the oauth2-proxy session only. The
  Pocket ID session remains, so the next visit signs in again without a
  prompt.
- **Tests.** `cd server && npm ci && npm test` runs the API tests against a
  local JWKS with self-signed tokens.

### 3. Use MyWork from Claude (remote MCP)

The app can also serve a remote [MCP](https://modelcontextprotocol.io)
server at `${PUBLIC_URL}/mcp`, so Claude (claude.ai, the mobile apps,
Claude Desktop and Claude Code) can read and update customers, notes,
contacts and tasks. It is off unless `MCP_CLIENT_ID` is set.

Claude signs in through Pocket ID with its own OIDC client and sends the
access token as `Authorization: Bearer …`. oauth2-proxy lets `/mcp` and
`/.well-known/*` through without a session cookie (the app answers `404`
for every well-known path except `oauth-protected-resource`, so Claude does
not mistake the login redirect for authorization server metadata),
and the app verifies the token itself (issuer `POCKET_ID_URL`, audience
`MCP_CLIENT_ID` or `${PUBLIC_URL}/mcp`). A `401` from `/mcp` points Claude at
`/.well-known/oauth-protected-resource`, which names Pocket ID as the
authorization server. Tokens for the web client are not accepted on `/mcp`,
and Claude's tokens are not accepted on `/api/data`.

1. **Create a second OIDC client in Pocket ID** (Pocket ID has no dynamic
   client registration, so Claude cannot create one itself):
   - **Name:** for example `MyWork Claude`.
   - **Callback URL:** `https://claude.ai/api/mcp/auth_callback`. For
     Claude Code, also add `http://localhost:*/callback` if Pocket ID
     accepts it, or use the claude.ai connector, which Claude Code can use.
   - **PKCE:** enabled. Either client type works: a *public* client needs
     only the client ID in Claude; a confidential one also needs its secret.
   - **Allowed user groups:** the same group as the web client.

   - **API (required):** Claude sends `resource=${PUBLIC_URL}/mcp`, and
     Pocket ID rejects unknown resources with `invalid_request`. Under
     **Administration → APIs**, add an API whose identifier is exactly
     `https://mywork.example.com/mcp` (no trailing slash). Then, on the
     `MyWork Claude` client, **Access → API access → Add API**, choose it
     with *user-delegated access*. Tokens then have this URL as `aud`,
     which the app accepts on `/mcp` alongside `MCP_CLIENT_ID`.

2. **Set it in `.env`** and restart:

   ```sh
   MCP_CLIENT_ID=<client id of "MyWork Claude">
   ```

   `PUBLIC_URL` must already be set. `docker compose up -d`, then check
   that `docker compose logs app` shows `MCP enabled at …/mcp`.

3. **Add the connector in Claude:** *Settings → Connectors → Add custom
   connector*. URL: `https://mywork.example.com/mcp`. Under *Advanced
   settings*, enter the client ID of `MyWork Claude` (and choose *public
   client*, or enter the secret for a confidential client).
   Click *Connect* and sign in with Pocket ID.

   The plug button in the app's header shows these values with copy
   buttons, plus setup for Claude Code, VS Code and other MCP clients
   (any client with Streamable HTTP, OAuth and a pre-registered client ID;
   add that client's redirect URL to the Pocket ID client). It appears when
   `GET /api/mcp` reports MCP as enabled.

Tools: `list_customers`, `get_customer`, `list_tasks`, `search` (read), and
`add_customer`, `update_customer`, `append_note`, `add_contact`,
`add_task`, `update_task`, `delete_task` (write). Customers can be named
instead of referenced by id.

**Concurrent edits.** The browser saves the whole document. To keep it
from overwriting changes Claude made, `GET /api/data` returns an `ETag` and
the frontend sends it back in `If-Match`. When the stored data changed in
the meantime the server answers `412`; the frontend then loads the new
version, merges its own unsaved changes into it per customer and task (field
by field; on the same field, the browser's change wins) and saves again. The tab also reloads when it regains
focus and has nothing unsaved, so changes from Claude show up when you
switch back.

**Groups.** If `ALLOWED_GROUPS` is set and Claude's access token has no
`groups` claim, the app reads the groups from Pocket ID's userinfo
endpoint (cached for 5 minutes per token).

**Troubleshooting.**
- *Claude says it cannot connect / no authorization server:* check
  `curl https://mywork.example.com/.well-known/oauth-protected-resource`
  returns JSON (not the login page). If it redirects to Pocket ID,
  oauth2-proxy is not skipping the route; check `OAUTH2_PROXY_SKIP_AUTH_ROUTES`.
- *`401 Missing bearer token` although Claude is signed in:* oauth2-proxy
  stripped the `Authorization` header; `OAUTH2_PROXY_SKIP_AUTH_STRIP_HEADERS`
  must be `"false"`.
- *`401 Invalid token` after signing in:* `MCP_CLIENT_ID` does not match
  the client Claude used, or Pocket ID issues access tokens for a
  different audience. Decode the token's payload and compare `aud`.
- *`403`:* the user is not in `ALLOWED_GROUPS`.

### 4. Email to task

Forwarded mail can become tasks, for example a Teams message shared with
**… → Share to Outlook**. The app polls a dedicated mailbox over IMAP (any
provider; Purelymail is the default host) and needs no inbound port or
oauth2-proxy route. It is off unless `INBOUND_IMAP_USER` and
`INBOUND_IMAP_PASSWORD` are set.

1. **Create a mailbox** only for this, for example `mywork@example.com`.
   Use an app password if the provider offers one. Don't use a personal
   mailbox: every unread message in its inbox is processed.
2. **Set it in `.env`** and restart:

   ```sh
   INBOUND_IMAP_USER=mywork@example.com
   INBOUND_IMAP_PASSWORD=<password>
   # INBOUND_IMAP_HOST=imap.purelymail.com
   # TZ=Europe/Oslo
   ```

   `docker compose logs app` then shows `Inbound mail enabled: …`.
3. **Register your sender addresses** in the app: **⋯ → Email to task…**.
   Each address belongs to one MyWork user, and that user's board gets the
   task.

**The subject picks the customer**, with the same syntax as quick add.
`Fw:`/`VS:`/`Re:` prefixes are ignored.

| Subject | Result |
| --- | --- |
| `sg` | Task on the customer with short name `sg` (or a name starting with it), titled with the first line of the message |
| `sg: Check the invoice fri !` | Title *Check the invoice*, due Friday, high priority |
| anything else | Task on an **Inbox** customer (created when needed), so you can move it |

The message text (without quoted replies and signatures) becomes the task
description.

**Security.** A sender address alone is easy to forge, so the app also
requires a valid DKIM signature *aligned with the From domain*, verified
from the raw message. Microsoft 365 signs outgoing mail when DKIM is
enabled for the domain. If it isn't, mail is rejected and the log names the
reason (`unsigned`, or `not aligned` when only `*.onmicrosoft.com` signed it);
enable DKIM for the domain, or as a last resort set
`INBOUND_REQUIRE_DKIM=false` (then anyone who knows the mailbox address and
your sender address can add tasks).

**Processing.** Every poll (`INBOUND_POLL_SECONDS`, default 60; at night,
`INBOUND_NIGHT_HOURS` local time, default `22-07`, every
`INBOUND_NIGHT_POLL_SECONDS`, default 3600, with the first day poll at the end
of the night; set `INBOUND_NIGHT_HOURS=` to disable; Saturday and Sunday count
as night all day unless `INBOUND_WEEKEND_AS_NIGHT=false`) reads unread
mail in `INBOX` and moves each message to `MyWork/Imported` or
`MyWork/Rejected`; the log line says why one was rejected. A message that
fails for another reason (for example a storage error) stays unread and is
retried. Once a day, messages that arrived more than
`INBOUND_RETENTION_DAYS` (default 30; `0` keeps them forever) ago are
permanently deleted from the two `MyWork` folders; `INBOX` is never cleaned.
The task keeps the email text, but the original message and its attachments
are gone after that. Message-IDs are remembered per user, so a message is imported
once. The sender registry and those IDs live in `/data/inbound.json`.
Changes reach an open tab through the same `412` merge as MCP edits.
