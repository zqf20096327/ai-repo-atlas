# huizhi-ai/Auto-Agent-Monitor

⭐ 9 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/huizhi-ai/Auto-Agent-Monitor) · 组织维护 · 中文 README

**AI coding agent 用量与成本诊断工具，监控 token 与 ROI**

纯 Python 标准库（>=3.9）构建的本地工具，提供 Web 看板、CLI 与 stdio/HTTP MCP Server 三种形态，读取本机 11 类 AI coding agent（Claude Code、Codex CLI、Cursor、Gemini CLI 等）的本地日志，生成 token 用量、缓存效率、5 小时滚动窗口配额节奏、订阅 ROI 与上下文膨胀诊断。零第三方依赖，默认离线运行，数据停留在 127.0.0.1，通过 SQLite 增量索引避免重复解析大体积 JSONL 历史。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动扫描 11 个本地 agent 数据源并按实际存在去重显示
- 内置 stdio 与 Streamable HTTP MCP Server（6 工具 + 3 Prompts + 3 资源）
- 5 小时滚动 P90 配额节奏、订阅 ROI 与上下文膨胀诊断
- 零依赖安装脚本，覆盖 macOS/Linux/Windows，含 --demo 免日志演示

## 适用场景

- 统计本月各 coding agent 的 token 花费与最贵会话
- 监控订阅套餐的 5 小时配额消耗节奏与回本情况
- 诊断长会话上下文膨胀并估算切换模型的节省金额

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **Zero-dependency, local-first web dashboard, CLI, and MCP server to monitor token usage, cache efficiency, 5-hour q
> L25: - **AI-Native by Design**: Ships with a zero-dependency **stdio MCP server** (`agent-usage --mcp`), ready-to-paste 

## 星数曲线

```mermaid
xychart-beta
    title "huizhi-ai/Auto-Agent-Monitor 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-22"]
    y-axis "stars" 7 --> 10
    line [8, 9, 9]
```

2026-12-17 8 → 2026-12-22 9（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `9b8da5b55ab7` · [字段定义](../../DATASET.md)*
