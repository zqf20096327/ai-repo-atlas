# Vortx-AI/emem

⭐ 92 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Vortx-AI/emem) · [官网](https://emem.dev/) · 组织维护

**给 AI agent 提供带签名、可核查的物理世界记忆**

emem 是面向物理世界数据的只读记忆层：以地点（cell64）与时间（tslot）为键，用 BLAKE3 内容寻址、Ed25519 签名收据与追加式日志记录气象、水体、土地、森林、地形等观测，收据可离线独立验证。以 MCP 服务器、REST API、Python/TypeScript 客户端和可自托管节点（Rust 单二进制）形式提供，另附开放预测任务集与 Hugging Face 模型/数据用于强化学习评估。记录公开且永久，隐私需客户端自行加密。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 收据含 Ed25519 签名与 BLAKE3 内容 ID，可在浏览器或离线 Python 中独立验证
- 120 个 MCP 工具、187 个注册算法、117 项接入开放来源的测量
- 透明日志由 2 个独立见证方共同签署，可检测分叉视图
- 开放预测任务（温度、积雪、烧痕、洪泛区、农田），奖励来自后续签名观测

## 适用场景

- 让 agent 查询某地的带日期、带来源的环境数据而不猜测
- 让多个 agent 通过 emem:fact: 令牌读到同一份签名数据
- 为欧盟毁林法规等场景留存地块的签名森林读数
- 用事后实测得分评估预测模型，避免模型互评

## 场景标签

`Agent 记忆` `强化学习` · 领域:Agent 开发

## 证据(README 行号)

> L5:  emem is a read-only memory of the physical world that any AI can read and check.
> L7:  An MCP server, a REST API and clients for Python and TypeScript. Your agent asks about a real place and gets a date
> L103: **Earth memory** is addressed by place, band and time: weather, air, water, land, crops, forests, terrain and buil

## 星数曲线

```mermaid
xychart-beta
    title "Vortx-AI/emem 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 91 --> 93
    line [92, 92]
```

2026-12-25 92 → 2026-12-26 92（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b4d4e3562666` · [字段定义](../../DATASET.md)*
