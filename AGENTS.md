# Start here: M3 and MOP in one page (owner, 2026-12-20)
<!-- MOP-SIMPLE-CORE-PREAMBLE-2026-12-20-1 -->
<!-- MOP-ONE-SCOPE-PER-LLM-PASS-2026-12-20-1 -->
<!-- MOP-STUB-LOG-FILL-2026-12-20-1 -->
<!-- MOP-LOCAL-CHROME-LLM-2026-12-20-1 -->
<!-- MOP-EASE-RECORD-2026-12-20-1 -->

Everything else in this file is detail. The work itself is one loop:

1. **Pick one unit:** a file, package, module, project or recipe, at a pinned revision. One LLM
   pass works on one unit and never edits a file outside it.
2. **Pack it:** the unit's bytes and hashes, its parent's public contract, the rules that apply,
   the gates, and earlier evidence for the same input.
3. **Run one pass:** an existing recipe first, the local Chrome model next, a larger model only for
   what is left. A model answer is only a candidate; the gates decide. New code and refactoring: a
   recipe scaffolds stubs that log every call and state WHAT the method does, HOW, WHY, IN, OUT,
   EFFECTS, COST and EXAMPLES; a driver runs them; each body is synthesized from that description
   and its logged examples, one method per pass, and enters the source only through a recipe.
4. **Gate it:** a gate that did not run, for any reason (not configured, skipped, no runner), has
   the result NOT_RUN: never FAIL, never PASS. Other results are PASS or FAIL. Run diff, lint,
   compile, tests, runtime, in that order, never failing fast (Maven `-fae`).
5. **Record it:** if this input and pass were already recorded, reuse that result instead of
   rerunning; otherwise keep the new one. Summarize a log cheapest first: compiler codes first,
   then CAESAR goal classes, regex rules, Luhn ranking, and a model last.
6. **Widen** to the parent unit only when every child passed.

Recipes do two things to the code they read: they atomize it and patternize it. The same hand edit
in more than two units becomes a recipe. A recipe bug is fixed in the recipe, with a JUnit that
fails before the fix and passes after; the fixed recipe then runs on every copy of the bug, and a
second run on its own output changes nothing.
Agents: one session commits; each helper prepares one unit's candidate and never commits. Model
sessions and worker threads come from the measured CPU, RAM, GPU and VRAM, never a fixed number.
Kept easy on purpose: each way M3 was made easy for LLMs is recorded with its reason. Add to it;
never remove without the owner's dated decision. This page stays first and under 40 lines.

Full rules: owner invariants SYNEXIA-MOP-SIMPLE-CORE-1, SYNEXIA-MOP-ONE-SCOPE-PER-LLM-PASS-1,
SYNEXIA-MOP-STUB-LOG-FILL-1 and SYNEXIA-MOP-LOCAL-CHROME-LLM-1, kept with `tools/mop/mop.py` in the
owner's private Synexia workspace. This repository's own rules, licences and history stay in force;
never rebase or force-push the default branch; licensing is the owner's call. Policy record only:
not evidence that any code here has been processed or verified.

## Fix bugs from the log (owner, 2026-12-25)
<!-- MOP-LOG-FIRST-FIX-2026-12-25-1 -->
Bugs are fixed with the same drill-down logging that scaffolds new code. Reproduce the failure
(red) on the pinned revision in a scratch copy. Add test-only debug probes, log lines at the failing
unit's boundaries: entry, exit, each branch, each input and output, each dependency call. Rerun
only the failing case and summarize its log cheapest first. Fix at the first divergence, the first
logged line that breaks the contract: in the owning recipe or unit, entering the source only
through a recipe, with a test that fails before the fix and passes after. Keep the log and its
summary as evidence; remove the debug-only lines before review. A log line never changes behavior.
Unresolved stubs HOLD, never fake success. Full rule: owner invariant SYNEXIA-LDD-1,
sections 11 and 12, kept with the invariants above.

# Coding Style Guide (concise)

This guide captures the conventions and non-obvious patterns used across this codebase. It focuses on project-specific and uncommon conventions rather than generic Java best practices.

---

## Project layout & build systems
- Multi-module Java project:
  - `cli` is built with Maven (traditional `pom.xml`).
  - IntelliJ plugin uses Gradle Kotlin DSL (`build.gradle.kts`) and the `org.jetbrains.intellij` Gradle plugin.
