# V0val0x/DroidPath

⭐ 15 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/V0val0x/DroidPath) · [官网](https://v0val0x.github.io/DroidPath/) · 个人维护

**给 AI agent 提供亚毫秒级 Android 设备控制的基础设施与 API**

DroidPath 提供面向自主 AI agent 的 Android 执行层：设备端 Kotlin daemon 以 Shadow DOM 流式输出无障碍树，Rust 编译的持久化空间图与 A* 路由在本地执行多屏工作流，README 声称每任务 1 次 LLM 调用。产品形态包括 9 个 MCP 工具的 MCP server、官方 Python SDK（含宏、SQLite agent 记忆、CDP 浏览器桥）、Anthropic computer-use 适配器、可自托管的 WebSocket relay 及 Android 伴侣 App。带 PII 脱敏与危险操作确认门控；relay 模式下文字输入与浏览器会话不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端 Shadow DOM 流式无障碍树 + 本地 Rust A* 多屏路由（1 次 LLM 调用代替 4-10 次）
- 9 个 MCP 工具 + stdlib-only Python SDK（宏、SQLite agent 记忆、CDP 浏览器桥）
- Anthropic computer-use 适配器与 OpenAI/Anthropic/MCP 零解析 JSON schema 导出
- 可自托管 WebSocket relay 与无头 Docker-Android 并行 agent 舰队

## 适用场景

- 让 agent 在真实 Android 手机上自动执行多屏操作流程
- 把 Android 设备接入 Claude/Cursor/Gemini 等 MCP 客户端
- 在无头 Linux 容器里并行跑大量 Android agent 任务
- 通过 relay 远程控制 NAT 后的测试设备

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L42: **DroidPath is built from the ground up as an execution layer for autonomous AI agents:**
> L44: - **Zero-Roundtrip Multi-Hop Routing (Layer 3 A\*):** Streams live incremental accessibility diffs (`Shadow DOM`) f
> L50: - **Self-Hostable WebSocket Cloud Relay (`droidpath-relay`, `--relay`):** Outbound WebSocket NAT traversal from `an

## 星数曲线

```mermaid
xychart-beta
    title "V0val0x/DroidPath 星数(近 7 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-14", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 13 --> 17
    line [14, 15, 14, 15, 16, 15, 15]
```

2026-12-09 14 → 2026-12-26 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9d455e88f96b` · [字段定义](../../DATASET.md)*
