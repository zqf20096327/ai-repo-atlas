# fernandotonon/QtMeshEditor

⭐ 76 · C++ · MIT · 推送 2026-12-22 · [GitHub](https://github.com/fernandotonon/QtMeshEditor) · [官网](http://editor.qtmesh.dev/) · 个人维护

**独立游戏开发者的 3D 资产编辑器：合并动画、转换 40+ 格式、AI 辅助材质**

集三个工作区于一体的桌面 3D 资产工具：Editor 提供模型查看、蒙皮权重编辑、动画预览；Canvas 构建带骨骼动画的 GLB 角色；Studio 生成多语言解说视频。核心能力包括 Mixamo 动画合并、40+ 格式转换、顶点/纹理绘制与烘焙、LOD 生成、动作捕捉与音频驱动口型。AI 部分含本地 LLM 任务规划 Agent、部位分割、文本生成动作（Llama 3 编码器 + Kimodo）、Audio2Face 口型，并通过 MCP 暴露 57+ 工具供外部 agent 调用。CI 集成通过 GitHub Actions 与 Docker 镜像提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40+ 3D 格式转换与 Mixamo 动画合并导出
- 顶点/纹理绘制、PBR 通道绘制与一键烘焙
- 本地 LLM Agent 按工具规划编辑任务，MCP 暴露 57+ 工具
- 文本生成动作、AI 部位分割、音频驱动口型（本地 ONNX 运行）

## 适用场景

- 把 Mixamo 下载的多个动画合并进一个角色文件
- 为游戏引擎准备 LOD 与重采样后的动画
- 用照片投影或笔刷给模型绘制 PBR 材质
- 通过自然语言让 AI agent 执行建模编辑任务

## 场景标签

 · 领域:游戏开发/3D 资产工具

## 证据(README 行号)

> L1: # QtMesh Platform
> L3: **QtMesh 4.0** combines three workspaces in one application. Edit and animate 3D assets in **Editor**, build reusabl
> L213: - **AI agent** — describe a task in natural language; a local LLM plans it over the editor's tools, runs it step b

## 星数曲线

```mermaid
xychart-beta
    title "fernandotonon/QtMeshEditor 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-04", "2026-12-12", "2026-12-21", "2026-12-23"]
    y-axis "stars" 70 --> 77
    line [71, 73, 74, 75, 76, 76]
```

2026-11-25 71 → 2026-12-23 76（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4d4618627981` · [字段定义](../../DATASET.md)*
