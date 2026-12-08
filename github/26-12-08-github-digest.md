# Ersilia GitHub Digest — Week of 2026-12-08

**Connectors:** GitHub 🟢 · Airtable 🟢  
**Markers:** 🐛 Bug · ✨ Feature · 📄 Docs · 🔧 Infra · 🕒 Stale

## ✨ Highlights
Busiest on `tcolf-antimalarials` (stage 09 and 10 work and the experiment-log clean-up), `ersilia-skills` and `tuimux` (v0.5.4 and v0.5.5 released). The standout change is `ersilia-model-hub-paper`, where #10 and #11 moved the pipeline to the v1 ChEMBL antimicrobial models and added the atlas panels. 70 PRs were merged in non-model repos, plus 32 in model repos. Registry is close to in sync: one repo is missing and three Status values differ from GitHub.

## ⚠️ Needs attention

### Waiting for an answer
- [eos74km #3](https://github.com/ersilia-os/eos74km/issues/3) — **Model test during fetch produces empty values and self-deletes** · last reply from @guth-metzlerr 128d ago · owner @Marina18

### Stale pull requests
- [ersilia-stats-capstone #140](https://github.com/ersilia-os/ersilia-stats-capstone/pull/140) — **Static HTML site: "Ersilia in numbers" + GitHub Pages deploy** · open 133d · last activity 133d ago · @miquelduranfrigola 🕒
- [ersilia-stats-capstone #139](https://github.com/ersilia-os/ersilia-stats-capstone/pull/139) — **Add initial Airtable data snapshots + restrict fetch to app tables** · open 133d · last activity 133d ago · @miquelduranfrigola 🕒
- [ersilia-model-request-app #64](https://github.com/ersilia-os/ersilia-model-request-app/pull/64) — **Fix React Server Components CVE vulnerabilities** · open 270d · last activity 130d ago · @vercel[bot] 🕒
- [ersilia-mcp #50](https://github.com/ersilia-os/ersilia-mcp/pull/50) — **fix(predict): preserve input files when writing results** · open 69d · last activity 69d ago · @ECD5A 🕒
- [ersilia-mcp #42](https://github.com/ersilia-os/ersilia-mcp/pull/42) — **ci(deps): bump actions/checkout from 4 to 7** · open 103d · last activity 68d ago · @dependabot[bot] 🕒
- [ersilia-pack #96](https://github.com/ersilia-os/ersilia-pack/pull/96) — **Add --device gpu: build from the gpu: section of install.yml** · open 31d · last activity 31d ago · @SoufianeAatab 🕒
- [ersilia-model-workflows #13](https://github.com/ersilia-os/ersilia-model-workflows/pull/13) — **Build, test and tag GPU images in CI** · open 31d · last activity 31d ago · @SoufianeAatab 🕒
_7 stale of 28 open PRs._

### Long-open issues
- [ersilia #1147](https://github.com/ersilia-os/ersilia/issues/1147) — **Adding support for Authentication in Ersilia** · open 915d · last activity 8d ago · @DhanshreeA
- [ersilia #1640](https://github.com/ersilia-os/ersilia/issues/1640) — **GPU Support for the Ersilia Model Hub** · open 581d · last activity 8d ago · @miquelduranfrigola
- [eosframes #2](https://github.com/ersilia-os/eosframes/issues/2) — **Feedback 19th August** · open 475d · last activity 8d ago · @miquelduranfrigola
- [zairachem-docker #32](https://github.com/ersilia-os/zairachem-docker/issues/32) — **xai4chem compatibility with zairachem** · open 321d · last activity 13d ago · @JHlozek
- [ersilia-maintenance #461](https://github.com/ersilia-os/ersilia-maintenance/issues/461) — **Another mid-term maintenance feature** · open 266d · last activity 266d ago · @GemmaTuron 🕒
- [ersilia-pack #92](https://github.com/ersilia-os/ersilia-pack/issues/92) — **Currently no support for Uvicorn / FastAPI `root_path`** · open 262d · last activity 14d ago · @jepdavidson
- [eosframes #3](https://github.com/ersilia-os/eosframes/issues/3) — **Consolidate h5 keys with Ersilia** · open 243d · last activity 243d ago · @GemmaTuron 🕒
- [stylia #5](https://github.com/ersilia-os/stylia/issues/5) — **stylia.label's panel letter (abc) sits right of the ylabel/tick numbers instead of left of them** · open 119d · last activity 119d ago · @arnaucoma24 🕒
- [eosquality #1](https://github.com/ersilia-os/eosquality/issues/1) — **download 403s (base URL missing data/ segment) and RDKit check rejects any patch-version difference** · open 83d · last activity 83d ago · @GemmaTuron 🕒
- [tcolf-antimalarials #45](https://github.com/ersilia-os/tcolf-antimalarials/issues/45) — **MMV_HGL confirmatory cascade: AND or OR? Two in-tree readings of Dechering et al. disagree** · open 83d · last activity 83d ago · @TiagoJanela 🕒
_…and 29 more open issues (39 open in total)._

### 💡 Easy wins
- [isaura #34](https://github.com/ersilia-os/isaura/issues/34) — **Bump to pandas 3?** · one dependency bump · @GemmaTuron
- [isaura #35](https://github.com/ersilia-os/isaura/issues/35) — **Remove old versions from chembl models** · clean-up of old versions · @GemmaTuron
- [eosframes #4](https://github.com/ersilia-os/eosframes/issues/4) — **New-functionalities branch outdated** · update an outdated branch · @GemmaTuron
- [ersilia-skills #52](https://github.com/ersilia-os/ersilia-skills/issues/52) — **GitHub Digest check for idle branches** · may already be covered by Housekeeping · @miquelduranfrigola
- [ersilia-mcp #49](https://github.com/ersilia-os/ersilia-mcp/issues/49) — **predict can overwrite its input file** · fix PR #50 is open and awaits review · @ECD5A

## 🔧 Registry alignment

1 missing · 0 ghost · 3 status · 0 type · 0 uncurated.

### Missing from registry
- [os4ls-kickoff-meeting](https://github.com/ersilia-os/os4ls-kickoff-meeting) — in GitHub, not in the Repositories table

### Status / Type mismatches
- `chembl-binary-tasks` — Status: Airtable «Completed, Archived» vs GitHub «Completed»
- `h3d-mtb-metabolism` — Status: Airtable «Completed, Archived» vs GitHub «Completed»
- `zaira-chem-tdc-benchmark` — Status: Airtable «Completed, Archived» vs GitHub «Completed»

### Possibly out of date
- `chembl-antimicrobial-models` — marked Completed but had activity this week
- `digests` — marked Completed but had activity this week
- `eos-template` — marked Completed but had activity this week
- `eosvc` — marked Completed but had activity this week
- `ersilia` — marked Completed but had activity this week
- `ersilia-model-browser` — marked Completed but had activity this week
- `ersilia-pack` — marked Completed but had activity this week
- `tuimux` — marked Completed but had activity this week

## 🧹 Housekeeping

43 stale branches in 21 repos (30 merged · 2 closed · 11 idle) · 2 org forks · 3 idle personal forks.

### Stale branches
- `chemicl` — 9 branches (8 merged, 1 closed)
- `ersilia-pack` — 6 branches (4 merged, 1 closed, 1 idle)
- `ersilia-book` — 4 branches (4 merged)
- `ersilia-hub` — 4 branches (1 merged, 3 idle)
- `aws-utils` — 2 branches (2 idle)
- `ersilia-stats` — 2 branches (2 merged)
- `model-launcher` — 2 branches (2 merged)
- `digests` — 1 branch (1 merged)
- `eos-analysis-template` — 1 branch (1 merged)
- `eosframes` — 1 branch (1 idle)
_…and 11 more repos._

### Org-owned forks
- [reinvent4](https://github.com/ersilia-os/reinvent4) — fork of MolecularAI/REINVENT4, last push 2026-02-02, 0 ahead · 47 behind
- [tune-tables-light](https://github.com/ersilia-os/tune-tables-light) — fork of Abellegese/TuneTables, last push 2025-07-17, 9 ahead · 0 behind

### Unowned
- `aws-utils` — 2 stale branches; no current member authored them or maintains the repo
- `reinvent-shape-similarity` — 1 stale branch; no current member authored it or maintains the repo

### Idle personal forks
- `JHlozek/xai4chem` — fork of `xai4chem`, last push 2026-02-09
- `Marina18/eos4wt0` — fork of `eos4wt0`, last push 2025-10-09
- `Marina18/ersilia` — fork of `ersilia`, last push 2025-10-20

## 📊 Repository overview
183 tracked repos (270 model packages tracked separately) · 53 archived.  
**By type:** Analysis 74 · Package 70 · Automation 13 · Workshop 13 · App 9 · Documentation 3 · Template 3 · unset 1  
**By status:** Completed 74 · In progress 54 · Archived 20 · Discontinued 18 · Idle 13 · Todo 3 · unset 1

## ✅ Recent activity

### Pull requests merged
- [chembl-antimicrobial-models #1](https://github.com/ersilia-os/chembl-antimicrobial-models/pull/1) — **Weight the consensus by AUPRC lift and training-set size** · @GemmaTuron · 2026-12-07
- [digests #11](https://github.com/ersilia-os/digests/pull/11) — **maintenance digest** · @Marina18 · 2026-12-01
- [eos-template #103](https://github.com/ersilia-os/eos-template/pull/103) — **Update the Versioning section of CLAUDE.md to the current rules** · @arnaucoma24 · 2026-12-01
- [eos-template #104](https://github.com/ersilia-os/eos-template/pull/104) — **Update the GitHub Actions section of CLAUDE.md to the current workflows** · @TiagoJanela · 2026-12-01
- [eosquality #53](https://github.com/ersilia-os/eosquality/pull/53) — **tidy: the fit-only kNN table is never written; unused console exports removed** · @miquelduranfrigola · 2026-12-01
- [eosquality #54](https://github.com/ersilia-os/eosquality/pull/54) — **scripts: the pre-fit downloads the training sets from the model's eosvc storage** · @miquelduranfrigola · 2026-12-01
- [eosquality #55](https://github.com/ersilia-os/eosquality/pull/55) — **run: combine the output columns at run time, all or a chosen subset** · @miquelduranfrigola · 2026-12-01
- [eosquality #56](https://github.com/ersilia-os/eosquality/pull/56) — **release: version 0.4.0** · @miquelduranfrigola · 2026-12-01
- [eosquality #57](https://github.com/ersilia-os/eosquality/pull/57) — **catalog and fetch: list and download the pre-fitted models** · @miquelduranfrigola · 2026-12-01
- [eosquality #58](https://github.com/ersilia-os/eosquality/pull/58) — **release: version 0.4.1** · @miquelduranfrigola · 2026-12-01
- [eosvc #3](https://github.com/ersilia-os/eosvc/pull/3) — **No warning when there is no .env and the AWS default chain is used** · @miquelduranfrigola · 2026-12-01
- [ersilia-book #14](https://github.com/ersilia-os/ersilia-book/pull/14) 📄 — **Document the training data record of every model** · @GemmaTuron · 2026-12-03
- [ersilia-hub #33](https://github.com/ersilia-os/ersilia-hub/pull/33) — **Remove guest login + sync Airtable Deployment field (server 0.0.33, UI 0.0.22)** · @Marina18 · 2026-12-03
- [ersilia-mcp #68](https://github.com/ersilia-os/ersilia-mcp/pull/68) 🐛 — **Fix release hygiene: PyPI isaura, exact pins, version sync** · @miquelduranfrigola · 2026-12-01
- [ersilia-mcp #69](https://github.com/ersilia-os/ersilia-mcp/pull/69) — **Return structured errors from the core model tools** · @miquelduranfrigola · 2026-12-01
- [ersilia-mcp #70](https://github.com/ersilia-os/ersilia-mcp/pull/70) — **Cap tool output sizes and note that fetch_model is idempotent** · @miquelduranfrigola · 2026-12-01
- [ersilia-mcp #71](https://github.com/ersilia-os/ersilia-mcp/pull/71) — **Log the duration of every tool call** · @miquelduranfrigola · 2026-12-01
- [ersilia-mcp #72](https://github.com/ersilia-os/ersilia-mcp/pull/72) — **Report real progress for fetch, serve and predict; keep Ersilia output off stdout** · @miquelduranfrigola · 2026-12-01
- [ersilia-model-browser #1](https://github.com/ersilia-os/ersilia-model-browser/pull/1) — **Feature/new features** · @Marina18 · 2026-12-02
- [ersilia-model-browser #2](https://github.com/ersilia-os/ersilia-model-browser/pull/2) 🐛 — **fix: shorten CDN cache on /api/models** · @Marina18 · 2026-12-03
- [ersilia-model-hub-paper #5](https://github.com/ersilia-os/ersilia-model-hub-paper/pull/5) — **Add endpoints atlas: top-tail layout, example molecules, terrain maps** · @miquelduranfrigola · 2026-12-05
- [ersilia-model-hub-paper #6](https://github.com/ersilia-os/ersilia-model-hub-paper/pull/6) — **Update config for the 2026-11-30 snapshot; collect step 04 from the cluster** · @GemmaTuron · 2026-12-01
- [ersilia-model-hub-paper #7](https://github.com/ersilia-os/ersilia-model-hub-paper/pull/7) — **Remove one non-Ready model from the 2026-11-30 snapshot** · @arnaucoma24 · 2026-12-01
- [ersilia-model-hub-paper #8](https://github.com/ersilia-os/ersilia-model-hub-paper/pull/8) — **Rebuild Figure 1, collect GitHub activity in step 00, add endpoint-pair scripts** · @arnaucoma24 · 2026-12-05
- [ersilia-model-hub-paper #9](https://github.com/ersilia-os/ersilia-model-hub-paper/pull/9) — **Eosquality step 16 from published 0.4.0 artifacts; atlas updates** · @miquelduranfrigola · 2026-12-05
- [ersilia-model-hub-paper #10](https://github.com/ersilia-os/ersilia-model-hub-paper/pull/10) — **Adopt the v1 ChEMBL antimicrobial models and renumber the pipeline** · @GemmaTuron · 2026-12-07
- [ersilia-model-hub-paper #11](https://github.com/ersilia-os/ersilia-model-hub-paper/pull/11) — **Atlas panels and MolPort, literature and terrain steps on the v1 numbering** · @miquelduranfrigola · 2026-12-07
- [ersilia-skills #74](https://github.com/ersilia-os/ersilia-skills/pull/74) — **Update model-incorporation-code to the load_tool / run_tool main.py** · @arnaucoma24 · 2026-12-01
- [ersilia-skills #75](https://github.com/ersilia-os/ersilia-skills/pull/75) — **List /model-optimization as an optional step in the incorporation skills** · @arnaucoma24 · 2026-12-01
- [ersilia-skills #76](https://github.com/ersilia-os/ersilia-skills/pull/76) — **model-incorporation-release: monitor the release instead of making one** · @arnaucoma24 · 2026-12-01
- [ersilia-skills #77](https://github.com/ersilia-os/ersilia-skills/pull/77) — **Remove the metadata-defects feature from model-incorporation-digest** · @arnaucoma24 · 2026-12-01
- [ersilia-skills #78](https://github.com/ersilia-os/ersilia-skills/pull/78) 🐛 — **Fix stale facts in the test and fixing troubleshooting references** · @arnaucoma24 · 2026-12-01
- [ersilia-skills #80](https://github.com/ersilia-os/ersilia-skills/pull/80) — **model-incorporation-code: direction of uncertainty and projection columns** · @arnaucoma24 · 2026-12-07
- [ersilia-skills #82](https://github.com/ersilia-os/ersilia-skills/pull/82) — **Record training data and its data licence in fit/training_data/** · @GemmaTuron · 2026-12-03
- [ersilia-skills #83](https://github.com/ersilia-os/ersilia-skills/pull/83) — **model-incorporation-reproduce: write only the smiles column of test_molecules.csv** · @arnaucoma24 · 2026-12-01
- [ersilia-skills #84](https://github.com/ersilia-os/ersilia-skills/pull/84) — **Reword the closing lines for the monitor-only release skill** · @arnaucoma24 · 2026-12-01
- [ersilia-skills #87](https://github.com/ersilia-os/ersilia-skills/pull/87) — **github-digest: weekly Slack nudges per person (re-land #71 on main)** · @GemmaTuron · 2026-12-01
- [ersilia-skills #88](https://github.com/ersilia-os/ersilia-skills/pull/88) — **Digests: fact-check every item before review, plus November–December run fixes** · @TiagoJanela · 2026-12-03
- [ersilia-skills #89](https://github.com/ersilia-os/ersilia-skills/pull/89) — **event-discovery: replace the recall fixture's expired rows** · @TiagoJanela · 2026-12-03
- [ersilia-skills #90](https://github.com/ersilia-os/ersilia-skills/pull/90) — **Link semantic versioning rules from org CLAUDE.md** · @miquelduranfrigola · 2026-12-03
- [os4ls-kickoff-meeting #1](https://github.com/ersilia-os/os4ls-kickoff-meeting/pull/1) — **Add the Ersilia demo website for the kickoff meeting** · @miquelduranfrigola · 2026-12-06
- [os4ls-kickoff-meeting #2](https://github.com/ersilia-os/os4ls-kickoff-meeting/pull/2) — **Rename the page to Ersilia Model Hub demo** · @miquelduranfrigola · 2026-12-06
- [os4ls-kickoff-meeting #3](https://github.com/ersilia-os/os4ls-kickoff-meeting/pull/3) — **Add a recorded CLI session to the CLI page** · @miquelduranfrigola · 2026-12-06
- [tcolf-antimalarials #190](https://github.com/ersilia-os/tcolf-antimalarials/pull/190) — **Stage 09 PR 2: 09a inputs (src/rescore): 50k input, 8 training sets, ECBD table and training set** · @TiagoJanela · 2026-12-01
- [tcolf-antimalarials #191](https://github.com/ersilia-os/tcolf-antimalarials/pull/191) — **Stage 09 PR 3: 09b store seeding code (zc-09): keys, plan, smoke run; compute/seed after the fold g…** · @TiagoJanela · 2026-12-01
- [tcolf-antimalarials #192](https://github.com/ersilia-os/tcolf-antimalarials/pull/192) — **Stage 09 PR 4: 09c ZairaChem launcher and 09d TabPFN zc8 code (nothing run)** · @TiagoJanela · 2026-12-01
- [tcolf-antimalarials #193](https://github.com/ersilia-os/tcolf-antimalarials/pull/193) — **Stage 09 PR 5: 09e table + report and tools/check_stage09.py (nothing run)** · @TiagoJanela · 2026-12-01
- [tcolf-antimalarials #194](https://github.com/ersilia-os/tcolf-antimalarials/pull/194) — **Stage 09 PR 6: ruling 11, 09c adopts the 9 fitted ZairaChem models and runs only the predicts** · @TiagoJanela · 2026-12-01
- [tcolf-antimalarials #195](https://github.com/ersilia-os/tcolf-antimalarials/pull/195) — **tmp/62: 50k selection table for molecule-auditing (+ eos5gge in tmp/53 53d)** · @TiagoJanela · 2026-12-03
- [tcolf-antimalarials #196](https://github.com/ersilia-os/tcolf-antimalarials/pull/196) — **tmp/62: 62a reads the 59f MMV scores under either output name** · @TiagoJanela · 2026-12-07
- [tcolf-antimalarials #197](https://github.com/ersilia-os/tcolf-antimalarials/pull/197) — **stage09: ZairaChem similarity and spread in the deliverable; 62a reads them and the HepG2 scores** · @TiagoJanela · 2026-12-07
- [tcolf-antimalarials #198](https://github.com/ersilia-os/tcolf-antimalarials/pull/198) — **tmp/60, tmp/61: HepG2 cytotoxicity modules (ECBD, OGHL, MMV, TCAMS); tmp/53 runner sets** · @TiagoJanela · 2026-12-07
- [tcolf-antimalarials #199](https://github.com/ersilia-os/tcolf-antimalarials/pull/199) — **stage09: ruling 12, ECBD activity moves to stage 10; stage 09 scores the 8 strain/arm models (44 co…** · @TiagoJanela · 2026-12-07
- [tcolf-antimalarials #200](https://github.com/ersilia-os/tcolf-antimalarials/pull/200) — **tmp/54: Nesso-1 cluster results for 11 targets — 54g ligand_not_placed, 54j overview, LAP/M18AAP ou…** · @TiagoJanela · 2026-12-07
- [tcolf-antimalarials #201](https://github.com/ersilia-os/tcolf-antimalarials/pull/201) — **tmp/59: ZairaChem and TabPFN models on private MMV NF54 data (4 tasks) + eos4rta comparison** · @TiagoJanela · 2026-12-07
- [tcolf-antimalarials #202](https://github.com/ersilia-os/tcolf-antimalarials/pull/202) — **tmp/54: Nesso discard filter — DISCARD_FILTER (8 targets) and the P(binder) >= 0.7 flag on the 50k** · @TiagoJanela · 2026-12-07
- [tcolf-antimalarials #203](https://github.com/ersilia-os/tcolf-antimalarials/pull/203) — **tmp/56: Butina 0.7 on the full 50k (56j), generic Murcko groups (56k), 56i --clusters 07** · @TiagoJanela · 2026-12-07
- [tcolf-antimalarials #204](https://github.com/ersilia-os/tcolf-antimalarials/pull/204) 📄 — **docs: experiment log, 2026-11-27 to 2026-12-07** · @TiagoJanela · 2026-12-07
- [tcolf-antimalarials #205](https://github.com/ersilia-os/tcolf-antimalarials/pull/205) 📄 — **docs: loose docs from the main checkout (next-week plan, TabPFN licence row, env docs, knowledge pa…** · @TiagoJanela · 2026-12-07
- [tcolf-antimalarials #206](https://github.com/ersilia-os/tcolf-antimalarials/pull/206) — **tmp/54: Nesso soft filter — show the highest P(binder) and its target in the flag file** · @TiagoJanela · 2026-12-07
- [tcolf-antimalarials #207](https://github.com/ersilia-os/tcolf-antimalarials/pull/207) — **tmp/54: commit the 54e all50k scope and 54f/54g notes; ignore tmp raw drops** · @TiagoJanela · 2026-12-07
- [tcolf-antimalarials #208](https://github.com/ersilia-os/tcolf-antimalarials/pull/208) — **tmp/52: module clean-up (as-run record, superseded scripts, review fixes, README; phase B scoring o…** · @TiagoJanela · 2026-12-07
- [tcolf-antimalarials #210](https://github.com/ersilia-os/tcolf-antimalarials/pull/210) — **stage10: skeleton (src/annotations, 10a-10f) and the ECBD activity model moved from stage 09** · @TiagoJanela · 2026-12-07
- [tuimux #39](https://github.com/ersilia-os/tuimux/pull/39) — **Set tmux options in the call that opens the session** · @miquelduranfrigola · 2026-12-05
- [tuimux #40](https://github.com/ersilia-os/tuimux/pull/40) — **Fit a session to the terminal that opens it** · @miquelduranfrigola · 2026-12-05
- [tuimux #41](https://github.com/ersilia-os/tuimux/pull/41) — **Release v0.5.4** · @miquelduranfrigola · 2026-12-05
- [tuimux #42](https://github.com/ersilia-os/tuimux/pull/42) — **Make the tests pass inside a tuimux session** · @miquelduranfrigola · 2026-12-05
- [tuimux #43](https://github.com/ersilia-os/tuimux/pull/43) — **Make 'tuimux mouse off' survive the next open** · @miquelduranfrigola · 2026-12-05
- [tuimux #44](https://github.com/ersilia-os/tuimux/pull/44) — **Open Ghostty tabs through Ghostty's own scripting on macOS** · @miquelduranfrigola · 2026-12-05
- [tuimux #45](https://github.com/ersilia-os/tuimux/pull/45) — **Release v0.5.5** · @miquelduranfrigola · 2026-12-05

### Pull requests opened (not yet merged)
- [ersilia #1992](https://github.com/ersilia-os/ersilia/pull/1992) — **Rename desired_directions.txt to directions.txt** · @arnaucoma24 · 2026-12-07
- [ersilia-skills #85](https://github.com/ersilia-os/ersilia-skills/pull/85) — **model-incorporation-release: say that closing needs the issue author** · @arnaucoma24 · 2026-12-01
- [ersilia-skills #86](https://github.com/ersilia-os/ersilia-skills/pull/86) — **molecule-auditing: fix v1 PAINS/Brenk filter, slider order and MW definition** · @TiagoJanela · 2026-12-01
- [ersilia-skills #91](https://github.com/ersilia-os/ersilia-skills/pull/91) — **Fingerprint bit vectors have direction high** · @arnaucoma24 · 2026-12-07
- [tcolf-antimalarials #209](https://github.com/ersilia-os/tcolf-antimalarials/pull/209) 📄 — **docs: targets of Pf phenotypic hits (literature) — no new Nesso filter targets for now** · @TiagoJanela · 2026-12-07

### Issues closed
- [ersilia #1976](https://github.com/ersilia-os/ersilia/issues/1976) — **Add a storage guard check to the model workflows (follow-up of #1967)** · @arnaucoma24 · 2026-12-02
- [ersilia #1989](https://github.com/ersilia-os/ersilia/issues/1989) — **ersilia test: what happens when the first output column is empty or NaN?** · @arnaucoma24 · 2026-12-02

### Issues opened
- [ersilia #1989](https://github.com/ersilia-os/ersilia/issues/1989) — **ersilia test: what happens when the first output column is empty or NaN?** · @arnaucoma24 · 2026-12-01
- [ersilia #1990](https://github.com/ersilia-os/ersilia/issues/1990) 🐛 — **--from_github fetches the fit folder** · @GemmaTuron · 2026-12-01
- [ersilia #1991](https://github.com/ersilia-os/ersilia/issues/1991) — **Collect training data for all models in Ersilia** · @GemmaTuron · 2026-12-03
- [ersilia #1993](https://github.com/ersilia-os/ersilia/issues/1993) — **directions do (should) not reflect desirability** · @arnaucoma24 · 2026-12-07
- [ersilia #1994](https://github.com/ersilia-os/ersilia/issues/1994) 🐛 — **Isaura - Ersilia integration** · @GemmaTuron · 2026-12-07
- [ersilia-pack #101](https://github.com/ersilia-os/ersilia-pack/issues/101) — **Can a model with string outputs run in heavy (.bin) mode?** · @arnaucoma24 · 2026-12-01
- [isaura #34](https://github.com/ersilia-os/isaura/issues/34) — **Bump to pandas 3?** · @GemmaTuron · 2026-12-05
- [isaura #35](https://github.com/ersilia-os/isaura/issues/35) — **Remove old versions from chembl models** · @GemmaTuron · 2026-12-06

_61 PRs were opened in the window; 56 were also merged and appear only under merged._

**Model repos (eosXXXX):** 32 PRs merged · 32 opened · 0 issues closed · 0 opened — across 38 repos. Managed via the model-incorporation flow.
