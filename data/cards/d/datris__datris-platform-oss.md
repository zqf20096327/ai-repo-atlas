# datris/datris-platform-oss

⭐ 14 · Scala · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/datris/datris-platform-oss) · [官网](https://datris.ai) · 组织维护

**为 AI Agent 提供受治理的数据获取、校验与落地控制平面**

自托管的开源数据控制平面：AI Agent 通过单一 MCP 服务器（90 个工具）请求和写入数据，平台负责采集（AI 生成 tap 脚本）、校验（自然语言规则）、落地到用户已有的存储并附带溯源信息。密钥由 Vault 托管，Agent 不持有密钥；按 Agent 粒度发放作用域 API key，配合审批门与审计日志（USE_AUDIT_LOG=true 开启）。运行依赖 Docker 编排的约十个容器（MinIO、PostgreSQL、MongoDB、Kafka、Vault 等），Apache-2.0 许可，无托管服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 MCP 服务器暴露 90 个工具，供 Claude、Cursor 等 MCP 兼容客户端接入
- Vault 托管凭证：Agent 按名引用密钥，AI 生成脚本在无密钥的隔离容器中运行
- 作用域 key、审批门与审计日志构成治理机制
- AI 生成 tap/校验/转换脚本，附溯源记录与版本化

## 适用场景

- 让 AI Agent 在受控权限下采集和落地数据
- 以自然语言规则对 Agent 写入的数据做校验
- 自托管环境下对 Agent 数据操作做审计与审批

## 场景标签

 · 领域:数据工程/LLM 基础设施

## 证据(README 行号)

> L13: Agents ask Datris for data. Datris finds it, acquires it, validates it, lands it in the stores you already run, and
> L29: - **One MCP door** — 90 tools behind a single MCP server. Claude, Cursor, and any MCP-compatible agent learn one in
> L35: - **Self-host anywhere** — on-prem, any cloud, or your laptop; 100% open-source infrastructure (MinIO, PostgreSQL, 

## 星数曲线

```mermaid
xychart-beta
    title "datris/datris-platform-oss 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-11-30 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `c01d15c409b9` · [字段定义](../../DATASET.md)*
