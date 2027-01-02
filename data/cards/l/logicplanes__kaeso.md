# logicplanes/kaeso

⭐ 117 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/logicplanes/kaeso) · [官网](https://kaeso.app) · 个人维护

**自托管 AI 网关：一个 API 接入多提供商并控制预算与路由**

用 Rust 编写的自托管 AI 网关，MIT 许可无付费版。把 53 个提供商统一到一个 API，应用保留原有 OpenAI/Anthropic/Gemini SDK，由网关做协议转换。提供路由（回退、重试、加权分流、密钥池）、按组织/项目/成员/密钥的硬预算、密钥与个人信息脱敏、日志、SSO/SCIM/审计、MCP 门户与评测。依赖 PostgreSQL、ClickHouse 和 Valkey，提供服务器一键安装脚本、CLI、桌面应用及多个云平台部署途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 53 个提供商统一为一个 API，兼容各 SDK
- 回退/重试/加权分流路由与按密钥硬预算控制
- MCP 门户向 claude.ai、ChatGPT 等客户端提供 MCP 服务器
- 带签名构建来源校验的升级器与 OpenSSF 安全实践

## 适用场景

- 为团队统一管理多家 LLM API 密钥与用量预算
- 在自托管环境聚合 OpenAI/Anthropic/Gemini 与本地模型
- 给 claude.ai、ChatGPT 等客户端配置企业 MCP 服务器
- 对提示词与数据集做版本化评测

## 场景标签

`模型网关` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L6:  The open-source AI gateway you run yourself
> L71: Apps keep their OpenAI, Anthropic, Gemini or ElevenLabs SDK, and Kaeso translates for each of the 53 providers and 
> L77:  Routes Fallbacks, retries, weighted splits and key pools

## 星数曲线

```mermaid
xychart-beta
    title "logicplanes/kaeso 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 57 --> 123
    line [62, 65, 66, 68, 91, 92, 93, 98, 99, 100, 102, 106, 107, 108, 118, 117, 117]
```

2026-12-03 62 → 2027-01-02 117（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `171c5c15ce5e` · [字段定义](../../DATASET.md)*
