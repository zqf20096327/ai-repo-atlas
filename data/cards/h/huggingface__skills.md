# huggingface/skills

⭐ 11,479 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/huggingface/skills) · [官网](https://huggingface.co) · 组织维护

**让 coding agent 使用 Hugging Face 生态的技能定义库**

面向 Claude Code、Codex、Gemini CLI、Cursor 等 coding agent 的技能（Skill）仓库：每个技能是含 SKILL.md 的自包含文件夹，打包指令、脚本与资源，遵循标准化 Agent Skills 格式。入口技能 `hf-cli` 教会 agent 执行全部 `hf` 命令（搜索模型、管理数据集、启动 Spaces、运行 Jobs），由本地安装的 CLI 生成以保持同步；另提供 SageMaker 部署、GPU 内存估算、LoRA Demo 构建、训练微调等约 20 个工作流技能，可通过 `hf skills add` 按需安装。市场清单刻意只暴露 `hf-cli`，其余技能经 CLI 获取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hf-cli 技能从本地 CLI 生成，覆盖全部 Hub 操作命令
- 遵循标准化 Agent Skills 格式，兼容 Claude Code/Codex/Gemini CLI/Cursor
- 提供约 20 个工作流技能：SageMaker 部署、GPU 内存估算、LoRA Demo、TRL 训练等
- 支持经 MCP 发现与消费技能，并可为不支持 skills 的 agent 提供 AGENTS.md 回退

## 适用场景

- 让 coding agent 搜索和管理 Hugging Face Hub 上的模型与数据集
- 通过 agent 规划并部署模型到 Amazon SageMaker
- 估算 70B 模型运行所需 GPU 内存
- 用 agent 编写 SFT 训练脚本或构建 Gradio Demo

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Hugging Face Skills are definitions for AI/ML tasks like dataset creation, model training, and evaluation. The clien
> L23: Hugging Face skills are compatible with Claude Code, Codex, Gemini CLI, and Cursor.

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/skills 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 11181 --> 11506
    line [11208, 11300, 11327, 11336, 11340, 11342, 11348, 11353, 11356, 11360, 11363, 11364, 11366, 11376, 11383, 11390, 11400, 11408, 11414, 11417, 11422, 11437, 11457, 11469, 11471, 11475, 11479]
```

2026-11-07 11,208 → 2026-12-07 11,479（+271）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `7e3c4265b6af` · [字段定义](../../DATASET.md)*
