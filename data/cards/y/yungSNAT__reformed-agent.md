# yungSNAT/reformed-agent

⭐ 2,304 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/yungSNAT/reformed-agent) · [官网](https://duguid.com.au/reformed-agent) · 个人维护

**无 Python/Node 依赖的 Rust 版 Hermes Agent 命令行运行时**

基于 Hermes Agent 的 Rust 移植，以命令行工具、聊天平台网关和桌面应用三种形态运行自治 agent；安装为预编译 Rust 二进制，不依赖 Python 或 Node.js，但调用外部程序的工具（如 FFmpeg、部分 MCP 服务器的 npx）仍需相应程序。目标与 NousResearch/hermes-agent 功能对齐，提供可靠性、安全与运维监督控制，发布物带 SHA256 校验、cosign 签名与构建来源证明，更新器限定仅安装本仓库签名版本。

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

- Rust 二进制分发，覆盖 Linux/macOS/Windows 多架构（x86_64/aarch64/armv7/i686/riscv64）
- 安装与自更新链路含 SHA256、cosign 签名与构建来源证明验证
- 提供桌面应用（MSI/DMG/AppImage）与可后台驻留的共享网关
- 提供容器镜像（多架构）与 deb/rpm 系统包

## 适用场景

- 在无 Python/Node 环境的机器或单板计算机上运行 agent
- 通过命令行或聊天平台网关托管自治 agent 任务
- 用桌面应用启动 agent 并在关窗后保持回合继续运行

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: Reformed Agent is a Rust-first autonomous agent runtime based on Hermes Agent that you run from the command line or
> L163: After installation, configure the agent and run the gateway in the foreground.

## 星数曲线

```mermaid
xychart-beta
    title "yungSNAT/reformed-agent 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 2533
    line [8, 241, 298, 329, 364, 529, 530, 531, 572, 848, 874, 877, 888, 892, 899, 1146, 1149, 1152, 1151, 1152, 1153, 1665, 2190, 2304, 2304]
```

2026-12-04 8 → 2027-01-02 2,304（+2,296）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 low · 依据 README sha `297277e4954c` · [字段定义](../../DATASET.md)*
