# AGENTS.md

RewardBox 通过 `toolbox/` 中的 `rewardbox` 包，用同一套接口在机器人视频上运行奖励模型和进度估计模型。这是本仓库的主要部分。`benchmark/` 是配套目录，包含 RRM-Bench-1K 的评估器及其读取的清单和标签。先读本文件，再读所改部分的手册。

## 目录

| 路径 | 内容 | 手册 |
|---|---|---|
| `toolbox/` | `rewardbox` Python 包：14 种方法的适配器、命令行、指标、基准运行器、测试和文档 | [`toolbox/AGENTS.md`](toolbox/AGENTS.md) |
| `benchmark/` | 配套内容：RRM-Bench-1K 评估器，以及供参考的清单和任务状态标签 | [`benchmark/AGENTS.md`](benchmark/AGENTS.md) |
| `README.md` | 面向读者的项目概述 | |

## 读哪一份手册

| 用户要做的事 | 阅读 |
|---|---|
| 给视频打分、比较模型、运行数据集、计算指标 | `toolbox/AGENTS.md` 的方法 1–5 |
| 在 RRM-Bench-1K 上评估模型 | 先读 `benchmark/AGENTS.md`，再读 `toolbox/AGENTS.md` 的方法 6 |
| 评估通用视觉语言模型（GPT、Claude、Gemini、本地服务）或 Jev | `toolbox/docs/guides/general_vlm_and_jev.md` |
| 安装模型环境、服务或源码检出 | `toolbox/docs/installation.md` |
| 添加模型 | `toolbox/AGENTS.md` 的方法 7，以及 `toolbox/docs/adding_a_model.md` |
| 修复或修改这个包 | `toolbox/AGENTS.md` 的方法 8–9 |

## 安装

```bash
cd toolbox
pip install -e .          # Python >= 3.10；仅核心依赖，不需要 GPU，也不需要 torch
rewardbox list            # 或：python -m rewardbox.cli list
```

`toolbox/AGENTS.md` 中的命令以 `toolbox/` 为工作目录；`benchmark/AGENTS.md` 中的命令以 `benchmark/` 为工作目录。

## 不在本仓库中的内容

- **基准视频**（`benchmark/episodes/**/videos/*.mp4`，约 3.9 GB）：位于 Hugging Face 数据集 Ethanliang99/RRM-Bench-1K。在仓库根目录执行 `huggingface-cli download Ethanliang99/RRM-Bench-1K --repo-type dataset --include "episodes/*" --local-dir benchmark` 下载。标签、清单和帧映射已在本仓库中，因此评估器及其测试可以在没有视频时运行；用模型运行该基准则需要这些视频。
- **上游源码检出**：由 `rewardbox fetch-upstream` 按固定提交下载到 `toolbox/reward_model_code/`。
- **模型权重、虚拟环境和结果**：在本地下载或生成。

## 所有位置都适用的规则

1. 只能通过 `rewardbox.create_reward(name, **opts)` 创建模型；不要手工重建模型的提示词、预处理或解码过程。
2. 报告原始输出时，同时给出单位、确切的配置名称和采样方式。
3. API 密钥只从环境变量读取；不要把密钥写入选项、文件、日志或提交。
4. 不要修改 `benchmark/inputs/`、`benchmark/episodes/` 或上游源码检出。
5. 加载模型前先检查 `nvidia-smi`；不要停止不是自己启动的进程。
6. 本手册使用中文；仓库中的其他文件使用英文。
7. 完成修改前，在 `toolbox/` 中运行 `pytest -m "not gpu and not calibration"` 和 `python scripts/gen_model_docs.py --check`；修改了评估器后，运行 `python benchmark/tools/test_evaluate.py`。
8. 只有在改动的行为已确认有效后才发布，步骤见[发布改动](#发布改动)。

## 发布改动

把已确认的工作推送到所有者的仓库。`origin` 是 `https://github.com/tanhao-call/Robot_reward_box.git`，账号为 `tanhao-call`，通过 `gh` 凭据助手使用 HTTPS。`upstream` 是 `https://github.com/showlab/RewardBox.git`；可以从它获取更新，但不要向它推送。

2026-12-09，`git push origin main` 使用 `github.com` 的默认地址完成，没有固定 IP。GitHub 的地址会在不同尝试之间变化，因此不要固定 IP。当前克隆在连接 10 秒内没有建立时放弃（`http.connectTimeout=10`），并在传输停滞 20 秒时放弃（`http.lowSpeedLimit=1`、`http.lowSpeedTime=20`）。推送因其中任一原因停止时，重新运行 `git push`。这些限制缺失时，用 `git config http.connectTimeout 10`、`git config http.lowSpeedLimit 1` 和 `git config http.lowSpeedTime 20` 恢复。Git 要求凭据时，运行 `gh auth login --hostname github.com --web`，然后运行 `gh auth setup-git`。

代码修改后，只有在改动的行为已确认有效时才暂存、提交并推送。确认标准是规则 7 的检查通过，或覆盖该改动的更具体检查通过。失败或尚未验证的改动保持未提交。只提交属于该已确认改动的文件，然后运行 `git push`。不要提交 API 密钥或其他凭据。

当前环境没有 Git 的 `user.name` 和 `user.email`，并且不得把这两项写入 Git 配置。每次提交时通过环境变量传入：`GIT_AUTHOR_NAME` 和 `GIT_COMMITTER_NAME` 为 `hao tan`；`GIT_AUTHOR_EMAIL` 和 `GIT_COMMITTER_EMAIL` 为 `76555039+tanhao-call@users.noreply.github.com`。
