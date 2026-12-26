# duanqy1995/juxta

⭐ 15 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/duanqy1995/juxta) · [官网](https://chromewebstore.google.com/detail/anolamdhnhmfkkhoioapcgkliphnbdkh?utm_source=github&utm_medium=repo_about) · 个人维护 · 中文 README

**BYOK 双语网页/字幕/PDF 翻译阅读 Chrome 扩展**

Chrome Manifest V3 浏览器扩展，提供三类翻译阅读能力：网页双语流式对照翻译（保留内联代码与公式、IndexedDB 缓存、按域策略）、YouTube/Netflix 双语字幕（被动读取原生字幕负载、播放头优先调度、可搜索侧栏与 SRT 导出）、原地双语 PDF 查看器（跨页句子拼接、导出 Markdown）。BYOK 模式：内置免费机翻开箱即用，配置 API key 后接入各家 LLM 协议；密钥本地存储于扩展 origin 的 IndexedDB。v0.1.0 需手动下载安装，未上架 Chrome 商店。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 网页双语流式翻译，保留内联代码、公式与链接，IndexedDB 缓存
- YouTube/Netflix 字幕被动读取，24 条 cue 预取窗口避免多余 token 消耗
- PDF 原地双语对照，跨页句子拼接与 Markdown 导出
- BYOK 多协议接入：OpenRouter/DeepSeek/OpenAI/Claude/Gemini/Ollama/自定义网关

## 适用场景

- 阅读英文技术文档网页时生成双语对照
- 看 YouTube 或 Netflix 时显示双语字幕并导出 SRT
- 翻译学术论文 PDF 并导出双语 Markdown

## 场景标签

 · 领域:翻译/浏览器工具

## 证据(README 行号)

> L5: **Open-source BYOK bilingual translator & reader Chrome extension for Web Pages, YouTube & Netflix Subtitles, and PD
> L15: Works out of the box with free machine translation, and unlocks full LLM capabilities with **OpenRouter, DeepSeek, 

## 星数曲线

```mermaid
xychart-beta
    title "duanqy1995/juxta 星数(近 8 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4 --> 16
    line [5, 6, 11, 12, 13, 14, 15, 15]
```

2026-12-05 5 → 2026-12-26 15（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `776bfb8befe3` · [字段定义](../../DATASET.md)*
