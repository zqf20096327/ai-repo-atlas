# talos-hq/clud

⭐ 17 · Rust · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/talos-hq/clud) · [官网](https://talos-hq.github.io/clud/) · 组织维护

**用 Rust 编写的 CLI：在 Claude Code 上运行 Claude、Codex 与 DeepSeek 后端**

clud 是一个命令行启动器，将 Claude、Codex、DeepSeek 等后端接入 Claude Code 交互界面：通过 --codex/--openrouter 等标志切换模型路由，提供本地 Anthropic 兼容 API 网关（clud serve）、MCP stdio server 供 Hermes Agent 发现、持久 agent 会话与多 agent 公告板协作。安装脚本自动装 uv 并执行 uv tool install clud。限制：仅支持 64 位 Windows 10+，Codex 经 Claude 路径为实验性，非 Claude 模型经 OpenRouter 走 Claude harness 为 best-effort。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 --codex/--harness claude 在 Claude Code 界面运行 Codex 模型
- 本地 Anthropic 兼容 API 网关（clud serve）供其他客户端调用
- MCP stdio server：会话管理、网关启停、agent 公告板协作
- 支持 OpenRouter 模型发现与 /model 动态切换

## 适用场景

- 在 Claude Code 终端里切换使用 Codex 或 DeepSeek 等其他后端
- 让 Hermes Agent 通过 MCP 发现并调度 clud 的网关与会话
- 为多个并行 agent 提供持久会话与工作占用协调

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L19: **A luxury agentic experience with Claude, Codex and DeepSeek, by running them all on Claude Code.**
> L164: `clud serve --claude` or `clud serve --codex` exposes a local
> L182: OpenRouter is the routing gateway; Claude Code remains the interactive frontend.

## 星数曲线

```mermaid
xychart-beta
    title "talos-hq/clud 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-28 17 → 2026-12-27 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4eef82cec26a` · [字段定义](../../DATASET.md)*
