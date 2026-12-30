# ThirdKeyAI/SchemaPin

⭐ 17 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ThirdKeyAI/SchemaPin) · [官网](https://schemapin.org) · 个人维护

**为 AI agent 工具 schema 提供签名与验证的密码学协议**

SchemaPin 是一个用于加密签名与验证 AI agent 工具 schema 的协议，目的是防止 schema 被篡改的供应链攻击（MCP Rug Pull）。工具开发者用 ECDSA P-256 密钥对 schema 与技能文件夹签名，agent 端验证签名；公钥通过 RFC 8615 的 .well-known 端点发现，配合 TOFU 密钥固定、密钥吊销文档与离线信任包。v2.0 增加签名过期、DNS TXT 交叉验证与 schema 版本绑定。提供 Python/JavaScript/Go/Rust 四语言 SDK 与 .well-known 端点服务器实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ECDSA P-256 + SHA-256 签名与 .well-known 公钥发现（RFC 8615）
- TOFU 密钥固定、密钥吊销文档与离线/隔离网络信任包
- 支持 AgentSkills 技能文件夹（SKILL.md + 文件清单）签名
- 提供 Python、JavaScript、Go、Rust 四种语言实现

## 适用场景

- MCP 服务器开发者对工具 schema 签名以防被替换
- AI agent 运行时在调用工具前验证 schema 未被篡改
- 离线/隔离网络环境下用信任包做签名验证

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: Cryptographic tool schema verification for AI agents and MCP servers. Prevent "MCP Rug Pull" attacks with ECDSA sign
> L9: SchemaPin lets tool developers sign their schemas and skill folders with ECDSA P-256 keys, and lets AI agents verify

## 星数曲线

```mermaid
xychart-beta
    title "ThirdKeyAI/SchemaPin 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-13", "2026-12-16", "2026-12-30"]
    y-axis "stars" 16 --> 19
    line [17, 18, 17, 17]
```

2026-12-01 17 → 2026-12-30 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d622276f9130` · [字段定义](../../DATASET.md)*
