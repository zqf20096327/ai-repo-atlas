# Mor-Li/ppt-image-deck

⭐ 3 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Mor-Li/ppt-image-deck) · 个人维护 · 中文 README

**面向 PPT 制作者的图像生成式幻灯片工作流 skill**

一套以图像生成模型为核心的可复用 agent skill：用户编写逐页脚本并放入真实图表/照片，agent 调用 Images API 逐页整页渲染，经放大检查（zoom QA）后用 python-pptx 组装为带页码与演讲者备注的 PowerPoint 文件；可选并行子代理将已确认渲染图逐像素重建为可编辑原生文本框。需要 Python 3.10+ 与 uv，PDF 导出和可编辑比对在 macOS 需 LibreOffice 或 PowerPoint。默认模型 gpt-image-1 已退役，需自行覆盖可用模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐页脚本→整页图像渲染→zoom QA→pptx 组装的端到端流程
- 并行子代理将渲染图重建为可编辑原生文本框与形状
- 独立 Images API 客户端仅用 Python 标准库，支持 references 的 multipart 编辑请求
- 支持中英多语言幻灯片与 --dry-run 离线本地组装

## 适用场景

- 用真实数据图表批量生成风格一致的演示文稿
- 生成双语（中/英）排版统一的幻灯片
- 先离线 dry-run 试排版，再接图像 API 正式渲染

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: **`ppt-image-deck`** is a new image-generation-based way to craft sleek, visually cohesive PPT decks effortlessly. W
> L46: |`OPENAI_API_KEY`|API key from your shell or secret manager|Required for image requests|

## 星数曲线

```mermaid
xychart-beta
    title "Mor-Li/ppt-image-deck 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-27 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4b0486148812` · [字段定义](../../DATASET.md)*
