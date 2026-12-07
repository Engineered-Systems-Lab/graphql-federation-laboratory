# GraphQL Federation Laboratory

A governed laboratory that federates heterogeneous legacy systems (SOAP/XML, REST/JSON, Oracle, PostgreSQL) behind one GraphQL graph with Apollo and Cosmo, and tests whether higher levels of abstraction give AI agents better tools for cross-system questions.

## What the laboratory holds

- **Legacy systems** of a fictional enterprise, each with its own technology and its own idea of the data: Personnel (Java, SOAP/XML), Missions (Java, REST/XML on Oracle) and Assets (REST/JSON on PostgreSQL), with versioned, hash-pinned datasets. Crew & Personnel v1, the first Personnel service, is kept frozen as a reference and is deprecated.
- **A GraphQL federation layer**: one adapter per system and a shared identity mapping, composed into one supergraph and served by the Apollo Router and by WunderGraph Cosmo, checked against one shared acceptance suite.
- **The Abstraction ladder study** ("The Abstraction Ladder: Evaluating AI-Agent Access to Legacy Systems"): AI agents answer the same cross-system questions through the raw systems, the raw systems with a written guide, the adapters alone, and the federated graph through each router. Study 1 is reported with its scored results and checksums.
- **A governance framework** for work by a human lead developer and AI agents together: a sealed checkpoint workflow with one person's exact approval, transaction-owned worktrees, a classification of every path, continuity checks, decision registries and a read-only Mission Control terminal. Start at [Project lifecycle](governance/PROJECT-LIFECYCLE.md); agents start at [AGENTS.md](AGENTS.md).

## Architecture in short

The legacy systems live in `uss-enterprise/` and know nothing of GraphQL, federation or AI: the integration adapts to them, never the other way round. Each system keeps its own identifiers and meanings. The federation layer in `federation/` puts one Java adapter in front of each system (Missions, Assets, Personnel) and one more for the shared external-ID mapping, which owns the versioned mapping releases that say which Missions reference names which asset or person. The four adapters are subgraphs of one supergraph, served by either router, one at a time. The study in `study/` puts AI agents on top of each level of that ladder through local MCP servers. The whole picture, with the logical boundaries and the controlled failures, is in [Architecture](docs/ARCHITECTURE.md); the federation itself is in [the federation design](docs/FEDERATION-DESIGN.md).

## Prerequisites

- **Git**, and on Windows **Git Bash** for every shell command in this repository.
- **Python 3.13 or later** for the governance tools, the gates and the study's offline tests.
- **Docker with Docker Compose** for the services, the federation stack and the stack gates. The Java services and adapters are built inside their images, so the stack needs no JDK or Maven on the machine.
- **A JDK and Maven** only for local Java builds outside Docker (JDK 17 for the legacy Java services, JDK 21 for the adapters; Maven 3.9 or later).
- **Node.js** only for the Mission Control terminal checks.
- **The study environment** only for the study's MCP part and its analysis: a Python with the study's pinned packages (`mcp` for the MCP servers, `statsmodels` and `scipy` for the analysis), named by the machine-local variable `STUDY_MCP_PYTHON`. Scored runs also need the vendors' API keys, from the environment only.

## Starting the stack

The whole federation layer runs on one machine in stub-backend mode, with no Oracle: the real Assets service on PostgreSQL, the real Personnel v2 service, a stub that serves the released Missions dataset, the four adapters and one router, all on loopback. One router runs at a time, because the two share the adapters' ports: start one of the two below, and stop it before starting the other. From Git Bash, with Docker running.

With the Apollo router, on 127.0.0.1:8170:

```sh
APOLLO_ELV2_LICENSE=accept bash federation/stack/start.sh start
```

and to stop it:

```sh
bash federation/stack/start.sh stop
```

Or with the Cosmo router, on 127.0.0.1:8171:

```sh
FEDERATION_ROUTER=cosmo bash federation/stack/start.sh start
```

and to stop it:

```sh
FEDERATION_ROUTER=cosmo bash federation/stack/start.sh stop
```

