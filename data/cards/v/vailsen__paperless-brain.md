# vailsen/paperless-brain

⭐ 53 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/vailsen/paperless-brain) · [官网](https://github.com/vailsen/paperless-brain#quick-start-docker) · 个人维护

**给 Paperless-ngx 用户让文档档案可对话的本地优先 AI 应用**

围绕 Paperless-ngx 档案构建的自托管应用：用视觉 LLM 逐页读取文档生成摘要、表格、期限与动作，存为 JSON sidecar 与 ChromaDB 嵌入；提供带引用编号的对话（点击可打开 PDF 对应页并高亮）、长期记忆的 Markdown 存储、笔记库、语音备忘录、专家角色、深度研究与文档生成。模型按用户在设置中添加，支持 Anthropic 与 OpenAI 兼容两种后端；首次启动需下载约 2.2 GB 嵌入模型；依赖一个 Paperless-ngx 实例与超级用户 API token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 视觉 LLM 逐页摄取：摘要、表格、期限与动作按文档类型提取
- 每个回答带引用编号，点击打开源页面并高亮，无法匹配时不标注
- 模型注册表按用户配置，支持本地运行时与云网关，无硬编码 provider
- 可选功能：OCR 回写、AI 文档命名、主动提醒（端到端加密推送）

## 适用场景

- 对家庭文档档案提问并核验答案出处
- 从证书/合同中提取表格、截止期限并获提醒
- 手机 PWA 上聊天与查阅档案、整理 Markdown 笔记

## 场景标签

`文档问答` `知识库管理` `文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L29: - **Chat with your archive** — an agentic tool loop that searches, reads,
> L35: - **Vision-LLM ingestion** — every page rendered and read by a vision model:
> L144: Models are added **per user** in *Settings > AI Models* — base URL, API key,

## 星数曲线

```mermaid
xychart-beta
    title "vailsen/paperless-brain 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 30 --> 55
    line [32, 33, 34, 41, 49, 53]
```

2026-12-03 32 → 2027-01-01 53（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ceac24a99ff3` · [字段定义](../../DATASET.md)*
