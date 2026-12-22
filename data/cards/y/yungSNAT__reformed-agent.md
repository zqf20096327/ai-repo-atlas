# yungSNAT/reformed-agent

⭐ 899 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/yungSNAT/reformed-agent) · [官网](https://duguid.com.au/reformed-agent) · 个人维护

**Hermes Agent 的 Rust 重写：命令行/桌面自主 agent 运行时**

基于 Hermes Agent 的 Rust 自主 agent 运行时，以预编译二进制安装，不依赖 Python 或 Node.js 运行时，目标与上游 NousResearch/hermes-agent 功能对齐。可通过命令行或聊天平台运行，内置可靠性、安全与运维监督控制；支持网关（gateway）前后台运行、会话管理、容器镜像与桌面应用（MSI/DMG/AppImage）。发布物带 SHA256SUMS 校验、cosign 签名与构建来源证明；调用外部程序的工具（如 FFmpeg、部分 MCP 服务器的 npx）仍需相应依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 二进制安装，无 Python/Node.js 运行时依赖
- 发布物带 SHA256 校验、cosign 签名与构建来源证明（gh attestation verify）
- 提供 Linux/macOS/Windows 预编译二进制、deb/rpm 包、Homebrew、容器镜像与桌面应用
- gateway 机制支持窗口关闭后继续运行中的任务

## 适用场景

- 在无 Python/Node.js 环境的机器上运行自主 agent
- 在树莓派等单板计算机上部署 agent 网关
- 通过桌面应用以图形界面运行 agent 任务
- 需要签名校验与供应链验证的组织内部署

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: Reformed Agent is a Rust-first autonomous agent runtime based on Hermes Agent that you run from the command line or
> L163: After installation, configure the agent and run the gateway in the foreground.

## 星数曲线

```mermaid
xychart-beta
    title "yungSNAT/reformed-agent 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 988
    line [6, 7, 8, 241, 298, 329, 364, 529, 530, 531, 572, 848, 874, 877, 888, 892, 899]
```

2026-11-25 6 → 2026-12-22 899（+893）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `fe6a056d4de1` · [字段定义](../../DATASET.md)*
