# docboxai/docbox-app

⭐ 15 · Python · Apache-2.0 · 推送 2026-11-21 · [GitHub](https://github.com/docboxai/docbox-app) · [官网](https://docbox-iota.vercel.app/) · 组织维护

**本地运行的桌面 OCR 应用：从图片和 PDF 读取文字**

DocBox 是面向 Windows、macOS（Apple Silicon）和 Linux 的桌面应用，在本地运行开源 OCR 模型来读取图片和 PDF 中的文字。它检查设备内存与磁盘，提示哪些模型可运行，并一键安装引擎、模型文件及辅助程序。支持 PaddleOCR、PaddleOCR-VL、Tesseract、EasyOCR、Ollama 及可选 NVIDIA NIM 云引擎，输出纯文本/Markdown/可搜索 PDF/JSON，内置模型基准测试与排行榜。无账号、无遥测；安装包未签名/notarized，Intel Mac 不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键安装 OCR 引擎、模型文件与辅助程序
- 内置基准测试：按准确率与速度/内存绘制排行榜
- 输出纯文本、Markdown、可搜索 PDF 与 JSON
- 无账号、无遥测，OCR 默认本地运行

## 适用场景

- 批量把扫描件和截图转成可搜索文本
- 本地离线处理含隐私的票据与文档
- 在同一台电脑上对比多个 OCR 引擎的准确率与速度

## 场景标签

`OCR` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: DocBox is a desktop app for **Windows, macOS (Apple Silicon) and Linux** that runs
> L14: open-source OCR (optical character recognition) models locally. It checks your computer's
> L17: never leave your computer unless you choose the optional NVIDIA cloud engine.

## 星数曲线

```mermaid
xychart-beta
    title "docboxai/docbox-app 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-16", "2026-12-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 14, 15, 14, 14]
```

2026-12-03 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `743d746604cc` · [字段定义](../../DATASET.md)*
