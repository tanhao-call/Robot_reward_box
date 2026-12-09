# AGENTS.md

RewardBox runs robot reward and progress-estimation models on robot videos
through one interface, the `rewardbox` package in `toolbox/`. That is the main
part of this repository. `benchmark/` is a companion directory: the evaluator of
RRM-Bench-1K with the manifests and labels it reads. Read this file first, then
the manual of the part you work in.

## Layout

| path | what | manual |
|---|---|---|
| `toolbox/` | the `rewardbox` Python package: adapters for 14 methods, CLI, metrics, benchmark runner, tests, docs | [`toolbox/AGENTS.md`](toolbox/AGENTS.md) |
| `benchmark/` | companion: the RRM-Bench-1K evaluator, with manifests and task-state labels for reference | [`benchmark/AGENTS.md`](benchmark/AGENTS.md) |
| `README.md` | project overview for people | |

## Which manual

| the user wants to | read |
|---|---|
| score a video, compare models, run a dataset, compute metrics | `toolbox/AGENTS.md`, recipes 1-5 |
| evaluate a model on RRM-Bench-1K | `benchmark/AGENTS.md`, then `toolbox/AGENTS.md` recipe 6 |
| evaluate a general VLM (GPT, Claude, Gemini, a local server) or Jev | `toolbox/docs/guides/general_vlm_and_jev.md` |
| install a model's environment, server or source checkout | `toolbox/docs/installation.md` |
| add a model | `toolbox/AGENTS.md` recipe 7, `toolbox/docs/adding_a_model.md` |
| fix or change the package | `toolbox/AGENTS.md` recipes 8-9 |

## Setup

```bash
cd toolbox
pip install -e .          # Python >= 3.10; core only, no GPU and no torch
rewardbox list            # or: python -m rewardbox.cli list
```

Commands in `toolbox/AGENTS.md` assume the working directory `toolbox/`; commands
in `benchmark/AGENTS.md` assume `benchmark/`.

## Not in this repository

- **Benchmark videos** (`benchmark/episodes/**/videos/*.mp4`, about 3.9 GB): they are in the Hugging Face dataset Ethanliang99/RRM-Bench-1K; from the repository root, download them with `huggingface-cli download Ethanliang99/RRM-Bench-1K --repo-type dataset --include "episodes/*" --local-dir benchmark`. Labels, manifests and frame maps are here, so the
  evaluator and its tests run without the videos; running a model on the
  benchmark does not.
- **Upstream source checkouts**: fetched at pinned commits by
  `rewardbox fetch-upstream` into `toolbox/reward_model_code/`.
- **Model weights, virtual environments, results**: downloaded or created locally.

## Rules that hold everywhere

1. Create models only through `rewardbox.create_reward(name, **opts)`; never rebuild
   a model's prompt, preprocessing or decoding by hand.
2. Report raw outputs with their unit and the exact configuration name and sampling.
3. API keys come from environment variables only; never put one in an option, a
   file, a log or a commit.
4. Do not edit `benchmark/inputs/`, `benchmark/episodes/` or an upstream checkout.
5. Check `nvidia-smi` before loading a model; never stop a process you did not start.
6. Files are written in English.
7. Before finishing a change: `cd toolbox && pytest -m "not gpu and not calibration"`
   and `python scripts/gen_model_docs.py --check`; after touching the evaluator,
   `python benchmark/tools/test_evaluate.py`.
8. Publish a change only after its behavior is confirmed, following
   [Publishing changes](#publishing-changes).

## Publishing changes

Push confirmed work to the owner's repository. `origin` is
`https://github.com/tanhao-call/Robot_reward_box.git`, authenticated as
`tanhao-call` over HTTPS through the `gh` credential helper. `upstream` is
`https://github.com/showlab/RewardBox.git`; fetch updates from it, and do not
push to it.

On 2026-12-09, `git push origin main` completed with the default `github.com`
address and no pinned IP. GitHub's address changes between attempts, so do not
pin it. This clone gives up on a connection that does not start within 10
seconds (`http.connectTimeout=10`) and on a transfer that stalls for 20 seconds
(`http.lowSpeedLimit=1`, `http.lowSpeedTime=20`). When a push stops for either
reason, run `git push` again. Restore those limits with
`git config http.connectTimeout 10`, `git config http.lowSpeedLimit 1`, and
`git config http.lowSpeedTime 20` when they are missing. If Git asks for
credentials, run
`gh auth login --hostname github.com --web` and then `gh auth setup-git`.

After a code change, stage, commit, and push it only when the changed behavior
has been confirmed: the checks in rule 7 pass, or the narrower check that
covers that change. Leave a failing or unverified change uncommitted. Commit
only the files that belong to the confirmed change, then run `git push`.
Never commit an API key or any other credential.

This environment has no Git `user.name` or `user.email`, and those settings must
not be written into Git config. Pass them for the one commit:
`GIT_AUTHOR_NAME` and `GIT_COMMITTER_NAME` are `hao tan`; `GIT_AUTHOR_EMAIL` and
`GIT_COMMITTER_EMAIL` are `76555039+tanhao-call@users.noreply.github.com`.
