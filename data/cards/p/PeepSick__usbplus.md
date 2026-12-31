# PeepSick/usbplus

⭐ 14 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/PeepSick/usbplus) · [官网](https://usbplus.peepsicklabs.com) · 组织维护

**为 AI agent 提供安全、信任与互操作的基础设施桥**

USB+ 提供面向 AI agent 的安全与互操作能力：只读仓库扫描（secscan、mcprobe、repo-scan）、信任层（能力验证、MCP 行为观察、完整性漂移检测）、签名制品的验证市场、插件生命周期管理，以及跨 16 个运行时目标的便携 skill 格式。通过 CLI 与 MCP 接入，绑定 Claude Code、Cursor、Codex 等 6 个 agent 界面；另有本地优先的 Agent Mesh 协调运行时与独立的 ContextAnything 上下文桥（合同边界，尚未端到端接线）。面向需要管理 agent 安全与扩展的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读安全扫描：secscan/mcprobe/repo-scan 输出 file:line 证据与 CI 退出码
- 信任层验证声明能力并检测安装完整性漂移（verify/lock/diff）
- 签名制品市场支持完全离线验证与回滚保护
- 一个 skill 格式覆盖 16 个运行时目标，529 个 skills

## 适用场景

- 扫描仓库中暴露的密钥与 skills/MCP 配置安全问题
- 为多个 coding agent 统一安装与管理 skills
- 本地协调多个 agent 会话并查看消息、任务与决策审计
- 以签名与离线验证方式分发可信的插件与扩展

## 场景标签

`多智能体` `网络安全` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Security, trust and interoperability infrastructure for AI agents.**
> L5: USB+ helps developers discover, inspect, verify and connect AI capabilities across agent runtimes.
> L9: - **Six Agent Integrations** — Claude Code, Cursor, VS Code, Codex, Gemini CLI and OpenCode.

## 星数曲线

```mermaid
xychart-beta
    title "PeepSick/usbplus 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-20", "2026-12-31"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-02 13 → 2026-12-31 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9ed5149b2cc9` · [字段定义](../../DATASET.md)*
