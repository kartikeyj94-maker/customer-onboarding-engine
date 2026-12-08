# Provenance

This repository is a **clean snapshot** of the Customer Onboarding & Health Engine, packaged from the
[builder-track-2027](https://github.com/kartikeyj94-maker/builder-track-2027) learning repository. It was **not** created by rewriting or extracting Git history:
the full development history (commits, pull requests, review threads and CI runs) remains in the source repository.
Code and documentation were written with **AI assistance** (Claude Code) under the author's direction; see the
[Development approach](README.md#limitations-and-development-approach) section of the README.

## Documentation evolution

The checksum tables below describe the initial import at [`077921b`](https://github.com/kartikeyj94-maker/customer-onboarding-engine/commit/077921bd73b04cbda1a57be647f60db19155f4ed), not later documentation revisions. The retrospective PDR remains available at the [original source snapshot](https://github.com/kartikeyj94-maker/builder-track-2027/blob/5915f00f34f0d0a42b33ec6cad54aa5446dbe545/customer-onboarding-engine/PDR.md); the current reviewer-facing document is [CASE_STUDY.md](CASE_STUDY.md). The detailed technical reference is now [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

`PDR.md`, listed in the historical import table below, was subsequently replaced by `CASE_STUDY.md` in [commit `855d895`](https://github.com/kartikeyj94-maker/customer-onboarding-engine/commit/855d8953656f549e7bd43eb40ee6c417f779a397) (PR #2).

## Source

| | |
|---|---|
| Source repository | <https://github.com/kartikeyj94-maker/builder-track-2027> |
| Source commit | [`5915f00f34f0d0a42b33ec6cad54aa5446dbe545`](https://github.com/kartikeyj94-maker/builder-track-2027/commit/5915f00f34f0d0a42b33ec6cad54aa5446dbe545) (2026-12-07, merge of PR #11) |
| Source path | `customer-onboarding-engine/` (application, tests, docs); `LICENSE` from the repository root |
| Export method | `git archive` of the listed paths at the source commit (committed content only; no working-tree, virtual-environment, cache or customer-data files) |
| Packaged on | 2026-12-08 |

## Original pull requests and CI evidence (source repository)

| Evidence | Link |
|---|---|
| PR #9: REST API and post-sales automation (merged 2026-12-06 as `51f6e01`) | <https://github.com/kartikeyj94-maker/builder-track-2027/pull/9> |
| PR #10: customer intelligence and event-driven onboarding (merged 2026-12-07 as `6ee9817`) | <https://github.com/kartikeyj94-maker/builder-track-2027/pull/10> |
| PR #11: retrospective PRD and PDR, sprint close-out docs (merged 2026-12-07 as `5915f00`) | <https://github.com/kartikeyj94-maker/builder-track-2027/pull/11> |
| CI run 47914623370 on `main` at `6ee9817` (all 3 jobs passed) | <https://github.com/kartikeyj94-maker/builder-track-2027/actions/runs/47914623370> |
| Original CI workflow at the source commit | <https://github.com/kartikeyj94-maker/builder-track-2027/blob/5915f00f34f0d0a42b33ec6cad54aa5446dbe545/.github/workflows/python-tests.yml> |

Commit hashes, PR numbers and CI runs above refer to the source repository; they do not exist in this repository.

## Test counts

| | Source repository folder (historical) | This repository |
|---|---|---|
| FastAPI service tests (`tests/`) | 201 | 201 |
| Supporting module tests (`test_portfolio.py`) | 7 | 7 |
| Learning exercise (`test_practice.py`) | 3 | not imported |
| **`python -m pytest -q`** | **211** | **208** |

## Imported unchanged

SHA-256 of each file at the source commit. These files are byte-for-byte identical here.

| File | Source path | SHA-256 |
|---|---|---|
| `app/__init__.py` | `customer-onboarding-engine/app/__init__.py` | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` |
| `app/main.py` | `customer-onboarding-engine/app/main.py` | `6d4a0d8dd2507220279a4c0dda39ca996ce26f3814a6d9a34a9d39835fb2c188` |
| `app/models.py` | `customer-onboarding-engine/app/models.py` | `09f65540007c7ec66ce6ccb333a981f1c0a3b97d3238541e3cb1db1d8b3817ba` |
| `app/storage.py` | `customer-onboarding-engine/app/storage.py` | `b9c9c977723eb02fde3c9c397a1a6c5f3c3a99a11815ea15dbbcb68293b1d9bd` |
| `app/webhook_auth.py` | `customer-onboarding-engine/app/webhook_auth.py` | `2ff2bc24d673baedbfd89d09cea04b7578d13583325fac08e7839d71e7ec3c9d` |
| `app/services/__init__.py` | `customer-onboarding-engine/app/services/__init__.py` | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` |
| `app/services/actions.py` | `customer-onboarding-engine/app/services/actions.py` | `3aef5dfdce3fd024f8b7a1a3febb331d4e9b5d0eb82186232e00fd9e0583ec98` |
| `app/services/health.py` | `customer-onboarding-engine/app/services/health.py` | `8731cc2fd7820d4c4e51807ac0ee60039aa240c4b7b74d0137a0f7401f4a8505` |
| `app/services/onboarding.py` | `customer-onboarding-engine/app/services/onboarding.py` | `182b67bbb9dc05119a2fbd715904ebeeb13824be4b8cabfdd82d94924e522fc9` |
| `app/services/portfolio.py` | `customer-onboarding-engine/app/services/portfolio.py` | `6ab120684558400df389476f826c48c4d51589524be7639436e2588e5e2e3c9d` |
| `tests/test_actions.py` | `customer-onboarding-engine/tests/test_actions.py` | `b968445a03e8f5b8b9170d90bfbf605641619f85bbdc2f5bdb275708782264e8` |
| `tests/test_api.py` | `customer-onboarding-engine/tests/test_api.py` | `21cb85a16018422193e440f1fbb2d8e822f8949d69b4787521b3d30a48302cdb` |
| `tests/test_health.py` | `customer-onboarding-engine/tests/test_health.py` | `9a0b3bf2a40d8097e185b1d35aba336d12c6bdfab560dd1ff8d628c6c1308d92` |
| `tests/test_portfolio_summary.py` | `customer-onboarding-engine/tests/test_portfolio_summary.py` | `9b3209dfc174c16a207362a9a4c25c72af8652f598c610983958c11770f2d0be` |
| `tests/test_storage.py` | `customer-onboarding-engine/tests/test_storage.py` | `19f4022c5e4d49a1b5fe10f145de9c9a752b6c7e31cac12e23f0490a4ec947cc` |
| `portfolio_engine.py` | `customer-onboarding-engine/portfolio_engine.py` | `7907db98e4c54361a6d13776dd68b8a016882f1cbba0f7b722d27eb3007c2c3a` |
| `test_portfolio.py` | `customer-onboarding-engine/test_portfolio.py` | `600625f98c37e0c3429d1f5112bd781d57afa69eaadb84796f1a22b2b8d31af7` |
| `requirements.txt` | `customer-onboarding-engine/requirements.txt` | `e209bf43e219848cb385f8d7c13fed4999d6230cd93ab1c6a76a7f63044071e7` |
| `.env.example` | `customer-onboarding-engine/.env.example` | `73305c48ab3d0c1c1784b66f8927ed8300c62c9632b64f01d3517afe6258c47e` |
| `LICENSE` | `LICENSE` | `4b23fec23b14c153a9bfce94ace97704990915a3395b31adc3f5c9d827c55e41` |

## Imported and adapted for the standalone layout

Only changes required by the new folder structure were made: setup paths, CI links and description, the standalone
test count (208) distinguished from historical counts, a note on the PRD/PDR that their figures describe the source
repository, and removal of README sections describing learning files that were not imported.

| File | Source path | SHA-256 at source commit | SHA-256 here |
|---|---|---|---|
| `README.md` | `customer-onboarding-engine/README.md` | `558af1bd60356f44768691f676cdfa9497891422c1335777c133a4b98e162017` | `fb959937d20e85e22f93169e1003cf5dd975d4addf1f7f336355e4c891f7082d` |
| `DEMO.md` | `customer-onboarding-engine/DEMO.md` | `2a7ed7c2bac1ec9660877729a5b86bbe77de58cfc24f2a13fb4bfc28273f3efd` | `1cf5f6a69615794f21ae6ca3563e333ad1c2b8ff547a3bcb406166675b88d207` |
| `PRD.md` | `customer-onboarding-engine/PRD.md` | `2ff5f988b61e84b1634bd15753dd976b822eed6c07b356c457cb00187b3effc0` | `ebd2efe5e31c72a2ca326b8dcc46b9d31c6d335ef95674f9cce247e9eca52821` |
| `PDR.md` | `customer-onboarding-engine/PDR.md` | `a34688085b29da37c07412b10f94711551290acdfe7e3dd2da972f6d7255306e` | `d41e8f3331658b4c6f2262c463c98e8a0cc2f222178cb2954c9e92bb76528fda` |

## Created for this repository

| File | Purpose |
|---|---|
| `.gitignore` | Merged from the source repository's root and folder ignore rules |
| `.github/workflows/tests.yml` | Standalone CI: one Python 3.13 job running `python -m pytest -q` |
| `PROVENANCE.md` | This file |

## Deliberately not imported

Learning exercises, practice scripts, synthetic CSV/JSON/TXT inputs and outputs, HubSpot process notes and other
artifacts from the source folder, plus all other projects in the source repository, stay in builder-track-2027.
Local-only files (`.venv/`, caches, `.env`, `data/customer_records.json`) were never committed there and are not here.
