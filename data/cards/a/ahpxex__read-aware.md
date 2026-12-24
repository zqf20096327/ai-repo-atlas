# ahpxex/read-aware

⭐ 553 · TypeScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/ahpxex/read-aware) · [官网](https://readaware.app/) · 个人维护

**面向读者的多格式电子书阅读器，内置可自演化的阅读 agent**

跨 macOS、Windows、Linux、Android、iOS 的开源电子书阅读器，支持 EPUB、MOBI、AZW3、PDF、CBZ/CBR 等格式，提供逐句阅读、标注、词汇收藏与阅读统计。核心是单个本地 agent：调用工具、结合上下文回答问题、跨书籍与笔记构建记忆；沙箱化插件系统可同时扩展阅读器与 agent 的工具。同步经端到端加密，可选 ReadAware relay 或自有 WebDAV。检索基于 SQLite FTS 而非向量数据库，阅读与笔记可完全离线使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 agent 编排检索、上下文组装、工具调用与记忆更新
- 支持 EPUB/MOBI/AZW3/FB2/PDF/DOCX/CBZ 等多格式，可导入 Calibre metadata.db 与 Kindle/KOReader/Kobo 标注
- 沙箱化插件市场：TTS 语音、词典、主题、RSS、WebDAV 同步等
- 端到端加密跨设备同步，本地优先、离线可用

## 适用场景

- 在一个应用里管理多格式电子书并跨设备同步进度与标注
- 阅读中就生词或段落向 AI 提问并积累可复习的词汇
- 通过插件扩展 TTS 朗读、词典、RSS 订阅等能力
- 导入现有 Calibre 书库迁移阅读数据

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L24: and iOS. At its center is a single agent that can use tools, answer questions
> L33: - **Ask from the page.** Chat with AI about an unfamiliar passage, follow an
> L114: ReadAware uses one agent to orchestrate retrieval, context assembly, tool use,

## 星数曲线

```mermaid
xychart-beta
    title "ahpxex/read-aware 星数(近 20 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 517 --> 555
    line [520, 524, 525, 528, 530, 528, 529, 530, 532, 537, 539, 541, 540, 542, 543, 545, 549, 550, 551, 552]
```

2026-11-25 520 → 2026-12-24 552（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e7b9a016be8d` · [字段定义](../../DATASET.md)*
