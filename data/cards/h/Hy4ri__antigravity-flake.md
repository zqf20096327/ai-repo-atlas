# Hy4ri/antigravity-flake

⭐ 14 · Nix · 推送 2026-12-29 · [GitHub](https://github.com/Hy4ri/antigravity-flake) · [官网](https://antigravity.google/) · 个人维护

**在 Nix 系统上安装 Google Antigravity CLI/Hub/IDE/SDK 的 flake**

一个 Nix flake，用于在 NixOS、Home Manager、nix-darwin 及任何带 Nix 的系统上安装并运行 Google Antigravity 工具集，包含五个包：CLI（agy）、桌面 Hub、桌面 IDE（含 FHS 变体，仅 Linux）与 Python SDK。flake 由 GitHub Action 每日自动检查新版本并提交更新。支持 overlay 与 direct package 两种安装方式，另含 Linux 上修复 Antigravity 内置终端沙箱与 Nix 路径冲突的启动时辅助脚本。Antigravity 应用本体为 Google 专有软件（unfree），SDK 为 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 CLI、桌面 Hub、桌面 IDE、Python SDK 共 5 个 Nix 包
- 每日自动检查并提交新版本（GitHub Action）
- Linux 启动辅助脚本自动为 Nix 路径注入沙箱 read_file 权限规则
- overlay 与 direct package 两种安装方式，支持 NixOS/Home Manager/nix-darwin

## 适用场景

- 在 NixOS 上以声明式方式管理 Antigravity 工具的安装与更新
- 通过 nix run 免安装试用 Antigravity CLI 或 IDE
- 在项目 dev shell 中引入 Antigravity Python SDK

## 场景标签

 · 领域:开发工具/包管理

## 证据(README 行号)

> L8: Run and install the Google Antigravity tools on NixOS, Home Manager, nix-darwin, or any system with Nix: the CLI, th
> L16: |`antigravity-cli` (default)|Command-line tool|`agy`|
> L135: The Antigravity apps are proprietary software by Google, under the Google Antigravity license terms; Nix marks the

## 星数曲线

```mermaid
xychart-beta
    title "Hy4ri/antigravity-flake 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-09", "2026-12-19", "2026-12-26", "2026-12-30"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-12-01 11 → 2026-12-30 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8a63d4533785` · [字段定义](../../DATASET.md)*
