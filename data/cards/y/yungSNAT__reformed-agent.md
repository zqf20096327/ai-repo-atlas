# yungSNAT/reformed-agent

⭐ 2,190 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/yungSNAT/reformed-agent) · [官网](https://duguid.com.au/reformed-agent) · 个人维护

**Hermes Agent 的 Rust 移植：免 Python/Node 的 CLI 自主 agent 运行时**

以 Rust 实现的自主 agent 运行时，基于 NousResearch/hermes-agent 移植，目标是与其功能对等。以预编译二进制形式分发，无需 Python 或 Node.js 运行时；提供命令行与聊天平台两种使用方式，附带可靠性、安全性与操作者管控机制，包括安装脚本与更新器的 SHA256 校验、cosign 签名验证与来源证明核验。支持 x86_64/aarch64/armv7/i686/riscv64 等架构，提供容器镜像与桌面应用，上游工具调用 FFmpeg、npx 等外部程序时仍需安装对应依赖。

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

- 预编译二进制覆盖 Linux/macOS/Windows 多架构，含 musl 静态构建
- 安装与自更新流程含 SHA256 校验与 cosign 签名/来源证明验证
- 提供 Docker 容器镜像与桌面应用（MSI/DMG/AppImage）
- 带共享网关模式，关闭窗口后 turn 可继续运行

## 适用场景

- 在无 Python/Node.js 环境的服务器或树莓派上运行自主 agent
- 通过容器镜像部署无人值守的 agent 网关
- 需要验证发行物签名与构建来源的安全敏感部署

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: Reformed Agent is a Rust-first autonomous agent runtime based on Hermes Agent that you run from the command line or
> L163: After installation, configure the agent and run the gateway in the foreground.

## 星数曲线

```mermaid
xychart-beta
    title "yungSNAT/reformed-agent 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 2408
    line [7, 8, 241, 298, 329, 364, 529, 530, 531, 572, 848, 874, 877, 888, 892, 899, 1146, 1149, 1152, 1151, 1152, 1153, 1665, 2190]
```

2026-12-02 7 → 2026-12-31 2,190（+2,183）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `21788d6cfb0f` · [字段定义](../../DATASET.md)*
