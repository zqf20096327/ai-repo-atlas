# yungSNAT/reformed-agent

⭐ 572 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/yungSNAT/reformed-agent) · 个人维护

**无需 Python/Node 的 Hermes Agent Rust 版自主 agent 运行时**

基于 NousResearch/hermes-agent 的 Rust 重写，以命令行工具、聊天平台网关和桌面应用三种形态运行自主 agent。目标是与上游功能对齐，安装为 Rust 二进制，不依赖 Python 或 Node.js 运行时（上游源码安装需 Python 3.14、Node.js、npm、pnpm、ripgrep、FFmpeg）。内置可靠性、安全与运维监督控制；发布流程带 SHA256 校验、cosign 签名与构建溯源证明，支持脚本内升级、deb/rpm 包、容器镜像与 Homebrew 分发。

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

- Rust 二进制安装，无需 Python/Node.js 运行时
- 发布资产带 SHA256SUMS 校验、cosign 签名与构建溯源 attestation
- 支持 deb/rpm 包、Docker 镜像、Homebrew、MSI/DMG/AppImage 桌面应用
- `reformed update --apply` 原子换升级并保留旧二进制

## 适用场景

- 在没有 Python/Node 环境的机器上运行 Hermes 风格 agent
- 通过 CLI 或聊天平台托管自主 agent 任务
- 以桌面应用启动 agent 并用共享 gateway 保持任务跨窗口运行
- 对安装供应链安全有签名/溯源验证需求的部署

## 场景标签

 · 领域:LLM 基础设施/Agent 框架

## 证据(README 行号)

> L10: Reformed Agent is a Rust-first autonomous agent runtime based on Hermes Agent that you run from the command line or
> L8: Install · Use · Against Hermes Agent · Against OpenClaw · Status · Footprint · What Reformed changes · Documentation

## 星数曲线

```mermaid
xychart-beta
    title "yungSNAT/reformed-agent 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16"]
    y-axis "stars" 0 --> 628
    line [6, 7, 8, 241, 298, 329, 364, 529, 530, 531, 572]
```

2026-11-25 6 → 2026-12-16 572（+566）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `da707c0ada57` · [字段定义](../../DATASET.md)*
