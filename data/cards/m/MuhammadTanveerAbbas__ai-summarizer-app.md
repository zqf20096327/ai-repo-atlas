# MuhammadTanveerAbbas/ai-summarizer-app

⭐ 14 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/MuhammadTanveerAbbas/ai-summarizer-app) · [官网](https://url-ai-summarizer.vercel.app/) · 个人维护

**粘贴文章 URL 即可生成摘要的网页应用**

React + Vite 单页应用：粘贴文章 URL 后，通过 Jina reader（r.jina.ai，免密钥）抓取正文，再在浏览器内运行抽取式摘要——按词频对句子打分，返回前 3 句（总长 ≤480 字符）。摘要历史持久化在 localStorage，可重开或复制链接；RTK Query 提供 loading/error/success 状态。文本不发送到服务器，仅 URL 传给 Jina reader。安装只需 npm install 与 npm run dev。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器内抽取式摘要，无需 API key
- Jina reader 免费抓取文章正文
- 摘要历史持久化于 localStorage，可复制链接
- RTK Query 自定义 queryFn 管理请求状态

## 适用场景

- 把长文章压成 3 句要点快速阅读
- 本地保存摘要历史并回看
- 不想注册账号或付费密钥的轻量摘要需求

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3:  Paste an article URL and get a short summary in seconds.
> L8: **AI Summarizer** turns a long article into a short, readable summary. Paste a URL, and the app fetches the article 
> L13: 2. **Summarizer** - `src/lib/summarize.js` strips markdown, scores sentences by word frequency, and returns the top

## 星数曲线

```mermaid
xychart-beta
    title "MuhammadTanveerAbbas/ai-summarizer-app 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-01 14 → 2026-12-30 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5eeafe658156` · [字段定义](../../DATASET.md)*
