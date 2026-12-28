# ahpxex/read-aware

⭐ 558 · TypeScript · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/ahpxex/read-aware) · [官网](https://readaware.app/) · 组织维护

**开源电子书阅读器：内置阅读 Agent 与插件系统的多平台 Calibre 替代**

面向 macOS、Windows、Linux、Android、iOS 的免费开源阅读应用，读取 EPUB、MOBI、AZW3、FB2、PDF、DOCX、CBZ/CBR 等格式，支持逐句阅读、标注、词汇收藏与阅读统计。核心机制为一个可调用工具的阅读 Agent，围绕书籍、段落、笔记与对话构建持续记忆，配合沙箱化插件市场（TTS、主题、词典、RSS、WebDAV 同步等）。数据本地优先，跨设备同步采用端到端加密，可经官方 relay 或自建 WebDAV。AI 推理为可选，无 AI 时阅读功能完整可用；发布物经 GitHub Releases 分发，iOS 走 TestFlight。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Agent 编排检索、上下文组装、工具调用与记忆更新
- 支持 EPUB/MOBI/AZW3/FB2/PDF/CBZ 等 13 种格式且无需格式转换
- 导入 Calibre metadata.db 及 Kindle/KOReader/Kobo 标注
- 端到端加密同步，支持 ReadAware relay 或自建 WebDAV

## 适用场景

- 把散落的电子书与 Calibre 库迁移到一个跨设备阅读应用
- 阅读中随时向 AI 提问生词与陌生段落并积累长期记忆
- 通过插件扩展 TTS 朗读、词典、RSS 阅读等能力
- 在自有 WebDAV 服务器上加密同步书籍与笔记

## 场景标签

 · 领域:阅读/知识管理

## 证据(README 行号)

> L5:  A modern Calibre, an elegant ebook reader, and an extensible reading agent
> L6:  with memory. It opens EPUB, MOBI, AZW3, FB2, PDF, and more, and works fully
> L7:  offline, with or without AI.
> L114: ReadAware uses one agent to orchestrate retrieval, context assembly, tool use,

## 星数曲线

```mermaid
xychart-beta
    title "ahpxex/read-aware 星数(近 21 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 522 --> 561
    line [525, 528, 530, 528, 529, 530, 532, 537, 539, 541, 540, 542, 543, 545, 549, 550, 551, 552, 553, 555, 558]
```

2026-11-29 525 → 2026-12-28 558（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `215394201067` · [字段定义](../../DATASET.md)*
