# pulla-ai/pulla

⭐ 8 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/pulla-ai/pulla) · [官网](https://pulla-ai.github.io/) · 组织维护 · 中文 README

**企业自托管 AI 工单系统：以文件交付与人工确认约束 agent 执行**

Pulla 是自托管的 pull 式 AI 工单平台：工单只声明业务意图、必须留下的真实文件交付物、需人工确认的外部写操作边界，其余步骤由操作者与 agent 自由探索执行。每步归档带 SHA-256 摘要的原始文件，外部系统写入前渲染 Before→After 提案并由人批准，超时未知结果进入只读对账。内置 MCP Server，可接入 Cursor/Claude Code 等外部 agent；提供单行安装脚本与 Docker（含 PostgreSQL 16、沙箱容器）部署。许可证为 Source-Available，限制多租户商业托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工单仅声明意图、文件交付物与人工确认三类边界
- 每步归档真实文件（SHA-256 摘要）与修订历史
- 外部写入前人工确认 + 幂等键与只读对账机制
- 内置 MCP Server，支持 Cursor/Claude Code/Codex/Antigravity 接入

## 适用场景

- 财务月结、采购付款等多步骤流程的 AI 执行与归档
- ERP/CRM/飞书等外部系统写入前需要人工审批的场景
- 团队自托管部署并按部门隔离工单与档案

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: *Self-hosted, source-available pull-based AI work orders — real file deliverables, sealed enterprise connectors, hum
> L122: Don't force engineers or analysts to abandon the tools they already love. Pulla ships a built-in **MCP Server + MC

## 星数曲线

```mermaid
xychart-beta
    title "pulla-ai/pulla 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-18", "2026-12-19", "2026-12-31"]
    y-axis "stars" 2 --> 9
    line [3, 5, 8, 8]
```

2026-12-10 3 → 2026-12-31 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `b13924c9d862` · [字段定义](../../DATASET.md)*
