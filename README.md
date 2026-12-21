# MIT + NO CLAUDE License · MITNC-2.0

[English license](LICENSE) · [中文对照与迁移说明](COMPARISON.zh-CN.md) · [Original MITNC-1.0](LICENSES/MITNC-1.0.txt)

**Independent users can build, sell, host and train commercially without
paying fees or publishing their source or weights.** Anthropic and parties
acting on its behalf receive no permission under this license.

This is an independent revision by the ming-own/mitnc project. It is a
source-available license outside the [OSI](https://opensource.org/osd)
Open Source Definition because it excludes a specific party. The English
[LICENSE](LICENSE) controls. The examples below explain the terms.

## What changes in 2.0?

Version 1 already covered training, distillation and indirect transfers.
Version 2 spells out what happens when a broker, hosted tool or downstream
model is involved. It also makes commercial freedoms explicit.

| Scenario | Under MITNC-2.0 |
| --- | --- |
| Sell a closed-source app containing the Work | Allowed. Include the license and applicable notices, for example in third-party notices. Keep your own code private. |
| Offer an independent SaaS product | Allowed. Running a service alone does not require publishing source or providing private records. |
| Train your own model and sell weights trained on the Work | Allowed. Identify covered results, include the license and pass on §§2–7. You choose the other commercial terms. |
| Use a licensed training utility on unrelated data | The utility stays covered. That use alone places no conditions on your dataset or model. |
| Publish a dataset on a public hub | Allowed with the required notices. No need to screen each visitor. A staged handoff for Anthropic is still prohibited. |
| Do a private evaluation for Anthropic through a contractor | No permission, even if you return only scores and never transfer the source. |
| Use a tool that keeps covered content away from excluded parties | Allowed. The special processing conditions do not apply. |
| Send covered content to an Anthropic endpoint through an editor | Only within §5 or under separate authority. Check the actual endpoint, terms, settings and retention before sending. |

### Check the data path

For the §5 exception, processing must serve only the current request.
Terms and settings must preclude retention beyond transient processing,
secondary use and onward transfers outside the same safeguards. Do not
submit covered content as feedback or diagnostics. The exception covers
your transmission only. It gives the provider no license.

A default of ["no training"](https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training)
does not establish [zero retention](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data).
If in doubt, keep the material local or use a service that does not send
it to an excluded party.

### If a prohibited transfer occurs

Stop the affected delivery, revoke access you control and contact the
direct recipients involved. Follow §6 for deletion, isolation and limited
confirmation to an affected holder on written request. You do not need
to withdraw a compliant public release or keep general access logs.

## Apply 2.0 to your own work

1. Check ownership, contributor terms and third-party notices. Apply 2.0
   only where you have authority. Existing grants remain available on
   their own terms. Changing a file cannot recall older releases.
2. Copy the complete [LICENSE](LICENSE) from this revision. Put your own
   copyright notice and a clear scope statement in your README, NOTICE
   or file headers. Preserve upstream notices. A sample for a new project
   follows.
3. Ship the license with covered distributions. Include it in archives,
   wheels, binaries and model bundles where applicable. For data and models,
   keep available public source and license identifiers. Verify the actual
   published package.

```text
Copyright (c) [year] [rights holder]
Except where marked otherwise, this project is licensed under MITNC-2.0.
SPDX-License-Identifier: LicenseRef-MITNC-2.0
See LICENSE for the full terms, including the Anthropic exclusion.
```

[LicenseRef-MITNC-2.0](https://spdx.github.io/spdx-spec/v2.3/SPDX-license-expressions/)
is a custom SPDX reference. Do not label the project MIT. For a project
using only this license, use the following metadata where supported.

| File | Setting |
| --- | --- |
| [package.json](https://docs.npmjs.com/files/package.json/) | `"license": "SEE LICENSE IN LICENSE"` |
| [Cargo.toml](https://doc.rust-lang.org/cargo/reference/manifest.html#the-license-and-license-file-fields) | `license-file = "LICENSE"` under `[package]` in place of `license` |
| [pyproject.toml](https://packaging.python.org/en/latest/specifications/pyproject-toml/) | `license = "LicenseRef-MITNC-2.0"` and `license-files = ["LICENSE"]` under `[project]` with a PEP 639 backend |

For a model bundle, a notice can be as short as the following, alongside
the complete license and the model's own terms.

```text
Covered result: weights/model.safetensors
Source used for training: [public repository URL and revision, if available]
Source license: LicenseRef-MITNC-2.0 (see LICENSES/MITNC-2.0.txt)
Sections 2–7 apply to these weights and must be passed on.
The source license does not grant Section 1 rights in our weights.
```

## Signal the reservation on hosts you control

The `MITNC-TDM-Reservation: excluded-parties-only` line is a project-defined
marker for §3. It is not a standardized opt-out or proof that a crawler
recognized the reservation. For a dedicated host, merge these rules into
the host's [root /robots.txt](https://www.rfc-editor.org/rfc/rfc9309.html).
Scope the path more narrowly when only part of a host is covered.

```text
User-agent: ClaudeBot
Disallow: /
```

[Anthropic identifies ClaudeBot as its training crawler](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler).
To also restrict user-directed fetching or search, add separate groups
for `Claude-User` and `Claude-SearchBot` as appropriate. A file in a GitHub
repository cannot set the crawl policy for github.com. For confidential
materials use access controls. Robots rules do not block access, purge
prior copies or bind unrelated dataset providers.

## Scope and provenance

The new license text and new documentation in this revision are offered
under MITNC-2.0. The [archived 1.0 text](LICENSES/MITNC-1.0.txt) is
Copyright (c) 2026 The Shop. Its original permission notice and Section 2
continue to apply to material from [the 1.0 revision](https://github.com/ming-own/mitnc/tree/c60939f0d38bcd3368c16680de33d2cf96adb87a)
as required by those terms. Keep that file when redistributing this
repository. There is no claim of endorsement by the original author.

Separate [platform grants](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#d-user-generated-content)
and statutory exceptions may apply. Enforceability of downstream conditions,
including those on weights, depends on applicable law and the facts. Seek
legal review before relying on these terms in a particular jurisdiction.
