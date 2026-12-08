# OCaml benchmark variants

## Problem

The benchmark needs two independent OCaml comparisons: compiler output with
Flambda enabled, and servers that process work on several cores. Flambda changes
the compiler ABI, while multicore changes process affinity and runtime setup.
The existing harness gave every server one CPU and did not record which CPUs
each result used.

## Usage

Flambda and multicore entries remain ordinary server names:

```sh
python3 bench.py --servers httpcats,httpcats-flambda,httpcats-multicore
```

A multicore manifest entry declares its `cpu_count`. The harness records the
exact `server_cpus` list in its result and sets `BSER_CPU_COUNT` for the server.
The report hides results with more than one server CPU until the reader enables
**show multicore**.

## Design

- `servers.json` stays flat. Missing `cpu_count` means one CPU.
- `resolve_cpu_sets` reserves one stable server pool sized for the largest
  selected entry. Load CPUs are outside that pool for every row.
- Each Flambda variant is a standalone Dune project with
  `ocaml-option-flambda`, so its compiler and full dependency graph share one
  ABI.
- Multicore variants use supported domain interfaces: Miou multi-accept loops
  for httpcats and Vif, and Eio `additional_domains` for Cohttp and httpun.
- Old result files remain readable. The report falls back to
  `config.server_cpu` when a row has no `server_cpus` field.

## Why this design

The report uses only the length of a row's CPU list to decide whether the row is
multicore. All rows reserve the same server pool, so the load generator runs on
the same CPUs for every row.

We rejected explicit `flambda` and `multicore` booleans, nested project schemas,
and a new configuration module. The lock dependency and measured CPU list
already record those facts.

## Tradeoffs

- Projects and locks are duplicated so that each compiler comparison is ABI-safe.
- Each multicore entry sets its own CPU count, which keeps scaling points stable
  and reproducible.
- Locking and building take longer because variants cannot share incompatible
  OCaml artifacts.
- No entry combines Flambda with multicore.

## Sources

- [OCaml 5.5 Flambda](https://ocaml.org/manual/5.5/flambda.html)
- [Dune package management](https://dune.readthedocs.io/en/stable/tutorials/dune-package-management/setup.html)
- [httpcats multicore benchmark](https://github.com/robur-coop/httpcats/blob/v0.3.1/bench/smiou.ml)
- [Eio multi-domain servers](https://github.com/ocaml-multicore/eio/blob/v1.5/lib_eio/net.mli#L409-L440)
