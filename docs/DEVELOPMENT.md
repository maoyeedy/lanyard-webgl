# Development

```shell
bun install --frozen-lockfile
bun run dev
bun run check
```

`bun run check` is the full gate.

The page is written in Svelte 5 in `src/ui/`. `bun run build:ui` regenerates the files generated from it.

[`roadmap.md`](roadmap.md) explains why lanyard is built the way it is.
