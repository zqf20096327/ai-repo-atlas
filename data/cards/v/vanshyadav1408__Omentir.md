# vanshyadav1408/Omentir

⭐ 64 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/vanshyadav1408/Omentir) · [官网](https://omentir.com) · 个人维护

**自托管 LinkedIn 销售触达工作区：找线索、写话术、跑营销活动**

开源的 LinkedIn 触达与自动化工具，定位为 HeyReach 与 Gojiberry 的替代品：发现合格 LinkedIn 线索、生成上下文化触达文案、按人类节奏运行营销活动并处理回复。通过 MCP 端点与 REST API 供 Claude、ChatGPT、Grok、Cursor 等 AI 应用接入。云托管与自托管共用同一代码库，RUN_LOCALLY=TRUE 关闭托管专属功能。自托管需外部服务：Firebase/Firestore、Gemini 或 Vertex AI、Typesafe API、生产环境下的住宅代理，非离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 MCP 端点与 Agent REST API，供外部 AI 应用调用工具
- 云托管与自托管共用同一代码库，RUN_LOCALLY=TRUE 切换模式
- 自带 LinkedIn 客户端，不再依赖 Unipile 等第三方 API 服务商
- 内置访问控制：密码登录、暴力破解限速、来源校验、安全 Cookie

## 适用场景

- 自托管管理 LinkedIn 线索挖掘与触达营销活动
- 从 Claude/ChatGPT/Cursor 等 AI 应用控制销售工作区
- 运行 Steal Customers 类竞品客户挖掘 agent

## 场景标签

`AI 写作` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Omentir is an open-source alternative to LinkedIn outreach and automation tools like HeyReach and Gojiberry.
> L7: It's an AI sales workspace for finding qualified LinkedIn prospects, drafting contextual outreach, running human-pac
> L9: Use the managed product at omentir.com, or self-host the same application code with your own Firebase, Gemini, and T

## 星数曲线

```mermaid
xychart-beta
    title "vanshyadav1408/Omentir 星数(近 9 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-22", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-16"]
    y-axis "stars" 53 --> 65
    line [54, 55, 56, 59, 61, 62, 64, 63, 64]
```

2026-11-17 54 → 2026-12-16 64（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d5e82b89ed43` · [字段定义](../../DATASET.md)*
