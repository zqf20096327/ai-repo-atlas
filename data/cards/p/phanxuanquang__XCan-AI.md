# phanxuanquang/XCan-AI

⭐ 27 · JavaScript · 推送 2026-11-16 · [GitHub](https://github.com/phanxuanquang/XCan-AI) · [官网](https://phanxuanquang.github.io/XCan-AI/) · 个人维护

**浏览器本地 OCR：图片转可编辑 Markdown 并翻译**

基于 Chrome 内置模型（Gemini Nano / Prompt API）的浏览器端文字提取工具：从截图、扫描件、照片、手写内容提取文字并输出 Markdown 保留标题、列表、表格、代码等格式，支持编辑、撤销、流式预览，可在设备端翻译为其他语言。无需上传与后端，模型由浏览器下载一次并跨站点共享。仅支持桌面端 Chrome 148+（或带 Prompt API 标志的 Edge），模型占用约 22 GB 磁盘空间，需可用 GPU 或 16 GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图片文字提取输出 Markdown，保留标题/列表/表格/代码等格式
- 设备端翻译，源语言自动检测
- 无上传无后端的本地运行方式，模型由浏览器下载共享
- 支持拖放、选择、Ctrl+V 粘贴，最大 10 MB 图片

## 适用场景

- 把扫描件或手写笔记整理成可编辑的 Markdown
- 在离线/隐私敏感环境下提取图片文字
- 提取外文图片文字并翻译

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: Extract the text from any image (screenshot, scan, photo, handwriting), right in your browser. The layout comes out 
> L9: 1. Open XCan in **Chrome 148 or later** on a desktop computer (or Edge Canary/Dev with the Prompt API flag).
> L23: - Private by design: no upload, no backend.

## 星数曲线

```mermaid
xychart-beta
    title "phanxuanquang/XCan-AI 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-27 27 → 2026-12-26 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1df6efb6421c` · [字段定义](../../DATASET.md)*
