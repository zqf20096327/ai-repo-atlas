# knows-cloud/paperless-iq

⭐ 16 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/knows-cloud/paperless-iq) · 个人维护

**为 Paperless-NGX 加装 LLM 元数据标注与 RAG 文档问答**

连接已有 Paperless-NGX 实例的外挂服务：LLM 读取文档 OCR 文本生成结构化元数据建议（标题、标签、往来方、类型、日期、自定义字段），全部经审批队列人工确认后才写入；另提供基于 ChromaDB/Qdrant 的对话式检索 Discovery，带来源引用、会话压缩与长期记忆。支持 Ollama、Amazon Bedrock、Anthropic、OpenAI 四类后端，可完全离线运行（Ollama+本地向量库）。针对扫描件提供视觉模型两阶段转录分析，输出语言可独立配置，界面含英德法西意日六种语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OCR 文本→结构化元数据建议，审批队列批量通过/拒绝后才写入
- ChromaDB/Qdrant 混合检索（dense+sparse + Reciprocal Rank Fusion）与跨编码器重排
- 智能实体选择：向量相似度筛出相似文档作为 prompt 范例，收窄候选标签/往来方列表
- 四类 LLM 后端可在线切换，嵌入自动迁移，凭据 Fernet 加密

## 适用场景

- 为自托管的 Paperless-NGX 档案自动生成标题、标签等元数据
- 用自然语言提问并在整份文档库中检索带引用的回答
- 对 OCR 失效的纯图像扫描件用视觉模型转录并分析
- 德语等非英语文档库的多语言元数据与检索

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: **Add LLM intelligence to your Paperless-NGX — self-hosted, privacy-first, and built for non-English archives.**
> L5: Paperless IQ connects to your existing Paperless-NGX instance and gives it a brain: an LLM reads every document, sug
> L103: |Provider|Completions|Embeddings|

## 星数曲线

```mermaid
xychart-beta
    title "knows-cloud/paperless-iq 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-30 16 → 2026-12-29 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `bfb426f92b5a` · [字段定义](../../DATASET.md)*
