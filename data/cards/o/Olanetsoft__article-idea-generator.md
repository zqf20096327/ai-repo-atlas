# Olanetsoft/article-idea-generator

⭐ 236 · TypeScript · 推送 2026-12-23 · [GitHub](https://github.com/Olanetsoft/article-idea-generator) · [官网](https://www.articleideagenerator.com/) · 个人维护

**为创作者免费生成文章标题、摘要与封面图的 AI 工具集**

基于 Next.js 14 的 Web 应用，用户输入主题后由 OpenAI GPT-4o-mini 流式生成 4 个标题建议，并可继续生成摘要与封面图。附带 9 个免费创作者工具（标题大小写转换、字数统计、封面图生成、背景移除、短链接、二维码、PDF 签名、JSON 格式化等）和 Saved Workspace 收藏功能。本地部署需 Node.js 18+ 与 OpenAI API key，8 个客户端工具无需 key 即可使用；URL 短链接分析功能依赖可选的 Supabase 配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPT-4o-mini 流式生成标题与摘要，支持语音输入与 SEO/Clickbait 模式切换
- 内置 9 个免费创作者工具，含 100% 客户端处理的背景移除与 PDF 签名
- Saved Workspace 支持收藏、搜索、筛选与 JSON 导出/导入备份
- 支持 PWA 安装、深浅色模式与 WAI-ARIA 无障碍特性

## 适用场景

- 为博客或文章快速生成多个候选标题与摘要
- 生成适配 15 种平台尺寸的博客封面图
- 在浏览器本地完成 PDF 签名与图片背景移除
- 生成并追踪分享短链接与二维码

## 场景标签

`AI 写作` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: Turn a rough topic into publish-ready article titles, abstracts, cover images, and shareable links — completely free
> L15: - **GPT-4o-mini Title Generation** — Enter any topic or keyword (or use voice input) to stream 4 fresh title sugges
> L70: - **AI**: OpenAI GPT-4o-mini (streaming SSE responses)

## 星数曲线

```mermaid
xychart-beta
    title "Olanetsoft/article-idea-generator 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 235 --> 237
    line [236, 236]
```

2026-11-25 236 → 2026-12-24 236（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `cc14c64b913e` · [字段定义](../../DATASET.md)*
