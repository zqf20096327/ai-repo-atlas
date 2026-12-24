# MohammadAliUstad/Quill

⭐ 29 · Kotlin · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/MohammadAliUstad/Quill) · 个人维护

**Android EPUB 阅读器，内置随读进度防剧透的 AI 伴读**

基于 Kotlin、Jetpack Compose 与 Readium SDK 的 Android EPUB 阅读应用，内置 AI 伴读 Aira：书籍在手机端用 BAAI/bge-small-en-v1.5（ONNX Runtime）建立分块索引，检索采用语义向量 + FTS4 关键词混合搜索与 RRF 融合，生成由 Firebase Cloud Functions 调用 Gemini 模型完成。检索上限锁定当前章节以防剧透。提供十种语言、访客模式、云同步与备份；Aira 免费版每日 5 次查询，Pro 版经 Google Play Billing 订阅提升至 50 次。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端侧检索 + 云端生成的混合架构（ONNX 嵌入、RRF 融合）
- 防剧透机制：检索限制在已读章节内
- 选中文本快捷操作：释义、解释、角色查询、场景绘画
- 六种环境音、阅读提醒与习惯洞察面板

## 适用场景

- 阅读英文经典 EPUB 时向 AI 提问并解释难懂段落
- 追踪书中角色关系而不被剧透
- 将描写段落转为插画并回跳原文
- 跨设备同步书库与阅读进度

## 场景标签

`RAG` `文档问答` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L12: Quill reimagines what a reading app can be. It pairs a carefully crafted EPUB reader with **Aira**, an AI reading c
> L159: Aira combines **on-device retrieval** with **server-side generation**. Your book is indexed on the phone; only the
> L166: 2. Each chunk is embedded with **BAAI/bge-small-en-v1.5**, running locally through **ONNX Runtime**.

## 星数曲线

```mermaid
xychart-beta
    title "MohammadAliUstad/Quill 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-12", "2026-12-17", "2026-12-23", "2026-12-24"]
    y-axis "stars" 21 --> 30
    line [22, 23, 24, 25, 26, 27, 28, 29, 29]
```

2026-11-25 22 → 2026-12-24 29（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `fee45002e1f6` · [字段定义](../../DATASET.md)*
