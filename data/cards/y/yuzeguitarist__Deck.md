# yuzeguitarist/Deck

⭐ 1,561 · Swift · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/yuzeguitarist/Deck) · [官网](https://deckclip.app) · 个人维护 · 中文 README

**macOS 本地优先剪贴板管理器，内置语义搜索与 OCR**

面向 macOS 14+ 用户的剪贴板管理工具，记录文本、图片、文件、颜色、链接与富文本，提供关键词/正则/类型搜索，并基于 NLEmbedding 在设备端做语义搜索。AI 相关能力包括后台 Vision 框架多语言 OCR、光标处的上下文剪贴板建议助手，以及识别邮箱/URL/JWT 等文本类型。隐私方面默认本地存储，支持 Touch ID/Face ID 解锁、敏感信息过滤（Luhn 校验）与屏幕共享时隐藏。通过 Homebrew 或 dmg 安装，需授予辅助功能权限。许可为 source-available 的 Deck License，并明确排除 Anthropic 相关主体使用。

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

- 基于 NLEmbedding 的设备端语义搜索
- Vision 框架后台 OCR，多语言提取图片文字
- Luhn 算法自动检测银行卡/证件号并跳过捕获
- 局域网共享采用 AES-GCM 加密与 TOTP 验证

## 适用场景

- 集中管理并搜索 macOS 上的剪贴板历史
- 在 IDE 与 Figma 间复制代码时保留文件路径与行号锚点
- 通过局域网加密在多台设备间共享剪贴板
- 自动化工作流中用智能规则与脚本处理剪贴板内容

## 场景标签

`语义搜索` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L2:  The modern, native, privacy-first clipboard manager for macOS.
> L27: - Search by keyword, regex, or type — with on-device **semantic search** powered by NLEmbedding.
> L49: - **Local-first** — your data stays on your Mac by default.

## 星数曲线

```mermaid
xychart-beta
    title "yuzeguitarist/Deck 星数(近 9 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 1541 --> 1562
    line [1543, 1542, 1544, 1550, 1553, 1555, 1560, 1561, 1561]
```

2026-12-12 1,543 → 2026-12-22 1,561（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6a23982b296f` · [字段定义](../../DATASET.md)*
