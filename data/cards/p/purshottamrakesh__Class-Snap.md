# purshottamrakesh/Class-Snap

⭐ 6 · Dart · 推送 2026-12-13 · [GitHub](https://github.com/purshottamrakesh/Class-Snap) · 个人维护

**离线优先的课件库与端上 RAG 学习助手应用**

基于 Flutter 的跨平台（Android/iOS/Web）学习应用：相机拍摄课件、ML Kit 离线 OCR 索引文本、SQLite+FTS5/LIKE 检索、主动回忆复习卡片、语音笔记、Notes-to-PDF 导出与加固 .zip 备份。内置本地 BM25 RAG 引擎，按科目范围检索并输出可验证引用，无支撑答案时触发 No-Answer Gate；可选用户自带 Gemini/Groq/Ollama 密钥合成答案。数据全部留在设备端，无内建分析或云后端。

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

- 本地 BM25 检索 RAG 引擎，带引用与确定性 No-Answer Gate
- ML Kit 离线 OCR 索引，SQLite FTS5 搜索及 LIKE 回退
- BYOK 可选接入 Gemini/Groq/本地 Ollama，密钥存 Keystore/Keychain
- Notes-to-PDF 导出与防 Zip-Slip/Zip-Bomb 的 .zip 备份恢复

## 适用场景

- 把课堂课件拍照存档并离线搜索内容
- 针对自己的笔记和课件提问并获得带引用的回答
- 考试复习时用主动回忆卡片过一遍知识点
- 导出学习包 PDF 或在多设备间备份/恢复笔记库

## 场景标签

`知识库管理` `RAG` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L3: **Offline-first lecture slide vault, voice-context recorder, and grounded on-device RAG study assistant for Android,
> L74:  - Retrieves top passages locally with BM25 scoring (`RagEngine`), displays verifiable passage citations, rejects u

## 星数曲线

```mermaid
xychart-beta
    title "purshottamrakesh/Class-Snap 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-12 5 → 2026-12-14 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `99a1bdf082db` · [字段定义](../../DATASET.md)*
