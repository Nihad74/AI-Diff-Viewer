# GitHub Checks and externally produced CI previews

**Research date:** 2026-08-03  
**Decision:** Treat a GitHub Check plus externally produced base and PR preview endpoints as the product boundary. Do not execute repository code and do not assume a first-party execution sandbox.

## Verdict

**Feasible, conditionally, with high confidence.** GitHub gives a GitHub App a supported way to publish a rich Check against a commit, and its Deployments model gives CI/deployment providers a supported place to publish a commit-associated environment URL. The application can therefore wait for two externally produced endpoints, make the agreed targeted HTTP requests, compare the responses, and report the result without cloning, building, or running repository code.

The boundary is not self-sufficient: GitHub does not guarantee that a repository creates two previews, that a provider records their URLs in GitHub, that a URL is reachable by machine credentials, or that base and PR previews represent the requested SHAs. Those are explicit integration prerequisites, not capabilities the product should silently replace.

## What GitHub guarantees

### Check publication and lifecycle

**Observed GitHub-native facts**

- Check-run write operations are available to GitHub Apps, and creating/updating a check run requires repository **Checks: write** permission. A run is created for a repository and `head_sha`; it can carry an `external_id`, `details_url`, status, conclusion, Markdown summary/text, images, and annotations. Annotations are limited to 50 per update request and append across updates. [REST check-run endpoints](https://docs.github.com/en/rest/checks/runs?apiVersion=2026-03-10)
- With the default automatic flow, a push creates a check suite and sends `check_suite.requested` to installed Apps with `checks:write`; the App then creates a run for the latest commit. A run can move through `queued`, `in_progress`, and `completed`. Only GitHub Actions can set `requested`, `waiting`, or `pending`. An incomplete run becomes `stale` after 14 days. Manual reruns produce `check_run.rerequested`; GitHub resets the suite, but the App must reset or replace its own run. [Checks guide](https://docs.github.com/en/rest/guides/using-the-rest-api-to-interact-with-checks?apiVersion=2026-03-10)
- A completed run requires a conclusion. Relevant values include `success`, `failure`, `neutral`, `action_required`, `cancelled`, `skipped`, and `timed_out`; only GitHub can assign `stale`. GitHub retains checks data for 400 days, archives it, then deletes it 10 days later. [Checks guide](https://docs.github.com/en/rest/guides/using-the-rest-api-to-interact-with-checks?apiVersion=2026-03-10)
- GitHub retains only 1,000 check runs with the same name in one suite, deleting older runs above that limit. [REST check-run endpoints](https://docs.github.com/en/rest/checks/runs?apiVersion=2026-03-10)

**Implications**

- Key each analysis by installation, repository, PR, PR head SHA, and contract revision; put a stable job identifier in `external_id`. A synchronize event for a new head SHA supersedes—not mutates—the old commit's result.
- Create a queued/in-progress Check promptly, then complete it deterministically. Never leave “preview unavailable” runs open for GitHub's 14-day stale transition.
- Treat `check_run.rerequested` as a new attempt against an immutable recorded input set (or explicitly refresh inputs and say so). Webhook handling must be idempotent because event delivery and manual redelivery can duplicate work.
- The Check is the durable GitHub-facing result. Annotations only make sense when a finding maps to a changed source path and line; response-level visual/API findings belong in the summary/details view.

### App authentication and event permissions

**Observed GitHub-native facts**

- An installation access token is bounded by the repositories and permissions granted to the installation, can be narrowed further when minted, and expires after one hour. [Installation access tokens](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app)
- Webhook payloads should be authenticated with the app webhook secret and `X-Hub-Signature-256`. [Validating webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries)
- GitHub does not automatically redeliver failed webhook deliveries; recent failed deliveries can be found and manually or programmatically redelivered. [Handling failed deliveries](https://docs.github.com/en/webhooks/using-webhooks/handling-failed-webhook-deliveries)

**Minimum GitHub App access**

| Capability | Repository permission | Event/API use |
|---|---|---|
| Publish and rerun the result | **Checks: write** | `check_suite`, `check_run`; create/update run |
| Resolve PR identity and exact base/head SHAs | **Pull requests: read** | `pull_request` opened/reopened/synchronize; get PR |
| Discover GitHub-native deployment records | **Deployments: read** | `deployment`, `deployment_status`; list deployments/statuses |
| Basic repository identity | **Metadata: read** | Granted as the baseline GitHub App repository permission |

Deployments permission is optional only when the repository supplies both URLs through an explicit integration contract. Contents write, Actions write, and Deployments write are not required for this boundary. Contents read may be required by the separate diff/input contract, but not to publish the Check or consume already supplied HTTP endpoints.

### Deployment and environment metadata

**Observed GitHub-native facts**

- A deployment identifies a specific `ref`/SHA and has `environment`, `transient_environment`, and `production_environment` metadata. Deployments can be filtered by `sha`, `ref`, `task`, or `environment`; listing requires **Deployments: read** for private repositories. GitHub explicitly states that it does not access the deployed servers. [REST deployments](https://docs.github.com/en/rest/deployments/deployments?apiVersion=2026-03-10)
- A deployment accumulates statuses such as `queued`, `in_progress`, `success`, `failure`, `error`, and `inactive`. A status can expose `environment_url` (the environment to access) and `log_url` (deployment output). Previous status records are retained for 90 days; the current deployment status remains. [REST deployment statuses](https://docs.github.com/en/rest/deployments/statuses?apiVersion=2026-03-10)
- GitHub emits `deployment_status` when a third party records a status; an `inactive` status does not trigger a GitHub Actions workflow. [Workflow events](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#deployment_status)
- Successful non-transient/non-production deployments of the same environment normally inactivate older ones. A transient environment explicitly means it will cease to exist, and `inactive` displays it as destroyed. [REST deployments](https://docs.github.com/en/rest/deployments/deployments?apiVersion=2026-03-10)

**Inference for this product**

- The strongest provider-neutral discovery record is: deployment SHA exactly equals the requested SHA; latest status is `success`; `environment_url` is a valid HTTPS URL; PR previews are marked transient/non-production where the producer supplies those flags. `log_url` is not the preview endpoint.
- Environment names are labels, not a semantic standard. “Preview”, “Production”, PR numbers in names, and base-branch aliases are provider/repository conventions. Never choose an endpoint from environment name alone.
- A moving production URL can be an explicitly configured base endpoint, but it cannot prove which base SHA it serves. For a commit-accurate comparison, require a deployment record or immutable URL tied to the captured base SHA.

## Fork behavior

**Observed GitHub-native facts**

- For fork PRs, `pull_request` events are sent to the base repository. In GitHub Actions triggered by `pull_request`, secrets other than `GITHUB_TOKEN` are not passed and the token is read-only. `pull_request_target` runs in the base context with elevated trust; GitHub warns that running untrusted PR code there can expose secrets or write privileges. [Workflow events and fork behavior](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request), [secure `pull_request_target` use](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target)
- The Checks API only detects pushes in the repository where the suite/run is created. A push to a fork branch is not detected and the Check API's `pull_requests` array is empty. [REST check-run endpoints](https://docs.github.com/en/rest/checks/runs?apiVersion=2026-03-10)

**Provider behavior is separate**

- Vercel says fork PR previews require authorization by a team member by default (Git Fork Protection), specifically to avoid leaking environment variables and OIDC tokens. [Vercel for GitHub](https://vercel.com/docs/git/vercel-for-github)
- Other CI/provider policies may require a maintainer approval, skip forks entirely, withhold deploy credentials, or publish a reduced-function preview. GitHub does not override those policies.

**Decision consequence**

Do not rely solely on `check_suite.requested` for fork PRs. Use the base repository's `pull_request` lifecycle as the canonical trigger and capture `base.sha`, `head.sha`, head repository identity, and PR number. The repository/provider must affirmatively produce an authorized fork preview. If it does not, complete the Check with an availability/configuration result rather than running the contributor's code.

The documentation establishes the missing automatic fork-push association but does not expressly guarantee every UI association when an App creates a base-repository check run for a fork head SHA. That exact behavior remains an API spike for the later verification-contract ticket; the contract should permit targeting GitHub's PR merge SHA if GitHub requires it while retaining the original head SHA as an analyzed-input invariant.

## Preview URL discovery: supported hierarchy

1. **Explicit repository/CI handoff (most portable).** CI provides `{role, sha, url, availability, authentication_profile}` to the App through an agreed authenticated callback or other declared contract. This is provider-neutral but is a product contract, not a GitHub feature.
2. **GitHub Deployments API (preferred native discovery).** Query deployments by exact SHA, inspect the newest statuses, require `success`, and take `environment_url`. Correlate by deployment/status ID and reject conflicting successful candidates unless repository configuration selects one.
3. **Provider API (adapter-specific).** Resolve a deployment using the provider's commit metadata and API credentials. For example, Vercel exposes a deployment lookup API, but its token/team/project identity and response semantics are Vercel-specific. [Vercel deployment lookup](https://vercel.com/docs/rest-api/reference/endpoints/deployments/get-a-deployment-by-id-or-url)
4. **Provider-published GitHub convention (advisory only).** A provider may publish a deployment, commit status/check `details_url`, or PR comment. Vercel documents Deployment API records, deployment-status events, PR comments, and commit statuses; it can disable deployment-status events and now also documents provider-specific `repository_dispatch` payloads containing a URL. [Vercel for GitHub](https://vercel.com/docs/git/vercel-for-github)
5. **Predictable URL convention (explicit opt-in only).** Netlify documents `deploy-preview-<PR>--<site>.netlify.app` and immutable deploy-ID permalinks, but the initial predictable URL returns 404 until ready and a site may disable previews. [Netlify Deploy Previews](https://docs.netlify.com/deploy/deploy-types/deploy-previews/)

Do not scrape PR comment prose, guess a domain from repository name, treat a Check `details_url` as the site, or accept the first deployment with a “preview-like” environment name. Those are mutable presentation conventions, not verified endpoint discovery.

## Provider examples are conventions, not GitHub promises

### Vercel

Vercel documents automatic preview deployment for pushes/PRs, a unique latest PR URL, PR comments, GitHub Deployments integration, commit statuses, and fork authorization. It also allows `deployment_status` emission to be disabled and recommends its own `repository_dispatch` events for some workflows. Therefore a Vercel integration can often use GitHub-native deployment metadata, but cannot assume it is enabled. [Vercel for GitHub](https://vercel.com/docs/git/vercel-for-github)

A protected Vercel deployment may accept an automation bypass secret in the `x-vercel-protection-bypass` header; optional cookie establishment supports subsequent browser requests. This credential and header are Vercel-specific and must be supplied by the repository owner, never inferred from GitHub credentials. [Vercel Protection Bypass for Automation](https://vercel.com/docs/deployment-protection/methods-to-bypass-deployment-protection/protection-bypass-automation)

### Netlify

Netlify documents automatic Deploy Previews for connected PRs when the base is a production branch or enabled branch-deploy branch. It publishes PR status and optionally a comment; the PR-number URL moves to the latest successful deploy, while a deploy-ID permalink is immutable. Previews may be disabled or deleted. [Netlify Deploy Previews](https://docs.netlify.com/deploy/deploy-types/deploy-previews/)

Netlify can protect previews with a shared password or team login/SSO. Team login requires membership and is not a generic machine credential. The repository must provide an automation-compatible credential/profile or leave the target publicly reachable; GitHub App installation tokens do not authenticate to Netlify. [Netlify Password Protection](https://docs.netlify.com/manage/security/secure-access-to-sites/password-protection)

## Authentication and request boundary

**Observed facts:** GitHub installation tokens authenticate GitHub API calls only. Preview access control is owned by the preview service/application. Vercel and Netlify demonstrate materially different mechanisms.

**Required product rule:** each endpoint declares one allowlisted authentication profile controlled by the repository owner (for example, no auth, fixed headers, or provider adapter). Secrets must never appear in Check output, `details_url`, query logs, screenshots, or provider URLs. Redirects must be revalidated so credentials are not forwarded to an untrusted origin. The application must not execute scripts or repository code merely to obtain a token.

## Minimum repository/CI assumptions

A repository is eligible only if all of the following hold:

1. The GitHub App is installed on the base repository with Checks: write and the read permissions needed by the selected trigger/discovery mode.
2. CI/provider code—not this product—builds and hosts both a base preview and a PR preview, including an explicitly approved policy for fork PRs.
3. Each endpoint is correlated to the exact captured commit SHA, or the repository explicitly accepts a moving base endpoint and the resulting weaker reproducibility.
4. Readiness is machine-observable via an explicit handoff or a successful deployment status with `environment_url`; there is a finite availability deadline.
5. Both endpoints are reachable from the product's HTTP client using supplied automation-compatible credentials, and their network/application policy permits the agreed targeted requests.
6. Preview lifetime covers discovery plus analysis. CI reports replacement, failure, cancellation, and teardown rather than leaving stale URLs looking ready.
7. The repository identifies which deployment to use when monorepos or multiple providers create more than one candidate per SHA.

If any assumption fails, the correct boundary behavior is an explicit non-analysis result; it is not to build the repository, guess an endpoint, weaken access control, or create a sandbox.

## Concrete inputs to the API-verification contract

The later ticket should make the following fields and invariants explicit.

### Immutable identity inputs

- GitHub host/API version, installation ID, repository ID and owner/name
- PR number; base repository ID; head repository ID (fork-aware)
- captured `base_sha`, `head_sha`, and optionally GitHub's `merge_commit_sha`
- trigger event/action and GitHub delivery ID
- analysis/check name, contract version, attempt ID, and superseded-at relation

### Endpoint inputs, once per role (`base`, `pr`)

- absolute HTTPS URL and discovery source (`explicit`, `github_deployment`, named provider adapter)
- asserted SHA plus evidence: deployment ID/status ID, provider deployment ID, or signed handoff ID
- environment name and `transient_environment`/`production_environment` when available
- readiness state and timestamp; expiry/teardown timestamp when known
- authentication profile reference (never the secret value), allowed origin(s), redirect policy
- repository-selected target/application identifier for monorepo ambiguity

### Required validation outcomes

- `ready`: exact SHA match, one selected candidate, successful readiness, reachable and authenticated
- `waiting`: not yet terminal and before deadline
- `unavailable`: no preview by deadline, disabled, not authorized for fork, inactive/deleted, or 404/410 after readiness checks
- `ambiguous`: multiple candidates without repository selection
- `mismatched`: endpoint evidence refers to another SHA or moving endpoint cannot meet strict mode
- `unauthorized`: 401/403/login HTML/auth redirect or missing credential profile
- `provider_failed`: deployment `failure`/`error`/cancelled equivalent
- `superseded`: PR head changed before publication
- `request_failed`: DNS/TLS/connect/timeout/redirect-policy failure, rate limit, or unexpected content contract

### Check-state mapping

- Create `queued`, move to `in_progress` only after inputs are selected, and always finish.
- Analysis differences map to the product's eventual pass/fail policy; infrastructure/configuration failures must be separately named in the summary and should use `neutral`, `action_required`, or `failure` only according to an explicit repository policy.
- Before completing, refetch the PR and refuse to publish a current-looking result if `head_sha` changed. Preserve the old commit's Check as superseded rather than rewriting history.
- Include the analyzed SHAs, endpoint evidence IDs (not secrets), discovery source, timestamps, and reason code in `output.summary`/`details_url` for auditability.

## Failure catalogue

| Failure | Boundary response |
|---|---|
| App uninstalled, repository access revoked, token expired, or permission reduced | Stop GitHub calls; remint only within the still-valid installation; complete later only if access returns |
| Webhook invalid/duplicate/missed | Reject invalid signature; deduplicate by delivery/event identity; reconcile because GitHub does not auto-redeliver |
| Preview never created or fork approval withheld | Finish as unavailable with the provider/repository prerequisite named |
| Deployment success has no `environment_url` | Continue only if another configured discovery source supplies a URL; never reinterpret `log_url` |
| Stale/moving URL serves a different SHA | Reject in strict mode; record mismatch evidence |
| Multiple deployments for one SHA | Apply repository-selected target; otherwise report ambiguous |
| Preview is queued | Wait only to configured deadline; do not leave the Check open indefinitely |
| Preview becomes inactive/deleted during analysis | Abort requests and report unavailable/superseded as appropriate |
| 401/403, login page, auth redirect | Report unauthorized; never publish or solicit credentials in the Check |
| 404 before documented readiness | Treat as waiting only while deployment is nonterminal; after success, classify by bounded retry policy in the later contract |
| 429/5xx/network timeout | Preserve as request/provider failure; any retry rules belong in the verification contract and must remain bounded |
| PR updated or closed mid-run | Cancel/supersede old-head work; do not attach its conclusion to the new head |

## Confidence and unresolved questions

**Confidence: high** for the conditional no-sandbox feasibility verdict and GitHub permission/lifecycle constraints; **medium** for uniform cross-provider discovery because provider integrations and repository settings are deliberately variable.

Unresolved items for the API-verification-contract ticket:

1. Empirically verify Check creation/PR UI and required-check association for a fork head SHA versus `merge_commit_sha`.
2. Select strict versus explicitly weaker behavior for moving base URLs.
3. Define the signed explicit-handoff schema and trust boundary.
4. Define endpoint readiness deadline, bounded HTTP retry rules, redirect/credential-origin policy, and final conclusion mapping.
5. Decide how a repository selects one app/site in monorepos and multiple-deployment cases.
6. Verify provider adapters and protection mechanisms against the repository's initially supported provider set; they are not part of GitHub's contract.

## Sources kept and excluded

**Kept:** GitHub REST Checks, Deployments, Actions event/security, GitHub App authentication, and webhook security/failure documentation because they are authoritative for native guarantees; Vercel and Netlify documentation because each is primary evidence for materially different provider conventions.

**Excluded:** blog tutorials, marketplace comparisons, inferred PR-comment formats, and undocumented URL patterns because they are neither stable contracts nor necessary to establish feasibility.
