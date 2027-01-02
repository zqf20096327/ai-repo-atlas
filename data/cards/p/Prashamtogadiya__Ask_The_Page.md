# Prashamtogadiya/Ask_The_Page

⭐ 3 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Prashamtogadiya/Ask_The_Page) · 个人维护

**Chrome 侧边栏：就当前页面提问并给出带引用出处的答案**

由 Chrome 扩展侧边栏与 Python 后端（FastAPI + LangGraph）组成，读取文章、PDF、YouTube 字幕、代码仓库和聊天记录，答案以可点击引用标注出处，页面无答案时可联网搜索并标记来源。检索采用 BM25+向量混合与 Jina 重排；第二模型对答案做忠实性校验；含提示注入防御、SSRF 防护与隐私控制。运行在本机、使用用户自有 API key，针对免费额度做了缓存与降级设计；后端可用 docker compose 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个事实句带 [cN] 引用，点击可定位到页面/PDF/视频时刻
- 混合检索（BM25+向量+RRF）后接 Jina 重排
- 第二模型校验答案，无出处的首次答案触发扩大检索重试
- 自备 API key（Groq/Gemini/OpenRouter/OpenAI/Anthropic 等），仅存于扩展

## 适用场景

- 阅读长文或 PDF 时就地提问并核对引用出处
- 在 GitHub/GitLab 仓库页按 file:lines 追问代码
- 分析 WhatsApp/Slack/Telegram 等聊天记录中的发言与决策
- 页面无答案时联网搜索并区分来源

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: **Ask questions about the web page you're reading, and get answers that cite the page.** A Chrome side
> L4: panel backed by a Python agent (FastAPI + LangGraph). It reads articles, PDFs, YouTube transcripts, code
> L26: |**Your own keys and models**|Paste your own keys in the panel (Groq, Gemini, OpenRouter, OpenAI, Anthropic, Jina, 

## 星数曲线

```mermaid
xychart-beta
    title "Prashamtogadiya/Ask_The_Page 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `792f367b7569` · [字段定义](../../DATASET.md)*
