# cookiengineer/exocomp

⭐ 29 · Go · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/cookiengineer/exocomp) · [官网](https://cookie.engineer/projects/agentic-research/exocomp.html) · 个人维护

**自托管多 Agent 沙箱环境，用于 Go 开发与授权渗透测试**

用 Go 编写的自托管多 Agent 环境，面向 Go 软件开发与授权渗透测试场景。每个 Agent 以沙箱化 OS 子进程运行（Linux landlock / macOS seatbelt），通过类型化工具调用（files.*、programs.*、findings.*、agents.*）协作，coordinator 角色用 agents.Hire 启动 worker 子进程并经 stdin/stdout 交换 JSONL。提供 TTY 前端与 Web 前端（含 REST API），Agent 角色、默认模型与 harness 均可配置。沙箱不可用时执行直接失败，文件系统与网络能力需人工临时授予。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 以沙箱化 OS 子进程运行，支持 landlock/seatbelt 隔离
- 12 种预定义角色（software-lead/pentest-lead 等 coordinator 与 worker）
- 通过类型化工具调用协作，父子进程走 JSONL 协议
- 对接 OpenAI 兼容 API 后端（llama.cpp/ollama/vLLM）

## 适用场景

- 授权渗透测试中的任务编排与发现复现
- 让多 Agent 协作完成 Go 代码实现与单元测试
- 逆向工程：将二进制翻译为 Go/CGo 代码并生成 PoC

## 场景标签

`多智能体` `网络安全` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: Self-hosted, multi-agent environment for Go development and authorized
> L42: The coordinator role (`software-lead` or `pentest-lead`) hires workers with
> L155: Exocomp speaks the OpenAI-compatible API. See SERVERS.md

## 星数曲线

```mermaid
xychart-beta
    title "cookiengineer/exocomp 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-16", "2026-12-19", "2026-12-21"]
    y-axis "stars" 24 --> 30
    line [26, 25, 26, 28, 29]
```

2026-11-22 26 → 2026-12-21 29（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `650d21fa2706` · [字段定义](../../DATASET.md)*
