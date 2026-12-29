# tanishqbhattad/rhino-mcp

⭐ 44 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/tanishqbhattad/rhino-mcp) · 个人维护

**让 Claude/ChatGPT/Ollama 控制 Rhino 8 做建筑建模的 MCP server**

面向建筑师的 MCP 服务器：安装后 AI 客户端可通过 129 个工具以自然语言在 Rhino 8 中生成体量、楼板、拱顶、图纸、材质等几何，并提供意图校验（assert_geometry/find_unsupported 等）捕捉语法合法但语义错误的几何，配合视口捕获与前后像素对比形成视觉检查回路。工具按 lean/standard/full 三档 profile 控制上下文规模；传输采用 Protocol 5.1 多路复用，支持幂等重试、原子批次回滚与写前日志崩溃恢复。要求 Windows 与 Rhino 8，无需 .NET SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 129 个建模工具，lean/standard/full 三档 profile 适配不同规模模型
- 意图校验：bbox/envelope/count/watertight/supported 等后置条件断言
- Protocol 5.1 多路复用传输，幂等重试、原子回滚与崩溃恢复
- rab 几何库自动导入脚本，含两心拱求解器与肋拱顶生成

## 适用场景

- 用自然语言描述建筑在 Rhino 中生成体量与楼板模型
- AI 生成的批量几何用后置断言校验设计意图
- 追溯 PDF 平面图或导入 DWG 在其上继续建模
- 小型本地模型用 lean profile 驱动 Ollama 建模

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A Model Context Protocol (MCP) server that gives Claude, ChatGPT, Codex, Gemini or a local Ollama model full contr
> L74:  It installs the plugin, the Python server and configures every AI client it finds, then prints a **PASS/FAIL verif
> L80: Requirements: Windows, **Rhino 8**, and one MCP-capable AI client. No .NET SDK required.

## 星数曲线

```mermaid
xychart-beta
    title "tanishqbhattad/rhino-mcp 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 37 --> 45
    line [38, 40, 41, 42, 43, 44, 44]
```

2026-11-30 38 → 2026-12-29 44（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d42182914f56` · [字段定义](../../DATASET.md)*
