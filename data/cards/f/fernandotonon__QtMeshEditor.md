# fernandotonon/QtMeshEditor

⭐ 74 · C++ · MIT · 推送 2026-12-04 · [GitHub](https://github.com/fernandotonon/QtMeshEditor) · [官网](http://editor.qtmesh.dev/) · 个人维护

**给独立游戏开发者的 3D 资产处理工具：转换、修复、合并**

面向独立游戏开发流程的 3D 资产桌面工具，提供 GUI 与 CLI（qtmesh）两种入口，支持 40+ 格式互转、Mixamo 动画合并与重采样、LOD 生成、骨架检查、格点变形，以及顶点/纹理绘制并烘焙为 UV 纹理。AI 相关功能包括材质 AI 辅助生成、部位分割、NVIDIA Kimodo 文本生成动作、Audio2Face 口型同步、视频动捕，并通过 MCP server（57+ 工具）与本地 LLM agent 控制编辑器。CI/CD 提供 GitHub Actions 复合 action 与 QtMesh Cloud 徽章。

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

- 40+ 3D 格式互转，Mixamo 动画合并与重采样
- 顶点/纹理绘制工具，PBR 通道绘制与烘焙
- MCP server 提供 57+ 工具供 AI agent 控制编辑器
- GitHub Actions 复合 action 与 QtMesh Cloud 上传/徽章

## 适用场景

- 把 Mixamo 动画合并进角色模型并导出为 glTF/FBX
- 在 CI 中批量扫描与校验美术资产
- 给独立游戏制作 LOD 与 PBR 材质
- 用自然语言让 AI agent 执行编辑器操作

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L187: - **Asset scanning** — ESLint for 3D assets: check naming, complexity, skeletons, formats
> L203: - **AI agent** — describe a task in natural language; a local LLM plans it over the editor's tools, runs it step b
> L204: - **MCP server** — 57+ tools for AI agents (Claude, Cursor, etc.), including HDR/IBL (`set_hdr_environment`, `set_

## 星数曲线

```mermaid
xychart-beta
    title "fernandotonon/QtMeshEditor 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 70 --> 75
    line [71, 73, 74, 74]
```

2026-11-25 71 → 2026-12-05 74（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `9f35c3f3ea14` · [字段定义](../../DATASET.md)*
