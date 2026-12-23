# evilayman/opencode-raven

⭐ 35 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/evilayman/opencode-raven) · 个人维护

**为 OpenCode 用户将杂乱工具调用委托给子会话，压缩上下文占用**

一个 OpenCode 插件，把本地搜索委托给 raven_seek、把在线研究与应用/MCP/CLI 操作委托给 raven_act，向主会话返回精简结果而非原始搜索结果、文档页或大型 MCP schema。按需加载 MCP schema，预配置 Context7、Exa、Grep.app 端点，统计被规避的上下文量。支持 OpenCode V2（2.0.26+）与 V1（1.18.29+），含终端与 Desktop UI；无免费可用模型时保留搜索路由不激活而非改用付费模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个委托工具 raven_seek / raven_act，将工具输出挡在主上下文之外
- 按需加载 MCP schema，预配置 Context7、Exa、Grep.app 端点
- 首次启动自动从 opencode provider 选择零成本模型，不可用时保留路由不激活
- V2 支持后台任务、子会话 ID 复用与 V1→V2 共享配置迁移

## 适用场景

- 编码 agent 做网页文档检索时避免大量原始结果涌入主上下文
- 在 OpenCode 中统一管理 MCP 与 CLI 集成并按需调用
- 多轮研究任务中用子会话 ID 做上下文相关的追问

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: opencode-raven
> L12:  Raven delegates local search to Raven Search and app/tool work to Raven Act, returning compact results to the call
> L16:  Keeps on-demand MCP schemas out of the main model's tool list and loads matching schemas in Raven Act only as need
> L18:  Preconfigures Context7, Exa, and Grep.app endpoints.

## 星数曲线

```mermaid
xychart-beta
    title "evilayman/opencode-raven 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-20", "2026-12-23"]
    y-axis "stars" 34 --> 37
    line [36, 35, 35]
```

2026-11-24 36 → 2026-12-23 35（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `11910ccbda95` · [字段定义](../../DATASET.md)*
