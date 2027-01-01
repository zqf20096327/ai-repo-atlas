# jpoindexter/ableton-mcp

⭐ 68 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/jpoindexter/ableton-mcp) · [官网](https://github.com/jpoindexter/ableton-mcp) · 个人维护

**让 AI 客户端通过 MCP 控制 Ableton Live 的集成服务器**

AbletonMCP 将 Codex、Claude Desktop 等 MCP 客户端接入 Ableton Live，提供 265 个 MCP 工具，覆盖传输控制、轨道/片段操作、MIDI 编辑、设备参数、场景、自动化、混音与浏览器加载等 Remote Script 命令。另有三种使用方式：MCP Server、带鉴权/限流/分页的 FastAPI REST API（配任意 LLM），以及 Max for Live 设备。附带 AI 音乐辅助（鼓点/贝斯线生成、音阶参考）。服务器需 Python 3.10+，命令执行依赖 Live 端 Remote Script 运行；部分功能可用性随 Live 版本与对象而变。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 265 个 MCP 工具覆盖 262 个 Remote Script 命令及加载快捷项
- 三种接入方式：MCP Server、REST API、Max for Live 设备
- REST API 提供鉴权、限流、分页与 OpenAI 兼容工具定义
- AI 音乐辅助：多风格鼓点与按音阶生成贝斯线

## 适用场景

- 用自然语言让 AI 客户端创建鼓点、编排段落
- 通过 REST API 把任意 LLM 接入 Live 做自定义控制
- 在 Live 内用 Max for Live 设备直接对话修改工程

## 场景标签

 · 领域:音乐制作/AI工具集成

## 证据(README 行号)

> L3: AbletonMCP connects Codex, Claude Desktop and other MCP clients to Ableton Live.
> L5: **265 registered MCP tools in this checkout** cover 262 Remote Script commands plus three shortcuts for loading item
> L14: |**REST API** (Ollama / OpenAI / Any LLM)|Any LLM, custom apps|Python, FastAPI|

## 星数曲线

```mermaid
xychart-beta
    title "jpoindexter/ableton-mcp 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 59 --> 69
    line [60, 61, 62, 63, 64, 65, 66, 67, 68, 68]
```

2026-12-03 60 → 2027-01-01 68（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `1beb2ed3ce7a` · [字段定义](../../DATASET.md)*
