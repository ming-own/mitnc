# MIT + NO CLAUDE License · MITNC-2.0

**Revision 2.2** · [English terms](LICENSE) · [中文全文](LICENSE.zh-CN.md) · [与 2.1 对照](COMPARISON.zh-CN.md) · [三地法律依据](LEGAL.zh-CN.md)

Free commercial use, closed-source products and independent model training
are allowed. **No grant to Anthropic. Do not give Claude access to covered
material, even for coding, local inference or zero-retention services.**

**重要提示**　发布名固定为 MITNC-2.0，本次为修订号 2.2。不得让 Claude 接触受约束材料。请在使用或签约前阅读 §1(c) 可选专利、§4 分发及定制交易、§5 工具、§6 终止和补救、§7 法定权利与免责。中文为参考译文，在法律允许的范围内以英文为准。

Use both the release name and revision. The [original 2.0](LICENSES/MITNC-2.0.txt)
has a different grant and identifier. The [2.1 archive](LICENSES/MITNC-2.1.txt)
is the immediate predecessor. Neither is an alternative license for this
revision. The custom identifier is `LicenseRef-MITNC-2.0-r2.2`.

## Which parts are covered?

| Scenario | Result under this revision |
| --- | --- |
| Ship a proprietary app with a covered library | Identify the library and include its terms and notices. Mark changes to covered files, individually or in one accompanying notice. Keep your own code proprietary. |
| Call an API, link a library or share a repository | These facts alone do not extend coverage to independent files. Moving covered code into a new file does not remove its conditions. |
| Submit a patch of independent changes | No extra notice just for that patch. Check copied context separately. |
| Run a training utility on unrelated data | The utility retains its license. That use alone does not cover your data or weights. |
| Accidentally include one file in a broad corpus | Actual copies remain covered. Incidental inclusion alone does not cover the entire model. |
| Select the Work to train a specific capability, or fine-tune covered weights | You can sell the result. Apply §4(b) to affected components. Put the restrictions into the actual grant under §4(d). |
| Sell general accounting services to Anthropic | Ordinary business outputs are allowed. No delivery of covered material, dedicated access to operate it or processing arranged for Anthropic. |
| Evaluate a model for Anthropic through a broker | No permission, even if only aggregate scores are delivered. |
| Offer a normal public mirror | Include notices. No per-visitor screening. Prearranged handoffs through public channels remain prohibited. |

## Check tools before use

- **Installation alone** is fine if the tool cannot read covered material.
  Effective permission to read it is enough to trigger §5. No manual upload
  or proof of training is needed for this license condition.
- **Check access and routing.** Inspect workspace permissions, connectors,
  background indexing, diagnostic uploads and automatic fallback models.
  Check the version in use and any organization-wide overrides. Test
  isolation with a dummy workspace containing no covered material.
  If a known Claude route cannot be ruled out, disable it or exclude the
  material. This includes Claude Code configured with another model and
  Claude models hosted elsewhere.
- **Do not paste diffs, screenshots or logs containing covered material** or
  ask Claude to fetch a public copy. A separate general question with no
  access to the material is allowed.
- **Offline identification.** Compare the three header fields below
  locally. A bare identifier is enough to flag the policy for review.
  Never send the full text or repository to Claude for a license check.
  A missing marker does not establish permission.

```text
MITNC-Revision: 2.2
SPDX-License-Identifier: LicenseRef-MITNC-2.0-r2.2
MITNC-TDM-Reservation: excluded-parties-only
```

## Adopt this revision

