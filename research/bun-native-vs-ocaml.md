# Bun's static-route optimization versus OCaml native code

> Historical result: this note explains the `bun-native` static-route benchmark
> published on 2026-08-26. The active benchmark now uses `bun-fetch-native`,
> which creates a response for each call to its `fetch` handler. In the run
> published on 2026-12-07, Bun is faster than some OCaml libraries, but not all:
> `ache-eio` is faster than every Bun server. See
> [Current result](#current-result).

## Question

Why did the original `bun-native` benchmark beat OCaml code compiled to native
machine code? What happens when the benchmark bypasses Bun's static-route
optimization?

## Short answer

Bun is faster than some OCaml libraries, not faster than OCaml in general. It won
the original benchmark because its static route does less work per request. That
benchmark compares two complete HTTP paths, not an interpreter with machine code.

OCaml compiles `httpaf-flambda` ahead of time to native machine code. Bun
transpiles the TypeScript and runs JavaScript with JavaScriptCore, which can
interpret bytecode or compile hot code to machine code with a just-in-time
(JIT) compiler. But almost no application JavaScript runs for a successful
request in this test. `bun-native` gives `Bun.serve` one prebuilt
`Response` as an exact static route. Bun can serve that cached response through
its native HTTP fast path without calling a JavaScript route handler or
allocating another response for each request.

A controlled follow-up measured the effect of the static route. Replacing it
with a `fetch` callback and creating a `Response` for each request reduced Bun
throughput by 34.3%. Bun still led `httpaf-flambda` by 7.4% in the same run, but
no longer leads it in the current result.

## Current result

The run published on 2026-12-07 used `wrk` for 30 seconds with 64 connections
and a 5-second warmup. Each server below used one CPU. `ache` is pinned at
commit `24c8dfa`.

| Server | Requests/s | Versus `bun-fetch-native` | Average latency | p99 latency | Peak RSS |
| --- | ---: | ---: | ---: | ---: | ---: |
| `ache-eio-flambda` | 174,566 | +20.5% | 0.371 ms | 0.472 ms | 14.2 MB |
| `ache-eio` | 169,705 | +17.1% | 0.376 ms | 0.463 ms | 13.4 MB |
| `elysia-bun` | 154,563 | +6.7% | 0.416 ms | 0.611 ms | 55.3 MB |
| `ache-lwt-flambda` | 153,552 | +6.0% | 0.416 ms | 0.538 ms | 12.9 MB |
| `httpaf-flambda` | 151,902 | +4.8% | 0.421 ms | 0.556 ms | 12.8 MB |
| `ache-lwt` | 149,106 | +2.9% | 0.428 ms | 0.549 ms | 11.5 MB |
| `bun-fetch-native` | 144,894 | | 0.482 ms | 0.611 ms | 40.9 MB |
| `ache-miou-flambda` | 144,733 | -0.1% | 0.450 ms | 0.514 ms | 15.2 MB |
| `ache-miou` | 136,066 | -6.1% | 0.469 ms | 0.539 ms | 14.7 MB |

`bun-fetch-native` is faster than the one-CPU servers for Cohttp, Opium, httpun,
httpcats, Vif, Dream, tiny_httpd, and Trail, and faster than `httpaf` without
Flambda.

This run does not include the `bun-native` static route, so it does not show
whether `ache` is faster than that route. It is one run, so small differences may
not be stable.

Source: [`docs/results.json`](../docs/results.json).

## Original result

The published run used `wrk` for 30 seconds with 64 connections and a 5-second
warmup. Each result below used one server CPU and about 100% of one core. The
load generator used separate CPUs.

| Server | Execution path | Requests/s | Average latency | p99 latency | Peak RSS |
| --- | --- | ---: | ---: | ---: | ---: |
| `bun-native` | Bun 1.4.0, exact static `Bun.serve` route | 170,303 | 0.374 ms | 0.633 ms | 20.4 MB |
| `httpaf-flambda` | OCaml 5.5.0 native code, Flambda, `http/af` and Lwt | 130,931 | 0.489 ms | 0.698 ms | 12.1 MB |
| `node-http-scriptc` | TypeScript compiled ahead of time through LLVM, native `node:http` stack | 117,775 | 0.542 ms | 0.747 ms | 4.5 MB |

Against `httpaf-flambda`, `bun-native` processed 30.1% more requests per second,
with 23.7% lower average latency and 9.3% lower p99 latency. Bun used about 69%
more peak memory. Both completed with no errors.

`node-http-scriptc` compiles TypeScript to a native executable without a
JavaScript engine, but Bun still processed 44.6% more requests per second. The
APIs and HTTP stacks differ, so this is not a compiler-only comparison. It does
show that ahead-of-time machine code alone does not make an HTTP server faster.

Source: `results/2026-08-26T12-39-22Z/results.md` and
`results/2026-08-26T12-39-22Z/results.json`.

## Result after bypassing the static route

The active `bun-fetch-native` server does not define `routes`. It invokes a
JavaScript `fetch` callback and creates a response for each request:

```ts
Bun.serve({
  fetch: () => new Response(body, { headers }),
});
```

Source:
[`servers/bun-fetch-native/src/index.ts`](../servers/bun-fetch-native/src/index.ts).

### A shared response does not work with `fetch`

The first attempt used `fetch: () => response`, where `response` was created
once at startup. Bun sent the first response, then rejected later uses because
a response body is single-use. A 3-second run produced 560,822 responses, and
all 560,822 were non-2xx responses. Bun logged:

```text
TypeError: Response body already used. A Response body can only be sent once;
create a new Response for each request.
```

These numbers are not valid benchmark data. The follow-up below creates a new
`Response` for each request.

### Controlled result

The static and fetch variants ran five minutes apart on the same machine. Both
used Bun 1.4.0, one server CPU, the same load CPUs, `wrk`, 30 seconds, 64
connections, four threads, and a 5-second warmup. The static control used
commit `c5f15af`. The fetch variant used the active server from commit
`8bd6f11`.

| Server | Request path | Requests/s | Average latency | p99 latency | Peak RSS |
| --- | --- | ---: | ---: | ---: | ---: |
| `bun-native` | Static route with a cached `Response` | 374,241 | 0.207 ms | 0.318 ms | 23.6 MB |
| `bun-fetch-native` | `fetch` callback with a new `Response` | 246,067 | 0.261 ms | 0.426 ms | 40.4 MB |
| `httpaf-flambda` | OCaml native code, `http/af` and Lwt | 229,205 | 0.280 ms | 0.450 ms | 12.0 MB |

Bypassing the static route reduced Bun throughput by 34.3%. The static route
processed 52.1% more requests per second than the fetch handler. The fetch
handler also had 26.0% higher average latency, 34.0% higher p99 latency, and
71.4% higher peak memory.

`bun-fetch-native` and `httpaf-flambda` ran together. Bun processed 7.4% more
requests per second, with 6.8% lower average latency and 5.3% lower p99 latency.
Bun used 3.4 times as much peak memory.

Run the active comparison with:

```sh
python3 bench.py --servers bun-fetch-native,httpaf-flambda \
  --duration 30 --warmup 5 --connections 64 --threads 4
```

The original published run used load CPUs 10 through 13. This controlled run
used load CPUs 1 through 4. Do not compare their absolute request rates. Compare
the static and fetch variants only within the controlled run, where both used
the same CPU set.

## Why Bun has the shorter path

### 1. The benchmark uses Bun's static-response fast path

`servers/bun-native/src/index.ts` creates the body, headers, and `Response` once
at startup. It then registers that object directly for `GET /`:

```ts
const response = new Response(body, { headers });

Bun.serve({
  routes: {
    "/": {
      GET: response,
    },
  },
});
```

Bun 1.4.0 documents this form as a static response. Bun caches the response for
the server's lifetime and optimizes it for zero-allocation dispatch. Its router
builds on uWebSockets' tree-based router. A successful request calls neither the
fallback `fetch` function nor an application route function.

Source: [`servers/bun-native/src/index.ts` at the measured revision](https://github.com/davesnx/bser/blob/c5f15af/servers/bun-native/src/index.ts) and
[Bun 1.4.0 routing documentation](https://github.com/oven-sh/bun/blob/bun-v1.4.0/docs/runtime/http/routing.mdx#static-responses).

### 2. The OCaml path creates and dispatches a response for each request

`servers/httpaf-flambda/main.ml` uses a normal `http/af` request handler. For
each request, the stack parses and dispatches through `http/af` and Lwt, calls
the OCaml handler, creates a response value, and sends the string body:

```ocaml
let request_handler (_ : Unix.sockaddr) reqd =
  Reqd.respond_with_string reqd (Response.create ~headers `OK) text
```

The body and headers are shared, but `Response.create` remains in the per-request
handler. Flambda can inline and simplify OCaml code across modules, but it does
not remove the work that `http/af` and Lwt require.

Source: [`servers/httpaf-flambda/main.ml`](../servers/httpaf-flambda/main.ml) and
the [OCaml 5.5 Flambda manual](https://ocaml.org/manual/5.5/flambda.html).

### 3. Bun is not interpreter-only

Bun uses JavaScriptCore. JavaScriptCore first produces bytecode, then executes
that bytecode with an interpreter or a JIT compiler. The JIT can turn hot code
into architecture-specific machine code at runtime.

That distinction matters less than it seems in the original static-route
benchmark. The TypeScript setup code runs at startup, while Bun's native server,
router, HTTP parser, and cached-response path do most of the repeated request
work. The fetch experiment adds a JavaScript callback and
per-request response creation, but Bun's native HTTP stack still handles the
network and protocol work.

Source: [Bun runtime documentation](https://bun.sh/docs/runtime) and
[Bun bytecode documentation](https://bun.sh/docs/bundler/bytecode#what-is-bytecode).

### 4. Native code does not remove framework costs

OCaml's `ocamlopt` produces standalone native executables. That removes a
bytecode interpreter from the OCaml path, but request speed still depends on:

- HTTP parsing and serialization
- event-loop and scheduler work
- callback and abstraction boundaries
- allocation and garbage collection
- buffer management and system calls
- special handling for known routes and known responses

For a 13-byte constant body, these costs outweigh the application code. Bun has
a special case for this workload. `http/af` exposes a general request API.

Source: [OCaml 5.5 native-code compilation](https://ocaml.org/manual/5.5/native.html).

## What Flambda changed

The same run measured plain `httpaf` at 125,788 requests/s and
`httpaf-flambda` at 130,931 requests/s. Flambda improved throughput by 4.1%.
That gain is much smaller than Bun's 30.1% lead over the Flambda build, which
suggests that the HTTP path and static-response optimization matter more here
than Flambda.

One run cannot establish a stable Flambda effect. Repeat the benchmark several
times and compare medians before treating 4.1% as a general result.

## Multicore result

The fastest OCaml result in the full table was `cohttp-eio-multicore` at 401,569
requests/s. It used four server CPUs and about 369% CPU, so it is not a direct
comparison with the one-CPU Bun result. It shows that OCaml on four cores can
exceed the total throughput of Bun on one. The one-core comparison
uses `httpaf-flambda` because it keeps CPU allocation equal.

## What the benchmark shows

- Bun is faster than some OCaml libraries, but not all. In the current run,
  `ache-eio` processed 17.1% more requests per second than `bun-fetch-native`.
- In the original run, Bun's static `Bun.serve` route was faster than every
  one-core OCaml stack.
- Bypassing the static route reduced Bun throughput by 34.3% in the controlled
  follow-up.
- Without that optimization, Bun led `httpaf-flambda` by 7.4% in the controlled
  follow-up. In the current run, `httpaf-flambda` leads by 4.8%.
- Ahead-of-time native compilation does not guarantee the fastest complete
  request path.
- A native fast path for one case can matter more than the source language.
- These results apply to a fixed in-memory response. They do not predict results
  for database access, JSON processing, application routing, streaming, or
  CPU-heavy work.

## Follow-up tests

To strengthen the result, run these comparisons on one CPU:

1. Repeat the static and fetch variants in alternating order, then compare their
   medians. One pair of runs cannot establish a stable percentage.
2. Add an OCaml server with a lower-level fixed-response path that avoids Lwt
   and minimizes per-request construction.
3. Compare medians and inspect allocations, CPU profiles, and system-call
   counts. Requests per second alone cannot identify which layer costs time.
