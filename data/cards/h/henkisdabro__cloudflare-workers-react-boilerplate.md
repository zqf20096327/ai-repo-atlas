# henkisdabro/cloudflare-workers-react-boilerplate

⭐ 14 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/henkisdabro/cloudflare-workers-react-boilerplate) · [官网](https://henkisdabro.github.io/cloudflare-workers-react-boilerplate/) · 个人维护

**给独立开发者：React 前后端同部署 Cloudflare Worker 的启动模板**

GitHub 模板形式的项目脚手架：在单个 Cloudflare Worker 上同时托管 React 应用与 /api/* 后端，包含 Vite/React/TypeScript 工具链、Vitest 测试、CI 部署工作流与 D1/KV 绑定示例。围绕 Claude Code 组织开发流程：提供 /start 引导配置、AGENTS.md 项目说明与多个 slash 命令。包含调用 AI 模型时密钥隐藏的服务端示例，签名与客户端门户需自行接入（如 Cloudflare Access）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /start 等 Claude Code slash 命令引导凭据配置与首次部署
- AI 调用密钥存于服务端 secret、表单写入 D1、KV 会话示例
- CI 对每个 PR 执行 lint/类型检查/测试/构建后才部署 main
- 运行于 Workers 免费计划（每日 10 万请求）

## 适用场景

- 为带 AI 功能和数据库表单的网站快速起步
- 一人或小团队用 Claude Code 开发全栈应用
- 在 Cloudflare 免费计划上部署带后端的 SPA

## 场景标签

 · 领域:Web 开发/项目脚手架

## 证据(README 行号)

> L18: a server. This GitHub template gives you one: a React app and its `/api/*` back end on a single
> L34: It is built for one person or a small team shipping an app with Claude Code: a paid AI tool, a
> L48: - **The hard parts, done once** - working examples for AI calls with hidden keys, forms saved to D1

## 星数曲线

```mermaid
xychart-beta
    title "henkisdabro/cloudflare-workers-react-boilerplate 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-28", "2026-12-30"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-01 13 → 2026-12-30 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `35d59e0e9e0c` · [字段定义](../../DATASET.md)*
