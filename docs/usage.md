# Usage

`npx lanyard-webgl --help` lists the options. To keep the `lanyard` command: `npm install -g lanyard-webgl`.

## Network

- lanyard is a development server, with no authentication and no HTTPS. Do not put it on the internet.
- By default only this PC can reach it.
- With `-H 0.0.0.0`, everyone on your network can open every build and read the other files in the served folder. There are no private links.
- With `-H 0.0.0.0`, a terminal also shows a QR code of the network address, and prints a line such as `192.168.1.57 connected` when a device first asks for something. No line means the request did not arrive: check the network and the firewall.
- Over plain HTTP, other devices may refuse Brotli builds, and multithreaded builds run only on this PC.
- Other devices see the served folder's name, not its full path.

## Service workers

lanyard replaces every service worker with one that removes itself, so you always see what is on disk. A build's offline mode does not run.

It also clears the page's Cache API stores, except Unity's data cache (`UnityCache`). Code that waits for `navigator.serviceWorker.ready` may wait forever.

## Files

- Files and folders whose name starts with a dot are never served.
- `node_modules`, `Library`, `Temp` and `Obj` are served only inside a build.

## Startup

- A busy port moves to the next one.
- `ENABLE_CORS` and `ENABLE_WASM_MULTITHREADING` take `true` or `false`; any other value is an error.
- A wrong option or a missing folder exits with code 1.
