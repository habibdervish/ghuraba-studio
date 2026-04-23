# ghuraba-wasm

Shared video editor logic compiled to WebAssembly. Used by the [Ghuraba Studio](https://github.com/ghuraba-studio/ghuraba-studio) web app.

## Install

```bash
npm install ghuraba-wasm
```

## Usage

```ts
import { formatTimecode, mediaTimeFromSeconds } from "ghuraba-wasm";

const ticks = mediaTimeFromSeconds(1.5);
const label = formatTimecode({ ticks });
```

All exports are documented in the [TypeScript definitions](./ghuraba_wasm.d.ts).

## Source

Functions are implemented in Rust under [`rust/crates/`](../crates/). This package is the compiled WebAssembly output — do not edit it directly.

## Local development

The web app depends on the published `ghuraba-wasm` package by default. If you are editing the WASM source in this repo and want `apps/web` to use your local build instead:

```bash
# From the repo root
bun run build:wasm

cd rust/wasm/pkg
bun link

cd ../../../apps/web
bun link ghuraba-wasm
```

While you work, rebuild on changes from the repo root:

```bash
bun dev:wasm
```