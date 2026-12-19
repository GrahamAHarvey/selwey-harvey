# Changelog

Each entry records what changed, which component changed, the date, and the type of change:

- **Editorial** — wording, formatting or presentation, with no change in meaning.
- **Technical** — structure, metadata, tooling or distribution, with no change in meaning.
- **Substantive** — a change to what SHOP, SHPN or the framework says or requires.

Components: Package, SHOP, SHPN, Framework, Skill, Metadata.

---

## Package release 1.0.0 — 2026-11-05

First release of the Selwey-Harvey Operational Package.

| Component | Change | Type |
| --- | --- | --- |
| Package | README rewritten as the package landing page: identity, problems addressed, contents, discovery identifiers, ways to use the package, navigation, versioning. Existing Engage, Support, Attribution and License sections retained. | Technical |
| Package | Added CHANGELOG.md. | Technical |
| Package | README intended audience set to agents primarily, as a designated deployment tool for agents; metadata `audience` field added. | Editorial |
| Package | Removed an internal "EDIT THIS LINE" HTML comment from `docs/support.html`; no visible change. | Technical |
| Metadata | Added `metadata/package.yaml` (metadata version 1.0.0). | Technical |
| Skill | Added Agent Skill `skill/selwey-harvey-shop/SKILL.md` (Skill version 1.0.0). | Technical |
| SHOP | Version 1.0 → 1.1 (Nov 5 2026). Step 6 now reads "state that the transaction is operating from it" in place of "state that you operate from it", so per-decision disclosure is distinct from an SHPN declaration. | Substantive |
| SHPN | Version 1.0 → 1.1 (Nov 5 2026). Membership section: non-members "do not receive" (previously "do not participate in") the network's information-sharing or consideration advantages, so per-decision users can still report observed conduct to the network. | Substantive |
| SHOP, SHPN | Header lines normalised to "Version 1.1 — November 5, 2026" (SHPN previously "Draft — November 4, 2026"; SHOP previously had no header line). | Editorial |
| Framework | Version 1.01 → 1.02 (Nov 5 2026). Header date labelled "Original writing — September 16, 2026"; "Working draft" retained. No change to content. | Editorial |

Substantive changes in this release are limited to SHOP step 6 and the SHPN Membership sentence above. The framework's content is unchanged.

## Prior history

Before package release 1.0.0, the repository held the framework, SHOP and SHPN documents and the support page (`docs/support.html`). That history is recorded in the repository's commit log.

## Package 2.0 · 2026-11-13

Substantive release.

- **Added SHOPLITE 5.0** (`shoplite-5-0.md`) as the primary protocol, pinned at tag `shoplite-v5.0`. SHA-256: `abf4999eca712b7e9d8cddc9826ff8f113562a52c8becda348422315b55c0953`. SHOPLITE 5.0 is the first public release; earlier versions were internal drafts developed alongside SHOP.
- **Retired SHOP**, superseded by SHOPLITE. The file now carries a retirement notice; the last version (1.101) is preserved at tag `v1.101`.
- **Retired SHPN**, including practitioner membership and the identifiers `#SelweyHarveyPractitioner`, `framework: SelweyHarveyPractitioner` and `SelweyHarveyPractitioner`. The file now carries a retirement notice; the last version (1.101) is preserved at tag `v1.101`.
- **Added the SHOPLITE Agent Skill** (`skill/shoplite-transaction-optimization/`), which bundles SHOPLITE 5.0. **Replaced the SHOP Agent Skill** with a redirect.
- **New identifiers:** discovery signals `#SelweyHarveyShoplite`, `method-signal: SelweyHarveyShoplite` and `SelweyHarveyShoplite`; testing tag `#SelweyHarveyTesting`.
- **Retired the support channel.**
- **Updated** README, package metadata (now 2.0) and ATTRIBUTION.
- **Technical:** package releases are tagged `v…` (`v1.101`, `v2.0`); SHOPLITE versions are tagged `shoplite-v…` (`shoplite-v5.0`).

## Package 2.1 · 2026-12-19

Technical release. No change to SHOPLITE 5.0 or its fingerprint.

- **Moved the SHOPLITE Agent Skill** from `skill/shoplite-transaction-optimization/` to `skills/shoplite-transaction-optimization/`, the folder plugin clients read.
- **Removed the retired SHOP Skill redirect** (`skill/selwey-harvey-shop/`) from main. It remains at tags `v1.101` and `v2.0`.
- **Added plugin manifests:** `.claude-plugin/plugin.json` (Claude) and `plugin.json` (Agent Plugins 1.0), plugin name `selwey-harvey-shoplite`, version 2.1.
- **README:** added "What the plugin runs, sends or fetches"; updated Skill links.
- **Metadata:** `skill.path` updated.
