# Copilot metrics API

Research on whether Cairn can build an AI-impact feature on GitHub's Copilot usage metrics. Checked on 2026-10-26 against GitHub's documentation, read through a summarising fetch tool. Part of the wedge decision recorded on [[Competitor Analysis]].

## Summary

- A **GitHub App can read the data.** GitHub's permissions page lists an "Organization Copilot metrics" read permission that works with installation access tokens.
- The data is **daily, organisation and repository level**, delivered as signed download links. It includes pull request metrics for Copilot-authored and Copilot-reviewed PRs.
- **The legacy Copilot Metrics API is closed** (April 2026). Older tutorials describe an API that no longer exists.
- **Limits:** only for organisations with Copilot, daily rather than per-PR granularity, Copilot only, and GA status unconfirmed.

## Access

| Question | Answer |
|---|---|
| Endpoints | `/orgs/{org}/copilot/metrics/reports/...` with `organization-1-day`, `organization-28-day/latest`, `repos-1-day`, `users-1-day`, `users-28-day/latest` and `user-teams-1-day`. The enterprise equivalents live under `/enterprises/{enterprise}/copilot/metrics/reports/...` |
| GitHub App permission | "Organization Copilot metrics" (read), on the [permissions page for GitHub Apps](https://docs.github.com/en/rest/overview/permissions-required-for-github-apps). No additional permissions needed |
| Who can call it with a user token | Organisation owners, or users with the fine-grained "View Organization Copilot Metrics" permission |
| Prerequisite | The "Copilot usage metrics" policy must be enabled (the docs state this for enterprise endpoints) |
| Delivery | Each call returns `download_links`, an array of signed URLs that expire. The files are fetched in a second step. A third-party guide says the files are NDJSON, which the GitHub docs page I read does not state |
| History | Enterprise 1-day and user reports are available from 2025-10-10, with history up to one year. The retention for the organisation, repository and team reports is not stated on the page I read |
| API version header | The docs recommend `X-GitHub-Api-Version: 2026-03-10` |

## Data available

From the [usage metrics reference](https://docs.github.com/en/copilot/reference/copilot-usage-metrics/copilot-usage-metrics):

- **Per user:** prompts, code generation and acceptance counts, lines suggested and added, flags for chat, agent, CLI, coding agent and code review use, and AI credits used.
- **Per organisation:** daily, weekly and monthly active users by feature, totals by IDE, language, model and feature, and an AI adoption phase breakdown.
- **Pull requests (organisation and repository level):** created, reviewed, merged, suggestions and applied suggestions. Copilot-specific fields include `total_created_by_copilot`, `total_merged_created_by_copilot`, `total_reviewed_by_copilot`, `median_minutes_to_merge`, `median_minutes_to_merge_copilot_authored` and `median_minutes_to_merge_copilot_reviewed`.
- **Review stage times (repository reports):** median and 90th percentile for ready-to-first-review, first-to-final-review and final-review-to-merge. These cover human-reviewed PRs only.
- **Per repository:** one row per repository with pull request activity that day, including its visibility.
- **Per team:** the user-teams report maps users to teams, and joining it with the user report gives team metrics. Teams with fewer than 5 seated users are excluded.

## Status of the legacy APIs

GitHub's [closing-down notice](https://github.blog/changelog/2026-01-29-closing-down-notice-of-legacy-copilot-metrics-apis/) (2026-01-29) set these dates:

- 2026-03-02: user-level feature engagement metrics API and Direct Data Access API.
- 2026-04-02: Copilot Metrics API.

The notice described the replacement endpoints as in public preview, with general availability "in the near future". The current docs show no preview notice, but I did not find an explicit GA announcement. One vendor (Port) says team-level metrics are not supported in the new API, while GitHub's reference describes the user-teams report. I did not reconcile the two.

## Implications for Cairn

- The data fits a "Copilot adoption versus delivery performance" view. Daily repository-level pull request fields can sit alongside Cairn's own deployment and lead-time series.
- **Per-PR attribution is not in these reports.** Comparing Copilot-authored changes to others at PR level would need Cairn's own event data. How Copilot-authored PRs show up in webhooks has not been checked.
- **Permission timing matters.** Adding a permission to a GitHub App later asks each installation owner to approve it. Decide whether to request "Organization Copilot metrics" at registration (issue #12).
- **Dogfooding needs an organisation.** The API is organisation-level, so Cairn can only measure its own Copilot use from an organisation with Copilot seats, not from a personal account repo (see the repo-home decision in issue #7).
- **The audience is narrower.** Only organisations with Copilot, the policy enabled, and an installer with the right permission will see anything. The product needs clear empty states for the rest.
- **Competitors cover Copilot too.** Swarmia lists a GitHub Copilot integration. The differentiator is the join with DORA data from the same GitHub App, not the Copilot data alone.

## Unverified

- Whether the usage metrics API is generally available.
- The exact file format and schema of the report files.
- How Copilot-authored pull requests appear in webhook payloads.
- Which Copilot plans include the metrics, since the pages I read refer only to "licensed" users.
- The last 2,000 characters of the permissions page and the last 18,000 of the metrics reference were not read.

## Sources

- [Copilot usage metrics REST endpoints](https://docs.github.com/en/rest/copilot/copilot-usage-metrics)
- [Copilot usage metrics reference](https://docs.github.com/en/copilot/reference/copilot-usage-metrics/copilot-usage-metrics)
- [Permissions required for GitHub Apps](https://docs.github.com/en/rest/overview/permissions-required-for-github-apps)
- [Closing down notice of legacy Copilot metrics APIs](https://github.blog/changelog/2026-01-29-closing-down-notice-of-legacy-copilot-metrics-apis/)
- [Port: GitHub Copilot integration](https://www.docs.port.io/build-your-software-catalog/sync-data-to-catalog/ai-agents/github-copilot) and [DX: legacy Copilot API migration](https://docs.getdx.com/knowledgebase/legacy-github-copilot-api-migration/) (third-party)
