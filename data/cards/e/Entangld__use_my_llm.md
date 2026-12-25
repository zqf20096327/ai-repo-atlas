# Entangld/use_my_llm

⭐ 17 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Entangld/use_my_llm) · [官网](https://www.usemyllm.dev) · 组织维护

**让用户自带模型接入 AI 应用的网关服务**

Use My LLM 在第三方应用与用户自选模型之间提供网关：用户配置专属 endpoint 与 API key，应用通过该端点调用模型；端点按用户设定的使用条款筛查请求，违约时阻断并吊销 key，请求全程留日志，用户可随时通过管理界面吊销访问。仓库含 endpoint（Next.js + PostgreSQL + Better Auth 的网关与管理台）与文档站两个可独立部署的应用，分别给出部署指南，支持以独立根目录部署到 Vercel。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 用户自带模型端点（托管或本地）接入第三方 AI 应用
- 请求按用户使用条款筛查，违约自动吊销 API key
- 管理控制台查看请求日志并可随时吊销访问
- endpoint 与文档站为两个独立可部署的 Next.js 应用

## 适用场景

- 开发者让用户自行承担模型调用成本，应用本身免费提供
- 处理敏感数据的用户指定模型请求的处理位置
- 自托管本地模型并在使用 AI 应用时保持控制权

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: Use My LLM provides a gateway between third-party applications and the user's chosen models:
> L40: ├── endpoint/                 # Model gateway and private admin console

## 星数曲线

```mermaid
xychart-beta
    title "Entangld/use_my_llm 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 18
    line [10, 11, 14, 15, 17, 17]
```

2026-12-19 10 → 2026-12-25 17（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `66ee84e4822c` · [字段定义](../../DATASET.md)*
