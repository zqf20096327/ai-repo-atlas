# Wangjian-damon/motion-kit

⭐ 3 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Wangjian-damon/motion-kit) · [官网](https://wangjian-damon.github.io/motion-kit/demo/) · 个人维护 · 中文 README

**给 AI 编码代理安装的跨框架 UI 动效规范与审计工具包**

面向编码代理（Cursor、Claude Code 等）提供的动效与交互资产库：安装后为代理提供三层能力——UI 工艺基线规范、69 项跨框架动效规格卡（含常量依据、降级契约、浏览器陷阱与验收测试）、以及零依赖的 12 条静态审计器（0–100 Craft Score 与 AI 修复提示词）。支持以 Agent Skill 一条命令安装，或作为 stdio MCP 服务器提供 5 个工具（规格检索、基线获取、代码审计），也可作为零依赖 Vue/Taro/原生 Web 原语直接使用，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 69 项动效规格卡，每张含常量依据、降级契约与验收测试
- 内置 stdio MCP 服务器，提供 5 个检索与审计工具
- 零依赖 12 条静态审计器，输出 0–100 Craft Score 与 AI Fix Prompt
- 9 个原生 WebGL 3D 着色器，不依赖 Three.js

## 适用场景

- 让编码代理按统一动效基线生成 UI
- 上线前对 CSS/Vue/React 代码做动效静态审计
- 在 Vue/Taro/原生 Web 项目中直接引用动效原语

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L13: One install gives your coding agent (**Cursor, Claude Code, Antigravity, Codex**) three complementary layers:
> L16: 3. **Deterministic Pre-Ship Audit (`motion-kit-review` + `motion-kit lint` + Live Browser Auditor)** — zero-depende
> L64: MotionKit ships a built-in stdio MCP server with 5 tools: `search_motion_specs`, `get_motion_spec` (with custom acc

## 星数曲线

```mermaid
xychart-beta
    title "Wangjian-damon/motion-kit 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-07 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ccb5ff96198c` · [字段定义](../../DATASET.md)*
