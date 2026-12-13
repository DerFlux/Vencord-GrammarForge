# Unofficial Vencord + GrammarForge distribution

This repository builds universal Vencord with the GrammarForge Vencord plugin from its pinned release. It does not host a grammar backend or contain credentials. Configure GrammarForge to use your own LanguageTool compatibility adapter (normally http://127.0.0.1:8000).

The scheduled workflow checks upstream every 30 minutes (GitHub scheduling may be delayed). It records exact source commits in sources.lock, tests GrammarForge, builds Vencord, checks both renderer bundles and publishes the completed assets. If a build fails, the last published release remains available. Builds are not end-to-end Discord compatibility tests. To pause automation, disable the workflow in Actions. To change the GrammarForge version, edit GF_REF in the workflow and run it manually.

Each release includes the corresponding source and build instructions. Rebuild using the pinned sources in sources.lock, Node 24, the pnpm version specified in Vencord's package.json, GrammarForge's clients/vencord `pnpm install --frozen-lockfile`, `VENCORD_REPO=/path/to/vencord pnpm sync`, and Vencord's `pnpm install --frozen-lockfile`, `VENCORD_REMOTE=owner/repo VENCORD_HASH=<distribution-commit-short-hash> pnpm build --standalone`. The source archive includes the generated plugin and upstream license files. The combined distribution is subject to the applicable GPLv3/AGPLv3 terms.

Upstream: https://github.com/Vendicated/Vencord (GPL-3.0-or-later) and https://github.com/legion-works/grammar-forge (AGPL-3.0). This is an unofficial build, not endorsed by Discord or the upstream projects. No warranty. Use of Discord modifications may violate Discord's terms of service.

The updater is pointed at this public repository; only trusted maintainers should have release/write permission. Keep the LanguageTool URL and all account data out of this repository. No AI service is configured by this distribution.
