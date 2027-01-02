# vailsen/paperless-brain

⭐ 55 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/vailsen/paperless-brain) · [官网](https://github.com/vailsen/paperless-brain#quick-start-docker) · 个人维护

**给 Paperless-ngx 文档库加 AI 问答与语义检索的自托管应用**

面向 Paperless-ngx 归档的自托管应用：用语言模型阅读文档（含图表与图纸），以聊天方式回答问题并标注页码出处；金额、日期与引用号由代码核对而非模型。文档经 Docling 混合读取后嵌入为向量（multilingual-e5）供语义检索；支持本地（Ollama）或云 LLM 端点、agent 工具调用、长期记忆、收件箱字段建议、备忘录与主动提醒。依赖 Paperless-ngx 与一个支持视觉输入的模型；以 Docker 镜像分发，MIT 许可。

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

- 回答中的数字与引用由代码核对源文档，并跳转标记页面
- Docling 混合读取：文本走 OCR，视觉模型只处理需要的页面
- 本地或云端 LLM 均可，Ollama 实测可用；GPU 休眠可用 wol-llm-proxy 唤醒
- 文档收件箱建议字段、notes/memory/语音备忘统一存于 Markdown vault

## 适用场景

- 在个人归档中用自然语言查找文档细节并核对出处
- 新扫描件自动建议 correspondent、类型、标签等字段
- 在消费级 GPU 上本地跑模型管理家庭文档库

## 场景标签

`文档问答` `RAG` `语义搜索` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L34: Ask in plain language. The assistant searches, reads and cross-references your
> L148: |An LLM endpoint for chat|Anthropic- or OpenAI-compatible; added per user in Settings|

## 星数曲线

```mermaid
xychart-beta
    title "vailsen/paperless-brain 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 30 --> 55
    line [32, 33, 34, 41, 49, 53, 53]
```

2026-12-04 32 → 2027-01-02 53（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c78bae9fd5ed` · [字段定义](../../DATASET.md)*