**The ELv2 note:** the Apollo Router and Apollo's composition library are under the Elastic License 2.0; `APOLLO_ELV2_LICENSE=accept` is your own acceptance of it for Rover's composition plugin, and the script refuses an Apollo start without it. Cosmo needs no license acceptance and no account. `stop` keeps the containers, and the Assets data lives only while its database container runs, so the next start loads it again. Ports, data and images are in [the stack README](federation/stack/README.md).

## Demonstrations

- **The cross-system questions.** The router-neutral [acceptance suite](federation/acceptance/README.md) asks questions 2 to 6 of the federation design through a router (which missions used a destroyed or missing asset, which have unresolved assets, the parent chain of an asset in one query, a mission that still answers with partial data while the Assets service is down, and how many missions are confirmed with a senior officer among their crew) and runs the controlled cases: an outage of the Assets service, dead adapters and the recovery when they come back, each answered with errors entries beside the data that is still there, never with a guess. The stack gates below run it against each router on a disposable stack.
- **The Abstraction ladder study.** The [study](study/README.md) holds the task corpus, the MCP servers, the harness, the written guide, the analysis and the compact evidence; study 1's results are in [the study report](docs/AGENT-STUDY-REPORT.md), study 2's design is in [its design page](docs/STUDY-2-DESIGN.md) and its results in [its report](docs/STUDY-2-REPORT.md), and study 3's design is in [its design page](docs/STUDY-3-DESIGN.md) and its results in [its report](docs/STUDY-3-REPORT.md); the results of studies 1 to 3 side by side, drawn from their reports, are in [the results page](docs/STUDY-FINDINGS.md).

## Validation

Each command runs from the repository root in Git Bash; its result is what it prints.

