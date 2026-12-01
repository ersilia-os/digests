# Ersilia GitHub Digest — Week of 2026-12-01

**Connectors:** GitHub 🟢 · Airtable 🟢  
**Markers:** 🐛 Bug · ✨ Feature · 📄 Docs · 🔧 Infra · 🕒 Stale  

## ✨ Highlights
Busiest repos were `eosquality` (20 PRs merged, releases 0.3.0 to 0.3.2), `ersilia`, `tuimux` and `zairachem-docker`. The most important change is that model releases are now automated from a version label on the merged PR (`ersilia-model-workflows` #22, `eos-template` #101), which closed the Hub-wide release backlog epic (`ersilia` #1952) and the release automation request (#1918). Model repos saw 53 PRs merged across 64 repos. Registry is close to in sync: 3 Status mismatches, down from 9 last week, and nothing missing.

## ⚠️ Needs attention

### Stale pull requests
- [ersilia-model-request-app #64](https://github.com/ersilia-os/ersilia-model-request-app/pull/64) — **Fix React Server Components CVE vulnerabilities** · open 263d · last activity 123d ago · @vercel[bot] 🕒
- [ersilia-mcp #50](https://github.com/ersilia-os/ersilia-mcp/pull/50) — **fix(predict): preserve input files when writing results** · open 62d · last activity 62d ago · @ECD5A 🕒
- [ersilia-mcp #42](https://github.com/ersilia-os/ersilia-mcp/pull/42) — **ci(deps): bump actions/checkout from 4 to 7** · open 96d · last activity 61d ago · @dependabot[bot] 🕒
- [ersilia-mcp #41](https://github.com/ersilia-os/ersilia-mcp/pull/41) — **ci(deps): bump actions/setup-python from 5 to 7** · open 96d · last activity 61d ago · @dependabot[bot] 🕒
- `ersilia-stats-capstone` (private) — 2 stale PRs · last activity 126d ago 🕒

_6 stale of 49 open PRs._

### Long-open issues
- [ersilia #1147](https://github.com/ersilia-os/ersilia/issues/1147) — **🐅 Epic: Adding support for Authentication in Ersilia** · open 908d · last activity 1d ago · @DhanshreeA
- [ersilia #1640](https://github.com/ersilia-os/ersilia/issues/1640) — **🐅 Epic: GPU Support for the Ersilia Model Hub** · open 574d · last activity 1d ago · @miquelduranfrigola
- [eosframes #2](https://github.com/ersilia-os/eosframes/issues/2) — **Feedback 19th August** · open 468d · last activity 1d ago · @miquelduranfrigola
- [zairachem-docker #32](https://github.com/ersilia-os/zairachem-docker/issues/32) — **xai4chem compatibility with zairachem** · open 314d · last activity 6d ago · @JHlozek
- [ersilia-maintenance #461](https://github.com/ersilia-os/ersilia-maintenance/issues/461) — **Another mid-term maintenance feature** · open 259d · last activity 259d ago · @GemmaTuron 🕒
- [ersilia-pack #92](https://github.com/ersilia-os/ersilia-pack/issues/92) — **Currently no support for Uvicorn / FastAPI `root_path`** · open 255d · last activity 7d ago · @jepdavidson
- [eosframes #3](https://github.com/ersilia-os/eosframes/issues/3) — **Consolidate h5 keys with Ersilia** · open 236d · last activity 236d ago · @GemmaTuron 🕒
- [stylia #5](https://github.com/ersilia-os/stylia/issues/5) — **stylia.label's panel letter (abc) sits right of the ylabel/tick numbers instead of left of them** · open 112d · last activity 112d ago · @arnaucoma24 🕒
- [eosquality #1](https://github.com/ersilia-os/eosquality/issues/1) — **download 403s (base URL missing data/ segment) and RDKit check rejects any patch-version difference** · open 76d · last activity 76d ago · @GemmaTuron 🕒
- [ersilia #1919](https://github.com/ersilia-os/ersilia/issues/1919) — **🐈 Task: Audit and validation of generative models** · open 74d · last activity 4d ago · @arnaucoma24
- `tcolf-antimalarials` (private) — 1 open issue

_…and 22 more open issues (33 open in total)._

### 💡 Easy wins
- [eosframes #4](https://github.com/ersilia-os/eosframes/issues/4) — **New-functionalities branch outdated** · merge or delete one branch · @GemmaTuron
- [ersilia-mcp #49](https://github.com/ersilia-os/ersilia-mcp/issues/49) — **🐛 Bug: predict can overwrite its input file** · fix is ready in PR #50 · @ECD5A
- [ersilia-skills #52](https://github.com/ersilia-os/ersilia-skills/issues/52) — **GitHub Digest check for idle branches** · likely covered by PR #69 · @miquelduranfrigola
- [chem-sampler #7](https://github.com/ersilia-os/chem-sampler/issues/7) — **Remove models from the store** · one well-specified CLI command · @arnaucoma24
- [eosquality #33](https://github.com/ersilia-os/eosquality/issues/33) — **Save model version** · record one version field · @GemmaTuron

## 🔧 Registry alignment

0 missing · 0 ghost · 3 status · 0 type · 0 uncurated.

### Status / Type mismatches
- `chembl-binary-tasks` — Status: Airtable «Completed, Archived» vs GitHub «Completed»
- `h3d-mtb-metabolism` — Status: Airtable «Completed, Archived» vs GitHub «Completed»
- `zaira-chem-tdc-benchmark` — Status: Airtable «Completed, Archived» vs GitHub «Completed»

### Possibly out of date
- `aws-utils` — marked Completed but had activity this week
- `digests` — marked Completed but had activity this week
- `eos-template` — marked Completed but had activity this week
- `eosvc` — marked Completed but had activity this week
- `ersilia` — marked Completed but had activity this week
- `ersilia-gui` — marked Archived but had activity this week
- `ersilia-metadata-annotation` — marked Archived but had activity this week
- `ersilia-model-workflows` — marked Completed but had activity this week
- `ersilia-pack` — marked Completed but had activity this week
- `lazy-qsar` — marked Completed but had activity this week
- `tuimux` — marked Completed but had activity this week

## 🧹 Housekeeping

36 stale branches in 17 repos (23 merged · 2 closed · 11 idle) · 2 org forks · 3 idle personal forks.

### Stale branches
- `chemicl` (private) — 9 branches (8 merged, 1 closed)
- `ersilia-pack` — 6 branches (4 merged, 1 closed, 1 idle)
- `ersilia-hub` — 4 branches (1 merged, 3 idle)
- `aws-utils` (private) — 2 branches (2 idle)
- `ersilia-stats` — 2 branches (2 merged)
- `model-launcher` — 2 branches (2 merged)
- `digests` — 1 branch (1 merged)
- `eosframes` — 1 branch (1 idle)
- `ersilia` — 1 branch (1 idle)
- `h3d-mtb-bioactivity` (private) — 1 branch (1 merged)

_…and 7 more repos._

### Org-owned forks
- [reinvent4](https://github.com/ersilia-os/reinvent4) — fork of MolecularAI/REINVENT4, last push 2026-02-02, 0 ahead · 47 behind
- [tune-tables-light](https://github.com/ersilia-os/tune-tables-light) — fork of Abellegese/TuneTables, last push 2025-07-17, 9 ahead · 0 behind

### Unowned
- `aws-utils` (private) — 2 stale branches; no current member authored them or maintains the repo
- `reinvent-shape-similarity` — 1 stale branch; no current member authored it or maintains the repo

### Idle personal forks
- `JHlozek/xai4chem` — fork of `xai4chem`, last push 2026-02-09
- `Marina18/eos4wt0` — fork of `eos4wt0`, last push 2025-10-09
- `Marina18/ersilia` — fork of `ersilia`, last push 2025-10-20

## 📊 Repository overview
182 tracked repos (270 model packages tracked separately) · 52 archived.  
**By type:** Analysis 74 · Package 70 · Automation 13 · Workshop 13 · App 9 · Documentation 3 · Template 3  
**By status:** Completed 74 · In progress 54 · Archived 20 · Discontinued 18 · Idle 13 · Todo 3

## ✅ Recent activity

### Pull requests merged
- [coadd-binary-tasks #2](https://github.com/ersilia-os/coadd-binary-tasks/pull/2) — **Pin LazyQSAR 3.9.2** · @arnaucoma24 · 2026-11-24
- [digests #10](https://github.com/ersilia-os/digests/pull/10) — **Add maintenance digests as a new digest family** · @Marina18 · 2026-11-24
- [eos-template #101](https://github.com/ersilia-os/eos-template/pull/101) — **Release models from the version label of the merged PR** · @GemmaTuron · 2026-11-25
- [eos-template #102](https://github.com/ersilia-os/eos-template/pull/102) — **Remove the Slack notification for new issues** · @GemmaTuron · 2026-11-26
- [eosquality](https://github.com/ersilia-os/eosquality/pulls?q=is%3Apr+is%3Amerged) — **18 PRs merged** (#35–#53): storage and artifact layout, a five-part review clean-up, releases 0.3.0 to 0.3.2 · @miquelduranfrigola · 2026-11-30 to 2026-12-01
- [eosvc #3](https://github.com/ersilia-os/eosvc/pull/3) — **No warning when there is no .env and the AWS default chain is used** · @miquelduranfrigola · 2026-12-01
- [ersilia #1975](https://github.com/ersilia-os/ersilia/pull/1975) — **Forward ERSILIA_WARM to the model's Docker container** · @Marina18 · 2026-11-26
- [ersilia #1978](https://github.com/ersilia-os/ersilia/pull/1978) — **Remove broken 'ersilia publish' command** · @Marina18 · 2026-11-26
- [ersilia #1979](https://github.com/ersilia-os/ersilia/pull/1979) — **Test/improvements** · @Marina18 · 2026-11-26
- [ersilia-book #9](https://github.com/ersilia-os/ersilia-book/pull/9) — **Model contribution pages: align with the skills and today's workflows** · @TiagoJanela · 2026-11-27
- [ersilia-book #10](https://github.com/ersilia-os/ersilia-book/pull/10) — **Remove Git LFS from the installation and troubleshooting pages** · @arnaucoma24 · 2026-11-26
- [ersilia-book #11](https://github.com/ersilia-os/ersilia-book/pull/11) 🐛 — **Fix the slug, description and publication rules in the model template page** · @arnaucoma24 · 2026-11-27
- [ersilia-book #12](https://github.com/ersilia-os/ersilia-book/pull/12) 🐛 — **Fix the broken CI/CD workflows link on the Apptainer images page** · @arnaucoma24 · 2026-11-27
- [ersilia-model-hub-paper #1](https://github.com/ersilia-os/ersilia-model-hub-paper/pull/1) — **Pin Airtable snapshot 2026-11-09 and version step-04 predictions** · @GemmaTuron · 2026-11-27
- [ersilia-model-hub-paper #2](https://github.com/ersilia-os/ersilia-model-hub-paper/pull/2) — **Add eosquality training figure script** · @miquelduranfrigola · 2026-11-30
- [ersilia-model-hub-paper #3](https://github.com/ersilia-os/ersilia-model-hub-paper/pull/3) — **Restructure script 00; new Airtable snapshot and one Isaura folder** · @GemmaTuron · 2026-11-30
- [ersilia-model-hub-paper #4](https://github.com/ersilia-os/ersilia-model-hub-paper/pull/4) — **Commit the Airtable snapshot to config/ and guard against re-downloads** · @GemmaTuron · 2026-11-30
- [ersilia-model-hub-paper #6](https://github.com/ersilia-os/ersilia-model-hub-paper/pull/6) — **Update config for the 2026-11-30 snapshot; collect step 04 from the cluster** · @GemmaTuron · 2026-12-01
- [ersilia-model-workflows #17](https://github.com/ersilia-os/ersilia-model-workflows/pull/17) — **Keep Status Test in post-model-upload** · @GemmaTuron · 2026-11-24
- [ersilia-model-workflows #18](https://github.com/ersilia-os/ersilia-model-workflows/pull/18) — **Run the source test before writing metadata; keep an existing Incorporation Date** · @GemmaTuron · 2026-11-24
- [ersilia-model-workflows #19](https://github.com/ersilia-os/ersilia-model-workflows/pull/19) — **Update Airtable from the checked-out metadata file, not the raw GitHub cache** · @GemmaTuron · 2026-11-24
- [ersilia-model-workflows #20](https://github.com/ersilia-os/ersilia-model-workflows/pull/20) — **Require amd64; publish arm64 only when it built and passed (1b-i+ii)** · @GemmaTuron · 2026-11-24
- [ersilia-model-workflows #21](https://github.com/ersilia-os/ersilia-model-workflows/pull/21) — **PR test: check out the PR head commit, from a fork or a branch (fixes #14)** · @GemmaTuron · 2026-11-24
- [ersilia-model-workflows #22](https://github.com/ersilia-os/ersilia-model-workflows/pull/22) — **Automate model releases from a version label on the PR** · @GemmaTuron · 2026-11-25
- [ersilia-model-workflows #23](https://github.com/ersilia-os/ersilia-model-workflows/pull/23) — **Remove the shared Slack workflow** · @GemmaTuron · 2026-11-26
- [ersilia-model-workflows #24](https://github.com/ersilia-os/ersilia-model-workflows/pull/24) — **Make post-model-upload safe to re-run and validate metadata before co…** · @Marina18 · 2026-11-26
- [ersilia-pack #95](https://github.com/ersilia-os/ersilia-pack/pull/95) 📄 — **Document warm serving in README** · @SoufianeAatab · 2026-11-24
- [ersilia-pack #99](https://github.com/ersilia-os/ersilia-pack/pull/99) — **Leave model/framework/fit out of the bundle** · @GemmaTuron · 2026-11-26
- [ersilia-pack #100](https://github.com/ersilia-os/ersilia-pack/pull/100) — **Fail the pack when installing the model dependencies fails** · @GemmaTuron · 2026-11-24
- [ersilia-skills #68](https://github.com/ersilia-os/ersilia-skills/pull/68) — **Hub-fit criteria: generator-input rule for literature-digest, literature-review and paper-to-model-assessment** · @arnaucoma24 · 2026-11-26
- [ersilia-skills #69](https://github.com/ersilia-os/ersilia-skills/pull/69) — **github-digest: flag stale branches and forks, open housekeeping issues on approval** · @GemmaTuron · 2026-11-27
- [ersilia-skills #70](https://github.com/ersilia-os/ersilia-skills/pull/70) — **Incorporation PR and release skills: version labels and automatic releases** · @TiagoJanela · 2026-11-27
- [ersilia-skills #71](https://github.com/ersilia-os/ersilia-skills/pull/71) — **github-digest: weekly Slack nudges per person for issues, branches and forks** · @GemmaTuron · 2026-11-27
- [ersilia-skills #72](https://github.com/ersilia-os/ersilia-skills/pull/72) — **Add model-precalculation skill and Airtable check in model-monitoring** · @GemmaTuron · 2026-11-27
- [ersilia-skills #79](https://github.com/ersilia-os/ersilia-skills/pull/79) — **literature-digest: verify licences from the repo, run Gmail readers on Sonnet** · @miquelduranfrigola · 2026-11-30
- [eu-openscreen-antimicrobial-tasks #2](https://github.com/ersilia-os/eu-openscreen-antimicrobial-tasks/pull/2) — **Pin LazyQSAR 3.9.2** · @arnaucoma24 · 2026-11-24
- [isaura #33](https://github.com/ersilia-os/isaura/pull/33) 🐛 — **fix: support repeated wide writes (#32) and duckdb 2 reads (#31);** · @Marina18 · 2026-11-24
- [lazy-chemvis #2](https://github.com/ersilia-os/lazy-chemvis/pull/2) — **Chore/publication readiness** · @Marina18 · 2026-11-25
- [lazy-qsar #74](https://github.com/ersilia-os/lazy-qsar/pull/74) — **allow_kernel_svm flag: opt out of the SVM head for private data (3.9.6)** · @arnaucoma24 · 2026-11-30
- [lazy-qsar #75](https://github.com/ersilia-os/lazy-qsar/pull/75) — **Remove the unrelated chemeleon PyPI package from the descriptors extra** · @arnaucoma24 · 2026-11-24
- [lazy-qsar #76](https://github.com/ersilia-os/lazy-qsar/pull/76) — **release: 3.9.5, drop the unrelated chemeleon PyPI package** · @arnaucoma24 · 2026-11-24
- [tuimux](https://github.com/ersilia-os/tuimux/pulls?q=is%3Apr+is%3Amerged) — **14 PRs merged** (#25–#38): hardware columns, a filter bar, Linux terminals, releases v0.4.0 to v0.5.3 · @miquelduranfrigola · 2026-11-28 to 2026-11-29
- [zairachem-docker #78](https://github.com/ersilia-os/zairachem-docker/pull/78) — **Keep duckdb below 2 in the isaura extra** · @TiagoJanela · 2026-11-24
- [zairachem-docker #79](https://github.com/ersilia-os/zairachem-docker/pull/79) 🔧 — **Update matplotlib requirement from 3.10.0 to 3.11.2** · @dependabot[bot] · 2026-11-24
- [zairachem-docker #80](https://github.com/ersilia-os/zairachem-docker/pull/80) 🔧 — **Update click requirement from 8.4.2 to 8.5.0** · @dependabot[bot] · 2026-11-24
- [zairachem-docker #81](https://github.com/ersilia-os/zairachem-docker/pull/81) — **Write held descriptor matrices to the store in chunks** · @TiagoJanela · 2026-11-24
- [zairachem-docker #82](https://github.com/ersilia-os/zairachem-docker/pull/82) — **Bump isaura extra to 2.4.3** · @GemmaTuron · 2026-11-24
- [zairachem-docker #83](https://github.com/ersilia-os/zairachem-docker/pull/83) — **Stop when the installed LazyQSAR is not the pinned release** · @TiagoJanela · 2026-11-24
- [zairachem-docker #84](https://github.com/ersilia-os/zairachem-docker/pull/84) — **Name each descriptor left out for want of a transformer** · @TiagoJanela · 2026-11-24
- [zairachem-docker #85](https://github.com/ersilia-os/zairachem-docker/pull/85) — **Pin lazyqsar 3.9.3** · @TiagoJanela · 2026-11-24
- [zairachem-docker #86](https://github.com/ersilia-os/zairachem-docker/pull/86) — **Score the training matrix's applicability domain once and reuse the scores** · @TiagoJanela · 2026-11-24
- [zairachem-docker #88](https://github.com/ersilia-os/zairachem-docker/pull/88) 🐛 — **Fix two fresh-install setup issues: containerd image check and isaura migrate message** · @GemmaTuron · 2026-11-24
- [zairachem-docker #89](https://github.com/ersilia-os/zairachem-docker/pull/89) — **install.sh: read the default models from DEFAULT_FEATURIZERS and DEFAULT_PROJECTIONS** · @TiagoJanela · 2026-11-27
- [zairachem-docker #90](https://github.com/ersilia-os/zairachem-docker/pull/90) — **Pin each default descriptor to a major version, and run a released tag of it** · @TiagoJanela · 2026-11-27
- `chemicl` (private) — 1 PR
- `ersilia-skills-private` (private) — 1 PR
- `tcolf-antimalarials` (private) — 9 PRs

### Pull requests opened
_108 opened in total; the 84 that were also merged this week are listed above._
- [eos-template #103](https://github.com/ersilia-os/eos-template/pull/103) — **Update the Versioning section of CLAUDE.md to the current rules** · @arnaucoma24 · 2026-11-27
- [eosquality #38](https://github.com/ersilia-os/eosquality/pull/38) 🔧 — **ci: diagnose the slow test jobs on Intel runners (do not merge)** · @miquelduranfrigola · 2026-11-30
- [eosquality #54](https://github.com/ersilia-os/eosquality/pull/54) — **scripts: the pre-fit downloads the training sets from the model's eosvc storage** · @miquelduranfrigola · 2026-12-01
- [ersilia #1980](https://github.com/ersilia-os/ersilia/pull/1980) 🐛 — **Fix RMSE calculation to divide by sample count inside square root** · @chenyangsu · 2026-11-27
- [ersilia #1984](https://github.com/ersilia-os/ersilia/pull/1984) 🔧 — **build(deps): update validators requirement from ~0.21.0 to >=0.21,<0.36** · @dependabot[bot] · 2026-12-01
- [ersilia #1985](https://github.com/ersilia-os/ersilia/pull/1985) 🔧 — **build(deps): update pytest requirement from ^7.4.0 to >=7.4,<10.0** · @dependabot[bot] · 2026-12-01
- [ersilia #1986](https://github.com/ersilia-os/ersilia/pull/1986) 🔧 — **build(deps): update pytest-benchmark requirement from <=4.0.0 to <=5.0.1** · @dependabot[bot] · 2026-12-01
- [ersilia #1987](https://github.com/ersilia-os/ersilia/pull/1987) 🔧 — **build(deps): update aiohttp requirement from >=3.10.11,<3.14.0 to >=3.10.11,<3.15.0** · @dependabot[bot] · 2026-12-01
- [ersilia #1988](https://github.com/ersilia-os/ersilia/pull/1988) 🔧 — **build(deps): update aiofiles requirement from <=24.1.0 to <=25.1.0** · @dependabot[bot] · 2026-12-01
- [ersilia-model-hub-paper #5](https://github.com/ersilia-os/ersilia-model-hub-paper/pull/5) — **Add endpoints atlas: top-tail layout, example molecules, terrain maps** · @miquelduranfrigola · 2026-11-30
- [ersilia-skills #73](https://github.com/ersilia-os/ersilia-skills/pull/73) — **docs-drift: new skill to find documentation that no longer matches the code** · @GemmaTuron · 2026-11-27
- [ersilia-skills #74](https://github.com/ersilia-os/ersilia-skills/pull/74) — **Update model-incorporation-code to the load_tool / run_tool main.py** · @arnaucoma24 · 2026-11-27
- [ersilia-skills #75](https://github.com/ersilia-os/ersilia-skills/pull/75) — **List /model-optimization as an optional step in the incorporation skills** · @arnaucoma24 · 2026-11-27
- [ersilia-skills #76](https://github.com/ersilia-os/ersilia-skills/pull/76) — **model-incorporation-release: monitor the release instead of making one** · @arnaucoma24 · 2026-11-27
- [ersilia-skills #77](https://github.com/ersilia-os/ersilia-skills/pull/77) — **Remove the metadata-defects feature from model-incorporation-digest** · @arnaucoma24 · 2026-11-27
- [ersilia-skills #78](https://github.com/ersilia-os/ersilia-skills/pull/78) 🐛 — **Fix stale facts in the test and fixing troubleshooting references** · @arnaucoma24 · 2026-11-27
- [ersilia-skills #80](https://github.com/ersilia-os/ersilia-skills/pull/80) — **model-incorporation-code: direction of uncertainty and projection columns** · @arnaucoma24 · 2026-11-30
- [ersilia-skills #81](https://github.com/ersilia-os/ersilia-skills/pull/81) — **model-precalculation: check eosquality in its new pre-fitted store** · @GemmaTuron · 2026-11-30
- [ersilia-skills #82](https://github.com/ersilia-os/ersilia-skills/pull/82) — **Record training data and its data licence in fit/training_data/** · @GemmaTuron · 2026-12-01
- [tuimux #24](https://github.com/ersilia-os/tuimux/pull/24) 🔧 — **Bump ruff from 0.17.5 to 0.17.6** · @dependabot[bot] · 2026-11-25
- [zairachem-docker #91](https://github.com/ersilia-os/zairachem-docker/pull/91) 🔧 — **Update pyyaml requirement from 6.0.3 to 6.0.4** · @dependabot[bot] · 2026-11-30
- [zairachem-docker #92](https://github.com/ersilia-os/zairachem-docker/pull/92) 🔧 — **Update rdkit requirement from 2024.3.6 to 2026.9.2** · @dependabot[bot] · 2026-11-30
- [zairachem-docker #93](https://github.com/ersilia-os/zairachem-docker/pull/93) 🔧 — **Update eosframes requirement from 1.1.0 to 1.2.0** · @dependabot[bot] · 2026-11-30
- `ersilia-skills-private` (private) — 1 PR

### Issues closed
- [ersilia #1913](https://github.com/ersilia-os/ersilia/issues/1913) — **🐈 Task: Debug logs and temporary files are removed on execution failure** · @SoufianeAatab · 2026-11-26
- [ersilia #1916](https://github.com/ersilia-os/ersilia/issues/1916) ✨ — **🐈 Task: Migrate Similarity models to local** · @arnaucoma24 · 2026-11-30
- [ersilia #1918](https://github.com/ersilia-os/ersilia/issues/1918) ✨ — **📑 Feature Request: Release automatization** · @arnaucoma24 · 2026-11-30
- [ersilia #1942](https://github.com/ersilia-os/ersilia/issues/1942) — **Update remaining LazyQSAR models to v3.6.3** · @arnaucoma24 · 2026-11-26
- [ersilia #1952](https://github.com/ersilia-os/ersilia/issues/1952) — **🐅 Epic: Hub-wide model release backlog: version bumps after fixes** · @TiagoJanela · 2026-11-30
- [ersilia #1963](https://github.com/ersilia-os/ersilia/issues/1963) — **ersilia test: output CSV reader ignores quoting, so columns with commas skip the consistency check** · @arnaucoma24 · 2026-11-26
- [ersilia #1964](https://github.com/ersilia-os/ersilia/issues/1964) — **Post-upload can leave 'null' performance values that fail every later image-test re-run** · @arnaucoma24 · 2026-11-26
- [ersilia #1967](https://github.com/ersilia-os/ersilia/issues/1967) — **🐅 Epic: One storage rule for model checkpoints (Git or eosvc, no Git LFS)** · @arnaucoma24 · 2026-11-26
- [ersilia #1968](https://github.com/ersilia-os/ersilia/issues/1968) ✨ — **📑 Feature Request: Adapt deep test to Generative models** · @Marina18 · 2026-11-26
- [ersilia #1970](https://github.com/ersilia-os/ersilia/issues/1970) — **🦠 Model Request: Workflow Sandbox Test** · @GemmaTuron · 2026-11-26
- [ersilia #1973](https://github.com/ersilia-os/ersilia/issues/1973) 🐛 — **🐛 Bug: Publish command** · @GemmaTuron · 2026-11-26
- [ersilia #1974](https://github.com/ersilia-os/ersilia/issues/1974) — **🦠 Model Request: Macroscopic pKa and Protonation States** · @TiagoJanela · 2026-11-27
- [ersilia-hub #9](https://github.com/ersilia-os/ersilia-hub/issues/9) — **Upcoming changes to Bitnami images and charts** · @bitnami-bot · 2026-11-24
- [ersilia-metadata-annotation #1](https://github.com/ersilia-os/ersilia-metadata-annotation/issues/1) — **Initial thoughts** · @miquelduranfrigola · 2026-11-24
- [ersilia-model-workflows #8](https://github.com/ersilia-os/ersilia-model-workflows/issues/8) — **Slack "new issue" notifier fails in all model repos: #model-announcements was archived** · @arnaucoma24 · 2026-11-24
- [ersilia-model-workflows #14](https://github.com/ersilia-os/ersilia-model-workflows/issues/14) — **PR test runs on the fork's default branch, not the PR's code** · @arnaucoma24 · 2026-11-24
- [ersilia-pack #98](https://github.com/ersilia-os/ersilia-pack/issues/98) — **Ersilia Warm parameter** · @GemmaTuron · 2026-11-26
- [ersilia-skills #28](https://github.com/ersilia-os/ersilia-skills/issues/28) — **Gap Generative Modeling** · @arnaucoma24 · 2026-11-26
- [isaura #29](https://github.com/ersilia-os/isaura/issues/29) — **IsauraReader.read(df=...) returns the first call's rows on every later call (_prepare_read caches its result)** · @miquelduranfrigola · 2026-11-24
- [isaura #31](https://github.com/ersilia-os/isaura/issues/31) — **Narrow-model reads fail with duckdb 2.x (fetch_record_batch removed); released versions lack the duckdb<2 pin** · @TiagoJanela · 2026-11-24
- [isaura #32](https://github.com/ersilia-os/isaura/issues/32) — **Second `IsauraWriter.write()` on a wide model fails with "Cannot operate on a closed database"** · @TiagoJanela · 2026-11-24
- [lazy-qsar #73](https://github.com/ersilia-os/lazy-qsar/issues/73) — **Kernel SVM heads store training rows in saved checkpoints** · @arnaucoma24 · 2026-11-30
- [lazy-qsar #77](https://github.com/ersilia-os/lazy-qsar/issues/77) — **Housekeeping: stale branches** · @GemmaTuron · 2026-11-26
- [lazy-qsar #78](https://github.com/ersilia-os/lazy-qsar/issues/78) — **Housekeeping: stale branches** · @GemmaTuron · 2026-11-26
- [zairachem-docker #31](https://github.com/ersilia-os/zairachem-docker/issues/31) — **Ersilia unregistered models** · @GemmaTuron · 2026-11-24
- [zairachem-docker #45](https://github.com/ersilia-os/zairachem-docker/issues/45) — **Pipeline Tweaks** · @JHlozek · 2026-11-24
- [zairachem-docker #73](https://github.com/ersilia-os/zairachem-docker/issues/73) — **a model owner's image push blocks every user's next run** · @TiagoJanela · 2026-11-27
- [zairachem-docker #87](https://github.com/ersilia-os/zairachem-docker/issues/87) — **Release candidate `rc/lazyqsar-3.9.3`: please test before the PRs merge** · @TiagoJanela · 2026-11-24
- `aws-utils` (private) — 6 issues
- `ersilia-gui` (private) — 3 issues
- `west-africa-mtb-lineage-drug-responses` (private) — 5 issues

### Issues opened
- [eosquality #33](https://github.com/ersilia-os/eosquality/issues/33) — **Save model version** · @GemmaTuron · 2026-11-27
- [eosquality #34](https://github.com/ersilia-os/eosquality/issues/34) — **Training data collection for Hard Labels** · @GemmaTuron · 2026-11-27
- [ersilia #1974](https://github.com/ersilia-os/ersilia/issues/1974) — **🦠 Model Request: Macroscopic pKa and Protonation States** · @TiagoJanela · 2026-11-25
- [ersilia #1976](https://github.com/ersilia-os/ersilia/issues/1976) — **Add a storage guard check to the model workflows (follow-up of #1967)** · @arnaucoma24 · 2026-11-26
- [ersilia #1977](https://github.com/ersilia-os/ersilia/issues/1977) — **Harmonise the model repositories: other repositories, .gitignore, Dockerfile models and unused files (follow-up of #1967)** · @arnaucoma24 · 2026-11-26
- [ersilia #1981](https://github.com/ersilia-os/ersilia/issues/1981) — **🐈 Task: Check that `direction` in run_columns.csv is coherent across the Hub** · @arnaucoma24 · 2026-11-30
- [ersilia #1982](https://github.com/ersilia-os/ersilia/issues/1982) — **Release follow-up: arm64 images, workflow gaps and CI runs after #1952** · @arnaucoma24 · 2026-11-30
- [ersilia #1983](https://github.com/ersilia-os/ersilia/issues/1983) — **🐈 Task: Add Data-related metadata fields** · @GemmaTuron · 2026-11-30
- [ersilia-book #13](https://github.com/ersilia-os/ersilia-book/issues/13) — **Make the model incorporation workflow page shorter for entry-level users** · @arnaucoma24 · 2026-11-27
- [ersilia-model-workflows #25](https://github.com/ersilia-os/ersilia-model-workflows/issues/25) — **resolve-release can miss the merged PR right after a merge, so the model is rebuilt but not released** · @arnaucoma24 · 2026-11-30
- [isaura #32](https://github.com/ersilia-os/isaura/issues/32) — **Second `IsauraWriter.write()` on a wide model fails with "Cannot operate on a closed database"** · @TiagoJanela · 2026-11-24
- [lazy-qsar #73](https://github.com/ersilia-os/lazy-qsar/issues/73) — **Kernel SVM heads store training rows in saved checkpoints** · @arnaucoma24 · 2026-11-24
- [lazy-qsar #77](https://github.com/ersilia-os/lazy-qsar/issues/77) — **Housekeeping: stale branches** · @GemmaTuron · 2026-11-26
- [lazy-qsar #78](https://github.com/ersilia-os/lazy-qsar/issues/78) — **Housekeeping: stale branches** · @GemmaTuron · 2026-11-26

**Model repos (eosXXXX):** 53 PRs merged · 54 opened · 12 issues closed · 4 opened — across 64 repos. Managed via the model-incorporation flow.
