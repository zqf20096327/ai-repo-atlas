# For-Hives/ForVoyez

⭐ 13 · JavaScript · 推送 2026-12-26 · [GitHub](https://github.com/For-Hives/ForVoyez) · [官网](https://forvoyez.com/) · 组织维护

**给图片自动生成 SEO 优化 alt/title/caption 的 AI SaaS**

开源的 Next.js SaaS 平台：调用视觉模型为图片生成 SEO 友好的替代文本、标题与描述，输出可自定义 JSON schema 的元数据，通过 API token 提供访问并带用量统计、API playground 与文档。支持 JPEG/PNG/WebP/GIF 格式，接入 Lemonsqueezy 做订阅付费，按定价方案计费。仓库含完整开发环境说明：pnpm + Node.js + PostgreSQL，提供模型对比脚本，可在 Coolify 用 Railpack/Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 视觉模型单次调用生成结构化 alt/title/caption 元数据
- 自定义 JSON schema 输出与 API token 安全访问
- 内置新旧管线对比脚本，输出字段/token/延迟报告
- Lemonsqueezy 订阅付费与 webhook 处理逻辑

## 适用场景

- 为网站图片批量生成 SEO 优化的替代文本
- 把图像元数据生成 API 集成到现有内容流程
- 本地部署后对比不同视觉模型的生成质量

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: ForVoyez is a powerful SaaS platform that automatically generates SEO-optimized alternative text, titles, and captio
> L94: `scripts/compare-models.mjs` runs the previous pipeline (3 sequential `gpt-4o-mini` calls, kept in `scripts/legacy-
> L28: 1. Sign up for an account at forvoyez.com/sign-up.

## 星数曲线

```mermaid
xychart-beta
    title "For-Hives/ForVoyez 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `3236fb30535e` · [字段定义](../../DATASET.md)*
