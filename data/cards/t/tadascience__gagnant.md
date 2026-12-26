# tadascience/gagnant

⭐ 11 · R · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/tadascience/gagnant) · [官网](https://tada.science/gagnant/) · 组织维护

**Mistral AI API 的非官方 R 客户端：OCR、对话、转录等**

面向 R 用户的 Mistral AI API 非官方客户端包，与 Mistral AI 无隶属关系。提供文档 OCR 读取、带页码引用的对话补全、JSON schema 结构化抽取、R 函数工具调用、批处理请求、音频转录与语音合成、文档库/搜索索引、embeddings 与 workflow 等封装，结果为普通 R 对象。需配置 MISTRAL_API_KEY 环境变量；可选设置 MISTRAL_REGION 指定欧盟或美国数据处理区域。开发版通过 pak 从 GitHub 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ocr() 读取文件或 URL 文档并转为 tibble，可追溯页码
- chat_complete() 支持流式输出与 JSON schema 结构化输出
- transcribe() 音频转录（diarize 区分说话人）与 speak() 语音合成
- batch_ocr() 批处理请求，R 无需保持运行

## 适用场景

- 在 R 中对扫描 PDF 做 OCR 并就内容提问
- 批量提交大量 Mistral API 请求以降低费用
- 把文本转为 embeddings 或建立文档搜索索引
- 转录访谈录音并按说话人分段

## 场景标签

`语音合成` `OCR` · 领域:内容生成

## 证据(README 行号)

> L5: gagnant is an **unofficial** R client for the [Mistral AI
> L9: Use Mistral from R: read documents, chat, search, transcribe, and send

## 星数曲线

```mermaid
xychart-beta
    title "tadascience/gagnant 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-24 11 → 2026-12-26 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0da1cc73c371` · [字段定义](../../DATASET.md)*
