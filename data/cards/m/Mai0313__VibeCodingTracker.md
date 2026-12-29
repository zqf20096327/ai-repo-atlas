# Mai0313/VibeCodingTracker

⭐ 15 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Mai0313/VibeCodingTracker) · [官网](https://mai0313.github.io/VibeCodingTracker/) · 个人维护 · 中文 README

**为开发者实时追踪多家 AI 编程助手的用量与成本**

Rust 编写的 CLI/TUI 工具，读取本机 Claude Code、Codex、Copilot、Gemini、OpenCode、Cursor、Hermes、Grok、DeepSeek Harness、Antigravity 等工具的会话日志与数据库，统计 token 用量、按缓存类型的成本明细、文件操作与工具调用记录。定价数据来自 LiteLLM 的每日缓存，模型名模糊匹配跨供应商合并。TUI 约 60 MB 常驻内存，支持七种布局、配额面板，输出交互仪表盘、静态表格、纯文本与 JSON 四种形式，通过 npm/PyPI/crates.io 分发。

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

- 自动扫描 10 种 AI 编程工具的本地日志目录，无需配置
- 按模型/日期的 token 统计与缓存读写成本明细，LiteLLM 定价自动更新
- TUI 约 60 MB RSS，会话级增量台账只解析新增或变更内容
- 四种输出模式：交互 TUI、静态表格、纯文本、JSON

## 适用场景

- 汇总多工具 AI 编程会话的花费做记账导出
- 按模型和日期分析团队 token 消耗
- 查看 Claude/Codex/Copilot 等的实时配额使用

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L7: **Track your AI coding costs in real-time.** Vibe Coding Tracker is a lightweight, high-performance CLI tool built i
> L50: |**4 Display Modes**|Interactive TUI, static table, plain text, and JSON|
> L52: |**Live Quota Panels**|Live quota usage for Claude, Codex, Copilot, Cursor, Grok, and Antigravity|

## 星数曲线

```mermaid
xychart-beta
    title "Mai0313/VibeCodingTracker 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-09", "2026-12-29"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-11-30 14 → 2026-12-29 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ede1e72b8fb9` · [字段定义](../../DATASET.md)*
