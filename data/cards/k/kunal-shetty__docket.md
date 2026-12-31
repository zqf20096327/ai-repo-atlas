# kunal-shetty/docket

⭐ 3 · TypeScript · 推送 2026-12-06 · [GitHub](https://github.com/kunal-shetty/docket) · [官网](https://docket-nova.vercel.app) · 个人维护

**面向文档阅读与代码调试的像素风 AI 工作台，回答带逐字引用**

基于 Next.js/React 的 Web 应用，含 Android 应用与 WhatsApp bot 两种形态，通过 Groq API 驱动。文档问答模式上传 PDF/DOCX/文本/链接后，服务端逐字校验每条答案中的引文（最多 6 条），校验失败即返回拒答；长文档用 BM25 分块检索，支持最多 5 份文档、流式输出、OCR、语音提问、19 种回答语言与闪卡/测验学习集。代码修复模式支持 12 种语言的逐行问题定位与完整修正代码输出。内置提示注入过滤、请求围栏与金丝雀标记等防护，API 路由按 IP 限流。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 服务端逐字校验引文，不匹配即替换为拒答
- BM25 长文档分块检索与多文档问答（最多 5 份）
- 扫描件/照片 OCR 与 Groq Whisper 语音提问
- 提示注入防护：字符清洗、密码学围栏、金丝雀泄漏检测

## 适用场景

- 对 PDF/扫描文档提问并获得可点击跳转的原文引用
- 把课程资料生成闪卡、测验和关键事实表
- 粘贴报错代码获取逐行问题解释与完整修正版
- 通过 WhatsApp 与机器人对话问答文档

## 场景标签

`文档问答` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L3: **A pixel-art AI workspace on Groq with two focused modes: strictly grounded document Q&A with verified word-for-wor
> L26: - **Server-Verified Quotes:** Every answer must include exact word-for-word quotes (up to 6). The server normalizes
> L109: |`GROQ_API_KEY`|**Yes**|Groq API key that answers every request|

## 星数曲线

```mermaid
xychart-beta
    title "kunal-shetty/docket 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f6ba9698d689` · [字段定义](../../DATASET.md)*
