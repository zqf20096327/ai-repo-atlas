# WecoAI/weco-cli

⭐ 132 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/WecoAI/weco-cli) · [官网](https://weco.ai) · 组织维护

**开发者的命令行自动研究工具：按评估指标迭代优化代码**

以 CLI 形式提供的代码优化工具：用户指定源文件、评估命令、目标指标与优化方向，工具用 LLM 引导的树搜索迭代修改代码、运行评估、解析结果并继续改进。应用覆盖 Agent harness、提示词工程、ML 训练管线调优与 GPU kernel 加速。提供 run/observe/resume/credits 等子命令，支持多文件优化、中途修改指令、review 模式人工审批节点，输出全部为 JSON 便于程序化访问；可通过 skill 安装到 Claude Code/Cursor 等编码助手。使用需登录 Weco 账号，有 credit 余额与充值机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 引导树搜索迭代优化代码，以用户评估指标为反馈
- weco observe 跟踪外部自建优化循环，带树可视化和代码 diff
- 以 skill 形式集成到 Claude Code、Cursor、Codex、OpenClaw
- run 子命令输出 JSON，面向程序化/AI agent 调用设计

## 适用场景

- 优化 LLM agent 的提示词与 harness 结构以提升准确率
- 加速 CUDA/Triton GPU kernel 等有可测目标的代码
- 调整 ML 训练管线的特征与架构以最大化验证指标
- 把自己写的优化循环接入 Weco dashboard 做实验跟踪

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L15: Weco systematically optimizes your code, guided directly by your evaluation metrics.
> L28: The `weco` CLI leverages a tree search approach guided by LLMs to iteratively explore and refine your code. It auto
> L148: |`-M, --model`|Model identifier for the LLM to use (e.g., `gpt-5.2`, `claude-opus-4-5`, `gemini-3.1-pro-preview`).

## 星数曲线

```mermaid
xychart-beta
    title "WecoAI/weco-cli 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-30", "2026-12-07", "2026-12-12", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 124 --> 133
    line [125, 126, 127, 128, 129, 130, 131, 132]
```

2026-11-24 125 → 2026-12-23 132（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `33517badf61f` · [字段定义](../../DATASET.md)*
