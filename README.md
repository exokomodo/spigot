# Spigot

An RSS manager, allowing for publishing to a set of managed RSS feeds.

## Development

### Prerequisites

- **Node.js 22** — the version is pinned in [.nvmrc](.nvmrc), and
  `package.json` requires `>=22.0.0`.
- **make** — every workflow is wrapped in a target. Run `make` or `make help`
  to list them.
- A C toolchain, since `sqlite3` builds a native binding. macOS needs the
  Xcode command line tools (`xcode-select --install`); Debian/Ubuntu needs
  `build-essential` and `python3`.

### Setup

```sh
make setup
```

This installs `nvm` if it is missing, installs the Node version from
[.nvmrc](.nvmrc), and runs `npm install`. If you already manage Node yourself,
`make deps` just does the `npm install`.

Then create your local environment file:

```sh
cp .env.example .env
```

The `Makefile` auto-loads `.env` and exports it into every target, so anything
you put there applies to `make run`, `make test`, and friends.

### Configuration

All configuration is read from the environment in
[src/lib/config.ts](src/lib/config.ts):

| Variable             | Default           | Purpose                    |
| -------------------- | ----------------- | -------------------------- |
| `HOST`               | `0.0.0.0`         | Interface the server binds |
| `PORT`               | `3000`            | Port the server binds to   |
| `NODE_ENV`           | `development`     | Environment name           |
| `DATABASE_FILE_PATH` | `database.sqlite` | SQLite file, made on boot  |

In production the systemd unit sets `HOST=127.0.0.1`, so the app is reachable
only through nginx and never directly from the internet.

`.env` and `*.sqlite` are both gitignored, so your local database and secrets
stay out of commits.

### Running

```sh
make run
```

Runs [src/main.ts](src/main.ts) directly through `tsx` — no build step, no
separate compile process. The server logs its URL on boot:

```text
Server is running on http://0.0.0.0:3000
```

Verify it with `curl localhost:3000`, which hits the route defined in
[src/controllers/index.ts](src/controllers/index.ts).

`make run` does not reload on file changes; restart it after an edit. To
type-check continuously in a second terminal, use `make watch`
(`tsc --watch`).

To exercise the compiled output the way production does:

```sh
make build && npm start
```

`make clean` removes `build/` and `tmp/` when stale artifacts pile up.

### Testing

```sh
make test
```

