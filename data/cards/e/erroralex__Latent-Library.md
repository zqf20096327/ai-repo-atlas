# erroralex/Latent-Library

⭐ 99 · Java · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/erroralex/Latent-Library) · [官网](https://github.com/erroralex/Latent-Library/releases) · 个人维护

**本地优先的 AI 生图资产管理桌面应用**

面向 AI 图像生成生态的桌面资产管理器，提供跨格式元数据解析（ComfyUI/A1111/InvokeAI/SwarmUI/NovelAI）、SQLite FTS5 即时搜索、Smart Collections 动态合集、重复图检测、元数据清洗与实时热文件夹同步。内置 WD14 ONNX 模型在本地 CPU 完成自动打标，全程离线无遥测。本仓库为 Java/Electron 版本（1.x），另有重写为 Rust/Tauri 的 2.x；提供 Windows/Linux/macOS 免安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通用元数据引擎：解析 ComfyUI 节点图与 A1111/Forge 文本块
- 内置 WD14 ONNX 模型本地自动打标，无外部 API 调用
- SQLite FTS5 全文搜索与虚拟滚动支持数万张图
- 数据存于本地 data/ 文件夹，可便携迁移

## 适用场景

- 整理和检索海量 Stable Diffusion 生成图片
- 按模型/采样器/LoRA 等元数据筛选建合集
- 分享图片前清除隐藏的提示词与工作流信息
- 在生成器旁实时监控新产出图片入库

## 场景标签

 · 领域:AI 图像生成工具/资产管理

## 证据(README 行号)

> L12: A high-performance desktop asset manager built for the AI image generation ecosystem. It unifies metadata parsing a
> L80: * **AI Auto-Tagger:** Integrated **WD14 ONNX** model for local image interrogation. Automatically generate descript
> L101: * **OS:** Windows 10/11 (64-bit), Linux (AppImage), or macOS (13+).

## 星数曲线

```mermaid
xychart-beta
    title "erroralex/Latent-Library 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-12", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 95 --> 100
    line [96, 97, 98, 99, 99]
```

2026-11-27 96 → 2026-12-26 99（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `74dcf7d89668` · [字段定义](../../DATASET.md)*
