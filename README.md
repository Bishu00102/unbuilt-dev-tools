# Unbuilt Dev Tools

**Developer problems that still have no good open-source tool.** Each entry has evidence that people want it, what exists today and why it falls short, and a sketch of what to build.

Looking for your next open-source project? Pick one, build it, and open a pull request to mark it as taken.

Last checked: December 2026.

## How to read an entry

| Status | Meaning |
|---|---|
| 🟥 **Gap** | No open-source tool does this. Only commercial products, internal company tools or research prototypes. |
| 🟧 **Thin** | Open-source attempts exist, but they're young (a handful of stars), unmaintained, or cover one language or platform only. |
| 🟨 **Fragmented** | Many small tools, none widely adopted, and no standard way to do it. |

Star counts and dates come from GitHub on the day the entry was checked.

## Contents

- [Testing](#testing)
  - [Test database migrations against production-shaped data](#test-database-migrations-against-production-shaped-data) 🟥
  - [Test impact analysis for polyglot repos](#test-impact-analysis-for-polyglot-repos) 🟧
  - [Self-hosted flaky-test detection and quarantine](#self-hosted-flaky-test-detection-and-quarantine) 🟧
- [CI and automation](#ci-and-automation)
  - [A step debugger for CI pipelines](#a-step-debugger-for-ci-pipelines) 🟧
  - [Fix the code a dependency upgrade breaks](#fix-the-code-a-dependency-upgrade-breaks) 🟧
- [Understanding code](#understanding-code)
  - [A successor to Sourcetrail](#a-successor-to-sourcetrail) 🟧
  - [Catch documentation that the code has outgrown](#catch-documentation-that-the-code-has-outgrown) 🟨
- [Checked and already covered](#checked-and-already-covered)
- [Contributing](#contributing)

---

## Testing

### Test database migrations against production-shaped data

🟥 **Gap**

**Being built:** [migration-rehearsal](https://github.com/Bishu00102/migration-rehearsal) (v0.4). It covers Postgres and MySQL. It checks rollbacks, lost data, lock times, table rewrites and their disk/WAL cost, queries of the running app, and behaviour under simulated traffic, and can rehearse on masked samples.

**The problem.** A migration that passes on an empty CI database can lock a big table for minutes, fail on real data (a `NOT NULL` on a column with nulls), or have a `down` migration that doesn't actually restore the old state. Teams find out in production.

**Evidence.**
- GitLab built its own CI job for this, [`db:check-migrations`](https://docs.gitlab.com/development/database/dbcheck-migrations-job), and notes that CI runs on a very small database.
- The commercial tools that do it, [Harness Database DevOps](https://harness.io/blog/automatically-testing-your-undo-migrations-with-harness-database-devops) and [Redgate Flyway Enterprise](https://www.red-gate.com/de/blog/new-in-redgate-flyway-enterprise-drift-detection-and-rollbacks-just-got-easier/), sell it as a paid feature.

**What exists.**
- Linters such as [squawk](https://github.com/sbdchd/squawk) and [strong_migrations](https://github.com/ankane/strong_migrations) catch risky patterns in SQL, but never run against data.
- [pytest-mrt](https://github.com/croc100/pytest-mrt) (7★) is Django-only and lists real rollback checks as a future feature.

**What to build.** A CLI and CI action that:
1. restores a masked snapshot, or a sampled subset, into a throwaway database;
2. runs `up`, then `down`, then `up` again;
3. diffs the schema and row checksums against the starting point;
4. reports lock times and long-running statements.

Plug-ins for Postgres and MySQL, and for common migration frameworks (Rails, Django, Prisma, Flyway, Alembic).

---

### Test impact analysis for polyglot repos

🟧 **Thin**

**The problem.** Running every test on every change is slow; picking tests by changed path is crude. Real test impact analysis (run only the tests whose code actually changed) exists inside Bazel, Buck, and paid CI products, but not as a drop-in tool for an ordinary repo with several languages.

**Evidence.**
- Martin Fowler's site: [The Rise of Test Impact Analysis](https://martinfowler.com/articles/rise-test-impact-analysis.html).
- On HN, a developer asked for a tool that decides [which CI tests should block a change](https://news.ycombinator.com/item?id=46354793), calling selection by path brute force.
- Research notes that safe test selection [mostly relies on language-specific analysis](https://personal.ntu.edu.sg/yi_li/files/Wu2021EAS.pdf), which breaks down in polyglot repos.

**What exists.**
- [Datadog Test Impact Analysis](https://docs.datadoghq.com/tests/test_impact_analysis/) is commercial.
- [affected](https://github.com/Rani367/affected) (9★) selects at the package level, not the test level.
- [smart-diff-ci](https://www.npmjs.com/package/smart-diff-ci) is at version 0.1.
- Nx and Turborepo work at package level and are mainly for JavaScript.

**What to build.** Record per-test coverage once (from coverage tools that already exist in each language), store a map from file and line to tests, and select tests from a git diff. Fall back to running everything when the map is stale or a config file changed. Keep it CI-neutral and offline.

---

### Self-hosted flaky-test detection and quarantine

🟧 **Thin**

**The problem.** Flaky tests make CI untrustworthy. The tools that track flakiness over time and automatically quarantine flaky tests are mostly hosted SaaS, so your test results leave your infrastructure.

**Evidence.**
- Mostly vendor round-ups so far, such as [Harness's 2026 landscape](https://www.harness.io/blog/flaky-test-tooling-landscape-2026) and [Mergify's](https://articles.mergify.com/how-to-get-rid-of-flaky-tests-lethal-tools/).
- Every major CI vendor added it as a paid feature, Bitbucket among them ([announcement](https://www.atlassian.com/blog/bitbucket/introducing-flaky-test-detection-in-bitbucket-tests)).

**What exists.**
- Commercial: Trunk, BuildPulse, Mergify, Datadog.
- Open source: [ReportPortal](https://reportportal.io/) is a large platform where flakiness is one feature; [flakerate](https://pypi.org/project/flakerate/) is pytest-only.
- Research tools such as [FlaPy](https://github.com/se2p/FlaPy) find flaky tests but don't quarantine them.

**What to build.** A small server plus CI step that:
- ingests JUnit XML from any framework;
- scores each test's flakiness from its history;
- keeps a quarantine list in the repo, with expiry dates and owners;
- makes quarantined failures non-blocking but still visible.

One binary with a SQLite file, no account required.

---

## CI and automation

### A step debugger for CI pipelines

🟧 **Thin**

**The problem.** Fixing a CI pipeline means commit, push, wait, read logs, repeat. Developers want breakpoints in a pipeline: pause before a step, open a shell, change a command, and resume from the failure, locally.

**Evidence.**
- On HN, a developer asked for [debuggable, locally runnable CI](https://news.ycombinator.com/item?id=46400062).
- [In their follow-up](https://news.ycombinator.com/item?id=46402159), they want breakpoints, editable commands, and resume-until-failure.

**What exists.**
- [act](https://github.com/nektos/act) runs GitHub Actions locally but can't pause.
- New wrappers around act add pausing: [actdbg](https://pypi.org/project/actdbg/), [actl](https://pkg.go.dev/github.com/ruzmuh/actl) and [actbreak](https://pypi.org/project/actbreak/). All are young and GitHub Actions-only.
- [tmate](https://ddev.com/blog/tmate-github-actions-contributor-training) and upterm give you a shell on the remote runner, but not locally.
- GitLab CI, CircleCI and Buildkite have nothing comparable.

**What to build.** A debugger that understands several CI formats, starting with GitHub Actions and GitLab CI, and offers:
- breakpoints by step name;
- shell-into-container at a failure;
- re-running one step with an edited command;
- writing the fix back to the YAML.

The [Debug Adapter Protocol](https://microsoft.github.io/debug-adapter-protocol/) would make it work inside VS Code and other editors.

---

### Fix the code a dependency upgrade breaks

🟧 **Thin**

**The problem.** Dependabot and Renovate open the upgrade pull request; when the new version has breaking changes, the pull request goes red and sits there. Someone still has to rewrite the calling code by hand.

**Evidence.**
- Research on automating this: [LLM agents for dependency upgrades](https://arxiv.org/html/2510.03480v1), [Byam](https://arxiv.org/pdf/2505.07522v1), and [JSFIX](https://cs.au.dk/~amoeller/papers/jsfix/paper.pdf).
- Commercial agents are being sold for exactly this gap, such as [Ona](https://ona.com/docs/examples/ai-agent-use-cases/fixing-dependencies).

**What exists.**
- [bumpgen](https://github.com/xeol-io/bumpgen) (147★) is TypeScript-only and tied to one model. Its last commit was in August 2024.
- Codemods ([Martin Fowler's article](https://martinfowler.com/articles/codemods-api-refactoring.html)) work only when a library ships them, and few do.

**What to build.** A bot that reacts to a failing Renovate or Dependabot pull request:
1. reads the changelog and the type or compile errors;
2. applies the library's codemods if it has any, and otherwise an LLM fix with any model;
3. runs the tests;
4. pushes a commit only if they pass, and otherwise comments with what it tried.

Start with TypeScript and Python, and keep the model pluggable.

---

## Understanding code

### A successor to Sourcetrail

🟧 **Thin**

**The problem.** Reading a large unfamiliar codebase means hundreds of jumps between definitions. Sourcetrail made this visual: click a function, see its callers and callees as a graph next to the code. It was [discontinued in 2021](https://en.wikipedia.org/wiki/Sourcetrail), and nothing free has replaced it.

**Evidence.**
- On HN, a developer asked for a free, Linux-friendly code viewer with [call windows and pinned definitions](https://news.ycombinator.com/item?id=46345951) to read kernel code.
- Another developer [tried building one on LSP](https://news.ycombinator.com/item?id=46352468) and said the output got messy.
- People still revive Sourcetrail forks, which shows the demand.

**What exists.**
- [NumbatUI](https://github.com/quarkslab/NumbatUI) (47★), Quarkslab's Sourcetrail fork, describes itself as unstable and not for production.
- Source Insight and Understand are commercial.
- Editor "peek definition" shows one hop at a time.

**What to build.** A code explorer built on [SCIP](https://github.com/sourcegraph/scip) or LSP indexes, so many languages come for free:
- an interactive call and type graph beside the source;
- pinned definitions;
- an option to save a reading trail you can share.

It could ship as a desktop app or a VS Code panel.

---

### Catch documentation that the code has outgrown

🟨 **Fragmented**

**The problem.** Docs describe behaviour that changed months ago. CI checks broken links, but not whether the page about the code still matches the code.

**Evidence.**
- Research: [DOCER on outdated code references](https://arxiv.org/abs/2307.04291) and [a follow-up study](https://link.springer.com/content/pdf/10.1007/s10664-023-10397-6.pdf).
- Several people built their own tool in 2025–2026 (listed below), which shows the pain.

**What exists.** Many small tools, each with a different approach and none widely used:
- [menard](https://pypi.org/project/menard/) and [Codocia](https://docs.rs/crate/codocia/latest) link docs to code paths;
- [stale-docs](https://github.com/SectionTN/stale-docs) checks for references to missing files;
- [DocPulse](https://github.com/YoniRaviv/DocPulse) uses an LLM to rewrite sections.

**What to build.** Not another checker, but a standard: a small format for linking a doc section to the code it describes, which any tool can read, plus a reference GitHub Action. Docs drift is mostly a coordination problem, so the winning project is the one others agree on.

---

## Checked and already covered

These came up as wishes, but good open-source tools already exist. They're listed here so nobody rebuilds them.

| Wish | Covered by |
|---|---|
| A lighter Postman | [Bruno](https://github.com/usebruno/bruno), [Yaak](https://yaak.app), [Posting](https://posting.sh), [Hurl](https://hurl.dev) |
| SSH into a fresh, disposable container | [ContainerSSH](https://containerssh.io) |
| Diff environment variables between staging and production | [dotenv-diff](https://github.com/Chrilleweb/dotenv-diff), several `envdiff` tools |
| Self-hosted merge bot for GitHub | [Kodiak](https://github.com/chdsbd/kodiak) (maintained, 1.1k★), [rust-lang/bors](https://github.com/rust-lang/bors) |
| Run GitHub Actions locally | [act](https://github.com/nektos/act) (the missing piece is debugging, [see above](#a-step-debugger-for-ci-pipelines)) |
| Stacked pull requests | [git-branchless](https://github.com/arxanas/git-branchless), [spr](https://github.com/ejoffe/spr), [ghstack](https://github.com/ezyang/ghstack) |

## Contributing

Pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). The main rule: **every claim needs a link**. Add evidence that people want it, name the closest existing tools, and say honestly why they fall short.

**Building one of these?** Open a pull request that adds a "Being built" line with your repo link to the entry. When a project matures, its entry moves to "Checked and already covered", and this list gets shorter.

## License

[CC0 1.0](LICENSE): public domain. Copy anything.
