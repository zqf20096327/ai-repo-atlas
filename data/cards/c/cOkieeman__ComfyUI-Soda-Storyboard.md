# cOkieeman/ComfyUI-Soda-Storyboard

⭐ 14 · Python · Apache-2.0 · 推送 2026-11-01 · [GitHub](https://github.com/cOkieeman/ComfyUI-Soda-Storyboard) · 个人维护 · 中文 README

**ComfyUI 节点包：导入分镜包并出整页漫画图**

面向 ComfyUI 用户的自定义节点集合，用于读取 Soda Storyboard 分镜包、分镜单或 MOSS 布局 JSON，在采样前预览草稿、提示词与告警，再经由 MOSS-Image 模型执行整页生成、切格重绘、人物遮罩修图与中文气泡排字。核心库 soda-storyboard 从 PyPI 单独安装，需要 Python 3.12+ 与支持 moss_image 的 ComfyUI；模型文件需自行下载放置。另提供示例工作流、项目链接编辑器与 CLI 导出命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 导入分镜包/分镜单/MOSS JSON 三类文件并输出提示词与草稿
- 标准工作流覆盖整页生成、斜切裁格、单格/局部修细节与排字
- 支持侧边栏编辑器与链接本机分镜项目，保存后自动刷新
- 提供 export-bundle CLI 与 for-other-ai.md 等 AI 协作文档

## 适用场景

- 在 ComfyUI 中把分镜脚本直接出成整页彩色漫画
- 对生成页的单格或人物做局部重绘
- 用程序排字把中文台词填进气泡

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: 这个节点包让 ComfyUI 直接读取 Soda Storyboard 分镜包。你可以在节点里看草稿、核对提示词，再接着出整页图、重画局部和排字。
> L17: 1. 将本仓库放进 `ComfyUI/custom_nodes/ComfyUI-Soda-Storyboard`，为 ComfyUI 使用的 Python 安装 soda-storyboard wheel，然后重启。**本例使用核
> L232: Load a Soda Storyboard bundle, bare page JSON or MOSS layout JSON into ComfyUI. Inspect the draft, warnings and ex

## 星数曲线

```mermaid
xychart-beta
    title "cOkieeman/ComfyUI-Soda-Storyboard 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-27 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `26c989f7082d` · [字段定义](../../DATASET.md)*
