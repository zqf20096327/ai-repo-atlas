# EXistenz-78/dt-hub

⭐ 26 · Swift · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/EXistenz-78/dt-hub) · 个人维护

**Draw Things 的 macOS 伴侣应用：管理图像生成输入、iPad 画布与本地 LLM 提示词**

以独立社区项目形式发布的 macOS 原生应用，连接 Draw Things 的 gRPC 服务器（渲染由后者完成），围绕生成流程提供工作区：常驻可见的起始图与 Moodboard 输入、通过 Sidecar 在 iPad 上用 Apple Pencil 绘制 inpainting 蒙版的画布、本地 LLM 生成与改进提示词，以及各带独立标签页的插件系统。还提供模型/LoRA/VAE 管理、结果浏览与元数据搜索、32-bit float TIFF 输出、预设流水线、Kandinsky 超分与 Ming-Image 设计模型运行等功能，采用 GPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Sidecar 在 iPad 上绘制 inpainting 蒙版或直接在图上作画
- 本地 MLX LLM 生成与改进提示词
- 模型/LoRA/VAE/文本编码器管理与模型族浏览
- PNG 内嵌提示词与完整配置，元数据全局搜索

## 适用场景

- 用 iPad + Apple Pencil 为 Draw Things 绘制蒙版做局部重绘
- 用本地 LLM 改写图像生成提示词
- 按项目组织生成结果并按元数据检索历史图片

## 场景标签

`图像生成` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A native macOS companion for Draw Things: a dedicated workspace for **preparing and launching image generations**. D
> L11: - **Canvas on your iPad.** The Canvas card opens in a window of its own that shows nothing but the drawing, as larg
> L5: This is an independent community project, not affiliated with or endorsed by Draw Things Technologies. It started as

## 星数曲线

```mermaid
xychart-beta
    title "EXistenz-78/dt-hub 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-04", "2026-12-13", "2026-12-20", "2026-12-25"]
    y-axis "stars" 21 --> 27
    line [22, 23, 24, 25, 26, 26]
```

2026-11-26 22 → 2026-12-25 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `5e61c873589b` · [字段定义](../../DATASET.md)*
