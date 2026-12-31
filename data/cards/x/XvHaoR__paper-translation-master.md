# XvHaoR/paper-translation-master

⭐ 17 · Python · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/XvHaoR/paper-translation-master) · 个人维护 · 中文 README

**给 Zotero 用户提供 PDF 论文识别、翻译与双语对照阅读**

一个 Zotero 插件，将论文 PDF 解析为逐段原文与译文的双语对照视图，识别结果与译文作为 Zotero 附件保存。OCR 侧支持 PaddleOCR-VL 1.8（本地或飞桨云端）、RapidOCR 与 MinerU 自部署；翻译侧读取用户自行配置的兼容接口，支持 Chat Completions 与 OpenAI Responses API，可自定义术语与文风。识别块可校正排序与类型并按需补译，结果可导出 HTML、Markdown 与 Excel。Windows 与 Apple 芯片 macOS 提供完整安装包，本地 GPU OCR 需 NVIDIA 独显。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF 逐段双语对照阅读，识别结果保存为 Zotero 附件离线可用
- 多种 OCR 路径：本地 PaddleOCR-VL、RapidOCR、飞桨云端、MinerU 自部署
- 翻译使用用户自配的兼容接口，支持上下文翻译与失败段落自动补译
- 识别结果可导出 HTML、Markdown、Excel，公式可复制 LaTeX

## 适用场景

- 在 Zotero 中并排阅读论文原文和中文译文
- 扫描版论文的 OCR 识别与版面校正
- 批量识别和翻译文献库中的多篇论文
- 用中文描述找回读过的论文段落

## 场景标签

`科研工具` `OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: 在 Zotero 里并排读论文原文和译文。选中段落可以回到 PDF，发现图注错位可以移回图下，记不清论文标题时可以用中文描述找回读过的段落。识别结果与译文保存为 Zotero 附件，下次打开可直接阅读。
> L49: - **后台识别和翻译**。右键一篇文献可直接识别、翻译全文和标题，或连续执行两项。批量窗口可勾选多篇。翻译使用自己配置的兼容接口，Temperature 留空时使用模型默认值。

## 星数曲线

```mermaid
xychart-beta
    title "XvHaoR/paper-translation-master 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 5 --> 18
    line [6, 7, 8, 9, 10, 12, 13, 14, 15, 17, 17]
```

2026-12-02 6 → 2026-12-31 17（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `6dd1e1c025eb` · [字段定义](../../DATASET.md)*
