# lanyard

Local server for Unity WebGL builds, on this PC and your network. It sends the headers that compressed and multithreaded builds need.

![The lanyard page listing five WebGL builds, with the files and headers of the selected one](docs/images/screenshot.png)

## Start

With [Node.js](https://nodejs.org) 22.12 or later, or [Bun](https://bun.sh):

```shell
npx lanyard-webgl Builds
```

`Builds` is one build or a folder of them. Then open http://localhost:8658.

To try a build on your phone, add `-H 0.0.0.0`. Everyone on your network can then read that folder, so do it only on a network you trust.

Phone limits and details: [`docs/usage.md`](docs/usage.md).

## Development

See [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md).

<sub>Not affiliated with Unity Technologies.</sub>
