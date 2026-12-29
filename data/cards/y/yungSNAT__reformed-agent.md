# yungSNAT/reformed-agent

⭐ 1,153 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/yungSNAT/reformed-agent) · [官网](https://duguid.com.au/reformed-agent) · 个人维护 · 中文 README

**Hermes Agent 的 Rust 移植：无 Python/Node 依赖的自主 agent 运行时**

基于 NousResearch/hermes-agent 的 Rust 重写版自主 agent 运行时，目标与其功能对等。以预编译二进制安装，无需 Python 3.14、Node.js、npm、pnpm 等上游安装器所需的工具链；支持命令行、桌面应用（MSI/DMG/AppImage）、容器镜像与树莓派等单板计算机部署。提供安装校验（SHA256SUMS、cosign 签名与构建来源证明）、原地自更新、共享网关等可靠性/安全控制。工具调用仍可能需要 FFmpeg 等外部程序。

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

- 以 Rust 二进制安装，不依赖 Python/Node.js 运行时
- 安装脚本支持 SHA256 校验与 cosign 签名验证，自更新限定本仓库签名版本
- 提供 Linux/macOS/Windows 预编译二进制、.deb/.rpm 包、容器镜像与桌面应用
- 支持 x86_64/aarch64/armv7/i686/riscv64 多架构，覆盖树莓派等单板机

## 适用场景

- 在没有 Python/Node 环境的机器上运行 Hermes Agent 类自主 agent
- 在树莓派等单板计算机上部署常驻 agent 网关
- 需要带签名校验和供应链证明的本地 agent 部署

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: Reformed Agent is a Rust-first autonomous agent runtime based on Hermes Agent that you run from the command line or
> L163: After installation, configure the agent and run the gateway in the foreground.

## 星数曲线

```mermaid
xychart-beta
    title "yungSNAT/reformed-agent 星数(近 23 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 0 --> 1267
    line [7, 8, 241, 298, 329, 364, 529, 530, 531, 572, 848, 874, 877, 888, 892, 899, 1146, 1149, 1152, 1151, 1152, 1153, 1153]
```

2026-11-30 7 → 2026-12-29 1,153（+1,146）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `ca843b9a8ee2` · [字段定义](../../DATASET.md)*
