# yuzeguitarist/Deck

⭐ 1,561 · Swift · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/yuzeguitarist/Deck) · [官网](https://deckclip.app) · 个人维护 · 中文 README

**macOS 本地优先剪贴板管理器，含搜索与智能规则**

面向 macOS 14+ 用户的剪贴板管理器：记录文本、图片、文件、链接等类型，支持关键词/正则/语义搜索（NLEmbedding 本地向量）、Smart Rules 自动化工作流、OCR 文字提取、模板粘贴、IDE 源码锚点跳转。隐私机制包括本地存储、Touch ID/Face ID 解锁、银行卡号检测跳过捕获、共享屏幕时隐藏面板。支持局域网 AES-GCM 加密同步与队列连续粘贴。通过 Homebrew 或 dmg 安装，源码可见但许可限制非自用构建。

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

- 本地语义搜索（NLEmbedding）与正则/类型过滤
- 后台 OCR 提取图片文字（Vision 框架，多语言）
- Smart Rules 条件工作流与 JavaScript 脚本插件
- 局域网 AES-GCM 加密分享与 TOTP 校验

## 适用场景

- 管理并搜索 macOS 上的剪贴板历史记录
- 从剪贴板图片中自动提取文字
- 在局域网设备间加密同步剪贴板内容
- 通过 Smart Rules 自动化剪贴板处理流程

## 场景标签

 · 领域:桌面效率/剪贴板工具

## 证据(README 行号)

> L2:  The modern, native, privacy-first clipboard manager for macOS.
> L17:  macOS 14+ clipboard manager
> L27: - Search by keyword, regex, or type — with on-device **semantic search** powered by NLEmbedding.
> L36: - **OCR** — automatically extracts text from images in the background (Vision framework, multi-language).

## 星数曲线

```mermaid
xychart-beta
    title "yuzeguitarist/Deck 星数(近 9 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1541 --> 1562
    line [1543, 1542, 1544, 1550, 1553, 1555, 1560, 1561, 1561]
```

2026-12-12 1,543 → 2026-12-20 1,561（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `bdb30f24099b` · [字段定义](../../DATASET.md)*