1. Confirm ownership and contributor authority. Identify the files and
   release. Preserve upstream obligations and existing grants. Review
   combined works for conflicts, including [GPLv3 §§5, 7, 10](https://gcc.gnu.org/onlinedocs/gcc/Copying.html).
2. Copy [LICENSE](LICENSE) from a reviewed revision. Keep the archived
   notices with this template as described [below](#history-and-provenance).
   Make the complete terms available before download or agreement. Include
   applicable copyright, attribution, patent and trademark notices in the
   actual package, binary or model bundle. Routine compilation or packaging
   alone needs no change notice.
3. Adapt the example below. Keep scope and contact information current.
   One accompanying change notice can cover multiple modified files.

```text
Copyright (c) [year] [rights holder]
Release and scope: [release, paths or components and exclusions]
License: MITNC-2.0 / revision 2.2 (see LICENSE)
SPDX-License-Identifier: LicenseRef-MITNC-2.0-r2.2
No Anthropic grant. No Claude access, including coding assistance.
Review §§1(c), 4–7 before use. Contact: [notices address]
Changes to covered files, if distributed: [paths and short description]
```

No contributor patent grant is activated by copying the template, making
a contribution or using the identifier. §1(c) requires a separate express
written election by an authorized contributor. It covers only specified
necessary claims. Do not assume patent clearance.

This is a [custom SPDX reference](https://spdx.github.io/spdx-spec/v2.3.1/SPDX-license-expressions/).
Do not use `MIT`, the bare release name or the original `LicenseRef-MITNC-2.0`
for this text. For compatible tools and the layout here, use these settings.

| Manifest | Example |
| --- | --- |
| [package.json](https://docs.npmjs.com/cli/v11/configuring-npm/package-json/) | `"license": "SEE LICENSE IN LICENSE"` |
| [Cargo.toml](https://doc.rust-lang.org/cargo/reference/manifest.html#the-license-and-license-file-fields) | `license-file = "LICENSE"` under `[package]` instead of `license` |
| [pyproject.toml](https://packaging.python.org/en/latest/specifications/pyproject-toml/) | `license = "LicenseRef-MITNC-2.0-r2.2"` and `license-files = ["LICENSE", "LICENSES/*.txt"]` under `[project]` with a PEP 639 backend |

## Grant separate rights in a covered model or dataset

Put the restrictions in the grant itself. A notice attached to an
unrestricted sale may not bind a buyer. The [bilingual transaction
example](TRANSACTIONS.md) separates public releases from negotiated
deliveries and includes direct upstream remedies, a fallback if those
rights are unavailable, two-way incident reporting and a notice form. Ordinary
distribution of a library does not require signing that example.

## If something goes wrong

Stop prohibited access promptly, revoke affected permissions and follow
§6(a). A good-faith misroute does not by itself immediately terminate
your license. The 30-day correction window starts on receipt of the
required written notice. It never permits ongoing exposure. Knowing
violations described in §6(b) and deliberate evasion have different
consequences. Compliant downstream users retain their direct grants.

## Crawlers on hosts you control

The reservation header is project-defined and carries no guarantee of
crawler recognition. On a dedicated host merge these groups into
[the root /robots.txt](https://www.rfc-editor.org/rfc/rfc9309.html).
Limit the paths on a shared host. Check for conflicting rules.

```text
User-agent: ClaudeBot
User-agent: Claude-User
User-agent: Claude-SearchBot
Disallow: /
```

This targets [Anthropic's training crawler, user fetcher and search crawler](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler).
It cannot set github.com's rules or prevent IDE uploads. Use access
controls for confidential material.

## History and provenance

New material in this revision uses MITNC-2.0 revision 2.2. This is an
independent revision by ming-own/mitnc. It is source-available and outside
the [OSI Open Source Definition, §5](https://opensource.org/osd). No reference
project or original author is claimed to endorse it.

| Earlier text | Pinned snapshot |
| --- | --- |
| [MITNC-1.0](LICENSES/MITNC-1.0.txt), Copyright (c) 2026 The Shop | [c60939f](https://github.com/ming-own/mitnc/tree/c60939f0d38bcd3368c16680de33d2cf96adb87a) |
| [Original MITNC-2.0](LICENSES/MITNC-2.0.txt), not revision 2.2 | [77a9ecc](https://github.com/ming-own/mitnc/tree/77a9eccb96c7d989120c5e2e2d8a30e373d75009) |
| [MITNC-2.1](LICENSES/MITNC-2.1.txt) | [1053c15](https://github.com/ming-own/mitnc/tree/1053c1595e3e595ecb3fcf2a971b95eb99b6b030) |

Keep all three archives when redistributing this template. The original
1.0 notice, grant and Section 2 and applicable 2.0 and 2.1 conditions
remain in effect for upstream material. An example or exception in this
revision does not change earlier rights or restrictions. The archives do
not apply their grants to unrelated projects adopting this text.

[GitHub platform grants](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#d-user-generated-content)
and statutory exceptions may apply independently. Obtain local legal
review before relying on a specific remedy.
