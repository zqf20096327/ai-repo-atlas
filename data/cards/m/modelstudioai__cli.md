# modelstudioai/cli

⭐ 389 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/modelstudioai/cli) · [官网](https://bailian.console.aliyun.com/cli) · 组织维护 · 中文 README

**阿里云百炼官方 CLI：把模型能力封装为 Agent 可调用工具**

阿里云 Model Studio（DashScope/百炼）平台的官方命令行工具，以 Node.js/TypeScript 实现。每条命令均可作为结构化工具调用供 AI Agent 框架使用，并支持将 MCP 服务器注册到 Codex、Claude Code、Cursor、Qwen Code 等客户端。功能覆盖文本/图像/视频/语音生成、embedding 与 rerank、知识库检索、应用编排、训练微调与部署、批量推理、用量与计费查询等。部分功能（应用编排、MCP 注册、训练部署等）仅面向中国站账号。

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

- 每条命令均可作为结构化工具调用供 Agent 框架使用
- 原生 MCP 注册到 Codex、Claude Code、Cursor、Qwen Code 等客户端
- 覆盖生成、embedding/rerank、知识库、训练部署、批量推理、计费查询
- 支持 SFT/DPO/CPT 微调与专用模型端点部署

## 适用场景

- 让 AI Agent 通过 CLI 调用百炼平台的模型与工作流能力
- 从命令行管理百炼知识库、数据集与模型评估流程
- 查询模型用量、计费明细与免费额度
- 微调模型并部署为专用端点

## 场景标签

`图像生成` `视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L3: **The official command-line interface for Aliyun Model Studio (DashScope) AI Platform**
> L16: _Built for AI Agents. Every command works as a structured tool call._
> L25: - **Native MCP setup** — Register Bailian MCP servers in Codex, Claude Code, Cursor, Qoder, Qoder Work, QwenWork (千

## 星数曲线

```mermaid
xychart-beta
    title "modelstudioai/cli 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18"]
    y-axis "stars" 370 --> 390
    line [372, 371, 372, 373, 374, 375, 376, 378, 379, 380, 383, 385, 387, 389]
```

2026-11-19 372 → 2026-12-18 389（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `619cd90571dd` · [字段定义](../../DATASET.md)*
