# nanxfu/aigc-studio

⭐ 37 · JavaScript · 推送 2026-12-17 · [GitHub](https://github.com/nanxfu/aigc-studio) · [官网](https://aigc-studio-8rj.pages.dev/) · 个人维护 · 中文 README

**无独显电脑调用云端免费 GPU 生图并处理游戏素材的桌面工作台**

基于 Electron + React + Node.js 的桌面端 AIGC 工作台，无需安装 Python/PyTorch：生图、视频、局部重绘、高清放大的推理默认在 Kaggle/Colab 免费额度、SaladCloud 租卡或商业 API 上执行，本机仅负责界面、队列与归档；也支持本机 Vulkan 跑部分 GGUF 模型。内置 8 款开源模型，附带资产工坊（像素对齐、序列帧切片、PBR 拆解等）和 MCP Server 供 Claude Desktop/Cursor 调用。处于测试阶段，Windows 提供安装包，macOS/Linux 从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 多算力来源切换：Kaggle/Colab 免费额度、SaladCloud 按秒租卡、商业 API、本机 Vulkan
- 资产工坊：像素对齐、序列帧切片、无缝平铺、SVG 转换、PBR 材质拆解等后处理
- 内置 MCP Server，Claude Desktop/Cursor 可直接调用本地生图功能
- 图片、视频与生成参数本地保存，API Key 加密存储

## 适用场景

- 没有独显的电脑上用 Kaggle 免费额度跑开源生图模型
- 把 AI 生成的像素画整理成游戏可用的序列帧和 PBR 贴图
- 在 Claude Desktop 或 Cursor 里通过 MCP 直接生图

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L8: 一个基于 Electron + React + Node.js 的桌面端 AIGC 工作台。
> L9: 不用安装 Python、PyTorch，也不用折腾 ComfyUI。算力可以用 Kaggle / Colab 的免费 GPU，也可以按秒租卡、接商业 API，甚至直接调用本机 AMD / Intel 核显。
> L155: - **图片编辑**：支持局部重绘（Inpaint）、整图重绘、2 倍高清放大、扩图（Outpaint）和多图参考。高清放大优先在本机用 Real-ESRGAN ONNX 分块执行；ModelScope 的 FLUX.2 Kle

## 星数曲线

```mermaid
xychart-beta
    title "nanxfu/aigc-studio 星数(近 10 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19"]
    y-axis "stars" 24 --> 38
    line [25, 26, 27, 29, 30, 31, 35, 36, 37, 37]
```

2026-11-29 25 → 2026-12-19 37（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5e277289811f` · [字段定义](../../DATASET.md)*
