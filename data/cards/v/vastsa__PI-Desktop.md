# vastsa/PI-Desktop

⭐ 8,646 · TypeScript · LGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/vastsa/PI-Desktop) · [官网](https://www.aiuo.net) · 组织维护 · 中文 README

**给 AI 编码 agent 的本地优先插件化桌面工作区**

基于 Electron + Rust 宿主核心 + pi Agent Harness 的桌面应用，将项目、会话、模型与插件收纳进一个持久化工作环境。内置 Agent/PTC/Plan/Goal 四种执行模式，支持 Subagents 与 Worker Session 两级多 agent 委派编排；通过插件系统扩展命令、面板、浮窗、工具、MCP 服务器与后台服务，插件可发布为 .piplug 包或经 marketplace 安装。数据默认本地存储，凭据存于 OS Keychain，无强制账号与中继；LAN WebUI 默认关闭。发布版面向 macOS/Windows/Linux，源码运行需 Node.js 22.19+、pnpm 10+ 与 Rust。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent/PTC/Plan/Goal 四种内置模式与权限层审批
- Subagents 与 Session Orchestrator 两级多 agent 委派
- 插件系统覆盖面板/浮窗/工具/MCP 服务器/后台服务
- 会话可导入 Claude Code、Codex、OpenCode、Pi 的本地会话

## 适用场景

- 在独立于 IDE 的桌面环境里跑编码 agent 任务
- 把长任务拆给多个并行 Worker Session 分工完成
- 通过 Ollama 等本地模型在离线环境使用 agent
- 基于插件系统搭建自己的 agent 产品宿主

## 场景标签

`编码 Agent` `多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: ### A modular desktop workspace for AI agents
> L153: Read code, edit files, run commands, test, and iterate.
> L316: ## Local-first

## 星数曲线

```mermaid
xychart-beta
    title "vastsa/PI-Desktop 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 8029 --> 8686
    line [8083, 8111, 8117, 8148, 8168, 8222, 8252, 8282, 8317, 8343, 8370, 8387, 8409, 8431, 8446, 8457, 8473, 8513, 8534, 8550, 8559, 8565, 8583, 8593, 8618, 8632]
```

2026-11-20 8,083 → 2026-12-19 8,632（+549）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f6703e015cd0` · [字段定义](../../DATASET.md)*
