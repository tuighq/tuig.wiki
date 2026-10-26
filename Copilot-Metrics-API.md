# Copilot metrics API

Research on whether Cairn can build an AI-impact feature on GitHub's Copilot data. First written 2026-10-26 from GitHub's documentation, then extended the same day by the spike in issue #52, which also inspected real public pull requests. Part of the wedge decision recorded on [[Competitor Analysis]].

## Summary

- **The API is generally available.** GitHub's changelog announced GA on 2026-02-27, and repository-level reports went GA on 2026-07-17.
- **A GitHub App can read it.** The "Organization Copilot metrics" read permission works with installation access tokens.
- **The report data is daily, at organisation and repository level.** It includes pull request metrics for Copilot-authored and Copilot-reviewed PRs, but it has no per-PR rows.
- **Per-PR attribution does not need that API.** Pull requests from the Copilot coding agent and reviews from Copilot code review are identifiable from ordinary GitHub data, which Cairn already receives through webhooks. This works without the metrics permission and without an organisation. See the spike results below.
- **"Copilot-assisted" work cannot be attributed reliably.** Completions and chat in an IDE leave no trace on a PR.
- **The legacy Copilot Metrics API is closed** (April 2026). Older tutorials describe an API that no longer exists.

## Spike results (issue #52)

### 1. Is the API generally available?

Yes. GitHub's [GA announcement](https://github.blog/changelog/2026-02-27-copilot-metrics-is-now-generally-available) (2026-02-27) lists the usage dashboards plus enterprise, organisation and user-level APIs as generally available, along with fine-grained access controls. The earlier [closing-down notice](https://github.blog/changelog/2026-01-29-closing-down-notice-of-legacy-copilot-metrics-apis/) called the replacement "public preview", so that wording is out of date. [Repository-level reports](https://github.blog/changelog/2026-07-17-repository-level-github-copilot-usage-metrics-generally-available/) went GA on 2026-07-17.

The announcement does not name a plan or licence tier. A third-party guide says organisation-level reporting works for all organisation types, including Free and Team, which I could not confirm from GitHub.

### 2. File format and schema

- **Delivery:** each call returns `download_links`, signed URLs that expire, plus `report_day` or `report_start_day` and `report_end_day`. Some day endpoints can return 204 with no content.
- **Format:** GitHub's reference describes the reports as NDJSON exports. The [example schema page](https://docs.github.com/en/copilot/reference/copilot-usage-metrics/example-schema) shows JSON arrays and does not say which it is, so a parser should accept both until a real file is inspected. No real report was downloaded, because that needs an organisation with Copilot.
- **Repository report (`repos-1-day`):** one row per repository with activity that day. Fields are `day`, `organization_id`, `enterprise_id` (when an enterprise owns the org), `repo_id` (integer), `repo_owner_name`, `repo_name`, `repo_visibility`, `pull_requests` and `pull_request_review_times`.
- **`pull_requests` object:** `total_created`, `total_reviewed`, `total_merged`, `total_created_by_copilot`, `total_merged_created_by_copilot`, `total_reviewed_by_copilot`, `total_merged_reviewed_by_copilot`, `median_minutes_to_merge`, `median_minutes_to_merge_copilot_authored` (not present in every row), `median_minutes_to_merge_copilot_reviewed`, `total_suggestions`, `total_applied_suggestions`, `total_copilot_suggestions`, `total_copilot_applied_suggestions` and `copilot_suggestions_by_comment_type`.
- **`pull_request_review_times`:** an array, empty when no qualifying PRs merged. Each item has `authored_by`, `reviewed_by`, `total_merged` and median and 90th-percentile minutes for ready-to-first-review, first-to-final-review and final-review-to-merge. The values of `authored_by` and `reviewed_by` are not documented.
- **Organisation aggregate (28-day example):** `day_totals` array, `organization_id`, `copilot_feature_engagement`, `report_start_day` and `report_end_day`. Each day entry has the same aggregate fields, including a `pull_requests` object and `totals_by_ide`, `totals_by_feature`, `totals_by_language_feature`, `totals_by_language_model` and others.
- **User reports (`users-1-day`, `users-28-day`):** one record per user, with `user_id` and `user_login`, activity and line counts, feature flags such as `used_agent` and `used_copilot_coding_agent`, and `ai_credits_used`.

`repo_id` is a GitHub repository id, so it can be joined to the repositories Cairn already tracks.

### 3. How Copilot-authored pull requests appear

Checked on 2026-10-26 against real public pull requests, using the GitHub REST API. I looked at three coding-agent PRs (two open, one merged) and one PR reviewed by Copilot. Webhook payloads were not captured in this spike, because that needs the app installed. GitHub's webhook `pull_request` object is expected to match the REST representation, but this is unverified.

