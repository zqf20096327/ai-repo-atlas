# vercel-labs/2txt

⭐ 557 · TypeScript · 推送 2026-12-21 · [GitHub](https://github.com/vercel-labs/2txt) · [官网](https://2txt.vercel.app) · 组织维护

**开发者快速图像转文字的 Web 应用示例**

基于 Vercel AI SDK 与 Next.js 构建的图像转文字 Web 应用，通过 AI 网关调用图像理解模型生成图片的文字描述。面向希望部署或二次开发的开发者：克隆仓库、配置 AI_GATEWAY_API_KEY（或通过 vercel link 使用 OIDC 令牌认证）、pnpm install 与 pnpm dev 即可本地运行，README 还提供一键 Deploy with Vercel 入口。README 未说明模型之外的更多配置项或限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图像输入生成文字描述
- 基于 Vercel AI SDK 与 Next.js 构建
- 支持 Vercel AI Gateway 密钥或 OIDC 令牌两种认证方式
- 支持一键部署到 Vercel

## 适用场景

- 把图片快速转成文字描述
- 作为 Vercel AI SDK 图像理解功能的参考示例项目

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L3: Image to text, fast. Built with the Vercel AI SDK, GPT-6 Luna, and Next.js.
> L10: - Create a `.env.local` file with `AI_GATEWAY_API_KEY=your-api-key` where `your-api-key` is your Vercel AI Gateway 

## 星数曲线

```mermaid
xychart-beta
    title "vercel-labs/2txt 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-24", "2026-12-26", "2026-12-31"]
    y-axis "stars" 554 --> 558
    line [555, 556, 557, 557]
```

2026-12-10 555 → 2026-12-31 557（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `21b0db31f911` · [字段定义](../../DATASET.md)*
