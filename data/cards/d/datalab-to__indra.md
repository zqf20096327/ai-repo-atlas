# datalab-to/indra

⭐ 2,203 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/datalab-to/indra) · [官网](https://www.datalab.to) · 组织维护

**CPU 上运行的紧凑 OCR 管线：PDF/图片转 markdown/text/JSON**

Indra OCR 是一个约 1M 参数、基于 ONNX Runtime 的 OCR 管线，无需 PyTorch 或 GPU，将 PDF 和图片转为 markdown、text 或带框线的 JSON。支持 80+ 语言、手写体、任意角度页面、表格与阅读顺序标注；数字 PDF 优先读文本层，缺失处再 OCR。提供 CLI（多进程批量转换）、Python API、本地 web 查看器和 <1 MB 的 Latin-only tiny 变体；模型首次运行从 Hugging Face 下载并缓存。另提示 Datalab 托管平台与 API 用于更高精度场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ONNX Runtime 实现 CPU 运行，无 PyTorch/GPU 依赖
- 支持 80+ 语言、手写、倾斜至 45 度的扫描件与竖排中日文
- 输出带框线、标签与阅读顺序的结构化结果（md/text/JSON）
- 提供 <1 MB tiny 变体（Apache 2.0 权重，仅 Latin 印刷体）

## 适用场景

- 批量将扫描 PDF 和图片转成 markdown 或 JSON
- 多语言文档（含中文/日文/阿拉伯文等）的文本提取
- 本地浏览器中查看版面块、行框线与阅读顺序
- 加密 PDF 或仅需读取文本层的数字文档处理

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L18: # Indra OCR
> L20: Indra OCR is a compact OCR pipeline that runs on CPU. It turns PDFs and images into markdown, text, or JSON with bo
> L23: - **CPU-first** - ONNX Runtime, no PyTorch or GPU required. Use multiple processes for batch conversion.

## 星数曲线

```mermaid
xychart-beta
    title "datalab-to/indra 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1888 --> 2231
    line [1916, 1939, 1962, 1978, 1989, 1998, 2015, 2030, 2045, 2060, 2076, 2093, 2095, 2102, 2108, 2109, 2116, 2122, 2123, 2124, 2144, 2161, 2177, 2181, 2185, 2200, 2203]
```

2026-11-24 1,916 → 2026-12-23 2,203（+287）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `3921830ed34a` · [字段定义](../../DATASET.md)*