- Gradle IntelliJ plugin configuration is declared in Kotlin DSL. Set JVM compatibility in `tasks.withType<JavaCompile>` and Kotlin target via `KotlinCompile.kotlinOptions.jvmTarget`.
- Use environment variables for secret values in Gradle tasks (e.g. `System.getenv("PUBLISH_TOKEN")`, `CERTIFICATE_CHAIN`, `PRIVATE_KEY`).

---

## Dependency Injection
- Use `javax.inject.Inject` + `javax.inject.Singleton` for constructor injection and singleton scopes.
- Central DI entrypoint: `DIContext.getInstance()` used to fetch singletons in places where constructor injection is not available (tests, builders).
- Constructors are used to declare dependencies; fields for injected dependencies are `private final`.

---

## Builders & Fluent Params pattern
- Builders implement an interface (e.g. `ProjectGeneratorRequest.Params`) and return that interface from setters for fluent chaining.
- Public getters on builders lazily derive values from multiple inputs (e.g. `magicArg`, `projectName`, `githubRepository`) rather than requiring callers to populate every field.
- Builders may embed CLI metadata as annotations on fields (see Command Line Parser section).

Example pattern:
- setX(...) returns `ProjectGeneratorRequest.Params` so callers can chain.
- getX() returns either explicitly-set value or an inferred default computed from other fields.

---

## Command-line metadata on fields
- Use a custom `CommandLineParser` annotation set on builder fields:
  - `@CommandLineParser.Alias("x")` for short flags
  - `@CommandLineParser.Help("...")` to document flags
  - `@CommandLineParser.PositionalArg(n)` for positional args
- These annotations are placed on private fields rather than on methods.

---

## Template + replacement conventions
- Template placeholders use Mustache-like double-brace tokens: `{{ foo }}` (e.g. `{{ packagePath }}`, `{{ mainClass }}`).
- Replacement occurs for many text file types (explicit list in code): .java, .properties, .xml, .gradle, .json, .yml, .yaml, .md, .adoc.
- File names are also processed for placeholder replacements (not only file contents).
- Placeholder substitution is performed by sequential String#replace calls (simple token replacement, not a template engine).
- `packagePath` placeholder is expected to be a `/`-separated path (derived from `packageName.replace(".", "/")`).

---

## File & directory handling
- Use Apache Commons IO `FileUtils` for copying, moving, reading/writing files and directories.
- When creating project directories:
  - Create with `mkdirs()` and then verify existence; throw `IOException` if creation failed.
- When iterating template files:
  - Copy directories with `FileUtils.copyDirectory(...)` and files with `FileUtils.copyFileToDirectory(...)`.
- When processing files recursively:
  - Recurse into directories, process files, then apply rename/move operations (so moved/renamed entries are returned by helper methods).

---

## Extension merging
- Project extensions are applied by a `ProjectDirectoryExtensionMerger` (merge extension directories into project directory). Treat extensions as additive overlays on a template.

---

## Naming & derived defaults
- Many values are computed from inputs in the following precedence order:
  - explicit value set on builder
  - derived from `githubRepository` if provided (e.g. `groupId` → `com.github.[user]`)
  - derived from `magicArg` when it contains `package.Class` form
  - fallbacks such as `my-app`, `My App`, `com.example.myapp`
- Use helper `StringUtils` for:
  - camelCase ↔ lower-case-with-separator conversions
  - `ucFirst`, `ucWords`, `lowerCaseWithSeparatorToCamelCase`
  - `isValidJavaClassName`, `countCharInstances`

Naming conventions used by helpers:
- artifactId/project-name → lower case with `-` separator
- class names → CamelCase; package names → dot-separated lowercase

---

## GitHub & git conventions
- GitHub repo operations:
  - Creating repository via REST `POST https://api.github.com/user/repos` using `HttpURLConnection` and a JSON body (`{"name": "...", "private": true/false}`).
  - Use a token from `GithubTokenService` in `Authorization: Bearer <token>`.
- Git operations use JGit:
  - Initialize repo with `Git.init().setDirectory(localPath).call()`.
  - Manage `origin` remote via JGit `RemoteConfig` and `URIish`, checking for existing URIs and adding if absent.
  - Commit with `git.add().addFilepattern(".").call()` and `git.commit().setMessage(...).call()`.
  - Push with `git.push().setRemote("origin").setCredentialsProvider(new UsernamePasswordCredentialsProvider(token, ""))`. (token passed as username and empty password)
