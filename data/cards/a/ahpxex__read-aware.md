# ahpxex/read-aware

⭐ 560 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/ahpxex/read-aware) · [官网](https://readaware.app/) · 组织维护 · 中文 README

**面向读者的多端电子书阅读器，内置带记忆的阅读 agent**

跨 macOS/Windows/Linux/Android/iOS 的开源电子书阅读与管理应用，支持 EPUB、MOBI、PDF、漫画等十余种格式，无格式转换统一阅读与批注模型，可导入 Calibre 书库并迁移 Kindle/KOReader/Kobo 批注。核心是一个可调用工具、按上下文回答、跨书构建长期记忆的阅读 agent，配沙箱插件系统扩展 TTS、词典、主题等；同步采用设备端加密，走官方 relay 或自建 WebDAV；本地优先可完全离线使用，AI 推理为可选项。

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
- 支持 12+ 阅读格式与 Calibre metadata.db 整库导入
- 设备端加密的端到端同步（官方 relay 或自建 WebDAV）
- 沙箱插件市场：词典、TTS、主题、RSS、新 agent 工具

## 适用场景

- 统一管理 EPUB/PDF/漫画等多格式书库与阅读进度
- 阅读中就生僻段落向 AI 提问而不离开当前书页
- 把 Kindle/KOReader 上的批注迁移过来继续阅读
- 用自己的 WebDAV 存储加密同步多设备数据

## 场景标签

 · 领域:阅读/知识管理

## 证据(README 行号)

> L5:  A modern Calibre, an elegant ebook reader, and an extensible reading agent
> L23: ReadAware is a free and open-source reader for macOS, Windows, Linux, Android,
> L33: - **Ask from the page.** Chat with AI about an unfamiliar passage, follow an

## 星数曲线

```mermaid
xychart-beta
    title "ahpxex/read-aware 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 525 --> 563
    line [528, 530, 528, 529, 530, 532, 537, 539, 541, 540, 542, 543, 545, 549, 550, 551, 552, 553, 555, 558, 559, 560]
```

2026-12-02 528 → 2026-12-31 560（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a2f65a3c0ab4` · [字段定义](../../DATASET.md)*
