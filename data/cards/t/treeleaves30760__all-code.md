# treeleaves30760/all-code

⭐ 13 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/treeleaves30760/all-code) · [官网](https://treeleaves30760.github.io/all-code/) · 个人维护 · 中文 README

**为 19 个编码 agent 统一配置 LLM 提供方的 CLI 启动器**

alc 是一个 Rust 编写的命令行工具：一次配置各 LLM 提供方后，按指定提供方启动 Claude Code、Codex CLI、OpenCode 等 19 个编码 agent，包括在 Codex/ChatGPT 登录上运行 Claude Code。启动前检查 agent 与提供方的兼容性，必要时通过内置桥接层转换 API；支持配额耗尽时按 profile 配置的 fallback 切换。提供会话镜像到手机/浏览器、后台会话管理、用量/成本/TPS 统计。MIT 许可，macOS/Linux/WSL/Windows 安装脚本分发，源码构建需 Rust 1.88+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个编码 agent 的统一启动入口，按 agent 指定提供方
- Codex 桥接层：在 Codex 登录上运行 Claude Code，Claude 别名映射到 Codex 模型
- 会话镜像到浏览器/手机操作，含按键栏与口述输入
- 用量、配额余量、TPS 与成本统计及后台会话管理

## 适用场景

- 用已有的 Codex/ChatGPT 订阅运行 Claude Code 等其他 agent
- 在多个 agent 间切换提供方而不重复配置
- 从手机远程查看和操作终端里的编码 agent 会话
- 统计各登录的配额用量与请求成本

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Run Claude Code on the Codex/ChatGPT subscription you already pay for** — and
> L76: Point any agent at Anthropic, the OpenAI API, OpenRouter, a local Ollama,
> L87: alc checks each agent/provider pair before launch, and where an agent cannot

## 星数曲线

```mermaid
xychart-beta
    title "treeleaves30760/all-code 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-06", "2026-12-30"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-01 11 → 2026-12-30 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d96d68cac3bd` · [字段定义](../../DATASET.md)*
