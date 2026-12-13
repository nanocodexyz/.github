<p align="center">
  <img src="./logo.png" alt="nanocode" width="100%" />
</p>

**Nanocode** is a frontier harness for durable agents. Install one binary (`nc`) to run Codex, Claude, Antigravity, and Pi with your existing ChatGPT, Claude, or Google subscriptions (or API keys and Tempo Machine Payments), or embed the exact same Rust/WebAssembly harness in Cloudflare Workers, Vercel Functions, servers, macOS/iOS apps, or C hosts.

```sh
curl -fsSL https://nanocode.xyz/install | sh
nc
```

No Rust required to use it:

- **One harness of harnesses.** Native backends for Codex, Claude, Antigravity, and Pi over one durable runtime. Use your existing subscriptions, API keys, or [MPP](https://mpp.dev), and switch harnesses or models mid-thread.
- **GateLog durability.** Every turn commits one compressed row to SQLite, Postgres, or Cloudflare Durable Objects so sessions survive crashes, restarts, and deploys with flat storage and fast cold resume through 6,400+ turns.
- **Code Mode and subagents.** Compose tools, parallel `Promise.all` fan-out, and durable cross-model subagent swarms inside one embedded JavaScript cell so only the reduced answer enters context.
- **Lazy sandboxes.** Runs shell (`rg`, `jq`, `awk`, `sed`, `git`), JS, and Python in-process over a database-backed virtual filesystem compiled to WebAssembly; boots a container or wakes a remote Hand only when a turn needs one.
- **Hands protocol and browser pairing.** Pair a browser tab (`nanocode --tab`) or any laptop, build box, or GPU machine behind NAT/firewalls (`nanocode hand`) over outbound WebSocket with zero open ports and no VPN required.
- **Built for Machine Payments.** Native HTTP `402` via [MPP](https://mpp.dev) on [Tempo](https://tempo.xyz) under strict spend caps, with zero wallet keys inside tools or sandboxes.

## Repositories

| Repository | What it is |
| --- | --- |
| [nanocode](https://github.com/nanocodexyz/nanocode) | Core durable agent harness and `nc` CLI in Rust |
| [nanocode-ts](https://github.com/nanocodexyz/nanocode-ts) | TypeScript / WebAssembly runtime for Cloudflare Workers, Vercel, Node, and browsers |
| [nanocode-swift](https://github.com/nanocodexyz/nanocode-swift) | Native macOS and iOS harness (XCFramework, Swift package, AppKit/UIKit views) |
| [libnanocode](https://github.com/nanocodexyz/libnanocode) | C library for embedding Nanocode in game engines and native hosts |
| [durable-cloudflare](https://github.com/nanocodexyz/durable-cloudflare) | Durable Nanocode agents on Cloudflare Workers + Durable Objects ([live demo](https://nanocode.xyz/cloudflare)) |
| [durable-vercel](https://github.com/nanocodexyz/durable-vercel) | Durable Nanocode agents on Vercel Workflows ([live demo](https://nanocode.xyz/vercel)) |
| [nanocloud](https://github.com/nanocodexyz/nanocloud) | Horizontally scalable Rust cloud deployment on Postgres 19 and Kubernetes |
| [nanocode-durability-bench](https://github.com/nanocodexyz/nanocode-durability-bench) | Durability benchmarks across SQLite, Postgres, Durable Objects, and agent harnesses |
| [nanocode-eval-results](https://github.com/nanocodexyz/nanocode-eval-results) | Raw Terminal Bench 4.1 evaluation data and verification scripts |
| [nanoeval](https://github.com/nanocodexyz/nanoeval) | Reproducible evaluation runner for coding agent harnesses |
| [nanoevolve](https://github.com/nanocodexyz/nanoevolve) | Autonomous evolutionary optimization for harnesses, prompts, and tools |
| [nanorust](https://github.com/nanocodexyz/nanorust) | Hosted Rust compiler without LLVM and shared content-addressed build cache |
| [nanoversion](https://github.com/nanocodexyz/nanoversion) | Server-native version control over object storage for agent swarms |

Read the [docs](https://nanocode.xyz/docs/introduction/getting-started) and [experiments](https://nanocode.xyz/experiments). Built by [Tempo](https://tempo.xyz), [Paradigm](https://github.com/paradigmxyz), and the open-source community.
