# tensorpass/aiconnect

⭐ 1,741 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/tensorpass/aiconnect) · [官网](https://tensorpass.app/docs) · 组织维护

**网站 AI 功能 SDK，用访客自己的 ChatGPT/Claude/Gemini 账户计费运行**

TensorPass 的开源 SDK：网站接入 AI 聊天、可回答的搜索栏或 AI 模式时，请求由访客自己的 AI 账户经 AI Wallet（浏览器扩展或 TensorPass 移动应用）发往服务商，站点不承担推理费用、不持有服务商密钥。站点可暴露 MCP 服务器供访客的模型调用其数据与工具。提供 React/Web Components 组件、WordPress 插件与 Claude Code 插件；访客无账户时也可选择 TensorPass 自有套餐。使用前需获取站点密钥并在域名上发布验证行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 请求由访客自己的 AI 账户计费，站点不持有服务商密钥
- 站点数据与工具以 MCP 服务器形式暴露给访客的模型
- 提供 React、Web Components、WordPress、Claude Code 等多种集成形态
- 通过 .well-known 文件或 TXT 记录在域名上验证站点密钥

## 适用场景

- 给文档站或电商站添加由访客自己账户计费的 AI 聊天
- 让网站的目录搜索、预订查询等工具被访客的模型调用
- 在不购买服务商 API 密钥的情况下为站点添加 AI 模式

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L87: AI Connect is the open source SDK of TensorPass that lets the AI features of a website run on the AI account each v
> L127: |`@tensorpass/aiconnect`|`AiConnect`, the connection to the visitor's AI through the wallet. `AiConnect.fetch` and

## 星数曲线

```mermaid
xychart-beta
    title "tensorpass/aiconnect 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 1909
    line [54, 56, 100, 127, 150, 188, 216, 269, 282, 309, 325, 333, 341, 358, 492, 609, 738, 831, 966, 1136, 1615, 1707, 1741, 1741]
```

2026-12-04 54 → 2027-01-02 1,741（+1,687）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `80284708aa8f` · [字段定义](../../DATASET.md)*
