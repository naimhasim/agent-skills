---
name: docktail-install
description: Install, set up and configure DockTail on a Docker Compose host so Docker containers can be exposed as native Tailscale Services. Checks Docker and Tailscale state, tags the host, sets up the tailnet policy and OAuth client, and adds the docktail service to the compose file. Use when the user asks to install DockTail, set up DockTail, expose a host to the tailnet with DockTail, or configure DockTail.
license: MIT
compatibility: Requires Docker and Docker Compose on the host, Tailscale 1.86.0+ on the tailnet, and DockTail (ghcr.io/marvinvr/docktail).
---

# docktail-install

Set up DockTail on the **current host** so its Docker Compose services can later be exposed as native Tailscale Services. The human approves every change before anything is written.

Reference: https://docktail.org/docs/quick-start/ (quick start), https://docktail.org/docs/tailscale-admin/ (policy and OAuth), https://docktail.org/docs/installation/ (sidecar), https://docktail.org/docs/security/ (hardening).

## Hard rules

1. **Never edit a compose file or tailnet policy before the human approves** the plan. Show it, ask, wait.
2. **Never write OAuth secrets, API keys or auth keys yourself.** Tell the user where they go (env vars or secrets) and stop.
3. **Do not use `tailscale serve` or `tailscale funnel`** to expose anything. DockTail creates and updates the Service entries itself from the labels.
4. **Do not restart or recreate containers** or run `docker compose up` without being asked. Offer the command instead.
5. **The Docker socket mount is powerful** (root-equivalent on the host). Say so and link https://docktail.org/docs/security/ for hardening.
6. **Only change the smallest possible diff** when adding the `docktail` service. Keep existing labels, comments, ordering and indentation style.
7. **A user-authenticated device cannot be a Service host.** The host needs Tailscale 1.86.0+ and must be tagged.

## Procedure

### 1. Check host state
- Run `docker version` and `docker compose version` to confirm Docker and Compose are installed and the daemon is reachable. If not, stop and report.
- Run `tailscale version` and confirm it is 1.86.0 or later. If the CLI is missing or the host is not on the tailnet, tell the user what is missing and stop.
- Check for DockTail already installed: `docker ps --filter "ancestor=ghcr.io/marvinvr/docktail" --format '{{.Names}}'` and look for a `docktail` service in the compose files in the current directory. If it is already running, say so and skip to the remaining admin steps.
- Report results to the user, then continue.

### 2. Choose tags
Before adding the service, the host must be on the tailnet and tagged `<HOST_TAG>` (e.g. `tag:server` in the DockTail docs), and services are tagged `<SERVICE_TAG>` (default `tag:container`). The tailnet policy must list the tags and auto-approve container services (see https://docktail.org/docs/quick-start/#before-you-start and https://docktail.org/docs/tailscale-admin/#acl-configuration).

- **Look at the policy first, or ask the user.** Check `tagOwners` and `autoApprovers.services` in the tailnet policy file. `<HOST_TAG>` is the tag allowed to advertise `<SERVICE_TAG>` services. If a policy already covers `tag:container`, keep it; do not rewrite it. If no policy exists, the example below (`tag:server` host, `tag:container` service) works. Ask the user to confirm the tags before changing anything.
- **Host tagged and on the tailnet**: `sudo tailscale up --advertise-tags=<HOST_TAG> --reset`. On macOS and Windows use the Tailscale sidecar instead (https://docktail.org/docs/installation/#tailscale-sidecar).
- **Tailnet policy**: the JSON below is an example — adapt the names to the user's policy:

````json
{
  "tagOwners": {
    "tag:server": ["autogroup:admin"],
    "tag:container": ["tag:server"]
  },
  "autoApprovers": {
    "services": {
      "tag:container": ["tag:server"]
    }
  }
}
````

### 3. Credentials (recommended)
- A Tailscale OAuth client scoped to `<HOST_TAG>` with **Services: Write** and **Devices: Core: Write** (see https://docktail.org/docs/tailscale-admin/#oauth-credentials). With credentials, DockTail creates and updates the Service entries in the admin console from the labels.
- Without credentials, each Service must be defined in the admin console by hand, and its definition must allow `tcp:80` so HTTPS redirects work.
- Tell the user which env vars or secret files the credentials go in (e.g. `TS_OAUTH_CLIENT_ID` / `TS_OAUTH_CLIENT_SECRET`, or the API key variable the Docs list). Do not write the values.

### 4. Add the DockTail service
Ask which compose file to edit, then add this service:

```yaml
  docktail:
    image: ghcr.io/marvinvr/docktail:latest
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /var/run/tailscale:/var/run/tailscale
```

- Labels default to `docktail.tags=tag:container`. If the user's `<SERVICE_TAG>` differs, tell the user to set `docktail.tags=tag:<SERVICE_TAG>` on each exposed service — ask first; otherwise keep the default.
- Validate with `docker compose config -q`, then show the diff. Use `sudo` for Docker commands if the user's Docker requires it.
- Offer the apply command: `docker compose up -d docktail`. Run it only if the user says yes.

Exposing individual services after install is done with the `docktail-expose` skill.

## Final message
Keep it short: what was done, the admin console steps that remain (approve the service host unless `autoApprovers` covers it, add a grant or ACL rule targeting `svc:<name>`, and allow `tcp:80` on the Service definition for the HTTPS redirect), and offer the `docker compose up -d docktail` apply command only if the user says yes. No recap of every step.
