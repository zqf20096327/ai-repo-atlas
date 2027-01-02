# ahpxex/read-aware

⭐ 561 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/ahpxex/read-aware) · [官网](https://readaware.app/) · 个人维护 · 中文 README

**面向读者的跨平台电子书阅读器，带可扩展阅读 agent 与记忆**

跨 macOS、Windows、Linux、Android、iOS 的开源阅读器，支持 EPUB/MOBI/AZW3/PDF/DOCX/漫画等十余种格式的统一阅读、批注与进度模型，可导入 Calibre 库并迁移 Kindle/KOReader/Kobo 批注。核心机制为单一 agent 编排检索、上下文组装、工具调用与记忆更新；检索基于 SQLite FTS 与范围/时近/重要性信号，不依赖向量数据库。数据本地优先，跨设备同步经端到端加密，可用官方 relay 或自建 WebDAV。AI 推理可选，离线亦可完整使用阅读功能。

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

- 单一 agent 编排检索、上下文组装、工具调用与记忆更新
- 十余种电子书与漫画格式共享同一阅读/批注/进度模型，无需格式转换
- 沙盒化插件市场：TTS、词典、主题、RSS、同步与 agent 工具扩展
- 端到端加密同步：官方 relay 或自有 WebDAV，本地优先可离线

## 适用场景

- 在一个应用里管理 Calibre 书库并跨手机/平板/电脑接续阅读
- 阅读中对生僻段落直接向 AI 提问或查词
- 通过 WebDAV 自建服务器保存加密的书籍与笔记
- 积累生词与批注并转化为复习材料

## 场景标签

`知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L6:  with memory. It opens EPUB, MOBI, AZW3, FB2, PDF, and more, and works fully
> L59: Most apps bolt AI onto a sidebar. ReadAware is built the other way around: one
> L109: AI inference is separate from sync encryption: relevant reading context is sent

## 星数曲线

```mermaid
xychart-beta
    title "ahpxex/read-aware 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 525 --> 564
    line [528, 529, 530, 532, 537, 539, 541, 540, 542, 543, 545, 549, 550, 551, 552, 553, 555, 558, 559, 560, 561, 561]
```

2026-12-04 528 → 2027-01-02 561（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3370df6bf409` · [字段定义](../../DATASET.md)*
