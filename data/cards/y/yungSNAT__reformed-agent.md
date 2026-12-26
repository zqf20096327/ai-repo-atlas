# yungSNAT/reformed-agent

⭐ 1,151 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/yungSNAT/reformed-agent) · [官网](https://duguid.com.au/reformed-agent) · 个人维护

**Rust 版自主 Agent 运行时：CLI 与聊天平台运行 Hermes Agent**

基于 Hermes Agent 的 Rust 实现的自主 agent 运行时，可从命令行或聊天平台运行，安装为 Rust 二进制，无需 Python 或 Node.js 运行时。目标是与 NousResearch/hermes-agent 功能对等，并加入可靠性、安全性与运维监督控制。提供预编译二进制、deb/rpm 包、Homebrew、容器镜像、桌面应用（MSI/DMG/AppImage）与源码编译多种安装方式，附带签名校验与构建溯源验证机制。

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

- Rust 单二进制运行，无需 Python/Node.js 运行时
- 安装资产带 SHA256 校验、cosign 签名验证与构建溯源证明
- 支持桌面应用（MSI/DMG/AppImage）与共享网关后台运行
- 覆盖 Linux/macOS/Windows 及 armv7、riscv64 等多架构

## 适用场景

- 在无 Python/Node.js 环境的服务器或单板计算机上运行 agent
- 通过容器镜像部署无人值守的 agent 网关
- 用桌面应用在本地管理 agent 会话与网关

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L13: Reformed Agent is a Rust-first autonomous agent runtime based on Hermes Agent that you run from the command line or
> L11: Install · Use · Against Hermes Agent · Against OpenClaw · Status · Footprint · What Reformed changes · Documentatio

## 星数曲线

```mermaid
xychart-beta
    title "yungSNAT/reformed-agent 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 1266
    line [6, 7, 8, 241, 298, 329, 364, 529, 530, 531, 572, 848, 874, 877, 888, 892, 899, 1146, 1149, 1152, 1151]
```

2026-11-27 6 → 2026-12-26 1,151（+1,145）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `a7e9e8d126f4` · [字段定义](../../DATASET.md)*
