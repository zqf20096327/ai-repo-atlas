# torvexlabs/lynxtsr

⭐ 16 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/torvexlabs/lynxtsr) · [官网](https://torvexlabs-lynxtsr.static.hf.space/) · 个人维护

**从表格图片一次推理出行列与合并单元格结构的轻量模型库**

LynxTSR 是表格结构识别库：一次前向预测行线与列线并合并跨行跨列单元格，配合 LynxOCR 可读出每个单元格文本，输出 HTML/Markdown/JSON/CSV/Excel。基于 11.88M 参数模型，经 ONNX Runtime 在笔记本 CPU/GPU 及浏览器中本地运行，不上传数据。提供 Python API、CLI 与 Docling 插件；权重首次使用时从 Hugging Face 下载并经 SHA-256 校验。限制包括每图一张正向表格、最多 64 行 40 列合并。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次前向推理输出行列与合并单元格，非逐 token 生成
- 11.88M 参数，附 LynxOCR 读出单元格文本输出整表
- 支持笔记本 CPU/GPU 与浏览器（Pyodide）本地运行
- 提供 Docling 插件替换其表格识别步骤

## 适用场景

- 把扫描件或照片里的表格转成可编辑的 HTML/Excel
- 在 Docling 文档解析流水线中替换表格识别模型
- 离线环境下批量解析扫描表格文件夹

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L16: **LynxTSR reads the structure of a table from its picture: its rows, its columns and its merged cells, in one pass,
> L28: - **Runs on your machine.** No server and nothing uploaded: a laptop's CPU or GPU, or a browser tab.

## 星数曲线

```mermaid
xychart-beta
    title "torvexlabs/lynxtsr 星数(近 10 点)"
    x-axis ["2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 17
    line [5, 6, 8, 9, 10, 11, 14, 15, 16, 16]
```

2026-12-10 5 → 2027-01-02 16（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `b2328af6cd24` · [字段定义](../../DATASET.md)*
