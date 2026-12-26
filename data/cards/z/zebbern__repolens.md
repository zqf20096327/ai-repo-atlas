# zebbern/repolens

⭐ 20 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/zebbern/repolens) · [官网](https://mgithub.com) · 个人维护

**给开发者用的 GitHub 仓库 AI 分析与代码理解工具**

Web 应用：在任何 github.com URL 前加 m 即进入该仓库的分析页面，功能包括技术栈识别与文件树概览、语法高亮代码浏览、安全与质量问题的自动扫描、Mermaid 架构图生成、6 种预设的 AI 文档生成、带 15 个工具的代码库问答、仓库对比与 Git 活动统计。AI 能力通过用户在应用内配置的 API key 调用 4 家服务商；大仓库按需加载内容，完整索引可缓存于 IndexedDB。MIT 许可，本地以 pnpm 运行 Next.js 项目，也可部署至 Vercel。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- URL 前加 m 即可分析任意公开 GitHub 仓库
- Issues 扫描检测安全漏洞与性能问题
- 6 种预设的 AI 文档生成与 15 工具代码库问答
- 支持 4 家 AI 服务商，key 存于浏览器本地

## 适用场景

- 快速了解陌生仓库的技术栈与架构
- 扫描仓库潜在的安全与质量问题
- 为新接手的项目生成入门与 API 文档
- 向 AI 提问特定代码库的实现细节

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L23: - **Documentation Generator** — AI-powered docs generation with 6 presets, including Architecture, Setup, API Refer
> L24: - **AI Chat** — Ask questions about a selected codebase with 15 progressively available analysis and skill tools
> L39: RepoLens supports 4 AI providers. You configure API keys directly in the app — no environment variables needed.

## 星数曲线

```mermaid
xychart-beta
    title "zebbern/repolens 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-27 20 → 2026-12-26 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `48dc3ff26e82` · [字段定义](../../DATASET.md)*
