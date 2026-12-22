# GeoMetrikks Unraid Templates

Unraid Community Apps templates for [GeoMetrikks](https://github.com/GilbN/geometrikks) - a real-time geolocation analytics tool that tails your reverse proxy's access logs, does GeoIP lookups, and visualizes traffic on a live interactive map. It reads nginx, Traefik JSON and Caddy JSON logs, from a file or from Grafana Loki, and works out which is which per file.

This repository ships two Docker templates:

| Template | What it is |
|---|---|
| [`geometrikks-timescaledb`](templates/geometrikks-timescaledb.xml) | TimescaleDB + PostGIS database - install this first |
| [`geometrikks`](templates/geometrikks.xml) | The GeoMetrikks app and web UI |

## Setup

### 1. Install the database

Add `geometrikks-timescaledb` from Community Apps. Set a **POSTGRES_PASSWORD** - you'll reuse this exact value in step 2. Leave POSTGRES_USER (`geouser`) and POSTGRES_DB (`geometrikks`) at their defaults unless you have a reason to change them.

The DB Port config (default `5432`) is exposed to your LAN so the app container can reach it.

The template starts Postgres with `timescaledb.max_background_workers=40` (and the matching `max_parallel_workers` / `max_worker_processes`). GeoMetrikks registers 37 TimescaleDB jobs whose refresh policies all fire on the same tick, and the image's default of 16 workers can't cover that: the database log fills with `failed to launch job ... out of background workers` and continuous aggregates stop refreshing. If you installed this template before September 2026, remove and re-add the container to pick the setting up, or add the three `-c` flags yourself under Post Arguments.

#### Updating the database image

The `timescale/timescaledb-ha` image ships several TimescaleDB versions, and a database keeps the one it was created with. Pulling a newer image doesn't update the extensions inside your database, and since GeoMetrikks 0.28.0 *Settings > Status* warns when they are behind. Old TimescaleDB versions on newer PostgreSQL releases also fill the database log with `cannot drop portal "" while it is being set up` from every background job.

To update the extensions, stop the `geometrikks` container, then run this from the Unraid terminal:

```bash
for db in geometrikks postgres; do
  docker exec geometrikks-timescaledb psql -X -v ON_ERROR_STOP=1 -U geouser -d "$db" \
    -c "ALTER EXTENSION timescaledb UPDATE;" -c "ALTER EXTENSION timescaledb_toolkit UPDATE;"
done
```

Start `geometrikks` again and the warning clears. If you changed POSTGRES_USER or POSTGRES_DB, replace `geouser` or `geometrikks` in the command with your values. The [Upgrading page](https://geometrikks.dev/docs/get-started/upgrading/#database-image-updates) explains each step and how to check the versions first.

### 2. Install the app

Add `geometrikks` from Community Apps and fill in:

- **DB_HOST** - your Unraid server's IP address (e.g. `192.168.1.50`)
- **DB_PASSWORD** - the *same* password you set for `geometrikks-timescaledb` in step 1
- **MAXMINDDB_USER_ID** / **MAXMINDDB_LICENSE_KEY** - your free MaxMind GeoLite2 credentials (see step 3)
- **MAP_CARTO_API_KEY** - a free CARTO basemaps key from <https://carto.com/basemaps/apikey>. CARTO's terms require one per deployment, and keyless map tiles may stop working
- **MAP_ESRI_API_KEY** - optional, for the map's Satellite view. Make a free API key with basemap access at <https://location.arcgis.com>. Without it the Satellite switch stays off
- **APP_ADMIN_USER** / **APP_ADMIN_PASSWORD** - your web UI login, or **APP_AUTH_DISABLED=true**, or an identity provider (see below)
- **Access Logs** path - point this at wherever your reverse proxy writes its access logs (defaults to a SWAG-style path; change it for Nginx Proxy Manager, Traefik, Caddy, or whatever you actually run)

Leave DB_PORT/DB_USER/DB_DATABASE at their defaults unless you changed the matching values in step 1.

### Signing in with an identity provider

GeoMetrikks 0.17.0 added OpenID Connect login, so the login page can hand you off to Authelia, Authentik, Keycloak, Pocket ID or Google. Four variables switch it on:

- **OIDC_ISSUER** - the provider's issuer URL, e.g. `https://auth.example.com`
- **OIDC_CLIENT_ID** / **OIDC_CLIENT_SECRET** - a confidential client you register for GeoMetrikks
- **OIDC_REDIRECT_URI** - `https://geo.example.com/api/v1/auth/oidc/callback`, registered at the provider exactly as written

Then say who gets in, with **OIDC_ALLOWED_USERS** (verified email addresses or subject identifiers), **OIDC_ALLOWED_GROUPS**, or both. One of the two is mandatory and the container refuses to start without it, which beats discovering that every Google account on earth can read your traffic.

Two things to watch for on Unraid:

- The redirect URI is the *public* https address of the app, so this needs a TLS reverse proxy in front of the container, and **APP_SESSION_SECURE=true** with it. `http://<unraid-ip>:8000` will not work as a redirect URI, and an https URI with a non-Secure cookie fails validation at startup.
- Keep **APP_ADMIN_PASSWORD** set unless you want the provider to be the only way in. With both, the login page shows the provider button and the password form, which is what you want the day Authelia stops answering. Clear it and the password form disappears.

Per provider: Authelia works with the default **OIDC_SCOPES** (`openid profile email groups`) and serves groups from its userinfo endpoint, which GeoMetrikks reads. Authentik wants the issuer URL that ends in the application slug, and `openid profile email` unless you add a groups mapping. Google rejects the `groups` scope, so use `openid profile email` there and allow people by email. **OIDC_LOGOUT_IDP** only does something when the provider advertises an `end_session_endpoint`; Authelia 4.39 and Google do not, so leave it `false` for those. *Settings > Status* tells you whether the discovery document could be fetched.

The [OpenID Connect page](https://geometrikks.dev/docs/features/authentication/oidc/) in the GeoMetrikks docs has the rest, including an Authelia client snippet to copy.

A login lasts 7 days. Set **APP_SESSION_MAX_AGE_DAYS** (under advanced, 1 to 400) to change that, for example for a wall screen nobody logs in to by hand. Since GeoMetrikks 0.23.0 sessions live in the database, so restarts and updates no longer log you out. The first start on 0.23.0 or later does, once.

Scripts and dashboards don't need a login. Create a Read or Read/write key under *Settings > API keys* and send it as `Authorization: Bearer gmk_...`. The [API keys page](https://geometrikks.dev/docs/features/authentication/api-keys/) lists what each scope can do.

### PUID / PGID and file ownership

The app container starts as root only long enough to remap its internal user to **PUID**:**PGID**, fix ownership of the *GeoIP Data* and *App Logs* folders, and then drop privileges - the app itself never runs as root. The template defaults to Unraid's usual `99`:`100` (`nobody`:`users`), which matches the rest of your appdata and the ownership SWAG/Nginx Proxy Manager give their log files, so no manual `chown` step is needed.

Your **Access Logs** mount is read-only and is *not* touched by that fix-up - those files just need to be readable by PUID:PGID on the host.

### App logs

The *App Logs* path mount holds GeoMetrikks' own logs:

- `geometrikks.log` - structured JSONL application log
- `login.log` - plain-text login/logout/failed-login events, in a format fail2ban and CrowdSec can parse

Both rotate by size and gzip their archives (`LOG_MAIN_*` / `LOG_LOGIN_*`). You can also browse and download them in the web UI under **Settings -> Logs**. Mounting the path is optional but recommended: without it the logs are lost whenever the container is recreated, and host-side tools can't read `login.log`.

### Which log format?

The mount lands at `/var/log/access` inside the container whatever proxy you run, and **LOGPARSER_LOG_PATHS** names the file there. The format is detected per file, so Traefik and Caddy JSON logs need nothing beyond the path. Pin it with **LOGPARSER_LOG_FORMATS** (`geometrikks-json`, `nginx`, `traefik-json`, `caddy-json`) if detection gets it wrong.

Nginx is the one that needs work on your side: GeoMetrikks reads a keyed JSON `log_format` you have to add to your `nginx.conf`. The older positional format still parses, so an existing setup keeps working. Both are on the [nginx page](https://geometrikks.dev/docs/sources/nginx/) of the GeoMetrikks docs, which also has pages for [Nginx Proxy Manager](https://geometrikks.dev/docs/sources/nginx-proxy-manager/), [Traefik](https://geometrikks.dev/docs/sources/traefik/) and [Caddy](https://geometrikks.dev/docs/sources/caddy/).

Tailing several files? **LOGPARSER_LOG_PATHS** takes a JSON list, and giving **LOGPARSER_SERVER_NAME** a list of the same length names each file separately, so the UI can filter them as separate servers.

### Reading from Grafana Loki

If Alloy or Promtail already ships your proxy's access logs to Loki, GeoMetrikks can read them from there. The template doesn't list the Loki variables, because a blank **LOKI_URL** stops the app from starting. Add them with "Add another Path, Port, Variable":

- **LOKI_URL** - e.g. `http://192.168.1.50:3100`. Use an address this container can reach, which on the default bridge network means your Unraid server's IP, not `localhost`.
- **LOKI_QUERIES** - one LogQL stream selector, e.g. `{job="traefik"}`, or a JSON list of them, one source each.
- **LOKI_SERVER_NAMES** - optional, one name per selector. Without it every selector gets the first **LOGPARSER_SERVER_NAME**.

For proxy error logs, add **LOKI_ERROR_LOG_QUERIES** with a selector for the error stream and, if your proxy isn't nginx, **LOKI_ERROR_LOG_FORMATS** set to `caddy-json` or `traefik-json`. **LOKI_URL** with only error queries works too.

**LOKI_USERNAME** and **LOKI_PASSWORD** go together, for a Loki behind basic auth. The file in **LOGPARSER_LOG_PATHS** is still tailed next to Loki. Loki has to hold the raw access-log line, and Traefik's start-time timestamps need care. The [Loki page](https://geometrikks.dev/docs/sources/loki/) covers both.

### Proxy error logs

GeoMetrikks 0.28.0 reads your proxy's error log too. The Error Logs page groups repeated messages into problems. For nginx and Caddy, a 4xx or 5xx row in Access Logs also shows the matching error line. Error logs stay off until you set **LOGPARSER_ERROR_LOG_PATHS**, or **LOKI_ERROR_LOG_QUERIES** for Loki.

- **SWAG** writes `error.log` next to `access.log`, so with the default *Access Logs* mount set **LOGPARSER_ERROR_LOG_PATHS** to `/var/log/access/error.log`.
- **Nginx Proxy Manager** writes one error file per host. Add one combined `error_log` line to its custom config instead and point the variable at that file.
- **Caddy** and **Traefik** need their error or operational log written as JSON to a file in the mounted folder, and **LOGPARSER_ERROR_LOG_FORMATS** set to `caddy-json` or `traefik-json`. Unlike access logs, error log formats aren't auto-detected.

Nginx writes error times without a time zone, so GeoMetrikks reads them in the container's `TZ`. Unraid sets that to your server's time zone, which is what SWAG uses as well. If your proxy runs in another zone, set **LOGPARSER_ERROR_LOG_TIMEZONES** (under advanced). With several proxies, give each error log the same server name as its access log in **LOGPARSER_ERROR_LOG_SERVER_NAMES** (also under advanced), or GeoMetrikks can't link an error to its request.

If you run agents, [upgrade the main app and all agents together](https://geometrikks.dev/docs/get-started/upgrading/#several-instances). In GeoMetrikks 0.29.0, [acknowledging a problem](https://geometrikks.dev/docs/sources/error-logs/#acknowledge-a-problem) silences its alerts across devices. GeoMetrikks alerts you again if the error returns after 24 quiet hours. Older agents can miss that recurrence.

The [Proxy error logs page](https://geometrikks.dev/docs/sources/error-logs/) has the config for each proxy.

### Spamhaus DROP and AbuseIPDB

GeoMetrikks 0.24.0 downloads the Spamhaus DROP lists of hijacked, spam and cybercrime networks once a day and marks their traffic in Analytics, the dashboard, the tables and the IP menus. The Security page lists the DROP networks in your traffic, and with CrowdSec machine credentials you can ban them from there. It is on by default. If you limit outbound traffic, allow `www.spamhaus.org`, or set **DROP_ENABLED=false** to stop the downloads and hide the marks.

AbuseIPDB, from 0.25.0, stays off until you give it a key. Create one on the API tab of your account at <https://www.abuseipdb.com>, then set:

- **ABUSEIPDB_API_KEY** - shows an IP's AbuseIPDB score in the IP inspector. Each lookup sends the IP to AbuseIPDB and uses one of your daily checks.
- **ABUSEIPDB_REPORTING_ENABLED=true** - adds Report to AbuseIPDB to the IP menu and a Reports tab to the Security page. AbuseIPDB publishes every report, so read the prefilled comment before you send it.
- **ABUSEIPDB_BLACKLIST_ENABLED=true** - downloads AbuseIPDB's blacklist once a day and marks the listed IPs. The list is for your own use: AbuseIPDB forbids republishing it, and free plans can't be used commercially.

Reporting needs the key, and so does the blacklist unless you already download it yourself. Turn either on without one and the app refuses to start. For a blacklist you already pull, point **ABUSEIPDB_BLACKLIST_FILE** (under advanced) at it and add a path mapping for the file. That needs no key. The [AbuseIPDB page](https://geometrikks.dev/docs/features/abuseipdb/) has the details.

### 3. Get a free MaxMind GeoLite2 key

GeoMetrikks needs MaxMind's free GeoLite2 databases for GeoIP lookups:

1. Sign up at <https://www.maxmind.com/en/geolite2/signup>
2. Create a license key under your account
3. Set **MAXMINDDB_USER_ID** and **MAXMINDDB_LICENSE_KEY** on the `geometrikks` template

The template requires both. Without them GeoMetrikks would run in degraded mode, with no GeoIP lookups.

Two databases are downloaded into the *GeoIP Data* mount: City, which drives the map and geo analytics, and ASN, which records the network behind each request and fills the Top ASNs view. Set **GEOIP_ASN_ENABLED=false** to skip the second one.

### 4. Open the web UI

`http://<your-unraid-ip>:8000/` - log in with the admin credentials you set in step 2.

## Notes

- Full documentation: <https://geometrikks.dev/docs/>. Every environment variable is in the [configuration reference](https://geometrikks.dev/docs/reference/configuration/). Most of it is exposed as "advanced" settings on the `geometrikks` template - expand "Show more settings" when adding the container to see log parser tuning, log rotation, analytics retention, and map settings. Settings the template leaves out use the app's defaults, and you can add them with "Add another Path, Port, Variable".
- **LOGPARSER_IGNORE_IPS** is worth setting: give it your own public IP (or any CIDR) to drop that traffic entirely - no geo event, access log or debug row. LAN traffic is never ingested in the first place, so this is for your own WAN-side hits.
- Reaching the UI through a TLS reverse proxy? Set **APP_SESSION_SECURE=true**, and put your proxy's IP/CIDR in **APP_TRUSTED_PROXIES** (e.g. `172.17.0.0/16`) so client IPs are read from `X-Forwarded-For`. **APP_TRUSTED_PROXIES** has to cover the proxy that connects to the container, so if SWAG and GeoMetrikks share a custom Docker network, use that network's subnet. CDN ranges go next to it, not instead of it. Leave `APP_SESSION_SECURE` at `false` if you browse to `http://<unraid-ip>:8000` directly, or logins won't stick.
- Since GeoMetrikks 0.28.0, per-request HTTP log lines only reach the app log with **LOG_LEVEL=DEBUG**.
- GeoMetrikks 0.23.0 dropped **API_LOG_LEVEL**, **API_HOST**, **API_PORT**, **APP_NAME**, **APP_DESCRIPTION**, **GEOIP_VALIDATE_DB_PATH** and **GEOIP_VALIDATE_LOCALES**. The app ignores them now, so delete any an older container still has. If you set API_LOG_LEVEL, move the value to **LOG_LEVEL**.
- Every 12 hours the app asks api.github.com whether a newer release is out and shows it on *Settings > About*. The request carries nothing about your install. Set **APP_UPDATE_CHECK=false** (under advanced) to turn it off.
- **APP_PROXY_ADVISORY** puts a warning on *Settings > Status* when the traffic in a tailed file comes from CDN or private addresses, which means your proxy is logging the hop in front of it instead of the visitor. Set it to `false` if that's deliberate (Tailscale-only access, a CDN you front on purpose).
- **APP_MODE** is `full` here and should stay that way. `agent` turns the container headless: no UI, no API, just tail, geolocate and write into a shared database. It's for a second GeoMetrikks next to another proxy, feeding this one. Give each agent its own **APP_INSTANCE_NAME** so it gets its own row on *Settings > Agents*. Two unnamed agents both go by `agent` and overwrite each other's status.
- GeoMetrikks 0.21.0 renamed six variables. **LOGPARSER_HOST_NAME** is now **LOGPARSER_SERVER_NAME**, and the `MAP_HOME_*` variables are `MAP_SERVER_*`: **MAP_SERVER_LOCATIONS**, **MAP_SERVER_LATITUDE**, **MAP_SERVER_LONGITUDE**, **MAP_AUTO_DETECT_SERVER_LOCATION** and **MAP_SERVER_LOCATION_REFRESH_HOURS**. The old names work until 1.0, and *Settings > Status* tells you which ones a container still reads. If a container has an old and a new name set to different values, the app refuses to start. Copy the value you set into the new variable, then delete the old one.
- The template sets `--stop-timeout=20` so the app can finish flushing its ingestion batch on shutdown. Unraid's default of 10 seconds kills it mid-write.
- GeoMetrikks itself: <https://github.com/GilbN/geometrikks>
