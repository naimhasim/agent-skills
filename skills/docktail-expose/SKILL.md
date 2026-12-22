---
name: docktail-expose
description: Run from a project directory to expose its Docker Compose services to the user's tailnet. Reads the compose file, proposes Tailscale Service names, asks the human to approve them, then adds the matching DockTail (docktail.*) labels. Use when the user asks to "expose", "tailscale", "docktail" or "put this app on my tailnet".
license: MIT
compatibility: Requires Docker and Docker Compose on the host, Tailscale on the tailnet, and DockTail for label-driven Tailscale Services.
---

# docktail-expose

Expose the Docker Compose services of the **current working directory** as native Tailscale Services using DockTail labels. The human approves every name before anything is written.

Reference: https://docktail.org/llms-full.txt (complete docs), https://docktail.org/docs/labels/ (labels), https://tailscale.com/docs/features/tailscale-services (Tailscale Services).

## Hard rules

1. **Never edit a file before the human approves the plan** (service names, ports, which services). Show the plan, ask, wait.
2. **Never enable Funnel** (`docktail.funnel.*`) unless the user explicitly asks for public internet access. Funnel makes a service reachable by anyone. If asked, repeat that it is public and confirm once more.
3. **Skip databases, caches and queues by default** (postgres, mysql, mariadb, mongo, redis, valkey, memcached, rabbitmq, kafka, etc). List them as "skipped" and let the user opt in. If opted in, use TCP.
4. **Do not add `ports:` just to make this work.** DockTail proxies directly to the container IP by default. Do not remove existing `ports:` either.
5. Make the **smallest possible diff**: only add `docktail.*` labels. Keep existing labels, comments, ordering and indentation style.
6. **Do not restart or recreate containers** or run `docker compose up` without being asked. Offer the command instead.
7. Never print or write Tailscale auth keys, OAuth secrets or API keys.
8. **Only DockTail labels.** Never run or suggest `tailscale serve`, `tailscale serve --service`, or `tailscale funnel` to expose anything. DockTail creates and updates the Service entries itself from the labels.

## Procedure

### 1. Discover
- Look in the current directory for `compose.yaml`, `compose.yml`, `docker-compose.yaml`, `docker-compose.yml`, and overrides (`*.override.yml`). If several exist, say which you will edit. Prefer the base file; ask if unclear. Do not walk into parent or sibling directories.
- If none exists, do not stop and do not create one silently. Follow "No compose file" below.
- Run `docker compose config --services` (or parse the YAML) to list services.
- Check whether DockTail is already running on this host: `docker ps --filter "ancestor=ghcr.io/marvinvr/docktail" --format '{{.Names}}'` and look for a `docktail` service in the compose files. Report the result. If it is missing, offer (do not force) to install it with the `docktail-install` skill; if that skill is unavailable, link https://docktail.org/docs/quick-start/.

### 2. Work out the container port for each service
Use the first match:
1. A port the user told you.
2. `expose:` entries.
3. The container side of `ports:` entries (`"8080:80"` means container port 80).
4. A well-known default for the image (nginx 80, grafana 3000, jellyfin 8096, home-assistant 8123, etc). Mark these as **guessed**.
5. Otherwise unknown. Ask the human; do not guess.

Also note: `network_mode: host` (DockTail cannot use container IPs; see edge cases), custom networks, services with `profiles:`, and services that already have `docktail.*` labels (leave those alone and report them).

### 3. Propose names
Default suggestion for each service, in this order: the compose service name; else the image name without registry and tag. Lowercase letters, digits and hyphens only. Strip generic suffixes like `-app`, `-server` only if the result is still clear. If the project has one obvious web app, consider the project directory name for it.

Check for clashes: within this project, and against Tailscale Services the user already has if the `tailscale` CLI is available (`tailscale status --json` does not list services, so otherwise just say "I could not check the admin console for existing names").

### 4. Ask for approval
Present one table, then ask the human to approve or edit. Use your question tool if you have one; otherwise ask in plain text and wait for the reply. Example:

| Compose service | Proposed name | Port | Protocol | Notes |
|---|---|---|---|---|
| web | myapp | 3000 | https (443) | port guessed from image |
| api | myapp-api | 8000 | https (443) | |
| db | skipped | 5432 | tcp | database, opt in to expose |

Ask for: (a) name approval or edits per row, (b) which rows to include, (c) HTTPS (default, port 443 with automatic certificate) or plain HTTP. If the user is unsure, recommend HTTPS for web apps.

### 5. Write the labels
For each approved service, add labels in the same style the file already uses (list form `- "key=value"` or map form `key: value`).

Web app over HTTPS (default):
```yaml
labels:
  - "docktail.service.enable=true"
  - "docktail.service.name=myapp"
  - "docktail.service.port=3000"
  - "docktail.service.service-port=443"
```
Plain HTTP: omit `service-port` (it defaults to 80).

TCP service (e.g. a database the user opted in, SSH):
```yaml
  - "docktail.service.enable=true"
  - "docktail.service.name=db"
  - "docktail.service.port=5432"
  - "docktail.service.protocol=tcp"
  - "docktail.service.service-port=5432"
```

