# nguyenhoanrv/twinlex-pdf

⭐ 5 · TypeScript · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/nguyenhoanrv/twinlex-pdf) · 个人维护

**供越南语读者将英日 PDF 排版保留式翻译阅读的桌面应用**

跨平台桌面应用（Tauri 2 + PDF.js + React），将英文和日文 PDF 翻译为越南语，保留原文双栏、公式、图表布局，支持原文与译文同步滚动、术语表、译文编辑、分章翻译长书。扫描页经 OCR（macOS 用 Apple Vision，其他平台 RapidOCR）后翻译。翻译通过用户自有的 API key 或已有 ChatGPT/Claude 订阅计费，应用本身免费且不经作者服务器。应用界面为越南语，处于早期阶段，macOS/Windows/Linux 提供安装包；命令行版本需 Python 3.12/3.13 与 uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 保留原版式的越南语 PDF 翻译，支持双栏/公式/表格
- Ask AI 可对段落或全书提问并引用页码
- 无账号无自有服务器，文本直达用户选择的 AI 提供商
- 长书可分章翻译、分段追加

## 适用场景

- 越南语读者对照阅读英文学术论文
- 翻译日文文档并保留原始排版
- 用已有 ChatGPT/Claude 订阅翻译 PDF 而无需另付应用费用

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: **Read English and Japanese PDFs in Vietnamese, side by side with the original.** The translation keeps the original
> L29: The app is free. Translation runs on an AI service of your choice, so you need either an **API key** (billed by usa

## 星数曲线

```mermaid
xychart-beta
    title "nguyenhoanrv/twinlex-pdf 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-29"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-26 5 → 2026-12-29 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `d1646b84dc95` · [字段定义](../../DATASET.md)*
