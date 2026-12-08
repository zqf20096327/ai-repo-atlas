# wb04307201/spring-ai-loom-agent

⭐ 312 · Java · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/wb04307201/spring-ai-loom-agent) · 个人维护 · 中文 README

**给 Spring Boot 应用加开箱即用 AI Agent 能力的 starter 库**

以 Maven starter 形式分发的 Spring Boot AI Agent 库：引入单一依赖即获得流式多轮对话、RAG 知识库（Tika 解析 + 内置 H2/JVector 向量存储）、MCP 工具集成、技能市场（DB 管理的提示词模板与审批流）、子任务与定时任务、RBAC 权限、管理控制台与画布白板等功能。所有组件经 @ConditionalOnMissingBean 注册，可替换默认实现；另有 5 个无 Spring 依赖的独立 MCP server 模块，可经 jbang 部署到 Claude Desktop、Cursor 等 MCP 兼容 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Maven 依赖集成 7 大功能：对话/知识/文件/MCP/技能/画板/RBAC
- 内置 H2 向量存储，可替换为任意 Spring AI 向量存储
- 5 个独立 MCP server 模块可部署到任意 MCP 兼容 agent
- 技能市场与知识市场带完整审批流与角色分发机制

## 适用场景

- 给现有 Spring Boot 应用快速加上 AI 对话与 RAG 知识库
- 在企业内部按角色控制 AI 可调用的工具与知识范围
- 把文件/Git/Maven 等能力以 MCP server 形式接入其他 agent

## 场景标签

`Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: > Spring Boot AI Agent — an out-of-the-box solution that makes your app **converse**, **remember**, **think**, and *
> L19: > **7 Pillars**: 💬 Chat · 📚 Knowledge · 📁 Files · 🔧 MCP · 🧠 Skill · 🎨 Canvas · 🛡 RBAC
> L35: - **⚙️ Batteries-included Engineering** — Spring Boot auto-config, every bean replaceable via `@ConditionalOnMissin

## 星数曲线

```mermaid
xychart-beta
    title "wb04307201/spring-ai-loom-agent 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-30", "2026-12-08"]
    y-axis "stars" 310 --> 314
    line [311, 312, 311, 313, 313]
```

2026-11-08 311 → 2026-12-08 313（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `05793422ef03` · [字段定义](../../DATASET.md)*
