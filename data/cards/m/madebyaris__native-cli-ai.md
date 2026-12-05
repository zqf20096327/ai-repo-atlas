# madebyaris/native-cli-ai

⭐ 212 · Rust · MIT · 推送 2026-12-02 · [GitHub](https://github.com/madebyaris/native-cli-ai) · [官网](https://nca-cli.com) · 组织维护 · 中文 README

**Rust 单二进制终端编码 Agent CLI：本地优先管理会话与子 Agent**

nca 是一个 Rust 编写的终端优先编码 Agent CLI，以单个二进制分发。提供交互式 TUI、行式 REPL、一次性运行、后台分离会话（attach/status/logs）、JSON/NDJSON 输出、Unix-socket IPC，以及带 git worktree 隔离的子 Agent 与自主研究助手。默认使用 MiniMax 模型，可配置 Command Code、OpenAI、Anthropic、OpenRouter、DashScope 等提供方；内置工具加载、MCP 工具（stdio/HTTP）、多模态图片消息、长对话自动摘要与按提供方计价的成本统计。面向偏好终端工作流的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制 Rust CLI，TUI/REPL/一次性运行/分离会话多种使用形态
- 子 Agent 带显式父/子谱系与可选 git worktree 隔离
- 多提供方接入：MiniMax 默认，支持 OpenAI/Anthropic/OpenRouter/DashScope/自定义端点
- 原生多模态（文本+图片）消息、长对话自动摘要、按提供方价格的成本行与缓存命中率显示

## 适用场景

- 在终端中运行编码任务并保留可恢复的会话与事件日志
- 用子 Agent 在独立 git worktree 中并行处理任务
- 用 raw 模式做多模型 A/B 对比与 prompt 测试
- 通过 ACP 让 Zed 等 ACP 客户端把 nca 作为本地 agent 运行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Rust-native coding agent. Single binary. Terminal-first.
> L16: `nca` is a Rust-native coding CLI that ships as a single binary. It is built for local-first, terminal-first workfl
> L96: - Uses MiniMax by default, with Command Code, OpenAI, Anthropic, OpenRouter, Alibaba DashScope, and custom endpoint

## 星数曲线

```mermaid
xychart-beta
    title "madebyaris/native-cli-ai 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-12-04", "2026-12-05"]
    y-axis "stars" 198 --> 213
    line [204, 199, 205, 207, 208, 209, 210, 211, 212, 212]
```

2026-11-02 204 → 2026-12-05 212（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b69005f1b9c7` · [字段定义](../../DATASET.md)*
