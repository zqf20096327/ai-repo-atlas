# CodeAlta/CodeAlta

⭐ 412 · C# · BSD-2-Clause · 推送 2026-12-18 · [GitHub](https://github.com/CodeAlta/CodeAlta) · [官网](https://codealta.io) · 组织维护

**本地与分布式的 AI 编码 Agent 工作区（桌面/TUI/CLI）**

开源的 agentic 开发环境：把 AI 编码 agent、代码、终端与 Git 集中在一个工作区，提供桌面应用、终端 UI、命令行三种形态，并可通过 Node 与 Server 把会话分布到本机、其他机器或整个组织的设备群。首启动时配置 Claude、ChatGPT 或 GitHub Copilot 订阅或 API key；支持会话迁移、fork/回退、定时自动化、本地 llama.cpp 模型服务器、手机端跟进，以及团队级的登录、预算与审计。README 声明不发送使用遥测数据。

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

- 桌面、TUI、CLI 三形态共享配置与会话，脚本安装覆盖三者
- Fleet：会话可在机器间迁移，Node/Server 支持团队分布式运行
- 本地模型服务器按机器 GPU 安装 llama.cpp 构建，从 Hugging Face 下载 GGUF 模型
- 会话 fork/rewind、定时自动化、手机端跟进与端到端加密中继

## 适用场景

- 在多个机器上统一管理和接力运行 AI 编码 agent
- 团队共享机器群运行自动化会话并做预算与审计
- 用本地 GGUF 模型为编码会话提供离线后端
- 从手机远程查看并回复 agent 的权限与审查请求

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L5: CodeAlta is an open-source agentic development environment, local and distributed: AI coding agents, your code, term
> L35: CodeAlta TUI (`altatui`) shares your profile, providers and sessions: install both and continue your work in either

## 星数曲线

```mermaid
xychart-beta
    title "CodeAlta/CodeAlta 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 343 --> 418
    line [349, 351, 354, 359, 361, 362, 365, 367, 376, 379, 383, 385, 389, 391, 393, 395, 401, 402, 404, 406, 411, 412]
```

2026-11-20 349 → 2026-12-19 412（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `05a1aabde0fa` · [字段定义](../../DATASET.md)*