- When dealing with releases for private repos:
  - Create a "-releases" repository, populate a README template and initialize/publish it.
  - In workflows, replace `${{ secrets.GITHUB_TOKEN }}` with `${{ secrets.JDEPLOY_RELEASES_TOKEN }}` and insert a `target_repository` field under the same indentation level—indentation must be preserved. Use scanner-based method to compute indentation of a line.

---

## Constants & string literals
- Use `private static final` constants for repeated external strings (e.g. `GITHUB_URL`, `JDEPLOY_TOKEN_SECRET_NAME`, `GITHUB_API_URL`).
- Prefer `String.valueOf(...)` when adding potentially null values to templates to avoid NPEs in replacement code.

---

## Error handling & checked exceptions
- Validate early: throw checked `Exception` or `IOException` for invalid inputs like missing template directory or existing project directory.
- Wrap IO exceptions into unchecked `RuntimeException` in helper methods where appropriate (e.g. workflow file modification).
- Methods interacting with external services (HTTP, Git) propagate checked exceptions to caller for higher-level handling/tests.

---

## Tests & test utilities
- Use JUnit 5 (`@BeforeEach`, `@AfterEach`, `Assumptions`, `@Disabled`).
- Create temporary directories with `Files.createTempDirectory(...)` and delete them in `@AfterEach` via `FileUtils.deleteDirectory`.
- Tests use `DIContext` to obtain instances; tests also use `MavenBuilder` to build generated projects in integration-style tests.
- Tests may introspect private fields using reflection to assert builder-derived defaults (helper method sets `setAccessible(true)`).
- Use `Assumptions.assumeTrue(getJavaVersion() >= 17, "...")` when a test requires a certain Java runtime.
- Use `@DisabledOnOs` / OS conditions for platform-specific tests where needed.

---

## Use of Java features and libraries worth noting
- javax.inject for DI (lighter-weight than Spring-style annotations).
- JGit (org.eclipse.jgit) for programmatic git operations — remote management via `RemoteConfig` and `URIish`.
- Direct use of `HttpURLConnection` for simple GitHub REST calls (no heavy HTTP client).
- Use of `org.apache.commons.io.FileUtils` and `ca.weblite.tools.io.IOUtil` for file I/O helpers.
- Project templates handled as filesystem directories with placeholders; no templating engine is used—simple string replacement suffices for current needs.

---

## Gradle Kotlin DSL & IntelliJ plugin specifics
- Configure the IntelliJ plugin block with:
  - `version.set("...")`, `type.set("IC")`, and `plugins.set(listOf("git4idea"))`.
- Use `patchPluginXml` to set `sinceBuild` / `untilBuild`.
- Use `signPlugin` and `publishPlugin` tasks, sourcing credentials from environment variables (avoid hard-coding secrets).
- Keep Kotlin and Java target jvm versions consistent (17 in this project).

---

## Miscellaneous conventions
- Console output used for progress info in CLI and initializers (e.g., `System.out.println` for successful repository creation).
- Tests include both unit and integration-style tests that run external build tools (Maven) where appropriate.
- When searching/processing text files to insert YAML fields, preserve existing indentation by computing indent of the target line and inserting new lines with the same indent.

---

If you want, I can:
- Convert these conventions into a checklist for PR reviews.
- Produce linting rules / code templates (e.g., a builder skeleton) matching these patterns.


## Superset merge and history-audit rule (2026-11-18)

Read [.github/MERGE_RULE.md](.github/MERGE_RULE.md) before changing an existing implementation or integrating any branch or PR.
Preserve the supported additive API/behavior superset and select implementations by correctness, predictability, measured performance, then elegance.
Audit all reachable history back to every root, all branches/tags and all PR states for lost code or regressions; preserve append-only history.
Record actual UTC coverage and remaining work in [.github/HISTORY_AUDIT.tsv](.github/HISTORY_AUDIT.tsv); policy installation is not a completed source-history audit.
Prefer verified Apache-2.0 sources and independent implementations while preserving all existing third-party rights; LLM rewriting does not remove license obligations.
Detailed private recipe/proof records remain in canonical Synexia; the compact local policy and checkpoint make the rule discoverable here.
<!-- MERGE-SUPERSET-HISTORY-20261118-2 -->

<!-- m3scale-mop-lock:begin -->
## M3Scale protocol for Machine-Oriented Programming

M3Scale is the scaffolding protocol for Machine-Oriented Programming. FLLDCIM is how the machine moves through it. Apply this protocol to source transformations in this repository.

