# Licence decision

Research for issue #6. Checked on 2026-10-26. This is research, not legal advice.

## Decision (2026-10-26)

**Status: decided.** Paul chose **AGPLv3 for the whole repository** and **DCO sign-off** for contributions, as recommended below. The `LICENSE` and `CONTRIBUTING.md` files were added to the repository, and GitHub detects the licence as AGPL-3.0. No commercial `ee` directory for now.

Still to do outside the repo: check employment-contract IP and outside-work clauses, and write a trademark policy after the search in issue #5.

## Summary

- **Recommendation: AGPLv3 for the whole repository to start with, no commercial directory yet, and DCO sign-off for contributions.**
- **One claim in issue #6 is overstated.** AGPLv3 does not stop another company hosting unmodified Cairn as a competing service. Its network clause requires anyone who runs a *modified* version for users over a network to offer those users the source. The protection is practical (many large companies avoid AGPL code, and proprietary forks are blocked), not a legal bar on hosting.
- **Only a source-available licence legally restricts competing hosting.** That conflicts with presenting Cairn as an open-source alternative.
- **Cairn's difference from Middleware and DevLake is the product, not the licence.** Both are Apache-2.0.

## Options

| Option | What it is | Fits Cairn when | Cost |
|---|---|---|---|
| **A. AGPLv3** | OSI-approved copyleft with a network-use clause. Modified versions run as a service must offer their source to users | You want a credible open-source project, no proprietary forks, and a licence that deters large vendors without banning hosting | Some companies ban AGPL outright. Does not stop hosting of unmodified code |
| **B. AGPLv3 plus a commercial licence for an `ee` directory** | Open core. Most code AGPLv3, some directories under a paid licence | You expect enterprise-only features (SSO, audit logs) that you want to sell | Needs contributor terms that let you license contributions commercially (a CLA). More complexity, and a visible two-tier project |
| **C. Apache-2.0 or MIT** | Permissive. Anyone can use, modify, host or close the code | Maximum adoption and contributions matter more than protection | No protection against a competitor hosting or forking it closed |
| **D. FSL (Fair Source)** | Source-available. Restricts use that "undermines its producer" and converts each version to Apache-2.0 or MIT after two years | Protecting the hosted business legally matters most | Not open source by its own framing, so "open-source alternative" would be inaccurate. Likely to put off the build-in-public and contributor audience |

## Evidence

- **Dub is not pure AGPL.** Its `LICENSE.md` says most content is AGPLv3, while files under the `(ee)` directories use a separate Commercial License. That licence says the software may only be used in production with a valid subscription. GitHub reports Dub's licence as `NOASSERTION` for this reason. Dub's contribution terms were not found.
- **Peers:** Plausible Analytics is plain AGPL-3.0. Infisical also shows `NOASSERTION`, which suggests a mixed licence. Middleware and Apache DevLake are Apache-2.0.
- **AGPL and large companies:** Google's [policy](https://opensource.google/documentation/reference/using/agpl-policy) bans AGPL-licensed code outright, citing the network-use obligation and the risk of accidental dependencies. Cairn's likely customers (small and mid-sized teams) are less affected, but some will have similar rules.
- **Licence changes are costly.** Redis moved to source-available terms in 2024, then returned to AGPLv3 in May 2025 after a community fork gained backing (from secondary press coverage, not verified at the source). This supports choosing carefully now, since reversals are possible but expensive.
- **FSL:** per [fsl.software](https://fsl.software/), "You can do anything with FSL software except undermine its producer", and each version converts to Apache-2.0 or MIT after two years. The page does not define "competing use" precisely.

## Contribution terms

| Option | Effect |
|---|---|
| **DCO** (a sign-off on each commit) | Lightweight and contributor-friendly. Contributors keep their copyright, so relicensing the whole project later would need their consent |
| **CLA** | Lets the owner relicense or dual-license contributions. Adds friction for contributors and needs a signing process |
| **None** | Not recommended. Contribution terms are unclear |

While Paul is the only author he holds all the copyright and can relicense freely. The choice only bites once the first outside contribution is merged.

If option B (an `ee` directory) is ever wanted, new code written entirely by the owner can be placed under a commercial licence later, but outside contributions to that directory would need a CLA.

## Things to check regardless of the choice

- **Employment terms.** A licence assumes the licensor owns the copyright. Check any IP assignment or outside-work clauses in your employment contract before publishing. This is especially relevant for a developer-productivity product built by an engineering manager.
- **Trademark.** A copyright licence does not grant rights to the name. A short trademark policy for "Cairn" should follow the trademark search in issue #5.
- **Dependency licences.** AGPLv3 can include MIT, BSD and Apache-2.0 dependencies. Check for GPL-2.0-only or other incompatible dependencies once there are any.
- **Hosted service.** Running Cairn's own hosted service as the copyright holder is unaffected by AGPL's network clause.

## Unverified

- Dub's contribution terms and how it handles contributions to its `ee` directories.
- Details of the Redis licensing history beyond secondary reports.
- How any specific customer's open-source policy treats AGPL.
- Legal effect of any licence in the UK. This page is not legal advice.

## Sources

- [Dub LICENSE.md](https://github.com/dubinc/dub/blob/main/LICENSE.md) and its [commercial licence](https://github.com/dubinc/dub/tree/main/apps/web/app/(ee))
- [Google open source: AGPL policy](https://opensource.google/documentation/reference/using/agpl-policy)
- [Functional Source License](https://fsl.software/)
- [Plausible Analytics](https://github.com/plausible/analytics), [Middleware](https://github.com/middlewarehq/middleware) and [Apache DevLake](https://github.com/apache/devlake) on GitHub
- [Redis returns to open source](https://thenewstack.io/redis-is-open-source-again) (secondary)
