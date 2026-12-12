# yungSNAT/reformed-agent

⭐ 530 · Rust · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/yungSNAT/reformed-agent) · 个人维护

**无 Python/Node 依赖的 Hermes Agent Rust 版命令行 agent 运行时**

基于 Hermes Agent 的 Rust 移植，以命令行或聊天平台网关方式运行的自主 agent 运行时，安装为 Rust 二进制，不需要 Python 或 Node.js 运行时，目标为与上游 NousResearch/hermes-agent 功能对等，并加入可靠性、安全与运维监督控制。提供 Linux/macOS/Windows 预编译二进制、Homebrew、DEB/RPM 等安装途径，发布资产带 SHA256 校验与 cosign 签名验证，支持自更新与配置迁移。调用外部程序的工具（如 FFmpeg、npx）仍需相应依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Rust 二进制安装，无 Python/Node.js 运行时依赖
- 发布资产支持 SHA256SUMS 校验、cosign 签名与构建来源证明验证
- 支持 `reformed update --apply` 原位自更新，含原子替换与旧二进制保留
- 通过 HERMES_HOME/REFORMED_AGENT_HOME 支持多配置目录与旧版配置迁移

## 适用场景

- 在无需 Python/Node 的环境中运行 Hermes Agent 等价功能
- 通过聊天平台网关接入 agent 会话
- 要求安装包可签名验证与供应链审计的运维场景

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: Reformed Agent is a Rust-first autonomous agent runtime based on Hermes Agent that you run from the command line or
> L1: Reformed Agent. A Rust port of Hermes Agent that runs without Python or Node.js. Pixel art of a hammer striking an a
> L8: Install · Use · Against Hermes Agent · Against OpenClaw · Status · Footprint · What Reformed changes · Documentation

## 星数曲线

```mermaid
xychart-beta
    title "yungSNAT/reformed-agent 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 0 --> 582
    line [6, 7, 8, 241, 298, 329, 364, 529, 530]
```

2026-11-25 6 → 2026-12-12 530（+524）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 low · 依据 README sha `8ef41779c3eb` · [字段定义](../../DATASET.md)*
