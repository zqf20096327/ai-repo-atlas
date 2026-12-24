# yuzeguitarist/Deck

⭐ 1,566 · Swift · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/yuzeguitarist/Deck) · [官网](https://deckclip.app) · 个人维护 · 中文 README

**面向 macOS 用户的隐私优先剪贴板管理器**

macOS 14+ 原生剪贴板管理器，用 Swift 5.9+ 开发，记录文本、图片、文件、链接等多种剪贴板内容，支持关键词/正则/基于 NLEmbedding 的端侧语义搜索。AI 相关功能包括 Vision 框架多语言 OCR、光标处的上下文剪贴板建议助手、智能文本识别。本地优先存储，配 Touch ID/Face ID 解锁、敏感数据过滤与 LAN AES-GCM 加密同步。通过 Homebrew 或 .dmg 安装，源码以 source-available 的 Deck License 提供，且明确排除 Anthropic 相关方使用。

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

- 端侧 NLEmbedding 语义搜索与正则/类型过滤
- Vision 框架后台多语言 OCR 提取图片文字
- 光标助手：三击 Shift 提供上下文剪贴板建议
- 敏感信息过滤、LAN AES-GCM 加密共享与队列粘贴

## 适用场景

- 在 macOS 上管理并搜索剪贴板历史
- 局域网多设备间加密同步剪贴板内容
- 复制截图后自动提取其中的文字
- 用模板和智能规则自动化重复粘贴流程

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L2:  The modern, native, privacy-first clipboard manager for macOS.
> L27: - Search by keyword, regex, or type — with on-device **semantic search** powered by NLEmbedding.
> L36: - **OCR** — automatically extracts text from images in the background (Vision framework, multi-language).

## 星数曲线

```mermaid
xychart-beta
    title "yuzeguitarist/Deck 星数(近 10 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1540 --> 1568
    line [1543, 1542, 1544, 1550, 1553, 1555, 1560, 1561, 1564, 1566]
```

2026-12-12 1,543 → 2026-12-24 1,566（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `85829b19560c` · [字段定义](../../DATASET.md)*
