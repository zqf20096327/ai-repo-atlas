# Axia-Growth/OperationKit

⭐ 127 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/Axia-Growth/OperationKit) · [官网](https://operationkit.com) · 组织维护

**面向 AI 实施顾问的自托管企业 AI 基础设施**

为 AI 实施顾问提供的开箱即用基础设施：在客户自有服务器上按客户逐一安装，提供文档知识库（Excel/CSV/PDF/Word 转为可问答的关联笔记并引用来源）、看板式 AI 工作卡（每张卡在独立沙箱中运行编码 agent 并由独立 AI 审查者复核）、可选 bot 对话、MCP 连接（Claude/ChatGPT/Grok/Cursor 等应用以受限 key 接入同一知识库与看板）、agent 模板与多工作区隔离。每客户使用其自有 Claude 订阅或 API key，数据不落厂商系统，README 明确声明无 SOC 2 认证、无内置双因素与 SSO（Cloudflare Access 除外）。Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 知识库支持多格式导入，答案逐条引用来源，夜间清理标记矛盾与过期事实
- 看板式 AI 工作卡：沙箱运行编码 agent，独立 AI 审查者复核后人工签收
- MCP 接入：Claude/ChatGPT/Grok/Cursor 等应用以命名受限 key 共用知识库、agent 与看板
- 每客户独立安装与自有 AI 账户，无共享云、无集中多客户数据库

## 适用场景

- 为每个客户在其服务器上快速部署私有 AI 工作台
- 把超过几分钟的业务任务做成看板卡片交由 AI worker 执行并复核
- 让团队已有的 Claude/ChatGPT 应用接入公司知识库与 agent
- 在一套安装内为多个团队/业务单元隔离工作区与知识库

## 场景标签

`Agent 框架` `模型网关` `知识库管理` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L9: app with a knowledge base of their own documents, AI workers that run jobs as cards on a board, an
> L36: |**Connect any AI app (MCP)**|Claude, ChatGPT, Grok, Codex, Cursor and other MCP apps connect with a named, limited

## 星数曲线

```mermaid
xychart-beta
    title "Axia-Growth/OperationKit 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 33 --> 135
    line [41, 57, 69, 71, 78, 82, 87, 98, 100, 104, 107, 109, 115, 120, 125, 127]
```

2026-11-18 41 → 2026-12-05 127（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `cb6034cb0522` · [字段定义](../../DATASET.md)*
