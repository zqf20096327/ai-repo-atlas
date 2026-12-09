# linuztx/alter-zero

⭐ 187 · Rust · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/linuztx/alter-zero) · 个人维护

**终端里的 Rust 编码 Agent，支持多模型接入与本地运行**

用 Rust 编写的开源终端 AI 编码 Agent，受 Claude Code 与 Codex CLI 启发，直接在项目目录内读取文件、修改代码、运行命令并检查结果。以单个二进制发行，面向 Linux/macOS/Windows；通过订阅、API key 或本地服务器（Ollama/LM Studio）接入 12 类模型提供方，并支持在 providers.toml 中添加任意 OpenAI 兼容服务。提供四种权限模式、审批提示、会话保存/回退、子代理、技能、Hooks 与 MCP 服务器扩展机制，另有 Kali 容器镜像用于安全研究场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Rust 二进制，低内存占用、持久会话与内联图片
- 12 类内置模型接入途径，含 Ollama/LM Studio 本地模型与自定义 OpenAI 兼容 provider
- 四种权限模式（manual/edit/auto/master）与命令审批、差异审阅
- 可扩展子代理、技能、生命周期 Hooks 与 MCP 服务器，支持脚本/CI 单提示模式

## 适用场景

- 在终端中让 Agent 定位并修复失败的测试
- 审查代码仓库的安全漏洞并逐条追溯到代码
- 在 Kali 容器中做网络安全技术调查
- 用单提示模式把 Agent 接入脚本、cron 或 CI 流程

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L36: Alter Zero is an open-source AI coding agent written in Rust, inspired by Claude Code and Codex CLI. It works direc
> L42: |**Your choice of model**|Connect with a supported subscription or API key, run local models with Ollama or LM Stud
> L120: 1. Run **`/login`** and choose a supported subscription, API provider, or local model server. Follow the prompts t

## 星数曲线

```mermaid
xychart-beta
    title "linuztx/alter-zero 星数(近 18 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09"]
    y-axis "stars" 145 --> 190
    line [148, 151, 154, 158, 164, 167, 170, 172, 173, 174, 175, 179, 183, 184, 185, 186, 185, 187]
```

2026-11-10 148 → 2026-12-09 187（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `aac94817d687` · [字段定义](../../DATASET.md)*
