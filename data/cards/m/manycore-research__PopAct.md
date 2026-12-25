# manycore-research/PopAct

⭐ 21 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/manycore-research/PopAct) · 组织维护 · 中文 README

**面向 AI agent 的开源 3D 产品视频工作室**

Electron 桌面应用：导入 .glb 模型后，通过本地 MCP (stdio) 服务器连接 Claude Code、Codex、WorkBuddy 等 agent 自动分镜（blocking），用户可在 3D 视口手动调整相机、焦距与时间线，再让 agent 基于新机位继续创作。内置 FFmpeg 本地渲染无声 H.264 视频（MP4/MOV，480p–1080p）与 PNG 单帧，支持版本化 .o3studio 项目包和导出 .glb 到 Blender/C4D/Unity/Rhino。核心功能本地免费运行、无需登录；3D/图像/视频生成 API 为可选的自带密钥服务。当前针对消费电子等小型产品展示优化。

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

- 本地 MCP (stdio) 服务器供 Claude Code/Codex/WorkBuddy 检查场景、编辑相机与时间线、触发导出
- 基于真实 .glb 几何资产，相机与时间线可人工精修后交回 agent 继续
- 内置 FFmpeg 本地渲染 MP4/MOV/PNG，导出 .glb 或 .o3studio 项目包
- 核心功能 100% 本地运行，无需登录、无水印

## 适用场景

- 为 AI 视频模型生成结构可控的 3D 参考镜头
- 与 agent 协作迭代调整 3D 产品广告分镜
- 把手写 .glb 模型快速做成产品展示视频

## 场景标签

 · 领域:创意工具/3D 视频制作

## 证据(README 行号)

> L30: PopAct is an open-source **3D product video studio**. Drop in your product's 3D model and let MCP-compatible coding
> L32: **Scope note:** PopAct focuses on getting real 3D product shots accurate and painless to revise—it is not a video g
> L61: > **Local-first & optional services:** Core scene editing, 3D preview, local MP4/MOV/PNG/GLB export, and MCP contro

## 星数曲线

```mermaid
xychart-beta
    title "manycore-research/PopAct 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 4 --> 22
    line [5, 16, 17, 18, 21, 21]
```

2026-12-18 5 → 2026-12-25 21（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f602845cc045` · [字段定义](../../DATASET.md)*
