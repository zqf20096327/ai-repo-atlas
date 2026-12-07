# datalab-to/indra

⭐ 2,095 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/datalab-to/indra) · [官网](https://www.datalab.to) · 组织维护

**给开发者 CPU 上运行的紧凑 OCR 管线，把 PDF/图片转 markdown**

一个约 1M 参数、基于 ONNX Runtime 的 OCR 管线，无需 PyTorch 与 GPU，在 CPU 上将 PDF 和图片转为 markdown、纯文本或带框线的 JSON。支持 80+ 种语言、手写体、倾斜最多 45 度的扫描件与竖排中日文；对数字 PDF 优先读文本层，仅对缺失部分 OCR。以 pip 包提供 CLI、Python API 和本地 web viewer；批处理按核起单线程工作进程。局限包括复杂合并单元格表格、草书手写与退化扫描件识别不可靠。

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

- ONNX Runtime 实现，CPU 运行，无需 PyTorch 与 GPU
- 支持 80+ 语言、四个脚本组识别器与竖排 CJK 处理
- 输出行框线、布局块标签与阅读顺序的 JSON
- 自带本地 web viewer 可视化框线、置信度与各阶段耗时

## 适用场景

- 把扫描 PDF 批量转成 markdown 文本
- 从图片中提取带坐标与阅读顺序的文字布局
- 对加密 PDF 或竖排中文文档做内容提取

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L20: Indra OCR is a compact OCR pipeline that runs on CPU. It turns PDFs and images into markdown, text, or JSON with bo
> L23: - **CPU-first** - ONNX Runtime, no PyTorch or GPU required. Use multiple processes for batch conversion.

## 星数曲线

```mermaid
xychart-beta
    title "datalab-to/indra 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 913 --> 2202
    line [1020, 1681, 1734, 1764, 1788, 1799, 1820, 1839, 1860, 1871, 1886, 1892, 1908, 1912, 1916, 1939, 1962, 1978, 1989, 1998, 2015, 2030, 2045, 2060, 2076, 2093, 2095]
```

2026-11-07 1,020 → 2026-12-07 2,095（+1,075）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4b109ae25c4f` · [字段定义](../../DATASET.md)*
