# Gunnarguy/OpenIntelligence

⭐ 36 · Swift · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Gunnarguy/OpenIntelligence) · [官网](https://apps.apple.com/app/apple-store/id6756559175?pt=127101782&ct=GitHub_Repo&mt=8) · 个人维护

**iOS/macOS 本地文档问答应用，答案附带出处引用**

面向 iPhone、iPad 与 Mac 的文档智能应用：导入 PDF、Office 文件、扫描件、录音或纯文本，建立可搜索的本地资料库并对文档提问，答案引用来源段落且注明页码。核心机制是混合检索（Granite 嵌入 + SQLite FTS5/BM25 + Granite 重排序，经 Core ML 在设备上运行）与三档回答模式（Standard/Deep Think/Maximum），回答由 Apple 端侧模型生成，或经用户批准后走 Private Cloud Compute。需要能运行 Apple Intelligence 的设备（iOS/iPadOS/macOS 26+，PCC 需 27），离线可完成导入、搜索与端侧回答；MIT 开源，App Store 免费下载含付费方案，README 承认 QASPER 问答集上表现较弱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：Granite 嵌入 + BM25（SQLite FTS5）+ Granite 重排序，经 Core ML 端侧运行
- 答案带出处引用（页码与得分），无依据时声明无法回答并标注 Unverified
- 三档回答模式：Standard 九道校验、Deep Think 多轮推理、Maximum 最多 50 次推理会话
- 完全离线运行，PCC 路径需逐次询问用户且可查看发送内容

## 适用场景

- 对个人 PDF、扫描件、医疗或法律文档离线提问并核验出处
- 在多文档资料库中做跨文档的深度问答
- 通过 Siri/快捷指令/Spotlight 调用文档问答

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L17: OpenIntelligence is a research librarian for the documents you own. You import PDFs, Office files, scans, code,
> L24: ranking what it found and checking the answer. It works in airplane mode. Apple's on-device model writes the
> L52: |**Searches with**|IBM's Granite embedding small English R2 for meaning and SQLite FTS5 (BM25) for exact words, the

## 星数曲线

```mermaid
xychart-beta
    title "Gunnarguy/OpenIntelligence 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-12-04", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-20"]
    y-axis "stars" 28 --> 37
    line [30, 29, 34, 35, 36, 36]
```

2026-11-21 30 → 2026-12-20 36（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `de239e3823b5` · [字段定义](../../DATASET.md)*
