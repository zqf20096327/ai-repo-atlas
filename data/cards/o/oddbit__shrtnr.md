# oddbit/shrtnr

⭐ 35 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/oddbit/shrtnr) · [官网](https://oddbit.id/en/projects/shrtnr) · 组织维护

**自托管短链接服务：REST API、类型化 SDK 与 MCP server**

shrtnr 是一个部署在 Cloudflare Workers 与 D1 上的自托管 URL 短链接服务，可从代码和 AI 助手驱动。每次部署附带带 OpenAPI 3.1 规范的 REST API、TypeScript/Python/Dart 类型化 SDK 和原生 MCP server，MCP 通过 Cloudflare Access 的 OAuth 认证。链接按创建者归属，多个 slug 可指向同一目标，bundle 汇总营销活动的点击报表；提供点击分析、链接过期、幂等创建、QR 码生成、浏览器扩展与一键部署。运行于 Cloudflare 免费套餐。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 MCP server：链接/slug/bundle/QR/分析工具，每工具标注只读/幂等/破坏性
- TypeScript/Python/Dart 三套 SDK，由 OpenAPI 3.1 规范生成并按 spec 哈希锁定
- bundle 汇总分析：总点击、时间线、国家、来源、设备与各链接占比
- 链接按创建者归属，API key 按人签发并限定 read/create 作用域

## 适用场景

- 团队中每人独立管理自己的短链接与权限
- 在应用中通过 REST API/SDK 集成短链接功能
- 让 Claude/Copilot 等 AI 助手创建和管理短链接
- 为营销活动按 bundle 汇总多渠道点击数据

## 场景标签

 · 领域:开发者工具/Web 基础设施

## 证据(README 行号)

> L8: shrtnr is a self-hosted URL shortener you drive from code and from AI assistants, not only from a dashboard. Every d
> L18: - **Anyone whose AI assistant should create and manage links.** The MCP server at `mcp.<your-domain>` exposes tools
> L24: - **Native MCP server.** Tools for links, slugs, bundles, QR codes and analytics, served from the same Worker. OAut

## 星数曲线

```mermaid
xychart-beta
    title "oddbit/shrtnr 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-09", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 34, 35, 35]
```

2026-11-26 33 → 2026-12-25 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `91540c511fa0` · [字段定义](../../DATASET.md)*
