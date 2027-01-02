# yungSNAT/reformed-agent

⭐ 2,353 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yungSNAT/reformed-agent) · [官网](https://duguid.com.au/reformed-agent) · 个人维护

**Rust 实现的命令行自治 agent 运行时，无需 Python/Node.js**

基于 Hermes Agent 的 Rust 移植版自治 agent 运行时，以 Rust 二进制形式安装，从命令行或聊天平台运行，目标是与 NousResearch/hermes-agent 功能对等，并提供可靠性、安全性与运维监督控制。与上游源码安装器不同，它不引入 Python 3.14、Node.js、npm、pnpm、ripgrep 和 FFmpeg；调用外部程序的工具（如视频处理的 FFmpeg、部分 MCP 服务器的 npx）仍需对应程序。安装途径覆盖 Linux/macOS/Windows 预编译二进制、Homebrew、deb/rpm、容器镜像、桌面应用（MSI/DMG/AppImage）与 cargo 源码构建，发布资产带 SHA256 校验与 cosign 签名验证。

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

- 安装为 Rust 二进制，运行不需要 Python 或 Node.js
- 提供 Linux/macOS/Windows 预编译安装脚本、Homebrew、deb/rpm、容器镜像与桌面应用
- 发布资产支持 SHA256SUMS 校验与 cosign 签名/构建来源证明验证
- 支持 reformed update 原位更新，校验仓库签名并原子替换二进制

## 适用场景

- 在没有 Python/Node.js 环境的机器上运行自治 agent
- 通过命令行或聊天平台接入 agent 工作流
- 在树莓派等单板计算机上部署 agent 网关
- 以容器镜像方式运行并校验构建来源

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: Reformed Agent is a Rust-first autonomous agent runtime based on Hermes Agent that you run from the command line or
> L11: Install · Use · Against Hermes Agent · Against OpenClaw · Status · Footprint · What Reformed changes · Documentatio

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `64cda167647f` · [字段定义](../../DATASET.md)*
