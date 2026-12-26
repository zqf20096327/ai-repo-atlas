# DDNdles/dsh-toolsearch

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/DDNdles/dsh-toolsearch) · 组织维护 · 中文 README

**DeepSeek Harness 的按需工具搜索插件，降低上下文 Token 占用**

面向 DeepSeek Harness (DSH) 的延迟工具加载插件：会话开始时不注入全部工具的 JSON Schema，仅以增量 `<system-reminder>` 通告延迟工具名，并提供 ToolSearch/LocalToolSearch 检索入口，模型按需搜索加载工具。支持三种延迟策略、auto 双模分流（Native/Local）、ZCode 检索文法（select 前缀、必含词、加权评分）与重启/压缩后的冷恢复。要求 DSH 0.3.x 与 Node.js ≥24，经 npm 或源码构建安装。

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

- 按需延迟加载 MCP 与扩展插件工具，提供 Token 节省估算
- 三种延迟策略：core-resident / defer-all / mcp-and-extensions
- Native/Local 双模自动分流，兼容 KV 缓存冻结
- 零新增会话事件类型，重启/压缩后无损恢复发现状态

## 适用场景

- 接入大量 MCP 服务器后压缩首轮上下文占用
- 在受限子智能体中按需暴露延迟工具且不越权
- 为无 toolUpdate 能力的模型保持工具集稳定按需展开 Schema

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L29: 面向 **DeepSeek Harness (DSH)** 的**按需延迟加载工具搜索插件**。会话开始时不一次性向模型注入全部工具的参数 JSON Schema，而是仅以紧凑 `<system-reminder>` 增量通告延迟
> L56: |DSH DeepSeek Harness|`>= 0.3.0-rc.1 < 0.4.0`|同时兼容 CLI、Web 与 Desktop 客户端|

## 星数曲线

```mermaid
xychart-beta
    title "DDNdles/dsh-toolsearch 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0f8b86944dc1` · [字段定义](../../DATASET.md)*
