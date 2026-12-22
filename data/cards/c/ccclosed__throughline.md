# ccclosed/throughline

⭐ 3 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/ccclosed/throughline) · 个人维护

**给 AI 编码 agent 会话日志做原生追踪查看的桌面工具**

Rust + GPUI 编写的桌面/CLI 工具，读取 Claude Code、OpenCode、Codex CLI 的会话日志，统一解析为 Session/TraceEvent 树，交互式展示每一步的提示、思考、工具调用、子 agent 层级与文件 diff，并统计每步 token、缓存命中与估算成本。支持虚拟化长列表、文件监听的实时刷新，以及 --headless/--json/--markdown 导出报告。预编译二进制覆盖 Linux/macOS/Windows，源码构建需 Rust 工具链与 Linux 桌面依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种 agent 会话格式统一归一化为同一 trace 树
- token/成本分析：输入输出与缓存 token、缓存命中率、逐步延迟
- 文件 diff 的统一与并排视图，支持语法高亮
- GPUI 原生渲染，无 Electron/浏览器，无后端时回退 headless 输出

## 适用场景

- 回放并排查 Claude Code 会话中 agent 的工具调用与错误
- 查看某次 agent 运行的 token 消耗与成本分布
- 将一次 agent 运行导出为 markdown 报告贴进 issue/PR

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3:  A fast, native Agent Trace Viewer for AI coding-agent sessions.
> L35: - **One model, three agents.** Claude Code JSONL, OpenCode SQLite/JSON stores and Codex CLI /
> L45: - **Live follow.** `notify` watches the session file and streams updated snapshots into the UI.

## 星数曲线

```mermaid
xychart-beta
    title "ccclosed/throughline 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6173b96bfe01` · [字段定义](../../DATASET.md)*
