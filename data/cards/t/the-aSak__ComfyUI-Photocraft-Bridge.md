# the-aSak/ComfyUI-Photocraft-Bridge

⭐ 24 · Python · Unlicense · 推送 2026-10-23 · [GitHub](https://github.com/the-aSak/ComfyUI-Photocraft-Bridge) · 个人维护

**连接 ComfyUI 工作流与 PhotoCraft 图像编辑器的两个节点**

提供两个 ComfyUI 自定义节点：Get 读取 PhotoCraft 当前文档（整图或活动图层）、选区为 MASK、宽高及 Notes 中的 prompt；Send 把生成结果按原位置写回为新图层。通信不走 PhotoCraft 插件（沙箱无网络权限），而是经其内置控制通道，JSON 命令走 127.0.0.1、像素经共享文件夹以 PNG 传输。支持选区局部重绘、Quick Mask 手绘蒙版、可编辑图层蒙版、Notes 边写边生成等；图像为 8-bit、色彩裁剪到 sRGB，PhotoCraft 自称早期 alpha。经 ComfyUI-Manager 或 git clone 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Unlicense |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Get/Send 节点实现文档→工作流→图层的往返
- 通过 PhotoCraft 内置控制通道通信（JSON over 127.0.0.1 + 共享文件夹 PNG）
- 支持选区重绘、Quick Mask 蒙版、图层蒙版保留可编辑性
- Notes 变更触发的边写边生成（Run Instant）

## 适用场景

- 在 PhotoCraft 中画选区写 prompt，重绘结果直接回填为图层
- 像 Photoshop 生成式填充一样只替换选区内容
- 在图像编辑器里边写提示词边实时生成

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: Two ComfyUI nodes that connect a ComfyUI workflow to PhotoCraft. They work like a subgraph's input and output:
> L12: There is no PhotoCraft plugin. PhotoCraft's plugins are sandboxed WebAssembly filters without network or file acces
> L18: 1. Install the nodes, either through **ComfyUI-Manager** (search for "PhotoCraft Bridge") or by opening a CLI in `C

## 星数曲线

```mermaid
xychart-beta
    title "the-aSak/ComfyUI-Photocraft-Bridge 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-12"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-12-05 23 → 2026-12-12 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ec62ba26fb47` · [字段定义](../../DATASET.md)*
