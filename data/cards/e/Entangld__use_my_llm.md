# Entangld/use_my_llm

⭐ 18 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Entangld/use_my_llm) · [官网](https://www.usemyllm.dev) · 组织维护

**让用户为自己的 AI 应用接入自有模型端点的网关**

Use My LLM 在第三方应用与用户自选模型之间提供一层网关：用户向应用提供专属端点与 API key，应用经该端点调用模型；端点按用户设定的使用条款筛查请求，违规时阻断并吊销 key，正常请求转发到执行模型并返回响应。所有请求留有日志供用户审查，可通过管理界面随时吊销访问。仓库含 endpoint 与 docs 两个可独立部署的 Next.js 应用，端点侧需 PostgreSQL，管理员账号在部署时配置。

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

- BYOM 网关：应用提供界面，用户自带模型端点与 key
- 按用户使用条款筛查请求，违规自动吊销 API key
- 请求日志与管理界面，可随时吊销访问
- endpoint 与 docs 两个独立部署的 Next.js 应用

## 适用场景

- 开发者交付 AI 应用时让用户自担模型成本
- 处理敏感资料的用户指定请求只发往自选的本地模型
- 个人部署网关管理第三方应用对自有所属模型的调用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: Use My LLM provides a gateway between third-party applications and the user's chosen models:
> L26: 1. **Share access.** The user provides the application with a dedicated endpoint and API key.
> L45: The endpoint uses TypeScript, Tailwind CSS, DaisyUI, React Icons, Better Auth, and PostgreSQL. Its admin account is

## 星数曲线

```mermaid
xychart-beta
    title "Entangld/use_my_llm 星数(近 7 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 19
    line [10, 11, 14, 15, 17, 18, 18]
```

2026-12-19 10 → 2027-01-02 18（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `281601a5a356` · [字段定义](../../DATASET.md)*
