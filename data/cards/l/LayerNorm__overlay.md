# LayerNorm/overlay

⭐ 202 · TypeScript · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/LayerNorm/overlay) · [官网](https://overlay.works/) · 组织维护

**人机协作工作区：与 AI agent 共享上下文并委派任务**

开源 Web 工作区，供人与 AI agent 在同一上下文中协作：保存记忆与文件、按项目组织对话，通过 Chat 与 Work 两种模式将研究或执行类任务委派给 agent，并审查其产出。基于 Next.js 15 与 Convex 构建，通过统一网关接入模型 provider，支持浏览器自动化、定时自动化、MCP 服务器与 Composio 的 100+ 外部应用集成；需 Node.js 22+、Convex、WorkOS 与 Stripe 凭据自托管，AGPL-3.0 许可并另售商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Chat 与 Work 双模式：对话与 agent 工具执行同线程
- 持久记忆与知识库语义检索
- 定时自动化与 AI 控制的浏览器会话、云端机器
- Composio 集成 Gmail、Notion、GitHub 等 100+ 应用

## 适用场景

- 把重复性研究或执行任务委派给 agent 并审查结果
- 将对话、笔记、文件按项目集中管理
- 定时运行代表自己执行的 AI 工作流
- 通过一个工作区使用部署中启用的多个模型 provider

## 场景标签

`浏览器自动化` `工作流自动化` `知识库管理` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: Overlay is an open-source workspace where humans and AI agents share context and get work done together. Keep knowle
> L11: Most AI products stop at a single answer. Overlay is built around the next step: a person and one or more agents wo
> L43: 2. **Chat or Work** — Use Chat for conversation and synthesis; use Work when an agent needs to use tools, browse, o

## 星数曲线

```mermaid
xychart-beta
    title "LayerNorm/overlay 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-04"]
    y-axis "stars" 200 --> 203
    line [201, 202, 202]
```

2026-11-28 201 → 2026-12-04 202（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5b43bf9b6ec2` · [字段定义](../../DATASET.md)*
