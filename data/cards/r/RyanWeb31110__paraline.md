# RyanWeb31110/paraline

⭐ 4 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/RyanWeb31110/paraline) · 个人维护 · 中文 README

**自备 API key 的浏览器双语翻译与多语言写作扩展**

面向 Chrome/Edge 的开源扩展，将网页双语阅读、X (Twitter) 帖子与长文翻译、5 种风格的多语言写作、YouTube/Bilibili 双语字幕及内置 PDF 双语阅读器整合在一起。用户使用自己的 API key 或本地 Ollama，请求从浏览器直达所选 AI 端点，无后端服务器、无账号、无遥测。支持 20+ 种语言、4 种双语显示模式、按场景路由模型与 LRU 本地缓存，可免 API key 时回退 Google Translate。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 网页/视频/PDF 双语翻译与 5 风格原生写作，支持 20+ 语言
- 原生协议直连 Gemini / Claude / OpenAI / DeepSeek / OpenRouter / Ollama，Base URL 自动探测协议
- 0 token 缓存回放、滚动预加载调度与 IndexedDB LRU 缓存
- 零后端、零遥测，API key 仅存于 chrome.storage.local

## 适用场景

- 阅读外文网页、X 长文与学术论文时获得双语对照
- 在 X/Reddit/Gmail 等平台用 5 种风格改写多语言帖子与邮件
- 观看 YouTube/Bilibili 视频时显示双语字幕
- 本地 Ollama 免订阅离线使用翻译功能

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: **Open-source, own-API-key AI bilingual translator & 5-style multilingual writer for Chrome & Edge.**
> L47: ### 1. Smart Web Bilingual Reading (`⌥T` / `Alt+T`)
> L70: - **Native Protocols**: Google Gemini (`generateContent` / `streamGenerateContent` with thought filtering), Anthrop

## 星数曲线

```mermaid
xychart-beta
    title "RyanWeb31110/paraline 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-18"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-10 3 → 2026-12-18 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `7613b9f9f159` · [字段定义](../../DATASET.md)*
