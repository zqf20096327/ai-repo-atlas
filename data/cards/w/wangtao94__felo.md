# wangtao94/felo

⭐ 4 · Rust · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/wangtao94/felo) · 个人维护 · 中文 README

**可嵌入的 Rust 编码 Agent 核心循环库，供集成到自有产品**

用 Rust 实现的最小化 Agent Harness：核心循环、工具调用与不变量，通过 JSON 可序列化的 Command/Event/SessionSnapshot 协议将引擎与前端解耦，可作为 Rust 库嵌入用户自己的服务器、TUI 或桌面应用，另提供薄 CLI 参考客户端。内置 read/glob/grep/edit/write/shell 工具，带 SHA-256 乐观锁、两阶段审批与协作取消机制。要求 Rust Edition 2024 工具链与一个 OpenAI Chat Completions 兼容端点；工作区全程禁止 unsafe 代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以单依赖 Rust 库形式嵌入自有应用，核心循环与 CLI 解耦
- JSON 可序列化 Command/Event/SessionSnapshot 协议，UI 无关
- read/grep 输出 hashline，edit 前 SHA-256 校验防止覆盖外部修改
- 两阶段无竞态审批与三阶段协作取消机制

## 适用场景

- 把编码 Agent 循环嵌入自己的服务端或桌面产品
- 基于自定义工具替换内置工具构建领域 Agent
- 用自带 CLI 参考客户端直接操作代码库并运行测试

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A minimal, embeddable, UI-agnostic Agent Harness in Rust.**
> L23: - **Embeddable First**: Use `felo` directly as a Rust library (`crates/felo`) inside your own server, TUI, or deskt
> L87: - An OpenAI Chat Completions–compatible endpoint and API key (OpenAI, DeepSeek, OpenRouter, Ollama, vLLM, etc.)

## 星数曲线

```mermaid
xychart-beta
    title "wangtao94/felo 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-26 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f3b1a0be2dd1` · [字段定义](../../DATASET.md)*
