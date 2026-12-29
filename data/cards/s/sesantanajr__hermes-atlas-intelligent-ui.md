# sesantanajr/hermes-atlas-intelligent-ui

⭐ 6 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/sesantanajr/hermes-atlas-intelligent-ui) · [官网](https://github.com/sesantanajr/hermes-atlas-intelligent-ui/wiki) · 个人维护 · 中文 README

**为 Hermes Agent 提供交互式双向画布层的插件（77 种区块）**

Hermes Agent 插件，将代理回复渲染为可交互的视觉画布：仪表盘、可编辑表格、甘特图、看板、表单等 77 种声明式区块，通过 pre_llm_call 钩子检测策展、对比、计划、KPI 等意图并引导代理先做实时检索；用户在画布中的编辑存入 SQLite WAL 库，经 patch_block/atlas_get 以紧凑 diff 回传代理实现双向同步。要求 Hermes Agent 0.21+，UI 预构建、无需 npm 或额外 Python 包。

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

- 77 种经校验的声明式区块类型，零模型书写 HTML/JS
- 双向同步：用户编辑存入 live_state 并自动回传代理
- <0.15 ms 纯标准库意图路由器驱动实时检索
- 4 阶段海报引擎内联 WebP/PNG 缩略图，0 base64 token 回传 LLM

## 适用场景

- 在聊天中让代理生成可交互的 KPI 仪表盘与进度甘特图
- 直接在表格、看板中编辑数据并让代理读取改动
- 构建带海报封面的影视/图书编辑策展排名

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L22: **Atlas Intelligent UI** (`atlas-intelligent-ui` **`v1.4.0`**) upgrades **Hermes Agent** (`v0.21+` through **`v1.0.
> L25: 2. **Proactive live search & multi-block composition** — a `< 0.15 ms` pure-stdlib intent router (`pre_llm_call`) d
> L131: ### The 7 tools in the `atlas` toolset

## 星数曲线

```mermaid
xychart-beta
    title "sesantanajr/hermes-atlas-intelligent-ui 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-19", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-14 3 → 2026-12-29 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `011bd3214e49` · [字段定义](../../DATASET.md)*
