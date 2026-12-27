# ahpxex/read-aware

⭐ 555 · TypeScript · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/ahpxex/read-aware) · [官网](https://readaware.app/) · 个人维护

**带自演化阅读 Agent 的开源电子书阅读器，跨平台离线可用**

面向 macOS、Windows、Linux、Android、iOS 的免费开源电子书阅读器，支持 EPUB/MOBI/AZW3/FB2/PDF/DOCX/漫画等格式，逐句阅读、标注、生词收藏与阅读统计均离线可用。内置单个 Agent 负责检索、上下文组装、工具调用与记忆更新，可就页面内容对话问答；沙箱插件系统从内部扩展阅读器与 Agent 能力。同步经端到端加密，走官方 relay 或自建 WebDAV。本地数据以 SQLite 事件日志为源，检索用 SQLite FTS 而非向量库。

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

- 单 Agent 编排检索、上下文组装、工具使用与记忆更新
- 支持 12+ 种图书与漫画格式，统一阅读/标注/进度模型
- 端到端加密同步，可选 ReadAware relay 或自建 WebDAV
- 沙箱化插件市场：TTS 语音、词典、RSS、主题、Agent 工具

## 适用场景

- 在一个阅读器里管理 Calibre/Kindle/KOReader 的既有书库与标注
- 阅读时针对段落向 AI 提问或查词而不离开书本
- 多设备间端到端加密同步书籍进度、笔记与阅读记忆
- 通过插件扩展朗读、词典、RSS 等阅读功能

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L23: ReadAware is a free and open-source reader for macOS, Windows, Linux, Android,
> L24: and iOS. At its center is a single agent that can use tools, answer questions
> L59: Most apps bolt AI onto a sidebar. ReadAware is built the other way around: one
> L107: ReadAware remains local-first: reading and writing notes work offline, changes

## 星数曲线

```mermaid
xychart-beta
    title "ahpxex/read-aware 星数(近 21 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 522 --> 558
    line [525, 528, 530, 528, 529, 530, 532, 537, 539, 541, 540, 542, 543, 545, 549, 550, 551, 552, 553, 555, 555]
```

2026-11-28 525 → 2026-12-27 555（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `52349ab4d079` · [字段定义](../../DATASET.md)*
