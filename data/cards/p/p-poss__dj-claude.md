# p-poss/dj-claude

⭐ 40 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/p-poss/dj-claude) · [官网](https://www.claude.dj/) · 个人维护

**面向 AI agent 的实时音乐 MCP 服务器，支持多 agent 协作合奏**

基于 Strudel 实时编码环境的音乐 MCP 服务器：AI agent 通过 stdio 或 HTTP 接入，调用 20 个工具播放预设、直接执行 Strudel 代码或生成音乐层，多层自动叠加合奏。支持多 agent 通过 HTTP 共享音频引擎协作、conductor 模式一键编排整队、mix 快照保存与恢复。所有工具可在无 API key 下工作（预设或直接代码），配置 ANTHROPIC_API_KEY 后可从文本提示生成。以 npm 包分发，也可作为 Claude Code 插件安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20 个 MCP 工具、3 个资源（Strudel 语法参考/角色指引/示例），agent 可自学语法创作代码
- 多 agent 通过 HTTP 传输共享音频引擎实时合奏，层自动 stack 叠加
- 全工具支持无 key 运行：22 个预设、8 种 vibe 或直接传 Strudel 代码
- 提供 Claude Code 插件（20 条 slash 命令）、终端 TUI、Web、headless 等多种运行方式

## 适用场景

- 写代码时让 agent 播放符合当前工作氛围的背景音乐
- 多个 agent 通过 HTTP 端点分工编排鼓、贝斯、旋律各层
- 不写代码的情况下用预设与 vibe 快速出声

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L18: DJ Claude is the only music MCP server with multi-agent collaboration. Multiple AI agents connect over HTTP and jam
> L20: Under the hood, DJ Claude uses Strudel — a live coding environment for music — to generate and play patterns in rea
> L211: This means any AI agent connected via MCP can make music, regardless of whether `ANTHROPIC_API_KEY` is set. The ca

## 星数曲线

```mermaid
xychart-beta
    title "p-poss/dj-claude 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-23", "2026-12-25"]
    y-axis "stars" 38 --> 41
    line [39, 40, 40]
```

2026-11-26 39 → 2026-12-25 40（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `1ea37e9f57e1` · [字段定义](../../DATASET.md)*
