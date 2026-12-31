# BradPerbs/acestes-agent

⭐ 86 · JavaScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/BradPerbs/acestes-agent) · [官网](https://tryacestes.com) · 个人维护 · 中文 README

**面向开发者与运维的桌面 agent 工作台，统一管理多个编码 agent**

基于 CloudTerm 1.4.3 fork 的桌面 agent 工作台，把本机已安装并登录的编码 agent（Claude Code、Codex、Cursor 等）收拢到统一界面与审批流程中。提供 SSH/SFTP/串行终端、UI Automation 桌面操作、多 agent 并行的 Octopus 模式、经 Tailscale/LAN 的设备队列调度、Telegram/Discord/Slack/Matrix 远程通道，以及分级自治与命令审批等防护机制。运行依赖至少一个已安装的 runtime；源码构建需 Node.js 22+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 驱动本机已装的多个编码 agent，统一审批流与多账号用量计量
- Octopus 模式向专职 agent 并行下发提示词，后台标签页运行
- 原生桌面 computer use（UI Automation + 视觉）与真实终端
- 自治分级与审批卡片，密钥经 OS keychain 加密并以占位符引用

## 适用场景

- 在一台桌面机上同时管理多个 AI 编码 agent 与账号额度
- 通过 SSH/远程桌面让 agent 在多台设备与服务器上执行运维任务
- 用手机经 Telegram/Discord 审批和查看 agent 的执行状态

## 场景标签

`GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L6:  An agentic desktop workspace for code, servers, computer use, and IT operations.
> L91: Acestes drives the coding agents already installed and signed in on your machine, keeping their native tools behind
> L106: |**Local models**|LM Studio, Ollama, vLLM, or any OpenAI-compatible server|

## 星数曲线

```mermaid
xychart-beta
    title "BradPerbs/acestes-agent 星数(近 10 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-30", "2026-12-31"]
    y-axis "stars" 80 --> 87
    line [81, 82, 81, 83, 84, 85, 86, 85, 86, 86]
```

2026-12-12 81 → 2026-12-31 86（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `8ca89e1da980` · [字段定义](../../DATASET.md)*
