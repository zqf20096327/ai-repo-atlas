# aileron-tech/dwg2png

⭐ 17 · Rust · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/aileron-tech/dwg2png) · [官网](https://aileron-tech.com) · 组织维护

**把 DWG/DXF/SVG 图纸离线转为供 RAG/搜索/视觉模型使用的文件**

Rust 编写的 CAD 图纸摄取工具：单条命令将 DWG（R13–R2018）、DXF、SVG 文件或整个目录转为 PNG 预览、约 1500px 可读切片、逐标签带像素坐标的文本层（直接读自图纸，无 OCR）以及含图层/块/标题栏属性的 JSON 索引。以纯 Rust 二进制或 81 MB 容器分发，CPU 离线运行。另提供 MCP 服务器与 Apify Actor 配套程序及 coding agent 技能。v1 不渲染 Hatch 填充、尺寸标注几何等实体。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无 OCR 的逐标签文本层，每条文本带像素 bbox、页码、图层与颜色
- 输出 PNG 预览、可读切片、结构化 JSON 索引三类可检索产物
- 单条命令处理单文件或整个目录树，支持 DWG/DXF/SVG 输入
- 提供 MCP 服务器、Apify Actor 配套程序与 agent 技能

## 适用场景

- 为工程图纸建立可引用位置的 RAG 知识库
- 把 DWG/DXF 切片喂给视觉语言模型读取标注文字
- 批量离线渲染图纸生成 PNG 预览与 SVG 转换
- 对图纸标题栏属性做结构化检索

## 场景标签

`文档解析` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: **Drawing ingestion for AI applications.** dwg2png turns DWG, DXF and SVG drawings into files for RAG, full-text sea
> L23: It ships as a single pure-Rust binary or an 81 MB container, and runs offline
> L166: The repo ships an agent skill under `skill/` that teaches a coding

## 星数曲线

```mermaid
xychart-beta
    title "aileron-tech/dwg2png 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-30 17 → 2026-12-29 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `803eec20fc04` · [字段定义](../../DATASET.md)*
