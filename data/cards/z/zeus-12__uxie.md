# zeus-12/uxie

⭐ 197 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/zeus-12/uxie) · [官网](https://uxie.vercel.app) · 个人维护

**面向学习者的 PDF 阅读器：批注笔记、RAG 问答、AI 抽认卡与 OCR**

同一代码库提供两个应用形态：托管的 Next.js Web 版（Pinecone 向量库、Liveblocks 协作、NextAuth 登录、按免费/Pro 限额）和本地优先的 Electron 桌面版（SQLite + sqlite-vec、on-device 嵌入模型、单用户无账户，macOS arm64）。功能包括 PDF 高亮批注并回链笔记页码、AI 自动补全与润色的块状笔记、基于 RAG 的 PDF 问答（桌面版带 tool-calling）、AI 评估答案的闪卡、逐句高亮的 TTS、生物阅读/RSVP 等阅读模式与英文 OCR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 桌面版文档与推理均不出本机：sqlite-vec 本地向量库 + transformers.js 本地嵌入
- PDF 问答采用 RAG，桌面版支持 tool-calling
- 闪卡带 AI 答案评估，TTS 逐句高亮（本地模型或浏览器）
- 高亮批注与笔记双向链接，点击跳转页码

## 适用场景

- 学习时对 PDF 做批注、笔记与提问
- 从文档生成闪卡并让 AI 评估我的作答
- 在本地离线环境下阅读文档并使用 TTS
- 用生物阅读/RSVP 模式提高阅读效率

## 场景标签

`文档问答` `语音合成` `OCR` · 领域:内容生成

## 证据(README 行号)

> L5: PDF reader designed to revolutionise your learning experience — annotate, take notes,
> L39: - Summarise and ask questions about a PDF (RAG, with tool-calling on desktop)
> L40: - Flashcards with AI evaluation of your answers

## 星数曲线

```mermaid
xychart-beta
    title "zeus-12/uxie 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-06", "2026-12-18", "2026-12-24"]
    y-axis "stars" 195 --> 198
    line [197, 196, 197, 197]
```

2026-11-25 197 → 2026-12-24 197（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `d1cb4d73a014` · [字段定义](../../DATASET.md)*
