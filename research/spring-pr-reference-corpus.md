# Spring Boot REST pull-request reference corpus

## Decision

Use three merged pull requests as the primary corpus for the first review-map prototype and comprehension experiment:

1. [spring-petclinic-rest #328 — owner pagination](https://github.com/spring-petclinic/spring-petclinic-rest/pull/328)
2. [spring-petclinic-rest #306 — safe API error details](https://github.com/spring-petclinic/spring-petclinic-rest/pull/306)
3. [spring-petclinic-rest #295 — pet-age validation](https://github.com/spring-petclinic/spring-petclinic-rest/pull/295)

Keep [#77 — nested visit creation](https://github.com/spring-petclinic/spring-petclinic-rest/pull/77) as a reserve mutation-oriented case. The primary three are recent, bounded, test-bearing changes with complementary shapes: a broad read path, a cross-cutting failure contract, and an API-contract-driven validation rule. #77 is valuable but its 2021 baseline creates materially more reproduction drift.

**Confidence: high** that all four changes are public, merged, source-verifiable, and representative of distinct review-map shapes; **medium-high** that the primary three can still be rebuilt without adjustments, because this research inspected immutable diffs and repository documentation but did not execute historical builds.

## Selection boundary and method

The product boundary is comprehension of conventional Spring Boot REST diffs: reconstruct intent, trace before/after HTTP behavior, and connect contract, controller, service/transaction, persistence, security context, and tests. It is not a framework benchmark or a representative sample of all Spring architectures.

The candidates were screened for:

- a merged public PR and immutable base/head SHAs;
- approximately 75–350 changed lines, with enough semantic breadth for a map but not a wholesale rewrite;
- an explicit HTTP or business behavior change;
- production code plus tests, preferably with an OpenAPI contract or persistence boundary;
- intent recoverable from the PR description, diff, and tests;
- a conventional, licensed Spring Boot REST repository.

Using one repository for the first corpus is deliberate: it holds domain vocabulary, license, build style, and framework conventions constant while the change shape varies. That reduces confounds in a small comprehension experiment. A later corpus should add a second maintained application before making claims about cross-project generality.

## Repository and license context

All selections come from [`spring-petclinic/spring-petclinic-rest`](https://github.com/spring-petclinic/spring-petclinic-rest), which describes itself as the REST-only backend of Spring PetClinic. Its documentation identifies REST controllers, a clinic service, JDBC/JPA/Spring Data JPA repositories, tests, an OpenAPI-first contract, build-time generated DTO/API types, optional role-based Basic Authentication, and H2/HSQLDB/MySQL/PostgreSQL profiles ([repository README](https://github.com/spring-petclinic/spring-petclinic-rest/blob/master/readme.md)). GitHub reports the repository as unarchived and licensed under Apache-2.0; the license text is public in [`LICENSE.txt`](https://github.com/spring-petclinic/spring-petclinic-rest/blob/master/LICENSE.txt). For a commit-pinned license reference, see [`LICENSE.txt` at #328's merge commit](https://github.com/spring-petclinic/spring-petclinic-rest/blob/4020fdbca5eaaa0ab63763f576af47bf8233c923/LICENSE.txt).

**Observed fact:** the README says generated DTOs and API interfaces are written to `target/generated-sources` during the Maven build. This matters because a review map must make generated-but-uncommitted types legible without pretending they were edited in the PR.

**Inference:** the consistent repository makes within-corpus comparisons stronger, but limits external validity. This trade-off is appropriate for an initial prototype, not for a final benchmark.

## Selected pull requests

### 1. Primary: #328 — owner pagination

- **PR:** [Add pagination support for listing owners via REST API](https://github.com/spring-petclinic/spring-petclinic-rest/pull/328)
- **Immutable comparison:** [`32d530b`…`f2670f9`](https://github.com/spring-petclinic/spring-petclinic-rest/compare/32d530bf420ffdfb6c2b091dced7d91c2a2b663e...f2670f9603d7885d2545c7079bf92c34e8d0236f)
- **Merged:** 2026-05-24; merge commit [`4020fdb`](https://github.com/spring-petclinic/spring-petclinic-rest/commit/4020fdbca5eaaa0ab63763f576af47bf8233c923)
- **Size:** 11 files, +302/−1, 2 commits.

**Observed before/after behavior.** The existing unpaginated `/api/owners` response remains unchanged. A new `GET /api/v2/owners?page=0&size=20` response returns an `OwnerPage`, optionally filtered by `lastName`. The diff extends the OpenAPI document and mapping, controller, service API, a read-only transactional service implementation, the repository interface, all three JDBC/JPA/Spring Data JPA implementations, controller tests, and service tests ([PR files](https://github.com/spring-petclinic/spring-petclinic-rest/pull/328/files)).

**Why representative.** This is the strongest broad cross-layer case. It requires a reviewer to trace an HTTP query through generated API types, page mapping, transaction semantics, repository abstraction, three different persistence strategies, and tests, while also noticing the backward-compatibility decision to add `/v2` instead of changing `/api/owners`.

**Expected analysis challenges.** The same logical operation has materially different implementations: explicit count/data queries in JDBC, JPA pagination, and Spring Data conventions. The OpenAPI change creates generated types that are absent from the committed diff. Correct analysis must separate behavior shared across profiles from profile-specific mechanics and must preserve the old endpoint's compatibility guarantee.

**Reproducibility/longevity risk.** Low-to-medium. It is recent and test-bearing, but complete reproduction depends on Maven code generation and profile selection. The three persistence paths make a single default-profile run insufficient evidence for all implementations.

### 2. Primary: #306 — safe API error details

- **PR:** [Fix #305: Sanitize error details and add validation tests for owner pets](https://github.com/spring-petclinic/spring-petclinic-rest/pull/306)
- **Immutable comparison:** [`c04a4a5`…`9d3c02b`](https://github.com/spring-petclinic/spring-petclinic-rest/compare/c04a4a587e3c9c89c6e89185fa30a921051e41a9...9d3c02bf9bb52b22c058b3e6d811c55771897c67)
- **Merged:** 2026-03-30; merge commit [`45f53e6`](https://github.com/spring-petclinic/spring-petclinic-rest/commit/45f53e6398e6b3c566caf40c5799cdcfe1fcb389)
- **Size:** 2 files, +165/−25, 6 commits.

**Observed before/after behavior.** Global exception handling stops returning low-level exception details for unexpected failures, invalid requests, and data-integrity failures. It emits stable generic client messages, always supplies `schemaValidationErrors` (populated for bean-validation failures), and logs diagnostic detail server-side. Controller tests assert the response structure and explicitly inject a persistence-flavored exception containing sensitive text to verify it does not reach the client ([PR description and files](https://github.com/spring-petclinic/spring-petclinic-rest/pull/306/files)). Tests execute under an `OWNER_ADMIN` mock user, so the failure contract is exercised in the secured controller-test context.

**Why representative.** This is a compact but semantically cross-cutting security and API-contract change: one advice class affects many controllers and error paths, while the test file supplies concrete observable examples. It tests whether a review map can show wide runtime impact without equating file count with importance.

**Expected analysis challenges.** The diff is only two files, but the advice is global. A useful analysis must distinguish client-visible detail from server-only logging, preserve exception-to-status mappings, and infer the broad controller blast radius without claiming every endpoint was directly tested. The six-commit history also contains review evolution that a final squash-like diff hides.

**Reproducibility/longevity risk.** Low-to-medium. The PR is recent and the tests are self-contained MockMvc-style controller tests, but mocked service failures do not prove behavior for every real database driver or every endpoint. Logging output is not asserted by the client-contract tests.

### 3. Primary: #295 — pet-age validation

- **PR:** [Missing business validation on pet birth date](https://github.com/spring-petclinic/spring-petclinic-rest/pull/295)
- **Immutable comparison:** [`68921fd`…`13789d0`](https://github.com/spring-petclinic/spring-petclinic-rest/compare/68921fdca0200e625c1766999941ecbdb23be279...13789d0597ff1bc0e5271a1f01482f02bfdf3cab)
- **Merged:** 2026-03-15; merge commit [`1847080`](https://github.com/spring-petclinic/spring-petclinic-rest/commit/18470806224c765f411dda7912b1a6e9446956d9)
- **Size:** 5 files, +123/−4, 1 commit.

**Observed before/after behavior.** Pet birth dates are constrained to not be in the future and not be more than 50 years old. The PR adds a custom Bean Validation annotation and validator, wires that annotation into the OpenAPI schema using `x-field-extra-annotation`, adjusts owner-controller validation flow, and adds focused boundary-oriented validator tests ([PR description and files](https://github.com/spring-petclinic/spring-petclinic-rest/pull/295/files)).

**Why representative.** This is a medium, rule-centric change whose route into runtime behavior is non-obvious: OpenAPI metadata produces a validation annotation on a generated DTO, which controller validation then invokes before persistence. It exercises contract, generated code, controller behavior, domain policy, and tests without a large file graph.

**Expected analysis challenges.** A textual diff viewer can miss the causal link from a vendor extension in YAML to generated Java and then to request rejection. Date boundaries, clock dependence, and null-handling need careful reading of the validator/tests. The rule is enforced at the REST validation boundary rather than encoded in the persistence model.

**Reproducibility/longevity risk.** Medium. Maven/OpenAPI generation is essential, and time-sensitive tests or semantics can drift if they rely on the system date. The tests directly cover the validator, not a full request-through-database path.

### 4. Reserve: #77 — nested visit creation

- **PR:** [Implement `/owners/{ownerId}/pets/{petId}/visits`](https://github.com/spring-petclinic/spring-petclinic-rest/pull/77)
- **Immutable comparison:** [`a3f67a9`…`b04003e`](https://github.com/spring-petclinic/spring-petclinic-rest/compare/a3f67a91e39b8c15948a345d7f3b9dfbb57c3924...b04003e98905014f124958cc3b6cafff4943f6c4)
- **Merged:** 2021-12-30; merge commit [`ba1f58b`](https://github.com/spring-petclinic/spring-petclinic-rest/commit/ba1f58be1a4df8c007ba90353739981988045847)
- **Size:** 5 files, +76/−8, 1 commit.

**Observed before/after behavior.** A nested POST route creates a visit for a pet owned by a particular owner, saves it through `ClinicService`, and returns `201 Created` with a `Location` header. The change updates visit mapping, the owner controller, OpenAPI, and owner/visit controller tests; the tests use an `OWNER_ADMIN` mock user ([PR files](https://github.com/spring-petclinic/spring-petclinic-rest/pull/77/files)).

**Why representative.** Unlike the read-only pagination case, this is a mutation with hierarchical resource identity, DTO/entity mapping, persistence, authorization context, and response metadata. It is a useful reserve for testing whether a review map explains ownership checks and the save path.

**Expected analysis challenges.** The controller coordinates owner/pet lookup, mapping, save, and response construction, so the true invariants are distributed rather than expressed as a single domain operation. The diff also repairs test annotations/serialization details alongside the feature, adding noise to intent reconstruction.

**Reproducibility/longevity risk.** Medium-to-high. The immutable source remains available, but the baseline predates several major Spring Boot and Java migrations. Historical dependency resolution and toolchain compatibility are more likely to fail than for the 2026 cases, and the PR description itself is empty.

## Coverage matrix

| Change | HTTP contract | Controller/advice | Service/transaction | Persistence | Authorization/security | Tests | Distinct shape |
|---|---:|---:|---:|---:|---:|---:|---|
| #328 pagination | Yes | Yes | Yes, read-only transaction | Yes, 3 implementations | Secured test context | Controller + service | Backward-compatible cross-layer query |
| #306 safe errors | Yes | Global advice | Mocked failure boundary | Data-integrity/persistence failure surfaced | Prevents information disclosure; secured test context | Controller contract | Cross-cutting failure semantics |
| #295 age rule | OpenAPI + generated annotation | Yes | Indirect | Rejects before persistence | No authorization change | Validator unit tests | Generated-contract validation |
| #77 nested visit | Yes | Yes | Save via service | Mutation | Secured test context | Controller tests | Hierarchical resource creation |

**Observed fact:** none of the selected PRs changes an authorization policy or a schema-migration tool. Authorization appears as execution context in the controller tests, and persistence/schema consequences appear in service/repository paths.

**Practical implication:** the corpus is suitable for the agreed prototype boundary, but must not be used to claim that the product has been evaluated on role-policy diffs or Flyway/Liquibase migrations. Those remain separate corpus gaps.

## Exclusions

- [#329, pet pagination](https://github.com/spring-petclinic/spring-petclinic-rest/pull/329) is credible and broad, but duplicates #328's pagination shape and would overweight one feature family.
- [#228, BCrypt password encoder and seed/schema updates](https://github.com/spring-petclinic/spring-petclinic-rest/pull/228) has useful security and multi-database context, but at +16/−13 with no changed tests it is too small and weakly evidenced for the medium-sized core corpus.
- [#309, idempotent PostgreSQL admin seed](https://github.com/spring-petclinic/spring-petclinic-rest/pull/309) is an understandable persistence fix, but it changes one SQL file by four lines and has no test change; it is better as a micro-diff than a comprehension experiment.
- [#175, ProblemDetail adoption](https://github.com/spring-petclinic/spring-petclinic-rest/pull/175) changes the public error contract substantially, but lacks tests in the PR. #306 offers a better-evidenced error-contract case.
- [#289, Spring Boot 4 migration](https://github.com/spring-petclinic/spring-petclinic-rest/pull/289) is broad dependency/framework migration work rather than a reconstructable product behavior slice.
- [#221, nested pet update](https://github.com/spring-petclinic/spring-petclinic-rest/pull/221) has good controller tests, but its two-file controller/test shape adds less layer coverage than #77's contract/mapping/mutation path.

## Experiment use and unresolved questions

For the first comprehension experiment, present the same primary PRs to all participants and vary only the review-map experience. Use #295 first as the compact orientation case, #306 second for cross-cutting impact, and #328 last for the broad layer graph. Retain #77 for a follow-up mutation task or replacement if historical build reproduction succeeds.

Questions not resolved by source inspection:

1. Can each historical head still build from a clean environment with its contemporary Java/Maven requirements and remote dependencies?
2. Do #295's date tests remain deterministic across time zones and clock boundaries?
3. Do #328's pagination semantics and ordering behave identically under JDBC, JPA, and Spring Data JPA profiles when exercised against each supported database?
4. Does #306's sanitization cover every exception path in a running application, beyond the mocked controller cases?
5. Which second maintained, licensed Spring Boot REST repository should be added to measure cross-project generality and provide a real role-policy or Flyway/Liquibase migration diff?

These are explicit evaluation gaps, not reasons to replace the selected source corpus.

## Source audit

### Kept primary sources

- [Repository README](https://github.com/spring-petclinic/spring-petclinic-rest/blob/master/readme.md) — authoritative architecture, generation, database-profile, and security context.
- [Apache-2.0 license text](https://github.com/spring-petclinic/spring-petclinic-rest/blob/master/LICENSE.txt) — redistribution and reuse context.
- [PR #328](https://github.com/spring-petclinic/spring-petclinic-rest/pull/328), [#306](https://github.com/spring-petclinic/spring-petclinic-rest/pull/306), [#295](https://github.com/spring-petclinic/spring-petclinic-rest/pull/295), and [#77](https://github.com/spring-petclinic/spring-petclinic-rest/pull/77) — public intent, discussion, metadata, commits, tests, and exact diffs.
- Immutable SHA comparisons and merge commits linked in each entry — stable before/after source evidence independent of future branch movement.

### Dropped source types

- Search-result summaries and tutorial/SEO pages were not used as evidence because the PRs, repository documentation, and immutable source are available directly.
- Unmerged PRs, dependency-only upgrades, documentation-only changes, and synthetic fixtures were excluded because they do not satisfy the behavioral, cross-layer, and source-verifiability boundary.