Optional labels, add only when needed:
- `docktail.service.path=/api` (HTTP(S) only, must start with `/`).
- `docktail.service.description=...` (shown in the Tailscale admin console; needs API credentials).
- `docktail.service.proxy-protocol=2` (only TCP, and only if the backend understands PROXY protocol; it breaks Postgres/Redis, so do not add by default).
- `docktail.tags=tag:xyz` (default is `tag:container`; only change if the user says so).
- `docktail.service.network=<name>` if the container is on several networks and the right one is not obvious.

One container exposing several services: use numbered labels. Each index needs its own `name` and `port`.
```yaml
  - "docktail.service.enable=true"
  - "docktail.service.name=qbittorrent"
  - "docktail.service.port=8000"
  - "docktail.service.1.name=bitmagnet"
  - "docktail.service.1.port=8001"
```

Rules DockTail enforces (avoid generating invalid labels):
- A service name plus `service-port` pair can be claimed by only one container per host. Several containers may share a name if their `service-port` differs.
- `path` is invalid for TCP. `proxy-protocol` is invalid for HTTP/HTTPS. `http-redirect=true` is invalid unless the service is HTTPS and not on port 80.

### 6. Validate and show the result
- Run `docker compose config -q` (or `docker compose -f <file> config -q`) to confirm the file is still valid. If it fails, fix or revert your edit.
- Show the diff (`git diff` if in a git repo, otherwise a summary of added lines).
- Print the URL each service will get: `https://<name>.<tailnet>.ts.net` (use the tailnet name from `tailscale status --json | jq -r .MagicDNSSuffix` if available, otherwise write `<tailnet>.ts.net`).
- After applying, verify the HTTPS preview with `curl -sS -o /dev/null -D - --max-time 20 https://<name>.<tailnet>.ts.net` (completes the TLS handshake and prints response headers).
- Offer the apply command: `docker compose up -d <services>`. Run it only if the user says yes.

### 7. Tell the human what is still on their side
Be brief. Only list what applies:
- The host must be tagged and running Tailscale 1.86.0 or later (a user-authenticated device cannot be a Service host).
- DockTail creates and updates the Service entry in the admin console (Services page) from the labels when it has OAuth or API credentials (see https://docktail.org/docs/tailscale-admin/). Without credentials, the Service must be defined there by hand.
- An admin must approve the new service host in the Tailscale admin console (Services page), unless `autoApprovers` already covers it.
- Access to the service needs a grant or ACL rule that targets `svc:<name>`.
- HTTPS redirect on port 80 needs the Service definition to allow `tcp:80`. DockTail adds it automatically only when it has API/OAuth credentials; otherwise add `tcp:80` in the admin console.
- Plain HTTP or custom `service-port` values must also be allowed in the Service definition.

## No compose file
Tell the user no compose file was found, then look for what the project does have, in this order. Present what you found and ask which path they want before changing anything.

**A. Dockerfile, `docker run` in a README/Makefile/script, or a running container for this project**
- Find the image or build, the container port (`EXPOSE`, `-p host:container`, README), and env/volumes already used.
- Labels cannot be added to a container that is already running; it must be recreated. Say so.
- Offer, and let the user pick:
  1. Generate a minimal `compose.yaml` for the app (ask before writing; do not add anything that is not in the existing run command), then continue with the normal procedure from step 3.
  2. Give the `docker run` command with `--label` flags added, for example `--label docktail.service.enable=true --label docktail.service.name=myapp --label docktail.service.port=3000 --label docktail.service.service-port=443`. Do not run it unless asked.
- DockTail still needs to be running on the host (step 1 check applies).

**B. No Docker at all, just a local process (dev server, script, native service)**
DockTail only exposes Docker containers, so it cannot expose this directly. Do not use the `tailscale serve` or `tailscale funnel` CLI as a workaround. Tell the user, then offer:
1. Containerize it: with approval, generate a `Dockerfile` and `compose.yaml` for the app (use the project's own runtime and its install and start commands; do not invent dependencies), then continue with the normal procedure from step 3.
2. Stop here and leave the app as it is.
Find the port the same way as step 2 (ask, or check framework config and scripts) so the compose file and labels are correct.

**C. Nothing recognizable**
Say so and ask what they want to expose and on which port. Do not guess.

## Edge cases
- **`network_mode: host`**: there is no container IP. Set `docktail.service.direct=false` and make sure the app's port is published on the host. Tell the user.
- **Rootless Docker, or host tailscaled cannot reach container IPs**: set `docktail.service.direct=false` and publish the port. Tell the user why.
- **Backend already speaks HTTPS** (container port 443): DockTail defaults the backend protocol to https. Only set `docktail.service.protocol=https` explicitly if the app uses HTTPS on another port.
- **App rejects proxied requests (400/403)**: apps such as Home Assistant need their trusted proxy settings configured. Mention it instead of editing app config silently.
- **Already labeled**: show existing `docktail.*` labels and ask before changing any value.
- **Profiles**: labels on a service in a profile only take effect when that profile runs. Mention it.
- **Compose `extends` or multiple files**: put labels in the file that defines the service, and say which file you changed.

## Final message
Keep it short: which services were labeled with which names, what was skipped, the apply command, and the admin steps that remain. No recap of every step.
