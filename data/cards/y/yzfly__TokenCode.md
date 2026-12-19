# yzfly/TokenCode

⭐ 39 · Rust · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/yzfly/TokenCode) · 个人维护

**给终端开发者的极简 Rust 编码 Agent，单静态二进制**

微软 FreeHand 的 Rust 实现：一个循环把对话发给模型、执行模型返回的 bash 工具调用并回填结果，编译为约 3 MB 的单个静态二进制，沙箱内无需 Python 即可运行。支持 headless 模式（-p/-c/--resume/--fork）、容器模式与三种 provider 通道（OpenAI Responses、Anthropic Messages、OpenAI 兼容 Chat Completions）。已移植 MCP 客户端（stdio/HTTP）、hooks、skills、会话导出与用量统计；交互式 TUI、Web 界面等尚未移植。与 FreeHand 共享会话目录、config.json 与 auth.json，可互相续接会话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个循环 + 一个 bash 工具，编译为约 3 MB 单个静态二进制
- 三种 provider 通道：OpenAI Responses、Anthropic Messages、OpenAI 兼容 Chat Completions
- 与 FreeHand 会话/配置/密钥互通，可互相续接会话
- MCP 客户端（stdio 与 streamable HTTP）、hooks、skills、会话导出

## 适用场景

- 在终端里用自然语言让 Agent 执行编码任务
- 在无 Python 的沙箱/容器环境中运行编码 Agent
- 与 FreeHand 混用，续接或对比同一会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A terminal coding agent in Rust: one loop that sends the conversation to the model, runs the `bash` tool calls it
> L45: - The three providers over HTTP and server-sent events: OpenAI Responses, Anthropic Messages (spoken directly, the

## 星数曲线

```mermaid
xychart-beta
    title "yzfly/TokenCode 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-10", "2026-12-13", "2026-12-19"]
    y-axis "stars" 34 --> 40
    line [35, 37, 39, 39]
```

2026-11-20 35 → 2026-12-19 39（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `1f7ee5e320f7` · [字段定义](../../DATASET.md)*
