# Yaromir-Anokhin/MeshForge3D

⭐ 11 · Python · NOASSERTION · 推送 2026-08-23 · [GitHub](https://github.com/Yaromir-Anokhin/MeshForge3D) · [官网](https://github.com/Yaromir-Anokhin/MeshForge3D#readme) · 个人维护

**离线照片/文本生成 3D 网格模型（GLB/OBJ/STL）的桌面工具**

基于 TripoSR（MIT）的本地 3D 重建工具：单张照片或文本提示（内置 DreamShaper/SD1.5/SD-Turbo 文生图）生成水密网格，导出 GLB/OBJ/STL/PLY；含 rembg 背景去除、Three.js 实时预览、CUDA/CPU 自动适配、Docker 运行与 MCP server（供 Claude Desktop/Cline/Cursor 调用）。核心 MIT 免费且无水印，Pro/Studio 付费许可解锁纹理烘焙（至 8K）、更高网格分辨率与批量模式；首次启动需下载约 700MB 权重，之后完全离线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图片/文本 → 3D 网格，导出 GLB/OBJ/STL/PLY
- 100% 本地运行（TripoSR 引擎），仅首次下载权重需联网
- 内置 MCP server，AI agent 可经工具调用生成模型
- Free/Pro 离线许可证机制，支持自售 key

## 适用场景

- 从照片生成 STL 用于 3D 打印
- 为 Unity/Godot/Unreal 快速产出道具素材
- 商品 3D 展示与家具概念建模
- 让 Claude Desktop 等 agent 通过 MCP 批量生成 3D 模型

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L7: MeshForge 3D turns a single photo (or a text prompt) into a ready-to-use 3D mesh.
> L34: - 🖼️ **Image → 3D** — single photo to watertight mesh (GLB / OBJ / STL / PLY)
> L42: - 🤖 **MCP server** — connect AI agents (Claude Desktop, Cline, Cursor) to generate 3D models

## 星数曲线

```mermaid
xychart-beta
    title "Yaromir-Anokhin/MeshForge3D 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-23", "2026-12-26"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-11-30 10 → 2026-12-26 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `183c3443662f` · [字段定义](../../DATASET.md)*
