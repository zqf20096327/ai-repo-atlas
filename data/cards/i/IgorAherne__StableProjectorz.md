# IgorAherne/StableProjectorz

⭐ 144 · C# · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/IgorAherne/StableProjectorz) · [官网](https://stableprojectorz.com) · 组织维护

**给 3D 美术用 StableDiffusion 给模型投影贴图、生 3D 的 Unity 工具**

基于 Unity 的 3D 模型纹理工具：通过多相机（深度/法线/顶点色等）渲染引导图像发送给 StableDiffusion WebUI（A1111/Forge，JSON 通信），再用投影相机把生成图像按深度烘焙到模型 UV 上；另支持从 2D 图片生成 GLB 模型（对接 Trellis/Hunyuan WebUI）。README 主要面向贡献者，描述 Unity 6000 构建、预制体组织规范、场景架构，并提供默认关闭的 Agent Bridge TCP 控制接口供外部工具（如 MCP）读取状态与触发 UI 操作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 深度/法线/顶点色多相机渲染作为 StableDiffusion 引导输入
- 投影相机按深度烘焙生成图像并做 Dilate 去接缝
- 从 2D 图片经 Trellis/Hunyuan WebUI 生成 GLB 网格导入
- Agent Bridge：JSON over TCP 的外部控制接口，含 spz-mcp 服务器

## 适用场景

- 给 OBJ/FBX/GLB 模型用 AI 生成的图像做纹理投影
- 从 2D 概念图生成可导入的 3D 网格
- 通过 MCP 让外部 Agent 控制贴图工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: **StableProjectorz** is a tool for texturing 3D models using StableDiffusion.
> L62: * **Pipeline:** `StableDiffusion_Hub` → `SD_Generate_PayloadMaker` → `SD_Generate_NetworkSender` (Talks to A1111/Fo
> L69: 1. **Handshake:** Queries external WebUI (Trellis/Hunyuan) for required parameters.

## 星数曲线

```mermaid
xychart-beta
    title "IgorAherne/StableProjectorz 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-13", "2026-12-18", "2026-12-20", "2027-01-01", "2027-01-02"]
    y-axis "stars" 137 --> 145
    line [138, 139, 140, 141, 142, 144, 144]
```

2026-12-03 138 → 2027-01-02 144（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e384e56a4090` · [字段定义](../../DATASET.md)*
