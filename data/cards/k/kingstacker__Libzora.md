# kingstacker/Libzora

⭐ 98 · C# · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/kingstacker/Libzora) · [官网](https://libzora.stacker.beauty/) · 个人维护 · 中文 README

**跨平台墨水屏/Kindle 书籍管理与阅读桌面软件**

基于 Avalonia 构建的桌面应用，覆盖本地书库（EPUB/PDF/MOBI/AZW3/TXT 导入与元数据管理）、应用内阅读与批注、TXT 自动转 EPUB、PDF 分页与批注、USB/MTP 设备检测与 Kindle 传输、字体与词典管理、剪藏导入。AI 部分为图书助手：提问、章节总结、选段解释，通过 DeepSeek、OpenAI 或兼容端点调用。跨设备同步依赖用户自备 S3/WebDAV 或 iCloud；格式转换需另行安装 Calibre。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地书库支持 TXT 编码与章节标题自动识别并转 EPUB，无需 Calibre
- Kindle 设备 USB/WPD/MTP 检测、书籍传输、字体词典管理与 My Clippings.txt 导入
- AI 助手基于本地相关摘录回答书籍问题、总结章节、解释选段
- 加密备份与自备 S3/WebDAV/iCloud 跨设备同步

## 适用场景

- 统一管理 EPUB/PDF/MOBI 等格式书籍并向 Kindle 传输
- 在桌面端阅读并做批注、书签与进度同步
- 通过 AI 助手提问和总结正在阅读的书
- 用自己的 S3/WebDAV 在多设备间同步书库与阅读记录

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L9: Libzora is a quiet, cross-platform ebook and Kindle manager built with Avalonia. It combines a local library, readin
> L30: - **AI assistant** — Ask questions about the current book, summarize chapters, explain selections, and choose from 

## 星数曲线

```mermaid
xychart-beta
    title "kingstacker/Libzora 星数(近 7 点)"
    x-axis ["2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-26", "2026-11-29", "2026-12-01"]
    y-axis "stars" 89 --> 100
    line [90, 94, 95, 96, 99, 98, 98]
```

2026-11-13 90 → 2026-12-01 98（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `8ee66ade475c` · [字段定义](../../DATASET.md)*
