# TseringYuu/potto

⭐ 13 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/TseringYuu/potto) · [官网](https://potto.aiware.store) · 个人维护

**供 AI agent 驱动构建跨平台应用的最小构建器与运行时**

面向 macOS、Windows 与 Web 的应用构建器与运行时，设计为由 AI agent（如 Claude Code）直接驱动：内置无头预览、契约校验（potto verify）、GPU 截图与自动回滚，通过 CLI 与 14 个 MCP 工具让 agent 完成构建-验证-打包闭环。内置 Rust OXC 转译器镜像所导入的 npm 包并离线锁定，无需 Node.js；`potto:sys` 沙箱提供文件系统、SQLite、PTY 终端、多窗口等原生能力。提供 brew/install.sh/install.ps1 手动安装路径，文档以 llms.txt 提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 与 14 个 MCP 工具构成 agent 驱动的构建-验证-打包闭环
- 内置无头 eval、potto verify 契约校验与自动回滚
- 零 Node.js：Rust OXC 转译器镜像并离线锁定所导入的 npm 包
- 同一代码库打包 macOS .app、Windows .exe 与静态 Web

## 适用场景

- 通过对话让 AI agent 从零构建桌面/Web 应用并完成跨平台打包
- 把现有 Vite/Electron 项目迁移为无 Node.js 的 potto 应用
- 用 potto verify 对应用核心流程做契约校验后发布

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **An agent-native app builder and runtime for macOS, Windows, and Web — zero `Node.js`, zero `node_modules`, millise
> L20: - **Agent-native end-to-end**: Built-in headless preview, deterministic contract verification (`potto verify`), rea
> L27: `potto` is designed to be driven directly by your AI agent (Claude Code, Codex, Cursor, Windsurf, Antigravity).

## 星数曲线

```mermaid
xychart-beta
    title "TseringYuu/potto 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-30"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-26 13 → 2026-12-30 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a168bcde7f55` · [字段定义](../../DATASET.md)*
