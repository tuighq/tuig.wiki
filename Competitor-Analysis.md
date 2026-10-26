# Competitor and pricing check

Research for issue #3. Checked on 2026-10-26. Pricing and feature claims come from vendor pages read through a summarising fetch tool, so treat exact figures as "as reported on that date" and re-check before relying on them.

## Summary

- **Four Keys is not a competitor.** It is archived and unmaintained, and tied to a Google Cloud stack.
- **Middleware is a direct competitor** that was not in the original list. It is open source (Apache-2.0) **and** has a hosted cloud app with a free 15-day trial, so it already combines the two things Cairn planned to combine. It also self-hosts with a single `docker run`.
- **Apache DevLake is the other open-source option.** It is broader and heavier, with a multi-step self-hosted setup.
- **Open source plus hosted is not an open gap.** Middleware occupies it. Cairn would need a sharper reason to exist.
- **The "free tier" idea needs rethinking.** Swarmia is free for up to 9 developers, so a free tier for small teams does not differentiate.
- **DORA has changed.** DORA now lists five metrics, not four (the rename came in 2023 and the fifth metric in 2024). Cairn's plan, and Middleware's README and site ("4 key DORA metrics"), use the older four-metric version.
- **All three commercial tools are leaning into AI-impact measurement.** DORA on its own is becoming a baseline feature.

## Comparison

