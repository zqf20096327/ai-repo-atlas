# vailsen/paperless-brain

⭐ 33 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/vailsen/paperless-brain) · [官网](https://github.com/vailsen/paperless-brain#quick-start-docker) · 个人维护

**给 Paperless-ngx 档案库加上可对话的 AI 阅读层**

以 Paperless-ngx 为文档存储与权限来源的伴生应用：同步时逐页渲染文档交给视觉 LLM 读取，生成摘要、表格、期限与动作，写入 JSON sidecar 与 ChromaDB 嵌入（multilingual-e5）。提供带引用编号的档案聊天、深度研究、Markdown 笔记库、语音备忘、OCR 回写、文档生成与主动提醒等功能。依赖一个视觉模型与一个聊天 LLM 端点；首启需下载约 2.2 GB 嵌入模型。个人 homelab 项目，MIT 许可，非全职维护。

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

- 逐页视觉 LLM 摄取：摘要、表格、期限按文档类型提取
- 聊天回答带引用编号，一键定位 PDF 原文页并高亮段落
- 模型注册表按用户配置，支持 anthropic/openai 兼容两种后端与自定义 base URL
- 可安装 PWA，支持手机与桌面，英语/德语界面

## 适用场景

- 用自然语言检索和问答自己的 Paperless-ngx 文档档案
- 从合同、证书中自动提取取消期限与付款义务并在仪表板跟踪
- 扫描件经视觉模型读取后将文本回写以修复全文搜索
- 在手机上通过 PWA 查阅档案、编辑笔记并接收推送提醒

## 场景标签

`OCR` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L25: Paperless-ngx stores and organizes your documents. PaperlessBrain reads them —
> L29: - **Chat with your archive** — an agentic tool loop that searches, reads,
> L139: Models are added **per user** in *Settings > AI Models* — base URL, API key,

## 星数曲线

```mermaid
xychart-beta
    title "vailsen/paperless-brain 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-28", "2026-12-13", "2026-12-18"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-19 31 → 2026-12-18 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `e40d07a7ca73` · [字段定义](../../DATASET.md)*
