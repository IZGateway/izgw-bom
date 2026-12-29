# CLAUDE.md

This is the single instruction file for AI coding agents (Claude Code and GitHub Copilot) in this repository. `.github/copilot-instructions.md` is an exact copy, kept for Copilot clients that do not read `CLAUDE.md`. Edit only the root `CLAUDE.md` (never the copy), then run `cp CLAUDE.md .github/copilot-instructions.md`. A CI check fails the pull request if the two differ.

`izgw-bom` (`gov.cdc.izgw:izgw-bom`, packaging `pom`) manages the dependency versions for the IZ Gateway Java projects. It is published to GitHub Packages. It is a BOM and also the Maven **parent**: `izgw-core`, `izgw-hub`, `izgw-transform` and `v2tofhir` declare it as `<parent>`, so they inherit both its `<dependencyManagement>` and its build configuration. It imports the Spring Boot 4, Spring Framework, Spring Security, OpenTelemetry and Jackson BOMs. `validation/` is a synthetic project (`pom.xml` plus the one marker class `BomValidation.java`) that CI uses to resolve and CVE-scan every managed version. It is never published.

## Rules

- **Public repo.** Never put secrets, credentials, API keys, AWS account or resource IDs, internal hostnames or URLs, people's names, or PHI in code, commits, PRs, or docs (including `openspec/`).
- **Every change reaches every child project.** Before you bump, add or remove a version, check its impact on `izgw-core`, `izgw-hub`, `izgw-transform` and `v2tofhir`. Ask before you make a major-version bump.
- **Every `<version>` inside `<dependencyManagement>` must be a `${property}`** declared in `<properties>`. CI fails on a literal version, and the nightly update can bump only a property.
- **When you add a managed library, also add a dependency on it to `validation/pom.xml`.** That file has one dependency per version property, each under a `<!-- name.version -->` comment. Without one, CI never resolves or scans the new version. (`hl7-fhir.version` and `httpcore.version` have no entry today.)
- **Imported BOMs: the first import wins.** The `opentelemetry-bom` and Jackson 3 (`tools.jackson:jackson-bom`) imports must stay before the `spring-boot-dependencies` import. If you move them after it, those versions revert without any error.
  - This POM does not extend `spring-boot-starter-parent`, so a bare property (e.g. `log4j2.version`) does not override a version that Spring Boot manages. Add an explicit entry or an earlier import instead (see the comments in `pom.xml`).
  - `izgw-core` and `izgw-hub` import `spring-boot-starter-parent` in their own `<dependencyManagement>`. An import in this BOM loses to that import, but an explicit entry here wins. This is why the Jackson 3 artifacts also have explicit entries.
- **Order in `<dependencyManagement>`:** a library goes after the entries that depend on it and before the entries it depends on (see the comment at the top of the block).
- **BC-FIPS (`bc-fips`, `bcpkix-fips`, `bctls-fips`)** is in `automation-exclusions.txt`, so updates are manual only. A new version must keep its FIPS 140 certification. `izgw-hub` also copies BC-FIPS jars into its Docker image.
- **`dependency-suppression.xml`:** each `<suppress>` needs `<notes>` that give the reason and the date added. Don't add one without a stated justification.
- **Git:** work on a feature branch off `develop` that is named after the Jira ticket (e.g. `IGDD-4016`). Commit only when asked. Follow the history for messages: `IGDD-NNNN: summary` or `ci: summary (IGDD-NNNN)`; `chore(deps): …` is for the bot. Never push to `develop` or `main`. Never tag or start a release.

## Inherited build configuration

If you change the `<build>` section, every child project changes too. The children inherit these settings:
- `maven-enforcer-plugin` requires Maven 3.9 or later. CI pins 3.9.14.
- `maven-compiler-plugin` uses `<release>${maven.compiler.release}</release>` (21) and `-parameters`.
- plugin versions from `<pluginManagement>`. These are literal versions. The `*-plugin.version` properties in `<properties>` are not referenced, so the nightly never bumps a plugin. It only lists plugin updates in its log.
- the `versions-maven-plugin` policy: no major updates, and `rulesUri` points to `versions-rules.xml` in the root of the project being built. Each child needs its own copy of that file. `validation/pom.xml` overrides the path to `../versions-rules.xml`.
- a `maven-resources-plugin` execution that copies `izgw-versions.properties` from the project root into the jar at `package` (only if the child has that file).

