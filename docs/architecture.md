# How vram-pool works

vram-pool is one OpenAI-compatible endpoint on `127.0.0.1` that sends each request to whichever machine in your fleet already serves the model, and loads the model into a swap slot when none does.

![vram-pool architecture](architecture.svg)

The diagram is generated with [Archify](https://github.com/tt-a1i/archify) from [architecture.archify.json](architecture.archify.json). Every box cites the source lines it describes, pinned to one commit.

## 1. A client asks for a model

Any OpenAI client posts to `/v1/chat/completions`, `/v1/completions` or `/v1/embeddings` on `127.0.0.1:8100`. `model` is a model id, an alias from the config, or `auto`. The pool refuses to bind anything but loopback.

Source: `src/api.rs` (routes), `src/main.rs` (bind), `src/config.rs`.

## 2. The router ranks backends

The router keeps only backends that are up, list the requested model and whose circuit breaker is not open. It orders them by in-flight requests, latency and tokens per second.

Source: `src/route.rs`.

## 3. The proxy streams the reply

The first candidate gets the request. The reply streams back unbuffered. A backend that fails before the first byte is replaced by the next candidate, up to 3 tries. Every reply carries `x-vram-pool-device`, `x-vram-pool-backend` and `x-vram-pool-attempts`.

Source: `src/proxy.rs`.

## 4. Breakers and probes keep the list honest

Each backend has a circuit breaker that opens after repeated failures and half-opens later. Two timer loops probe health and free memory: `nvidia-smi` on NVIDIA hosts, `sysctl` and `memory_pressure` over SSH on Macs, a fixed figure for clusters.

Source: `src/breaker.rs`, `src/probe.rs`.

## 5. Missing model: one swap

When no backend lists the model and it fits a device, the proxy asks Fleet Studio to load it into the one swap slot. That is the only write the pool makes.

Source: `src/swap.rs`, `src/fleet.rs`.

## Same picture as text

```mermaid
flowchart LR
  C[Client] -->|OpenAI API| P[vram-pool 127.0.0.1:8100]
  P --> R[Router: rank by in-flight, latency, tok/s]
  R --> X[Streaming proxy, 3 tries]
  X --> B1[GPU desktop: llama-server]
  X --> B2[Mac: llama-server]
  X --> B3[GB10 cluster: OpenAI endpoint]
  P -. health, free memory .-> B1 & B2 & B3
  X -->|model missing, fits| F[Fleet Studio: load into swap slot]
```
