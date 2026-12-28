# Sebastian-Lealf/paintlore

⭐ 3 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Sebastian-Lealf/paintlore) · 个人维护

**给 AI 编程助手的 MCP 服务器：本地图像 AI 为 3D 模型生成 PBR 贴图**

Paintlore 是一个 MCP 服务器，供 Claude、Codex 等编程 AI 调用 `paint` 工具：本地图像 AI（经 ComfyUI 运行在 NVIDIA 显卡上）把模型八个视角渲染成真实感照片，再映射为颜色、粗糙度、金属度和凹凸贴图，输出可直接导入 Blender、Godot、Unity、Unreal 的 `.glb`，全程本地运行、不上传数据。支持两种建模路径：AI 在 Blender 中建模，或内置的 Bob 从一页脚本生成简单几何体（无需 Blender）。附带实时 3D 预览页、Blender MCP 与技能集安装器，也可脱离 AI 用命令行直接调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器形式，AI 调用 paint 工具为 3D 模型生成照片级 PBR 贴图
- 图像 AI 本地运行于 NVIDIA 显卡（8GB 显存起），不上传数据、无账号
- 内置 Bob 工具：Claude Sonnet 写一页脚本即可生成简单几何体，无需打开 Blender
- 附实时 3D 预览页与 Blender MCP / 28 篇 Blender Agent Skills 安装器

## 适用场景

- 游戏开发中让 AI 一并完成建模与贴图，得到可导入引擎的 .glb
- 给纯色 AI 建模结果补上锈迹、灰尘、划痕等真实感表面
- 用 Bob 路径低成本批量生成家具、工具、机器类模型贴图

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: Claude, Codex and the like already make good shapes in Blender. What they cannot do is the surface: the model comes 
> L99: |Tool|What it does|
> L103: |`paint`, `painting`|Paints a model, and shows how it goes, photographs included. Your AI is the judge: it repeats

## 星数曲线

```mermaid
xychart-beta
    title "Sebastian-Lealf/paintlore 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-28 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `864cd88117b7` · [字段定义](../../DATASET.md)*
