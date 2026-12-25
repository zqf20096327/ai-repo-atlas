# ellivien/ellivien-memfrags

⭐ 21 · JavaScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/ellivien/ellivien-memfrags) · 个人维护

**AI 伴侣门户的触发式记忆片段管理组件**

作为 Ellivien 伴侣门户的记忆组件运行：检查最新一条用户消息，按全词触发匹配挑选主人编写的记忆片段，在服务端模型边界注入一段紧凑上下文，而非随每条消息发送全部私有记忆库。复用门户已有的 Cloudflare Worker、KV 命名空间与自定义认证，不新增后端；门户内提供在线编辑器（搜索/分类/别名/增删改），普通变更可即时保存无需重新部署。面向非技术用户提供了交给编码 AI 安装的文档路径。Apache 2.0 许可，版本 0.2.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 触发式记忆片段注入：仅对最新用户消息做全词匹配，服务端注入单个上下文块
- 复用门户现有 Cloudflare Worker、KV 与认证，不新增 Worker/数据库/凭据
- 门户内在线记忆编辑器，普通变更即时保存无需重新部署
- 匹配核心零运行时依赖，支持 Node 18+；含 OpenAI-compatible 与 Anthropic 上下文放置示例

## 适用场景

- 为已有的 Ellivien 伴侣门户添加长期记忆片段功能
- 非技术用户通过编码 AI 按文档把记忆组件接入自己的门户
- 其他门户参照 FULL-SYSTEM-INSTALL.md 自行适配到自己的私有存储

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L4: live-editable, trigger-based memory component used with Ellivien companion
> L7: It examines the newest user message, selects only matching owner-written
> L8: memory fragments and inserts one compact context block at the server-side model
> L93: Version 0.2.1 packages the current Ellivien live-modal architecture while

## 星数曲线

```mermaid
xychart-beta
    title "ellivien/ellivien-memfrags 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-22", "2026-12-25"]
    y-axis "stars" 2 --> 22
    line [3, 18, 19, 20, 21, 21]
```

2026-11-30 3 → 2026-12-25 21（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `ce242acb79ab` · [字段定义](../../DATASET.md)*
