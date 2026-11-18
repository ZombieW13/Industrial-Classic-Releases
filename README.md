# IndustrialClassic Releases

Official public distribution channel for IndustrialClassic.

This repository contains release downloads, manifests, checksums, release notes
and the license files required by each package. It does **not** contain or mirror
the private development source repository.

## Current release

The current Public Stable Alpha, [`A.24.0`](https://github.com/ZombieW13/Industrial-Classic-Releases/releases/tag/A.24.0),
is available. Download it only from this repository's
[Releases page](https://github.com/ZombieW13/Industrial-Classic-Releases/releases/latest).

Launcher revision 3 is reused unchanged. Existing V3 installations should use Update/Repair for the mod; older Launcher revisions must update the Launcher first.

A.24.0 includes the validated development milestones A.15.0–A.24.0. The intermediate milestones have no separate public binaries.

Do not download builds obtained from third-party sources.

## Supported environment

- Minecraft: Java Edition `26.3`;
- Java `25`;
- Fabric Loader `0.19.5`;
- Fabric API `0.161.0+26.3`;
- Windows 11 x64 for the official IndustrialClassic Launcher.

## Release downloads

Each approved release may contain:

- `IndustrialClassic-A.<milestone>.<revision>.jar` — Fabric mod;
- `IndustrialClassic-Launcher-Setup-<revision>.exe` — recommended Windows installer;
- `IndustrialClassic-Launcher-<revision>-win-x64.zip` — portable Launcher package;
- `IndustrialClassic-Launcher-<revision>.exe` — executable used by Launcher updates;
- `IndustrialClassic-Launcher-Updater.exe` — transactional update helper;
- `IndustrialClassic-Server-A.<milestone>.<revision>.zip` — dedicated-server package;
- `manifest-A.<milestone>.<revision>.json` and `manifest-stable.json` — verified distribution manifests;
- `checksums.sha256` — SHA-256 hashes for every published asset.

The public executables are not digitally signed. Verify downloads against
`checksums.sha256` from the same GitHub Release before running them.

## Installation

For normal Windows installation, download the `IndustrialClassic-Launcher-Setup`
file from the latest approved release. The Launcher creates an isolated game
directory and uses the official Minecraft Launcher for Microsoft authentication
and the final Play action.

Minecraft, Java, Fabric Loader and Fabric API remain subject to their own terms.
The dedicated-server package does not redistribute them.

## Support and security

Report distribution or Launcher problems through this repository's
[Issues](https://github.com/ZombieW13/Industrial-Classic-Releases/issues).
When reporting a problem, attach only the sanitized diagnostic package exported
by the Launcher. Never publish passwords, tokens, worlds, `server.properties`,
RCON keys or other personal/server secrets.

## Português (Brasil)

Este é o canal público oficial de distribuição do IndustrialClassic. O
repositório contém somente releases, manifestos, checksums, notas e licenças;
ele não contém nem espelha o repositório privado de desenvolvimento.

O Alpha Public Stable atual,
[`A.24.0`](https://github.com/ZombieW13/Industrial-Classic-Releases/releases/tag/A.24.0),
está disponível para Minecraft `26.3`, Java `25`, Fabric Loader `0.19.5` e
Fabric API `0.161.0+26.3`. Baixe-o somente pela página oficial de
[Releases](https://github.com/ZombieW13/Industrial-Classic-Releases/releases/latest).
Use preferencialmente o instalador `IndustrialClassic-Launcher-Setup-3.exe` e
confira todo download com o arquivo `checksums.sha256` da mesma release.
O Launcher V3 foi reutilizado sem alteração: quem já está na V3 usa Atualizar/Reparar para o mod; revisões anteriores atualizam o Launcher primeiro. A.24.0 acumula os marcos A.15.0–A.24.0, sem binários intermediários separados.

O Launcher usa uma instância isolada e deixa a autenticação Microsoft e a ação
final de jogar no Minecraft Launcher oficial. Ao solicitar suporte, compartilhe
somente o diagnóstico sanitizado; nunca publique senhas, tokens, mundos,
`server.properties`, chaves RCON ou outros dados pessoais/do servidor.

## License

See [`LICENSE`](LICENSE). Each release package also includes its applicable
license scope and third-party notices. IndustrialClassic artwork, audio, visual
identity and trademarks are not granted by the Apache License 2.0 unless an
asset explicitly states otherwise.
