# JacobBhatt12/atr

⭐ 3 · Python · MIT · 推送 2026-11-06 · [GitHub](https://github.com/JacobBhatt12/atr) · 个人维护

**MCP 代理：为 AI 工具调用隐藏工具列表并压缩结果以降低 token 消耗**

ATR 以 MCP 代理形式位于 AI 应用与 MCP 服务器之间：一方面隐藏下游工具清单，AI 按需通过工具搜索查找；另一方面在结果返回前裁剪无关内容并保留完整原件供按页取回。提供 pip 安装的本地代理、`atr setup` 自动改写本机 AI 应用的 MCP 配置（可 dry-run/undo/备份），以及免安装的 hosted connector。附带网页/PDF 抓取、搜索、天气等自带工具，以及面向编码的仓库地图、代码搜索、diff、测试输出压缩工具。OAuth 服务器暂不支持接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 隐藏 MCP 工具列表，AI 按需搜索所需工具
- 压缩工具结果并保留完整原件，可经 atr_query 取回
- atr setup 自动改写本机应用配置，支持 dry-run、undo 与备份
- 提供 hosted connector，claude.ai/ChatGPT 免安装接入

## 适用场景

- 接入返回大结果的 MCP 服务器（GitHub、浏览器、数据库）时降低 token 开销
- 在 claude.ai 或 ChatGPT 中用压缩后的搜索与网页读取替代内置工具
- 本地试用：用 50 个假工具的 demo 查看节省统计

## 场景标签

 · 领域:LLM 基础设施/MCP 代理

## 证据(README 行号)

> L5: It works with Claude Code, Codex, Claude Desktop, Cursor, Windsurf, claude.ai and ChatGPT. It's free. Run it on your
> L18: ATR sits between your AI app and your tools:
> L194: - Online servers that need a sign-in (OAuth) can't go behind ATR yet, so `atr setup` leaves them in your app.

## 星数曲线

```mermaid
xychart-beta
    title "JacobBhatt12/atr 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-11-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-11-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d49fcf24381c` · [字段定义](../../DATASET.md)*
