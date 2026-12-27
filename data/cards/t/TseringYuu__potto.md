# TseringYuu/potto

⭐ 13 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/TseringYuu/potto) · [官网](https://potto.aiware.store) · 个人维护

**无 Node 依赖的跨平台应用构建器与运行时，面向 AI 代理工作流**

以 Rust + WebView 实现的最小化应用构建器与运行时，支持从同一代码库打包 macOS、Windows 与静态 Web 应用，无需 Node.js 与 node_modules。提供 headless 预览、契约校验（potto verify：静态 AST/CSP/权限检查与 seeded fuzzing）、GPU 截图与自动回滚，使 Claude Code、Cursor 等 AI 代理可自主完成构建、验证与打包。安装方式含 Homebrew、shell/PowerShell 脚本，并支持 Agent Skills、Claude Code 插件与 MCP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 契约优先校验 potto verify：静态 AST/CSP/权限检查 + UI 不变量 + seeded fuzzing
- 同一代码库打包签名 .app、单文件 .exe 与静态 Web
- 提供 potto migrate 迁移 Node.js + Vite 项目及 Agent Skill 辅助迁移
- 通过 potto:sys 提供沙箱化文件系统、SQLite、对话框、剪贴板与网络能力

## 适用场景

- 让 AI 代理从零构建并打包本地优先的桌面/Web 工具
- 迁移现有 Electron/Tauri/Vite 项目以去除 Node 依赖
- 重构遗留应用并大幅缩减体积
- 将参考应用复刻为离线本地工具

## 场景标签

 · 领域:开发工具/应用构建

## 证据(README 行号)

> L18: Build macOS, Windows, and Web apps with web tech like Electron or Tauri — **without `Node.js`, without `node_module
> L22: - **End-to-end autonomous AI workflow**: Built-in headless preview, contract-first verification (`potto verify` wit

## 星数曲线

```mermaid
xychart-beta
    title "TseringYuu/potto 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-26 13 → 2026-12-27 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `716e5ddd268b` · [字段定义](../../DATASET.md)*
