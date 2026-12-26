# manycore-research/PopAct

⭐ 21 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/manycore-research/PopAct) · 组织维护 · 中文 README

**面向 AI agent 的开源 3D 产品视频工作室：AI 打初剪，人工精调**

PopAct 是开源的 3D 产品视频工作室：导入 .glb 模型后，可连接 Claude Code、Codex 等 MCP 兼容 agent 起草首版镜头，随后在 3D 视口与时间线中手动调整相机、焦距与节奏，并让 agent 基于调整继续创作。内置 FFmpeg 本地渲染 H.264 视频（MP4/MOV，480p–1080p）与 PNG 静帧，支持版本化 .o3studio 项目包及导出 .glb 回 Blender、C4D、Unity。当前定位为消费电子与紧凑产品展示，非视频生成模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 MCP (stdio) 服务器：agent 可检查场景、编辑相机与时间线、触发导出
- AI 打初剪 + 人工拖拽相机修改的双向工作流，改动仅影响所选镜头
- 内置 FFmpeg 本地渲染无声 H.264 MP4/MOV 与 PNG 静帧
- 版本化 .o3studio 项目包，可导出 .glb 回 Blender/C4D/Unity/Rhino

## 适用场景

- 给消费电子产品制作可反复修改的 3D 展示视频
- 让 coding agent 起草分镜，再手动微调相机后交 AI 继续
- 生成 3D 预览视频作为 Seedance 等视频模型的参考
- 把 3D 镜头导出给 Blender/C4D 做后续制作

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L29: PopAct is an open-source **3D product video studio**. Drop in your product's 3D model and let MCP-compatible coding
> L31: **Scope note:** PopAct focuses on getting real 3D product shots accurate and painless to revise—it is not a video g
> L90: PopAct ships a local MCP (stdio) server. Connect **Claude Code**, **Codex**, or **WorkBuddy** to inspect the active

## 星数曲线

```mermaid
xychart-beta
    title "manycore-research/PopAct 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 4 --> 22
    line [5, 16, 17, 18, 21, 21]
```

2026-12-18 5 → 2026-12-26 21（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `afe08c1a6df8` · [字段定义](../../DATASET.md)*
