# memengine/memory-api

⭐ 16 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/memengine/memory-api) · [官网](https://memoryo.dev/) · 个人维护

**面向 AI agent 的带来源追踪与更正历史的记忆 API**

MemoryOS 提供开源记忆 API：保存来自对话与服务的信息更新，检索时附带来源与历史记录；当存在待审核的更正时，应用可检测被暂扣的上下文并返回 fallback 再调用模型。官方文档的自托管配置为本地开发者 beta，需 Git、Docker Compose 与 OPENAI_API_KEY（用于抽取与嵌入，可能产生费用）；另提供无需 key 的本地模拟脚本。面向将 agent 连接到跨服务变化信息的开发者，提供 Python 与 TypeScript SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记录保存时追踪来源事件 ID，检索返回当前记录与历史
- 更正待审核时可检测 visibility 并返回应用侧 fallback
- 提供 Python 与 TypeScript SDK、LangGraph 示例与只读历史查看器
- 无需 key 的本地模拟脚本与 Docker beta 快速上手路径

## 适用场景

- 让支持/账户类工作流 agent 读取跨服务的最新账户信息
- CRM 等服务间更新不一致时管理更正与审核流程
- 自托管评估该记忆 API 对自有工作流的抽取质量

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: MemoryOS is an open-source memory API for saving information from conversations and services, then retrieving curren
> L63: The server-side handler demonstrates these checks and explains where to write service updates. The examples index i

## 星数曲线

```mermaid
xychart-beta
    title "memengine/memory-api 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 17
    line [13, 15, 16, 16]
```

2026-12-04 13 → 2027-01-02 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `353434afa157` · [字段定义](../../DATASET.md)*
