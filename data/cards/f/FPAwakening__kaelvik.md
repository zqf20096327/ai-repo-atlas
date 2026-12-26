# FPAwakening/kaelvik

⭐ 12 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/FPAwakening/kaelvik) · [官网](https://github.com/FPAwakening/kaelvik/releases) · 组织维护 · 中文 README

**企业内网私有部署的 AI agent 桌面客户端**

面向企业私有网络部署的 agent 桌面：个人在本地用 agent 完成编码与日常工作，组织在自有网络运行控制平面，负责身份认证、策略分发、模型出口与审计。安全核心提供工作区路径限制、加密会话存储、审计日志与提交前凭据扫描；命令默认需确认，且按平台（Linux/macOS/Windows）以不同强度隔离网络与写入，README 明确说明各平台的隔离边界不完整。支持子 agent（只读 explore 与可写 delegate）、MCP 服务器接入及 GitHub/GitLab/Gitea 三种评审路径。运行需 Node.js 22.19+、pnpm 与 Rust 工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一方 agent 引擎、安全核心、桌面端与 CLI 共用同一套工具与安全机制
- 命令隔离状态实时报告（enforced/advisory/open），确认卡标注写入范围与网络姿态
- 子 agent 各自在独立 git worktree 工作，冲突报告而不覆盖
- 控制平面含签名策略包、哈希链审计日志与飞书/企微/钉钉审批

## 适用场景

- 企业内网私有部署 AI agent 并统一管控模型出口
- 要求命令执行有沙箱隔离与可审计日志的团队
- 通过飞书/企微/钉钉完成 agent 操作的交互式审批

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L8: > An AI agent desktop for a private enterprise network
> L10: Kaelvik is a privately deployed agent desktop: people use the agent for coding and everyday work on their machine, 
> L34: - A first-party agent engine (`packages/engine`): the conversation loop, model client and tool protocol.

## 星数曲线

```mermaid
xychart-beta
    title "FPAwakening/kaelvik 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 7 --> 13
    line [8, 10, 11, 12, 12]
```

2026-12-21 8 → 2026-12-26 12（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3b498ddc5de1` · [字段定义](../../DATASET.md)*
