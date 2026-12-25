# yungSNAT/reformed-agent

⭐ 1,152 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yungSNAT/reformed-agent) · [官网](https://duguid.com.au/reformed-agent) · 个人维护

**无 Python/Node 依赖的 Rust 版自主 agent 运行时**

基于 Hermes Agent 的 Rust 移植，提供命令行、桌面应用与聊天平台网关三种运行形态；以 Rust 二进制安装，不依赖 Python 或 Node.js 运行时，目标是与上游 hermes-agent 功能对等，并加入可靠性、安全与运维控制机制。分发覆盖 Linux/macOS/Windows 预编译二进制、deb/rpm 包、Homebrew、容器镜像、树莓派等单板机构建，以及 MSI/DMG/AppImage 桌面安装包；发布资产带 SHA256 校验与 cosign 签名验证。部分调用外部程序的工具（如 FFmpeg、部分 MCP server）仍需对应依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 二进制分发，无需 Python/Node.js 运行时
- 安装脚本与更新器内置 SHA256 校验与 cosign 签名验证
- 提供 CLI、桌面应用（MSI/DMG/AppImage）与容器镜像多种形态
- 支持 x86_64/aarch64/armv7/i686/riscv64 多架构与单板机

## 适用场景

- 在无 Python/Node 环境的服务器或容器中运行自主 agent
- 在树莓派等单板机上部署本地优先的 agent 网关
- 通过桌面应用和聊天平台长期运行 agent 会话

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: Reformed Agent is a Rust-first autonomous agent runtime based on Hermes Agent that you run from the command line or
> L11: Install · Use · Against Hermes Agent · Against OpenClaw · Status · Footprint · What Reformed changes · Documentatio

## 星数曲线

```mermaid
xychart-beta
    title "yungSNAT/reformed-agent 星数(近 20 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 0 --> 1266
    line [6, 7, 8, 241, 298, 329, 364, 529, 530, 531, 572, 848, 874, 877, 888, 892, 899, 1146, 1149, 1152]
```

2026-11-26 6 → 2026-12-25 1,152（+1,146）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `794c4134f37a` · [字段定义](../../DATASET.md)*
