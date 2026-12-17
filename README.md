# agent-skills

Portable [Agent Skills](https://agentskills.io/specification) for exposing Docker Compose services to a tailnet with [DockTail](https://docktail.org).

## Catalog

| Skill | Description |
|---|---|
| [`docktail-expose`](skills/docktail-expose/SKILL.md) | Expose Docker Compose services from the current directory as Tailscale Services by adding `docktail.*` labels. |
| [`docktail-install`](skills/docktail-install/SKILL.md) | Install and configure DockTail on a Docker Compose host (tags, tailnet policy, OAuth client, compose service). |

## Install

```sh
npx skills add naimhasim/agent-skills
npx skills add naimhasim/agent-skills --skill docktail-expose
```

Use the [`skills` CLI](https://www.skills.sh/docs/cli).

## Contributing

Add `skills/<name>/SKILL.md` following the [Agent Skills specification](https://agentskills.io/specification), then run `npx skills add ./ --list`.

## License

MIT — see [LICENSE](LICENSE).
