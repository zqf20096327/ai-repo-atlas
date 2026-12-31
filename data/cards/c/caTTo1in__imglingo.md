# caTTo1in/imglingo

⭐ 23 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/caTTo1in/imglingo) · 个人维护 · 中文 README

**开源浏览器扩展：原位翻译网页图片/图表/SVG 并保留排版**

ImgLingo 是浏览器扩展（Chrome/Edge/Firefox，Manifest V3），对网页中的技术架构图、学术图表、流程图、信息图与内联 SVG 做原位翻译。核心机制：本地像素分析路由器自动选择 SVG 无损 DOM 替换、OCR+LLM 双阶段或 VLM 直译三条管线；带边界线抑制提升 OCR 对框内节点的召回；翻译时注入网页标题、alt、figcaption 等上下文；覆盖层置于 Shadow DOM，结果缓存于 IndexedDB。需用户自配 API key 或本地 Ollama，另有免 key 的 Demo 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自适应视觉路由：<5ms 本地像素分析选择 SVG 无损 / OCR+LLM / VLM 直译管线
- 双通道边界线抑制 OCR，恢复彩色圆角框内的节点文本
- 交互式微调模式：拖拽、8 手柄缩放、实时改文、导出 PNG/SVG
- 36+ 内置目标语言，支持自定义语言与 RTL 排版

## 适用场景

- 阅读含架构图/流程图的英文技术文档时翻译图内文字
- 将学术图表翻译成中文且保留原排版
- 需要隐私场景下用本地 Ollama 离线翻译图片

## 场景标签

`OCR` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: **Open-source browser extension for in-place translation of web images, technical architecture diagrams, infographic
> L76: |Provider Preset|Direct VLM (Posters)|Dual-Stage OCR + LLM (Diagrams)|Notes|
> L83: |**Ollama (Local)** (`qwen2.5vl:7b`, `qwen2.5:7b`, etc.)|✅|✅|100% private offline inference|

## 星数曲线

```mermaid
xychart-beta
    title "caTTo1in/imglingo 星数(近 14 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 24
    line [4, 5, 8, 10, 11, 12, 13, 15, 18, 20, 21, 22, 23, 23]
```

2026-12-06 4 → 2026-12-31 23（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d46d2d614507` · [字段定义](../../DATASET.md)*
