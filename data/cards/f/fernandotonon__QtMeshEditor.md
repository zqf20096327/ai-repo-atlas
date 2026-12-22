# fernandotonon/QtMeshEditor

⭐ 76 · C++ · MIT · 推送 2026-12-21 · [GitHub](https://github.com/fernandotonon/QtMeshEditor) · [官网](http://editor.qtmesh.dev/) · 个人维护

**为独立游戏开发者提供的 3D 资产处理工具：扫描、转换、修动画、材质编辑**

面向独立游戏开发者的 3D 资产工具，覆盖资产扫描（命名/复杂度/骨架/格式检查）、40+ 格式转换、Mixamo 动画合并与重采样、LOD 生成、顶点/纹理绘制与烘焙、骨骼检查、晶格变形等。AI 相关功能包括：材质辅助生成、部件分割（head/torso/arms/legs）、本地 LLM 驱动的 agent 模式、57+ 工具的 MCP server，以及文本生成动作（NVIDIA Kimodo + Llama 3）与音频驱动口型（Audio2Face-3D）。提供 GUI、CLI、GitHub Actions 与 REST API。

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

- 40+ 3D 格式互转与 Mixamo 动画合并、重采样
- MCP server 提供 57+ 工具，供 Claude/Cursor 等 agent 调用
- 文本生成动作（Kimodo-SOMA-RP + Llama 3）与音频口型（Audio2Face-3D/ONNX）本地运行
- 提供 GUI、CLI（qtmesh）、GitHub Actions 与 localhost REST API 四种使用方式

## 适用场景

- 把 Mixamo 动画合并导出为 glTF/FBX 给游戏引擎
- 在 CI 中扫描 3D 资产问题并上传 QtMesh Cloud 生成 badge
- 用文本描述让 AI agent 代为执行编辑器的建模任务
- 为 3D 打印烘焙姿态帧或生成 LOD 网格

## 场景标签

 · 领域:游戏开发/3D 资产工具

## 证据(README 行号)

> L3: Automate your 3D asset pipeline — scan, validate, convert, fix, and merge 3D assets with GUI + CLI + CI/CD support.
> L196: - **Material editor** — visual editing with AI-assisted generation; PBR + HDR/IBL materials look correct on first 
> L203: - **AI agent** — describe a task in natural language; a local LLM plans it over the editor's tools, runs it step b

## 星数曲线

```mermaid
xychart-beta
    title "fernandotonon/QtMeshEditor 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-04", "2026-12-12", "2026-12-21", "2026-12-22"]
    y-axis "stars" 70 --> 77
    line [71, 73, 74, 75, 76, 76]
```

2026-11-25 71 → 2026-12-22 76（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `72bc11205037` · [字段定义](../../DATASET.md)*
