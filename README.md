# MIT + NO CLAUDE License · MITNC-2.1

[License](LICENSE) · [2.0 → 2.1 中文对照](COMPARISON.zh-CN.md) · [美国、欧盟与中国大陆法源](LEGAL.zh-CN.md)

**Free commercial use, including closed-source products and independent
model training. No Anthropic grant. No Claude access to covered material,
even for coding, local inference or zero-retention services.**

**重要提示**　不得让 Claude 读取或处理受约束材料。§4 涉及再分发与模型授权，§5 涉及工具使用，§6 涉及终止和补救，§7 涉及法定权利与免责。请在使用前阅读[英文全文](LICENSE)。中文说明便于理解，不能取代正文。

This is an independent revision by ming-own/mitnc. The named-party
restriction puts it outside the [OSI Open Source Definition, §5](https://opensource.org/osd).
It is a source-available license. The English license controls.

## What you can do

| Scenario | Under 2.1 |
| --- | --- |
| Sell an app with a covered library | Include the license and notices for that component. Keep your own code proprietary. |
| Run a general service that uses the library internally | Ordinary business outputs are allowed, even if Anthropic is a customer. No dedicated access, targeted processing or delivery of covered material to that party. |
| Train a model with a covered software utility on unrelated data | Running the utility alone places no restrictions on your data or model. |
| Train on the Work itself or fine-tune covered weights | Independent training and sales are allowed. Apply §4(b) to identify covered results and §4(d) when granting rights in them. |
| Accidentally include a file in a large corpus | That alone does not cover the entire model. Actual copies remain covered. Check material contribution and restore any missing notices. |
| Publish a normal fork or mirror | Allowed with notices. No obligation to screen visitors. A staged handoff remains prohibited. |
| Run a benchmark for Anthropic through a broker | No permission, even if only scores are delivered. |
| Use Claude to review a diff, fetch the public repository or inspect a screenshot containing covered code | Prohibited under this license. No private-use, third-party cloud, local deployment or zero-retention exception. |
| Ask Claude a generic language question in an isolated context | Allowed if no covered material is shared or accessible and you are acting independently. |

## Protect your coding workflow

1. Keep Claude and Claude Code out of workspaces containing covered material
   unless effective isolation prevents access. Check extensions, repository
   connectors, indexing, automatic fallback models and background agents.
2. Use a tool with documented routing and working exclusions. If a known
   route might send covered material to Claude, disable it or keep the
   material out. A no-training setting does not change §5.
3. If an unexpected transfer occurs, stop it promptly, revoke affected
   access, contact the direct recipients involved and follow §6. A
   good-faith routing error does not automatically terminate your license.
   A cure period never permits ongoing exposure.

## Adopt 2.1

1. Confirm ownership, contributor permissions and third-party obligations.
   Identify the files and release covered. Keep older grants intact. Do
   not assume compatibility with [GPLv3 §§5, 7, 10](https://gcc.gnu.org/onlinedocs/gcc/Copying.html)
   for a combined program. Independent aggregation is a different case.
2. Copy [LICENSE](LICENSE). Keep the [1.0](LICENSES/MITNC-1.0.txt) and
   [2.0](LICENSES/MITNC-2.0.txt) texts with the template for provenance
   and any applicable upstream notices. Do not overwrite an existing
   license until you have checked which terms must remain.
3. Add a visible scope notice using your name and release. Make the full
   terms available before download or agreement, especially the restrictions,
   remedies and disclaimer. Include applicable notices in distributed
   archives, binaries and model packages. Check the published files.

```text
Copyright (c) [year] [rights holder]
[Files and release] are licensed under MITNC-2.1. See LICENSE.
No Anthropic grant. Do not give Claude access, including for coding.
See §§4–7 for distribution, tool restrictions, termination and liability.
SPDX-License-Identifier: LicenseRef-MITNC-2.1
```

`LicenseRef-MITNC-2.1` is a [custom SPDX reference](https://spdx.github.io/spdx-spec/v2.3.1/SPDX-license-expressions/).
Do not label your project MIT. For projects under this license, the
following examples assume the paths above and compatible packaging tools.

| File | Setting |
| --- | --- |
| [package.json](https://docs.npmjs.com/files/package.json/) | `"license": "SEE LICENSE IN LICENSE"` |
| [Cargo.toml](https://doc.rust-lang.org/cargo/reference/manifest.html#the-license-and-license-file-fields) | `license-file = "LICENSE"` under `[package]` in place of `license` |
| [pyproject.toml](https://packaging.python.org/en/latest/specifications/pyproject-toml/) | `license = "LicenseRef-MITNC-2.1"` and `license-files = ["LICENSE", "LICENSES/*.txt"]` under `[project]` with a PEP 639 backend |

## Grant separate rights in a covered model or dataset

Use the actual terms of sale or published grant. A notice alone may not
bind a buyer. Adapt this example to the rights you control. Supply the
full license, identify the files and include available public source and
license identifiers. Agree the terms before a negotiated delivery.

```text
Covered result: [specific file, release or component]
Source and license: [public source and revision if available], MITNC-2.1
Result licensor: [name]      Applicable result grant: [agreement and clause]

The result licensor grants no rights in the covered result to Excluded
Parties. The result grant incorporates §§2–7 of the attached MITNC-2.1.
For that grant the identified result is Covered Material and references
in §6 to rights in the affected Work apply to rights in that result.
The result licensor may enforce these restrictions, require prohibited
use to stop and apply §6 correction and termination terms. Each onward
grant must carry these conditions. They prevail over conflicting uses
in the result grant. Section 1 does not license the result itself.
```

For a negotiated deal, record who agreed, their authority, the version,
the covered deliverables and the incident contact. Address governing law,
dispute resolution, lawful evidence preservation and deletion separately.
Conferring enforcement rights on an upstream holder may require an express
agreement. No general audit or public user registry is required here.

## Crawlers on hosts you control

The `MITNC-TDM-Reservation: excluded-parties-only` header identifies the
§3 reservation within this project. It is not a standard opt-out. On a
dedicated host merge the following into [the host's root /robots.txt](https://www.rfc-editor.org/rfc/rfc9309.html).
Limit the paths on a shared host. Check for conflicting groups.

```text
User-agent: ClaudeBot
User-agent: Claude-User
User-agent: Claude-SearchBot
Disallow: /
```

This example targets [Anthropic's training crawler, user fetcher and search crawler](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler).
It does not control github.com, block all access, erase existing copies or
prevent uploads from an IDE. Use access controls for confidential work.

## Version history and scope

The new material in this revision uses MITNC-2.1. The archived texts keep
their own terms. The original MITNC-1.0 is Copyright (c) 2026 The Shop.
Its notice, grant and Section 2 continue to apply to upstream material as
required. Applicable MITNC-2.0 conditions also remain in force for material
from that revision. The archives are not alternative grants for new work.
There is no claim of endorsement by the original author.

[1.0 release tree](https://github.com/ming-own/mitnc/tree/c60939f0d38bcd3368c16680de33d2cf96adb87a) ·
[2.0 release tree](https://github.com/ming-own/mitnc/tree/77a9eccb96c7d989120c5e2e2d8a30e373d75009)

[GitHub platform grants](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#d-user-generated-content)
and statutory exceptions may apply independently. No text guarantees
enforcement. Obtain jurisdiction-specific advice for a deployment or dispute.
