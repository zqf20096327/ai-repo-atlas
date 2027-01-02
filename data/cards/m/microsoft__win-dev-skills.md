# microsoft/win-dev-skills

⭐ 546 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/microsoft/win-dev-skills) · 组织维护

**Windows 应用开发与调试的 Agent 插件市场（Copilot/Claude Code 等）**

微软维护的 Windows 开发 Agent 插件目录：将本仓库添加为 marketplace 后按需安装插件。目前含 3 个插件——winappcli（MSIX 打包、签名、分发、证书与商店发布，支持 Electron/.NET/C++/Rust/Flutter/Tauri）、winui（WinUI 3 与 Windows App SDK 应用的脚手架、构建、测试、打包）、windbg（应用/服务/用户态与内核态驱动的 WinDbg 诊断流程）。winappcli 与 winui 维护于 microsoft/winappCli，windbg 维护于本仓库。安装途径覆盖 Copilot CLI、Claude Code、Codex、OpenClaw、OpenCode 与 Antigravity，其中部分宿主仅加载 skills 不加载 agents。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- winappcli 插件：MSIX 打包、签名、证书与 Microsoft Store 发布流程
- winui 插件：WinUI 3 / Windows App SDK 应用的全生命周期工作流
- windbg 插件：覆盖应用到内核态驱动的 WinDbg 诊断
- 一次添加 marketplace，支持 6 种 Agent 宿主安装

## 适用场景

- 让编码 Agent 辅助打包签名 MSIX 并发布到 Microsoft Store
- 用 Agent 生成、构建和测试 WinUI 3 应用
- 用 Agent 执行 WinDbg 诊断流程并校验报告

## 场景标签

`编码 Agent` `代码生成` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: # Agents and skills for Windows development and debugging
> L3: Agent plugins for Windows development and debugging—from apps and services to kernel-mode drivers—with GitHub Copilo

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/win-dev-skills 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 519 --> 548
    line [521, 522, 524, 526, 528, 530, 529, 530, 535, 536, 538, 540, 541, 540, 541, 540, 545, 546, 546]
```

2026-12-03 521 → 2027-01-02 546（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6ac1d0e97ba6` · [字段定义](../../DATASET.md)*
