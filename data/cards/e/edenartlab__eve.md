# edenartlab/eve

⭐ 32 · Python · 推送 2026-11-12 · [GitHub](https://github.com/edenartlab/eve) · [官网](https://www.eden.art/) · 组织维护

**供开发者构建自主数字艺术家式创意 AI 助手的平台**

Eden.art 创意 AI 助手的代码库：支持构建能通过自然对话理解、生成并迭代视觉内容的自主数字艺术家。核心机制是围绕工具组织 agent 能力——工具价格集中在各工具 api.yaml 的 cost_estimate 字段，通过 make price/price-check 命令与数据库同步校验；工具分布在 eve、workflows、private_workflows 三个仓库。部署依赖 Modal，数据库使用 FalkorDB（本地可通过 Docker Compose 启动，默认关闭认证）。仓库处于活跃开发中，声明会频繁变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以自然对话驱动视觉内容生成与迭代的自主 agent 基础
- 工具价格单点定义于 api.yaml 的 cost_estimate 字段
- 提供 make price-check 校验仓库与数据库价格一致性
- 本地 FalkorDB 可通过 docker compose 一键启动

## 适用场景

- 构建可定制、可部署的自主数字艺术家 agent
- 向 Eden 生态贡献 ComfyUI 工作流与工具
- 管理 agent 工具的定价并与生产数据库同步

## 场景标签

`图像生成` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: Welcome to Eve, the core repository powering Eden.art's creative AI assistants. This codebase enables the developme
> L18: Our mission is to democratize the creation of powerful creative AI agents. Eve makes it possible for anyone to buil

## 星数曲线

```mermaid
xychart-beta
    title "edenartlab/eve 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-09", "2026-12-12"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-13 31 → 2026-12-12 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `719c2d25e410` · [字段定义](../../DATASET.md)*
