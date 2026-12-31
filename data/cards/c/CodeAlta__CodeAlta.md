# CodeAlta/CodeAlta

⭐ 431 · C# · BSD-2-Clause · 推送 2026-12-30 · [GitHub](https://github.com/CodeAlta/CodeAlta) · [官网](https://codealta.io) · 组织维护

**本地与分布式的 AI 编码 agent 工作区（桌面/TUI/CLI）**

开源的 agentic 开发环境，把 AI 编码 agent、代码、终端和 Git 集到一个工作区，支持在本机、其他机器或整个组织范围内运行 agent。提供 Desktop 应用、TUI（altatui）、CLI（altacli）三种形态，并通过 CodeAlta Node/Server 组成 Fleet：会话可在机器间迁移、按标签调度、经端到端加密中继。登录 Claude、ChatGPT 或 GitHub Copilot 订阅或填 API key 即可使用；本地模型经 llama.cpp 服务器接入。支持 Windows/macOS/Linux，脚本一键安装，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Desktop/TUI/CLI 三形态共享 profile、providers 与会话
- Fleet：会话跨机器迁移、按标签调度、Node/Server 端到端加密中继
- 本地模型服务器按 GPU 安装 llama.cpp 构建（CUDA/ROCm/Vulkan/Metal）并下载 GGUF 模型
- 多平台支持与本地统计、伪匿名化等本地功能

## 适用场景

- 在多台机器上统一管理和调度 AI 编码 agent 会话
- 团队共享一台 Server 协调人员、机器与预算
- 在 CI/脚本中用 CLI 无窗口运行同一批 agent
- 用本地 GPU 运行的模型给会话提供 provider

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: CodeAlta is an open-source agentic development environment, local and distributed: AI coding agents, your code, term
> L43: For your fleet, CodeAlta Node runs sessions and automations on an always-on machine, a build machine or a cloud VM,

## 星数曲线

```mermaid
xychart-beta
    title "CodeAlta/CodeAlta 星数(近 22 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 361 --> 437
    line [367, 376, 379, 383, 385, 389, 391, 393, 395, 401, 402, 404, 406, 411, 412, 413, 415, 419, 423, 424, 425, 431]
```

2026-12-01 367 → 2026-12-31 431（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4a6d7babd2e8` · [字段定义](../../DATASET.md)*
