# yuzeguitarist/Deck

⭐ 1,561 · Swift · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/yuzeguitarist/Deck) · [官网](https://deckclip.app) · 个人维护 · 中文 README

**macOS 隐私优先的原生剪贴板管理器，内置 AI 语义搜索**

面向 macOS 14+ 用户的剪贴板管理器：记录文本、图片、文件、颜色、链接与富文本，支持关键词/正则/类型搜索，基于系统 NLEmbedding 在本机做语义搜索。自动化方面提供条件触发的 Smart Rules（含 JavaScript 插件）、后台 Vision 框架多语言 OCR、光标处上下文建议助手与模板库。隐私上数据默认本地存储，支持 Touch ID/Face ID 解锁、银行卡号等敏感内容跳过捕获；另提供 LAN 加密共享、队列粘贴、CLI 桥接与从同类工具导入历史。以 brew cask 或 dmg 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 NLEmbedding 的本机语义搜索，无需上传数据
- Vision 框架后台 OCR 自动提取图片文字
- Smart Rules 自动化工作流，支持 JavaScript 插件
- LAN 共享采用 AES-GCM 加密与 TOTP 验证

## 适用场景

- 集中搜索和复用我复制过的文本、图片与文件
- 把剪贴板内容按模板快速粘贴到工作应用
- 在多台 Mac 之间局域网共享剪贴板
- 从 VS Code/Xcode 复制代码时自动带上文件路径和行号

## 场景标签

`工作流自动化` `语义搜索` `OCR` · 领域:效率与自动化

## 证据(README 行号)

> L2:  The modern, native, privacy-first clipboard manager for macOS.
> L27: - Search by keyword, regex, or type — with on-device **semantic search** powered by NLEmbedding.
> L36: - **OCR** — automatically extracts text from images in the background (Vision framework, multi-language).

## 星数曲线

```mermaid
xychart-beta
    title "yuzeguitarist/Deck 星数(近 9 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 1541 --> 1562
    line [1543, 1542, 1544, 1550, 1553, 1555, 1560, 1561, 1561]
```

2026-12-12 1,543 → 2026-12-21 1,561（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1f0f9e6eeed9` · [字段定义](../../DATASET.md)*