1. Inventory the project, module, package, file and code element. Identify the observable contract before editing. Extract cohesive private atoms where the caller can compose them while preserving results, effects, evaluation order, exceptions and resource ownership.
2. Prepare independent files in parallel from a sealed baseline. Apply passes serially within each file. Give each pass a bound and record its fixed point, refusal or remaining obligation.
3. Resolve dependencies and affected consumers, including same-package calls and relevant runtime bindings. Use normalized logic hashes, structural hashes and SimHash to nominate reuse. Record pattern roles and the evidence for substitution.
4. Before accepting the combined edits, check each consumer assumption against its provider’s declared guarantees. Bind the combined verification result to the exact source revisions and dependency context. Hold changes with stale or incomplete evidence. Use the repository’s existing review and verification gates for publication.

Policy ID `SYNEXIA-MOP-SDK-CORE-INVARIANTS-1`. Canonical clause SHA-256 `9e649643fd9672b47f0536c4df4394f7bf4b25cce39c4513ae2f439527e80a73` at Synexia revision `43223a4d8673a6c9325de94c28685ee19d27f562`. This local instruction records adoption. Verification of a particular transformation requires its own evidence.
<!-- m3scale-mop-lock:end -->


<!-- MOP-RDE-1 -->
## MOP-RDE-1 · Recursive design and verification

For each work item, including repairs, proposals, documentation and tests, apply these four steps at the smallest affected scope. Keep the record proportional to the change.

1. Discover the requirement, actor, nouns, verbs, constraints, source revision, open questions and acceptance conditions.
2. Structure the high-level design. Identify owners, services, interfaces, trust boundaries and affected callers.
3. Realize the detailed design. Check existing libraries, donors and recipes before adding code. Record the selected stack, middleware, algorithm, provenance, license and compatibility gaps. Preserve existing contracts.
4. Validate with positive and negative cases. Trace intent down to the changed unit and evidence back to its consumers. Record diff, lint, compile, tests and runtime results separately. Distinguish PASS, FAIL, HOLD, NOT_RUN and NOT_COVERED. Treat summaries and model suggestions as candidates.

Turn each unresolved, contradicted or withdrawn FAQ into a source-linked requirement for the next pass. Recheck affected dependents until no new questions arise. A stable list can still have open work. Respect stricter local rules, privacy, licensing and approval requirements. This guidance grants no access or release authority.
<!-- /MOP-RDE-1 -->

## Priority 0 — M3Scale / Machine-Oriented Programming code-entry invariant (owner-locked 2026-12-06)

Every change that enters this repository follows owner invariant **SYNEXIA-OWNER-LOCK-M3SCALE-MOP-1**, kept in the private Synexia convergence workspace. M3Scale is the scaffolding protocol for Machine-Oriented Programming, and FLLDCIM is how the machine moves through it.

- **Downward:** project → module → package → file → code element. Extract cohesive behavior into private atoms so each upstream method reads as a composition of private and public atoms, and keep its contract unchanged. Cohesion matters more than line count.
- **Across:** independent files may be transformed in parallel. The unit of independence is the **sealed contract**: API/ABI, behavior, exceptions, state, ordering, concurrency, serialization and resources. A change that crosses it is widened to the parent and verified there.
- **Upward:** rebuild dependencies from imports, then resolved symbols, then runtime evidence. Exact, normalized-logic, structural and SimHash fingerprints nominate reuse candidates. They never prove equivalence.
- **Code becomes protocol:** an admitted atom states what it requires, guarantees and can affect, and what evidence makes substitution safe. Unrecognized structure is recorded as typed residue, never guessed.
- **Parallel candidates, serial truth:** workers produce candidates and proofs. Only verified changes advance shared state, through serial admission and merge commits. No model or agent certifies its own output.
- **Verification order:** diff → linter → compile → tests → runtime. Results are recorded literally as PASS, FAIL, HOLD or NOT_RUN.
- **History decides:** inventory history and every PR state before changing an owner, preserve the additive superset, and restore lost code from exact history.

Existing license, provenance, custody and repository-specific rules stay in force. This pointer is a policy record, not evidence that any code has already been transformed or verified.

<!-- BEGIN SYNEXIA-LDD-INVARIANT-1 -->
## Owner invariant — LDD: Log-Driven Scaffolding Development (2026-12-24)

LDD is mandatory for new development, repair, atomization and patternization, in addition to existing M3/MOP, recipe-first, consolidation-first and acceptance rules. It applies to human and agent work. A chat prompt, TODO, issue or accepted FAQ is a work input, not evidence of an implemented contract.

