As of v1.0.1

**Typify** declares line-oriented languages, checks their programs, emits constrained grammars, and builds their meanings as structured data.

- Website: [typify.science](https://typify.science)
- Repository: [CMZN-Consulting/typify](https://github.com/CMZN-Consulting/typify)
- Shipped Binaries: [GitHub Releases](https://github.com/CMZN-Consulting/typify/releases) · [GitHub Packages (`ghcr.io`)](https://github.com/orgs/CMZN-Consulting/packages?repo_name=typify)

## Getting started

- [Install](Install) — standalone native archives, OCI packages, Sigstore build-provenance attestations, and manifest verification
- [Examples](Examples) — complete worked languages and programs
- [Command line](Command-line) — `check`, `ask`, `emit`, exit statuses, and `--json` output

## Language reference

- [Language](Language) — lines, `#lang typify`, declaration clauses, and self-description
- [Classes](Classes) — finite literals, regular patterns, Unicode 17.0 intervals, and delimiter overlap
- [Terms and counts](Terms-and-counts) — constructors, `form` / `does` captures, and keyed multiplicity bounds
- [Primitives and state](Primitives-and-state) — pure path primitives, bindings, and state projections
- [Rules and plans](Rules-and-plans) — ordered rules, prerequisites, and deterministic wire plans
- [Trees](Trees) — multi-file hierarchies, directory mounts, and inherited declarations
- [Questions](Questions) — `? : word` program queries and interactive `ask` lookup

## Grammar, diagnostics, and host integration

- [Emission](Emission) — GBNF grammar projection for constrained decoding
- [Diagnostics](Diagnostics) — closed code registry, source spans, and witness payloads
- [Test your own host](Test-your-own-host) — conformance corpus replay and consumer verification

## Formal verification

- [Metalogic](Metalogic) — mechanized Lean 4 (`v4.36.0`, zero `sorry`) formalization of Formality, Conservative Language Extension, and Ontology Representation

## Project

- [Contributing](Contributing) — source workflow, formatting, no-comment invariant, and verification gates
- [Changelog](Changelog) — release history and diagnostic registry evolution