## Commands

These are the steps of `publish.yml`, in the same order. Run them from the repo root, and run them before you say a change is finished:

```bash
mvn -B validate
mvn -B install -N -DskipDependencyCheck=true -DskipTests=true                       # install only the BOM, for local child builds
mvn -B clean package -f validation/pom.xml -DskipDependencyCheck=true -DskipTests=true
mvn -B dependency:copy-dependencies -f validation/pom.xml -DoutputDirectory=target/dependency -DincludeScope=runtime -DskipDependencyCheck=true
mvn -B versions:display-property-updates                                              # what the nightly job checks
```

- Resolving the imported BOMs and the validation dependencies needs GitHub Packages credentials for the server id `github-bom` in `~/.m2/settings.xml`.
- `simulate-publish.cmd` (Windows) runs the publish steps locally, including the property-backed check, then the OWASP Dependency-Check CLI. It needs `NVD_API_KEY`. Copy `env.cmd.example` to `.env.cmd` (git-ignored) for local settings. Set `SKIP_DC=1` to build without the scan.
- `getversions.cmd` lists the available updates for a fixed set of key artifacts.

## CI and release

- **`publish.yml`** runs on push and PR to `develop`, and on manual dispatch. It skips changes that touch only `**.md`, `.github/workflows/**` or `openspec/**`. The steps:
  1. validate the POM
  2. check that every `<dependencyManagement>` version is property-backed
  3. resolve the validation project
  4. run Dependency-Check against it (fails at CVSS 7 or higher, suppressions from `dependency-suppression.xml`)
  5. run `mvn -B clean install deploy`

  **The deploy step also runs on PR builds,** so a PR publishes the SNAPSHOT that the children resolve.
- **`dependency-updates.yml`** runs Mon–Fri at 07:00 UTC. It applies patch and minor property bumps, which `automation-exclusions.txt` and `versions-rules.xml` limit (no pre-releases; Camel stays on 4.18.x, httpcore5 skips 5.5, Maven stays on 3.9.x). It can also append new property and `<dependencyManagement>` entries for outdated transitive dependencies. It then re-resolves, re-scans, and opens a PR as the `izg-dependency-bot` GitHub App. A PR from `GITHUB_TOKEN` would not trigger `publish.yml`, which is why the workflow uses the App. If the post-update CVE scan passes and the PR checks pass, the workflow squash-merges the PR. It reports failures to Jira through the shared `report-ci-failure` action. `.github/workflows/pr-body-template.md` is the template for the PR body. The children's own nightly Security Updates run after this one (`izgw-core` at 08:00 UTC).
- **Releases** run only through the **Release - Standard** (`release.yml`, from `develop`) and **Release - Hotfix** (`hotfix.yml`, from `hotfix/*`) workflows. Both call `_release_common.yml`, which does the following:
  1. sets the plain `X.Y.Z` version
  2. updates the parent version in `validation/pom.xml` with `xmlstarlet`
  3. deploys to GitHub Packages
  4. merges to `main`, tags `vX.Y.Z` and creates the GitHub Release
  5. updates `develop`, which a standard release also bumps to the next `-SNAPSHOT` (in both POMs)
- **Release order:** `izgw-bom` → `izgw-core` → `izgw-hub` / `izgw-transform`. The release gates of the children reject a SNAPSHOT `izgw-bom` parent, so release the BOM first and set the released version in each child.
- `openspec/specs/<capability>/spec.md` holds the capability specs. To see which exist, list `openspec/specs/`. This file does not track them. Before you change a behavior, read its spec if there is one. `openspec/backlog.md` lists planned automation work.
- This repo requires the OpenSpec CLI **2.0.0 or later**. The `openspec-*` skills drive the workflow. OpenSpec installs them globally on each machine (for Claude Code, in `~/.claude/skills/`), and this repo does not contain them. Use them only when asked. Before any OpenSpec work, run `openspec --version`. If the command is missing, the version is below 2.0.0, or the `openspec-*` skills are not available, stop and tell the user to upgrade (`npm install -g @fission-ai/openspec@latest`, then `openspec update` in this repo).
