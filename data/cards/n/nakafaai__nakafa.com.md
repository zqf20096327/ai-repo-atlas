# nakafaai/nakafa.com

⭐ 81 · TypeScript · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/nakafaai/nakafa.com) · [官网](https://nakafa.com) · 组织维护

**面向 K-12 至大学学生的结构化学习平台（结构化课程/测评/古兰经/政治分析）**

教育平台 Nakafa 的前端与应用仓库，覆盖结构化学习、测评、古兰经学习和政治分析。技术栈为 TanStack Start + React 19，后端为 Convex，部署到 Cloudflare Workers；内容创作与签名发布由独立的 Aksara 仓库承担，本仓库仅持有应用、设计系统与产品/agent 契约。含 CAS 数学引擎（Python Durable Object）、Convex MCP/REST 边缘服务、多语言（英/印尼/德）与 Google 登录。许可证为 source-available，非开源。开发需 Bun、Node、Homebrew、Portless 本地代理等工具链，内容路由需已填充的 Aksara 签名运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 结构化学习、测评、古兰经学习与政治分析多模块平台
- Aksara 签名发布协议管理教育内容，与代码仓库分离
- CAS 数学引擎以 Python Durable Object 形式提供
- 支持 Playwright 浏览器测试套件与本地验收后端

## 适用场景

- 为学生提供 K-12 到大学的结构化课程学习
- 教师或机构本地部署和二次开发教育平台
- 开发者为平台贡献渲染器或 agent 契约代码

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: Nakafa is a source-available educational platform for structured learning,
> L171: - `packages/backend`: Confect schema, functions, workflows, native Agent capabilities, and integrations
> L219: validation, Convex validators, AI language handling, date formatting, checkout

## 星数曲线

```mermaid
xychart-beta
    title "nakafaai/nakafa.com 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-12-06"]
    y-axis "stars" 78 --> 82
    line [79, 80, 81, 81]
```

2026-11-06 79 → 2026-12-06 81（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `93d2b533a2d4` · [字段定义](../../DATASET.md)*
