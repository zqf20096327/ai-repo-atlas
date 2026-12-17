# oc8-ai/oc8

⭐ 107 · Python · LGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/oc8-ai/oc8) · [官网](https://oc8.ai/) · 组织维护

**企业自托管 AI agent 编排平台：跨 ERP/CRM 受治理地执行业务任务**

面向企业的开源自托管 AI agent 编排平台：agent 通过 MCP 网关安全操作 ERP、CRM、Microsoft 365、Odoo、Slack 等业务系统，每个 agent 运行在独立容器中，权限最小化。关键机制包括人工审批阈值、审计追踪、租户级行级安全隔离（Postgres RLS）、信封加密密钥库，以及按文件夹安装的 capa 扩展系统（连接器/技能/工具包/部门模板）。支持任意 OpenAI 兼容端点。参考部署为单机 docker compose，无需 Kubernetes。项目仍在活跃开发中，生产部署前需阅读范围与限制文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 独立容器隔离运行，仅获得显式授予的知识与工具
- 统一 MCP 网关治理所有工具调用，审批阈值可强制执行
- Postgres RLS 租户隔离与 AES-256-GCM 信封加密密钥库
- capa 系统以文件夹形式扩展连接器、技能与工具包

## 适用场景

- 让 agent 自动分类工单、起草回复并升级计费相关请求
- 在自有基础设施上运行 AI agent 而不外泄业务数据
- 为删除等高风险操作配置强制人工审批与审计追踪

## 场景标签

`多智能体` `工作流自动化` `RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9:  oc8 is an open-source, self-hosted AI agent orchestration platform for businesses.
> L10:  It lets AI agents securely work across ERP, CRM, Microsoft 365, Odoo, Slack and other business systems through MCP
> L40:  governed MCP gateway, compatible with standard agent tooling.

## 星数曲线

```mermaid
xychart-beta
    title "oc8-ai/oc8 星数(近 15 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 104 --> 142
    line [132, 133, 134, 135, 132, 133, 134, 135, 136, 137, 138, 139, 109, 108, 107]
```

2026-11-18 132 → 2026-12-17 107（-25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `26c306bc2e36` · [字段定义](../../DATASET.md)*
