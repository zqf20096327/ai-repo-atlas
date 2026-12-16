# icodehq/opensky

⭐ 180 · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/icodehq/opensky) · 组织维护

**本地优先跨平台的开源 computer-use 运行时（早期阶段）**

OpenSky 定位为开源的计算机操作运行时，将语音或文字输入的目标转化为桌面操作动作，覆盖 Linux（Wayland/X11）、Windows 与 macOS。设计要点：本地模型（Ollama/vLLM/LM Studio）为主路径、云服务商可选启用；按应用粒度权限、活动窗口捕获、dry-run、敏感操作确认、本地审计日志与全局停止；提供 CLI 与 MCP 接口供其他 agent 调用。当前处于早期开发，仓库仅含设计稿，尚无可安装版本；许可为 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 目标转桌面操作的 computer-use 运行时设计（plan→validate→execute→verify 循环）
- 本地模型为主路径（Ollama/vLLM/LM Studio），云服务商可选
- 安全机制：per-app 权限、dry-run、敏感操作确认、审计日志、全局停止
- agent-native CLI 与 MCP 接口

## 适用场景

- 在本地模型下用语音或文字指令驱动桌面操作
- 为其他 agent 提供带安全控制的计算机操作运行时
- 需要审计与确认机制的桌面自动化场景

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: computer-use runtime that turns a spoken or typed goal into completed desktop
> L11: and an agent-native CLI/MCP interface.
> L27: - **Agent-native** — CLI and MCP, so other agents can use the same runtime and


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `a98f23001d14` · [字段定义](../../DATASET.md)*
