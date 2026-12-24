# WecoAI/weco-cli

⭐ 132 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/WecoAI/weco-cli) · [官网](https://weco.ai) · 组织维护

**用 LLM 树搜索自动迭代优化代码的 CLI，按评估指标改进**

weco 是一个 CLI 工具，以 LLM 引导的树搜索迭代修改用户代码：自动应用改动、运行用户的评估脚本、解析指标并据此提出下一步改进。适用对象包括做 agent harness 工程、提示词工程、ML 模型调优、CUDA/Triton GPU kernel 加速的开发者。提供 skills 安装到 Claude Code/Cursor/Codex/OpenClaw，`weco observe` 可追踪外部优化实验，dashboard 提供树可视化。使用需登录并消耗 credits（BYOK 支持），暂不支持代码中的反引号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 引导树搜索，按用户指定指标自动迭代修改代码
- skills 可安装到 Claude Code/Cursor/Codex/OpenClaw，用自然语言驱动
- weco observe 追踪外部 LLM agent/脚本优化实验，输出 JSON 供程序化访问
- 支持 CUDA/Triton kernel、提示词、训练管线等多类优化目标

## 适用场景

- 迭代改进 LLM agent 的提示词与脚手架以提升准确率
- 优化 CUDA/Triton kernel 的延迟与吞吐
- 调优 ML 训练管线的验证指标
- 在自有优化循环中记录并追踪实验到 dashboard

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L15: Weco systematically optimizes your code, guided directly by your evaluation metrics.
> L28: The `weco` CLI leverages a tree search approach guided by LLMs to iteratively explore and refine your code. It auto
> L19: - **Agent & Harness Engineering**: Improve the harness around your LLM agents, from prompts and tools to agentic sc

## 星数曲线

```mermaid
xychart-beta
    title "WecoAI/weco-cli 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-07", "2026-12-12", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 124 --> 133
    line [125, 126, 127, 128, 129, 130, 131, 132, 132]
```

2026-11-25 125 → 2026-12-24 132（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8688b89299cb` · [字段定义](../../DATASET.md)*
