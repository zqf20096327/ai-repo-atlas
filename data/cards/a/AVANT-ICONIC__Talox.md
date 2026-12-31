# AVANT-ICONIC/Talox

⭐ 13 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/AVANT-ICONIC/Talox) · [官网](https://github.com/AVANT-ICONIC/Talox#readme) · 组织维护

**给 AI agent 用的本地有状态浏览器运行时**

基于 Playwright 构建的本地浏览器运行时，供 AI agent 在真实浏览器中执行任务：默认开启拟人化鼠标轨迹、BotDetector、AdaptationEngine 与 ARIA 感知，每个动作返回包含 ARIA 语义、DOM 状态、控制台、网络事件与视觉差异的结构化 JSON。提供 CLI（pdf/shot/text/observe/run/skill/init）、持久化 profile、agent overlay 与人工接管桥接，并给出 OpenAI function calling、Anthropic SDK、Codex CLI、MCP（经 mcp2cli）等集成示例。npm 包尚未发布，目前需从 GitHub 克隆构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个动作返回单一 JSON 状态契约（ARIA 节点、控制台、网络、bug、截图）
- 16 个控制器对齐的 function-calling 工具，兼容 OpenAI/Claude 等 API
- agent overlay 与人工接管桥接，含可视化观察模式
- CLI 提供 pdf/shot/text 一条式命令与 observe/run 自主执行循环

## 适用场景

- 让 LLM agent 在真实网页上导航、点击并读取结构化页面状态
- 需要人工随时接管调试的浏览器自动化流程
- 为站点编写 SKILL.md 策略并复用预设 profile
- 生成网页 PDF、截图与可读文本供后续流程消费

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L39: - **Talox = browser runtime** — Local-first, structured state, resilient interaction, and takeover-ready observabil
> L129: - `node dist/cli/entry.js run` starts the autonomous task execution loop with an LLM planner for self-driving brow
> L244: - **LLM-native API** — 16 controller-aligned function-calling tools compatible with OpenAI, Claude, and other LLM 

## 星数曲线

```mermaid
xychart-beta
    title "AVANT-ICONIC/Talox 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-01 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `520a26eb859f` · [字段定义](../../DATASET.md)*
