# wiltodelta/remove-ai-watermarks

⭐ 6,978 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/wiltodelta/remove-ai-watermarks) · [官网](https://raiw.cc) · 个人维护

**面向创作者检测并移除图像/音视频中 AI 水印与溯源元数据**

Apache-2.0 许可的 CLI、Python 库、MCP 服务器与 agent skill，用于检查内容溯源信号、剥离 AI 元数据并移除可见与不可见水印，覆盖图像、视频、音频、文本与 SVG 五类媒体。核心机制包括元数据无损剥离、已知可见标记识别、失败即拒绝输出的原子发布，以及通过扩散重生成破坏不可见水印。默认元数据路径仅需 CPU；不可见水印移除需 CUDA GPU。另提供托管服务与 REST API。声明仅限对自己拥有内容作合法用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五类媒体一站式水印与溯源元数据处理
- 失败即拒绝（fail-closed）：未检出信号报告 unknown 而非声称 clean
- 支持 SynthID/C2PA/VideoSeal/AudioSeal 等多种方案检测与处理
- 提供 CLI、Python API、MCP server、agent skill、ComfyUI 节点与 n8n 集成

## 适用场景

- 检查自己生成的图片或视频带了哪些 AI 溯源元数据
- 剥离生成内容的 C2PA/EXIF 等 AI 标签元数据
- 移除自己生成图像上的可见 Gemini 类水印
- 本地重生成像素以破坏不可见水印（需 GPU）

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L14: Open-source Apache-2.0 CLI, Python library, MCP server, and agent skill to inspect provenance, strip AI metadata, a
> L103: |Regenerate an image to disrupt invisible watermarks|`invisible`|Required (CUDA)|
> L191: There is no local SynthID pixel detector in the package. Research on a

## 星数曲线

```mermaid
xychart-beta
    title "wiltodelta/remove-ai-watermarks 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6584 --> 7000
    line [6618, 6633, 6650, 6655, 6665, 6671, 6696, 6713, 6725, 6753, 6765, 6777, 6780, 6786, 6793, 6800, 6805, 6814, 6828, 6846, 6851, 6856, 6866, 6874, 6938, 6966, 6966]
```

2026-12-03 6,618 → 2027-01-02 6,966（+348）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `71a4db1155a6` · [字段定义](../../DATASET.md)*