1. **Establish the truth first.** Pin the source revision, prompt/TODO identity, scope, existing tests, contracts, callers/callees and known gaps. Document the business intent, interface, inputs/outputs, exceptions, effects, state/lifetime, cost and examples; mark unknowns, conflicts and assumptions explicitly. No invented behavior or automatic promotion of model output.
2. **Drill down progressively:** repository → project → module → package → file → class → function/method → imports, dependencies and atoms. Record each scope's owner, parent, requirements and source evidence. Resolve imports, symbol bindings, call boundaries and dependencies with the compiler/AST/LST, not text guesses. Scaffold from the top down in an isolated candidate/fixture; each unresolved body remains a conspicuous failing stub, never a fake successful production implementation.
3. **Log at each boundary, down and up.** All new scaffolds and changed method boundaries require structured entry/exit/failure evidence with stable scope/call/parent IDs, source revision, phase and outcome. Use the project's logging/tracing facility, bounded diagnostics and redaction; never log raw secrets, personal data or arbitrary argument/result payloads. Instrumentation must preserve semantics, performance budgets, exceptions, ordering and lifetime; no logging-induced behavior changes. Logs establish observed facts only; missing observations are UNKNOWN, not proof of correctness or absence.
4. **Make each unit self-sufficient within its contract:** document caller/callee obligations, inputs, outputs, pre/postconditions, effects, errors, dependency ownership, concurrency and examples; atomize cohesive internal logic and patternize repeated structures through qualified, reusable recipes. Preserve external signatures, public contract and behavior unless separately approved. Tests for reusable recipes and retained counterexamples are mandatory; no unresolved stubs in delivered production paths.
5. **Drill up and reconcile:** atom/method → class/file → package → module → project → repository (and consuming repositories). Keep linked documentation synchronized in both directions. Verify caller/callee and dependency closure and run diff, lint, compile, regression tests and runtime gates as applicable. Record PASS/FAIL/NOT_RUN independently; do not report an unrun gate as pass. No widening or promotion while a required child gate fails or is unrun; retain all failures and residuals.
6. **CPU-first evidence and refinement:** use the existing MOP/M3 orchestration, build-log signals and CPULLM extractive/hierarchical/Luhn summarizers where available, pinned to input/tool revisions. Keep byte/hash-indexed sources, diagnostics, coverage/residuals and append-only receipts. Summary and LLM results are candidates, never acceptance evidence on their own. Reuse exact-input receipts, refine recipes/tools from verified failures, and require deterministic replay/idempotence where applicable.
7. **Delivery:** keep scoped, additive changes and preserve existing instruction files and contracts. No force-push, rebase or squash of protected append-only development history. Reconcile with the canonical owner before publishing reusable recipes/tools; product repositories receive qualified outputs, not unverified donor code. If shared tools or gates are unavailable, record the limitation and keep work unqualified.

This invariant governs implementation and documentation; it does not supersede stricter safety, privacy, licensing, repository-specific constraints or required approval gates.
<!-- END SYNEXIA-LDD-INVARIANT-1 -->


<!-- M3-DCD-LDD-1:2026-12-26 -->
## M3-DCD-LDD-1: donor-first, debug-log-driven scaffolding — all modules
For any bug, doc, enhancement, proposal, test or refactor, compare pinned qualified implementations, forks, recipes, licenses and contracts before inventing. Prefer reuse > composition > bridge > adaptation > fork > typed residue implementation. M3/MOP, FAQDD, SYNEXIA-LDD, knowledge compiler, deterministic CPU-first parsing/dedup and Luhn/Sumy; bounded untrusted CpuLLM only for unresolved typed gaps. Drill project>module>package>class>method>imports/caller/callee; scaffold typed WHAT/HOW/WHY/IN/OUT/EFFECTS/COST/EXAMPLES stubs, safe structured correlation-bound debug statements and trace comparison to find first divergence. Redact secrets, avoid production log bloat; logs are evidence not semantic authority. Preserve behavior, upstream licensing and stricter nested rules. Bottom-up independent diff/lint/compile/test/runtime/privacy/license gates; NOT_RUN!=PASS. Maven-first, OpenAPI-first only for established HTTP. Improve recipes themselves, commit permitted source/fixtures/redacted evidence to GitHub and mirror to Drive; no archives or unverified claims.
<!-- /M3-DCD-LDD-1:2026-12-26 -->
