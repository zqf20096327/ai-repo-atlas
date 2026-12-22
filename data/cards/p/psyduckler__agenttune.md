# psyduckler/agenttune

⭐ 10 · MIT · 推送 2026-05-28 · [GitHub](https://github.com/psyduckler/agenttune) · [官网](https://agent-tune.com) · 个人维护

**AI agent 人格调校文件库：按心理类型粘贴系统提示**

一个由 Markdown 调校文件组成的库，覆盖 MBTI、九型人格、DISC、依恋类型、OCEAN 五维度及用户自撰 Soul 文件六类系统，可按约定顺序叠加写入任意接受 system 消息的 agent（Claude Code、ChatGPT、Codex、Cursor、Gemini 等）的系统提示位置。附带五个自包含的 Markdown 人格测试文件，由 agent 内联施测并按评分键映射到对应调校文件。MIT 许可，无安装流程，使用方式为复制粘贴文件内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六类可叠加的调校文件体系（MBTI/Enneagram/DISC/Attachment/OCEAN/Souls）
- 五个内联人格测试文件（OEJTS、ECR-R、IPIP-50 等），agent 可施测并自动映射文件
- 按 agent 给出系统提示粘贴位置对照表（CLAUDE.md、AGENTS.md、.cursor/rules 等）
- 冲突时的叠加优先级约定：souls > OCEAN > 分类型框架

## 适用场景

- 让编码 agent（如 Cursor、Claude Code）按我的性格类型调整回复方式
- 让 AI agent 给我做个测试并自动加载对应调校文件
- 撰写个人 Soul 文件贡献到库中供自己的 agent 使用

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: A library of tuning files that align your AI agent with how *you* think.
> L95: ## The library

## 星数曲线

```mermaid
xychart-beta
    title "psyduckler/agenttune 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-22"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-12 10 → 2026-12-22 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `5f8661238108` · [字段定义](../../DATASET.md)*
