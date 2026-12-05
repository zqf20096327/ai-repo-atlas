# EastStarAI/sanad-agent

⭐ 47 · Dart · MIT · 推送 2026-12-04 · [GitHub](https://github.com/EastStarAI/sanad-agent) · [官网](https://sanad.eaststarai.com) · 个人维护 · 中文 README

**本地优先的跨平台 AI agent 客户端，统一管理多台电脑与服务器**

由原生 Dart agent 与 Flutter 客户端组成的 AI agent 系统：agent 靠近文件与工具运行，客户端覆盖桌面、移动与 Web，可配对桌面机和无头服务器并从同一界面管理各自的工作区与会话。支持通过 Ollama、LM Studio、llama.cpp 离线运行，可配置多个 provider 账户与自定义端点，工作区级隔离上下文、权限与 MCP 服务器，提供 REPL、一次性任务、中途转向（steering）与 CLI 工作区管理。Windows 当前版本未签名。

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

- 一套 Flutter 客户端连接桌面、移动与 Web，统一管理本地与远程 agent
- 配合 Ollama/LM Studio/llama.cpp 可完全离线运行
- 运行中转向、并行会话、断线后状态恢复（运行/排队/失败/完成）
- REPL 与 CLI：/steer、/compact、工作区管理与环境诊断（sanad doctor）

## 适用场景

- 在本机和多台远程服务器之间统一管理 agent 开发工作流
- 离线或内网环境下用本地模型运行 agent 会话与工具
- 为不同项目维护隔离的工作区、权限与 provider 配置
- 在终端以 REPL 或管道方式执行一次性 agent 任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: Sanad Agent runs a native Dart agent close to your files and tools. Use it
> L34: |**Local-first, including offline use**|Connect the desktop client directly to the native Dart agent. With Ollama, 
> L37: |**Bring your providers and accounts**|Configure different providers, multiple accounts for the same provider, loca

## 星数曲线

```mermaid
xychart-beta
    title "EastStarAI/sanad-agent 星数(近 3 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-12-05"]
    y-axis "stars" 46 --> 49
    line [48, 47, 47]
```

2026-11-02 48 → 2026-12-05 47（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `d629e3c5e68b` · [字段定义](../../DATASET.md)*