Runs [Vitest](https://vitest.dev) once. For a red-green loop while you work,
use `npm run test:watch`. Tests live next to the code they cover as
`*.test.ts` — see [src/lib/config.test.ts](src/lib/config.test.ts).

### Code quality

```sh
make check   # ESLint, tsc --noEmit, Prettier check, markdownlint
make fix     # auto-fix all of the above
make format  # Prettier only
```

`make check` runs the linters serially and fails on the first error. Run it
before pushing — CI runs the same targets, and the formatting job fails if
`make format` produces a diff.

### Adding a route

Routes are grouped into controllers. A controller declares a `basePath` and a
list of routes, and handlers receive a request carrying the shared
[Dependencies](src/lib/dependencies.ts) object (the database handle today) on
`req.deps`:

```ts
const FeedsController: Controller<Dependencies> = {
  basePath: "/feeds",
  routes: [
    {
      path: "/",
      method: "GET",
      handler: async (req, res) => {
        const db = req.deps.db.instance;
        res.json(await db.all("SELECT * FROM feeds"));
      },
    },
  ],
};
```

Register it by adding it to the controller list in
[src/main.ts](src/main.ts).

### Project layout

```text
src/
  main.ts           # Entrypoint: config, DB, controllers, listen
  controllers/      # Route definitions, one controller per resource
  lib/
    config.ts       # Environment parsing
    database.ts     # SQLite connection
    dependencies.ts # The dependency bag handed to every handler
    rest/           # Thin typed layer over Express
```

### Continuous integration

Two workflows run on pull requests to `main`:

- [check.yml](.github/workflows/check.yml) — `make deps`, `make format` (must
  produce no diff), `make check`
- [ci.yml](.github/workflows/ci.yml) — `make deps`, `make build`, `make test`

Running `make fix && make check && make test` locally covers everything both
workflows do.

## Deployment

One Linux box runs two things: systemd supervises the Node process on
`127.0.0.1:3000`, and nginx serves port 80 and proxies to it. Nothing else —
no containers, no process manager.

### Server prerequisites

- Debian/Ubuntu with systemd
- `nginx`
- `certbot` (for TLS; it runs in `certonly --webroot` mode, so the nginx
  plugin is not needed)
- `git`, `make`, and a C toolchain (`build-essential`, `python3`) for the
  `sqlite3` native binding
- `nvm` (the deploy installs it if missing), or the Node version from
  [.nvmrc](.nvmrc) installed system-wide. A non-interactive SSH shell never
  sources `nvm.sh`, so the `Makefile` looks under `$NVM_DIR/versions/node` when
  `node` is off `PATH` and pins the absolute path it finds into the systemd
  unit.
- A deploy user with `NOPASSWD` sudo, so CD can write `/etc` and restart units

The CD workflow installs any missing apt packages from this list (`git`,
`make`, `build-essential`, `python3`, `nginx`, `certbot`, plus `curl` and
`ca-certificates`) before it runs `make deploy`.

Nothing else needs setting up by hand — the deploy clones the repo and installs
the Node version itself. To see what a host is still missing before deploying
to it, run `make deploy/doctor`; every failing check prints its own fix.

### Configuration files

Both live in [etc/](etc/) and are templates — `@PLACEHOLDER@` tokens are
substituted from the `Makefile` variables at install time, so the port and
server name have exactly one source of truth.

- [etc/nginx/spigot.conf](etc/nginx/spigot.conf) →
  `/etc/nginx/sites-available/spigot.conf`, symlinked into `sites-enabled/`
  (the stock `default` site is removed, since it also claims port 80).
  Installed when no certificate exists yet: port 80 only, proxying directly.
- [etc/nginx/spigot-tls.conf](etc/nginx/spigot-tls.conf) → the same
  destination, installed instead once `/etc/letsencrypt/live/$SERVER_NAME/`
  holds a certificate: port 80 redirects, port 443 proxies.
- [etc/nginx/snippets/spigot-proxy.conf](etc/nginx/snippets/spigot-proxy.conf)
  → `/etc/nginx/snippets/spigot-proxy.conf`, the `proxy_pass` body both of the
  above include, so the proxy is defined once.
- [etc/systemd/spigot.service](etc/systemd/spigot.service) →
  `/etc/systemd/system/spigot.service`
- [etc/systemd/spigot.env.example](etc/systemd/spigot.env.example) →
  `/etc/spigot/spigot.env`, only if that file does not exist yet

If `nginx -t` rejects a freshly installed config, the previous files are
restored and nginx is never reloaded, so a bad deploy cannot take the site
down.

`/etc/spigot/spigot.env` is for host-specific overrides and secrets. Deploys
never overwrite it.

### Deploying

```sh
make deploy
```

Run on the server, in order:

1. **Sync** — clones the repo if `$(DEPLOY_DIR)` has no checkout, otherwise
   fetches and hard-resets it to `origin/main`.
2. **Re-exec** — `make` re-invokes itself in the deploy directory, so every
   step after the sync runs from the Makefile that was just pulled.
3. **Node** — installs nvm into `$NVM_DIR` if it is missing, sources
   `nvm.sh`, and runs `nvm install && nvm use`, so the version in
   [.nvmrc](.nvmrc) is present before anything needs it. This is its own `make`
   invocation, so the next one re-resolves the Node path it may have just
   created.
4. **Check** — `deploy/doctor`, now against the synced tree and installed Node.
5. **Release** — `npm ci && npm run build`, install both config files, reload
   nginx, restart `spigot.service`, then confirm the unit is actually active,
   dumping the last 50 journal lines and failing if it is not.

Useful overrides:

```sh
make deploy SERVER_NAME=spigot.example.com APP_PORT=3000
make deploy/release   # rebuild and reinstall without pulling
make deploy/status    # unit status plus recent logs
make deploy/logs      # journalctl -f
```

### Continuous deployment

[cd.yml](.github/workflows/cd.yml) runs on every push to `main`: it loads the
deploy key, then SSHes in and runs `make deploy`. All of the deploy logic lives
in the `Makefile`, so it behaves identically by hand.

Repository secrets: `SSH_PRIVATE_KEY`, `SSH_USER`, `SSH_HOST`, and
`SSH_KNOWN_HOSTS` (the output of `ssh-keyscan <host>`; without it the workflow
falls back to trusting whatever key the host presents).
Repository variables: `DEPLOY_DIR` (default `/srv/spigot`), `SERVER_NAME`,
`APP_PORT`.

### TLS

This repo owns the nginx config; certbot owns only the certificate. That split
is deliberate: `certbot --nginx` rewrites the installed site file, which the
next deploy would overwrite and break TLS. So certbot runs in `certonly
--webroot` mode instead, answering challenges from `/var/www/certbot` — which
both site configs serve — and never touching nginx config at all.

Once DNS points at the box:

```sh
make deploy/tls SERVER_NAME=spigot.example.com CERTBOT_EMAIL=you@example.com
```

That installs the HTTP config, issues the certificate, then reinstalls as
HTTPS. Every later `make deploy` sees the certificate and keeps serving the
TLS config, so the switch survives deploys with nothing further to do.

Renewal is certbot's own systemd timer. The `--deploy-hook` registered at
issuance reloads nginx after each renewal.

**Migrating a certificate first issued with `certbot --nginx`:** the
certificate itself is fine and gets picked up on the next deploy, but its
renewal config still names the nginx authenticator and installer, so renewals
would keep editing nginx. Certbot only rewrites that config when it actually
issues, so force one reissue:

```sh
make deploy/tls SERVER_NAME=spigot.example.com CERTBOT_EMAIL=you@example.com \
  CERTBOT_FORCE=1
```

Confirm with `sudo certbot certificates` and check that
`/etc/letsencrypt/renewal/spigot.example.com.conf` now reads
`authenticator = webroot` with no `installer = nginx`.

## License

MIT No Attribution (MIT-0) — see [LICENSE](LICENSE).
