# ellivien/ellivien-memfrags

⭐ 21 · JavaScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/ellivien/ellivien-memfrags) · 个人维护

**为 AI 陪伴门户提供触发式记忆片段组件**

作为 Ellivien 陪伴门户的可实时编辑记忆组件：检查最新一条用户消息，按整词触发匹配选出所有者撰写的记忆片段，在服务端模型边界插入一个紧凑上下文块，而非发送整个私人记忆库。复用门户已有的 Cloudflare Worker、KV 命名空间与自定义认证，不新增后端。匹配核心无运行时依赖、支持 Node 18+，并提供面向非技术用户的编码 AI 协助安装路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整词触发匹配仅针对最新用户消息，服务端注入上下文块
- 复用门户现有 Cloudflare Worker 与 KV，不新增 Worker 或存储凭据
- 门户内实时编辑记忆片段（搜索/分类/别名），普通修改无需重新部署
- 匹配核心零运行时依赖，附 OpenAI 兼容与 Anthropic 上下文放置示例

## 适用场景

- 给现有 Ellivien 陪伴门户添加长期记忆片段
- 让编码 AI 代为完成仓库的接入安装
- 在服务端按触发条件选择性注入私人记忆，控制上下文体积

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: It examines the newest user message, selects only matching owner-written
> L23: MemFrags reuses the portal's existing Cloudflare Worker, KV namespace, sync
> L78: The package also includes OpenAI-compatible and Anthropic context-placement

## 星数曲线

```mermaid
xychart-beta
    title "ellivien/ellivien-memfrags 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2 --> 22
    line [3, 18, 19, 20, 21, 21]
```

2026-11-30 3 → 2026-12-23 21（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `6216b261449e` · [字段定义](../../DATASET.md)*
