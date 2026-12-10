# AntigmaLabs/ante

⭐ 2,176 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/AntigmaLabs/ante) · [官网](https://ante.run) · 组织维护

**终端 coding agent 运行时：一个 Rust 二进制接入云/本地模型跑代理任务**

Ante 是 Antigma Labs 发布的约 15 MB 自包含 Rust 二进制 agent harness，零运行时依赖。支持接入 Anthropic、OpenAI、Gemini、DeepSeek、Grok、OpenRouter 或自定义端点的 API key，也可用内置推理引擎在本地加载 GGUF 模型离线运行。提供交互式 TUI、headless JSONL 模式、stdio 服务器、编辑器 ACP 与 Slack/Discord 网关；通过 settings profile 可替换单个二进制的系统提示、工具集与技能。安装脚本支持 macOS/Linux，Windows 需 WSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置本地推理引擎，支持 GGUF（本地文件或 Hugging Face），最小 32K 上下文运行完整 agent 循环
- JSONL headless/daemon、会话恢复、工具作用域限制，可被其他 agent 或 CI 程序化调用
- --profile 切换 settings 文件定义系统提示、工具、技能与权限；支持 MCP 服务器配置
- /term 可编排 Claude Code、Codex 等已安装的其他 agent CLI 终端会话

## 适用场景

- 在终端里用云或本地模型执行代码修改、审查等 agent 任务
- 敏感文件留在本地，用离线模型处理不发送到远程 API
- 在 CI 或脚本中以 JSONL 方式程序化调用编码 agent
- 协调多个 agent CLI 会话并交叉比对它们的回答

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L5: **A ghost in your shell.** One ~15 MB Rust binary from Antigma Labs with zero runtime dependencies, built to get the
> L7: Bring your own API keys (Anthropic, OpenAI, Gemini, DeepSeek, Grok, OpenRouter, or custom endpoints) or run locally 
> L23: We care about **the harness, not a co-trained model or a secret prompt**. The harness and the model are a dynamic d

## 星数曲线

```mermaid
xychart-beta
    title "AntigmaLabs/ante 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 2039 --> 2188
    line [2051, 2052, 2053, 2055, 2057, 2058, 2059, 2068, 2106, 2119, 2176]
```

2026-11-26 2,051 → 2026-12-10 2,176（+125）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f70214ddeb4f` · [字段定义](../../DATASET.md)*
