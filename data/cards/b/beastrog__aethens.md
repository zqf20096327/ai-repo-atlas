# beastrog/aethens

⭐ 8 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/beastrog/aethens) · [官网](https://beastrog.github.io/aethens/) · 个人维护

**审计 AI 评测中验证器的 CLI 与 GitHub Action，找出缺陷测试**

Python CLI 与 GitHub Action，在 Docker 沙箱中运行 RL 环境和代码基准的验证器（verifier），检测接受错误解、拒绝正确解、结果不稳定、可被 reward hacking 绕过等七类缺陷（C001–C007），每条发现附带证据与一行复现命令。检查项发布可复现的 precision/recall：自建 34 任务基准上 precision/recall 均为 1.0，另有 164 个 HumanEval 任务的外部基准。首个版本 0.1.0，仅支持 Python 任务，任务代码无网络访问、无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 七类检查覆盖 gold sanity、flakiness、测试顺序、过度指定、reward hacking 探针
- 每条发现附带证据与一行复现命令
- 自建基准与外部基准（HumanEval+ 为外部 oracle）发布可复现精度数字
- 以 GitHub Action（Marketplace v0.1.0）与 CLI 两种方式提供

## 适用场景

- 在用一组编码任务做训练或评测前，先审计其验证器是否可靠
- 排查 RL 环境中可被策略绕过的测试
- 检测基准任务在不同运行/顺序下结果不一致的 flaky 问题

## 场景标签

`模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L12: An open-source Python CLI and GitHub Action that audits the verifiers of RL environments and code-task benchmarks b
> L18: Status: first release (`0.1.0`), Python tasks only. Licence: Apache-2.0. No LLMs, no network access for task code, 
> L84: The CLI loads a task, runs its verifier inside a locked-down Docker container, and writes a report. It does not dec

## 星数曲线

```mermaid
xychart-beta
    title "beastrog/aethens 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-26", "2026-12-27"]
    y-axis "stars" 4 --> 9
    line [5, 6, 7, 8, 8]
```

2026-11-29 5 → 2026-12-27 8（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `1421f49a0905` · [字段定义](../../DATASET.md)*
