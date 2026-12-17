# modelstudioai/cli

⭐ 387 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/modelstudioai/cli) · [官网](https://bailian.console.aliyun.com/cli) · 组织维护 · 中文 README

**阿里云百炼官方 CLI：把模型与 AI 能力暴露为 Agent 工具调用**

阿里云百炼（DashScope）平台的官方命令行工具，以 `bl` 命令提供文本/图像/视频/语音的全模态生成、embedding 与 rerank、资产理解、调用平台上发布的 Agent/工作流、数据集与模型评测、知识库、训练微调（SFT/DPO/CPT）、批量推理及账号用量管理。设计上每个命令均可作为结构化工具调用，并支持在 Codex、Claude Code、Cursor、Gemini CLI 等 Agent 客户端中注册百炼 MCP 服务器。部分功能（应用编排、训练部署、账号操作等）目前仅限中国站账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全模态生成与编辑：文本、图像、视频、语音
- 每个命令输出结构化工具调用，面向 AI Agent 框架设计
- 原生 MCP 设置：在 Codex/Claude Code/Cursor/Gemini CLI 等注册百炼 MCP 服务器
- 覆盖训练微调（SFT/DPO/CPT）、批量推理、模型评测与知识库管理

## 适用场景

- 让我的 AI Agent 通过工具调用直接使用百炼的模型、搜索、多模态能力
- 命令行管理微调任务、数据集、评测与专用端点部署
- 用一句话让 Agent 编排生成视频短片等多步骤创作流程

## 场景标签

`图像生成` `视频生成` `微调` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **The official command-line interface for Aliyun Model Studio (DashScope) AI Platform**
> L16: _Built for AI Agents. Every command works as a structured tool call._
> L25: - **Native MCP setup** — Register Bailian MCP servers in Codex, Claude Code, Cursor, Qoder, Qoder Work, QwenWork (千

## 星数曲线

```mermaid
xychart-beta
    title "modelstudioai/cli 星数(近 14 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 370 --> 388
    line [372, 371, 372, 373, 374, 375, 376, 378, 379, 380, 383, 385, 387, 387]
```

2026-11-18 372 → 2026-12-17 387（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b540e7683841` · [字段定义](../../DATASET.md)*
