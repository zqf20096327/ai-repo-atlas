# illuin-tech/daedalus

⭐ 14 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/illuin-tech/daedalus) · [官网](https://illuin-tech.github.io/daedalus/) · 组织维护

**为 LLM Agent 自动构建可复用记忆的论文配套代码库**

DAEDALUS 是一篇关于 Agent 记忆的论文的代码、数据与博客配套仓库：不依赖训练任务与 oracle 验证器，通过 explorer 自生成任务、solver 反复尝试，从失败中提炼启发式规则形成可复用记忆；在 AppWorld、τ²-bench、AutomationBench 上复现论文全部表格与图，产物（任务、启发式库、轨迹）发布在 Hugging Face 数据集，附带运行浏览器展示分数、成本与逐回合轨迹。以 uv + Python 3.12 安装，基准以 git 子模块固定到论文所用 commit；模型经 litellm 调用，需 OpenAI/OpenRouter API key，运行涉及付费调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无训练任务、无 oracle 验证器的 Agent 记忆自举方法
- 在 AppWorld/τ²-bench/AutomationBench 上复现论文全部表格与图
- 论文产物发布于 Hugging Face 数据集（illuin/daedalus-traces）
- 运行浏览器展示分数、pass^k、成本与逐回合轨迹

## 适用场景

- 为进入新环境的 LLM Agent 构建可复用记忆
- 复现论文实验结果并核查各表格对应产物
- 运行基线方法（ExpeL、ERL、ReasoningBank 等）做对比

## 场景标签

`Agent 记忆` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L17: - **DAEDALUS** builds them a reusable memory with *no training tasks and no oracle verifier*: an explorer invents t
> L27: ## Installation
> L130: |`daedalus/core/`|config, LLM client, memory, retrieval, generation pipeline, evaluation, cost ledger, prompts|`pr

## 星数曲线

```mermaid
xychart-beta
    title "illuin-tech/daedalus 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-04 13 → 2027-01-02 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `bab961be2010` · [字段定义](../../DATASET.md)*
