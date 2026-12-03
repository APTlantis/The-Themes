<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/header/dots.svg?title=Theme%20Outputs&amp;subtitle=Generated%20Aptlantis%20themes%2C%20grouped%20by%20collection&amp;logo=false&amp;theme=slate&amp;font=geist&amp;mode=dark" /><img alt="Theme Outputs | Generated Aptlantis themes, grouped by collection" src="https://shieldcn.dev/header/dots.svg?title=Theme%20Outputs&amp;subtitle=Generated%20Aptlantis%20themes%2C%20grouped%20by%20collection&amp;logo=false&amp;theme=slate&amp;font=geist&amp;mode=light" /></picture>
</p>

<p align="center">
  <a href="gen-three/README.md"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Current%20collection-Gen%20Three-64748b.svg?variant=secondary&amp;theme=slate&amp;font=geist&amp;mode=dark" /><img alt="Current collection | Gen Three" src="https://shieldcn.dev/badge/Current%20collection-Gen%20Three-64748b.svg?variant=secondary&amp;theme=slate&amp;font=geist&amp;mode=light" /></picture></a>
  <a href="https://themes.aptlantis.net/themes/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Public%20release-Theme%20gallery-64748b.svg?variant=secondary&amp;theme=slate&amp;font=geist&amp;mode=dark" /><img alt="Public release | Theme gallery" src="https://shieldcn.dev/badge/Public%20release-Theme%20gallery-64748b.svg?variant=secondary&amp;theme=slate&amp;font=geist&amp;mode=light" /></picture></a>
  <a href="../EVALUATIONS/README.md"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Evidence-Audits-64748b.svg?variant=secondary&amp;theme=slate&amp;font=geist&amp;mode=dark" /><img alt="Evidence | Audits" src="https://shieldcn.dev/badge/Evidence-Audits-64748b.svg?variant=secondary&amp;theme=slate&amp;font=geist&amp;mode=light" /></picture></a>
</p>

<p align="center">
  <a href="#collections">Browse collections</a> · <a href="#quick-start">Find a theme file</a> · <a href="#manifest-and-audit-trail">Read the evidence</a> · <a href="../README.md">Visual Engineering</a>
</p>

This directory holds generated themes from the [Logos-And-Theming pipeline](../PIPELINES/Logos-And-Theming/README.md). A run brings together a source-derived palette, previews, target files, and provenance for one theme identity. Start with [Gen Three](gen-three/README.md) for current work or open the [public theme gallery](https://themes.aptlantis.net/themes/) for published downloads.

## Collections

| Collection | Local inventory | Use |
| --- | --- | --- |
| [Gen Three](gen-three/README.md) | 57 runs | Current collection and source of the reviewed public release |
| [Gen Two](gen-two/README.md) | 42 runs | Historical outputs and comparisons |
| [Gen One](gen-one/README.md) | 63 runs | Historical outputs and comparisons |
| [Legacy](legacy/README.md) | 47 runs with manifests | Older loose runs and supporting files |
| [Pilot](pilot/README.md) | 1 run | Bootstrap generation and evaluation evidence |

Local counts are the number of immediate child directories containing `run.json` at the December 3, 2026 inventory. The [December 3 deployment](../CITY-HALL/migrations/logos-themes-gen-three-2026-12-03/Deployment-Record.md) records 50 published Gen Three runs from a dated, reviewed snapshot.

## Quick Start

1. Open a run in the collection you need. The [Ada review](gen-three/aptlantis-ada-v1/review.html) is a Gen Three example.
2. Open its [palette](gen-three/aptlantis-ada-v1/palette.toml) for the canonical colors and its [provenance](gen-three/aptlantis-ada-v1/provenance.json) for the source record.
3. In [run.json](gen-three/aptlantis-ada-v1/run.json), find the application in `artifact_manifests`. Open the referenced target manifest, such as the [Ada SiYuan manifest](gen-three/aptlantis-ada-v1/siyuan/apt-ada-v1-siyuan-files.json), and locate the required `logical_name`. Use that entry’s recorded file path and hash. Older runs may use an earlier output layout.

## Manifest and Audit Trail

- Use the run manifest for theme identity, selected targets, and recorded native-application acceptance. Check the [output contract](../PIPELINES/Logos-And-Theming/docs/OUTPUT-REFERENCE.md) for application-specific files. Artwork revision, theme version, and collection generation are separate fields.
- Use [Evaluations](../EVALUATIONS/README.md) for retained audits and workbook records. Palette audits record static checks. Native import, rendering, and installation each have their own evidence.
- Use the [migration record](../CITY-HALL/migrations/2026-12-03/README.md) for retained source paths and migration checks. Follow the [pipeline guide](../PIPELINES/Logos-And-Theming/README.md#setup-and-theme-generation) to generate into a fresh destination. [Directory manifest](THEME-OUTPUTS.manifest.toml)
