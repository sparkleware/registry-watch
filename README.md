# Sparkleware Registry Watch ✦

An Aeon skill pack that prints a daily digest of new packs added to the [Sparkleware](https://github.com/sparkleware/sparkleware) registry — so you discover community skills without having to manually check the site.

## What's in the pack

| Skill | What it does |
|---|---|
| `new-packs-digest` | Fetches the Sparkleware registry, compares against the last-seen snapshot in `memory/`, and prints a holographic digest of any packs added in the interval. |

## Install

```bash
./install-skill-pack sparkleware/registry-watch
```

By default the skill is scheduled at `0 12 * * *` (noon UTC daily). Change it in your Aeon config after install.

## License

MIT — see [LICENSE](./LICENSE).