| Signal | What was observed |
|---|---|
| Coding agent as PR author | `user.login` is `Copilot`, `user.type` is `Bot`, `user.id` is 198982749. The PR is opened as a draft, usually with a `[WIP]` title, and the assignees include `Copilot` and the human who assigned it |
| Coding agent commits | Author is the bot (`Copilot`, type `Bot`) and committer is `web-flow`. The first commit was "Initial plan", so a lead time that starts at the first commit would include agent planning time |
| Who merges | A human. In the merged example `merged_by` was a normal user, so the PR author stays `Copilot` while the merger is the person who accepted it |
| Branch name | Usually `copilot/...`, but one agent PR used a different branch name. **Branch prefix is not a reliable signal** |
| Copilot code review | Reviews come from a bot with id 175728472. The review shows login `copilot-pull-request-reviewer[bot]`, while a `/users` lookup for the same id returns login `Copilot`. **Match on the numeric id, not the login** |
| Copilot-assisted human PRs | The PR is authored by a human. In one squash-merged PR the commit message carried `Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>` trailers. That is a different id from the coding agent, so there are several Copilot identities |
| IDE completions and chat | Leave no trace on the PR, so they cannot be attributed |

Sample size is small (a handful of public PRs on one day), so these are patterns to test, not guarantees.

### Decision

- **Go: per-PR attribution of coding-agent-authored PRs and Copilot-reviewed PRs**, using known bot ids from Cairn's own webhook and event data. This is reliable in the samples, needs no extra permission, works for any repo including public and personal-account repos, and lets Cairn compute lead time, rework and change failure rate for agent-authored versus other PRs.
- **No-go: claiming coverage of "Copilot-assisted" work.** Co-author trailers give a partial, undercounted signal at best, so if shown it must be labelled as a lower bound.
- **Treat the metrics API as a second, optional source** for adoption and usage (active users, features, lines suggested and accepted) and for GitHub's own PR figures as a cross-check.

## Access to the metrics API

| Question | Answer |
|---|---|
| Endpoints | `/orgs/{org}/copilot/metrics/reports/...` with `organization-1-day`, `organization-28-day/latest`, `repos-1-day`, `users-1-day`, `users-28-day/latest` and `user-teams-1-day`. Enterprise equivalents are under `/enterprises/{enterprise}/copilot/metrics/reports/...` |
| GitHub App permission | "Organization Copilot metrics" (read), on the [permissions page for GitHub Apps](https://docs.github.com/en/rest/overview/permissions-required-for-github-apps). No additional permissions needed |
| Who can call it with a user token | Organisation owners, or users with the fine-grained "View Organization Copilot Metrics" permission |
| Prerequisite | The "Copilot usage metrics" policy must be enabled |
| History | Enterprise 1-day and user reports are available from 2025-10-10, with history up to one year. Retention for the organisation, repository and team reports is not stated |
| API version header | The docs recommend `X-GitHub-Api-Version: 2026-03-10` |
| Teams | The user-teams report maps users to teams, and joining it with user reports gives team metrics. Teams with fewer than 5 seated users are excluded. One vendor (Port) says team-level metrics are not supported in the new API, which I did not reconcile with GitHub's reference |

## Implications for Cairn

- **The AI-impact comparison can start from webhooks alone.** Agent-authored versus other PRs, and Copilot-reviewed versus not, need no Copilot permission and no organisation.
- **Dogfooding is easier than first thought.** Cairn's own repo can dogfood PR-level attribution if Copilot coding agent or code review is used on it. The metrics API still needs an organisation with Copilot seats (see issue #7).
- **Permission timing still matters if the API is used.** Adding a permission to a GitHub App later asks each installation owner to approve it (issue #12).
- **Privacy:** the user reports contain `user_login`. Cairn's aggregate-only principle means those reports should not be ingested in v1.
- **The audience for the API data is narrower.** Only organisations with Copilot, the policy enabled and an installer with the right permission will see it.
- **Competitors cover Copilot too.** Swarmia lists a GitHub Copilot integration. The differentiator is the join with DORA data from the same GitHub App.

## Unverified

- A real report file, since none was downloaded. Format (NDJSON or a JSON array) and exact field values are from documentation only.
- Webhook payloads for Copilot-authored PRs. The observations come from the REST API.
- Which Copilot plans include the metrics.
- The values of `authored_by` and `reviewed_by` in the review-times report.
- Whether squash-merging an agent PR preserves any Copilot attribution on the merged commit.
- Whether the bot ids are stable over time. They differ between the coding agent, the reviewer and the Copilot app.

## Sources

- [Copilot metrics is now generally available](https://github.blog/changelog/2026-02-27-copilot-metrics-is-now-generally-available)
- [Repository-level usage metrics generally available](https://github.blog/changelog/2026-07-17-repository-level-github-copilot-usage-metrics-generally-available/)
- [Closing down notice of legacy Copilot metrics APIs](https://github.blog/changelog/2026-01-29-closing-down-notice-of-legacy-copilot-metrics-apis/)
- [Copilot usage metrics REST endpoints](https://docs.github.com/en/rest/copilot/copilot-usage-metrics)
- [Copilot usage metrics reference](https://docs.github.com/en/copilot/reference/copilot-usage-metrics/copilot-usage-metrics) and [example schema](https://docs.github.com/en/copilot/reference/copilot-usage-metrics/example-schema)
- [Permissions required for GitHub Apps](https://docs.github.com/en/rest/overview/permissions-required-for-github-apps)
- Third-party: [Port](https://www.docs.port.io/build-your-software-catalog/sync-data-to-catalog/ai-agents/github-copilot) and [DX](https://docs.getdx.com/knowledgebase/legacy-github-copilot-api-migration/)