| Check | Command |
| --- | --- |
| Continuity (documents, links, records, frozen files) | `python -B governance/tools/validate_continuity.py` |
| The full governance suite | `python -B governance/tools/run_tests.py -s governance/tests -s governance/config -p 'test_*.py'` |
| The Apollo router gates, offline and on a disposable stack | `python -B federation/routers/apollo/validation/run_router_gate.py offline` and `APOLLO_ELV2_LICENSE=accept python -B federation/routers/apollo/validation/run_router_gate.py stack` |
| The Cosmo router gates | `python -B federation/routers/cosmo/validation/run_router_gate.py offline` and `python -B federation/routers/cosmo/validation/run_router_gate.py stack` |
| The study gate (offline; the MCP part runs under `STUDY_MCP_PYTHON`, `--require-mcp` makes its absence a failure) | `python -B study/harness/study_gate.py` |
| The analysis reproduction (needs the raw run bundles) | the command in [the analysis README](study/analysis/README.md#running-it) |

The gates of every other component are named in the project's checkpoint policy (`project-governance/config/checkpoint-policy.json`) and in each component's README.

## Limitations

- In study 1 and gamma-prime-1, the study's Missions was a simulator, not the Oracle-backed Missions service ([the report's correction](docs/AGENT-STUDY-REPORT.md#correction-2026-10-21-the-study-testbed)).
- The stack's default Missions is a stub serving the released dataset; the real-service mode (Missions on Oracle) has not been run in this repository. That was true when written, on 2026-10-26, at commit `b079a20`, whose devlog entry records that the real-service mode was not run ([the entry](devlog/2026-10-26T1706Z-stack-assets-database-in-memory-runtime-checkpoint.md)), and stopped being true with study 2: study 2's backend preflight ([its devlog entry](devlog/2026-11-01T0144Z-study2-backend-preflight.md)) and scored run ([the study 2 report](docs/STUDY-2-REPORT.md)), and study 3's preflight ([its devlog entry](devlog/2026-11-20T1835Z-study3-preflight.md)) and scored run ([the study 3 report](docs/STUDY-3-REPORT.md)), ran on the Oracle-backed Missions service (later context, 2026-12-07).
- The raw study bundles stay outside the repository and are cited by checksum, so the analysis cannot be reproduced without them.
- The container limits are provisional: they wait for the benchmark environment record.
- Crew & Personnel v1 is frozen and deprecated: it stays readable and runnable as a reference, and no new work builds on it.
- The original lab repository's own full and runtime test suites were not run at the commit this repository was imported from; the results here come from this repository's own checks.
- Dataset 003 of Crew & Personnel v1 is not regenerated in this repository; its released package is the reference.
- The MCP part of the study gate needs the study environment.

## History and provenance

The laboratory was developed first in a private repository (the "lab"), which remains its archive. This repository was started from the governance template at template commit `733f65a11f2d2639c7015f6c4b491712773db50a` and receives the lab's content as it stood at lab commit `0f9b1dbd416bc90428d2dc1d3e4c700f19dd7e66`. The lab's Git history is not carried: commits of the lab or of the template are cited as `lab commit <id>` or `template commit <id>` and are never presented as commits of this repository. Development log entries migrated from the lab keep their original dates and say so. Files released before the migration call the lead developer "the Captain".

The governance framework was taken in these commits of this repository:

| Framework release | Taken in commit | From |
| --- | --- | --- |
| Template 0.2.0 | `8e5ad2e1372d4f75da9a47a89a5d20569258917e` (the start) | template commit `733f65a11f2d2639c7015f6c4b491712773db50a` |
| Template 0.2.2 | `a9f7cb0e1e4c35ea86d59dc0af8fb029701824aa` | template commit `b855b24347e40af711e32b4607d93f131cf27b20` |
| Template 0.2.3 | `d99e64fec7373104963d1c2874e0fab699ba91b1` | template commit `bb721a95b04d2398dc2c912e2ed6e97b25c1efc5` |
| Comitas 0.3.1 | `5187f6fd58ba7a40cd00f7e31266a2b05ca48593` | comitas commit `74091f01d1671ebd9e84642ce21f82bec570f620` |
| Comitas 0.4.0 | `2c47271ca319319e804c3867dbd04241f8ecf233` | comitas commit `c789d56f562721aa38a600c253c6e3d0a1a416c0` |
| Comitas 0.5.0 | `0dfb47dca9b9fe7f59caf6bf0f2538bff38e16b3` | comitas commit `77cf783c26fdc080863e263e04b37b8f8957f1bf` |
| Comitas 0.5.3 | `11c0bdefd5c968b522d0af8e2a46d64c877f9b3f` | comitas commit `1ba8333f7c55c1195d7ea9fff61eea9b58fbbd46` |
| Comitas 0.6.1 | `3fdb0d5bdd44faa98ca833113a10a7b00a173eb5` | comitas commit `86417dc6f66f3f364774d0697a53c2c5f3e49462` |
| Comitas 0.6.2 | `b52f9affb1709e550ed2a8a9bdfb70d022b9f559` | comitas commit `09d433ebaacbbd8a76a2935551a0eb885d196f87` |
| Comitas 0.7.0 | `0aaf56c0b040b642fb382f75741ee61b81e47973` | comitas commit `b3c928347b8c58fa7b6f2f9e8d1084123e4018a0` |
| Comitas 0.7.1 | `eebda9b62c674bce7f84e2c80eb626d2669bff39` | comitas commit `ac0bc7dba973313e374a37d65e0ef95231cdfae8` |
| Comitas 0.7.2 | `51a8835a2fa59b86902c9aa0da10b5a9228b0ee4` | comitas commit `e4e24c24f836fd8aa8212d16af571a5b5a3ce37a` |
| Comitas 0.8.0 | `046601fbd2078b72de819ef508f15f4821431414` | comitas commit `454f9fa642beda1170d8a28a48cb8e4fd411676d` |
| Comitas 0.9.0 | `9cec5df07fa7b65af2e7b99d7952ab706a8fe76f` | comitas commit `a45fb8bd85416873e150202fb80dbcc7387f3622` |
| Comitas 0.9.1 | `70aa17c5875898723ae982e6654e2083f9b44a84` | comitas commit `4a101ae1208e3ae19d69f11329ad8b46278335bf` |
| Comitas 0.9.2 | `66af10e0a783707db55d8916534dd6e2bc06460d` | comitas commit `b6c48223dd5e43d2667d82dae42066a18eade7f7` |
| Comitas 0.10.1 | `2e4e06d50bcf9a80326668ce7e3d8337cb86197b` | comitas commit `e2fcce8df20c0bc6e52aa55accc0625f6873040c` |
| Comitas 0.10.2 | `dc6eafcdb2c32bda53aef4be4b3cf2676278b0f3` | comitas commit `b9f283455a379edb99c2494b829c1abc63b3d63b` |
| Comitas 0.11.1 | `b98d305452add08f350c90d3a1b2fbf8fdaedd49` | comitas commit `e986b8c825d08c6929813f1fb14abf1e051e1263` |
| Comitas 0.11.2 | `da8b95b241d1906e4b9ebbbcda7a4872be8a113e` | comitas commit `76647acd363e1b6f68eb71da40e4ce2b069c482d` |

## Contributions

External contributions are not accepted at this time. Please do not submit code or patches. Questions and bug reports are welcome through Issues.

## License

Copyright (c) 2026 Gustavo Leonardo Cavallin. The whole repository is licensed under the PolyForm Noncommercial License 1.0.0 ([LICENSE](LICENSE), with its Required Notice in the first line; [governance/NOTICE](governance/NOTICE) for copies of `governance/`), as decided in [D075](project-governance/DECISIONS.md#d075---polyform-noncommercial-for-the-whole-repository-2026-12-06-accepted):

- **What it covers.** Everything in the repository: the code, and also the data and the documents. That includes the governance framework (`governance/` and the starter files of the template that remain), the legacy systems and their datasets, the federation layer, the study with its corpora, evidence and analyses, the documents, the development log and the project's own governance files.
- **What it permits.** Anyone may use, copy, change and distribute this material for a purpose the license permits: personal use for research, experiment, testing or study without any anticipated commercial application, and use by a noncommercial organization, such as an educational institution or a public research organization, whatever the source of its funding. Other uses, commercial use among them, need a separate permission from the licensor. Copies must keep the license terms (or their URL) and the Required Notice line, as the license requires.
- **Earlier commits.** These terms also apply to the repository's earlier commits. From commit `3c0d19f1cb80016e3705711857798ec38f276880` until this change, the README offered only an evaluation permission for everything outside the governance framework.
- **What it does not cover.** Third-party software and material keep their own licenses, and the Star Trek names and marks belong to their owners (see below); this license grants no rights in them.
- **How to cite.** If you reuse this material in research, please cite this repository and the commit you used. The v1.0.0 snapshot (commit `27049eb7447d4cf2e25b874a3c7c095fe4097765`) has the DOI [10.5281/zenodo.24892765](https://doi.org/10.5281/zenodo.24892765), and the concept DOI [10.5281/zenodo.24892764](https://doi.org/10.5281/zenodo.24892764) covers all versions.

This summary is not legal advice; the license text in [LICENSE](LICENSE) governs.

## Third-party and fan material

- **Star Trek.** This is an independent fan and learning project. Star Trek and all related names, characters, ships, episodes and marks belong to their owners; the project is not affiliated with or endorsed by them. The enterprise, its crew records, missions and assets are fictional data built for testing.
- **Memory Alpha.** Some mission facts are summarized from the text of [Memory Alpha](https://memory-alpha.fandom.com/) contributors, licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/); some summaries follow their source's wording closely. Each such record keeps its `sourceUrl` link to the page it came from.
- **Software.** Third-party components keep their own licenses. The two routers: the Apollo Router and Apollo's composition library are under the Elastic License 2.0 (ELv2), source-available but not open source, and Apollo's subgraph library is under MIT; WunderGraph Cosmo (the router and its `wgc` tool) is under the Apache License 2.0 at the pinned version. The other libraries and base images are pinned in each component's build files (its `pom.xml`, `Dockerfile` or `requirements.txt`, and the stack's `compose.yaml`) and keep their own licenses.
