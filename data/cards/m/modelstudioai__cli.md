# modelstudioai/cli

⭐ 385 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/modelstudioai/cli) · [官网](https://bailian.console.aliyun.com/cli) · 组织维护 · 中文 README

**为 AI Agent 提供阿里云百炼模型/工作流调用的官方 CLI**

阿里云百炼（DashScope）官方命令行工具，将平台的模型生成、embedding/rerank、资产理解、应用编排、训练部署、批量推理、账号管理等能力封装为结构化命令，供 AI Agent 框架以工具调用方式使用。支持在 Codex、Claude Code、Cursor 等客户端中注册百炼 MCP 服务器；可通过自然语言让 Agent 组装并执行命令。部分功能（应用编排、MCP 注册、训练部署、账号与套餐管理）目前仅限中国站账号。提供 npm、macOS/Linux/Windows 安装脚本三种安装方式。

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

- 全模态生成：文本、图像、视频、语音的生成与编辑
- 原生 MCP 集成：一键在 Codex/Claude Code/Cursor 等注册百炼 MCP 服务器
- 覆盖 SFT/DPO/CPT 微调、强化学习沙箱、OPD 蒸馏与专属模型端点部署
- 批量推理、模型评测（bl eval）与知识库管理命令

## 适用场景

- 让编码 Agent 通过工具调用生成图像、视频或语音内容
- 从命令行管理百炼模型训练、评测与部署任务
- 为 RAG 场景初始化和管理云上知识库
- 查询模型用量、配额与调用监控并设置告警

## 场景标签

`图像生成` `视频生成` `微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **The official command-line interface for Aliyun Model Studio (DashScope) AI Platform**
> L16: _Built for AI Agents. Every command works as a structured tool call._
> L25: - **Native MCP setup** — Register Bailian MCP servers in Codex, Claude Code, Cursor, Qoder, Qoder Work, QwenWork (千

## 星数曲线

```mermaid
xychart-beta
    title "modelstudioai/cli 星数(近 14 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 370 --> 386
    line [371, 372, 371, 372, 373, 374, 375, 376, 378, 379, 380, 383, 385, 385]
```

2026-11-14 371 → 2026-12-13 385（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `f406ad74044b` · [字段定义](../../DATASET.md)*