| | Type | Openness | Setup | Price (as reported) | DORA coverage |
|---|---|---|---|---|---|
| **DX** | Commercial, enterprise | Closed | Demo-led sales | Not published. A third-party source reports a median annual contract value around $53,760 (unverified, from a competitor's guide) | Not on its homepage. Its Core 4 framework says it encapsulates DORA, SPACE and DevEx. System-based Core 4 metrics need its Data Cloud |
| **LinearB** | Commercial | Closed | Free trial (45 days, no card) or "talk to an expert" | Essentials $29/dev/month, listed for teams of 50+ and GitHub Cloud only. Enterprise $59/dev/month, listed for 100+. Annual billing. No free tier | DORA listed under developer productivity insights, apparently in both tiers |
| **Swarmia** | Commercial | Closed | Self-serve trials on some plans, demo for Standard and Enterprise | Free up to 9 developers. Standard $45/dev/month, Enterprise $55. Add-ons: Productivity & AI impact $23 (includes DORA), developer surveys $9, AI adoption & cost $5, software capitalization $18 | Change lead time, deployment frequency, change failure rate and MTTR in the Productivity & AI impact plan |
| **Middleware** | Open-source platform with a hosted cloud app | Apache-2.0 | Hosted: self-serve login or a requested walkthrough. Self-host: one `docker run` command with a Postgres volume | Free to self-host. Hosted: free 15-day trial, no card. Paid prices not shown on its homepage (not checked further) | Says it tracks "4 key DORA metrics", with MTTR in its README |
| **Apache DevLake** | Open-source data platform | Apache-2.0 (Apache project) | Docker Compose or Helm, then a configuration UI "blueprint" for each connection, with Grafana dashboards | Free to self-host | DORA plus other prebuilt dashboards, and custom SQL |
| **Google Four Keys** | Reference project | Apache-2.0 | Cloud Run, Pub/Sub and BigQuery on Google Cloud | Free, but you pay for the cloud resources | Four metrics |

## Open-source activity (from the GitHub API, 2026-10-26)

| Repo | Stars | Created | Last push | Latest release | Open issues |
|---|---|---|---|---|---|
| apache/devlake | 3,179 | 2021-07 | 2026-10-26 | v1.0.3-beta18 (2026-09-27) | 44 |
| middlewarehq/middleware | 1,632 | 2024-04 | 2026-08-03 | 0.3.1 (2025-05-30) | 43 |
| dora-team/fourkeys | 2,236 | n/a | 2024-01-23 | n/a | archived |

Notes:
- DevLake is very active but still ships beta release tags.
- Middleware's last tagged release is about 17 months old, though the repo has been pushed to more recently. That points to a slower-moving project, not a dead one.
- Four Keys' README says the repository "is not currently maintained". It also notes that projects with releases but no deployments, such as libraries, work poorly because of how GitHub and GitLab present release data. Cairn's configurable deploy rule is aimed at exactly this problem.

## The DORA definition has changed

The [DORA metrics guide](https://dora.dev/guides/dora-metrics/) (page last updated 2026-01-05) lists **five** metrics in two groups:

- **Throughput:** change lead time, deployment frequency, failed deployment recovery time.
- **Instability:** change fail rate, deployment rework rate.

The [DORA history page](https://dora.dev/guides/dora-metrics/history/) says:
- **2023:** "mean time to recover" became "failed deployment recovery time". The new definition covers only recovery from impairments caused by a change, not external events such as a data centre outage.
- **2024:** deployment rework rate was added as a fifth metric. DORA had been treating change fail rate as a proxy for rework, and added the new metric to test that idea.

Neither DORA page mentions low, medium, high or elite performance tiers. One third-party article says the tiers were removed, but I could not confirm that from DORA's pages. The 2023 and 2024 reports would settle it.

Implications for Cairn:
- Time to restore should become **failed deployment recovery time**, which is measured per failed deployment rather than per incident.
- **Deployment rework rate** is new. It is the share of deployments that are unplanned and result from a production incident.
- Displaying "DORA bands" (issue #31) may be out of date. Verify the current guidance before building it.
- Middleware still documents the older four-metric version, so being current is a small, real point of difference.

## Wedge assessment

The original wedge was install time, price and open source.

| Claim | Verdict |
|---|---|
| **Install time** | Weakened. DevLake needs Compose or Helm plus a blueprint per connection, so a hosted app beats it. But Middleware's hosted cloud app already offers a self-serve login and a 15-day trial. Cairn would need to be measurably faster to first chart, which is testable but unproven. |
| **Price** | Weakened for small teams, and unknown against Middleware. Swarmia is free up to 9 developers. Larger teams pay $23 to $45 per developer per month for Swarmia, and LinearB's listed tiers start at 50+ developers. Middleware's paid prices were not found. There may be room for a cheaper DORA-only product for teams of roughly 10 to 50, but that is a hypothesis. |
| **Open source** | Not a differentiator. Middleware and DevLake are both Apache-2.0, and Middleware also has a hosted app. |

Overall: **the wedge as originally stated is not confirmed.** The open space that remains is narrower than "an open-source DX alternative". Candidate differentiators to test, not decisions:
- **Currency with DORA.** Cairn could implement the current five-metric definitions (including failed deployment recovery time and rework rate), while Middleware's README and site still say four with MTTR. This is real but small, and a competitor can copy it quickly.
- **Transparency of the numbers.** The "preview what this rule counts" view and per-repo deploy rules, which address the weakness Four Keys itself documents for repos with releases but no deployments.
- **A free tier for public repositories.** Swarmia's team-size limit doesn't address open-source maintainers, but DevLake already targets them.
- **A different centre of gravity.** LinearB, Swarmia and DX all emphasise AI-impact measurement, which suggests DORA alone is commoditising. Earlier in this project an AI-tooling usage dashboard was the top-ranked idea, and this research makes that comparison worth revisiting.

Paul should decide whether to keep going with the DORA-first plan, narrow it to one of the differentiators above, or revisit the earlier alternatives.

## Wedge decision (2026-10-26)

Paul decided the wedge is **tight GitHub integration**: GitHub only, delivered as a GitHub App, using GitHub-native data. Two differentiators were chosen from the candidates above:

1. **Currency with DORA.** Implement the current five-metric definitions, including failed deployment recovery time and deployment rework rate.
2. **AI impact using Copilot metrics.** Join Copilot data with Cairn's own DORA data. The spike (issue #52) found that PR-level attribution comes from webhook events, with GitHub's Copilot usage metrics API as an optional second source for adoption and usage. Details are on [[Copilot Metrics API]].

Not selected for now: transparency of the numbers as a headline differentiator, and a free tier for public repositories. The "preview what this rule counts" view stays in the plan as a trust feature.

The consequence for scope is that sources other than GitHub (GitLab, Jira, incident tools) stay out of v1, as already planned.

## What I could not verify

- DX's actual prices. The only figure is a competitor's secondary source.
- Middleware's paid prices. Its homepage links to a pricing page that I did not fetch.
- Exact numbers of data sources for DevLake and Middleware.
- Whether LinearB's "50+" and "100+" figures are hard minimums or recommendations.
- Whether the DORA performance tiers were formally retired.
- Whether Middleware's hosted app is as quick to first chart as its self-hosted one, since I did not try either.

## Sources

- [DX](https://getdx.com) and a [third-party DX pricing guide](https://blog.exceeds.ai/dx-competitor-pricing-2026)
- [LinearB pricing](https://linearb.io/pricing)
- [Swarmia pricing](https://www.swarmia.com/pricing/)
- [Middleware](https://middlewarehq.com) and [Middleware on GitHub](https://github.com/middlewarehq/middleware)
- [Apache DevLake on GitHub](https://github.com/apache/devlake)
- [Google Four Keys on GitHub](https://github.com/dora-team/fourkeys)
- [DORA metrics guide](https://dora.dev/guides/dora-metrics/) and [DORA metrics history](https://dora.dev/guides/dora-metrics/history/)
- [Typo: Best DORA metrics trackers for 2026](https://typoapp.io/blog/dora-metrics-trackers)
