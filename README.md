# ZenChat

[![Build](https://github.com/zenstudios-dev/ZenChat/actions/workflows/build.yml/badge.svg)](https://github.com/zenstudios-dev/ZenChat/actions/workflows/build.yml) [![License](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE) [![Java](https://img.shields.io/badge/Java-21%2B-orange.svg)](https://adoptium.net/)

A modern, modular chat management and player presentation plugin for **Paper, Purpur, and Folia** Minecraft servers.

> **Status:** Phase 0 — Project Foundation (`0.1.0-SNAPSHOT`). Only the Gradle project scaffold, `ZenLib` runtime verification, and plugin lifecycle shell are implemented. Chat formatting and presentation modules are planned.

---

## Project Overview

ZenChat provides independently toggleable modules for chat formatting, TAB player list customization, channels, private messaging, moderation filters, and join/leave presentation. Modular isolation ensures administrators can enable only the features they need without conflicting with existing chat or scoreboard plugins, while staying fully compatible with modern Minecraft chat signing and Paper's `AsyncChatEvent`.

---

## Feature Overview: Implemented vs. Planned

### Implemented (Phase 0 Foundation)

- Gradle 9.9.4 Kotlin DSL project targeting Java 21 bytecode and Paper 1.21 API (`paper-plugin.yml`).
- Required runtime dependency declaration on `ZenLib` (`load: BEFORE`, `required: true`, `join-classpath: true`) with startup API compatibility verification (`ZenChatPlugin`).
- JUnit 5 test harness, Spotless formatting, `-Xlint:all -Werror`, and GitHub Actions CI workflow.

### Planned Functionality (Not Yet Implemented)

- **Chat Formatting & Presentation:** Configurable rank-based and permission-based chat formats, native Adventure and MiniMessage support, prefixes/suffixes/colors, clickable and hoverable chat components, display names/nicknames, and customizable join/leave messages.
- **TAB Player List:** Independent TAB list formatting with configurable headers, footers, and player name layouts.
- **Channels & Messaging:** Configurable chat channels, dedicated staff chat, and private messaging (`/msg`, `/reply` equivalents).
- **Moderation & Safety:** Configurable chat cooldowns, anti-spam controls, and configurable chat filters.
- **Modern Chat Compatibility:** Safe integration with Paper's `AsyncChatEvent` and modern Minecraft chat signing/reporting behavior.

---

## Compatibility

### Minecraft & Server Platform Compatibility Matrix

ZenChat targets **Minecraft 1.21 through 26.4.1** on **Paper, Purpur, and Folia** (wherever published server builds exist). Spigot and CraftBukkit are unsupported.

| Minecraft Version | Required Server Java | Paper | Purpur | Folia | Testing Status |
|---|---|---|---|---|---|
| 1.21 – 26.3 | Java 21 (1.21.x) / Java 25 (26.x) | Intended | Intended | Intended (where Folia builds exist) | Unverified on live servers |
| 26.4 | Java 25 | Experimental (alpha) | Experimental | Unavailable | Unverified on live servers |
| 26.4.1 (Primary Target) | Java 25 | Experimental (`26.4.1.build.93-beta`) | Experimental | Unavailable (latest Folia is `26.3`) | Unverified on live servers |

- `folia-supported: true` is **intentionally omitted** from `paper-plugin.yml` until async chat handling and player presentation updates are implemented and verified on live Folia servers.
- Single-JAR builds emit Java 21 bytecode (`--release 21`) compiled against `paper-api:1.21-R0.1-SNAPSHOT`.

### Java Requirements

- **Runtime:** Java 21 (Minecraft 1.21.x) or Java 25 (Minecraft 26.x)
- **Build Toolchain:** JDK 21 (default) or JDK 25 (`-PbuildJava=25`)

---

## Dependencies & Optional Integrations

- **Required Runtime Dependency:** **ZenLib** (`>= 0.1.0`, installed separately in `plugins/`).
- **Planned Optional Integrations (Not Yet Implemented):**
  - **LuckPerms** (rank/group metadata, prefixes, suffixes, weights)
  - **PlaceholderAPI** (dynamic placeholders in chat, hover text, and TAB lists)

---

## Installation

> No releases have been published yet. To run the Phase 0 foundation snapshot:

1. Build `ZenLib` and `ZenChat` from source.
2. Place both `ZenLib-0.1.0-SNAPSHOT.jar` and `ZenChat-0.1.0-SNAPSHOT.jar` in your server's `plugins/` folder.
3. Start the server; ZenChat will verify `ZenLib` availability and log startup.

---

## Configuration

No configuration files are generated in Phase 0. Future phases will introduce modular YAML configuration where chat formatting, TAB presentation, channels, private messaging, join/leave messages, and moderation controls can each be enabled or disabled independently.

---

## Commands and Permissions

No commands or permissions are implemented in Phase 0.

---

## Building from Source & Development Setup

ZenChat resolves `ZenLib` automatically via a Gradle composite build when `ZenLib` is located at `../ZenLib`:

```bash
./gradlew clean check build --no-daemon
./gradlew clean check build --no-daemon -PbuildJava=25
```

Override the ZenLib path with `-PzenLibDir=/path/to/ZenLib`, or run `./gradlew publishToMavenLocal` in `ZenLib`.

Output artifact: `build/libs/ZenChat-0.1.0-SNAPSHOT.jar`.

---

## Developer API

A public developer API (`com.zenstudios.zenchat.api`) for registering custom channels and chat filters is **planned** for future phases. None is published in Phase 0.

---

## Development Roadmap

- **Phase 0 — Project Foundation & Documentation (Current):** Gradle Kotlin DSL scaffold, `ZenLib` dependency wiring, unit tests, CI workflow, and documentation.
- **Phase 1 — Core Chat Formatting & Adventure Pipeline:** Modular `AsyncChatEvent` renderer, permission/group format resolution, clickable/hover components, and join/leave messages.
- **Phase 2 — Channels, Private Messaging & Nicknames:** Multi-channel routing, staff chat, private messaging, and display name/nickname management.
- **Phase 3 — TAB Presentation & Moderation Controls:** Independent TAB list module (headers, footers, player formatting), cooldowns, anti-spam rules, and configurable chat filters.
- **Phase 4 — External Integrations & Developer API:** Runtime-detected LuckPerms and PlaceholderAPI adapters via ZenLib plus channel/filter APIs.
- **Phase 5 — Multi-Version Chat Signing Verification & Release:** Verification across Paper, Purpur, and Folia from 1.21 through 26.4.1 and `1.0.0` release preparation.

---

## Known Limitations

- Phase 0 contains only the plugin foundation and `ZenLib` verification; no chat formatting, TAB, or moderation features exist yet.
- Not yet tested on live Paper, Purpur, or Folia servers.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development and pull request guidelines.

---

## License

ZenChat is licensed under the **GNU General Public License v3.0 (GPL-3.0)**. See [LICENSE](LICENSE).
