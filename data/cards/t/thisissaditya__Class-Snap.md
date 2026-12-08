# thisissaditya/Class-Snap

⭐ 5 · Dart · 推送 2026-12-05 · [GitHub](https://github.com/thisissaditya/Class-Snap) · 个人维护

**给学生的离线课件库与端上 RAG 学习助手**

Flutter 构建的 Android/iOS/Web 应用：拍照或导入课件照片，经 ML Kit OCR 索引进 SQLite（FTS5，缺失时回退 LIKE）实现离线搜索；笔记与 PDF 经纯 Dart BM25 检索生成分段引用，无依据问题由确定性 No-Answer Gate 拒答，可选 BYOK 密钥（Gemini/Groq/本地 Ollama）合成答案。另含语音笔记、主动回忆闪卡、课表提醒、导出 PDF 与加固 ZIP 备份。数据全部留在本地，无分析 SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端上 BM25 RAG 引擎，带分段引用与确定性 No-Answer Gate
- ML Kit 后台 OCR 索引，FTS5 与 LIKE 自动回退
- BYOK 密钥存于 Keystore/Keychain，不进入 ZIP 备份
- 加固 ZIP 备份：防 Zip-Slip/Zip-Bomb、清单与外键校验

## 适用场景

- 把课堂幻灯片拍下来离线检索复习
- 基于自己的笔记向 AI 提问并获得带引用的回答
- 考前用主动回忆闪卡过一遍学科内容
- 把笔记和课件导出 PDF 或 ZIP 在设备间迁移

## 场景标签

`知识库管理` `RAG` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L3: **Offline-first lecture slide vault, voice-context recorder, and grounded on-device RAG study assistant for Android,
> L73:  - Retrieves top passages locally with BM25 scoring (`RagEngine`), displays verifiable passage citations, rejects u
> L86: |**Local RAG Engine**|Pure-Dart BM25 + overlapping chunker (`RagEngine`)|Strictly subject-scoped passage retrieval 

## 星数曲线

```mermaid
xychart-beta
    title "thisissaditya/Class-Snap 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-08"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-06 5 → 2026-12-08 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `cb5484ae7144` · [字段定义](../../DATASET.md)*
