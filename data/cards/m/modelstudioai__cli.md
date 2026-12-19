# modelstudioai/cli

⭐ 389 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/modelstudioai/cli) · [官网](https://bailian.console.aliyun.com/cli) · 组织维护 · 中文 README

**阿里云百炼官方 CLI：把模型与工作流暴露为 Agent 工具调用**

面向 AI Agent 框架的命令行工具，将文本/图像/视频/语音生成、embedding 与 rerank、知识库检索、联网搜索、托管 Agent 与工作流编排等能力封装为结构化命令。支持在 Codex、Claude Code、Cursor 等环境中注册百炼 MCP 服务器，提供 SFT/DPO/CPT 微调、批量推理、数据集与模型评测、用量计费查询等命令。部分功能（App 编排、训练部署、账号操作）目前仅限中国站账号使用。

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

- 全模态生成命令：文本、图像、视频、语音生成与编辑
- 原生 MCP 注册到 Codex/Claude Code/Cursor/Qwen Code 等 9 个客户端
- 训练与部署：数据集准备、SFT/DPO/CPT 微调、OPD 蒸馏、专属端点部署
- 批量推理、模型评测（含 LLM-judge 维度）与用量/计费查询

## 适用场景

- 让编码 Agent 通过工具调用生成图片、视频或转录语音
- 命令行创建并部署托管 Agent 与工作流
- 从 CLI 管理微调数据集、评测任务与部署实例
- 查询模型用量、免费额度与账单明细

## 场景标签

`模型评测` `图像生成` `视频生成` `微调` · 领域:评测与运维

## 证据(README 行号)

> L16: _Built for AI Agents. Every command works as a structured tool call._
> L25: - **Native MCP setup** — Register Bailian MCP servers in Codex, Claude Code, Cursor, Qoder, Qoder Work, QwenWork (千

## 星数曲线

```mermaid
xychart-beta
    title "modelstudioai/cli 星数(近 15 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 370 --> 390
    line [372, 371, 372, 373, 374, 375, 376, 378, 379, 380, 383, 385, 387, 389, 389]
```

2026-11-20 372 → 2026-12-19 389（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0f95bc19775e` · [字段定义](../../DATASET.md)*
