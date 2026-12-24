# KenKaiii/gg-framework

⭐ 334 · TypeScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/KenKaiii/gg-framework) · [官网](https://www.kenkais.com) · 个人维护 · 中文 README

**降低 token 消耗的 AI 编码 agent 框架（桌面+CLI）**

GG Coder 提供桌面应用与 CLI 两种形态的 AI 编码框架，自带 agent loop 与编码引擎。机制上按需加载专用工具、保持 prompt 开头稳定以复用缓存 token，README 称在 20 个 agent 的基准测试中耗时与成本最低。支持在 Claude、ChatGPT、Kimi Code、MiniMax 等订阅或 API key 间切换模型而保留工作流配置，通过 MCP 接入 issue tracker。另以 npm 包形式发布引擎组件供构建自有 agent。许可证为 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自带 agent loop 与编码引擎，按需加载工具并复用缓存 token
- 同一项目内可切换 Claude/GPT/本地模型，配置随项目保留
- Play 频道统一管理多项目、CI 与 PR，风险操作前请求确认
- npm 发布 gg-ai/gg-agent/gg-engine 等包供构建自有 agent

## 适用场景

- 在订阅额度内完成更多编码任务以减少 token 开销
- 更换模型提供商时不重建既有工作流配置
- 在手机端审批与控制远端 agent 任务

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L4:  GG Coder is an optimized AI framework with a desktop app and a CLI.
> L20: A new interface around the same agent still sends the same prompts. GG Coder has its own agent loop and coding engi
> L108: - **@kenkaiiii/gg-ai**: Connect to AI providers and stream responses.

## 星数曲线

```mermaid
xychart-beta
    title "KenKaiii/gg-framework 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 309 --> 336
    line [311, 312, 313, 314, 317, 321, 322, 325, 327, 329, 330, 331, 332, 333, 332, 333, 334, 334]
```

2026-11-25 311 → 2026-12-24 334（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `65c98eb52d89` · [字段定义](../../DATASET.md)*
